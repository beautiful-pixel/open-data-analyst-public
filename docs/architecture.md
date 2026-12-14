# Technical Overview

Open Data Analyst is a web application for exploring public datasets through
natural-language questions. Its React frontend runs in the user's browser and
communicates with a FastAPI backend. The backend embeds an analysis engine
built with LangGraph and LangChain and connects to data, model and persistence
services.



This document describes the main components and their interactions. The
analysis workflow is presented separately in [workflow.md](workflow.md).

## System Architecture

```mermaid
flowchart TB
    %% User interface and entry point
    subgraph Access["User Access"]
        Browser["Browser<br/>React application"]
        Nginx["Nginx<br/>Reverse proxy and static files"]
        Browser <-->|"HTTPS / API / SSE"| Nginx
    end

    %% Main application
    subgraph Backend["Backend Application"]
        API["FastAPI"]
        Engine["Analysis Engine<br/>LangGraph / LangChain"]
        API --> Engine
    end

    Nginx -->|"/api/"| API

    %% Data management
    subgraph DataManagement["Data Management"]
        Sync["Data Sync Job"]
    end

    %% Storage
    subgraph Data["Data Storage"]
        AppDB[("Application PostgreSQL<br/>Accounts, quotas, analyses<br/>and local datasets")]
        Redis[("Redis<br/>Sessions and temporary state")]

        subgraph FileStorage["Application File Storage"]
            Artifacts[("Analysis artifacts")]
            Workspaces[("Notebook workspaces")]
        end
    end

    %% Identity
    subgraph Identity["Identity"]
        Keycloak["Keycloak"]
        IdentityDB[("Identity PostgreSQL")]
        Keycloak <--> IdentityDB
    end

    %% Notebooks
    subgraph Notebooks["Interactive Notebooks"]
        Hub["JupyterHub"]
        HubState[("Hub persistent state")]
        Notebook["User notebook servers"]
        Hub <--> HubState
        Hub --> Notebook
    end

    %% External services
    subgraph External["External Services"]
        Providers["Data Provider API"]
        Models["Language Model Provider"]
        LangSmith["LangSmith<br/>Optional"]
    end

    %% Application data flows
    API <-->|"Application data"| AppDB
    API <-->|"Temporary state"| Redis
    API <-->|"Read / write"| Artifacts
    API <-->|"Workspace management"| Workspaces
    API <-->|"Authentication / authorization"| Keycloak
    API <-->|"Runtime management"| Hub

    %% Analysis engine flows
    Engine -->|"Read datasets"| AppDB
    Engine <-->|"Data retrieval"| Providers
    Engine <-->|"Inference"| Models
    Engine -.->|"Tracing"| LangSmith

    %% Synchronization flows
    Sync <-->|"Read / update datasets"| AppDB
    Sync <-->|"Data retrieval"| Providers

    %% Notebook and authentication flows
    Nginx -->|"/auth/"| Keycloak
    Nginx -->|"/jupyter/"| Hub
    Hub <-->|"OIDC"| Keycloak
    Notebook <-->|"Assigned workspace"| Workspaces
```

The diagram presents the main logical interactions of the production Compose.

Local datasets reside in the application PostgreSQL database, not in a separate
service. Analysis artifacts and notebook workspaces are different areas of
application file storage. Notebook servers receive access to their assigned
user workspace, not the artifact directory as a whole.

## Service Responsibilities

| Component | Responsibility |
|---|---|
| **React frontend** | Runs in the browser, provides the conversation and analysis interface, and renders results, visualizations and progress. |
| **Nginx** | Serves the built frontend and routes API, authentication and notebook traffic. In production, it terminates HTTPS after certificate activation. |
| **FastAPI backend** | Exposes the application API, manages access and sessions, coordinates analysis requests, and provides stored results and notebook access. |
| **Analysis engine** | Runs within the backend and uses LangGraph and LangChain to coordinate analysis capabilities and model calls. |
| **Data Sync Job** | Retrieves data from external providers and updates locally available datasets. |
| **Application PostgreSQL** | Stores application accounts, quotas, run and analysis metadata, and locally available datasets. |
| **Redis** | Supports authenticated sessions and, depending on configuration, conversation state and streamed events. |
| **Artifact and workspace storage** | Holds analysis files such as final tables, visualization specifications and notebooks, as well as notebook working copies. |
| **Keycloak and identity PostgreSQL** | Provide identity and OpenID Connect authentication. Identity data is separate from the application database. |
| **JupyterHub and notebook servers** | Manage on-demand individual notebook environments for authorized users when interactive notebooks are enabled. JupyterHub maintains its own persistent state. |
| **External data provider** | Supplies datasets to the analysis engine and the data synchronization job. |
| **Language model provider** | Receives inference requests from the backend's model integration. |
| **LangSmith** | Optionally receives traces when configured and successfully initialized. |

## Main Communication Flows

1. The browser requests the application from Nginx, receives its static files
   and runs React. React sends API requests through Nginx and receives
   progress and results through server-sent events (SSE).
2. Nginx routes `/api/` to FastAPI, `/auth/` to Keycloak and `/jupyter/` to
   JupyterHub. Notebook browser connections, including WebSockets, follow the
   JupyterHub route.
3. The backend invokes the embedded analysis engine. The engine reads configured
   local datasets from PostgreSQL or retrieves data directly from an external
   provider API; model requests go to the configured model provider.
4. The Data Sync Job retrieves data from external providers and updates the
corresponding local datasets in PostgreSQL.
5. The backend records application and analysis metadata in PostgreSQL and stores result artifacts as files. Redis supports sessions and can also hold conversation state and event streams. Some stores have in-memory alternatives depending on configuration.
6. Keycloak handles sign-in through OpenID Connect; the application also supports anonymous sessions. For interactive notebooks, JupyterHub authenticates the user and checks application authorization before opening the corresponding workspace and server.
7. The backend sends trace information to LangSmith.

## Deployment and Configuration Considerations

- Docker Compose defines common services with development and production
  overrides. In development, Nginx proxies frontend requests to a separate
  Vite development server; the browser still runs the React application.
- In production, Nginx serves the built frontend. Before TLS activation it
  serves certificate challenges and a health endpoint, but returns an error
  for application routes. After activation it serves HTTPS and redirects
  ordinary HTTP requests to HTTPS. Certbot is a separate, on-demand tool for
  certificate management; see [production-tls.md](production-tls.md).
- PostgreSQL databases, Redis, application files and JupyterHub state use
  persistent volumes. Interactive notebooks and LangSmith tracing depend on
  configuration and service availability; the Compose stack enables the
  notebook runtime, whereas application settings also support disabling it.
- The identity migration is still being validated. This architecture is not
  a declaration of production readiness; deployment requires complete
  validation.

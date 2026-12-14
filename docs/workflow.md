# Analysis Workflow

Open Data Analyst transforms a natural-language question into one or more
analyses of public data, then presents a structured response with the available
results and visualizations. A LangGraph workflow coordinates specialized agents;
the system architecture is described separately in [architecture.md](architecture.md).

## General Workflow

```mermaid
flowchart TD
    Q["User query"] --> P["Request understanding and analysis planning"]
    P --> N{"Data analysis needed?"}
    N -->|"No"| Record
    N -->|"Yes: one or more analyses"| Discover["Dataset discovery and selection"]
    Discover --> Retrieve["Data retrieval and preparation<br/>local or remote"]
    Retrieve --> Available{"Any analysis has retrieved datasets?"}
    Available -->|"No"| Missing["Record missing analyses and reasons"]
    Available -->|"Yes"| Execute["Plan, validate and execute<br/>transformations and visualizations"]
    Execute --> Usable{"Any analysis produced usable visuals?"}
    Usable -->|"No"| Missing
    Usable -->|"Yes"| Summarize["Process results, compute indicators<br/>and summarize successful analyses"]
    Summarize --> Record["Capture and persist analysis results<br/>and failures"]
    Missing --> Record
    Record --> Response["Synthesize response<br/>from available results and failures"]
    Response --> Outcome{"What can be returned?"}
    Outcome -->|"All requested analyses available"| Complete["Complete response"]
    Outcome -->|"Some analyses unavailable"| Partial["Partial response with missing analyses"]
    Outcome -->|"No analysis available or needed"| Other["Explanation or help response"]
```

The planner identifies analysis and help requests, using conversation context
when available. Retrieval, analysis programming and summarization can run for
multiple analyses in parallel. At each consolidation point, successful
analyses continue while missing or failed analyses are tracked with a reason.
The diagram summarizes those per-analysis outcomes rather than depicting every
branch or retry.

The analysis programmer can inspect data, create and validate a structured
analysis program, execute it and retry after certain errors. Visualizations are
produced as part of this execution, before the summarizer computes indicators
and prepares reports. The recorder runs before response synthesis; persistence
is best-effort and a storage failure can leave results unavailable for later
consultation. A fatal workflow or response-generation error can also prevent
a final response.

## Data Discovery, Retrieval & Preparation

### Dataset Discovery

For each analysis, the retriever consults a dataset registry and scores candidate
datasets against the requested topics, dimensions, geographic coverage and
resolution, and time period and resolution. It selects a configured number of
candidates; selection depends on the coverage described in the registry and
does not guarantee that the data will answer the question.

### Data Access

- **Local data access:** when a dataset is configured for local storage and its
  metadata is present, the backend reads its local PostgreSQL copy.
- **Remote data access:** otherwise, the backend requests data from the
  configured external provider. The currently integrated provider is
  INSEE/Mélodi. A missing local copy triggers remote access; this is not a
  guarantee of automatic recovery from a local database error.

Local copies and their metadata must already have been configured and loaded;
their freshness is not checked by this choice during an analysis.

### Data Preparation

At retrieval time, the system builds filters from the requested geographic and
temporal coverage and dataset schema, then adapts them to the local database or
provider. It intersects requested and available periods, selects compatible
temporal resolutions and geographic levels, and uses the geographic hierarchy
to resolve relevant territories where possible. Remote data is normalized on
loading; local copies are already normalized.

After loading, geographic datasets can be enriched with hierarchy dimensions
and available geometry from the geographic reference. The programmer can
inspect schemas, profiles and values, then select variables, filter, reshape,
join or aggregate data for the requested analysis. Compatible finer temporal
resolutions can be selected, but choosing a resolution does **not** by itself
guarantee automatic aggregation to the requested granularity. Coverage,
reference data and supported operations constrain the result.


## Analytical Execution & Visualization

The analysis programmer builds and validates an executable program for each
analysis. Supported operations include:

- Filtering rows and selecting, creating, converting or renaming columns;
  handling missing values and reshaping data.
- Grouping and aggregating, sorting, joining or concatenating datasets, and
  computing statistics such as counts, sums, means and medians.
- Temporal comparisons, including percentage change, and geographic analysis
  using available territory dimensions and geometry.

Executed programs can produce Vega-Lite visualizations, including line, bar,
area and scatter charts, histograms, box plots, heatmaps, pie charts,
choropleth maps and point maps. Tables associated with visuals can also be
explored. Map output depends on suitable geographic data and geometry. The
summarizer uses computed indicators and visual data to create an analysis
report; the final response combines available reports, sources, visual
components and any missing-analysis explanations.

## Result Persistence & Exploration

- Analysis records can include the report, status, sources, transformation
  history, indicators and references to artifacts. Final visual tables and
  visualization specifications are stored as files when available. A
  standalone notebook export can also include the data needed to reproduce
  the analysis; intermediate dataframes are not separately persisted.
- Owners can revisit saved analyses and inspect available visualizations,
  tables, sources and transformation history without rerunning the workflow.
  Access is scoped to the authenticated user or anonymous session.
- A generated notebook and a standalone export archive can be viewed or
  downloaded by the owner when export generation succeeds. The generated
  notebook is not pre-executed by the server.
- When interactive notebooks are enabled, an authenticated owner with an
  available export can open a working copy through JupyterHub. Anonymous
  sessions can view or download available exports but cannot run an
  interactive notebook.

Persistence and notebook export may fail independently of an otherwise
usable analysis; availability depends on the outcome and configuration.

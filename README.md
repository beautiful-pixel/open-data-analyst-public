# Open Data Analyst

Explore public data by asking questions in natural language.

Open Data Analyst helps users discover, analyse and visualize public
datasets without having to manually navigate data catalogues or write
analysis code. Ask a question, and the application identifies relevant
datasets, prepares the data and presents the available results.

## Demo

See Open Data Analyst in action in this short demo (about one minute):

[Watch the demo](https://www.youtube.com/watch?v=jkjTtw_cSz8)

## What you can do

-   **Explore data with natural-language questions** --- describe the
    topic, territory and period you are interested in.
-   **Discover relevant datasets** --- the application searches
    available datasets based on the question and their metadata.
-   **Analyse data** --- filter, transform, compare and aggregate
    datasets to answer the question.
-   **Visualize results** --- generate charts, tables and, when suitable
    geographic data is available, maps.
-   **Review your analyses** --- access saved results, sources,
    indicators and transformation history when persistence is available.
-   **Export and explore further** --- generate notebooks and, when
    enabled and available, open them in an interactive environment.

Available results depend on dataset coverage, metadata and successful
data retrieval and processing.

## Example questions

Here are examples of questions that can be explored with the
application:

  -----------------------------------------------------------------------
  Topic                               Example question
  ----------------------------------- -----------------------------------
  Population trends                   How has the population of France
                                      changed over the last ten years?

  Regional comparison                 Which French regions have the
                                      largest populations?

  Unemployment trends                 How has the unemployment rate in
                                      France changed in recent years?
  -----------------------------------------------------------------------

These are illustrative examples, not guaranteed or pre-computed results.
The actual analysis depends on the data available for the requested
topic, territory and period.

## Data sources

The currently integrated data provider is **INSEE**, accessed through
its **Mélodi** API.

The application can retrieve data from the provider when needed and can
also use locally stored datasets. The availability and level of detail
vary by dataset.

## Project status

Open Data Analyst is under active development. Features, data coverage
and deployment availability may evolve as the project progresses.
Results should be checked against their sources and coverage before
being used for important decisions.

## Documentation

Technical documentation is available for contributors and developers:

-   [System architecture](docs/architecture.md) --- application components
    and how they interact.
-   [Analysis workflow](docs/workflow.md) --- how a natural-language request
    is processed into an analysis.

# Citi Bike BigQuery AI Data Agent

An AI-powered data analysis agent built using Google Agent Development Kit (ADK), Gemini and BigQuery Model Context Protocol (MCP). The agent analyses New York Citi Bike usage data to identify promising locations for coffee truck operations.

## 1. Project Introduction

The Citi Bike BigQuery AI Data Agent is a conversational data analyst that connects Google's Gemini models with BigQuery through the BigQuery MCP server.

It enables users to ask business questions in natural language, retrieve relevant Citi Bike usage data, analyse station-level demand and generate business recommendations.

The project demonstrates how generative AI, cloud data infrastructure and analytical reasoning can be combined to support location-based business decisions.

## 2. Business Problem

Selecting a location for a mobile coffee business requires understanding customer movement, demand patterns and the concentration of potential customers.

Citi Bike trip data provides useful indicators of station activity and commuter behaviour.

This project uses these indicators to evaluate potential coffee truck locations and rank stations according to a weighted scoring model.

## 3. Project Objectives

- Connect Gemini to BigQuery using the MCP protocol.
- Enable natural-language interaction with structured datasets.
- Analyse Citi Bike station activity and usage patterns.
- Identify locations with strong weekday morning demand.
- Rank stations using a weighted scoring methodology.
- Generate explainable, data-supported business recommendations.
- Support comparisons, visual analysis and what-if scenarios.

## 4. Key Features

### Natural-language data analysis
Ask questions about Citi Bike usage without manually writing SQL queries.

### BigQuery integration
Retrieve dataset information, inspect tables and execute read-only SQL queries through BigQuery MCP.

### Coffee truck location intelligence
Evaluate stations using morning demand, overall activity and subscriber activity.

### Weighted station ranking
Calculate a final score between 0 and 100 using three normalised performance measures.

### Comparative analysis
Compare stations and explain the differences in their demand patterns and component scores.

### What-if analysis
Change the scoring weights and recalculate station rankings based on alternative business priorities.

### Visual insights
Generate Markdown-based ranking visuals and comparison tables when requested.

### Business recommendations
Explain why a station ranks highly and what its demand patterns may indicate for a coffee business.

## 5. Analytical Methodology

The agent uses three factors to evaluate potential coffee truck locations.

| Scoring factor | Weight |
|---|---:|
| Morning weekday demand | 40% |
| Overall station activity | 30% |
| Subscriber activity | 30% |
| **Total** | **100%** |

### 5.1 Morning weekday demand

Measures Citi Bike trips occurring on weekdays between 6:00 AM and 9:59 AM.

The prescribed query conditions are:

- Hour: `EXTRACT(HOUR FROM starttime) BETWEEN 6 AND 9`
- Weekday: `EXTRACT(DAYOFWEEK FROM starttime) BETWEEN 2 AND 6`

### 5.2 Overall station activity

Measures total Citi Bike trip activity relevant to the analysis.

For station departures, the agent uses `start_station_name`.

When both arrivals and departures are requested, both must be calculated explicitly.

### 5.3 Subscriber activity

Measures trips associated with subscribers using:

`usertype = 'Subscriber'`

This condition is applied when the field is available and appropriate for the dataset.

### 5.4 Score calculation

Each component is normalised against the highest-performing eligible station.

**Morning Score**

`(Station Morning Demand / Maximum Morning Demand) × 100`

**Activity Score**

`(Station Activity / Maximum Station Activity) × 100`

**Subscriber Score**

`(Station Subscriber Activity / Maximum Subscriber Activity) × 100`

**Final Coffee Truck Score**

`(Morning Score × 0.40) + (Activity Score × 0.30) + (Subscriber Score × 0.30)`

The resulting score ranges from 0 to 100.

### 5.5 Recommendation logic

The agent explains:

- Why a station ranks highly.
- Which scoring component drives its ranking.
- What the underlying numbers indicate.
- What type of customer pattern the station represents.

Rankings are presented within the defined scoring model. Citywide or network-wide superiority is not claimed unless verified by the underlying query.

## 6. Data Source

**Dataset:** `bigquery-public-data.new_york_citibike`

**Platform:** Google BigQuery Public Datasets

The agent accesses the dataset through the BigQuery MCP endpoint:

`https://bigquery.googleapis.com/mcp`

The available MCP tools are:

- `get_dataset_info`
- `list_table_ids`
- `get_table_info`
- `execute_sql_readonly`

All configured BigQuery operations are read-only.

## 7. Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.11 | Runtime |
| Google ADK 2.4.0 | Agent framework |
| Gemini 3.6 Flash | Language model |
| BigQuery | Data warehouse |
| BigQuery MCP | Data access and tool integration |
| Google Cloud IAM | Authentication and permissions |
| Docker | Containerisation |
| Google Cloud Run | Application deployment |

## 8. System Architecture

The application follows this workflow:

1. The user submits a natural-language question.
2. The ADK agent interprets the request.
3. The agent selects an appropriate BigQuery MCP tool.
4. Google Cloud credentials authenticate the MCP request.
5. BigQuery retrieves the relevant public dataset information.
6. Gemini interprets the retrieved results.
7. The agent returns analysis, rankings and business recommendations.

### Architecture overview

```text
User
  |
  v
Google ADK Agent
  |
  v
Gemini 3.6 Flash
  |
  v
BigQuery MCP Toolset
  |
  v
Google Cloud Authentication (ADC)
  |
  v
Google BigQuery
  |
  v
Citi Bike Public Dataset
  |
  v
Analysis and Business Recommendations
```

## 9. Repository Structure

```text
citi-bike-bigquery-ai-agent/
│
├── README.md
├── Dockerfile
│
└── agents/
    └── data_agent/
        ├── __init__.py
        ├── agent.py
        ├── env.sh
        └── requirements.txt
```

### Important files

| File | Description |
|---|---|
| `agent.py` | Agent identity, instructions, authentication and MCP configuration |
| `__init__.py` | Python package initialisation |
| `requirements.txt` | Additional Python dependencies |
| `env.sh` | Google Cloud environment configuration |
| `Dockerfile` | Container build and application startup configuration |

## 10. Prerequisites

Before running the project, ensure you have:

- Python 3.11
- Google Cloud account and project
- Google Cloud CLI
- Google ADK
- Docker (for containerised execution)
- Access to BigQuery and the required Google Cloud APIs
- Appropriate Google Cloud IAM permissions
- Google Cloud Application Default Credentials

## 11. Setup and Installation

### Step 1: Clone the repository

```bash
git clone https://github.com/N0sAkA/citi-bike-bigquery-ai-agent.git

cd citi-bike-bigquery-ai-agent
```

### Step 2: Install Google ADK

```bash
pip install "google-adk[a2a]==2.4.0"
```

### Step 3: Install project dependencies

```bash
pip install -r agents/data_agent/requirements.txt
```

### Step 4: Configure Google Cloud

Authenticate using Application Default Credentials:

```bash
gcloud auth application-default login
```

Set the appropriate project:

```bash
gcloud config set project YOUR_GOOGLE_CLOUD_PROJECT
```

Configure the agent environment:

```bash
export GOOGLE_CLOUD_PROJECT="YOUR_GOOGLE_CLOUD_PROJECT"
export GOOGLE_GENAI_USE_ENTERPRISE="True"
export GOOGLE_CLOUD_LOCATION="global"
```

Ensure that the required Google Cloud APIs and IAM permissions are enabled.

## 12. Running the Application

From the repository root:

```bash
adk api_server \
  --with_ui \
  --port=8000 \
  --host=0.0.0.0 \
  --session_service_uri=memory:// \
  --artifact_service_uri=memory:// \
  ./agents
```

The application UI and API server will be available on port 8000.

## 13. Docker Configuration

The repository includes a Dockerfile based on Python 3.11 slim.

Build the container:

```bash
docker build -t citi-bike-ai-agent .
```

Run the container:

```bash
docker run -p 8000:8000 citi-bike-ai-agent
```

Ensure that the container has access to the required Google Cloud credentials and configuration before running it.

## 14. Original Cloud Run Deployment

The recovered production deployment used:

| Configuration | Value |
|---|---|
| Google Cloud project | `data-bigquery-507011` |
| Region | `us-central1` |
| Cloud Run service | `bq-data-agent` |
| Container port | `8000` |
| Memory | `512 MiB` |
| CPU | `1` |
| Runtime identity | Compute Engine default service account |

**Original deployment URL:**

https://bq-data-agent-312759205825.us-central1.run.app

The deployment details above describe the recovered deployment. They are not a guarantee that a fresh deployment will use identical infrastructure or permissions.

## 15. Security Considerations

- Authentication uses Google Application Default Credentials.
- No API keys or service account private keys should be committed to the repository.
- Use IAM roles with the minimum permissions required.
- Keep local credential files outside the repository.
- The configured BigQuery MCP tools are read-only.
- Do not expose authentication tokens or credentials in logs.
- Review environment configuration before deployment.

## 16. Limitations and Considerations

- Recommendations depend on the availability and quality of the underlying Citi Bike data.
- The scoring weights represent the project's chosen business priorities, not a universal measure of commercial suitability.
- Station activity is an indicator of potential demand, not direct evidence of coffee purchases.
- The default model prioritises weekday morning demand.
- Geographic diversity requires separate location-based interpretation.
- Rankings can change when alternative weights or analytical conditions are applied.

## 17. Future Enhancements

Potential improvements include:

- Incorporating weather and seasonal demand.
- Adding competitor coffee shop locations.
- Integrating pedestrian footfall data.
- Including rental and operating cost estimates.
- Introducing geographic clustering for multi-truck deployment.
- Comparing weekday and weekend demand patterns.
- Developing an interactive location intelligence dashboard.

## 18. Acknowledgements

- Google Cloud
- Google Agent Development Kit
- Google BigQuery
- Google Gemini
- Google Cloud BigQuery MCP
- Citi Bike public data

---

**Project:** Citi Bike BigQuery AI Data Agent
**Repository:** `citi-bike-bigquery-ai-agent`
**Owner:** `N0sAkA`
**Deployment platform:** Google Cloud Run

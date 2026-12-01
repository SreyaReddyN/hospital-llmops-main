# Hospital Chatbot - LLMOps with LangChain and Neo4J


## Table of Contents
- [Business scenario](#business-scenario)
- [Dataset](#dataset)
- [Chatbot Solution](#chatbot-solution)
- [Prompt Engineering](#prompt-engineering)
- [Local Deployment](#local-deployment-guide)


## Business scenario
A large hospital system is seeking to enhance its ability to dynamically interact with and analyze patient, visit, physician, hospital, and insurance payer data. The goal is to develop a solution that enables non-technical stakeholders to obtain real-time insights through natural language queries, eliminating the need for expertise in SQL or reliance on data analysts for report generation and dashboard creation.

The stakeholders require answers to two primary types of questions, each demanding a different approach in query processing:

1. **Objective Queries**: These involve straightforward, quantifiable data retrieval such as calculating the total amount billed to a specific insurance provider within a given year. For example, stakeholders might ask, "What was the total amount billed to Blue Cross Blue Shield in the fiscal year 2023?" This type of question can typically be answered using predefined SQL queries, but creating new queries for each unique or nuanced question can be time-consuming and inefficient.
2. **Subjective Analysis**: These questions pertain to qualitative assessments and require parsing through narrative data sources like patient feedback. For instance, stakeholders might inquire, "What are the common themes in patient feedback regarding the cleanliness of the facilities?" or "How do patients describe their interactions with medical staff?" These queries necessitate advanced natural language processing capabilities to analyze sentiment, themes, and patterns within unstructured text data, providing a range of plausible insights rather than a single objective answer.

## Dataset

The datasets cover various aspects of hospital operations including details about hospitals, physicians, insurance payers, patient visits, and reviews. Find more details [here](data/README.md).

### Hospital Data Graph

![](images/hospital_graph_1.png)

## Chatbot Solution

![](images/chatbot_solution.png)

To address the complex needs of the hospital's stakeholders, our solution incorporates a chatbot powered by an LLM agent, leveraging LangChain and Neo4J. This setup allows us to efficiently handle both structured and unstructured queries, enhancing the hospital's ability to interact with and analyze its data. The chatbot solution consists of three primary components:

1. **Objective Query Processor using Cypher Queries**:
    - For objective, data-specific queries, we utilize a Cypher Chain - an OpenAI model (gpt-4o-mini by default, configurable in `.env`) integrated within LangChain. This model takes user inputs in natural language and converts them into Cypher queries. These queries are directly run on Neo4J, a graph database that houses structured data about hospitals, physicians, patient visits, and more. This approach allows for rapid and accurate data retrieval without requiring stakeholders to learn SQL or other database querying languages.
2. **Semantic Analysis with Vector Search**:
    - For subjective analysis and semantic queries, we employ a vector search index built into Neo4J. This allows for advanced natural language processing directly on the graph. We store vector embeddings alongside the structured data in the knowledge graph. This integration enables stakeholders to perform semantic searches, such as understanding themes from patient feedback or analyzing sentiments about hospital services, directly through the chatbot.
3. **External Data Integration for Dynamic Information**:
    - Recognizing that not all required information resides within our internal databases, we integrate external data sources for real-time data retrieval. This component of the solution includes custom functions within LangChain that simulate dynamic information such as current wait times at various hospital locations or identify the facility with the shortest wait time. These functions simulate external API calls and are crucial for providing timely and relevant information to stakeholders.

## Prompt Engineering
Prompt engineering is an essential component of our chatbot solution, playing a pivotal role in maximizing the performance and accuracy of the LLM agent. This process involves the design and refinement of the prompts used to interact with the model, ensuring they are clear, specific, and well-aligned with the model's capabilities and training data. The prompt to generate Cypher queries is below:

<div style="overflow-y: scroll; height:200px;">

```text
Task:
Generate Cypher query for Neo4j graph database

Instructions:
Use only the provided relationship types and properties in the schema.
Do not use any other relationship types or properties that are not provided.

Schema:
{schema}

Note:
Do not include any explanations or apologies in your repsponses.
Do not respond to any questions that might ask anything other than for you to construct a Cypher statement.
Do not include any text expect the generated Cypher statement. 
Make sure the direction of the relationship is correct in your queries.
Make sure you alias both entities and relationships properly.
Do not run any queries that would add to or delete from the database.
Make sure to alias all statements that follow as with statement (e.g. WITH v as visit, c.billing_amount as billing_amount)
If you need to divide numbers, make sure to filter the denominator to be non zero.

Examples:
# who is the oldest patient and how old are they?
MATCH (p:Patient)
RETURN p.name AS oldest_patient,
        duration.between(date(p.dob), date()).years AS age

# which physician has billed the least to Cigna
MATCH (p:Payer) <- [c:COVERED_BY] - (v:Visit) - [t:TREATS] - (phy:Physician)
WHERE p.name = 'Cigna'
RETURN phy.name AS physician_name, SUM(c.billing_amount) AS total_billed
ORDER BY total_billed
LIMIT 1

# Which state had the largest percent increase in Cigna visits
# from 2022 to 2023?
MATCH (h:Hospital)<-[:AT]-(v:Visit)-[:COVERED_BY]->(p:Payer)
WHERE p.name = 'Cigna' AND v.admission_date >= '2022-01-01' AND
v.admission_date < '2024-01-01'
WITH h.state_name AS state, COUNT(v) AS visit_count,
     SUM(CASE WHEN v.admission_date >= '2022-01-01' AND
     v.admission_date < '2023-01-01' THEN 1 ELSE 0 END) AS count_2022,
     SUM(CASE WHEN v.admission_date >= '2023-01-01' AND
     v.admission_date < '2024-01-01' THEN 1 ELSE 0 END) AS count_2023
WITH state, visit_count, count_2022, count_2023,
     (toFloat(count_2023) - toFloat(count_2022)) / toFloat(count_2022) * 100
     AS percent_increase
RETURN state, percent_increase
ORDER BY percent_increase DESC
LIMIT 1

# How many non-emergency patients in North Carolina have written reviews?
match (r:Review)<-[:WRITES]-(v:Visit)-[:AT]->(h:Hospital)
where h.state_name = 'NC' and v.admission_type <> 'Emergency'
return count(*)

String category values:
Test results are on of: 'Inconclusive', 'Normal', 'Abnormal'
Visit statuses are one of: 'OPEN', 'DISCHARGED'
Admission Types are one of: 'Elective', 'Emergency', 'Urgent'
Payer names are one of: 'Cigna', 'Blue Cross', 'UnitedHealthcare', 'Medicaid', 'Aetna'

A visit is considered open if its status is 'OPEN' and the discharge date is missing.

Use abbreviations when filtering on hospital states (e.g. "Texas" is "TX", "Colorado" is "CO", "North Carolina" is "NC", "Florida" is "FL", "Georgia" is "GA, etc.)

Make sure to use IS NULL or IS NOT NULL when analyzing missing properties.
Never return embedding properties in your queries. You must never include the statement "GROUP BY" in your query. 
Make sure to alias all statements that follow as with statement (e.g. WITH v as visit, c.billing_amount as
billing_amount)

The question is:
{question}

```
</div>

## Local Deployment Guide

**You need:** [Docker Desktop](https://www.docker.com/products/docker-desktop/) (running) and an [OpenAI API key](https://platform.openai.com/api-keys) with a little credit on it. That's all: Neo4j runs in a container.

```bash
# 1. Get the code
git clone https://github.com/SreyaReddyN/hospital-llmops-main.git
cd hospital-llmops-main

# 2. Create your .env and paste your OpenAI key into it
cp .env.example .env        # Windows PowerShell: copy .env.example .env
#    then open .env and set OPENAI_API_KEY=sk-...

# 3. Build and start everything
docker compose up --build
```

What happens, in order:
1. **neo4j** starts (first run downloads the image and the APOC plugin, which takes a minute).
2. **data-upload** loads the six CSVs from `./data` into the graph, then exits with code 0. That's expected.
3. **chatbot-backend** starts. On first start it embeds all ~1,000 reviews with OpenAI (about 30–60 s, costs a fraction of a cent), then logs `Uvicorn running on http://0.0.0.0:8000`.
4. **chatbot-frontend** starts.

Then open:
| What | URL |
|---|---|
| Chatbot UI | http://localhost:8501 |
| Backend API docs (try the endpoint here) | http://localhost:8000/docs |
| Neo4j Browser (login with the credentials in `.env`) | http://localhost:7474 |

Try: *"Which physician has treated the most patients covered by Cigna?"*, *"What are patients saying about the nursing staff at Castaneda-Hardy?"*, *"Which hospital has the shortest wait time?"*

Stop with `Ctrl+C`, then `docker compose down`. Add `-v` (`docker compose down -v`) to also wipe the database.

### Troubleshooting
- **Backend log says `AuthenticationError` / `401`:** the `OPENAI_API_KEY` in `.env` is wrong or out of credit.
- **`model_not_found`:** change the `HOSPITAL_*_MODEL` values in `.env` to a model your key can use.
- **Changed `.env`?** Run `docker compose up --build` again. If you changed `NEO4J_PASSWORD` after the first run, also run `docker compose down -v` first.
- **Port already in use:** something else is on 8000/8501/7474/7687; stop it or change the left-hand port in `docker-compose.yml`.

### Using Neo4j AuraDB instead
Create a free instance at https://neo4j.com/cloud/aura/, then in `.env` swap the Neo4j and CSV settings for the commented AuraDB block (Aura can't read local files, so the CSVs load from GitHub). Then delete the `neo4j` service, and the `depends_on: neo4j` block under `data-upload`, from `docker-compose.yml`.

---
#### Acknowledgements
Special thanks to [Harrison Hoffman](https://www.linkedin.com/in/harrison-f-hoffman/) for his excellent guide and insights.

# Medium Vector Search Pipeline

An Apache Airflow pipeline that turns a dataset of Medium articles into a semantic search engine. It embeds each article's title and subtitle with a Sentence Transformers model and loads the vectors into a Pinecone index, so articles can be found by meaning instead of exact keywords.

Built for DATA 226 at San José State University.

## How it works

The DAG `Medium_to_Pinecone` runs weekly and has five tasks:

1. **download_data**: downloads the Medium articles CSV and checks the line count.
2. **preprocess_data**: cleans the title and subtitle fields, combines them into searchable text, and assigns an ID to each article.
3. **create_pinecone_index**: creates (or recreates) a serverless Pinecone index with 384 dimensions and dot-product similarity.
4. **generate_embeddings_and_upsert**: embeds the text with `all-MiniLM-L6-v2` and upserts the vectors to Pinecone in batches of 100 to keep memory use low.
5. **test_search_query**: runs a sample query ("what is ethics in AI") and prints the top 5 matching articles with their similarity scores.

```
download_data -> preprocess_data ----------------------\
                                                        -> generate_embeddings_and_upsert -> test_search_query
create_pinecone_index ---------------------------------/
```

## Tech stack

- Apache Airflow (TaskFlow API), run with Docker Compose
- Python and pandas
- Sentence Transformers (`all-MiniLM-L6-v2`)
- Pinecone (serverless vector database)

## Running it

1. Start Airflow with the included `docker-compose.yaml`:
   ```
   docker compose up
   ```
2. In the Airflow UI, go to **Admin > Variables** and add a variable named `pinecone_api_key` with your Pinecone API key.
3. Make sure the Airflow environment has the `sentence-transformers` and `pinecone` Python packages installed.
4. Trigger the `Medium_to_Pinecone` DAG. The search results from the test query appear in the logs of the last task.

## Repository structure

```
dags/
  build_pinecone_search.py   # the Airflow DAG
docker-compose.yaml          # local Airflow setup
```

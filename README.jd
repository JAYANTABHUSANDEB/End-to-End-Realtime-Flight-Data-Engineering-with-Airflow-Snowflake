# End-to-End Flight Data Engineering with Airflow and Snowflake

This project overview documents a scheduled flight-data pipeline that collects aircraft-state snapshots from the OpenSky Network, transforms them into country-level metrics, and loads the results into Snowflake for SQL reporting. The reference Airflow DAG runs every 30 minutes with catchup disabled.

## Data flow

| Stage | Processing | Output |
| --- | --- | --- |
| Bronze | Fetch aircraft states from the OpenSky API and persist the response. | Timestamped JSON snapshot |
| Silver | Parse the state vectors and keep aircraft ID, origin country, velocity, and on-ground status. | Normalized CSV |
| Gold | Group records by origin country and calculate observation count, mean velocity, and on-ground count. | Country-level CSV |
| Snowflake | Merge each aggregate into `FLIGHTS.FLIGHTS_SCHEMA.FLIGHT_TABLE` by Airflow window start and origin country. | Queryable historical table |

Airflow orchestrates the four tasks and passes file paths between them through XCom. The reference Docker Compose configuration uses PostgreSQL for Airflow metadata and mounts shared directories for the intermediate files.

## Reporting

The upstream documentation describes rankings by country, average velocity comparisons, counts of countries represented, and historical flight activity trends. The `total_flights` field counts aircraft-state rows within a snapshot. Summing it over several windows counts observations and can include the same aircraft more than once. Origin country comes from the aircraft state record and describes the country associated with the aircraft identifier.

## Source and setup

The original pipeline scripts, Docker Compose configuration, and example Snowflake SQL are maintained in the upstream repository by **data-guru0**. This repository includes the supplied pipeline files and an overview of the implementation. [Upstream source at the reviewed commit](https://github.com/data-guru0/AIRFLOW-SNOWFLAKE-PROJECT/tree/2b457b58712fbebddc722aaee87ebeab688bdf93)

- [Repository setup notes](DOCUMENTATION.md)
- [Airflow DAG](https://github.com/data-guru0/AIRFLOW-SNOWFLAKE-PROJECT/tree/2b457b58712fbebddc722aaee87ebeab688bdf93/dags/flight-pipeline.py)
- [Setup notes and reporting queries](https://github.com/data-guru0/AIRFLOW-SNOWFLAKE-PROJECT/tree/2b457b58712fbebddc722aaee87ebeab688bdf93/DOCUMENTATION.md)
- [OpenSky REST API documentation](https://openskynetwork.github.io/opensky-api/rest.html)

The upstream Snowflake loader expects an Airflow connection named `flight_snowflake`. Running the reference implementation requires an Airflow environment with the Python dependencies, access to OpenSky, and a Snowflake account with permission to create or write to the destination table.

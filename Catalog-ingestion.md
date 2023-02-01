# From a raw catalog to Retail Search

<img width="1519" alt="image" src="https://user-images.githubusercontent.com/47819159/209935867-1396553d-2038-44b8-883a-2df6b67e6088.png">

This demo shows an end-to-end catalog ingestion for [Retail Search](https://cloud.google.com/blog/topics/developers-practitioners/recommendations-ai-data-ingestion). Starting with a raw catalog from an [open dataset (BestBuy)](https://github.com/BestBuyAPIs/open-data-set), the catalog will be transformed to follow the [Retail Search schema](https://cloud.google.com/retail/docs/catalog#schema) and then it will be ingested. Moreover, an example of how the quality of the catalog can be assessed will be given. Finally, the whole procedure will be evaluated, using Retail Search with the given catalog.

The following Google Cloud products are used in this demo:
- [Vertex AI Workbench](https://cloud.google.com/vertex-ai/docs/workbench/introduction)
- [BigQuery](https://cloud.google.com/bigquery?utm_source=google&utm_medium=cpc&utm_campaign=emea-es-all-en-dr-bkws-all-all-trial-e-gcp-1011340&utm_content=text-ad-none-any-dev_c-cre_574561258287-adgp_Hybrid%20%7C%20BKWS%20-%20EXA%20%7C%20Txt%20~%20Data%20Analytics%20~%20BigQuery%23v1-kwid_43700072692462273-kwd-47616965283-userloc_1005530&utm_term=kw_bigquery-net_g-plac_&gclid=CjwKCAiAkrWdBhBkEiwAZ9cdcO3wqTeHA2RJRRK60ar8J6j_5bmIWuKyuio1HzoeBJaYhdNbvFa_mRoCwH4QAvD_BwE&gclsrc=aw.ds)
- [Cloud Storage](https://cloud.google.com/storage)
- [Retail Search](https://cloud.google.com/solutions/retail-product-discovery)

**Next steps:**
Once the catalog is ingested, you can proceed to the [ecommerce prototype demo](https://github.com/jmugicagonz/google-cloud-product-discovery-demo/wiki/Ecommerce-website-prototype), where you'll find reusable assets to build an ecommerce prototype with your given catalog.


## 1. Getting the catalog

The first step is getting a raw catalog in one of the common formats (e.g., CSV, JSON). In this case, we will download the [products.json.gz](https://github.com/BestBuyAPIs/open-data-set/blob/master/products.json.gz) file, which comes in JSON format.

## 2. Preparing the catalog for ingestion in BigQuery

In order to ingest your catalog in BigQuery, we first need to create a [dataset](https://cloud.google.com/bigquery/docs/datasets). Once created, we need to create a table inside the dataset, containing our catalog. For this table, we can use either directly upload our catalog or first upload it to [Cloud Storage](https://cloud.google.com/storage) and then imported to BigQuery.

The format of the catalog can be CSV, JSONL, AVRO, Parquet, etc. (Refer to the [documentation](https://cloud.google.com/bigquery/docs/loading-data#batch_loading) for a complete list)

In this case, our format is JSON, and we will transform it to JSONL.

For the sake of commodity, and in order to make some preliminar transformations, we will use Python. These transformations will ease the process of fitting this catalog to the Retail Search schema. For this process, a managed Jupyter notebook will be [deployed](https://cloud.google.com/vertex-ai/docs/workbench/managed/create-instance) in [Vertex AI Workbench](https://cloud.google.com/vertex-ai/docs/workbench/introduction).

The process followed to get a JSONL from a JSON is described in this [thread](https://stackoverflow.com/questions/51300674/converting-json-into-newline-delimited-json-in-python/51301075#51301075).

An [Jupyter notebook](https://github.com/jmugicagonz/google-cloud-product-discovery-demo/blob/main/catalog-ingestion/RawCatalogToBQ.ipynb) has been created for an easier replication of this process.

Once this process has been completed, the catalog can be imported into BigQuery, with the schema -> autodetect.

## 3. Assessing catalog quality

Once the catalog has been ingested into BigQuery, its quality must be assessed. The catalog quality will be crucial for a right functioning of Retail Search. The purpose of this demo is not to assess quality aspects as a complete description for every product or the right categorisation. Thus, some basic aspects for a correct functioning will be exposed.

An example of SQL queries for this quality assessment and some basic SQL transformations can be found in the [catalogQuality.sql](https://github.com/jmugicagonz/google-cloud-product-discovery-demo/blob/main/catalog-ingestion/catalogQuality.sql) file.

In a nutshell, we make sure that every product has an unique id and a title (minimal fields [required](https://cloud.google.com/retail/docs/catalog#required-fields) for each product).

## 4. Fitting the catalog in the Retail API schema

The next step is to transform the catalog in BigQuery so it fits the [Retail API schema](https://cloud.google.com/retail/docs/catalog#expandable-1).

To achieve this step, the new table must be created [specifying a schema](https://cloud.google.com/bigquery/docs/schemas).

We have built [template example](https://github.com/jmugicagonz/google-cloud-product-discovery-demo/blob/main/catalog-ingestion/templateSchemaMapping.sql) of a schema definition and mapping of fields from a source. It can be used for inspiration.

Moreover, for this open dataset example, we also provide an example of [query](https://github.com/jmugicagonz/google-cloud-product-discovery-demo/blob/main/catalog-ingestion/schemaMappingExample.sql) that creates a table with the right schema and maps each of the fields from the source table to those in the destination table.

A detailed explanation of each of the catalog fields can be found in the [documentation](https://cloud.google.com/retail/docs/reference/rest/v2/projects.locations.catalogs.branches.products). An example of the product with the minimum required fields and a complete object can also be found in the [documentation](https://cloud.google.com/retail/docs/upload-catalog#json-format).

## 5. Ingestion of the catalog in Retail Search

Once the table is created in BigQuery, it can be [ingested]((https://cloud.google.com/retail/docs/upload-catalog#bq)) into the Retail API. If the catalog branch you're ingesting the catalog into already contains data, remember to [purge](https://cloud.google.com/retail/docs/upload-catalog#purge) it first. To ingest it, you can do it directly in the Retail AI console (in the Data part).
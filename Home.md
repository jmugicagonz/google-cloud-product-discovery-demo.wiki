# Google Cloud Product Discovery Demo

This repo contains reusable assets for an easier prototyping of [Google Cloud Retail Product Discovery](https://cloud.google.com/solutions/retail-product-discovery). Moreover, it will smooth customers' adoption of the Product Discovery suite.

The idea of this repo is to keep adding more assets to cover all the suite (Retail Search, Recommendations AI, Product Vision Search) covering generic use cases.

This repo is currently composed of two main parts. These two parts are connected, showcasing how a customer can begin with a raw catalog and have a functional website with Retail Search implemented.

## 1. [Catalog Ingestion Demo](https://github.com/jmugicagonz/google-cloud-product-discovery-demo/wiki/Catalog-ingestion)

This demo shows an end-to-end catalog ingestion for [Retail Search](https://cloud.google.com/blog/topics/developers-practitioners/recommendations-ai-data-ingestion). Starting with a raw catalog from an [open dataset (BestBuy)](https://github.com/BestBuyAPIs/open-data-set), the catalog will be transformed to follow the [Retail Search schema](https://cloud.google.com/retail/docs/catalog#schema) and then it will be ingested. Moreover, an example of how the quality of the catalog can be assessed will be given. Finally, the whole procedure will be evaluated, using Retail Search with the given catalog.

<img width="1519" alt="image" src="https://user-images.githubusercontent.com/47819159/209935867-1396553d-2038-44b8-883a-2df6b67e6088.png">

## 2. [Ecommerce Website Demo](https://github.com/jmugicagonz/google-cloud-product-discovery-demo/wiki/Ecommerce-website-prototype)

This demo shows how the [Retail API](https://cloud.google.com/retail/docs/reference/rest) can be implemented in an ecommerce website, connecting customers' custom front-end to Retail API as a back-end.

![ecommerceWebsite](https://user-images.githubusercontent.com/47819159/209982246-249d8987-c195-4f1d-a3d2-10058e91e66b.jpg)


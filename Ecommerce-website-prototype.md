# Prototype of an ecommerce website

![ecommerceWebsite](https://user-images.githubusercontent.com/47819159/209982246-249d8987-c195-4f1d-a3d2-10058e91e66b.jpg)

This demo shows how the [Retail API](https://cloud.google.com/retail/docs/reference/rest) can be implemented in an ecommerce website, connecting customers' custom front-end to Retail API as a back-end.

The following Google Cloud products are used in this demo:
* [Retail API](https://cloud.google.com/retail/docs/reference/rest)
* [Cloud Build](https://cloud.google.com/build)
* [Artifact Registry](https://cloud.google.com/artifact-registry)
* [Cloud Run](https://cloud.google.com/run)

Moreover, to containerise the application with Cloud Build, [Docker](https://www.docker.com/) is used.

In order to develop the demo website, the following technologies have been used:
* [Reactjs](https://reactjs.org/)
* [Nextjs](https://nextjs.org/)
* [MUI](https://mui.com/)

## How to use the prototype

This prototype contains the structure to demo the use of Retail Search (already included) and other Product Discovery products (Recommendations AI and Product Vision Search) or any other functionality you can imagine. Customising the front-end with Nextjs and MUI or other components and connecting it to Google Cloud or other backends, you have a structure ready to be containerised and deployed in Cloud Run to show and share you prototype.

You can either clone the repository and customise the code or contribute to this repo by adding new functionalities (e.g., Recommendations AI, Product Vision Search).

In order to use it, you need to have a catalog already uploaded to the Retail API inside your project. If you do not have a catalog to the Retail API, refer to the [Catalog Ingestion Demo](https://github.com/jmugicagonz/google-cloud-product-discovery-demo/wiki/Catalog-ingestion).

Once you have a catalog uploaded, you can deploy this demo, query for products in the search bar and check the results! More functions are to come, this is just the beginning but we wanted to provide a solid structure to build on top of it!

**In order to use and deploy the prototype, follow these steps**:

### 1. Install the gcloud CLI

You need to install the gcloud CLI with this [guide](https://cloud.google.com/sdk/docs/install) to: 
* Access the [Google Cloud APIs](https://cloud.google.com/apis/docs/overview).
* Use the `gcloud` commands to build and deploy the container in Cloud Run. Moreover, it will be necessary to get an authentication token if the first two authentication methods that we'll see don't work.

### 2a. How to deploy the demo website in a local server

First, run the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `pages/index.js`. The page auto-updates as you edit the file.

You can also build the project and run it as a production server

```bash
npm run build
npm start
```
Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

#### Authentication when using a local server

When deploying the website on a local server, the authentication with the Google Client Libraries is automatically handled by the [Google Cloud CLI](https://cloud.google.com/sdk/gcloud)

### 2b. How to deploy the demo website in Cloud Run


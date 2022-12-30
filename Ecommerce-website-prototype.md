# Prototype of an ecommerce website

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

## How to build on top of the demo website

## How to deploy the demo website locally

First, run the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `pages/index.js`. The page auto-updates as you edit the file.

[API routes](https://nextjs.org/docs/api-routes/introduction) can be accessed on [http://localhost:3000/api/hello](http://localhost:3000/api/hello). This endpoint can be edited in `pages/api/hello.js`.

The `pages/api` directory is mapped to `/api/*`. Files in this directory are treated as [API routes](https://nextjs.org/docs/api-routes/introduction) instead of React pages.

You can also build the project and run it as a production server

```bash
npm run build
npm start
```
Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.


## How to deploy the demo website in Cloud Run


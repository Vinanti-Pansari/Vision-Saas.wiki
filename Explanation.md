# Explanation

## Overview

The system has two parts:

1. **Client:** a static HTML form (`public/index.html`) that uploads an image from the browser.
2. **Server:** a Node.js + Express program (`server.js`) that receives the image, sends it to the Google Cloud Vision labeling service, and returns an HTML page with the detected labels.

The server is deployed to Google App Engine (Standard environment).

```
Browser form --(POST /upload, multipart/form-data)--> Express + multer
   --> Cloud Vision labelDetection (client library) --> label annotations
   --> HTML response (image + label list) --> Browser
```

## Repository layout

```
app.yaml          App Engine config (runtime)
package.json      Dependencies and start script
server.js         Express server + Vision call
public/index.html Client upload form
```

## Client: `public/index.html`

- A form with `action="/upload"`, `method="POST"` and `enctype="multipart/form-data"`. This encoding is required for file uploads.
- `<input type="file" name="pic" accept="image/*" required>`. The field name `pic` must match the server's `upload.single('pic')`.
- A small script shows a preview of the chosen image, hides the drop area once an image is selected, and offers an "Upload a different image" button. It also disables the submit button while the request runs.

## Server: `server.js`

**Dependencies**
- `express`: web server and routing
- `multer`: parses `multipart/form-data` uploads
- `@google-cloud/vision`: the official Cloud Vision client library (used instead of the REST API)

**Static form.** `app.use(express.static('public'))` serves `index.html` at `/`.

**Receiving the image.** `multer` is configured with `memoryStorage()`, so the file is kept in memory as `req.file.buffer` (App Engine needs no disk writes). Limits: 10 MB per file, and a `fileFilter` rejects anything whose MIME type does not start with `image/`.

**Calling Vision.** The route `POST /upload` runs `upload.single('pic')`, then:

```js
const [result] = await client.labelDetection({
  image: { content: req.file.buffer },
  maxResults: 15,
});
const labels = result.labelAnnotations || [];
```

`client` is `new vision.ImageAnnotatorClient()`. Each annotation has a `description` (label text) and a `score` (confidence from 0 to 1).

**Building the HTML response.** The server returns a full HTML page containing the uploaded image (as a base64 data URI), then one entry per label showing its rank, name, a confidence bar, and the percentage (`score * 100`). All text from the file name and API is passed through an `escapeHtml()` function to prevent HTML injection.

**Error handling**
- No file uploaded: HTTP 400 page.
- Vision API failure: HTTP 500 page showing the error message.
- Upload errors from multer (wrong file type, file too large): an error-handling middleware returns a 400 page.

**Port.** The server listens on `process.env.PORT || 8080`. App Engine sets `PORT` automatically.

## Authentication to Vision

No key file is stored in the repository. On App Engine the client library uses Application Default Credentials, which resolve to the project's default App Engine service account (`vision-saas@appspot.gserviceaccount.com`). The Cloud Vision API only needs to be enabled on the project.

## Deployment to Google App Engine

1. Created a Google Cloud project (`vision-saas`) and enabled billing.
2. Installed and signed in to the gcloud CLI, and set the project:
   ```
   gcloud auth login
   gcloud config set project vision-saas
   ```
3. Enabled the required APIs:
   ```
   gcloud services enable vision.googleapis.com appengine.googleapis.com cloudbuild.googleapis.com
   ```
4. Created the App Engine application (one time, region is permanent):
   ```
   gcloud app create --region=us-west2
   ```
5. Added `app.yaml` with the Node.js runtime. The first attempt with `nodejs20` was rejected because that runtime is end of support, so the file now uses a current runtime (`nodejs24`).
6. Deployed from the project root:
   ```
   gcloud app deploy
   ```
7. Verified the live app: https://vision-saas.wl.r.appspot.com

App Engine runs `npm install` from `package.json` and starts the app with `npm start` (`node server.js`).

## Run locally

```
npm install
gcloud auth application-default login
npm start
```
Then open http://localhost:8080.

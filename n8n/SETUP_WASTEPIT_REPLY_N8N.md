# LINE `wastepit` Reply Setup

This replaces automatic LINE Push with a free Reply message. The web app saves the latest result and layout image to Firebase. A user then sends `wastepit` in the approved LINE group, and n8n replies immediately with the latest result.

## One-time Firebase Storage rule

In Firebase Console for project `rdf-stock`, open **Storage > Rules** and publish:

```js
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /rdfStockReports/{allPaths=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

The app uses Firebase Anonymous Auth, so operators can save the generated image without exposing a service-account key in the browser.

## Import and connect n8n

1. Deactivate the old workflow named `LINE RDF Group Registration`. It already owns the webhook path `line-rdf-register`.
2. Import [n8n_line_wastepit_reply_workflow.json](n8n_line_wastepit_reply_workflow.json).
3. Open **Get latest RDF from Firebase**. Create/select a **Google Cloud Firestore OAuth2** credential, sign in with an account that can read the `rdf-stock` Firebase project, then save the node.
4. Open **Reply to LINE** and select the existing LINE Channel Access Token credential (`Bearer Auth account 13`).
5. Activate the workflow.
6. Keep the existing LINE Developers webhook URL as `https://n8n.scgp.app/webhook/line-rdf-register` and keep **Use webhook** enabled.

## How to use

1. In the RDF web app, complete all 12 zones and press **บันทึกผลล่าสุด**.
2. Wait for the confirmation that the layout image and result were saved.
3. In the BP Energy 2 supervisor LINE group, send `wastepit`. `WASTEPIT`, `WastePit`, and extra spaces work too.
4. n8n uses that incoming event's one-time Reply Token, reads `rdfStockLatest/bp-energy-2-supervisor`, and replies with the latest stock and layout image.

No LINE Push call is used in this workflow. The reply must start from a LINE group message and be sent immediately by n8n; otherwise a Reply Token expires.

# Azure contact form app: a Commvault Cloud Rewind demo

In August 2025 I was a sales engineering intern at Commvault. I built this simple three-tier web app on Microsoft Azure so we could show a client how Commvault Cloud Rewind brings a cloud app back after an attack.

| | |
|---|---|
| **My role** | Built and deployed the app, then ran the recovery with a coworker |
| **Coworker's role** | Attacked the app with malware, then ran the recovery with me |
| **Result** | The app went from down to fully working in about five minutes |
| **Audience** | A prospective client interested in Cloud Rewind |
| **Stack** | Azure Static Web Apps, Azure App Service, Azure SQL, Node.js, Express, GitHub Actions |

## The app

```mermaid
flowchart LR
    U[Visitor] --> F[Contact form<br/>Azure Static Web Apps]
    F -->|POST /api/contacts| A[Node.js + Express API<br/>Azure App Service]
    A --> D[(Azure SQL Database<br/>Contacts table)]
```

- **Front end:** a contact form in HTML and JavaScript, hosted on Azure Static Web Apps. Code: [contactform-frontend](https://github.com/danielgampel/contactform-frontend)
- **Logic layer:** a Node.js and Express API on Azure App Service. It takes each form submission and saves it to the database. Code: this repo
- **Data layer:** an Azure SQL database with a Contacts table (name, email, phone)

Both parts deploy automatically from GitHub with GitHub Actions. The database connection string is stored in Azure's app settings, not in the code.

## The demo

1. I built and deployed the app.
2. A coworker attacked it with malware, and the app went down and became unusable.
3. Together we used Commvault Cloud Rewind to roll the Azure environment back to a point in time when it was healthy and safe.
4. The app was back up in about five minutes.

We ran this demo for a client who was interested in the service.

The app ran in Commvault's Azure account, so this repo is the code, not a live site.

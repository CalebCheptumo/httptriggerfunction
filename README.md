# httptriggerfunction

Local Azure Functions (HTTP trigger) project for experimentation.

## Prerequisites

- Node.js LTS (v18+ recommended)
- Azure Functions Core Tools (v4)
  - Install: https://learn.microsoft.com/azure/azure-functions/functions-run-local

## Install dependencies
```bash
npm install
```

## Run locally
```bash
# start the Functions runtime
func host start
# or with npm script if defined
# npm start
```

## HTTP trigger example
Default sample function is available at:
```
GET http://localhost:7071/api/HttpExample
```

## Project structure
```
src/
  functions/
    HttpExample.js
host.json
local.settings.json (local only, do NOT commit)
```

## Notes
- Do not commit `local.settings.json` (contains local secrets/settings).
- Add new functions with:
```bash
func new --name MyHttp --template "HTTP trigger" --language JavaScript
```

## Deploy (manual, optional)
You can publish to Azure from your local machine:
```bash
func azure functionapp publish <your-function-app-name>
```
Refer to docs for CI/CD: https://learn.microsoft.com/azure/azure-functions/functions-continuous-deployment

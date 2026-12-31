# CV Project

The start of a website for creating and managing a CV: add, edit and delete its entries in the
browser.

**Status: an unfinished starter from June 2020.** Both apps are set up and run, but they still show
their template pages. None of the CV features are built yet. See
[What's unfinished](#whats-unfinished).

## What's inside

| Folder | What it is | Built with |
|---|---|---|
| [`backend`](backend) | The API, with a Swagger page that lists its endpoints | NestJS 7, TypeScript |
| [`frontend`](frontend) | The web app | React 16, TypeScript, Sass (Create React App) |

## What works

- **API:** it starts and answers `GET /` with "Hello World!".
- **API docs:** Swagger is connected and shows that one endpoint.
- **Web app:** it builds and opens the standard Create React App page.
- **Tests:** the template tests pass in both apps.

## Run it

You need [Node.js](https://nodejs.org). The two apps need different versions:

- **Backend:** works on Node 26.
- **Frontend:** use Node 14. Its 2020 packages don't install on Node 26.

**1. API**, on http://localhost:3000, with its docs on http://localhost:3000/api

```bash
cd backend
npm ci
npm start
```

**2. Web app.** It also uses port 3000 by default. If the API is running, answer `Y` when it offers
another port.

```bash
cd frontend
npm ci
npm start
```

To run the tests, use `npm test` in either folder. The backend also has `npm run test:e2e`.

## What's unfinished

- **CV features:** there are no pages, forms or endpoints for creating, editing or deleting a CV.
- **Storage:** there is no database, so nothing can be saved.
- **Connection:** the web app doesn't call the API yet.
- **Navigation:** React Router is installed but not used.
- **Template text:** the Swagger page still has its example title and description.

## Who made it

Started by **Hayk Baroyan** and **[sardarhrant](https://github.com/sardarhrant)**. According to the
commit history:

- **sardarhrant:** the backend setup, including Swagger.
- **Hayk:** the frontend setup and this README.

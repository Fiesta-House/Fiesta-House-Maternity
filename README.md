# Fiesta House Maternity – Frontend

The frontend application for **Fiesta House Maternity**, including the customer-facing website and the interface through which visitors interact with Fiesta AI.

This repository contains the React application. The backend and AI processing services are maintained separately.

## 1. Project Overview

Fiesta House Maternity is a maternity photography and styling business. Its website provides visitors with information about the studio, session packages, portfolio, and other services.

The frontend is responsible for:

- Displaying the Fiesta House Maternity website.
- Providing navigation between website pages.
- Presenting maternity photography packages and studio information.
- Communicating with backend services through API requests.
- Providing the user interface for Fiesta AI interactions.
- Displaying responses and relevant information returned by backend services.

The frontend does not independently process AI conversations, manage the database, or perform backend business operations. Those responsibilities belong to the backend.

## 2. Related Repositories

The project is maintained across two main repositories:

| Repository | Responsibility |
|---|---|
| [Fiesta House Maternity – Frontend](https://github.com/Fiesta-House/Fiesta-House-Maternity) | Website interface and client-side functionality |
| [Fiesta AI – Backend](https://github.com/Fiesta-House/backend_fiesta) | Backend APIs, AI processing, business logic, and data operations |

### General Architecture

```text
             WEBSITE VISITOR
                    |
                    v
       FIESTA HOUSE MATERNITY
              FRONTEND
          React + TypeScript
                    |
                    | HTTP API requests
                    v
             FIESTA AI
               BACKEND
                    |
          ---------------------
          |         |         |
          v         v         v
        AI       Business   Database
      Services    Logic     Services
          |
          v
       AI RESPONSE
          |
          v
       FRONTEND
          |
          v
       WEBSITE VISITOR
```

The frontend communicates with backend services. The backend handles the processing and returns the information required by the frontend.

## 3. Technology Stack

The project uses the following technologies:

| Technology | Purpose |
|---|---|
| React 18 | Building the user interface |
| TypeScript | Type-safe application development |
| Vite | Development server and production build tooling |
| React Router | Client-side navigation |
| Tailwind CSS | Styling and responsive layouts |
| shadcn/ui | Reusable interface components |
| Radix UI | Accessible UI primitives |
| Axios | HTTP communication |
| TanStack React Query | Server-state and API data management |
| Zustand | Client-side state management |
| Socket.IO Client | Real-time communication support |
| React Hook Form | Form management |
| Zod | Data validation |
| Recharts | Charts and data visualisation |
| Lucide React | Icons |

## 4. Project Structure

The main repository structure is:

```text
Fiesta-House-Maternity/
│
├── public/
│   └── Static public assets
│
├── src/
│   └── Main application source code
│
├── .env
│   └── Local environment configuration
│
├── .gitignore
│
├── components.json
│   └── UI component configuration
│
├── eslint.config.js
│
├── index.html
│
├── package.json
│   └── Dependencies and npm scripts
│
├── package-lock.json
│
├── postcss.config.js
│
├── tailwind.config.ts
│
├── tsconfig.json
│
├── vite.config.ts
│
└── vercel.json
    └── Vercel deployment configuration
```

The `src` directory contains the main application code. It is where developers should look for page components, reusable UI components, application logic, API communication, and styling.

The exact internal organisation should be confirmed against the current source code before modifying or documenting individual modules.

## 5. How the Frontend Works

The frontend follows a client-server architecture.

### 5.1 Application startup

When a visitor opens the website:

1. The browser loads the application.
2. Vite-built JavaScript and CSS assets are loaded.
3. React initialises the application.
4. The visitor is presented with the relevant page.
5. React Router manages navigation between application routes.

### 5.2 Displaying website information

The frontend renders website content using React components.

This includes information such as:

- Studio information.
- Maternity photography services.
- Session packages.
- Portfolio content.
- Contact information.
- Other customer-facing features.

Depending on the feature, information may be displayed from frontend assets or retrieved from backend APIs.

### 5.3 API communication

The frontend communicates with the backend through HTTP requests.

Axios is included in the project dependencies and can be used to send requests and receive responses.

A typical communication flow is:

```text
User performs an action
        |
        v
Frontend component
        |
        v
API request
        |
        v
Backend endpoint
        |
        v
Backend processing
        |
        v
API response
        |
        v
Frontend updates the interface
```

The frontend should use the API endpoints and request formats defined by the actual backend implementation.

### 5.4 Fiesta AI interaction

Fiesta AI provides an interface through which website visitors can communicate with the AI assistant.

The general interaction process is:

1. A visitor enters a message.
2. The frontend collects the message.
3. The frontend sends the conversation request to the backend.
4. The backend processes the request using its AI services and business context.
5. The backend returns a response.
6. The frontend displays the response to the visitor.

The backend is responsible for AI model interaction, retrieval, business rules, and conversation processing.

The frontend is responsible for the presentation and interaction experience.

## 6. Local Development Setup

### Requirements

Install the following before working on the project:

- Node.js
- npm
- Git

### Clone the repository

```bash
git clone https://github.com/Fiesta-House/Fiesta-House-Maternity.git
```

Navigate into the project:

```bash
cd Fiesta-House-Maternity
```

### Install dependencies

```bash
npm install
```

### Configure environment variables

Create or update the local `.env` file using the environment variables required by the current application source code.

Backend URLs and other browser-side configuration should be checked against the existing source code and Vite configuration.

Do not assume that a particular environment variable name is valid without confirming its use in the application.

### Start the development server

```bash
npm run dev
```

Vite starts the development server and displays the local URL in the terminal.

Open that URL in a browser to access the application.

## 7. Available Commands

The following scripts are defined in `package.json`.

| Command | Description |
|---|---|
| `npm run dev` | Starts the Vite development server |
| `npm run build` | Creates a production build |
| `npm run build:dev` | Creates a development-mode build |
| `npm run lint` | Runs ESLint |
| `npm run preview` | Previews the production build locally |

### Creating a production build

```bash
npm run build
```

Vite generates the production output, normally in the `dist` directory.

To preview the generated build:

```bash
npm run preview
```

## 8. Backend Integration

The frontend and backend are maintained in separate repositories.

Backend repository:

https://github.com/Fiesta-House/backend_fiesta

The frontend must communicate with the deployed or locally running backend using the appropriate API configuration.

When integrating or modifying backend communication, developers should verify:

- The correct backend base URL.
- The correct API endpoint.
- Required request headers.
- Request and response formats.
- Authentication requirements, where applicable.
- CORS configuration.
- Error handling.
- Network connectivity.

The frontend should not independently implement backend-only business rules.

For example, AI responses, booking decisions, payment verification, and other authoritative business operations must be handled by the backend or the appropriate authorised business process.

## 9. Deployment

The repository includes a `vercel.json` configuration file.

The frontend can be built for production using:

```bash
npm run build
```

The resulting production assets can then be deployed through the configured hosting environment.

Before deployment, verify:

1. The correct source branch is being deployed.
2. Required environment variables are configured.
3. The backend URL points to the intended environment.
4. The production build completes successfully.
5. Direct navigation and page refreshes work correctly.
6. API requests reach the correct backend.
7. No development-only configuration is exposed in production.

The hosting configuration should be checked before changing deployment settings, especially where production and testing environments coexist.

## 10. Security Considerations

The frontend is a browser-based application. Any value included in its built JavaScript can potentially be inspected by visitors.

Therefore:

- Never place database passwords in frontend environment variables.
- Never expose JWT signing secrets.
- Never expose private API keys.
- Never place SMTP credentials in frontend code.
- Do not rely on frontend validation as the only security control.
- Enforce authentication and authorisation on the backend.
- Keep payment verification and booking authority on the backend.
- Avoid exposing sensitive information in browser logs.

Vite environment variables intended for browser use, commonly those prefixed with `VITE_`, should be treated as publicly visible.

If private credentials have ever been committed to Git, rotate them and remove them from the repository history where appropriate.

## 11. Troubleshooting

### Application does not start

Run:

```bash
npm install
npm run dev
```

Check the terminal for missing dependencies, configuration errors, or TypeScript issues.

### Backend requests fail

Check:

- Backend availability.
- API URL configuration.
- Browser network errors.
- CORS configuration.
- Request paths and HTTP methods.
- Backend logs.

### Production build fails

Run:

```bash
npm run lint
npm run build
```

Review the reported errors and resolve them before deployment.

### Website pages fail on refresh

Check the hosting rewrite or routing configuration to ensure that client-side routes are served through the application's entry point.

### AI interaction fails

Check both frontend and backend logs.

Confirm that the frontend is sending requests to the correct backend environment and that the backend is returning the expected response.

## 12. Development Guidelines

When making changes:

1. Pull the latest changes from the appropriate branch.
2. Install dependencies where necessary.
3. Understand the existing component and API structure.
4. Avoid duplicating existing functionality.
5. Keep frontend and backend responsibilities separate.
6. Test changes locally.
7. Run linting and the production build.
8. Test API integrations.
9. Review the final changes before committing.

Use descriptive commit messages and avoid committing credentials, generated build files, or unnecessary temporary files.

## 13. Related Documentation

For the backend architecture and AI processing details, refer to the backend repository:

https://github.com/Fiesta-House/backend_fiesta

Useful backend documentation includes:

- [Backend README](https://github.com/Fiesta-House/backend_fiesta/blob/master/README.md)
- [AI Engine Deep Dive](https://github.com/Fiesta-House/backend_fiesta/blob/master/docs/AI_ENGINE_DEEP_DIVE.md)
- [AI System Rules and Policies](https://github.com/Fiesta-House/backend_fiesta/blob/master/docs/AI_SYSTEM_RULES_AND_POLICIES.md)
- [Booking Drafts Documentation](https://github.com/Fiesta-House/backend_fiesta/blob/master/docs/BOOKING_DRAFTS_README.md)
- [Observability and Evaluations](https://github.com/Fiesta-House/backend_fiesta/blob/master/docs/OBSERVABILITY_AND_EVALS.md)

## 14. Project Maintenance

This README should be updated whenever significant changes are made to:

- Application architecture.
- Main technologies or dependencies.
- API integration.
- Environment configuration.
- Deployment setup.
- Major frontend functionality.

The objective is to ensure that a developer joining the project can understand its purpose, structure, setup, and relationship with the Fiesta AI backend without relying entirely on the original developers.

---

**Project:** Fiesta House Maternity – Frontend  
**Repository:** https://github.com/Fiesta-House/Fiesta-House-Maternity  
**Related Backend:** https://github.com/Fiesta-House/backend_fiesta  
**Frontend Stack:** React, TypeScript, Vite  
**Package Manager:** npm

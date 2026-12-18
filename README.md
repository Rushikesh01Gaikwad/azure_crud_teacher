# Azure Teacher & Department Management System (with AI Chatbot)

A full-stack **Angular 19** + **.NET 8 Web API** learning project built to explore and integrate core **Microsoft Azure** cloud services—including hosting, relational database, blob storage, and generative AI—within a single Azure Resource Group (`RG1`).

---

## Architecture & Azure Services Used

| Layer | Technology / Azure Service | Resource Name | Purpose |
| :--- | :--- | :--- | :--- |
| **Frontend Hosting** | **Azure Static Web Apps** | `TeacherUi` | Hosts the Angular 19 SPA (`CRUD_UI_AZURE`) |
| **Backend Hosting** | **Azure App Service** | `CrudApAppService` | Hosts the .NET 8 REST API (`API`) |
| **Database** | **Azure SQL Database** | `TeacherCrudDB` (`teacherserver`) | Structured storage for Teachers, Departments, and Users via Entity Framework Core |
| **File Storage** | **Azure Blob Storage** | `uploadimgblob` (`teachers` container) | Stores and serves teacher profile images |
| **AI Assistant** | **Azure OpenAI (`gpt-4o`)** | `teacheruichatbot` | Powers the in-app chatbot for natural-language teacher/department actions and user guidance |

All Azure resources are organized within a single **Azure Resource Group (`RG1`)**.

---

## How It Looks & Works

### 1. Frontend & Login (`Azure Static Web Apps`)
Users land on the Angular login/registration screen hosted on Azure Static Web Apps (`agreeable-bush-0a65fb500.7.azurestaticapps.net`), which authenticates against the .NET Core API.

![Frontend Login UI on Azure Static Web Apps](docs/images/post2_1.jpg)

### 2. Dashboard & AI-Powered Chatbot (`Azure OpenAI - GPT-4o`)
Inside the app, the dashboard displays live teacher/department counts and distribution charts. The **AI Assistant** widget in the bottom-right corner sends user prompts to `POST /api/Chat/Ask`, where Azure OpenAI (`gpt-4o`) interprets natural-language commands (such as adding, updating, or deleting teachers, or answering questions about the app).

![Dashboard and AI Chatbot UI](docs/images/post1_1.jpg)

### 3. Backend API & Swagger (`Azure App Service`)
The .NET 8 Web API is deployed to Azure App Service (`crudapappservice-b4cug0dabedycec9.centralindia-01.azurewebsites.net`) with Swagger UI enabled for testing all endpoints (`Teacher`, `Department`, `Login`, `Upload`, and `Chat`).

![Backend Swagger UI on Azure App Service](docs/images/post2_2.jpg)

![Chat API Endpoint in Swagger](docs/images/post1_2.jpg)

---

## Azure Portal Setup

### Resource Group Overview (`RG1`)
All core application resources—Storage Account, Static Web App, SQL Server & Database, App Service Plan, App Service, and Azure OpenAI—live in a single Resource Group (`RG1`).

![All Azure Resources in RG1](docs/images/post2_3.jpg)

### Hosting: Static Web App & App Service
- **Frontend (`TeacherUi`)**: Azure Static Web App serving the compiled Angular application.
- **Backend (`CrudApAppService`)**: Azure App Service running the .NET 8 Web API.

![Azure Static Web App](docs/images/post2_4.jpg)

![Azure App Service](docs/images/post2_5.jpg)

### Storage: Azure Blob Storage & Azure SQL Database
- **Blob Storage (`uploadimgblob`)**: Teacher profile photos are uploaded via `UploadController` → `BlobService` into the `teachers` container, which returns a direct Blob URL saved in the database.
- **Azure SQL (`TeacherCrudDB`)**: Stores `Teachers`, `Departments`, and `Users` tables managed by Entity Framework Core migrations.

![Azure Blob Storage Container](docs/images/post2_6.jpg)

![Azure SQL Database](docs/images/post2_7.jpg)

### AI: Azure OpenAI (`teacheruichatbot`) & `gpt-4o` Deployment
The `teacheruichatbot` Azure OpenAI resource hosts the `gpt-4o` model deployment in Microsoft Foundry / Azure AI, which `AiService` calls via the OpenAI .NET SDK.

![Azure OpenAI Resource in RG1](docs/images/post1_3.jpg)

![Deployed GPT-4o Model in Azure OpenAI](docs/images/post1_4.jpg)

---

## Features

- **Teacher Management (CRUD)**: Create, view, update, and delete teacher records linked to departments.
- **Department Management (CRUD)**: Manage academic departments.
- **Profile Photo Upload**: Upload and update teacher profile images directly to Azure Blob Storage (`teachers` container).
- **AI-Powered Chatbot**:
  - Integrated into the Angular layout (`DefaultLayoutComponent`) and backed by `ChatController` + `AiService`.
  - Translates natural-language prompts into structured JSON actions and guides users through the application.
- **Authentication UI**: Login and user registration flow (`LoginController` + Angular `LoginComponent`).
- **Swagger / OpenAPI**: Enabled for testing API endpoints.

---

## Project Structure

```text
azureSetup/
├── API/                        # .NET 8 Web API (Backend)
│   ├── Context/                # EF Core DbContext (CrudContext.cs)
│   ├── Controllers/            # Chat, Department, Login, Teacher, Upload controllers
│   ├── Migrations/             # EF Core SQL Server migrations
│   ├── Models/                 # Entity & request models
│   ├── Services/               # AiService, BlobService, EmailService, ReturnData
│   ├── Program.cs              # DI, CORS, Swagger, EF Core setup
│   └── appsettings.json        # Configuration placeholders
│
├── CRUD_UI_AZURE/              # Angular 19 Application (Frontend)
│   ├── src/app/
│   │   ├── dashboard/          # Dashboard view & charts
│   │   ├── default-layout/     # App shell & AI Chatbot widget
│   │   ├── department/         # Department CRUD UI
│   │   ├── environment/        # Dev & Prod API URLs
│   │   ├── login/              # Login UI
│   │   ├── Models/             # TypeScript models
│   │   ├── services/           # ApiService, AlertService, AuthGuardService
│   │   └── teacher/            # Teacher CRUD & Blob photo upload UI
│   └── package.json
│
├── docs/images/                # Screenshots of the app & Azure resources
├── .gitignore
└── README.md
```

---

## Getting Started (Local Development)

### Prerequisites
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Node.js (v18+)](https://nodejs.org/) & [Angular CLI 19](https://angular.dev/tools/cli)
- SQL Server / LocalDB / Azure SQL Database
- Azure Storage Account (for Blob Storage)
- Azure OpenAI resource with a deployed chat model (e.g., `gpt-4o` or `gpt-4o-mini`)

### 1. Backend Setup (`API`)

1. Navigate to the `API` folder:
   ```bash
   cd API
   ```
2. Configure your secrets locally using **.NET User Secrets** (recommended so keys are never committed to Git) or `appsettings.Development.json`:
   ```bash
   dotnet user-secrets init
   dotnet user-secrets set "ConnectionStrings:DefaultConnection" "<YOUR_SQL_CONNECTION_STRING>"
   dotnet user-secrets set "AzureBlobStorage" "<YOUR_AZURE_BLOB_CONNECTION_STRING>"
   dotnet user-secrets set "AzureOpenAI:Endpoint" "https://<your-resource>.openai.azure.com/"
   dotnet user-secrets set "AzureOpenAI:Key" "<YOUR_AZURE_OPENAI_KEY>"
   dotnet user-secrets set "AzureOpenAI:Deployment" "gpt-4o"
   ```
3. Apply EF Core migrations to create the database tables:
   ```bash
   dotnet ef database update
   ```
4. Run the API:
   ```bash
   dotnet run
   ```

### 2. Frontend Setup (`CRUD_UI_AZURE`)

1. Navigate to the `CRUD_UI_AZURE` folder:
   ```bash
   cd CRUD_UI_AZURE
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Verify the local API URL in `src/app/environment/environment.ts`, then start the dev server:
   ```bash
   ng serve
   ```
4. Open `http://localhost:4200/` in your browser.

---

## Azure Deployment Notes

- **App Service Environment Variables**: Set the following keys in **Azure App Service → Settings → Environment variables**:
  - `ConnectionStrings__DefaultConnection`
  - `AzureBlobStorage`
  - `AzureOpenAI__Endpoint`
  - `AzureOpenAI__Key`
  - `AzureOpenAI__Deployment`
- **CORS**: Update the allowed origins in `API/Program.cs` (`AllowFrontend` policy) to include your Azure Static Web App URL.
- **Production API URL**: Update `CRUD_UI_AZURE/src/app/environment/environment.prod.ts` with your Azure App Service URL before building (`ng build`).

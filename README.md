# MetanoiacSaerling
A web hosting company

# Project Title:
MetanoiacSarling

# Project Description:
My web app offers services to businesses. The services include: 
(1.) Creating and Managing Static/Dynamic Websites, 
(2.) Creating and Managing Web Applications, (3.) SEO and Marketing to drive traffic & boost exposure. 

# Front-End Plan
## core language: 
C#, JavaScript, HTML5
## Frameworks / Libraries: 
## Styling: 
CSS 
## Icons & Fonts: 

## File Structure

MetanoiacSaerling-project/
├── index.html
├── pages/
│   ├── about.html
    ├── 
    ├── 
    ├── 
    ├── 
    ├── 
│   └── contact.html
├── css/
│   ├── aesthetics.css
│   
├── js/
│   ├── webapp.js
    ├── 
└── assets/
    ├── images/
    └── icons/

## UX/UI design 
…

## Outline Pages, Routes & Wireframe Flows
…

## Include Setup & Run Instructions
…

# Back-End Plan (C# / .NET)

## Tech Stack
**Framework:** 
**Database:**
**ORM:** 
**Authentication:** 
**Validation & Mapping:** 
**Email & Notifications:** 

## File Structure
… 

## Data Layer & Database Responsibilities
- **Relational Persistence:** Uses Entity Framework Core to manage structured relationships between `ApplicationUsers`, `Leads`, and `ClientProjects`.
- **Lead & Scope Storage:** Stores incoming contact forms alongside serialised JSON payloads of the interactive features selected in the client web app estimator.
- **Audit & Pipeline Tracking:** Tracks lead lifecycle statuses (`New`, `Contacted`, `ProposalSent`, `Converted`) and timestamps every state change for agency reporting.
- **Data Integrity:** Enforces foreign-key constraints, non-nullable fields, and database indexes on frequently queried columns like client email and project status.

### API Layer Responsibilities
- **Public Lead Ingestion (`POST /api/v1/leads/inquiry` & `/scope`):** Accepts consultation requests and interactive project briefs from the frontend, returning `201 Created` with a reference ID.
- **Authentication & Role Access (`POST /api/v1/auth/login`):** Issues short-lived JWTs and enforces `[Authorize(Roles = "Admin")]` or `[Authorize(Roles = "Client")]` across protected routes.
- **Client Portal Endpoints (`GET /api/v1/projects`):** Serves authenticated clients their active project milestones, service tiers, and deliverable timelines.
- **Admin Management (`PATCH /api/v1/leads/{id}/status`):** Allows agency administrators to update lead statuses and convert approved scopes into active client projects.

### Server & Infrastructure Responsibilities
- **Server-Side Quote Verification:** Re-validates pricing tiers and timeline calculations inside `QuoteCalculatorService.cs` so client-side JavaScript values cannot be tampered with.
- **Automated Email Dispatch:** Triggers instant HTML email alerts to the agency inbox and automated confirmation receipts to prospective clients upon form submission.
- **Security & Rate Limiting:** Configures strict CORS policies for the frontend origin, sanitises DTO inputs via FluentValidation, and applies ASP.NET Core Rate Limiting middleware to prevent spam on public endpoints.
- **Centralised Exception Handling:** Catches unhandled runtime or database errors in `ExceptionMiddleware.cs`, logging stack traces internally while returning clean `ProblemDetails` JSON responses.

### Running Locally
1. Navigate to the API project folder: `cd AgencyApi`
2. Store local secrets using .NET User Secrets (never commit connection strings):
   ```bash
   dotnet user-secrets init
   dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Your_SQL_Connection_String"
   dotnet user-secrets set "Jwt:Key" "Your_Super_Secret_Signing_Key_Min_32_Chars"
   ```
3. Apply Entity Framework Core migrations to create the database:
   ```bash
   dotnet ef database update
   ```
4. Run the API server:
   ```bash
   dotnet run
   ```
5. Open `https://localhost:<port>/swagger` to test endpoints via Swagger UI.

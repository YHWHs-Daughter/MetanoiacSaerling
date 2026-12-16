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
…
## Styling: 
CSS 
## Icons & Fonts: 
…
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

### Data Layer & Database Responsibilities
**Relational Persistence:** 
**Lead & Scope Storage:**
**Audit & Pipeline Tracking:** 
**Data Integrity:** 

### API Layer Responsibilities
**Public Lead Ingestion (`POST /api/v1/leads/inquiry` & `/scope`):** 
**Authentication & Role Access (`POST /api/v1/auth/login`):** 
**Client Portal Endpoints (`GET /api/v1/projects`):** 
**Admin Management (`PATCH /api/v1/leads/{id}/status`):**

  
### Server & Infrastructure Responsibilities
**Server-Side Quote Verification:** 
**Automated Email Dispatch:** 
**Security & Rate Limiting:** 
**Centralised Exception Handling:** 

### Running Locally
1. Navigate to the API project folder: 
2. Store local secrets using .NET User Secrets (never commit connection strings):
3. Apply Entity Framework Core migrations to create the database:
4. Run the API server:
5. Open `https://localhost:<port>/swagger` to test endpoints via Swagger UI.

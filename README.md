PCMS — Customer Management System

Overview

PCMS is a web-based Customer Management System designed for a WiFi sales department.

The application helps manage customer records, sales representatives, sales leaders, and customer-related sales information through a centralized dashboard.

The system provides role-based pages for regular users and administrators, allowing users to access relevant customer and sales information.

Live Application: https://pcms-liart.vercel.app/

Frontend Repository: https://github.com/ssig205205-ux/PCMS

Backend Repository: https://github.com/ssig205205-ux/CMS-Backend

Features

- User registration and login
- Cookie-based authentication
- Protected application routes
- Role-aware dashboards
- Customer management
- Customer filtering and searching
- Customer detail views
- Sales record management
- Lead management
- Sales representative and sales leader information
- Admin customer and lead views
- User-specific sales and lead details
- Responsive interface for different screen sizes

Technology Stack

Technology| Purpose
React 19| Frontend UI
Vite 8| Development server and production build
React Router 7| Client-side routing
React Context API| Authentication and shared state
Fetch API| Backend communication
React Icons| UI icons
react-responsive| Responsive interface logic
CSS| Layout, styling, and responsive design
Vercel| Frontend hosting

Project Structure

PCMS/
│
├── public/
│
├── src/
│   ├── assets/
│   │   ├── component/
│   │   │   ├── addCForm.jsx
│   │   │   ├── addCHeader.jsx
│   │   │   ├── adminHeader.jsx
│   │   │   ├── detail.jsx
│   │   │   ├── filterBox.jsx
│   │   │   ├── filterSystem.jsx
│   │   │   ├── header.jsx
│   │   │   ├── leadPage.jsx
│   │   │   ├── leadsPage.jsx
│   │   │   ├── loginAndSigin.jsx
│   │   │   ├── navbar.jsx
│   │   │   ├── salePage.jsx
│   │   │   ├── salesDetailsH.jsx
│   │   │   ├── table.jsx
│   │   │   ├── TMLIst.jsx
│   │   │   └── totalBoxs.jsx
│   │   │
│   │   └── context/
│   │       ├── detail.jsx
│   │       ├── userDetail.jsx
│   │       └── screenSize.jsx
│   │
│   ├── App.jsx
│   ├── App.css
│   ├── authContext.jsx
│   ├── ProtectendRouth.jsx
│   ├── useAuth.jsx
│   ├── main.jsx
│   ├── mainPage.jsx
│   ├── addCuspage.jsx
│   ├── adminPage.jsx
│   ├── lead.jsx
│   ├── userSaleDetail.jsx
│   ├── aboutPage.jsx
│   └── loading.jsx
│
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
├── eslint.config.js
├── vercel.json
└── README.md

Application Architecture

PCMS uses a component-based React architecture.

                     PCMS Frontend
                           │
                   ┌───────┴───────┐
                   │               │
              React Router    React Context
                   │               │
             Application      Shared State
                Pages              │
                   │         ┌────┴─────┐
                   │         │          │
                   │    Auth State  User Detail
                   │
                   ▼
               Fetch API
                   │
                   ▼
             Express Backend
                   │
                   ▼
               Database

The frontend is responsible for rendering pages, collecting user input, managing client-side state, and communicating with the backend.

The backend is responsible for authentication validation, authorization, database operations, and business logic.

Application Entry Point

"src/main.jsx"

The entry point initializes React and wraps the application with the "ScreenSizeProvider".

The application runs inside React StrictMode and uses the main "App" component.

"src/App.jsx"

The App component defines the application's routes and wraps them with shared context providers.

It uses:

- "AuthProvider" for authentication state
- "DetailIdProvider" for shared detail-related state
- "UserIdProvider" for user-specific detail information
- "BrowserRouter" for navigation

Protected pages are wrapped with "ProtectedRoute".

Routing

Routes are defined in "src/App.jsx".

Route| Component| Description
"/"| "MainPage"| Customer dashboard
"/add"| "AddCusPage"| Add customer
"/detail"| "Detail"| Customer details
"/about"| "About"| Application information
"/login"| "LoginPage"| User login
"/signup"| "SignupPage"| User registration
"/lead"| "Lead"| Lead management
"/admin"| "AdminPage"| Administrative dashboard
"/user-sale-detail"| "UserSaleDetail"| Individual user sales and lead details

Authentication

PCMS uses cookie-based authentication with a backend-managed token.

Authentication Context

File: "src/authContext.jsx"

"AuthProvider" maintains the current user and authentication loading state.

It provides:

- "user" — current authenticated user information
- "setUser" — updates authentication state
- "loading" — indicates whether the initial authentication request is running

When the application starts, the provider requests the current user from the backend.

const response = await fetch(
  "https://cms-backend-xyb9.onrender.com/api/user/me",
  {
    credentials: "include",
  }
);

The browser sends eligible authentication cookies with the request.

If the request succeeds, the returned user data is stored in React state.

If the request fails or the user is not authenticated, the provider sets the user to "null".

A loading screen is displayed while the authentication request is being processed.

Authentication Flow

User opens PCMS
       │
       ▼
AuthProvider initializes
       │
       ▼
GET /api/user/me
       │
       ▼
Browser sends authentication cookie
       │
       ▼
Backend validates session/token
       │
       ├── Valid → Return user information
       │
       └── Invalid → Return error
       │
       ▼
AuthProvider updates user state
       │
       ▼
ProtectedRoute checks user
       │
       ├── Authenticated → Render protected page
       │
       └── Not authenticated → Redirect to login

Protected Routes

File: "src/ProtectendRouth.jsx"

The "ProtectedRoute" component checks whether a user is available in the authentication context.

If the user is authenticated, it renders the requested page.

Otherwise, it redirects the user to "/login".

This provides frontend route protection. The backend must still independently authenticate and authorize every protected API request.

Credentials and Token Handling

The frontend uses:

credentials: "include"

to send browser cookies with requests.

The authentication token is managed by the backend and browser cookie system rather than being manually extracted and stored in localStorage by React.

This helps keep the token inaccessible to normal frontend JavaScript when the cookie is configured with "HttpOnly".

Dashboard

File: "src/mainPage.jsx"

The main dashboard displays customer information and summary data.

It uses:

- "Header"
- "TotalBoxs"
- "FilterSystem"
- "Navbar"

The page retrieves customer data based on the authenticated user's role.

Regular User

The frontend requests:

GET /api/user

Administrator

The frontend requests:

GET /api/admin/customers

The returned customer data is stored in React state and passed to dashboard components.

Customer Management

Add Customer

Files:

- "src/addCuspage.jsx"
- "src/assets/component/addCHeader.jsx"
- "src/assets/component/addCForm.jsx"

The add-customer page provides the interface for entering customer information and submitting it to the backend.

The page also supports returning to the previous page when the Escape key is pressed.

Customer Details

File:

"src/assets/component/detail.jsx"

The detail component displays information about a selected customer.

Shared detail state is provided through "DetailIdProvider".

Filtering and Dashboard Summary

Files:

- "src/assets/component/filterSystem.jsx"
- "src/assets/component/filterBox.jsx"
- "src/assets/component/totalBoxs.jsx"

These components display customer filters and summary information based on the customer data returned by the backend.

Lead Management

File: "src/lead.jsx"

The lead page retrieves lead information according to the authenticated user's role.

Regular User

GET /api/lead

Administrator

GET /api/admin/leads

The retrieved lead data is stored in React state and passed to the lead page component.

The page also uses a state variable to trigger data refreshes following lead-related changes.

Administrator Dashboard

File: "src/adminPage.jsx"

The admin page uses:

- "Navbar"
- "AdminHeader"
- "TMLIst"

It provides an administrative interface for managing or reviewing sales team information.

Administrator-only API access and operations must be enforced by the backend, not just hidden in the frontend.

Individual Sales Details

File: "src/userSaleDetail.jsx"

The user sales detail page displays sales and lead information for a selected user.

It uses:

- "SalesDetailsH"
- "SalesPage"
- "LeadsTable"
- "UserIdContext"

The page maintains an active tab state.

User Sales Detail
       │
       ├── Sales Tab → SalesPage
       │
       └── Leads Tab → LeadsTable

The selected user ID and name are shared through "UserIdContext".

State Management

PCMS uses React Context and React hooks to manage application state.

AuthContext

Manages authentication state and the current user.

DetailIdContext

Shares the selected customer/detail ID across related components.

UserIdContext

Shares the selected user ID and name with the individual sales detail pages.

ScreenSizeContext

Provides shared screen-size information for responsive UI behavior.

Local Component State

"useState" and "useEffect" manage page-specific state, including:

- Customer data
- Lead data
- Active tabs
- Loading status
- Selected users
- Data refresh triggers

Backend Communication

PCMS communicates with its Express backend using the Fetch API.

Backend base URL:

https://cms-backend-xyb9.onrender.com/api

Examples of frontend API requests:

Endpoint| Purpose
"/api/user/me"| Retrieve current authenticated user
"/api/user"| Retrieve regular user customer records
"/api/admin/customers"| Retrieve administrator customer records
"/api/lead"| Retrieve regular user lead records
"/api/admin/leads"| Retrieve administrator lead records

Authenticated requests include:

credentials: "include"

The backend validates the cookie and determines which data the user is allowed to access.

Installation

Clone the repository:

git clone https://github.com/ssig205205-ux/PCMS.git

Navigate into the project directory:

cd PCMS

Install dependencies:

npm install

Start the development server:

npm run dev

Vite will provide a local development URL.

Production Build

Build the frontend:

npm run build

Preview the production build:

npm run preview

Run ESLint:

npm run lint

Deployment

The frontend is deployed using Vercel.

The "vercel.json" configuration supports client-side routing by rewriting application requests to "index.html".

The production frontend communicates with the deployed backend at:

"https://cms-backend-xyb9.onrender.com"

The backend must configure CORS and cookie settings correctly for the frontend's production domain.

Security Considerations

- Authentication tokens should be configured as secure HTTP-only cookies.
- Production authentication requests should use HTTPS.
- Backend endpoints must validate the current user's identity.
- Role-based permissions must be enforced by backend middleware.
- Admin endpoints must not rely on frontend role checks alone.
- Customer and user IDs supplied by the frontend must be validated by the backend.
- Do not expose database credentials or JWT secrets in frontend code.
- Vite environment variables prefixed with "VITE_" are exposed to the browser.

Project Responsibilities

Frontend

- User interface
- Application routing
- Authentication state display
- Customer and lead dashboards
- Sales detail views
- Form input and client-side validation
- Filtering and responsive layouts
- Backend API communication

Backend

- Authentication and token validation
- Cookie configuration
- User role authorization
- Customer data persistence
- Lead and sales operations
- Admin permissions
- API request validation
- Database management

Live Application

https://pcms-liart.vercel.app/

Repository

https://github.com/ssig205205-ux/PCMS

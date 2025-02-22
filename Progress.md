In this page i will use this as a way to track what has been done and what needs doing, as this is project management software i thought it would be ironic to use other software to project manage this software

***
# **Completed Today (22/2/25**)
## 1. Tailwind CSS Integration:

 * Installed Tailwind CSS v4 and its dependencies.

 * Fixed PostCSS configuration issues by installing @tailwindcss/postcss.

 * Updated postcss.config.js to use the new Tailwind CSS PostCSS plugin.

 * Verified Tailwind CSS styles are applied correctly.

## 2. Basic Functionality:

 * Tested the count button to ensure state management and styling work.

## 3. Project Setup:

 * Set up Vite with React and Tailwind CSS.

 * Resolved module-related errors (e.g., ES module vs. CommonJS).

# What’s Left to Do
## 1. Organize Project Structure:

 * Create folders for components, pages, and utilities.

 * Move existing files into their respective folders.

## 2. Add Pages:

 * Create Login, Register, and Dashboard pages.

 * Add forms and functionality for user authentication.

## 3. Set Up Routing:

 * Install and configure React Router v6.

 * Define routes for the application.

## 4. Connect to Backend:

 * Set up API calls to the backend for user authentication and data fetching.

 * Integrate JWT for secure user sessions.

## 5. Enhance UI:

 * Add more Tailwind CSS components (e.g., cards, modals, buttons).

 * Implement dark mode support.

## 6. Write Tests:

 * Add unit and integration tests for components and pages.

## 7. Deploy:

 * Prepare the application for deployment (e.g., build the project).

* Deploy the frontend to a platform like Vercel or Netlify.



***


# **Completed Today (21/2/25)**
##  1. Backend Setup:

* Created the folder structure for the backend.

* Set up server.js with Express.js and middleware (cors, express.json).

* Configured environment variables using dotenv.

* Set up Prisma for database interactions.
 * Created controllers for users, projects, and tasks.

*  Created routes for users, projects, and tasks.

 * Integrated Prisma Client for database queries.

* Set up JWT for user authentication.

## 2. Database Setup:

* Set up PostgreSQL using Docker Compose.

* Configured Prisma schema for users, projects, and tasks.

* Ran Prisma migrations to create database tables.

## 3. Testing:

* Started the server and confirmed it’s running on port 3000.

# What’s Left to Do
Here’s a checklist of the remaining tasks:

## 1. Backend
### Add Validation:

* Use a library like Joi or express-validator to validate request data (e.g., email format, password strength).

### Add Error Handling:

* Create a global error handler middleware to catch and log errors.

### Add Authentication Middleware:

* Create middleware to verify JWT tokens for protected routes.

### Add More Features:

* Implement task status updates.

* Add project and task deletion.

* Add user profile management.

## Write Tests:

* Use Jest and Supertest to write unit and integration tests for the backend.

# 2. Frontend
## Set Up the Frontend:

* Initialize a React app.

* Set up Tailwind CSS for styling.

* Create pages for login, registration, projects, and tasks.

* Connect Frontend to Backend:

* Use Axios to make API calls to the backend.

* Store JWT tokens in localStorage or cookies.

## Add State Management:

* Use React Context or a library like Redux for state management.

## Write Tests:

* Use Jest and React Testing Library to test frontend components.

# Deployment
## 1. Deploy Backend:

* Deploy the backend to a cloud platform like Render, Heroku, or AWS.

## 2. Deploy Frontend:

* Deploy the frontend to Vercel or Netlify.

# Set Up CI/CD:

* Use GitHub Actions to automate testing and deployment.
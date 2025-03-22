# Blogging Platform: Full-Stack Application

This project is a full-stack blogging platform built with **Next.js** for the frontend and **Node.js** for the backend. The platform allows users to register, log in, create, edit, and delete their blog posts. It also includes features like commenting, responsive design, and robust error handling. The backend and frontend are developed separately for better **maintainability** and **scalability**.

---

## Repositories
- **Frontend Repository**: [Blogging Platform Frontend](https://github.com/mohammad-jebreen-1/blogging-platform-frontend)
- **Backend Repository**: [Blogging Platform Backend](https://github.com/mohammad-jebreen-1/blogging-platform-backend)

Each repository contains detailed setup instructions and additional information.

---

## System Design

### Architecture Overview
The application follows a **client-server architecture**:
- **Frontend**: Built with **Next.js**, handling the user interface, routing, and state management.
- **Backend**: Built with **Node.js** and **Express**, providing RESTful APIs for authentication and blog post management.
- **Database**: **PostgreSQL** is used to store user data, blog posts, and comments.

### Data Flow
1. **Frontend** sends requests to the **backend** for authentication, blog post CRUD operations, and comments.
2. **Backend** processes requests, interacts with the database, and sends responses back to the frontend.
3. **Frontend** updates the UI based on the responses.

### Separation of Concerns
The frontend and backend are developed separately to ensure:
- **Maintainability**: Easier to debug and update individual components.
- **Scalability**: Each part can be scaled independently based on demand.

---

## Backend Implementation

### Database Design
I created **3 tables** in PostgreSQL:
1. **Users Table**: Tracks user authentication details (e.g., email, password hash) and generates **JWT tokens** for secure sessions.
2. **Blogs Table**: Stores blog posts with fields like title, content, author ID, and timestamps.
3. **Comments Table**: Stores comments on blog posts, linked to both users and blogs.

### Key Features
- **Authentication**: Implemented **login** and **signup** flows with JWT-based authentication.
- **Blog Management**: Handled **CRUD operations** for blog posts, including permissions (only authors can edit or delete their posts).
- **Comments**: Added a commenting feature where users can comment on blog posts.
- **Error Handling**: Robust error handling for invalid inputs, unauthorized actions, and server errors.
- **Design Pattern**: Applied the **Singleton pattern** to create a single instance of **Sequelize** (ORM) used across the backend.

### CI/CD Integration
- Set up a **CI/CD pipeline** using **GitHub Actions**.
- Automated **linting**, **testing**, and **deployment**.
- Included **unit tests** for critical components (e.g., authentication, blog CRUD operations).

### Dockerization
- Used **Docker** to containerize the backend application for easier development and deployment.
- Included **PostgreSQL** in the Docker setup for seamless database integration.

---

## Frontend Implementation

### Key Features
- **User Authentication**: Implemented **login** and **signup** pages with form validation.
- **Blog Management**: Users can create, read, update, and delete their blog posts.
- **Comments**: Users can view and add comments on blog posts.
- **Responsive Design**: Fully responsive UI for **desktop**, **tablet**, and **mobile** devices.
- **Dynamic Routing**: Used **Next.js App Router** for clean and organized routing.
- **Form Validation**: Ensured all forms are validated.
- **State Management**: Used **React Context API** to manage user authentication state across pages.
- **Token Handling**: Stored JWT tokens in **cookies** for secure and seamless authentication.

### Design Pattern
- Applied the **Singleton pattern** to create a single instance of **Axios** for API requests, avoiding redundant code.

### Edge Case Handling
- Handled edge cases like:
  - Password mismatch during signup.
  - Invalid email formats.
  - Required fields in forms.
  - Loading states during API requests.
  - Image uploads (stored on the backend server).

### CI/CD Integration
- Set up a **CI/CD pipeline** using **GitHub Actions**.
- Automated **linting**, **testing**, and **deployment**.
- Focused on **backend testing** as it is more critical for system stability.

---

## Pages and UI Flow

### Pages Created
1. **Login Page**: Users can log in to their accounts.
2. **Signup Page**: Users can create a new account.
3. **Dashboard**: Displays a list of all blog posts.
4. **My Blog Page**: Users can view, edit, and delete their own blog posts.
5. **View Page**: Detailed view of a single blog post with comments.
6. **Create/Edit Blog Page**: Users can create or edit blog posts.

### Video Demonstration
A video demonstrating the UI flow and features is available [here](https://drive.google.com/file/d/13XsBG7EElQcg3F1yH41XOkm4YHWzeqXq/view?usp=sharing).

---

### Data Flow
1. **User Authentication**:
   - The user enters credentials on the **Login/Signup Page**.
   - The frontend sends a request to the backend’s **Auth Controller**.
   - The backend validates the credentials, generates a JWT token, and sends it back to the frontend.
   - The frontend stores the token in a cookie and updates the authentication state using the **Context API**.

2. **Blog Management**:
   - The **Dashboard** fetches a list of blogs from the backend’s **Blog Controller**.
   - When a user clicks on a blog, the **View Page** fetches the blog details and comments from the backend.
   - The **Create/Edit Blog Page** sends new or updated blog data to the backend, which saves it to the database.

3. **Commenting**:
   - Users can add comments on the **View Page**.
   - The frontend sends the comment data to the backend’s **Comment Controller**, which saves it to the database.

4. **Error Handling**:
   - If an error occurs (e.g., invalid input, unauthorized action), the backend sends an appropriate error response.
   - The frontend displays the error message to the user.

## CI/CD Pipeline

### Steps
1. **Linting**: Ensures code quality and consistency.
2. **Testing**: Runs unit tests for critical backend components.
3. **Deployment**: Automatically deploys the application to a hosting platform (e.g., Vercel for frontend, Render for backend).

### Tools Used
- **GitHub Actions**: For automating the pipeline.
- **Docker**: For containerizing the backend.

---

## Design Patterns

### Singleton Pattern
- **Backend**: Created a single instance of **Sequelize** to manage database connections across the application.
- **Frontend**: Created a single instance of **Axios** to handle API requests, reducing redundancy.

---

## Testing

### Backend Testing
- **Unit Tests**: Covered critical parts like authentication and blog CRUD operations.
- **Test Coverage**: Achieved **100% coverage** for critical components.

### Frontend Testing
- Focused on **edge case handling** and **UI responsiveness**.

---

## Bonus Features
- **Responsive Design**: Ensured the platform works seamlessly on all devices.
- **Comment Feature**: Added commenting functionality for blog posts.
- **Dockerized Setup**: Used Docker for backend development and deployment.
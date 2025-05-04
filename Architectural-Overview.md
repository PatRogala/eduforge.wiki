This document provides a high-level overview of the architectural patterns and design choices employed in the EduForge project. Understanding this structure is crucial for developers working on the codebase.

## Core Philosophy

EduForge is built upon the **Ruby on Rails** framework, leveraging its conventions and principles where possible. The core philosophy emphasizes:

1.  **Convention over Configuration:** Following Rails defaults unless there's a compelling reason to deviate.
2.  **Separation of Concerns:** Dividing responsibilities clearly between different layers of the application (e.g., presentation, business logic, data persistence).
3.  **Developer Productivity:** Utilizing Rails features and complementary patterns (like ViewComponent and Interactors) to enable efficient development.
4.  **Maintainability & Testability:** Structuring code in a way that is easy to understand, modify, and test.

## Main Architectural Layers & Patterns

EduForge primarily follows the **Model-View-Controller (MVC)** pattern, enhanced with specific patterns and libraries for better organization and functionality:

1.  **Model (Active Record):**
    *   **Location:** `app/models/`
    *   **Responsibility:** Represents the application's data and logic directly related to that data (validations, associations, simple data manipulation). Interacts with the PostgreSQL database via Active Record.

2.  **View (Action View + ViewComponent + HAML):**
    *   **Location:** `app/views/`, `app/components/`
    *   **Responsibility:** Handles the presentation layer – generating the HTML sent to the user's browser.
    *   **Technologies:**
        *   **HAML:** Used as the primary templating language (`.html.haml` files) for cleaner syntax.
        *   **ViewComponent:** Encapsulates reusable UI elements with their own logic and templates (`app/components/`). This is preferred over complex helpers or partials for better testability and organization. See [Using ViewComponents for UI Elements](Using-ViewComponents-for-UI-Elements).

3.  **Controller (Action Controller + Pundit):**
    *   **Location:** `app/controllers/`
    *   **Responsibility:** Handles incoming HTTP requests, interacts with models or interactors to fetch/manipulate data, performs authorization checks, and selects the appropriate view to render or redirects the user. Controllers aim to be "thin".
    *   **Authorization:** Uses **Pundit** (`app/policies/`) for managing user permissions. Actions typically include `authorize @record` or use `policy_scope` for collections. See [Authorization with Pundit Policies](Authorization-with-Pundit-Policies).

4.  **Interactors (Interactor Gem):**
    *   **Location:** `app/interactors/`
    *   **Responsibility:** Encapsulates complex business logic or workflows that involve multiple steps or models, keeping controllers and models focused. They represent single use cases.
    *   **Example:** `EnrollInProgrammingCourse` handles the logic of enrolling a user, potentially including checks, notifications, etc. See [Implementing Business Logic with Interactors](Implementing-Business-Logic-with-Interactors).

5.  **Frontend (Hotwire + Stimulus + Tailwind CSS):**
    *   **Location:** `app/javascript/`, `app/assets/stylesheets/`, `app/views/`, `app/components/`
    *   **Responsibility:** Provides a dynamic and responsive user interface.
    *   **Approach:** Primarily uses **Hotwire** (Turbo Drive, Frames, Streams) for an "HTML-over-the-wire" approach, minimizing the need for large amounts of custom JavaScript for common UI updates.
    *   **Stimulus:** (`app/javascript/controllers/`) Used for specific client-side behaviors that go beyond Hotwire's scope, connecting JavaScript logic declaratively to HTML elements (e.g., controlling the Ace Editor, sidebar toggling, dropdowns).
    *   **Tailwind CSS:** (`app/assets/tailwind/`, `tailwind.config.js`) A utility-first CSS framework used for styling the entire application.

6.  **Database (PostgreSQL):**
    *   The primary persistence layer.
    *   Schema managed via Active Record Migrations (`db/migrate/`).
    *   Schema format is `:sql` (`db/structure.sql`) for better compatibility with PostgreSQL-specific features.
    *   Uses `timestamptz` for all datetime columns for robust timezone handling (`config/initializers/postgres.rb`).

7.  **Background Jobs (Active Job + Sidekiq):**
    *   **Location:** `app/jobs/`
    *   **Responsibility:** Handles tasks that should be performed outside the request-response cycle (e.g., sending emails, processing complex calculations).
    *   **Adapter:** Uses **Sidekiq** (redis-backed) in production for reliability.

8.  **Authentication (Devise):**
    *   **Location:** Integrated into `User` model, `config/initializers/devise.rb`, `app/views/devise/`
    *   **Responsibility:** Manages user sign-up, sign-in, password recovery, etc.

9.  **File Storage (Active Storage):**
    *   **Responsibility:** Handles file uploads and storage (e.g., user avatars, course cover images).
    *   **Configuration:** `config/storage.yml`. Uses local disk storage in development/test.

## Simplified Request Lifecycle Example

1.  User requests a page (e.g., `/programming_courses/my-course`).
2.  **Router** (`config/routes.rb`) matches the URL to a controller action (e.g., `ProgrammingCoursesController#show`).
3.  **Controller** action is invoked.
4.  **Authentication** (Devise `before_action`) checks if user is logged in, if required.
5.  **Authorization** (Pundit `authorize`) checks if the current user is allowed to view this specific course.
6.  **Controller** interacts with the **Model** (`ProgrammingCourse.friendly.find(...)`) to fetch data.
7.  (If applicable) **Controller** might call an **Interactor** for more complex actions.
8.  **Controller** selects a **View** template (`app/views/programming_courses/show.html.haml`).
9.  **View** rendering process begins:
    *   Layout (`app/views/layouts/application.html.haml`) is rendered.
    *   View template is rendered.
    *   **Helpers** (`app/helpers/`) provide utility methods.
    *   **ViewComponents** (`app/components/`) are rendered for specific UI parts (e.g., header, sidebar).
10. Rendered HTML (+ CSS/JS assets linked via helpers) is sent back to the browser.
11. **Hotwire/Stimulus** handle subsequent dynamic interactions on the client-side.

## Key Directory Mapping Summary

*   **Data & Core Logic:** `app/models/`
*   **Request Handling:** `app/controllers/`
*   **Presentation:** `app/views/`, `app/components/`, `app/helpers/`
*   **Complex Business Logic:** `app/interactors/`
*   **Authorization Rules:** `app/policies/`
*   **Frontend JavaScript:** `app/javascript/`
*   **Styling:** `app/assets/stylesheets/`, `tailwind.config.js`
*   **Background Tasks:** `app/jobs/`
*   **Configuration:** `config/`
*   **Database Schema:** `db/`
*   **Tests:** `spec/`

## Further Reading

For more details on specific parts of the architecture, refer to the dedicated wiki pages:

*   [Using ViewComponents for UI Elements](Using-ViewComponents-for-UI-Elements)
*   [Implementing Business Logic with Interactors](Implementing-Business-Logic-with-Interactors)
*   [Authorization with Pundit Policies](Authorization-with-Pundit-Policies)
*   [Frontend Interactions with Hotwire (Turbo & Stimulus)](Frontend-Interactions-with-Hotwire-(Turbo-&-Stimulus))
*   [Project Directory Structure Explained](Project-Directory-Structure-Explained)

---

This overview should provide a solid understanding of how EduForge is structured. Please update this document if significant architectural changes are made.
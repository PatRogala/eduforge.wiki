This page provides a high-level overview of the major libraries, frameworks, and tools (dependencies) used in the EduForge project. Understanding these core components is essential for effective development. This is not an exhaustive list; for the complete set, refer to the `Gemfile` (Ruby) and `package.json` (JavaScript).

## Core Framework & Backend

*   **Ruby on Rails (Gem: `rails`)**
    *   **Purpose:** The foundation of the application. Provides the MVC (Model-View-Controller) architecture, routing, database interaction (Active Record), background jobs (Active Job), and many other core web development features.
    *   **Why Chosen:** A mature, productive, and convention-over-configuration framework well-suited for building complex web applications.

*   **Hotwire (Gems: `hotwire-rails`, JS: `@hotwired/turbo-rails`, `@hotwired/stimulus`)**
    *   **Purpose:** Provides a modern approach to building interactive web applications primarily using server-rendered HTML, minimizing the need for custom JavaScript for many common dynamic interactions. Includes Turbo (Drive, Frames, Streams) and Stimulus (JavaScript framework for connecting JS controllers to HTML elements).
    *   **Why Chosen:** Aligns well with Rails philosophy, speeds up development for many UI patterns, and reduces JavaScript complexity.

*   **ViewComponent (Gem: `view_component`)**
    *   **Purpose:** Enables the creation of reusable, testable, and encapsulated UI components within Rails views. Used extensively in `app/components/`.
    *   **Why Chosen:** Improves view code organization, testability, and maintainability compared to traditional Rails partials or helpers for complex UI elements.

*   **HAML (Gem: `haml-rails`)**
    *   **Purpose:** An alternative templating engine to ERB, known for its concise syntax based on indentation. Used for writing views (`.html.haml`).
    *   **Why Chosen:** Preferred for its readability and brevity by the development team.

*   **Interactor (Pattern, Gem: `interactor`)**
    *   **Purpose:** Used to encapsulate complex business logic operations into single, testable units (e.g., `EnrollInProgrammingCourse`). Helps keep controllers and models lean. Found in `app/interactors/`.
    *   **Why Chosen:** Promotes separation of concerns and improves the testability and clarity of complex business processes.

*   **Sidekiq (Gem: `sidekiq`)**
    *   **Purpose:** A redis-backed queuing system for Active Job, used in production for processing background tasks reliably.
    *   **Why Chosen:** Most popular solution, integrates well.

## Frontend (JavaScript & CSS)

*   **Tailwind CSS (JS Package: `tailwindcss`, Gem: `tailwindcss-rails`)**
    *   **Purpose:** A utility-first CSS framework used for styling the application. Provides low-level utility classes to build custom designs directly in the markup.
    *   **Why Chosen:** Offers high flexibility, promotes consistency, and avoids writing large amounts of custom CSS. Configuration in `tailwind.config.js`. Built via `bun run build:css`.

*   **Bun (Tool)**
    *   **Purpose:** A fast JavaScript runtime, bundler, and package manager. Used to install JS dependencies (`bun install`) and build frontend assets (`bun run build`). Configuration in `bun.config.js`.
    *   **Why Chosen:** Offers significant performance improvements over traditional Node.js tooling (npm/yarn, webpack/esbuild).

*   **Ace Editor (JS Package: `ace-builds`)**
    *   **Purpose:** A standalone code editor embedded in the frontend for programming tasks (e.g., entering initial code, solutions, test cases). Integrated via the `AceEditorController` Stimulus controller.
    *   **Why Chosen:** Feature-rich, highly customizable, and supports various languages and themes. Custom styling in `app/assets/stylesheets/ace-editor.css`.

*   **ActionText / Trix Editor (Gem: `actiontext`, JS: `trix`, `@rails/actiontext`)**
    *   **Purpose:** Provides rich text editing capabilities for fields like course descriptions and lesson content.
    *   **Why Chosen:** Default Rails solution for rich text, integrates seamlessly with Active Storage for attachments. Custom styling in `app/assets/stylesheets/actiontext.css`.

*   **Highlight.js (JS Package: `highlight.js`)**
    *   **Purpose:** Used for syntax highlighting of code blocks rendered within ActionText content. Integrated via the `HighlightCodeBlockController`.
    *   **Why Chosen:** Popular and supports a wide range of languages.

## Database & Data Management

*   **PostgreSQL (Database Server, Gem: `pg`)**
    *   **Purpose:** The relational database used to store all application data. The `pg` gem is the Ruby adapter allowing Rails (Active Record) to communicate with PostgreSQL.
    *   **Why Chosen:** Robust, feature-rich, and reliable open-source relational database suitable for complex applications. Note the use of `timestamptz` configured in `config/initializers/postgres.rb`.

*   **FriendlyId (Gem: `friendly_id`)**
    *   **Purpose:** Creates human-readable slugs for URLs instead of using IDs (e.g., `/programming-courses/introduction-to-ruby` instead of `/programming_courses/1`). Used in models like `ProgrammingCourse`.
    *   **Why Chosen:** Improves SEO and user experience. Configuration in `config/initializers/friendly_id.rb`.

*   **Solid Cache (Gem: `solid_cache`)**
    *   **Purpose:** A database-backed caching store for Rails, used in production.
    *   **Why Chosen:** Official Rails solution, leverages the database, suitable for environments where dedicated cache servers (like Redis/Memcached) might not be available or desired initially. Configuration in `config/cache.yml` and `config/environments/production.rb`.

## Authentication & Authorization

*   **Devise (Gem: `devise`)**
    *   **Purpose:** Handles user authentication (sign up, sign in, password recovery, etc.).
    *   **Why Chosen:** De facto standard for authentication in the Rails ecosystem, flexible and feature-rich. Configuration in `config/initializers/devise.rb`.

*   **Pundit (Gem: `pundit`)**
    *   **Purpose:** Manages authorization (determining what actions a logged-in user is allowed to perform). Uses policy classes located in `app/policies/`.
    *   **Why Chosen:** Simple, object-oriented approach to authorization that integrates well with Rails controllers.

## Development & Testing Tools

*   **RSpec (Gem: `rspec-rails`)**
    *   **Purpose:** The primary testing framework used for writing unit, integration, and component tests. Specs are located in the `spec/` directory.
    *   **Why Chosen:** Popular and expressive BDD (Behavior-Driven Development) framework for Ruby.

*   **Factory Bot (Gem: `factory_bot_rails`)**
    *   **Purpose:** Used to create test data (factories) in a structured way, making tests easier to write and maintain. Definitions in `spec/factories.rb`.
    *   **Why Chosen:** Standard tool for creating test fixtures in Rails applications.

*   **Shoulda Matchers (Gem: `shoulda-matchers`)**
    *   **Purpose:** Provides concise, one-liner RSpec matchers for testing common Rails functionality (validations, associations, etc.).
    *   **Why Chosen:** Reduces boilerplate code in model specs.

*   **SimpleCov (Gem: `simplecov`)**
    *   **Purpose:** Measures code coverage during test runs.
    *   **Why Chosen:** Standard tool for tracking test coverage in Ruby projects.

*   **Lookbook (Gem: `lookbook`)**
    *   **Purpose:** A development tool for previewing ViewComponents in isolation. Previews are defined in `app/previews/`. Accessible at `/lookbook` in development.
    *   **Why Chosen:** Greatly aids frontend component development and provides a living style guide.

*   **Prosopite (Gem: `prosopite`)**
    *   **Purpose:** Detects N+1 database query problems during development and testing.
    *   **Why Chosen:** Helps identify and fix performance bottlenecks related to inefficient database queries.

*   **Strong Migrations (Gem: `strong_migrations`)**
    *   **Purpose:** Checks database migrations for potentially unsafe operations that could cause downtime in production.
    *   **Why Chosen:** Helps prevent common migration pitfalls.

*   **PgHero (Gem: `pghero`)**
    *   **Purpose:** Provides a dashboard for monitoring PostgreSQL performance and health (database size, slow queries, index usage, etc.). Mounted at `/pghero` for admin users.
    *   **Why Chosen:** Useful tool for database diagnostics.

## Deployment & Operations

*   **Kamal (Tool, Gem: `kamal-rails`)**
    *   **Purpose:** The deployment tool used to deploy the application to production servers using Docker containers. Configuration in `config/deploy.yml`.
    *   **Why Chosen:** Modern, simple deployment tool from the creators of Rails/Basecamp, leveraging Docker.

*   **Lograge (Gem: `lograge`)**
    *   **Purpose:** Cleans up Rails' default verbose logging in production, outputting logs in a more structured format (JSON in this case). Configuration in `config/environments/production.rb`.
    *   **Why Chosen:** Essential for effective log parsing and analysis in production environments.

---

This overview should provide a good starting point for understanding the technological landscape of EduForge. Refer to the individual documentation for each tool or library for more in-depth information.
Understanding the layout of the EduForge codebase is key to navigating and contributing effectively. This guide outlines the main directories and their purposes within this standard Ruby on Rails application, highlighting areas with project-specific conventions.

## Root Directory

Files at the top level of the project:

*   `Gemfile` & `Gemfile.lock`: Define and lock Ruby gem dependencies (managed by Bundler).
*   `package.json` & `bun.lockb`: Define and lock JavaScript package dependencies (managed by Bun).
*   `bun.config.js`: Configuration file for the Bun JavaScript bundler/builder.
*   `README.md`: The main project overview, setup instructions, and contribution guidelines.
*   `Dockerfile.dev`: Instructions for building the development Docker image.
*   `docker-compose.yml`: Defines the services (Rails app, database, Redis) for the Docker development environment.
*   `.ruby-version`: Specifies the required Ruby version for the project (used by version managers like rbenv).
*   `.rubocop.yml`: Configuration for the RuboCop code style checker.
*   `Procfile.dev`: Defines processes (Rails server, asset builders) managed by Foreman when running `bin/dev`.
*   `Rakefile`: Defines Rake tasks available via `bin/rails`.
*   `config.ru`: Rackup file used by servers like Puma to start the application.

## `app/`

This is the heart of the application, containing the core code.

*   `app/assets/`
    *   `stylesheets/`: Contains CSS files. Note the presence of `actiontext.css`, `ace-editor.css`, and the `tailwind/` subdirectory for the main Tailwind entry point (`application.css`). Asset building is primarily handled via Bun and Tailwind CLI, outputting to `app/assets/builds/`.
    *   `images/`: Static image assets (if any).
    *   `builds/`: **(Gitignored)** Compiled CSS and JavaScript output. Do not edit files here directly.
*   `app/components/`: **(Project Specific)** Contains ViewComponent classes (`.rb`), templates (`.html.haml`), and potentially associated assets or locale files (`.yml`). Follows conventions like `flash/flash_message_component.rb`. See [Using ViewComponents for UI Elements](Using-ViewComponents-for-UI-Elements).
*   `app/controllers/`
    *   Contains Rails controllers responsible for handling web requests.
    *   `application_controller.rb`: Base controller with common logic (like authentication methods, Pundit setup).
    *   `concerns/`: (If used) Modules mixed into controllers for shared functionality.
    *   `instructor/`: Namespace for controllers specific to the instructor role (e.g., `instructor/programming_courses_controller.rb`).
*   `app/helpers/`: Contains helper modules providing methods accessible in views. `application_helper.rb` is the base helper.
*   `app/interactors/`: **(Project Specific)** Houses Interactor objects that encapsulate specific business logic workflows (e.g., `enroll_in_programming_course.rb`). See [Implementing Business Logic with Interactors](Implementing-Business-Logic-with-Interactors).
*   `app/javascript/`
    *   `application.js`: Main JavaScript entry point, imports Turbo, Stimulus controllers, ActionText, etc.
    *   `controllers/`: Contains Stimulus controllers (e.g., `ace_editor_controller.js`, `sidebar_controller.js`).
*   `app/jobs/`: Contains Active Job classes for background processing (e.g., defined via Sidekiq). `application_job.rb` is the base job class.
*   `app/mailers/`: Contains Action Mailer classes for sending emails. `application_mailer.rb` is the base mailer.
*   `app/models/`
    *   Contains Active Record models representing database tables and their logic.
    *   `application_record.rb`: Base model class.
    *   `concerns/`: (If used) Modules mixed into models for shared functionality.
*   `app/policies/`: **(Project Specific)** Contains Pundit policy classes defining authorization rules (e.g., `instructor/programming_course_policy.rb`). `application_policy.rb` is the base policy. See [Authorization with Pundit Policies](Authorization-with-Pundit-Policies).
*   `app/previews/`: **(Project Specific)** Contains Lookbook previews for ViewComponents, allowing isolated development and viewing at `/lookbook` in the development environment (e.g., `flash_component_preview.rb`). See [Previewing Components with Lookbook](Previewing-Components-with-Lookbook).
*   `app/views/`
    *   Contains view templates, primarily `.html.haml` files.
    *   `layouts/`: Application-wide layout templates (`application.html.haml`, `lookbook.html.haml`).
    *   Organized into subdirectories matching controller names (e.g., `app/views/courses/`, `app/views/instructor/programming_courses/`).
    *   `devise/`: Views specific to Devise authentication.
    *   `shared/`: Reusable view partials potentially used across different controllers.
    *   `pwa/`: Templates for Progressive Web App manifest and service worker.

## `bin/`

Contains executable scripts for development and application tasks.

*   `rails`: The Rails command-line interface wrapper.
*   `bundle`: Bundler executable wrapper.
*   `dev`: Script to start the development environment (uses `Procfile.dev`).
*   `setup`: Script for initial application setup.
*   `kamal`: Kamal deployment script.
*   `rake`: Rake task runner wrapper.

## `config/`

Configuration files for the application.

*   `application.rb`: Core application configuration.
*   `environment.rb`: Initializes the Rails application.
*   `environments/`: Environment-specific configurations (`development.rb`, `test.rb`, `production.rb`). Note specific settings for Lograge, Solid Cache in `production.rb`.
*   `initializers/`: Code executed during application boot. Contains important setup for Devise, FriendlyId, Pundit, Strong Migrations, Lograge, Postgres Timestamps, etc.
*   `locales/`: Internationalization (I18n) translation files (`.yml`).
*   `database.yml`: Database connection configurations for different environments.
*   `routes.rb`: Defines application URL routing.
*   `cable.yml`: Action Cable configuration (if used).
*   `puma.rb`: Configuration for the Puma web server.
*   `deploy.yml`: **(Project Specific)** Configuration for Kamal deployment.
*   `cache.yml`: Configuration for Solid Cache.
*   `storage.yml`: Configuration for Active Storage backend services.

## `db/`

Database-related files.

*   `migrate/`: Contains database migration files (timestamped Ruby scripts).
*   `structure.sql`: **(Primary Schema File)** SQL representation of the current database schema (used because `config.active_record.schema_format = :sql` in `application.rb`).
*   `seeds.rb`: Script to populate the database with initial seed data (e.g., default roles). Run via `bin/rails db:seed`.
*   `cache_schema.rb`: Schema definitions potentially used for Solid Cacheif using separate databases (often managed by the gems themselves).

## `lib/`

Custom modules and libraries that don't fit neatly into the standard `app/` structure.

*   `assets/`: Static assets not part of the standard pipeline (if any).
*   `tasks/`: Custom Rake tasks (`.rake` files).

## `log/`

**(Gitignored)** Log files for different environments (e.g., `development.log`, `production.log`, `lograge_production.log`).

## `public/`

Files accessible directly by the web server.

*   Error pages (`404.html`, `422.html`, `500.html`, `406-unsupported-browser.html`).
*   `assets/`: **(Gitignored)** Statically compiled assets (legacy, usually not used with modern asset pipelines like Bun/Propshaft).
*   `favicon.ico`, `robots.txt`, etc.

## `spec/`

Contains all the tests written using RSpec.

*   `factories.rb`: Factory Bot definitions for creating test data.
*   `rails_helper.rb` & `spec_helper.rb`: RSpec configuration and helper setup.
*   `support/`: Custom RSpec helpers and configurations.
*   Subdirectories matching `app/` structure (`models/`, `controllers/`, `requests/`, `components/`, `policies/`, `interactors/`, `jobs/`, etc.) containing the actual test files (`_spec.rb`).

## `storage/`

**(Gitignored)** Used by Active Storage (when using the `:local` service) to store uploaded files.

## `tmp/`

**(Gitignored)** Temporary files used by Rails and other processes (cache, process IDs, sockets, etc.).

## `vendor/`

**(Gitignored)** Third-party code not managed by Bundler or Bun (rarely used in modern projects).

---

This structure provides a clear separation of concerns and follows Rails conventions, with specific additions like `app/components`, `app/interactors`, and `app/policies` reflecting the chosen design patterns for EduForge.
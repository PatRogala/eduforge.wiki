This guide provides detailed steps for setting up the EduForge project for local development on your machine **without** using Docker. It assumes you have the necessary prerequisite software installed. For Docker-based setup, please refer to the [Docker Development Environment Guide](Docker-Development-Environment-Guide) wiki page or the main README.

## Prerequisites

Before you begin, ensure you have the following installed on your system. Using a version manager (like `rbenv` for Ruby, `nvm` or `fnm` for Node) is highly recommended.

1.  **Ruby:** Version `3.4.2` (Check `.ruby-version` for the exact version).
    *   *Installation Guide:* [https://www.ruby-lang.org/en/documentation/installation/](https://www.ruby-lang.org/en/documentation/installation/)
    *   *Version Manager (Recommended):* [rbenv](https://github.com/rbenv/rbenv), [RVM](https://rvm.io/)

2.  **PostgreSQL:** Version `17` or compatible.
    *   *Installation Guide:* [https://www.postgresql.org/download/](https://www.postgresql.org/download/)
    *   Ensure the PostgreSQL server can be started and you have a user with database creation privileges.

3.  **Node.js:** Required for JavaScript runtime tasks and by Bun. Check `package.json` or Bun documentation for compatible versions if needed.
    *   *Installation Guide:* [https://nodejs.org/](https://nodejs.org/)
    *   *Version Manager (Recommended):* [nvm](https://github.com/nvm-sh/nvm), [fnm](https://github.com/Schniz/fnm)

4.  **Bun:** Used for JavaScript package management and asset building.
    *   *Installation Guide:* [https://bun.sh/docs/installation](https://bun.sh/docs/installation)

5.  **Build Tools:** Necessary for compiling native extensions for some Ruby gems.
    *   **macOS:** Xcode Command Line Tools (`xcode-select --install`)
    *   **Debian/Ubuntu:** `sudo apt-get update && sudo apt-get install build-essential libpq-dev` (libpq-dev is for the `pg` gem)
    *   **Fedora/CentOS/RHEL:** `sudo dnf groupinstall "Development Tools" && sudo dnf install libpq-devel`

## Step-by-Step Installation

1.  **Clone the Repository:**
    Get the project code onto your local machine.
    ```bash
    git clone https://github.com/PatRogala/eduforge.git
    cd eduforge
    ```

2.  **Install Ruby Dependencies (Gems):**
    Install all the required Ruby gems defined in the `Gemfile`.
    ```bash
    bundle install
    ```
    *   *Troubleshooting:* If you encounter errors related to native extensions (like `pg` or `nokogiri`), ensure you have the necessary build tools and libraries installed (see Prerequisites).

3.  **Install JavaScript Dependencies:**
    Install Node.js packages defined in `package.json` using Bun.
    ```bash
    bun install
    ```

4.  **Configure Database Connection (`config/database.yml`):**
    The application needs to know how to connect to your local PostgreSQL instance.
    *   Open `config/database.yml`.
    *   Review the `development:` section. The default configuration might look like this:
        ```yaml
        development:
          <<: *default
          database: eduforge_development
          # Ensure these match your *local* PostgreSQL setup:
          # host: localhost # Often needed if not using Docker
          # username: your_postgres_user # If not 'postgres'
          # password: your_postgres_password # If you set one
          # port: 5432 # If not the default
        ```
    *   **Important:** Adjust the `host`, `username`, `password`, and `port` settings if your local PostgreSQL setup differs from the defaults (which often assume a user named `postgres` with password `postgres` accessible via `localhost`).
    *   **Do not commit sensitive credentials directly to this file.** For shared or production environments, use environment variables.

5.  **Setup PostgreSQL Database:**
    *   **Ensure PostgreSQL Server is Running:** Start your local PostgreSQL server if it's not already running. Common commands:
        *   *macOS (Homebrew):* `brew services start postgresql`
        *   *Linux (systemd):* `sudo systemctl start postgresql` or `sudo service postgresql start`
    *   **Create, Migrate, and Seed:** Run the Rails tasks to prepare the database schema and initial data (like user roles).
        ```bash
        bin/rails db:setup
        ```
        *This command is a shortcut for:*
        *   `bin/rails db:create` (Creates the `eduforge_development` database)
        *   `bin/rails db:schema:load` (Loads the schema from `db/structure.sql`)
        *   `bin/rails db:seed` (Runs `db/seeds.rb` to create initial roles)

6.  **Build Frontend Assets:**
    Compile JavaScript and CSS assets. While `bin/dev` usually handles this automatically via its Procfile configuration, running it manually can be useful for troubleshooting.
    ```bash
    bun run build      # Compiles JavaScript (from app/javascript/application.js)
    bun run build:css  # Compiles Tailwind CSS (from app/assets/tailwind/application.css)
    ```

7.  **Start the Development Server:**
    Use the provided development script, which typically uses Foreman to manage multiple processes (Rails server, asset builders/watchers) defined in `Procfile.dev`.
    ```bash
    bin/dev
    ```

## Verification

1.  **Open your Browser:** Navigate to `http://localhost:3000`.
2.  **Check the Homepage:** You should see the EduForge homepage load without errors.
3.  **Test Basic Functionality:** Try signing up for a new account or navigating to different public pages (like the courses index if available).

## Common Issues & Troubleshooting

*   **`bundle install` Fails:**
    *   *Native Extensions:* Ensure build tools and library headers (like `libpq-dev` for the `pg` gem) are installed (see Prerequisites). Check the error messages for specific missing libraries.
    *   *Ruby Version Mismatch:* Make sure your active Ruby version matches the one specified in `.ruby-version` (`rbenv local` or `rvm use`).
*   **`bun install` Fails:**
    *   *Node.js/Bun Version:* Ensure you have compatible versions of Node.js and Bun installed.
    *   *Network Issues:* Check your internet connection.
*   **Database Connection Errors (`could not connect to server`, `password authentication failed`):**
    *   Verify your PostgreSQL server is running.
    *   Double-check the `host`, `username`, `password`, and `port` in `config/database.yml` match your local PostgreSQL configuration *exactly*.
    *   Ensure the specified PostgreSQL user has permission to connect and create databases.
*   **`bin/rails db:create` Fails (Permission Denied):**
    *   Your PostgreSQL user might lack the necessary privileges. You might need to grant `CREATEDB` privilege or use a superuser for the initial setup.
*   **Asset Compilation Errors (CSS/JS not loading correctly):**
    *   Check the output of `bin/dev` for errors from `bun run build` or `bun run build:css`.
    *   Ensure `app/assets/builds/` directory exists and is writable.
    *   Try running `bun run build` and `bun run build:css` manually to see detailed errors.
*   **`bin/dev` Fails to Start:**
    *   Ensure Foreman (or the tool specified in `bin/dev`) is installed (`gem install foreman` if needed).
    *   Check `Procfile.dev` for correct command definitions.

## Useful Development Commands

*   `bin/dev`: Start the development server (Rails, JS/CSS watchers).
*   `bin/rails console` / `bin/rails c`: Open the Rails interactive console.
*   `bin/rails dbconsole` / `bin/rails db`: Open the database console (psql).
*   `bin/rails routes`: List all defined application routes.
*   `bin/rails spec`: Run the RSpec test suite.
*   `bin/rails db:migrate`: Run pending database migrations.
*   `bin/rails db:rollback`: Rollback the last migration.
*   `bin/rails generate` / `bin/rails g`: Generate code (e.g., `bin/rails g model Course`).
*   `bundle exec rubocop`: Run the code style checker.
*   `bun run build` / `bun run build:css`: Manually build frontend assets.

## Next Steps

With the local development environment set up, you might want to explore:

*   [Project Directory Structure Explained](Project-Directory-Structure-Explained)
*   [Architectural Overview](Architectural-Overview)
*   [Testing Strategy (RSpec)](Testing-Strategy-(RSpec))
*   [Previewing Components with Lookbook](Previewing-Components-with-Lookbook)
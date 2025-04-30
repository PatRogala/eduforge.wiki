This guide provides detailed instructions for setting up and using the Docker-based development environment for the EduForge project. Using Docker ensures a consistent and isolated environment, minimizing conflicts with dependencies installed directly on your host machine.

## Prerequisites

Before you start, you need Docker installed on your system:

1.  **Docker Engine:** The core Docker runtime.
2.  **Docker Compose:** The tool for defining and running multi-container Docker applications (often included with Docker Desktop).

*   **Recommended:** [Docker Desktop](https://www.docker.com/products/docker-desktop/) (Includes Docker Engine and Docker Compose for macOS and Windows).
*   *Linux Users:* You might install Docker Engine and the Docker Compose plugin separately. Follow the official Docker installation guides for your distribution.

Verify your installation:
```bash
docker --version
docker compose version
```

## Core Docker Files

Two main files define our Docker environment:

1.  **`Dockerfile.dev`:**
    *   This file contains instructions to build the *development* Docker image for the `eduforge` service.
    *   It starts from a base Ruby image, installs necessary OS packages (like PostgreSQL client libraries, Node.js, Bun), sets up the working directory, installs Ruby gems (`bundle install`), and installs JavaScript packages (`bun install`).
    *   It's optimized for development, often copying the `Gemfile` and `package.json` first to leverage Docker's layer caching.

2.  **`docker-compose.yml`:**
    *   This file defines the services, networks, and volumes that make up the development environment.
    *   **Services:**
        *   `eduforge`: The main Rails application container, built using `Dockerfile.dev`. It runs the `bin/dev` command to start the Rails server and asset watchers.
        *   `postgresql`: Runs the PostgreSQL database server using an official image.
        *   `redis`: Runs a Redis server, used for background jobs and Sidekiq.
    *   **Volumes:**
        *   `.:/app`: Mounts your local project directory into the `eduforge` container at `/app`. This allows code changes on your host machine to be reflected immediately inside the container without rebuilding the image.
        *   Named Volumes (`postgres`, `redisdata`, `bundler_cache`): Persist data between container runs (e.g., database contents, Redis data, installed gems).
    *   **Ports:** Maps port `3000` on your host machine to port `3000` inside the `eduforge` container, allowing you to access the Rails app via `http://localhost:3000`.
    *   **Dependencies:** `depends_on` ensures that `postgresql` and `redis` services are started before the `eduforge` service attempts to connect to them.
    *   **Healthcheck:** The `postgresql` service has a health check to ensure the database is ready before dependent services fully start or consider it healthy.

## Step-by-Step Setup

1.  **Clone the Repository (if you haven't already):**
    ```bash
    git clone https://github.com/PatRogala/eduforge.git
    cd eduforge
    ```

2.  **Build and Start Containers:**
    This command builds the `eduforge` image based on `Dockerfile.dev` (if it doesn't exist or if the Dockerfile changed) and starts all defined services (`eduforge`, `postgresql`, `redis`).
    ```bash
    docker compose up --build
    ```
    *   The `--build` flag is essential the first time or whenever you modify `Dockerfile.dev`.
    *   You'll see output from all the containers interleaved in your terminal. Wait until you see messages indicating the services are running and healthy (especially PostgreSQL).

3.  **Set Up the Database:**
    Open a **new, separate terminal window** (leave the `docker compose up` command running in the first one). Navigate to the *same* `eduforge` project directory and run:
    ```bash
    docker compose exec eduforge bin/rails db:setup
    ```
    *   `docker compose exec eduforge ...`: Executes the command (`bin/rails db:setup`) inside the *running* `eduforge` container.
    *   `bin/rails db:setup`: Creates the database, loads the schema (`db/structure.sql`), and runs the seeds (`db/seeds.rb`).

## Verification

1.  **Open your Browser:** Navigate to `http://localhost:3000`.
2.  **Check the Homepage:** You should see the EduForge homepage load without errors.
3.  **Check Logs:** Review the output in the terminal where `docker compose up` is running. Look for any error messages from the `eduforge`, `postgresql`, or `redis` containers.
4.  **Test Basic Functionality:** Try signing up or accessing public pages.

## Daily Usage & Common Commands

*   **Start Environment:** (If containers are stopped)
    ```bash
    docker compose up
    ```
    *(No `--build` needed unless `Dockerfile.dev` changed).*

*   **Stop Environment:** (Gracefully stops and removes containers)
    ```bash
    docker compose down
    ```

*   **Stop and Remove Volumes:** (Use with caution - **deletes database data**)
    ```bash
    docker compose down -v
    ```

*   **View Logs:** (Follow logs from the Rails container)
    ```bash
    docker compose logs -f eduforge
    ```
    (Use `docker compose logs -f` to see logs from all services).

*   **Run Rails Console:**
    ```bash
    docker compose exec eduforge bin/rails console
    ```

*   **Run Database Console (psql):**
    ```bash
    docker compose exec eduforge bin/rails dbconsole
    # Or directly:
    # docker compose exec postgresql psql -U postgres -d eduforge_development
    ```

*   **Run Migrations:**
    ```bash
    docker compose exec eduforge bin/rails db:migrate
    ```

*   **Run Tests (RSpec):**
    ```bash
    docker compose exec eduforge bin/rails spec
    ```

*   **Run Any Other Rake Task or Command:**
    ```bash
    docker compose exec eduforge [your_command_here]
    # Example: docker compose exec eduforge bundle exec rubocop
    ```

*   **Rebuild the Rails Image:** (Needed after changing `Dockerfile.dev` or base images)
    ```bash
    docker compose build eduforge
    ```
    *(Then run `docker compose up` again).*

*   **List Running Containers:**
    ```bash
    docker compose ps
    ```

## Understanding the Environment

*   **Code Synchronization:** Changes you make to the code in your local project directory are immediately reflected inside the `eduforge` container because the directory is mounted as a volume (`.:/app`). You don't need to rebuild the image for code changes.
*   **Database Persistence:** The PostgreSQL data is stored in the named volume `postgres`. This means your database contents persist even if you run `docker compose down` and `docker compose up`. Only `docker compose down -v` or manually removing the volume will delete the data.
*   **Gem Persistence:** Gems are installed into a named volume (`bundler_cache`) to speed up subsequent builds and container starts.
*   **Networking:** Containers within the same `docker-compose.yml` file are on a shared Docker network. The `eduforge` service can connect to the database using the service name `postgresql` as the host in `config/database.yml`.

## Troubleshooting

*   **Build Failures (`docker compose up --build`):**
    *   Check the output carefully for errors during the `Dockerfile.dev` steps (e.g., `apt-get` failures, `bundle install` errors, `bun install` errors).
    *   Ensure you have a stable internet connection.
    *   Try removing intermediate build cache: `docker builder prune`.
*   **Container(s) Failing to Start:**
    *   Check logs: `docker compose logs [service_name]` (e.g., `docker compose logs eduforge`).
    *   Check dependencies: Ensure `postgresql` and `redis` started correctly first.
    *   Port Conflicts: Make sure port `3000` (or others defined) is not already in use on your host machine.
*   **Database Connection Errors in Rails App:**
    *   Verify the `postgresql` container is running and healthy: `docker compose ps`. Check its logs: `docker compose logs postgresql`.
    *   Ensure `config/database.yml` in the `development` section uses `host: postgresql`.
    *   Make sure the database user/password match the `POSTGRES_USER` and `POSTGRES_PASSWORD` environment variables in `docker-compose.yml`.
*   **Slow Performance (Especially macOS/Windows):**
    *   File system synchronization between the host and the container (`.:/app`) can sometimes be slow.
    *   Check Docker Desktop settings for file sharing implementation (e.g., VirtioFS is often faster than gRPC FUSE on macOS). Performance can vary.
*   **Permission Errors:**
    *   Rarely, file ownership inside the container might cause issues. If you encounter permission errors when Rails tries to write files (e.g., to `tmp/`), you might need to adjust permissions or ownership, potentially by executing `chown` inside the container (`docker compose exec eduforge chown ...`).

## Further Reading

*   [Detailed Local Development Setup](Detailed-Local-Development-Setup) (Non-Docker alternative)
*   [Architectural Overview](Architectural-Overview)
*   [Testing Strategy (RSpec)](Testing-Strategy-(RSpec))

---

*This guide aims to be comprehensive. If you encounter issues not covered here or find parts unclear, please update this page!*
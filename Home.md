# Welcome to the EduForge Project Wiki

This wiki serves as the central knowledge base for the **EduForge E-Learning Platform**. Here you'll find detailed documentation, development guides, architectural decisions, and conventions used throughout the project.

Think of this wiki as a companion to the main project [README.md](../blob/main/README.md), offering more in-depth information on specific topics.

## Getting Started

New to the project? These guides will help you get your development environment up and running quickly:

*   **[Detailed Local Development Setup](Detailed-Local-Development-Setup)**: Setting up the project directly on your machine (without Docker).
*   **[Docker Development Environment Guide](Docker-Development-Environment-Guide)**: Using Docker and Docker Compose for a containerized setup.
*   **[Key Dependencies Overview](Key-Dependencies-Overview)**: Understand the major libraries and tools we use.

## Core Architecture & Concepts

Understand how EduForge is built:

*   **[Architectural Overview](Architectural-Overview)**: A high-level look at the application structure (MVC, Components, Interactors, etc.).
*   **[Using ViewComponents for UI Elements](Using-ViewComponents-for-UI-Elements)**: Building reusable UI elements with ViewComponent.
*   **[Implementing Business Logic with Interactors](Implementing-Business-Logic-with-Interactors)**: Encapsulating complex actions using the Interactor pattern.
*   **[Authorization with Pundit Policies](Authorization-with-Pundit-Policies)**: Managing user permissions and access control.
*   **[Project Directory Structure Explained](Project-Directory-Structure-Explained)**: Where to find different parts of the codebase.

## Development Guides

Dive deeper into specific areas of development:

### Frontend

*   **[Frontend Interactions with Hotwire (Turbo & Stimulus)](Frontend-Interactions-with-Hotwire-(Turbo-&-Stimulus))**: How we build dynamic interfaces.
*   **[Writing and Using Stimulus Controllers](Writing-and-Using-Stimulus-Controllers)**: Best practices for client-side interactivity.
*   **[Styling with Tailwind CSS](Styling-with-Tailwind-CSS)**: Our approach to CSS and utility classes.
*   **[Previewing Components with Lookbook](Previewing-Components-with-Lookbook)**: Visually developing and testing ViewComponents.
*   **[Working with ActionText/Trix Editor](Working-with-ActionText-Trix-Editor)**: Handling rich text content.
*   **[Integrating the Ace Code Editor](Integrating-the-Ace-Code-Editor)**: Using the code editor for programming tasks.

### Backend & Database

*   **[Database Schema Overview](Database-Schema-Overview)**: Understanding the data models and relationships.
*   **[Writing Safe Migrations (Strong Migrations)](Writing-Safe-Migrations-(Strong-Migrations))**: Best practices for altering the database schema.
*   **[Background Job Processing with Solid Queue](Background-Job-Processing-with-Solid-Queue)**: How background tasks are handled.
*   **[Caching Strategies (Solid Cache)](Caching-Strategies-(Solid-Cache))**: Improving performance with caching.

## Testing

Ensuring code quality:

*   **[Testing Strategy (RSpec)](Testing-Strategy-(RSpec))**: Our overall approach to testing.
*   **[Using FactoryBot for Test Data](Using-FactoryBot-for-Test-Data)**: Creating test data efficiently.

## Deployment & Operations

Getting EduForge into production:

*   **[Deploying with Kamal](Deploying-with-Kamal)**: Our deployment tool and process.
*   **[Production Logging with Lograge](Production-Logging-with-Lograge)**: Understanding production logs.

## Contributing

We welcome contributions! Please see the **[Contributing section in the main README.md](../blob/main/README.md#contributing)** for guidelines on how to get involved.

---
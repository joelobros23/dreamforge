# DreamForge - T7COA5B

> Forging Ideas into Reality. Collaboratively.

[![Build Status](https://github.com/your-org/dreamforge-t7coa5b/workflows/CI/badge.svg)](https://github.com/your-org/dreamforge-t7coa5b/actions)
[![Test Coverage](https://coveralls.io/repos/github/your-org/dreamforge-t7coa5b/badge.svg?branch=main)](https://coveralls.io/github/your-org/dreamforge-t7coa5b?branch=main)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Ruby Version](https://img.shields.io/badge/ruby-3.2.2-brightgreen.svg)](https://www.ruby-lang.org/en/downloads/)
[![Rails Version](https://img.shields.io/badge/rails-7.0.8-blue.svg)](https://rubyonrails.org/)

---

## Table of Contents

- [About the Project](#about-the-project)
  - [What is DreamForge?](#what-is-dreamforge)
  - [The T7COA5B Designation](#the-t7coa5b-designation)
  - [Vision & Mission](#vision--mission)
  - [Core Philosophy](#core-philosophy)
  - [Technology Stack](#technology-stack)
- [Key Features](#key-features)
  - [Comprehensive Project & Task Management](#comprehensive-project--task-management)
  - [Real-time Collaborative Workflows](#real-time-collaborative-workflows)
  - [Interactive Dashboards & Analytics](#interactive-dashboards--analytics)
  - [Responsive & Intuitive UI/UX](#responsive--intuitive-uiux)
  - [Advanced Search & Filtering](#advanced-search--filtering)
  - [Robust Role-Based Access Control (RBAC)](#robust-role-based-access-control-rbac)
  - [Integrated File Management & Versioning](#integrated-file-management--versioning)
  - [Activity Feeds & Notifications](#activity-feeds--notifications)
  - [Extensibility & API (Future)](#extensibility--api-future)
- [Installation](#installation)
  - [Prerequisites](#prerequisites)
  - [Getting Started](#getting-started)
  - [Database Setup](#database-setup)
  - [Environment Variables](#environment-variables)
  - [Running Background Jobs](#running-background-jobs)
  - [Starting the Application](#starting-the-application)
  - [Running Tests](#running-tests)
  - [Troubleshooting Common Issues](#troubleshooting-common-issues)
- [Contributing](#contributing)
  - [Code of Conduct](#code-of-conduct)
  - [How to Contribute](#how-to-contribute)
  - [Reporting Bugs](#reporting-bugs)
  - [Suggesting Enhancements](#suggesting-enhancements)
  - [Development Workflow](#development-workflow)
  - [Pull Request Guidelines](#pull-request-guidelines)
  - [Code Style & Linting](#code-style--linting)
- [License](#license)
- [Acknowledgements](#acknowledgements)
- [Contact](#contact)

---

## About the Project

### What is DreamForge?

DreamForge is a cutting-edge, open-source collaborative project management and ideation platform designed to empower creative teams, startups, and innovative enterprises to bring their grandest visions to life. It provides a robust suite of tools that transcend traditional project management, focusing on fostering seamless collaboration, streamlining workflows, and transforming abstract ideas ("dreams") into tangible, actionable projects ("forged" into reality).

At its core, DreamForge believes that great ideas flourish in environments of open communication and structured execution. It aims to be the digital workshop where concepts are refined, tasks are organized, progress is tracked, and every team member feels deeply connected to the project's journey from inception to completion.

### The T7COA5B Designation

The "T7COA5B" appended to DreamForge isn't just a random string; it's an internal project identifier, signifying "Tactical Collaborative Operations, Alpha 5, Beta Release." This designation marks a pivotal iteration in DreamForge's development, representing a major leap forward in stability, feature richness, and architectural robustness. T7COA5B specifically focuses on optimizing real-time collaboration features, enhancing reporting analytics, and solidifying the platform's foundation for future scalability. It's the most polished and feature-complete version to date, reflecting countless hours of dedicated development and user feedback integration.

### Vision & Mission

**Vision:** To be the leading platform for transforming creative ideas into successful projects, fostering innovation and collaboration across diverse teams worldwide.

**Mission:** To provide an intuitive, powerful, and secure environment where individuals and teams can collaboratively manage projects, ideate freely, track progress transparently, and achieve their strategic objectives with unparalleled efficiency.

### Core Philosophy

1.  **Collaboration First:** Every feature is designed to enhance team interaction and collective effort.
2.  **Simplicity & Intuition:** Powerful tools shouldn't require complex learning curves. The interface is clean, intuitive, and user-friendly.
3.  **Efficiency & Agility:** Streamline workflows, reduce friction, and enable teams to adapt quickly to changing project needs.
4.  **Transparency & Insight:** Provide clear visibility into project status, individual contributions, and overall progress.
5.  **Scalability & Reliability:** Built on a modern, robust architecture designed to grow with your team and projects.
6.  **Open Source Ethos:** Empowering the community to shape the future of collaborative project management.

### Technology Stack

DreamForge - T7COA5B is meticulously crafted using a modern and performant technology stack, predominantly leveraging the power of Ruby on Rails for a highly productive development experience and a robust backend.

-   **Backend Framework:** **Ruby on Rails 7.0.x**
    -   Leveraging ActiveRecord for ORM, ActionCable for real-time features, ActiveJob for background processing, and a RESTful API approach.
-   **Programming Language:** **Ruby 3.2.x**
    -   Ensuring modern syntax, performance enhancements, and a rich ecosystem of gems.
-   **Database:** **PostgreSQL**
    -   A powerful, open-source relational database known for its reliability, data integrity, and advanced features, ideal for complex data structures and concurrent access.
-   **Frontend:**
    -   **HTML5, CSS3, JavaScript (ES6+)**
    -   **Hotwire (Turbo, Stimulus.js):** For a rich, interactive, and fast user experience with minimal JavaScript, deeply integrated with Rails.
    -   **Tailwind CSS:** A utility-first CSS framework for rapidly building custom designs without leaving your HTML.
-   **Real-time Communication:** **ActionCable (WebSockets)**
    -   Enabling instant updates for comments, notifications, and activity feeds.
-   **Background Processing:** **Sidekiq** (with Redis)
    -   For handling asynchronous tasks like sending emails, processing large data imports, or generating reports, ensuring the main application remains responsive.
-   **Caching:** **Redis**
    -   Used for caching, session storage, and as a message broker for Sidekiq and ActionCable.
-   **Authentication:** **Devise**
    -   A flexible authentication solution for Rails.
-   **Authorization:** **Pundit**
    -   For granular, object-oriented authorization policies.
-   **Testing:** **Minitest** (Rails default) and **RSpec** (for more expressive testing, depending on developer preference/project evolution)
    -   Comprehensive unit, integration, and feature tests to ensure stability and correctness.
-   **Deployment:** Designed for containerized deployment (Docker) and cloud platforms (e.g., Heroku, AWS, DigitalOcean).

This combination provides a solid foundation for a scalable, maintainable, and highly responsive application.

---

## Key Features

DreamForge - T7COA5B is packed with powerful features meticulously designed to enhance productivity and collaboration:

### Comprehensive Project & Task Management

-   **Dynamic Project Creation:** Easily initiate new projects with customizable details, objectives, and deadlines.
-   **Hierarchical Task Structuring:** Break down large projects into manageable tasks, subtasks, and milestones.
-   **Flexible Task Assignment:** Assign tasks to multiple team members with clear responsibilities.
-   **Customizable Statuses & Priorities:** Define task workflows (e.g., To Do, In Progress, Review, Done) and set priority levels (Low, Medium, High, Urgent).
-   **Due Dates & Reminders:** Set deadlines and receive automated notifications to keep everyone on track.
-   **Diverse Project Views:** Visualize your project data through Kanban boards, list views, and interactive calendar views to suit different preferences.

### Real-time Collaborative Workflows

-   **Instant Comments & Discussions:** Engage in real-time conversations directly within tasks, projects, or files.
-   **Live Activity Feeds:** Stay updated with a stream of real-time changes, updates, and interactions across all your projects.
-   **Shared Workspaces:** Create dedicated spaces for teams to collaborate on documents, ideas, and strategies.
-   **Mentioning (@mentions):** Directly notify specific team members in comments or descriptions.

### Interactive Dashboards & Analytics

-   **Personalized Dashboards:** Each user gets a customized overview of their assigned tasks, project progress, and upcoming deadlines.
-   **Project Progress Tracking:** Visual charts and graphs provide insights into project health, task completion rates, and team workload.
-   **Burnup/Burndown Charts:** Monitor sprint progress and predict completion times (for agile methodologies).
-   **Customizable Reports:** Generate detailed reports on project performance, task distribution, and user activity.

### Responsive & Intuitive UI/UX

-   **Modern, Clean Interface:** A user-friendly design built with Tailwind CSS ensures a pleasant and efficient user experience.
-   **Cross-Device Compatibility:** Fully responsive design ensures seamless usage across desktops, tablets, and mobile devices.
-   **Accessibility Focus:** Designed with accessibility best practices in mind to cater to a wider user base.
-   **Keyboard Shortcuts:** Streamline navigation and common actions for power users.

### Advanced Search & Filtering

-   **Global Search:** Quickly find projects, tasks, comments, or files across your entire DreamForge workspace.
-   **Granular Filtering:** Filter tasks and projects by assignee, status, due date, priority, tags, and custom attributes.
-   **Saved Filters:** Save frequently used filter combinations for quick access to specific views.

### Robust Role-Based Access Control (RBAC)

-   **Flexible Permission Management:** Define roles (e.g., Administrator, Project Manager, Editor, Viewer) with granular permissions at the project and organization level.
-   **Secure Data Access:** Ensure that users only have access to the information and functionalities relevant to their role.

### Integrated File Management & Versioning

-   **Secure File Attachments:** Easily upload and attach documents, images, and other files directly to tasks, comments, or projects.
-   **Version History:** Track changes to important files and revert to previous versions if needed.
-   **Cloud Storage Integration (Future):** Planned integrations with popular cloud storage services like Google Drive, Dropbox, and S3.

### Activity Feeds & Notifications

-   **Centralized Activity Log:** Review a chronological log of all changes and interactions within a project or organization.
-   **Configurable Notifications:** Receive email, in-app, or push notifications for important updates, mentions, or upcoming deadlines.

### Extensibility & API (Future)

-   While currently focused on core features, DreamForge is being built with an eye towards future extensibility. A well-documented API is planned to allow for integrations with other tools and custom application development.

---

## Installation

This section will guide you through setting up DreamForge - T7COA5B on your local machine for development.

### Prerequisites

Before you begin, ensure you have the following installed on your system:

-   **Ruby:** Version `3.2.2` (or newer in the `3.2.x` series).
    -   We recommend using `rbenv` or `RVM` for managing Ruby versions.
    -   `rbenv install 3.2.2`
    -   `rbenv local 3.2.2`
-   **Ruby on Rails:** Version `7.0.8`
    -   `gem install rails -v 7.0.8`
-   **PostgreSQL:** Version `14` or `15`
    -   Ensure PostgreSQL is running and you have a user with appropriate permissions.
    -   On macOS, Homebrew is often used: `brew install postgresql`
    -   On Ubuntu/Debian: `sudo apt-get install postgresql libpq-dev`
-   **Node.js:** Version `16.x` or `18.x`
    -   We recommend using `nvm` for managing Node.js versions.
    -   `nvm install 18`
    -   `nvm use 18`
-   **Yarn:** Version `1.22.x`
    -   `npm install --global yarn`
-   **Redis:** Version `6.x` or `7.x`
    -   On macOS: `brew install redis`
    -   On Ubuntu/Debian: `sudo apt-get install redis-server`

### Getting Started

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-org/dreamforge-t7coa5b.git
    cd dreamforge-t7coa5b
    ```

2.  **Install Ruby dependencies:**
    ```bash
    bundle install
    ```

3.  **Install JavaScript dependencies:**
    ```bash
    yarn install
    ```

### Database Setup

1.  **Configure `config/database.yml`:**
    DreamForge uses PostgreSQL. You might need to adjust `config/database.yml` to match your local PostgreSQL setup (e.g., username, password, host). A common setup might look like this:

    ```yaml
    # config/database.yml
    default: &default
      adapter: postgresql
      encoding: unicode
      pool: <%= ENV.fetch("RAILS_MAX_THREADS") { 5 } %>

    development:
      <<: *default
      database: dreamforge_development
      username: your_username # e.g., 'postgres'
      password: your_password # your postgres password, often empty locally
      host: localhost

    test:
      <<: *default
      database: dreamforge_test
      username: your_username
      password: your_password
      host: localhost
    ```
    Replace `your_username` and `your_password` with your PostgreSQL credentials.

2.  **Create and Migrate the database:**
    ```bash
    rails db:create
    rails db:migrate
    ```

3.  **Seed initial data (optional but recommended for development):**
    This will populate your database with some initial users, projects, and tasks for easier exploration.
    ```bash
    rails db:seed
    ```
    *(Check `db/seeds.rb` for default credentials if seeded.)*

### Environment Variables

DreamForge uses environment variables for sensitive data (like `SECRET_KEY_BASE`) and configuration. We recommend using `dotenv-rails` or a similar solution for local development.

1.  **Create a `.env` file:**
    Create a file named `.env` in the root of your project directory. This file is ignored by Git (`.gitignore`) for security.

2.  **Populate `.env`:**
    At a minimum, you'll need a `SECRET_KEY_BASE`. You can generate one with `rails secret`.
    ```env
    # .env
    RAILS_ENV=development
    SECRET_KEY_BASE=your_long_generated_secret_key_base_here # Run `rails secret` to generate
    # DATABASE_URL=postgres://user:password@host:port/database_name # If you prefer URL-based config
    REDIS_URL=redis://localhost:6379/1
    ACTION_CABLE_ALLOWED_REQUEST_ORIGINS=http://localhost:3000,http://127.0.0.1:3000
    ```
    *Note: `ACTION_CABLE_ALLOWED_REQUEST_ORIGINS` is important for local development of real-time features. Add `https://your-domain.com` for production.*

### Running Background Jobs

DreamForge uses Sidekiq for background processing. You'll need to run a Sidekiq worker in a separate terminal:

1.  **Start Redis:** Ensure your Redis server is running.
    ```bash
    redis-server
    ```

2.  **Start Sidekiq worker:**
    ```bash
    bundle exec sidekiq
    ```
    Keep this terminal open while you're running the application for background jobs to process.

### Starting the Application

Once all the above steps are complete, you can start the Rails server:

```bash
rails s
```

The application should now be accessible in your web browser at `http://localhost:3000`.

### Running Tests

It's crucial to run tests to ensure everything is working as expected and to verify any changes you make.

-   **Run all tests:**
    ```bash
    rails test
    ```
    or, if using RSpec:
    ```bash
    bundle exec rspec
    ```

-   **Run specific test file:**
    ```bash
    rails test test/models/user_test.rb
    ```
    or for RSpec:
    ```bash
    bundle exec rspec spec/models/user_spec.rb
    ```

### Troubleshooting Common Issues

-   **`PG::ConnectionBad`:**
    -   Ensure PostgreSQL server is running (`pg_ctl -D /usr/local/var/postgres start` or equivalent).
    -   Check `config/database.yml` for correct username, password, and host.
    -   Verify your PostgreSQL user has access to create databases.
-   **`Webpacker::Manifest::MissingEntryError` or similar JavaScript errors:**
    -   Ensure `yarn install` completed successfully.
    -   Restart your Rails server.
    -   Make sure Node.js and Yarn are correctly installed and in your PATH.
-   **`SECRET_KEY_BASE` missing:**
    -   Ensure your `.env` file is present and contains `SECRET_KEY_BASE` generated by `rails secret`.
-   **ActionCable / WebSockets not connecting:**
    -   Check `REDIS_URL` in your `.env`.
    -   Ensure `redis-server` is running.
    -   Verify `ACTION_CABLE_ALLOWED_REQUEST_ORIGINS` includes `http://localhost:3000`.

---

## Contributing

We wholeheartedly welcome contributions to DreamForge - T7COA5B! Whether it's reporting bugs, suggesting new features, improving documentation, or submitting code, your input helps make DreamForge better for everyone.

Please take a moment to review this guide before making your first contribution.

### Code of Conduct

We are committed to fostering an inclusive and welcoming community. Please review our [Code of Conduct](CODE_OF_CONDUCT.md) to understand the expected behavior for all contributors and participants.

### How to Contribute

There are many ways to contribute to DreamForge:

-   **Report Bugs:** If you find a bug, please open an issue on our GitHub repository.
-   **Suggest Features:** Have an idea for a new feature or an improvement? Let us know by opening a feature request.
-   **Improve Documentation:** Help us make our documentation clearer, more comprehensive, or fix typos.
-   **Write Code:** Tackle an existing issue, implement a new feature, or refactor existing code.
-   **Review Pull Requests:** Help us maintain code quality by reviewing open pull requests from other contributors.

### Reporting Bugs

When reporting a bug, please include as much detail as possible to help us reproduce and fix the issue quickly:

1.  **Clear, concise title:** Summarize the bug.
2.  **Steps to reproduce:** Provide a numbered list of steps that reliably reproduce the bug.
3.  **Expected behavior:** Describe what you expected to happen.
4.  **Actual behavior:** Describe what actually happened, including any error messages from the browser console or server logs.
5.  **Environment:**
    -   Operating System (e.g., macOS Ventura, Windows 11, Ubuntu 22.04)
    -   Browser and version (e.g., Chrome 118, Firefox 119)
    -   Ruby version (`ruby -v`)
    -   Rails version (`rails -v`)
    -   Node.js version (`node -v`)
    -   Yarn version (`yarn -v`)
6.  **Screenshots or video (optional):** Visual aids can be very helpful.

Please use the [Bug Report Template](.github/ISSUE_TEMPLATE/bug_report.md) when opening an issue.

### Suggesting Enhancements

If you have an idea for a new feature or an improvement to an existing one, please open a feature request. Be sure to:

1.  **Clear, concise title:** Summarize the proposed enhancement.
2.  **Problem statement:** Explain the problem or limitation that the enhancement aims to solve.
3.  **Proposed solution:** Describe your idea in detail, including how it might work from a user's perspective.
4.  **Benefits:** Explain why this enhancement would be valuable to users and the project.
5.  **Alternatives (optional):** If you've considered other ways to solve the problem, mention them and why you chose your proposed solution.

Please use the [Feature Request Template](.github/ISSUE_TEMPLATE/feature_request.md) when opening an issue.

### Development Workflow

1.  **Fork the repository:** Start by forking the `dreamforge-t7coa5b` repository to your GitHub account.
2.  **Clone your fork:**
    ```bash
    git clone https://github.com/YOUR_USERNAME/dreamforge-t7coa5b.git
    cd dreamforge-t7coa5b
    ```
3.  **Add the upstream remote:**
    ```bash
    git remote add upstream https://github.com/your-org/dreamforge-t7coa5b.git
    ```
4.  **Create a new branch:**
    Always create a new branch for your changes. Use descriptive branch names (e.g., `feature/add-kanban-view`, `bug/fix-dashboard-analytics`).
    ```bash
    git checkout main
    git pull upstream main # Ensure your main branch is up-to-date
    git checkout -b feature/your-feature-name
    ```
5.  **Make your changes:** Implement your feature or bug fix.
    -   **Write tests:** Ensure your changes are covered by appropriate tests. We strive for high test coverage.
    -   **Run tests:** Before committing, run all tests to ensure you haven't introduced any regressions (`rails test` or `bundle exec rspec`).
    -   **Lint your code:** Run RuboCop (`bundle exec rubocop`) and adhere to the project's coding style.
6.  **Commit your changes:** Write clear and concise commit messages. Follow the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) specification.
    -   Examples:
        -   `feat: Add real-time task comments`
        -   `fix: Correct incorrect dashboard calculation`
        -   `docs: Update installation guide in README`
        -   `refactor: Improve task status update logic`
7.  **Push your branch:**
    ```bash
    git push origin feature/your-feature-name
    ```
8.  **Create a Pull Request (PR):**
    -   Go to your forked repository on GitHub and create a new pull request against the `main` branch of the `dreamforge-t7coa5b` repository.

### Pull Request Guidelines

-   **One feature/fix per PR:** Keep your pull requests focused on a single logical change. This makes reviews easier and faster.
-   **Descriptive title & description:**
    -   **Title:** Follow Conventional Commits format (e.g., `feat: Add project archiving functionality`).
    -   **Description:** Clearly explain what your PR does, why it's needed, and how it was implemented. Reference any related issues (e.g., `Closes #123`, `Fixes #456`).
-   **Pass all tests:** Ensure all automated tests pass before submitting your PR.
-   **Adhere to code style:** Your code should conform to the project's coding style guidelines (see below).
-   **Review requests:** Be responsive to feedback and review comments. We might ask you to make changes before merging.
-   **Squash commits (if necessary):** If you have many small commits that represent a single logical change, consider squashing them before creating the PR for a cleaner history.

### Code Style & Linting

We use **RuboCop** for Ruby code style enforcement. Please ensure your code passes RuboCop checks before submitting a PR.

-   You can run RuboCop locally with:
    ```bash
    bundle exec rubocop
    ```
-   To automatically fix some issues:
    ```bash
    bundle exec rubocop -a
    ```
-   For JavaScript/CSS, we generally follow standard best practices and may introduce Prettier/ESLint in the future.

---

## License

DreamForge - T7COA5B is released under the **MIT License**. You are free to use, modify, distribute, and sublicense the software, provided you include the original copyright and license notice.

See the [LICENSE](LICENSE.md) file for more details.

---

## Acknowledgements

We are immensely grateful to the open-source community and the creators of the following projects and libraries, without which DreamForge - T7COA5B would not be possible:

-   **Ruby on Rails:** The robust web application framework that powers DreamForge.
-   **PostgreSQL:** Our reliable and powerful database solution.
-   **Redis:** For caching, background jobs, and real-time features.
-   **Sidekiq:** For efficient background job processing.
-   **Hotwire (Turbo & Stimulus.js):** For building a fast, modern, and interactive frontend.
-   **Tailwind CSS:** For enabling rapid and consistent UI development.
-   **Devise:** For user authentication.
-   **Pundit:** For simple and powerful authorization.
-   Many other fantastic RubyGems and npm packages.

Your contributions to the open-source ecosystem are invaluable!

---

## Contact

For any inquiries, questions, or further assistance, please feel free to:

-   Open an issue on the [GitHub Issues page](https://github.com/your-org/dreamforge-t7coa5b/issues).
-   Reach out to the maintainers directly at `maintainers@dreamforge.com`.

Thank you for your interest in DreamForge - T7COA5B! We look forward to building amazing things together.
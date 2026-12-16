# ExpOps Web App

The ExpOps Web App is a hosted Next.js application for browsing projects, monitoring runs, and viewing charts. It connects to your GitHub repositories and provides a dashboard for all your ExpOps projects.

**URL**: [https://expops-webapp-483258168513.asia-southeast1.run.app](https://expops-webapp-483258168513.asia-southeast1.run.app)

## Getting Started

1. Navigate to the [ExpOps Web App](https://expops-webapp-483258168513.asia-southeast1.run.app)
2. Sign in with your GitHub account
3. Select a repository, branch, and project to view

## Features

### Project Selection

The web app uses a three-step selector to navigate to a project:

1. **Repository** — Select from your GitHub repositories that have the ExpOps GitHub App installed
2. **Branch** — Pick the branch to inspect
3. **Project** — Choose an existing ExpOps project or create a new one

### Pipeline DAG Viewer

Each project page displays the pipeline's directed acyclic graph (DAG), showing the process dependency structure defined in `project_config.yaml`.

### Run Monitoring

Navigate to a run to see:

- **Per-process status** — pending, running, completed, cached, or failed
- **Timing information** — start time, end time, and duration for each process
- **Live updates** — real-time status streaming via the [Listener SDK](listener-sdk.md), using the configured observation backend

### Dynamic Charts

Run pages render dynamic charts defined in the project. Charts update in real-time during active runs when using a Firestore backend.

### Project Builder

Create new projects or edit existing ones directly from the web app using the component-based project builder. The builder commits changes back to your GitHub repository via the ExpOps GitHub App.

## GitHub App

The ExpOps GitHub App must be installed on a repository before the web app can create or modify projects. The app provides:

- Read access to repository contents (discovering projects and configs)
- Write access for committing project changes from the project builder

If the app is not installed, the web app will display an installation prompt with a link to install it.

## Monitoring a run

On staging, choose **View Runs** and select **Run server** or **Shared storage**.
The run server can start a run. Shared storage reads the configured metadata
store and published files through the I/O service. It needs access to the same
records and mounts as the experiment. It cannot see a SQLite database or folder
that exists only on a remote cluster.

The connection dialog reads the compute YAML and accepts a deployment override.
Use the experiment's metadata project ID. See [Storage providers](../advanced/backends.md).

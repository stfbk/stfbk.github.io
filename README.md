# Security & Trust Website

This document explains how the code behind the Security & Trust website (available at <https://st.fbk.eu>) is organized and how to work with it.

## Repository Structure

The website's code is organized as follows:

```text
.
|── .github/                => GitHub Actions CI/CD workflows for automated checks and builds.
|── .vscode/                => VS Code workspace settings and launch configurations.
|── _collaborations/        => Collaboration pages
|── _complementary/         => Complementary materials for papers
|── _data/                  => Data used to populate lists
|   └── menus/              => Entries for custom side menus
|── _events/                => Event websites
|── _people/                => People pages
|── _projects/              => Project pages
|── _teaching/              => Teaching pages
|── _tools/                 => Tool pages
|── _topics/                => Homepage topic pages
|── assets/                 => Static assets
|   |── areas/              => Area-related assets
|   |── css/                => Custom stylesheets
|   └── images/             => Shared images
|       └── logos/          => Shared logos
|── _config.yml             => Site configuration
|── .gitignore              => Git ignore rules
|── .markdownlint.yml       => Markdown linting configuration
|── .yamllint               => YAML linting configuration
|── 404.md                  => Custom 404 error page
|── CNAME                   => Custom domain configuration for GitHub Pages
|── docker-compose.yml      => Docker configuration for local deployment
|── favicon.png             => Website favicon
|── Gemfile                 => Ruby gem dependencies
|── Gemfile.lock            => Locked gem versions
|── index.md                => Homepage
└── README.md               => This document
```

## 💻 Local Deployment

The website can be deployed locally using Docker, without needing to install Jekyll or manage additional dependencies on your machine.

### Prerequisites

- **[Git](https://git-scm.com/)**.
- **[Docker Desktop](https://www.docker.com/products/docker-desktop/)** (Windows/macOS) or **Docker Engine + Docker Compose** (Linux).

### Cloning the Repository

Navigate to the directory where you want to store the project, then run:

```bash
git clone https://github.com/stfbk/stfbk.github.io.git
cd stfbk.github.io
```

### Live Interactive Preview

Start a local development server with automatic hot-reloading whenever you save a file.

<table>
    <thead>
        <tr>
            <th>Tool</th>
            <th>Action</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan="2">Via <b>VS Code</b></td>
            <td>Start Preview</td>
            <td>Press <kbd>F5</kbd> (or open <i>Run & Debug</i> → select <i>Website: Live Preview</i> → click <code>▶ Play</code>). VS Code starts the preview container and opens the live preview in an internal browser tab. The task output can be found in the <i>Terminal</i> tab.</td>
        </tr>
        <tr>
            <td>Stop Preview</td>
            <td>Click <code>■ Stop</code> in the debug toolbar to shut down the server and clean up the containers.</td>
        </tr>
        <tr>
            <td rowspan="2">Via <b>Terminal</b></td>
            <td>Start Preview</td>
            <td>

Run the following command from the repository root:

```bash
docker compose up --build
```

Once the terminal displays `Server running...`, open `http://localhost:4000` in your browser.

</td>
        </tr>
        <tr>
            <td>Stop Preview</td>
            <td>

Press <kbd>Ctrl</kbd> + <kbd>C</kbd> in your terminal, then run:

```bash
docker compose down
```

</td>
        </tr>
    </tbody>
</table>

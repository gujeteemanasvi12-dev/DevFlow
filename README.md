# DevFlow

**A smarter way to build, test, secure and deploy software.**

> 🚧 **Status: In development.** The features described below are planned for the first version and may not be available yet.

## About

DevFlow is a developer automation platform that aims to make the journey from code to deployment simpler. You connect a GitHub repository, and DevFlow helps you prepare and run the steps needed to build, test, secure and deploy your project.

## Why DevFlow?

Getting an application online involves more than writing code. Developers often have to write workflow files, set up Docker, add security checks, configure deployment credentials and investigate failures, then repeat much of it for the next project. This can be slow and confusing, especially for beginners and small teams.

DevFlow aims to make this process guided, repeatable and easier to understand.

## Who is it for?

- **Students and hackathon teams** who want to spend more time building.
- **Individual developers** who want a repeatable starting point for projects.
- **Open-source contributors** who want consistent checks on code changes.
- **Startups and small teams** who want to standardise delivery steps.

## How it will work

1. **Connect:** Sign in and select a GitHub repository you have permission to use.
2. **Analyse:** DevFlow checks the project files to identify the language, framework and build setup.
3. **Review:** DevFlow suggests a GitHub Actions workflow, which you review and approve before it is used.
4. **Build and test:** A code push or pull request triggers the build and tests.
5. **Package and scan:** The application is packaged with Docker and scanned for security vulnerabilities.
6. **Deploy:** The workflow deploys the application to the configured hosting provider.
7. **Track:** View run status, results and deployment history in one dashboard.

## Planned features

- GitHub repository integration
- Project type detection
- Workflow template generation
- Automated builds and tests with GitHub Actions
- Docker image creation
- Security scanning with Snyk
- Deployment to one supported hosting provider
- Dashboard with run status, history and deployment details
- Failure summaries with troubleshooting suggestions

The first version will support a limited number of project types, starting with Node.js. More languages, hosting providers and advanced features may follow.

## How is it different from GitHub Actions or Jenkins?

DevFlow does not replace them. GitHub Actions and Jenkins run the pipelines that developers configure. DevFlow is designed to make setting up and managing a delivery workflow easier, and it uses GitHub Actions to run the jobs.

## Security principles

DevFlow is being designed around these principles:

- Request only appropriate repository permissions.
- Store API keys and credentials securely.
- Never expose secrets in the browser, logs or generated files.
- Let users review generated workflows before they run.

## Technology

| Area | Technology |
|---|---|
| Frontend | React |
| Backend | Node.js, Express |
| Repository integration | GitHub App / GitHub API |
| Automation | GitHub Actions, YAML |
| Containers | Docker, GitHub Container Registry (GHCR) |
| Security scanning | Snyk |
| Database | MongoDB |

## Team

DevFlow is being built collaboratively by the **GDGC Automation Team**.

---

*DevFlow: Making software delivery simpler, more secure and more accessible.*

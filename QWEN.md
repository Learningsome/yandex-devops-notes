# QWEN.md — Yandex Cloud DevOps Exam Prep Notes

## Directory Overview

This is an **Obsidian knowledge base** for preparing for the **Yandex Cloud DevOps Certified Engineer** certification exam. It contains structured study notes in Russian covering all major Yandex Cloud services and DevOps practices.

The notes use Obsidian's wiki-style linking (`[[Page Name]]`) and are organized into numbered directories for consistent sorting.

## Directory Structure

| Directory | Topic | Description |
|---|---|---|
| `00 - Index.md` | Index & Study Plan | Central hub: study plan with progress tracker, links to topics and resources |
| `00 - Daily Notes/` | Daily Notes | Archive of daily study notes (one file per day) |
| `01 - Compute/` | Compute | Virtual machines, disks, placement groups, GPU instances |
| `02 - Storage/` | Storage | Object Storage, Yandex Disk |
| `03 - Network/` | Network | VPC, subnets, routing, security groups |
| `04 - Managed Services/` | Managed Databases & Serverless | PostgreSQL, MySQL, Redis, MongoDB, Cloud Functions, API Gateway |
| `05 - CI-CD/` | CI/CD | Deployment pipelines, GitLab CI, GitHub Actions, Blue-Green Deploy |
| `06 - Monitoring & Logging/` | Monitoring & Logging | Cloud Monitoring, dashboards, alerts, Cloud Logging |
| `07 - IaC Terraform/` | Terraform | Infrastructure as Code, provider configuration, state management |
| `08 - Security & IAM/` | IAM & Security | Users, service accounts, roles, federation |
| `09 - Container & Kubernetes/` | Containers | Managed Kubernetes, node groups, Container Registry |
| `10 - Exam Prep/` | Exam Preparation | Exam format details, useful links |
| `99 - Templates/` | Templates | Obsidian templates: Daily Note, Study Topic, Lab |

## Key Files

- **`00 - Index.md`** — Central hub. Contains the knowledge structure map, study plan with an HTML checkbox progress table, and links to resources.
- **`00 - Daily Notes/Daily Notes.md`** — Index file for the daily notes folder, allows wiki-linking from `00 - Index.md`.
- **`10 - Exam Prep/Exam Prep.md`** — Exam format details (~30-40 questions, multiple choice, ~60 minutes), links to documentation/CLI/Terraform provider.
- Each topic directory contains a main markdown file (e.g., `Compute.md`, `CI-CD.md`) with study topics and key points in Russian.

## Usage

- **Tool:** [Obsidian](https://obsidian.md/) — open the directory root (`/home/nikolaj/Documents/Yandex DevOps`) as an Obsidian vault.
- **Navigation:** Use the index file (`00 - Index.md`) as the entry point. All topics are linked via Obsidian's `[[wiki-link]]` syntax.
- **Progress tracking:** The index file contains a table with HTML checkboxes (`<input type="checkbox">`) — Obsidian doesn't support standard `- [ ]` syntax inside markdown tables, so HTML is required. **Do not modify or "fix" these checkboxes** — they render correctly in Obsidian.
- **Daily notes:** Click the "Today's note" button (or `Alt+D` / `Cmd+D`) to create a daily study note using the `Daily Note` template. The daily note template includes a section `[[ ]]` for manually linking to the current study topic, enabling backlink tracking.
- **Templates:** Use `Ctrl/Cmd + P` → `Insert template` to insert `Study Topic`, `Lab`, or `Daily Note` templates into the current file.
- **Language:** Content is written in **Russian**.

## Technologies & Services Covered

### Yandex Cloud Services
- Compute Engine (VMs, disks, placement groups, GPU)
- Object Storage & Yandex Disk
- VPC (networks, subnets, routes, security groups)
- Managed Databases (PostgreSQL, MySQL, Redis, MongoDB)
- Managed Kubernetes & Container Registry
- Serverless (Cloud Functions, API Gateway)
- IAM (users, service accounts, roles, federation)
- Cloud Monitoring & Cloud Logging
- Yandex Cloud CLI (`yc`)

### DevOps Practices
- CI/CD with GitLab CI and GitHub Actions
- Infrastructure as Code with Terraform
- Blue-Green deployment strategies
- Monitoring, alerting, and log management

## Helpful Commands

### Yandex Cloud CLI
```bash
# Initialize CLI
yc init

# List compute instances
yc compute instance list

# List Kubernetes clusters
yc managed-kubernetes cluster list

# View Terraform-managed resources
terraform plan
terraform apply
```

## External Resources

- [Official Yandex Cloud Documentation](https://yandex.cloud/ru/docs/)
- [Certification Program](https://yandex.cloud/ru/certification/devops)
- [Yandex Cloud CLI](https://yandex.cloud/ru/docs/cli/)
- [Terraform Provider for Yandex Cloud](https://registry.terraform.io/providers/yandex-cloud/yandex/latest/docs)

# GitLab CI Templates

A library of reusable GitLab CI pipeline templates for DevOps automation workflows.
Include these templates in any project to get consistent, tested pipeline
components without duplicating logic across repositories.

---

## Architecture

```mermaid
flowchart TD
    A[gitlab-ci-templates repo] --> B[awx-trigger.yml]
    A --> C[ansible-lint.yml]
    A --> D[validate-yaml.yml]
    A --> E[notify-deploy.yml]
    B --> F[web-app pipeline]
    B --> G[any future pipeline]
    C --> H[ansible-role-library pipeline]
    C --> G
    D --> F
    D --> G
```

---

## Templates

| Template | Purpose | Key Feature |
| -------- | ------- | ----------- |
| [awx-trigger.yml](awx-trigger.yml) | Trigger AWX job via API | HTTP 201 validation, timeout protection |
| [ansible-lint.yml](ansible-lint.yml) | Lint Ansible playbooks and roles | Auto-discovers playbooks and role tasks |
| [validate-yaml.yml](validate-yaml.yml) | Validate YAML syntax | yamllint with custom rules |
| [notify-deploy.yml](notify-deploy.yml) | Deployment notifications | Start, success, and failure hooks |
| [stages.yml](stages.yml) | Standard pipeline stages | validate, build, deploy, notify |

---

## Quick Start

Include any template in your project's `.gitlab-ci.yml`:

```yaml
include:
  - project: 'ladmin/gitlab-ci-templates'
    ref: main
    file: 'awx-trigger.yml'

deploy:
  extends: .awx_trigger
  variables:
    AWX_JOB_TEMPLATE_ID: '7'
```

---

## Template Details

### awx-trigger.yml

Triggers an AWX job template via the REST API. Validates the HTTP 201
response before marking the stage as passed. Includes timeout protection
to prevent pipeline hangs if AWX is unreachable.

Required CI variable: `AWX_TOKEN` (masked)
Required job variable: `AWX_JOB_TEMPLATE_ID`
Includes 2-minute timeout and automatic retry on runner or script failure.

### ansible-lint.yml

Automatically discovers and lints Ansible playbooks and role task files.
Uses ansible-lint with default rules. Includes a separate syntax-check
job for faster feedback on syntax errors.
Set `allow_failure: true` to use as a quality gate without blocking deployment.

### validate-yaml.yml

Validates all YAML files in the repository using yamllint with a
configured ruleset. Enforces consistent formatting including line length,
truthy values, and comment spacing.

### notify-deploy.yml

Provides three notification hooks: deploy start, deploy success, and
deploy failure. Logs structured deployment metadata including project,
branch, commit, pipeline ID, and timestamp. Extend with Slack or
email integration in production environments.

---

## Usage Examples

See the [examples/](examples/) directory for complete pipeline definitions:

- [web-app-pipeline.yml](examples/web-app-pipeline.yml) — full web app deploy pipeline
- [ansible-role-library-pipeline.yml](examples/ansible-role-library-pipeline.yml) — role linting pipeline

---

## Required CI Variables

Set these in GitLab project Settings > CI/CD > Variables:

| Variable | Description | Masked |
| -------- | ----------- | ------ |
| AWX_TOKEN | AWX API authentication token | Yes |
| AWX_JOB_TEMPLATE_ID | ID of the AWX job template to trigger | No |

---

## Screenshots

### GitLab Templates Repository
![Templates Repo](screenshots/gitlab-templates-repo.png)

### Pipeline Using Shared Template
![Pipeline Passed](screenshots/pipeline-passed.png)

### Pipeline Stage Detail
![Pipeline Stages](screenshots/pipeline-stages.png)

### AWX Job Triggered by Template
![AWX Job](screenshots/awx-job-triggered.png)

### Web App Pipeline Using extends
![Web App CI](screenshots/web-app-gitlab-ci.png)

---

## DevOps Skills Demonstrated

- Reusable CI/CD pipeline component design
- GitLab CI template inheritance (extends keyword)
- GitLab CI include from external project
- AWX REST API integration with error handling
- Ansible linting automation
- YAML validation with configurable rules
- Pipeline notification design (start, success, failure hooks)
- DRY principle applied to CI/CD pipelines

---

## Part of DevOps Portfolio

- [Project 1 - Enterprise Infrastructure Automation Lab](https://github.com/proclaudio/enterprise-infrastructure-automation-lab)
- [Project 2 - CI/CD Push-to-Deploy Pipeline](https://github.com/proclaudio/cicd-push-to-deploy-pipeline)
- [Project 3 - Infrastructure Monitoring Stack](https://github.com/proclaudio/infrastructure-monitoring-stack)
- [Project 4 - Automated Security Hardening](https://github.com/proclaudio/automated-security-hardening)
- [Project 5 - Centralized Log Management](https://github.com/proclaudio/centralized-log-management)
- [Project 6 - Patch Management + Drift Detection](https://github.com/proclaudio/patch-management-drift-detection)
- [Project 7 - AWX RBAC + Team Management](https://github.com/proclaudio/awx-rbac-team-management)
- [Project 9 - Ansible Role Library](https://github.com/proclaudio/ansible-role-library)
- **Project 10 - GitLab CI Templates** (this repo)
- Project 8 - Kubernetes Platform Lab (coming soon)

# Testing Guide — Velq Demo Environment

This guide explains how to validate that Velq is working correctly against the demo simulation environment.

---

## 1. How to Install Velq on the Organization

1. Go to the Velq GitHub App installation page (configured in your Velq deployment).
2. Select the **Velq-dev** organization.
3. Grant access to the following repositories:
   - `velq-demo-terraform-modules`
   - `velq-demo-service-one`
   - `velq-demo-service-two`
   - `velq-demo-docs` (optional)
4. Complete the installation. Velq will receive webhook events for these repositories.

> If Velq uses a `rules.yaml` configuration, make sure the rules are deployed and active before triggering a scan.

---

## 2. Which Repos Should Trigger Which Rules

| Rule | Expected Trigger Repo | Expected Outcome |
|------|-----------------------|-----------------|
| Missing CI/CD workflow | `velq-demo-service-two` | Issue created in `velq-demo-service-two` |
| Missing CODEOWNERS file | `velq-demo-service-two` | Issue created in `velq-demo-service-two` |
| `.env` file committed | `velq-demo-service-two` | Issue created in `velq-demo-service-two` |
| Terraform not using modules | `velq-demo-service-two` | Issue created in `velq-demo-service-two` |
| Low module adoption (org) | Org-level signal | Org-level issue or summary |
| Platform-aligned (no issues) | `velq-demo-service-one` | No issues raised |

---

## 3. What "Correct Behavior" Looks Like

### velq-demo-service-one

Velq should scan this repository and find **no violations**. No issues should be created. This repo is the reference implementation and serves as the control group.

### velq-demo-service-two

Velq should create **at least the following GitHub issues** in this repository:

#### Issue: CI/CD pipeline is missing

```
Title: [Velq] CI/CD pipeline is not configured
Body:
  This repository has no GitHub Actions workflow. All services are
  expected to have an automated pipeline for testing and deployment.
  
  How to fix: Add a .github/workflows/deploy.yml or similar workflow.
```

#### Issue: CODEOWNERS file is missing

```
Title: [Velq] Code ownership is not defined
Body:
  This repository has no CODEOWNERS file. Without ownership defined,
  there is no accountability for reviews and no automated review
  assignments.
  
  How to fix: Add a CODEOWNERS file at the root or .github/CODEOWNERS.
```

#### Issue: Secrets committed to source control

```
Title: [Velq] Secrets detected in source control
Body:
  A .env file containing credentials has been committed to this
  repository. This is a critical security violation.
  
  How to fix:
  1. Remove the .env file from the repository and git history.
  2. Rotate all credentials that were exposed.
  3. Use AWS Secrets Manager, environment variables injected at deploy
     time, or a secrets manager integration instead.
  4. Add .env to .gitignore.
```

#### Issue: Terraform not using platform modules

```
Title: [Velq] Infrastructure is not using shared platform modules
Body:
  The infra/ directory contains raw Terraform resources instead of
  consuming the shared modules from velq-demo-terraform-modules.
  
  How to fix: Replace raw resource blocks with module references, e.g.:
    module "vpc" {
      source = "github.com/Velq-dev/velq-demo-terraform-modules//modules/vpc"
    }
```

---

## 4. How to Validate That Velq Is Working Properly

### Step 1: Trigger a scan

Velq typically scans on:
- Push to the default branch
- Pull request events
- Manual webhook trigger (if supported)

To trigger a scan, make a small commit to `velq-demo-service-two`:

```bash
git clone https://github.com/Velq-dev/velq-demo-service-two.git
cd velq-demo-service-two
echo "# trigger scan" >> README.md
git add README.md
git commit -m "chore: trigger Velq scan"
git push
```

### Step 2: Check for issues

After the webhook is received and processed, navigate to:

```
https://github.com/Velq-dev/velq-demo-service-two/issues
```

You should see one or more issues created by the Velq bot.

### Step 3: Verify no issues in service-one

Navigate to:

```
https://github.com/Velq-dev/velq-demo-service-one/issues
```

Velq should have created **zero issues** here.

### Step 4: Check deduplication

Trigger the scan again by pushing another commit. Velq should **not** create duplicate issues. Each issue should only appear once (deduplication by marker in issue body).

### Step 5: Verify issue content

Each created issue should:
- Have a clear title identifying the violation
- Include a description explaining why it's a problem
- Include actionable fix instructions
- Be labeled appropriately (if Velq uses labels)
- Reference the specific file or path where the violation was found (where applicable)

---

## Appendix: Signal Checklist

Use this checklist to confirm all expected signals are detectable:

- [ ] `velq-demo-service-two` has no `.github/workflows/` directory
- [ ] `velq-demo-service-two` has no `CODEOWNERS` file
- [ ] `velq-demo-service-two` has a committed `.env` file
- [ ] `velq-demo-service-two/infra/main.tf` uses only raw `resource` blocks (no `module` blocks)
- [ ] `velq-demo-service-one` has `.github/workflows/deploy.yml`
- [ ] `velq-demo-service-one` has `CODEOWNERS`
- [ ] `velq-demo-service-one/infra/main.tf` uses `module "vpc"` and `module "ecs_service"`
- [ ] `velq-demo-terraform-modules` contains `modules/vpc` and `modules/ecs_service`

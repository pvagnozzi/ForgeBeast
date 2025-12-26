# 🛡️ GitHub Branch Protection Configuration

This document provides instructions for configuring branch protection rules for the DevBuddy project to ensure code quality, security, and proper review processes.

## 🎯 Branch Strategy

DevBuddy uses the following protected branches:

- **`main`**: Production-ready code (protected, PR only)
- **`dev`**: Integration branch for features (protected, PR only)

## 📋 Branch Protection Rules

### Configuration for `main` Branch

Navigate to: **Settings → Branches → Branch protection rules → Add rule**

**Branch name pattern**: `main`

#### Required Settings:

✅ **Require a pull request before merging**
- ✅ Require approvals: **1**
- ✅ Dismiss stale pull request approvals when new commits are pushed
- ✅ Require review from Code Owners
- ✅ Require approval of the most recent reviewable push

✅ **Require status checks to pass before merging**
- ✅ Require branches to be up to date before merging
- **Required status checks**:
  - ✅ `build` (Build and Test)
  - ✅ `code-quality` (Code Quality Analysis)
  - ✅ `security` (Security Scan)
  - ✅ `coverage` (Code Coverage Report)

✅ **Require conversation resolution before merging**

✅ **Require signed commits**

✅ **Require linear history**

✅ **Include administrators**

✅ **Restrict who can push to matching branches**
- Only maintainers and administrators

✅ **Allow force pushes**
- ❌ Disabled

✅ **Allow deletions**
- ❌ Disabled

---

### Configuration for `dev` Branch

Navigate to: **Settings → Branches → Branch protection rules → Add rule**

**Branch name pattern**: `dev`

#### Required Settings:

✅ **Require a pull request before merging**
- ✅ Require approvals: **1**
- ✅ Dismiss stale pull request approvals when new commits are pushed
- ❌ Require review from Code Owners (optional for dev)

✅ **Require status checks to pass before merging**
- ✅ Require branches to be up to date before merging
- **Required status checks**:
  - ✅ `build` (Build and Test)
  - ✅ `code-quality` (Code Quality Analysis)
  - ✅ `security` (Security Scan)
  - ✅ `coverage` (Code Coverage Report)

✅ **Require conversation resolution before merging**

✅ **Require signed commits** (recommended)

✅ **Include administrators**

✅ **Restrict who can push to matching branches**
- Developers, maintainers, and administrators

✅ **Allow force pushes**
- ❌ Disabled

✅ **Allow deletions**
- ❌ Disabled

---

## 🔒 CODEOWNERS File

Create a `.github/CODEOWNERS` file to automatically request reviews:

```
# DevBuddy Code Owners

# Default owners for everything
* @piergiorgio-vagnozzi

# Backend code
/src/backend/ @piergiorgio-vagnozzi @backend-team

# Frontend code
/src/frontend/ @piergiorgio-vagnozzi @frontend-team

# Plugin SDK
/src/shared/DevBuddy.Shared.Plugin/ @piergiorgio-vagnozzi

# Documentation
*.md @piergiorgio-vagnozzi @docs-team

# CI/CD workflows
/.github/workflows/ @piergiorgio-vagnozzi @devops-team

# Security policies
/SECURITY.md @piergiorgio-vagnozzi @security-team
```

---

## 🚀 PR Workflow

### For Contributors

1. **Create feature branch** from `dev`:
   ```powershell
   git checkout dev
   git pull origin dev
   git checkout -b feature/my-feature
   ```

2. **Make changes and commit**:
   ```powershell
   git add .
   git commit -m "feat: add new feature"
   git push origin feature/my-feature
   ```

3. **Create Pull Request** to `dev` branch:
   - Fill out PR template completely
   - Wait for CI checks to pass
   - Address review feedback
   - Request re-review if needed

4. **After approval**:
   - PR will be merged by maintainer
   - Feature branch will be deleted

### For Maintainers

1. **Review PR**:
   - Check code quality
   - Verify tests pass
   - Review security implications
   - Check documentation updates

2. **Approve or request changes**:
   - Use GitHub review feature
   - Provide constructive feedback
   - Request changes if needed

3. **Merge PR**:
   - Ensure all checks pass
   - Ensure all conversations resolved
   - Use "Squash and merge" for clean history
   - Delete feature branch after merge

4. **Release to main**:
   - Create release PR from `dev` to `main`
   - Follow same review process
   - Tag release after merge

---

## 📊 Required Status Checks

All PRs must pass the following checks:

### 1. Build and Test
- ✅ Solution builds without errors
- ✅ All unit tests pass
- ✅ All integration tests pass

### 2. Code Quality Analysis
- ✅ SonarCloud quality gate passed
- ✅ No new code smells
- ✅ No new bugs
- ✅ No new vulnerabilities
- ✅ Code formatting check passed

### 3. Security Scan
- ✅ No vulnerable dependencies
- ✅ Snyk security scan passed
- ✅ No high/critical security issues

### 4. Code Coverage
- ✅ Coverage ≥ 80%
- ✅ Coverage report generated
- ✅ No significant coverage drop

---

## 🔧 Bypass Protection (Emergency Only)

In rare emergency situations, administrators can temporarily bypass protection rules:

1. **Navigate to**: Settings → Branches → Branch protection rules
2. **Temporarily disable**: "Include administrators"
3. **Make emergency fix**
4. **Re-enable protection** immediately after
5. **Create follow-up PR** for proper review

**⚠️ Warning**: Use this only for critical production fixes. Document the reason and create a post-mortem issue.

---

## 📝 Enforcement Policy

### Violations
Attempts to bypass branch protection without proper authorization will result in:

1. **First offense**: Warning and education
2. **Second offense**: Temporary repository access removal
3. **Third offense**: Permanent access removal

### Exceptions
Emergency bypasses require:
- Clear documentation of the emergency
- Approval from repository owner
- Post-mortem analysis
- Follow-up PR with proper review

---

## 🔄 Review Policy

### Required Reviewers

- **1 approval required** for all PRs
- **Code owners automatically requested** for their areas
- **Security team review required** for security-related changes
- **Architecture review required** for significant architectural changes

### Review Timeline

- **Initial review**: Within 2 business days
- **Follow-up review**: Within 1 business day after changes
- **Final approval**: After all feedback addressed

### Review Checklist

Reviewers should verify:

- [ ] Code follows project standards
- [ ] All tests pass and new tests added
- [ ] Documentation updated
- [ ] Security considerations addressed
- [ ] Performance implications considered
- [ ] Breaking changes documented
- [ ] PR template filled completely

---

## 📞 Questions?

For questions about branch protection:

- **General questions**: GitHub Discussions
- **Access issues**: Repository administrators
- **Policy clarifications**: CONTRIBUTING.md

---

**Last Updated**: December 5, 2025

**Maintained by**: DevBuddy Project Team

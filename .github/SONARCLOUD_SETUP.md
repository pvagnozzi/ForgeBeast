# 📊 SonarCloud Setup Guide

This guide provides step-by-step instructions for configuring SonarCloud integration for the DevBuddy project.

## 🎯 Prerequisites

- GitHub account with admin access to DevBuddy repository
- SonarCloud account (free for public repositories)

---

## 🚀 Initial Setup

### Step 1: Create SonarCloud Account

1. Visit [SonarCloud](https://sonarcloud.io/)
2. Click **"Log in"** and select **"With GitHub"**
3. Authorize SonarCloud to access your GitHub account

### Step 2: Import DevBuddy Project

1. Click **"+"** in top right → **"Analyze new project"**
2. Select your GitHub organization/account
3. Find and select **"devbuddy"** repository
4. Click **"Set Up"**

### Step 3: Choose Analysis Method

1. Select **"With GitHub Actions"** (already configured in `.github/workflows/ci.yml`)
2. SonarCloud will display your project key

### Step 4: Configure Project Key

Your project key should be: `{your-github-org}_devbuddy`

Example: `piergiorgio-vagnozzi_devbuddy`

**⚠️ Important**: Update `.github/workflows/ci.yml` if the key is different:

```yaml
- name: SonarCloud Scan
  env:
    SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
  run: |
    dotnet sonarscanner begin /k:"YOUR_PROJECT_KEY" \
      /o:"YOUR_ORGANIZATION" \
      /d:sonar.host.url="https://sonarcloud.io" \
      /d:sonar.token="${{ secrets.SONAR_TOKEN }}" \
      /d:sonar.cs.opencover.reportsPaths="**/coverage.opencover.xml" \
      /d:sonar.exclusions="**/*.Tests.*/**,**/Program.cs"
```

---

## 🔑 Generate and Configure Token

### Step 1: Create SonarCloud Token

1. Go to **Account → Security → Tokens**
2. Click **"Generate Token"**
3. Set name: **"DevBuddy GitHub Actions"**
4. Set type: **"Global Analysis Token"**
5. Set expiration: **"No expiration"** (or 90 days and renew periodically)
6. Click **"Generate"**
7. **⚠️ Copy the token immediately** (you won't see it again)

### Step 2: Add Token to GitHub Secrets

1. Navigate to your GitHub repository
2. Go to **Settings → Secrets and variables → Actions**
3. Click **"New repository secret"**
4. Name: `SONAR_TOKEN`
5. Value: Paste the token you copied
6. Click **"Add secret"**

---

## ⚙️ Configure Quality Gate

### Step 1: Access Quality Gate Settings

1. In SonarCloud, go to your project
2. Click **"Administration" → "Quality Gate"**

### Step 2: Create Custom Quality Gate

1. Click **"Create"**
2. Name: **"DevBuddy Quality Gate"**
3. Add the following conditions:

#### Code Coverage
- **Metric**: Coverage
- **Operator**: is less than
- **Value**: 80%
- **Status**: Failed

#### Reliability
- **Metric**: Reliability Rating
- **Operator**: is worse than
- **Value**: A
- **Status**: Failed

#### Security
- **Metric**: Security Rating
- **Operator**: is worse than
- **Value**: A
- **Status**: Failed

#### Maintainability
- **Metric**: Maintainability Rating
- **Operator**: is worse than
- **Value**: A
- **Status**: Failed

#### Duplications
- **Metric**: Duplicated Lines (%)
- **Operator**: is greater than
- **Value**: 3%
- **Status**: Failed

#### New Code (On New Code Period)
- **Metric**: Coverage on New Code
- **Operator**: is less than
- **Value**: 80%
- **Status**: Failed

- **Metric**: Duplicated Lines (%) on New Code
- **Operator**: is greater than
- **Value**: 3%
- **Status**: Failed

### Step 3: Set as Default

1. Click **"Set as Default"** for DevBuddy project

---

## 🔧 Project Configuration

### General Settings

Navigate to **Administration → General Settings**:

#### Project Key and Name
- **Project Key**: `{org}_devbuddy`
- **Project Name**: `DevBuddy`

#### Main Branch
- **Main Branch**: `main`

#### New Code Period
- **New Code Period**: Previous version
- **Alternative**: Last 30 days for active development

### Languages

Navigate to **Administration → Languages**:

#### C#
- **File suffixes**: `.cs,.csx,.razor`
- **Analyzer version**: Latest

#### Python
- **File suffixes**: `.py`

#### JavaScript/TypeScript
- **File suffixes**: `.js,.jsx,.ts,.tsx`

### Analysis Scope

Navigate to **Administration → Analysis Scope**:

#### Wildcards Patterns

**Files to Exclude**:
```
**/*.Tests.Unit/**
**/*.Tests.Integration/**
**/*.Tests.E2E/**
**/obj/**
**/bin/**
**/TestResults/**
**/wwwroot/lib/**
**/node_modules/**
**/Program.cs
**/*.Designer.cs
**/*.Generated.cs
```

**Test Files**:
```
**/*.Tests.Unit/**/*.cs
**/*.Tests.Integration/**/*.cs
**/*.Tests.E2E/**/*.cs
```

**Coverage Exclusions**:
```
**/Program.cs
**/*.Designer.cs
**/*.Generated.cs
**/Migrations/**
```

---

## 📊 Configure Pull Request Decoration

### Step 1: Enable PR Decoration

1. Navigate to **Administration → General Settings → Pull Requests**
2. **Provider**: GitHub
3. **Repository identifier**: `{username}/devbuddy`
4. **Enable**: ✅ Decorate Pull Requests

### Step 2: Configure Decoration Options

- ✅ **Summary Comment**: Enabled
- ✅ **Inline Comments**: Enabled
- ✅ **Analysis Summary**: Enabled

### Step 3: Verify GitHub Integration

1. Create a test PR
2. Verify SonarCloud bot comments appear
3. Check that quality gate status is visible

---

## 🎨 Badge Configuration

### Step 1: Get Badge Markdown

1. In SonarCloud, go to **Information → Get project badges**
2. Copy the markdown for:
   - Quality Gate Status
   - Coverage
   - Bugs
   - Code Smells
   - Security Rating
   - Vulnerabilities

### Step 2: Add to README.md

Already configured in `README.md`:

```markdown
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project={org}_devbuddy&metric=alert_status)](https://sonarcloud.io/summary/new_code?id={org}_devbuddy)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project={org}_devbuddy&metric=coverage)](https://sonarcloud.io/summary/new_code?id={org}_devbuddy)
```

**⚠️ Update** `{org}_devbuddy` with your actual project key.

---

## 🔍 Verification Checklist

After setup, verify:

- [ ] SonarCloud project created and linked
- [ ] `SONAR_TOKEN` secret configured in GitHub
- [ ] Quality Gate configured with 80% coverage requirement
- [ ] PR decoration enabled and working
- [ ] Badges display correctly in README.md
- [ ] First analysis completed successfully
- [ ] Quality Gate status visible on SonarCloud dashboard
- [ ] Test coverage reports uploaded correctly
- [ ] Exclusion patterns working (tests excluded from coverage)

---

## 🧪 Test the Integration

### Step 1: Trigger CI/CD

1. Create a test branch:
   ```powershell
   git checkout -b test/sonarcloud-integration
   ```

2. Make a small change:
   ```powershell
   echo "# SonarCloud Integration Test" >> SONARCLOUD.md
   git add SONARCLOUD.md
   git commit -m "test: verify SonarCloud integration"
   git push origin test/sonarcloud-integration
   ```

3. Create a Pull Request to `dev`

### Step 2: Monitor Analysis

1. Go to **Actions** tab in GitHub
2. Watch the **CI/CD** workflow
3. Check that `code-quality` job succeeds
4. Verify SonarCloud analysis completes

### Step 3: Check PR Decoration

1. Open the PR
2. Verify SonarCloud bot comments appear
3. Check quality gate status
4. Review inline comments (if any issues found)

### Step 4: View Dashboard

1. Go to SonarCloud project dashboard
2. Verify metrics are populated:
   - Coverage percentage
   - Bugs count
   - Vulnerabilities count
   - Code smells count
   - Duplications percentage

---

## 🚨 Troubleshooting

### Problem: Analysis Fails with "Unauthorized"

**Solution**:
1. Verify `SONAR_TOKEN` secret exists in GitHub
2. Regenerate token in SonarCloud if expired
3. Update GitHub secret with new token

### Problem: Coverage Not Showing

**Solution**:
1. Check that `coverage.opencover.xml` files are generated
2. Verify path in workflow: `/d:sonar.cs.opencover.reportsPaths="**/coverage.opencover.xml"`
3. Check SonarCloud logs for coverage import errors
4. Ensure tests run before SonarCloud analysis

### Problem: Quality Gate Always Fails

**Solution**:
1. Check quality gate conditions in SonarCloud
2. Verify coverage threshold (should be 80%)
3. Review specific failing conditions
4. Check if new code period is configured correctly

### Problem: PR Decoration Not Working

**Solution**:
1. Verify GitHub App is installed on repository
2. Check PR decoration settings in SonarCloud
3. Ensure SonarCloud has permission to comment on PRs
4. Re-authorize GitHub integration if needed

### Problem: Wrong Project Key

**Solution**:
1. Update project key in SonarCloud: **Administration → Update Key**
2. Update `.github/workflows/ci.yml` with new key
3. Trigger new analysis

---

## 📚 Best Practices

### Regular Maintenance

- **Review Quality Gate**: Monthly
- **Update Exclusions**: As project structure changes
- **Review Security Hotspots**: Weekly
- **Address Technical Debt**: Quarterly
- **Update Token**: Before expiration (if set)

### Monitoring

- **Dashboard Review**: Daily for active development
- **New Issues**: Address immediately
- **Coverage Trends**: Monitor weekly
- **Duplication**: Keep below 3%
- **Maintainability Rating**: Maintain A rating

### Team Practices

- **Don't Disable Rules**: Without team discussion
- **Address Security Issues**: Before merging PR
- **Document Exceptions**: In code with `// NOSONAR` and reason
- **Review Hotspots**: During code review
- **Maintain Coverage**: ≥80% at all times

---

## 🔗 Useful Links

- **SonarCloud Documentation**: https://docs.sonarcloud.io/
- **Quality Gate Documentation**: https://docs.sonarcloud.io/improving/quality-gates/
- **.NET Coverage**: https://docs.sonarcloud.io/advanced-setup/languages/c-cpp-objective-c/dotnet-code-coverage/
- **PR Decoration**: https://docs.sonarcloud.io/improving/pull-request-analysis/
- **GitHub Integration**: https://docs.sonarcloud.io/integrations/github/

---

## 📞 Support

For SonarCloud issues:

- **Community Forum**: https://community.sonarsource.com/
- **Stack Overflow**: Tag `sonarcloud` and `sonarqube`
- **GitHub Issues**: For CI/CD integration problems

---

**Last Updated**: December 5, 2025

**Maintained by**: DevBuddy Project Team

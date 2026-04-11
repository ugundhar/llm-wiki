# Runtime Onboarding

**Type**: Method / Onboarding Process  
**Domain**: SAP Application Foundation  
**Source**: APP FND Toolkit 12 (§Runtime Onboarding Steps)

---

## Overview

Onboarding process to gain access to SAP Application Foundation runtime infrastructure for deploying agents on BTP/Kyma.

---

## Step 1: Get Added to GitHub Organization

### As a Team Member

**How to Get Access**:
1. Contact your organization administrator
2. Request to be added to the GitHub **"app-fnd"** team in your org
3. You should receive an IAS email in ~30 minutes to complete onboarding

### ⚠️ Critical: Activate Your Account

You will receive an IAS email with subject: **"Activate Your Account for User Profile"**

**You MUST**:
- Click the activation link in the email
- Set your password for Identity Authentication Service (IAS)
- Without completing this, you won't have access to the system

---

## As an Administrator

If you're setting up Application Foundation for your organization:

### Create app-fnd Team

Create a team named **`app-fnd`** within your GitHub organization.

⚠️ **Critical Requirement**: This team is required for BTP Runtime to function.

### Install Application Foundation GitHub App

This triggers the automatic onboarding process.

**Installation URL**:  
[https://github.tools.sap/github-apps/app-fnd-toolkit](https://github.tools.sap/github-apps/app-fnd-toolkit)

**What This Does**:
- Provisions BTP infrastructure automatically
- Sets up Kyma cluster
- Configures monitoring and logging
- Grants team member access

---

## Step 2: Onboarding Complete!

Once you receive confirmation emails, your organization is ready for application deployment.

### What You Now Have

- ✅ Complete BTP infrastructure
- ✅ Kyma cluster access
- ✅ Monitoring and logging
- ✅ Team member access configured

---

## Step 3: Common Issues

### Did Not Receive IAS Email

**Check**:
- Spam/junk folder
- Correct email address in GitHub profile
- Wait 30-60 minutes (processing time)

**Solution**: Contact organization administrator to resend invitation

### Cannot Access Kyma Dashboard

**Check**:
- IAS account activated (password set)
- Member of `app-fnd` team in GitHub org
- Correct BTP subaccount permissions

**Solution**: Verify team membership and IAS activation status

### GitHub App Installation Failed

**Check**:
- Organization admin permissions
- App installed on correct organization
- `app-fnd` team exists before installation

**Solution**: Uninstall and reinstall GitHub app, ensure team exists first

---

## Next Steps

After successful onboarding:

1. [[dev-environment-setup.md|Set up development environment]] (VS Code, Cline)
2. [[local-agent-testing.md|Create and test agent locally]]
3. Deploy agent to Kyma cluster via CI/CD

---

## Related Concepts

- [[dev-environment-setup.md]] - Development environment configuration
- [[app-fnd-toolkit.md]] - Complete training course (Module 2.1)
- [[agent-debugging.md]] - Accessing Kyma cluster for debugging

---

**Why It Matters**: Onboarding grants access to the entire Application Foundation infrastructure. Without proper activation (especially IAS), developers cannot access BTP services or deploy agents.

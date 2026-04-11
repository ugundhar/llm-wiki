---
title: "APP FND Toolkit"
source: "https://pages.github.tools.sap/application-foundation/agent-documentation/#sdk"
author:
published:
created: 2026-04-11
description:
tags:
  - "clippings"
---
## Code-based Agents

### AppFND SDK

SAP Cloud SDK for Python (Open Source)

The SAP Cloud SDK for Python is now **open source**! It provides a comprehensive set of Python modules to accelerate your agent development with pre-built integrations for essential BTP services.

🎉 Now Available on PyPI

Install directly from PyPI - no Artifactory credentials needed:

`pip install sap-cloud-sdk`

SDK Repository Contributing

The SDK was originally hosted internally at `application-foundation-sdk-python` (now deprecated) and has been replaced by the open source repository at `sap-cloud-sdk`.

Internal Mirror for Development

An internal mirror of [cloud-sdk-python](https://github.com/SAP/cloud-sdk-python) was provided to support development of features with confidential information that are not ready to be publicly released.

This mirror:

- Allows teams to work on unreleased features without exposing confidential information.
- Is intended only for internal testing.
- Will not receive official releases.
- Serves as a staging area before those features are ready to be contributed to the public repository.

Contributing to the SDK

If you're developing a new SDK module or feature:

- **Public features (default):** Contribute directly to [cloud-sdk-python](https://github.com/SAP/cloud-sdk-python) via pull request.
- **Confidential/unreleased features:** Use the [internal mirror](https://github.tools.sap/application-foundation/cloud-sdk-python) for development. Once your underlying feature is ready to be publicly released and all confidential information is removed, contribute to the public repository via pull request.
- Share your contribution plans early with the SDK team for timely reviews.
- Never include internal links, confidential information, or unreleased service names in public contributions.

⚠️ **All features developed in the internal mirror must eventually be merged to the official open source repository.**

For detailed guidelines, refer to the [SDK Contributing Guide](https://github.com/SAP/cloud-sdk-python/blob/main/CONTRIBUTING.md).

🚀 Automated Migration (Recommended)

The **sap-sdk-python-migration** skill automates the entire migration process. It will update all imports, dependencies, and configuration files for you.

**Setup:** Check if the skill exists in your project at `.claude/skills/sap-sdk-python-migration/`

If not present, copy it from the [agent-skills repository](https://github.tools.sap/application-foundation/agent-skills/tree/main/.claude/skills/sap-sdk-python-migration) to your project's `.claude/skills/` directory.

Then simply ask your coding agent:

`Migrate my project to the open source SAP Cloud SDK`

Manual Migration Steps

If you prefer to migrate manually or want to understand what changes are needed, follow the steps below. The entire process takes about 15-30 minutes per project.

#### Step 1: What Changed

The Application Foundation Python SDK has been open sourced and is now available as `sap-cloud-sdk` on PyPI.

Key Changes:

- **Package Name:** `application-foundation-sdk-python` → `sap-cloud-sdk`
- **Installation:** No Artifactory credentials needed
- **Import Paths:** Reorganized for better clarity
- **API:** Fully backward compatible

Before vs After:

❌ Before (Internal SDK)

`pip install application-foundation-sdk-python \` `  --index-url "https://..."`

✅ After (Open Source SDK)

`pip install sap-cloud-sdk`

Import Path Changes:

Before:

`application_foundation_sdk_python.auditlog`

After:

`sap_cloud_sdk.core.auditlog`

`application_foundation_sdk_python.destination`

`sap_cloud_sdk.destination`

`application_foundation_sdk_python.objectstore`

`sap_cloud_sdk.objectstore`

`application_foundation_sdk_python.telemetry`

`sap_cloud_sdk.core.telemetry`

#### Step 2: Update Dependencies

Update your `requirements.txt` to use the open source SDK.

Step 1: Update requirements.txt

❌ Before:

```
application-foundation-sdk-python>=1.4.1
```

✅ After:

```
sap-cloud-sdk>=0.0.1
```

Step 2: Remove Artifactory Configuration

Remove these from your environment and CI/CD:

- `ARTIFACTORY_USER`
- `ARTIFACTORY_TOKEN`
- `--index-url` flags from pip commands
- Artifactory `ARG` declarations in Dockerfile

Step 3: Install Dependencies

```
pip install -r requirements.txt
```

That's it! No Artifactory credentials needed.

#### Step 3: Update Import Statements

Update all Python import statements to use the new package structure.

Manual Import Updates:

Audit Log:

`from application_foundation_sdk_python.auditlog import create_client`

`from sap_cloud_sdk.core.auditlog import create_client`

Destination:

`from application_foundation_sdk_python.destination import create_client`

`from sap_cloud_sdk.destination import create_client`

Object Store:

`from application_foundation_sdk_python.objectstore import create_client`

`from sap_cloud_sdk.objectstore import create_client`

Telemetry:

`from application_foundation_sdk_python.telemetry import auto_instrument`

`from sap_cloud_sdk.core.telemetry import auto_instrument`

#### Step 4: Test & Deploy

Test your migrated application locally and deploy to verify everything works correctly.

Local Testing:

1\. Install dependencies:

```
pip install -r requirements.txt
```

2\. Run your application:

```
python app/main.py
```

3\. Verify functionality:

- Test all SDK integrations
- Check logs for import errors
- Verify telemetry data collection

Docker Testing:

```
# Build the updated image
docker build -t my-agent:migrated .

# Run and test
docker run -p 9000:9000 my-agent:migrated
```

✅ Migration Checklist

Updated `requirements.txt`

Updated all import statements

Removed Artifactory credentials

Updated Dockerfile

Updated CI/CD workflows

Tested locally

Tested Docker build

Deployed to dev environment

Verified telemetry
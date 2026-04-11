# SAP Cloud SDK (AppFND SDK)

**Type**: Development Framework  
**Domain**: SAP BTP, AI Agents  
**Source**: APP FND Toolkit 9 (§AppFND SDK)

---

## Overview

The **SAP Cloud SDK for Python** is now **open source**! It provides a comprehensive set of Python modules to accelerate agent development with pre-built integrations for essential BTP services.

🎉 **Now Available on PyPI** - Install directly, no Artifactory credentials needed:

```bash
pip install sap-cloud-sdk
```

---

## Key Changes (Open Source Migration)

### Package Name

- ❌ Before: `application-foundation-sdk-python`
- ✅ After: `sap-cloud-sdk`

### Installation

- ❌ Before: Requires Artifactory credentials and `--index-url`
- ✅ After: Direct from PyPI, no credentials needed

### Import Paths

Reorganized for better clarity:

| Before | After |
|--------|-------|
| `application_foundation_sdk_python.auditlog` | `sap_cloud_sdk.core.auditlog` |
| `application_foundation_sdk_python.destination` | `sap_cloud_sdk.destination` |
| `application_foundation_sdk_python.objectstore` | `sap_cloud_sdk.objectstore` |
| `application_foundation_sdk_python.telemetry` | `sap_cloud_sdk.core.telemetry` |

### API Compatibility

✅ **Fully backward compatible** - no breaking changes to API

---

## SDK Repositories

### Public Repository (Primary)

[github.com/SAP/cloud-sdk-python](https://github.com/SAP/cloud-sdk-python)

- Official open source repository
- All public features contributed here
- Receives official releases published to PyPI

### Internal Mirror (Staging Only)

[github.tools.sap/application-foundation/cloud-sdk-python](https://github.tools.sap/application-foundation/cloud-sdk-python)

**Purpose**: Support development of features with confidential information not ready for public release.

**Important Notes**:
- Intended only for internal testing
- Will NOT receive official releases
- Serves as staging area before contributing to public repo
- ⚠️ All features must eventually merge to official open source repo

---

## Contributing to the SDK

### Public Features (Default)

Contribute directly to [cloud-sdk-python](https://github.com/SAP/cloud-sdk-python) via pull request.

### Confidential/Unreleased Features

1. Use [internal mirror](https://github.tools.sap/application-foundation/cloud-sdk-python) for development
2. Once feature is ready to be publicly released and confidential info removed
3. Contribute to public repository via pull request

**Best Practices**:
- Share contribution plans early with SDK team for timely reviews
- Never include internal links, confidential info, or unreleased service names in public contributions

[SDK Contributing Guide](https://github.com/SAP/cloud-sdk-python/blob/main/CONTRIBUTING.md)

---

## Migration Guide

### 🚀 Automated Migration (Recommended)

Use the **sap-sdk-python-migration** skill to automate the entire process.

**Setup**: Check if skill exists at `.claude/skills/sap-sdk-python-migration/`

If not present, copy from [agent-skills repository](https://github.tools.sap/application-foundation/agent-skills/tree/main/.claude/skills/sap-sdk-python-migration).

Then ask your coding agent:
```
Migrate my project to the open source SAP Cloud SDK
```

### Manual Migration Steps

Takes about 15-30 minutes per project.

#### Step 1: Update Dependencies

**requirements.txt**:

❌ Before:
```
application-foundation-sdk-python>=1.4.1
```

✅ After:
```
sap-cloud-sdk>=0.0.1
```

**Remove Artifactory Configuration**:
- `ARTIFACTORY_USER`
- `ARTIFACTORY_TOKEN`
- `--index-url` flags from pip commands
- Artifactory `ARG` declarations in Dockerfile

**Install**:
```bash
pip install -r requirements.txt
```

#### Step 2: Update Import Statements

**Audit Log**:
```python
# Before
from application_foundation_sdk_python.auditlog import create_client

# After
from sap_cloud_sdk.core.auditlog import create_client
```

**Destination**:
```python
# Before
from application_foundation_sdk_python.destination import create_client

# After
from sap_cloud_sdk.destination import create_client
```

**Object Store**:
```python
# Before
from application_foundation_sdk_python.objectstore import create_client

# After
from sap_cloud_sdk.objectstore import create_client
```

**Telemetry**:
```python
# Before
from application_foundation_sdk_python.telemetry import auto_instrument

# After
from sap_cloud_sdk.core.telemetry import auto_instrument
```

#### Step 3: Test & Deploy

**Local Testing**:
```bash
pip install -r requirements.txt
python app/main.py
```

Verify:
- Test all SDK integrations
- Check logs for import errors
- Verify telemetry data collection

**Docker Testing**:
```bash
docker build -t my-agent:migrated .
docker run -p 9000:9000 my-agent:migrated
```

#### ✅ Migration Checklist

- [ ] Updated `requirements.txt`
- [ ] Updated all import statements
- [ ] Removed Artifactory credentials
- [ ] Updated Dockerfile
- [ ] Updated CI/CD workflows
- [ ] Tested locally
- [ ] Tested Docker build
- [ ] Deployed to dev environment
- [ ] Verified telemetry

---

## Related Concepts

- [[btp-destinations.md]] - SDK module for destination management
- [[agent-telemetry.md]] - SDK module for telemetry
- [[local-agent-testing.md]] - Using SDK locally

---

**Why It Matters**: The SDK being open source removes friction from development. No Artifactory credentials, simpler installation, and community contributions all accelerate agent development.

---
title: "APP FND Toolkit"
source: "https://pages.github.tools.sap/application-foundation/agent-documentation/#document-grounding"
author:
published:
created: 2026-04-11
description:
tags:
  - "clippings"
---
## Code-based Agents

### Document Grounding

#### Overview

Document Grounding enables Retrieval-Augmented Generation (RAG) through the SAP AI Core Orchestration Service. It allows your AI agents to access and retrieve information from configured document repositories without managing vector stores or search infrastructure directly.

LiteLLM provides a unified API to interact with SAP AI Core's grounding service, supporting multiple repository types including vector stores, Help Center, and Enterprise Search.

#### Interim Solution Notice

This solution leverages existing SAP AI Core Document Grounding capabilities via a SAP-contributed LiteLLM branch. It is being provided as an interim enablement to unblock Lines of Business (LOBs) and allow early experimentation with RAG capabilities.

Why a New Solution Is Needed:

The current Document Grounding via AI Core does not fully address multi-tenant isolation requirements, and additional security measures are required for user/context document access control. Furthermore, this interim approach is not aligned with the planned target architecture.

Planned Solution:

The SAP AI Core team is actively proposing a new ADM-based (Application Document Management) solution that will address multitenancy and security requirements for production use.

Recommendation for LOBs:

⚠️ Lines of Business can start experimenting and developing with this interim solution. However, for **production-ready agents**, teams will need to implement the target ADM-based solution once it becomes available.

[ADM Architecture Document: Document Support for Agents](https://sap.sharepoint.com/:w:/r/teams/RAGE/Shared%20Documents/General/03_Architecture/Agents/Document%20Support%20for%20Agents.docx?d=w3620b7ded6ba4a4cb050dbf17585e84a&csf=1&web=1&e=w5mqJA)

**Contact for Clarification:** [Pankaj Unhale](mailto:pankaj.unhale@sap.com) or [Michael Haas](mailto:michael.haas01@sap.com)

#### RAG Complexity Notice

Document Grounding and RAG are powerful tools that can significantly enhance your AI agent's capabilities, but they also introduce new complexities. Make sure you really understand the RAG technique and the implications of grounding before integrating it into your agents. Sometimes it might be more effective to use traditional prompting techniques or fine-tuning instead of RAG, depending on your specific use case and constraints.

#### Installation

\[⚠️ Draft Version\]

Install the SAP-contributed branch with grounding parameter support:

Using pip:

```
pip install git+https://github.com/sap-contributions/litellm.git@sap-ai-workshop-rot
```

Using requirements.txt:

```
litellm @ git+https://github.com/sap-contributions/litellm.git@sap-ai-workshop-rot
```

⚠️ Warning:

The grounding parameter support is currently available in a **draft version**. For this feature to be officially available, a Pull Request needs to be merged on the LiteLLM repository.

#### Prerequisites

  
- SAP AI Core instance with Document Grounding enabled (already enabled on Container Hosting environments)
- Document Repository ID (Vector store, Help Center, Enterprise Search or Pipeline)
- Python packages: `langchain-community`, `pydantic-ai` (if using those frameworks)
  

#### How to prepare Document Grounding knowledge base

There are two main ways to prepare your knowledge base for Document Grounding:

- Option 1: Upload the documents to a supported data repository and run the data pipeline to vectorize the documents. For more information, see [Pipelines API](https://help.sap.com/docs/sap-ai-core/generative-ai/pipelines-api-d8cc0e369f994091b95a6d80aeadbc7f?locale=en-US&state=PRODUCTION&version=CLOUD).
- Option 2: Provide the chunks of document via Vector API directly. For more information, see [Vector API](https://help.sap.com/docs/sap-ai-core/generative-ai/vector-api-08e3d008addb4362986c73ff0151638c?locale=en-US&state=PRODUCTION&version=CLOUD).
  

To use grounding, choose from one of the following options.

  

#### How to Use LiteLLM with Grounding

Configure the grounding parameter to enable document retrieval in your LiteLLM completions:

```
from litellm import completion

grounding = {
    "type": "document_grounding_service",
    "config": {
        "placeholders": {
            "input": ["user_query"],
            "output": "grounding_response"
        },
        "filters": [{
            "id": "your-repository-id",
            "data_repository_type": "vector"
        }]
    }
}

response = completion(
    model="sap/anthropic--claude-4.5-sonnet",
    messages=[
        {"role": "system", "content": "You are a helpful assistant. Context: {{?grounding_response}}"},
        {"role": "user", "content": "{{?user_query}}"}
    ],
    placeholder_values={"user_query": "What is RAG?"},
    grounding=grounding
)

print(response.choices[0].message.content)
```

  

Pro Tip:

The `{{?placeholder_name}}` syntax allows dynamic value injection. The grounding response will be available in `{{?grounding_response}}`

  

#### How to Use LangChain with Grounding

Use LangChain's ChatLiteLLM with document grounding:

```
from langchain_community.chat_models import ChatLiteLLM
from langchain_core.messages import SystemMessage, HumanMessage

grounding = {
    "type": "document_grounding_service",
    "config": {
        "placeholders": {
            "input": ["user_query"],
            "output": "grounding_response"
        },
        "filters": [{
            "id": "your-repository-id",
            "data_repository_type": "vector"
        }]
    }
}

model = ChatLiteLLM(
    model="sap/anthropic--claude-4.5-sonnet",
    temperature=0
)

messages = [
    SystemMessage(
        content="You are a helpful assistant. Context: {{?grounding_response}}"
    ),
    HumanMessage(content="{{?user_query}}")
]

# Synchronous
result = model.invoke(
    messages,
    placeholder_values={"user_query": "What is RAG?"},
    grounding=grounding
)

# Asynchronous
result = await model.ainvoke(
    messages,
    placeholder_values={"user_query": "What is RAG?"},
    grounding=grounding
)

print(result)
```
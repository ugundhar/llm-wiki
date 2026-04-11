# Document Grounding

**Type**: Technique  
**Domain**: SAP AI Agents, RAG (Retrieval-Augmented Generation)  
**Source**: APP FND Toolkit 3 (§Document Grounding)

---

## Definition

Document Grounding enables **Retrieval-Augmented Generation (RAG)** through the SAP AI Core Orchestration Service. It allows AI agents to access and retrieve information from configured document repositories without managing vector stores or search infrastructure directly.

## How It Works

LiteLLM provides a unified API to interact with SAP AI Core's grounding service, supporting multiple repository types:
- Vector stores
- Help Center
- Enterprise Search

The grounding service retrieves relevant documents based on user queries and injects them into the LLM context using placeholder syntax.

## Interim Solution Notice

⚠️ **Important**: This is an **interim solution** to unblock Lines of Business (LOBs) for early RAG experimentation.

**Current Limitations**:
- Does not fully address multi-tenant isolation requirements
- Additional security measures needed for user/context document access control
- Not aligned with planned target architecture

**Planned Solution**:
SAP AI Core team is proposing an **ADM-based (Application Document Management)** solution that will address multitenancy and security for production use.

**Recommendation**:
- ✅ Use for **experimentation and development**
- ⚠️ For **production-ready agents**, wait for ADM-based solution

[Architecture Document](https://sap.sharepoint.com/:w:/r/teams/RAGE/Shared%20Documents/General/03_Architecture/Agents/Document%20Support%20for%20Agents.docx)

**Contacts**: Pankaj Unhale, Michael Haas

## RAG Complexity Warning

Document Grounding and RAG are powerful but introduce new complexities. **Understand RAG technique and implications before integrating**.

Sometimes more effective to use:
- Traditional prompting techniques
- Fine-tuning

Rather than RAG, depending on your use case.

## Installation

⚠️ Draft version - Install SAP-contributed branch with grounding parameter support:

**Using pip:**
```bash
pip install git+https://github.com/sap-contributions/litellm.git@sap-ai-workshop-rot
```

**Using requirements.txt:**
```
litellm @ git+https://github.com/sap-contributions/litellm.git@sap-ai-workshop-rot
```

**Warning**: Grounding parameter support is in draft. Requires Pull Request to be merged on LiteLLM repository for official availability.

## Prerequisites

- SAP AI Core instance with Document Grounding enabled (already enabled on Container Hosting environments)
- Document Repository ID (Vector store, Help Center, Enterprise Search, or Pipeline)
- Python packages: `langchain-community`, `pydantic-ai` (if using those frameworks)

## Preparing the Knowledge Base

Two main approaches:

### Option 1: Data Pipeline
Upload documents to supported data repository and run data pipeline to vectorize.
- See [Pipelines API](https://help.sap.com/docs/sap-ai-core/generative-ai/pipelines-api-d8cc0e369f994091b95a6d80aeadbc7f)

### Option 2: Direct Vector API
Provide document chunks via Vector API directly.
- See [Vector API](https://help.sap.com/docs/sap-ai-core/generative-ai/vector-api-08e3d008addb4362986c73ff0151638c)

## Usage Examples

### LiteLLM with Grounding

```python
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

### LangChain with Grounding

```python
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
```

## Placeholder Syntax

💡 **Pro Tip**: The `{{?placeholder_name}}` syntax allows dynamic value injection. The grounding response will be available in `{{?grounding_response}}`.

## Related Concepts

- [[mcp-hub.md]] - No-code platform for exposing APIs to agents
- [[sap-ai-core.md]] - SAP's AI/ML service providing orchestration
- [[app-fnd-toolkit.md]] - Complete toolkit for building SAP AI agents

---

**Why It Matters**: Document Grounding enables agents to access enterprise knowledge without building custom RAG infrastructure. Critical for agents that need to answer questions based on internal documentation, policies, or knowledge bases.

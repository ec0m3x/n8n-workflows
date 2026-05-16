# n8n Workflows

A collection of personal [n8n](https://n8n.io) workflow exports.

## Workflows

### paperless-n8n-ollama

AI-powered automatic document classification for [paperless-ngx](https://docs.paperless-ngx.com/).

**What it does:** Listens for new documents via webhook, fetches document content and existing metadata (tags, document types, correspondents) from paperless-ngx in parallel, sends everything to an AI model for classification, then patches the document with the generated title, tag, document type, and correspondent.

**AI routing:** Uses a local [Ollama](https://ollama.com) instance as the primary model (`gpt-oss:latest`). Falls back to Anthropic Claude (`claude-opus-4-6`) automatically when Ollama is unreachable.

**Classification rules (enforced via system prompt):**
- Title follows existing naming schemes from previous documents
- Exactly one tag per document (German single-noun style for new tags)
- Exactly one document type (German single-noun style for new types)
- Correspondent matched by main name, ignoring legal suffixes (GmbH, AG, etc.)
- New tags/document types are created in paperless-ngx on the fly if needed

**Required credentials in n8n:**
| Credential | Type | Used for |
|---|---|---|
| Header Auth Paperless | HTTP Header Auth | paperless-ngx API |
| Paperless-NGX | HTTP Bearer Auth | `Get Document` call |
| Ollama account | Ollama API | Local LLM |
| Anthropic account | Anthropic API | Fallback LLM |

**Setup:**
1. Import `paperless-n8n-ollama.json` via **Workflows → Import from file** in n8n
2. Re-map all credentials to your own
3. Configure paperless-ngx to POST to the webhook URL on document creation

## Usage

Import any `.json` file into n8n via **Workflows → Import from file**. Credentials are not included in exports and must be configured manually after import.

To contribute an updated workflow: export it from n8n (**Workflow menu → Download**) and replace the corresponding `.json` file.

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

This repository contains a single n8n workflow export: `paperless-n8n-ollama.json`. It is an AI-powered document classification pipeline for [paperless-ngx](https://docs.paperless-ngx.com/), triggered by a webhook whenever a new document is added.

## Workflow architecture

The flow runs in these stages:

**1. Ingestion**
- `Webhook` receives a POST from paperless-ngx containing `doc_url`
- `Extract ID` parses the document ID from the URL

**2. Parallel data fetching** (all triggered simultaneously from `Extract ID`)
- `Get Document` — fetches full document content (OCR text, original filename)
- `List Tags` → `Format` — available tags as `{id, slug}`
- `List Document Types` → `Format1` — available document types as `{id, slug}`
- `List correspondents` → `Format2` — available correspondents as `{id, name}`
- `List titles` → `Format3` — last 200 document titles for naming consistency

**3. AI classification**
- `Merge` + `Aggregate` collect all 5 streams into one payload
- `Check Ollama` pings `https://ollama.hl.sks-concept.de` (6 s timeout, continues on error)
- `If` routes to the local model (Ollama `gpt-oss:latest`) when available, otherwise falls back to Anthropic (`claude-opus-4-6`)
- `Format response` normalizes both AI outputs to the same JSON shape: `{title, tags, doctype, correspondent}`

**4. Entity resolution** (creates new tags/doctypes if AI returns a string instead of an ID)
- `Prepare` splits the AI response into existing IDs vs. new name strings
- `IF "Neue Tags?"` — if new tags exist: `Split new tags` → `Get or check tag` → `Use existing or new tag ID` → `IF "Tag exists?"` → `Create tag` (if not found)
- `IF "New doctype?"` — creates a new document type via POST if needed
- `Merge ID's` consolidates all resolved IDs

**5. Update**
- `Patch Document` sends a PATCH to the paperless-ngx API with title, tags, document_type, correspondent, and `created_date` (set to today)

## AI output contract

Both models receive the same system prompt (German) and must return **strict JSON only** — no markdown wrappers:

```json
{"title": "...", "tags": [<int_id> or "<new_name>"], "doctype": <int_id> or "<new_name>" or null, "correspondent": <int_id> or null}
```

Key rules encoded in the system prompt:
- **Title**: Match existing naming schemes exactly before inventing new ones
- **Tags**: Exactly ONE tag per document; prefer existing tags; new tags are one German noun
- **Document type**: Exactly one; prefer existing; new types are one German noun
- **Correspondent**: Match by main name component, ignoring legal suffixes (GmbH, AG, etc.)

## Credentials used (n8n credential IDs)

| Credential name | Used by |
|---|---|
| `Header Auth Paperless` (`NmqkN5E7FMYCnT3f`) | Most paperless-ngx API calls |
| `Paperless-NGX` (bearer, `zcXjnLUUWkOQjCCo`) | `Get Document` |
| `Ollama account` (`9YjNxs0fGZceeRWg`) | Ollama node |
| `Anthropic account` (`OcCfYPDnieyZPA4i`) | Anthropic node |

## Importing / exporting

To use this workflow: in n8n, go to **Workflows → Import from file** and select `paperless-n8n-ollama.json`. All credential references must be re-mapped to your own n8n credentials after import.

To export an updated version: **Workflow menu → Download**, then replace this file.

## Modifying the workflow

The workflow JSON is the canonical source — edit it by importing into n8n, making changes in the UI, then re-exporting. Direct JSON edits are possible but error-prone due to node position coordinates and connection graph structure.

When changing the AI prompt (inside `"options": {"system": "..."}` of the Ollama or Anthropic node), both nodes carry identical system prompts — keep them in sync.

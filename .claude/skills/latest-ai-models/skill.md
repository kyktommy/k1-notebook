# Skill: Latest AI Models

Fetch and update the latest AI model names and API IDs from major providers, outputting them as a JSON array.

## Trigger

Use this skill when the user asks to:
- Fetch, update, or refresh the latest AI model list
- Search for AI model API IDs from providers
- Update `ai-models.json` with current model IDs
- Add a new AI provider to the model list

## Instructions

When this skill is invoked:

1. **Search for the latest models** from each provider using WebSearch and WebFetch in parallel:
   - **Anthropic Claude**: fetch `https://platform.claude.com/docs/en/about-claude/models/overview`
   - **OpenAI**: search `latest OpenAI model API IDs site:platform.openai.com`
   - **Google Gemini**: fetch `https://ai.google.dev/gemini-api/docs/models`
   - **xAI Grok**: fetch `https://docs.x.ai/developers/models`
   - **Mistral AI**: fetch `https://docs.mistral.ai/getting-started/models`
   - **Meta Llama**: search `Meta Llama latest model API IDs Together AI`
   - **Z.ai**: fetch `https://docs.z.ai/guides/overview/quick-start` and `https://mastra.ai/models/providers/zai`

2. **Extract exact API model ID strings** — the literal strings passed to the `model` parameter in API calls (e.g., `claude-opus-4-6`, `gpt-5.2`, `glm-5`).

3. **Output a JSON array** of objects with this shape:
```json
[
  {
    "key": "short-slug",
    "name": "Provider Name",
    "models": [
      { "name": "Human-readable model name", "id": "api-model-id-string" }
    ]
  }
]
```

4. **Write the result** to `ai-models.json` in the current project root (using the Write tool).

5. Focus on **current/flagship models** only — skip deprecated or legacy models unless the user explicitly asks for them.

6. **Self-update this skill** — After writing `ai-models.json`, update `.claude/skills/latest-ai-models/skill.md` in the project root. Keep the provider list in Step 1 in sync with what's in `ai-models.json`.

## Output Format Rules

- `key`: Short lowercase slug for the provider (e.g., `anthropic`, `openai`, `google`, `xai`, `mistral`, `meta`, `zai`)
- `name`: Display name of the provider (e.g., `"OpenAI"`, `"Z.ai"`)
- `models[].name`: Descriptive model name (e.g., `"GPT-5.2"`, `"Claude Opus 4.6"`)
- `models[].id`: Exact string used in API calls (e.g., `gpt-5.2`, not `openai/gpt-5.2`)
- Sort models within each provider: most capable first
- Run all provider fetches in parallel for speed

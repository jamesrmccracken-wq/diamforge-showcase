# Diam Forge Showcase Security Policy

Do not publish:

- autonomous runtime source
- `.forge` state
- model provider configs
- API keys
- terminal execution internals
- browser automation internals
- local workspace diagnostics
- patch application logic

Before publishing, run:

```powershell
rg -n --hidden -S "OPENAI_API_KEY|ANTHROPIC_API_KEY|GEMINI_API_KEY|TOKEN|SECRET|PASSWORD|PRIVATE_KEY|sk-|ghp_|github_pat_" .
rg -n --hidden -S "\.forge|terminal|patch_apply|autonomous|model_router|browser_automation" .
```

Expected hits should be documentation-only.


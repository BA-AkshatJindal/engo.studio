# ENGO.STUDIO AI organization catalog

This folder stores plain Markdown role templates, department blueprints, and workflow playbooks copied from `joyozhang333-lgtm/awesome-ai-organization` (CC0-1.0), forked at https://github.com/BA-AkshatJindal/awesome-ai-organization.

## Folder layout

- `roles/` holds 7 role definitions (`ai-code-reviewer`, `ai-content-writer`, `ai-customer-support`, `ai-data-analyst`, `ai-project-manager`, `ai-security-auditor`, `ai-social-media-manager`).
- `departments/` holds 5 department blueprints (`engineering`, `product`, `marketing`, `customer-support`, `operations`).
- `workflows/` holds 5 workflows (`software-development-workflow`, `code-review-workflow`, `content-creation-pipeline`, `social-media-workflow`, `incident-response-workflow`).
- `catalog.json` maps every role, department, and workflow to matching ArtCraft tool ids from `craft-tools/catalog.json`.
- `governance.json` records the workspace sandbox, allowlist, human approval, secret-handling, and audit-log rules applied by ENGO.STUDIO.
- `LICENSE` preserves the CC0-1.0 license from the upstream template repo.

## Server endpoints

ENGO.STUDIO (`engo-server`) reads `catalog.json` and `governance.json` to expose:
- `GET /api/org/roles`
- `GET /api/org/departments`
- `GET /api/org/workflows`
- `GET /api/org/governance`

Roles call installed ArtCraft tools through `POST /api/craft/gateway` (`list_apps`, `find_tools`, `describe_tool`, `call_tool`).

## Reference repository index

These external repositories are kept as GitHub links only (no heavy Python or Node runtimes installed inside ENGO.STUDIO):

- Curated lists: `NoetixAI/awesome-org-agi`, `chen103226/awesome-one-person-company`, `c-k-x/awesome-ai-for-teams`, `Neeeophytee/awesome-ai-workflows`, `Yigtwxx/awesome-claude-multi-agent`, `e2b-dev/awesome-ai-agents`, `slavakurilyak/awesome-ai-agents`.
- Role and skill libraries: `msitarzewski/agency-agents`, `VoltAgent/awesome-claude-code-subagents`, `mergisi/awesome-openclaw-agents`, `heilcheng/awesome-agent-skills`, `skillcreatorai/Awesome-Agent-Skills`, `VoltAgent/awesome-openclaw-skills`, `Sudhakaran88/solopreneur-skills`, `Solo-Entrepreneur/solopreneur`.
- Multi-agent frameworks: `paperclipai/paperclip`, `1mancompany/OneManCompany`, `CoordClaw/CoordClaw`, `NAME0x0/OpenEchelon`, `23blocks-OS/ai-maestro`, `FoundationAgents/MetaGPT`, `OpenBMB/ChatDev`, `crewAIInc/crewAI`.
- Governance lists: `systempromptio/awesome-ai-agent-governance`, `jitu028/awesome-agentic-ai-governance`, `agentrust-io/awesome-ai-governance`, `Myr-Aya/awesome-ai-governance`.

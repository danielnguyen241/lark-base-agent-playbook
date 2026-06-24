# Lark Base Agent Playbook / Huong dan Agent quan ly Lark Base

Playbook public cho team setup Lark CLI, connect vao Lark Base cong ty, va lam viec voi AI agent de tao/update task dung chuan.

Public playbook for setting up Lark CLI, connecting to the company Lark Base, and working with an AI agent to create/update task records safely.

> Security note / Luu y bao mat: repo nay co the chua base/table IDs theo quy trinh cong ty. Khong commit app secret, OAuth token, keychain token, `.env`, QR auth screenshots, exported private data, hoac password.

## Quick Start / Bat dau nhanh

1. Install Lark CLI:

```bash
npx @larksuite/cli@latest install
lark-cli doctor
```

2. Configure the company Lark workspace:

```bash
lark-cli config init --new
```

3. Authorize permissions:

```bash
lark-cli auth login --scope "auth:user.id:read task:task:write base:field:read base:record:read base:record:create base:record:update base:record:delete base:table:read base:view:read base:workflow:read contact:user:search base:table:create base:field:create base:field:update base:view:write_only offline_access"
```

4. Verify:

```bash
lark-cli doctor
lark-cli auth status --verify
```

5. Give your AI agent the target Base URL and the prompt in [`prompts/lark-base-agent-prompt.md`](prompts/lark-base-agent-prompt.md).

## Repo Map / Cau truc repo

- [`docs/01-install-lark-cli.md`](docs/01-install-lark-cli.md): install Node, npm, Lark CLI.
- [`docs/02-authorize-lark-permissions.md`](docs/02-authorize-lark-permissions.md): authorize full Lark scopes.
- [`docs/03-connect-company-lark-base.md`](docs/03-connect-company-lark-base.md): read tables, fields, views, records.
- [`docs/04-agent-task-workflow.md`](docs/04-agent-task-workflow.md): task creation/update workflow.
- [`docs/05-company-larkbase-context.md`](docs/05-company-larkbase-context.md): current company base/table/person mapping.
- [`docs/06-larkbase-training.md`](docs/06-larkbase-training.md): detailed training on how to understand columns, tables, and implementation logic before creating tasks.
- [`docs/07-git-cli-workflow.md`](docs/07-git-cli-workflow.md): commit/push/PR workflow using Git CLI.
- [`docs/08-troubleshooting.md`](docs/08-troubleshooting.md): common Lark and GitHub issues.
- [`templates/`](templates): reusable templates for other workspaces.
- [`examples/`](examples): example table workflows.

## Operating Rule / Nguyen tac van hanh

When the user says "task", it usually means a **Lark Base record**, not a native Lark Task.

Khi user noi "task", mac dinh hieu la **record trong Lark Base**, khong phai Lark Task native.

Before creating a task record, always confirm:

- target table / bang can ghi
- task title / ten task
- PIC or assignee / nguoi phu trach
- deadline
- type/category
- website/client if the table uses it
- status, defaulting to `Pending` or `Pending...`, never `Backlog`

After creating a record, always generate the official record link:

```bash
lark-cli base +record-share-link-create \
  --base-token <base_token> \
  --table-id <table_id> \
  --record-ids <record_id> \
  --as user
```

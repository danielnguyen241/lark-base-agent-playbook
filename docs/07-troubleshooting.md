# 07. Troubleshooting / Xu ly loi thuong gap

## `command not found: lark-cli`

Run:

```bash
npx @larksuite/cli@latest install
```

Restart terminal. Then:

```bash
lark-cli help
```

## User identity missing / Chua login user

```bash
lark-cli auth status --verify
lark-cli auth login
```

If only bot identity is ready, user-only operations may fail.

## Missing scope / Thieu quyen

Run the full scope command:

```bash
lark-cli auth login --scope "auth:user.id:read task:task:write base:field:read base:record:read base:record:create base:record:update base:record:delete base:table:read base:view:read base:workflow:read contact:user:search base:table:create base:field:create base:field:update base:view:write_only offline_access"
```

Then:

```bash
lark-cli auth status --verify
```

## Wrong table ID / Sai table id

If CLI says `not_found`, list tables:

```bash
lark-cli base +table-list --base-token <base_token> --as user
```

Use the exact table ID returned.

## Wrong field or option / Sai field hoac option

Run:

```bash
lark-cli base +field-list --base-token <base_token> --table-id <table_id> --as user
```

Use exact field names and select options. Some options have trailing spaces.

## Record link says page not found / Link record bi page not found

Do not construct links manually. Generate official share links:

```bash
lark-cli base +record-share-link-create \
  --base-token <base_token> \
  --table-id <table_id> \
  --record-ids <record_id> \
  --as user
```

## Deadline day mismatch / Sai ngay trong tuan

Before creating many scheduled records:

```bash
date
```

For task planning, write exact dates:

```text
Wednesday 2026-06-24
Friday 2026-06-26
Tuesday 2026-06-30
```

Avoid relative dates when the team is reviewing in Lark UI.

## Git push denied / Khong push duoc

Check GitHub auth:

```bash
gh auth status
```

If needed:

```bash
gh auth login
```


# 04. Agent Task Workflow / Quy trinh tao task bang agent

## Core Rule / Nguyen tac chinh

In this workflow, "task" means a Lark Base record.

Trong workflow nay, "task" = record trong Lark Base.

## Required Before Create / Bat buoc truoc khi tao

The agent must have:

- target table
- task title
- PIC/assignee
- deadline
- type/category
- website/client if the table uses it
- status
- notes/goal/ref when needed

If missing, ask the user. Do not create incomplete tasks.

Neu thieu thong tin quan trong, phai hoi. Khong tao task thieu PIC/deadline/type/table.

## Default Status / Status mac dinh

- `Team OKR Task-list`: `Pending`
- `Social Media Plan`: `Pending...`
- `Email Marketing`: `Pending...`

Never default to `Backlog`.

## Preview Before Create / Preview truoc khi tao

Use this format:

```text
Table:
Task:
Website:
PIC:
Type:
Status:
Deadline:
Publish/Send Date:
Notes/Goal:
```

Wait for explicit approval: `ok`, `tạo đi`, `approve`, `yes`.

## Create Record / Tao record

```bash
lark-cli base +record-batch-create \
  --base-token <base_token> \
  --table-id <table_id> \
  --json '{"fields":["Tasks","Website","Status"],"rows":[["Task title","hiagency.au","Pending..."]]}' \
  --as user
```

## Update Record / Update record

```bash
lark-cli base +record-upsert \
  --base-token <base_token> \
  --table-id <table_id> \
  --record-id <record_id> \
  --json '{"Status":"Done"}' \
  --as user
```

## Generate Record Link / Tao link record dung

Do not build links manually from `record_id`.

Khong tu ghep link bang raw `record_id`.

```bash
lark-cli base +record-share-link-create \
  --base-token <base_token> \
  --table-id <table_id> \
  --record-ids <record_id> \
  --as user
```

Return the generated `https://.../record/...` link.


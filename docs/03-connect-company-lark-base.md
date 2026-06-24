# 03. Connect Company Lark Base / Ket noi Lark Base cong ty

## Base URL Parts / Cach doc URL

Example:

```text
https://xxx.larksuite.com/base/<base_token>?table=<table_id>&view=<view_id>
```

Extract:

```text
base_token = token after /base/
table_id = value after table=
view_id = value after view=
```

## Company Base / Base cong ty hien tai

```text
Base token: N7AEbUbTCaEXPnsovsFjGOeMp9b
```

Main tables:

```text
Team OKR Task-list: tbl1W0UboNUPxfWg
Social Media Plan: tblWQNyJnSIJKUD9
Email Marketing: tblmfkw6fRoTKVCU
```

## Discovery Commands / Lenh doc cau truc

List tables:

```bash
lark-cli base +table-list --base-token N7AEbUbTCaEXPnsovsFjGOeMp9b --as user
```

List fields:

```bash
lark-cli base +field-list \
  --base-token N7AEbUbTCaEXPnsovsFjGOeMp9b \
  --table-id tblWQNyJnSIJKUD9 \
  --as user
```

List records:

```bash
lark-cli base +record-list \
  --base-token N7AEbUbTCaEXPnsovsFjGOeMp9b \
  --table-id tblWQNyJnSIJKUD9 \
  --format json \
  --limit 200 \
  --as user
```

Search a person:

```bash
lark-cli contact +search-user --query "Lan Anh" --as user
```

## Reading Rule / Nguyen tac doc truoc khi ghi

Before creating/updating any task, the agent must read:

- table list
- field list
- select options
- user fields
- sample records
- existing naming and status patterns

Agent khong duoc doan field name, option, user id, hoac table id.


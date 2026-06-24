# 02. Authorize Lark Permissions / Cap quyen Lark

## Goal / Muc tieu

Grant enough user permissions so the agent can read Base structure, read records, create/update/delete records when approved, search users, and generate record links.

Cap du quyen de agent doc cau truc Base, doc record, tao/update/delete record khi duoc approve, search user, va tao link record.

## Full Scope Command / Lenh cap full scope

```bash
lark-cli auth login --scope "auth:user.id:read task:task:write base:field:read base:record:read base:record:create base:record:update base:record:delete base:table:read base:view:read base:workflow:read contact:user:search base:table:create base:field:create base:field:update base:view:write_only offline_access"
```

Approve the QR/link in Lark.

## Split Scope Fallback / Neu full scope fail

If Lark rejects the full command, authorize in smaller batches:

```bash
lark-cli auth login --scope "base:table:read base:view:read base:field:read base:record:read"
lark-cli auth login --scope "base:record:create base:record:update base:record:delete"
lark-cli auth login --scope "base:table:create base:field:create base:field:update base:view:write_only"
lark-cli auth login --scope "contact:user:search task:task:write auth:user.id:read offline_access"
```

## Verify / Kiem tra quyen

```bash
lark-cli auth status --verify
lark-cli doctor
```

Expected:

- `identity` is `user`.
- user identity is `ready` or can refresh automatically.
- scope includes `base:record:create`, `base:record:read`, `base:record:update`, `base:field:read`, `base:table:read`, `contact:user:search`.

## Do Not Commit / Khong commit

Never commit:

- app secret
- OAuth access/refresh token
- QR auth screenshots
- `.env`
- keychain exports
- private CSV exports


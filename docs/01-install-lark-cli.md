# 01. Install Lark CLI / Cai dat Lark CLI

## Goal / Muc tieu

Setup Lark CLI tren may cua team member de AI agent co the thao tac Lark Base qua terminal.

Set up Lark CLI on a team member's machine so an AI agent can operate Lark Base through terminal commands.

## Prerequisites / Can co truoc

- macOS, Windows, or Linux.
- Node.js 18+ and npm.
- Access to the company Lark workspace.
- Permission to create/configure a Lark app during `config init`.

Check Node:

```bash
node -v
npm -v
```

If Node is missing, install from:

```text
https://nodejs.org/
```

## Install / Cai dat

```bash
npx @larksuite/cli@latest install
```

Restart your terminal after install if `lark-cli` is not found.

Neu terminal bao `command not found`, restart terminal hoac kiem tra PATH.

## Verify / Kiem tra

```bash
lark-cli help
lark-cli doctor
```

Expected result:

- CLI version passes.
- Config may be missing before `config init`; that is normal.
- Network endpoints should be reachable.

## Configure Workspace / Cau hinh workspace

Run:

```bash
lark-cli config init --new
```

Scan the QR code or open the generated URL. Choose the target company Lark workspace.

Quet QR hoac mo link duoc sinh ra. Chon dung Lark workspace cua cong ty.

Then verify:

```bash
lark-cli doctor
lark-cli auth status
```

If bot identity is ready but user identity is missing, continue to permission authorization in the next doc.


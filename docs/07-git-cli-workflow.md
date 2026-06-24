# 06. Git CLI Workflow / Quy trinh commit bang Git CLI

## Goal / Muc tieu

Help team members update this playbook using Git CLI.

Giup team update repo nay bang Git CLI.

## First Clone / Clone lan dau

```bash
git clone https://github.com/danielnguyen241/lark-base-agent-playbook.git
cd lark-base-agent-playbook
```

## Create Branch / Tao branch

```bash
git checkout -b docs/update-lark-workflow
```

Use short branch names:

```text
docs/update-lark-workflow
docs/add-email-marketing-example
fix/lark-auth-troubleshooting
```

## Check Changes / Kiem tra thay doi

```bash
git status
git diff
```

## Secret Check / Kiem tra secret truoc commit

```bash
rg "appSecret|refresh_token|access_token|gho_|lark.*secret|\\.env" .
```

If this returns a real secret, remove it before commit.

## Commit / Commit thay doi

```bash
git add README.md docs/ prompts/ templates/ examples/
git status
git commit -m "docs: update Lark Base workflow"
```

Commit message format:

```text
docs: add email marketing workflow
docs: update company table mapping
fix: correct Lark auth troubleshooting
```

## Push / Day len GitHub

```bash
git push -u origin docs/update-lark-workflow
```

## Create PR / Tao pull request

```bash
gh pr create \
  --title "docs: update Lark Base workflow" \
  --body "Adds or updates the Lark Base agent workflow documentation."
```

## Review and Merge / Review va merge

Before merging:

- Read the rendered Markdown on GitHub.
- Confirm no secrets were committed.
- Confirm examples still use correct table IDs.
- Ask the team lead to approve if the change affects operating rules.


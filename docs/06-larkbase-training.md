# 06. Lark Base Training / Training hieu cach trien khai Lark Base

## Goal / Muc tieu

This training teaches a team member or AI agent how to understand the Lark Base before creating records.

Tai lieu nay giup team/agent doc va hieu Lark Base truoc khi tao task, tranh tao sai bang, sai cot, sai deadline, sai PIC.

## Mental Model / Cach hieu Lark Base

Think of the company Lark Base as the operating system for task execution.

Hieu don gian:

- A **Base** is the whole task management system.
- A **Table** is a workflow area, for example social media, email marketing, or general SEO tasks.
- A **Field/Column** is the meaning of each cell.
- A **Record/Row** is one task.
- A **View** is just a filtered/sorted way to look at the same records.

Do not create a record until you understand which table owns the work.

Khong tao record neu chua biet task nay thuoc bang nao.

## Step 1: Identify the Work Type / Xac dinh loai cong viec

Use this routing:

| User asks for | Correct table | Reason |
|---|---|---|
| SEO task, backlink, tech fix, website admin, index submit | `Team OKR Task-list` | General execution task |
| Social post, carousel, short video, content calendar | `Social Media Plan` | Social content production |
| Email template, email sequence, email design, campaign plan | `Email Marketing` | Email marketing workflow |

Examples:

- "tao task update menu Jaesthetic" -> Team OKR.
- "tao 5 bai social cho Hiengency" -> Social Media Plan.
- "tao email follow-up template cho LegalFinda" -> Email Marketing.

## Step 2: Read the Base Before Writing / Doc Base truoc khi ghi

Always run discovery commands:

```bash
lark-cli base +table-list --base-token N7AEbUbTCaEXPnsovsFjGOeMp9b --as user
```

Then field list for the target table:

```bash
lark-cli base +field-list \
  --base-token N7AEbUbTCaEXPnsovsFjGOeMp9b \
  --table-id <table_id> \
  --as user
```

Then read existing records:

```bash
lark-cli base +record-list \
  --base-token N7AEbUbTCaEXPnsovsFjGOeMp9b \
  --table-id <table_id> \
  --format json \
  --limit 200 \
  --as user
```

What to learn from this:

- exact field names
- select options
- date field names
- user field names
- status pattern
- naming pattern
- where briefs are stored
- whether URL fields are blank or used

## Step 3: Understand Each Main Table / Hieu tung bang chinh

### Team OKR Task-list

Use this for general tasks.

Dung cho task SEO/dev/admin/backlink/internal.

Important columns:

| Column | Meaning | How to use |
|---|---|---|
| `Tasks` | Task title | Short and action-based |
| `Website` | Client/project | Use exact select option from field list |
| `P.I.C` | Person responsible | Use Lark open_id array |
| `Deadline` | Due date | Use exact date, not relative text |
| `Type` | Work category | Use `Onpage SEO`, `Backlink`, `Email`, `Other`, etc. |
| `Status` | Progress | Default `Pending` |
| `URL Report` | Output/report URL | Leave blank until there is a real link |
| `Note` | Instructions | Put detailed brief here |

Good record:

```text
Tasks: Upload product course: Jaesthetic Mastery Immersion
Website: #4 jaesthetic.com.au 
P.I.C: Tung Vu
Deadline: 2026-06-23
Type: Other
Status: Pending
URL Report: blank
Note: Upload course as product. Fill product link after done.
```

Common mistakes:

- Putting email campaign tasks here when they belong in Email Marketing.
- Putting social content planning here when it belongs in Social Media Plan.
- Using `Backlog` by default.
- Creating without deadline or PIC.
- Manually building record links.

### Social Media Plan

Use this for content planning and asset production.

Dung cho social post, carousel, short video, schedule content.

Important columns:

| Column | Meaning | How to use |
|---|---|---|
| `Tasks` | Content/task title | Include format and hook |
| `Website` | Brand/client | Use clean domain |
| `Type` | Asset type | `Short videos`, `Carousel`, `Single Photo` |
| `Channel` | Publishing channels | Multi-select: Facebook, LinkedIn, Instagram, etc. |
| `P.I.C Design` | Designer/content maker | Person who creates the asset |
| `Main P.I.C` | Client/work owner | Person owning the brand/project |
| `Deadline design` | Asset due date | When designer should finish |
| `Publish Date` | Planned publish date | When post should go live |
| `Status` | Progress | Default `Pending...` |
| `Ref` | Reference/brief | Use for text brief or reference URL |
| URL published fields | Final published links | Fill only after publishing |

Planning rules:

- Do not overload new designers.
- Short videos take more effort than single posts.
- Practical rhythm: one short video per project every two working days.
- Avoid weekend deadlines unless explicitly requested.
- Keep `Deadline design` before or equal to `Publish Date`.

Good record:

```text
Tasks: Short video - Claude is not your SEO expert. It is your SEO assistant.
Website: hiagency.au
Type: Short videos
Channel: Tiktok, Instagram, Youtube, LinkedIn, Facebook
P.I.C Design: Truong Thao
Main P.I.C: Dat
Deadline design: 2026-06-26
Publish Date: 2026-06-28
Status: Pending...
Ref: Script, hook, CTA, references.
```

Common mistakes:

- Assigning many short videos on the same day.
- Putting long brief into URL fields.
- Forgetting `Main P.I.C`.
- Using `Pending` instead of `Pending...`.

### Email Marketing

Use this for email sequences, templates, and email design tasks.

Dung cho email sequence, email template, email design, campaign follow-up.

Important columns:

| Column | Meaning | How to use |
|---|---|---|
| `Tasks` | Email title/task name | Use sequence number and subject/angle |
| `Goal` | Detailed brief | Put what the email should say/design |
| `Deadline` | Due date for template/design | Use exact date |
| `Send time` | Planned send/design timing | Text such as `Friday 10:00 AM` |
| `Main P.I.C` | Responsible person | Use Lark open_id array |
| `Website` | Brand/client | Use clean domain |
| `Segment` | Audience segment | Example: `Lawyer` |
| `Channel` | Channel | Use `Email Marketing` |
| `Status` | Progress | Default `Pending...` |
| `URL Report` | Output doc/design URL | Leave blank until there is a real link |

Good record:

```text
Tasks: Email 2 - Is your firm open to more client enquiries?
Website: legalfinda.com.au
Segment: Lawyer
Channel: Email Marketing
Main P.I.C: Lan Anh
Deadline: 2026-06-26
Send time: Friday 10:00 AM
Status: Pending...
Goal: Create email copy and design direction for the next LegalFinda law firm outreach email.
```

Common mistakes:

- Creating email tasks in Team OKR.
- Calling the date field `Send Date` when the current table uses `Deadline`.
- Leaving `Goal` empty.
- Forgetting that this table uses `Pending...`.

## Step 4: Person Mapping / Mapping nguoi lam

When assigning, use `open_id`, not a name string.

Dung open_id, khong ghi ten text vao field user.

Format:

```json
[{"id":"ou_xxx"}]
```

If a person is new:

```bash
lark-cli contact +search-user --query "Person Name" --as user
```

If multiple results appear, ask the user which one.

## Step 5: Date Logic / Logic deadline

Always convert relative dates to exact dates.

Luon doi "hom nay", "mai", "thu 6" thanh ngay cu the.

Example:

```text
Today: Wednesday 2026-06-24
Tomorrow: Thursday 2026-06-25
Friday this week: 2026-06-26
```

For production planning:

- Short video: give more buffer.
- New intern/designer: avoid stacking multiple heavy tasks in one day.
- Avoid Saturday/Sunday unless user asks.
- If user says "every 2 days", treat it as working-day spacing if they say avoid weekends.

## Step 6: Preview and Approval / Preview va approve

Before writing, preview:

```text
Table:
Task:
Website:
PIC:
Type/Segment:
Status:
Deadline:
Publish Date / Send time:
Goal/Note/Ref:
```

Only create after explicit approval.

## Step 7: After Create / Sau khi tao

Generate share link:

```bash
lark-cli base +record-share-link-create \
  --base-token N7AEbUbTCaEXPnsovsFjGOeMp9b \
  --table-id <table_id> \
  --record-ids <record_id> \
  --as user
```

Return:

```text
Created in table:
Task:
Link:
```

## Final Checklist / Checklist cuoi

Before creating:

- Did I choose the correct table?
- Did I read the latest field list?
- Did I use exact select options?
- Did I assign a real open_id?
- Did I set a real date?
- Did I use the correct status for the table?
- Did I put the brief in the correct text field?
- Did the user approve?

After creating:

- Did I generate the official record share link?
- Did I mention the table name in the final response?
- Did I avoid manually constructing a record URL?


# 05. Company Lark Base Context / Context Lark Base cong ty

> Public repo note: this file intentionally contains company base/table/person mapping for team convenience. Do not add secrets or OAuth tokens here.

## Base / Base chinh

```text
Base token: N7AEbUbTCaEXPnsovsFjGOeMp9b
```

## Tables / Cac bang chinh

| Table | Table ID | Use |
|---|---|---|
| Team OKR Task-list | `tbl1W0UboNUPxfWg` | General SEO/internal/project tasks |
| Social Media Plan | `tblWQNyJnSIJKUD9` | Social content planning and design tasks |
| Email Marketing | `tblmfkw6fRoTKVCU` | Email sequence/template/design tasks |

## People / Nhan su

| Person | Common use | Lark open_id |
|---|---|---|
| Dat / Hiagency | hiagency.au, owner | `ou_715f031c849225c02c7badf0bec8b164` |
| Phuoc / Kristen Nguyen | everydayclean.com.au | `ou_ed70c7246610eb79bd3285fde227335d` |
| Tung Vu | jaesthetic.com.au | `ou_0d399d56cea78eefb6b58c935f5d8084` |
| Jayden Lam | hairfolli.com | `ou_fce92f0c6c5907bcf39c94dd8bc84133` |
| Nhut Huy | caterking.com.au | `ou_888578bc249fd5d81b713d710abf4c5c` |
| Truong Thao | social design across workspaces | `ou_a04d0be6a1f8515f95bf6e16192bc4e5` |
| Lan Anh | email marketing templates | `ou_5ae231cad88234a25a2ca1578d89cdde` |

## Website Mapping / Mapping website

Team OKR uses options such as:

```text
#2 hiagency.au
#3 hairfolli.com
#4 jaesthetic.com.au 
#5 caterking.com.au
#6 everydayclean.com.au 
#1 legalfinda.com.au 
www.sydneygrannyflat.com.au
biabnails.au
Other
```

Social Media Plan and Email Marketing usually use clean domains:

```text
hiagency.au
hairfolli.com
jaesthetic.com.au
caterking.com.au
everydayclean.com.au
legalfinda.com.au
```

Use the exact option returned by `field-list`, including trailing spaces.

## Table-Specific Defaults / Default theo bang

### Team OKR Task-list

- Required: `Tasks`, `Website`, `P.I.C`, `Deadline`, `Type`, `Status`.
- Default status: `Pending`.
- Common types: `Onpage SEO`, `Social Media`, `Backlink`, `Offpage SEO`, `Email`, `Other`.
- Use `URL Report` only for real report links.
- Use `Note` for instructions.
- Ignore accidental/rubbish select options if they appear, such as date-looking options or person names inside `Website`/`Type`. Use the intended options above.

### Social Media Plan

- Required: `Tasks`, `Website`, `Type`, `Channel`, `P.I.C Design`, `Main P.I.C`, `Status`, `Deadline design`, `Publish Date`.
- Default status: `Pending...`.
- Types: `Short videos`, `Carousel`, `Single Photo`.
- Use `Ref` for brief/reference text when it is plain text.
- Do not put long briefs into URL fields.
- `P.I.C Design` is the person making the asset. `Main P.I.C` is the owner/client lead.

### Email Marketing

- Required: `Tasks`, `Goal`, `Deadline`, `Send time`, `Main P.I.C`, `Website`, `Channel`, `Status`.
- Default status: `Pending...`.
- Channel: `Email Marketing`.
- Segment can be used when available, for example `Lawyer`.
- `Goal` is the brief. `URL Report` stays blank until there is a real doc/design/report link.

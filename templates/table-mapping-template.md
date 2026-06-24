# Table Mapping Template / Template mapping bang

## Table

```text
Name:
ID:
Purpose:
Default status:
```

## Fields

| Field | Type | Required | Options / Format | Notes |
|---|---|---|---|---|
| Tasks | text | yes | plain text | Task title |
| Website | select | depends |  | Client grouping |
| Status | select | yes |  | Default should not be Backlog |

## Example Create Payload

```json
{
  "fields": ["Tasks", "Website", "Status"],
  "rows": [
    ["Example task", "example.com", "Pending"]
  ]
}
```


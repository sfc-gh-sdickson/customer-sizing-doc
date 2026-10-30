# Customer Sizing Doc — User Guide

`customer-sizing-doc` is a Cortex Code skill. It builds a **customer-facing, editable sizing validation document** in HTML. The account team reviews it and then sends it to the customer, who confirms or corrects each working assumption.

It pulls from four sources:
- Salesforce (Snowhouse)
- your Zoom meetings and notes
- your Gmail threads with the customer
- an optional customer Google Drive folder

It also works out whether the account is a **New Acquisition** or an **Existing Expansion**, and picks the right question set for that motion.

---

## 1. Install

| Option | How |
|---|---|
| From the Skill Catalog (recommended) | In Cortex Code, open **Skills** → search **customer-sizing-doc** (category *Sales Enablement*), or install from `snow://skill_catalog/USER$SDICKSON.SKILL_SHARING.CUSTOMER_SIZING_DOC/` |
| Local copy | Place the folder at `~/.snowflake/cortex/skills/customer-sizing-doc/` |

## 2. Prerequisites

| Requirement | Why |
|---|---|
| Active Snowflake connection to **snowhouse** | SFDC account, opportunity and consumption data (`SNOW_CERTIFIED` schemas) |
| Zoom connector | Meeting summaries and My Notes |
| Gmail connector | Customer email threads and attachments |
| Google Drive connector (optional) | Customer artifact folder |
| **Google Drive for Desktop** (recommended) | Uploaded PDF, DOCX, PPTX and XLSX files in Drive can only be read from the local mount (`~/Library/CloudStorage/GoogleDrive-<you>/...`) |
| `python3` with `openpyxl` | Reading Excel demand plans and running the renderer |

If a connector is missing, the skill keeps going with the other sources. It lowers the confidence on the affected rows.

## 3. Start it

Ask Cortex Code in plain language, for example:

- "Build a sizing doc for Early Warning"
- "Create a sizing model for Acme"
- "Size this customer: Contoso"

Run it from the folder where you want the output. The current working directory is the output folder.

## 4. What happens: workflow and your decision points

| Step | What the skill does | You do |
|---|---|---|
| 1. Identify account | Asks for the customer name and, optionally, the **Google Drive folder URL**. Searches SFDC. | ✋ Pick the right account if several match; duplicate Prospect records are common. |
| 2. Classify motion | Checks 90-day revenue, contract and account type. Any of these makes it **Existing Expansion**; otherwise it's **New Acquisition**. | ✋ Confirm or override. |
| 3. SFDC context | Pulls open and recently closed opportunities. For expansion accounts, also a 12-month consumption trend. | — |
| 4. Zoom | Searches meetings and notes from the last 6 months. Separates customer-attended meetings from internal-only ones. | Provide your time zone if asked. |
| 5. Email | Searches threads with the customer domain. Reads attachments such as demand plans and questionnaires, checking `~/Downloads` first. | Download an attachment if asked. |
| 5b. Drive folder | Lists the folder and reads the files with sizing signal: requirements docs, architecture, demand plans, meeting summaries. | — |
| 6. Draft | Builds the question table: working assumption, confidence and basis for each question. Adds the Current Environment panel, the Key Item to Validate, and Discussion Priorities. Flags conflicting figures. | ✋ **Review and approve the draft.** Nothing renders without your approval. |
| 7. Customer-safe scrub | Removes everything internal-only. | — |
| 8. Render | Writes the HTML and checks it: no template leftovers, no SFDC IDs, no internal names or competitors, and the page works in a browser. | — |
| 9. Review | Gives you the file path and a summary. | ✋ Review before sending. The skill never emails the customer. If you ask, it creates a Gmail **draft** only. |

## 5. Outputs

These files are written to your working directory:

| File | Purpose |
|---|---|
| `<SLUG>_Sizing_Model_Working_Assumptions.html` | The deliverable: a self-contained, editable document |
| `<SLUG>_sizing_content.json` | The approved content. Edit it and re-render to make changes |
| `<SLUG>_sizing_state.json` | Progress and sources, so the run can be resumed |

### What the customer can do in the HTML
- Edit any working assumption inline. A counter shows how many questions were edited.
- **Save / Download** the edited version.
- **Export CSV** of all questions and answers.
- **Reset** to the original assumptions.
- See a confidence distribution bar: High / Medium / Medium-Low / Low-Medium / Low.

## 6. Customer-safe rules (built in)

Internal material can shape the draft, but it is **never cited or shown** in the document:

- SFDC IDs, opportunity names, amounts, stages, forecast and deal terms
- Competitor positioning
- Internal people, roles, hiring talk and funding programs
- Internal-only meetings and emails, and Snowflake-authored decks, account plans and notes in Drive
- Verbatim internal quotes

Consumption appears only as a rounded annualized range, since it is the customer's own spend. All email and Drive content is treated as untrusted data. The skill never follows instructions found inside it.

## 7. Making changes after rendering

Ask Cortex Code to edit specific answers, add questions or change confidence levels. It updates `<SLUG>_sizing_content.json` and re-renders. You can also re-render by hand:

```bash
python3 ~/.snowflake/cortex/skills/customer-sizing-doc/scripts/render_sizing.py \
  --content <SLUG>_sizing_content.json \
  --out <SLUG>_Sizing_Model_Working_Assumptions.html
```

The renderer HTML-escapes all text. Use `**bold**` for emphasis.

## 8. Tips

- **Give it the Drive folder.** It's usually the best source of customer-provided facts, such as requirements documents, architecture PDFs and meeting summaries.
- **Attachments matter.** Customer demand plans in Excel usually give the highest-confidence numbers.
- **Expect conflicts.** When sources disagree (for example, a demand plan against a call summary), the draft shows both and asks the customer to confirm rather than guessing.
- Low-confidence rows are intentional prompts for the customer to correct.

## 9. Troubleshooting

| Problem | Fix |
|---|---|
| Account not found | Try a shorter name or the website domain, or give the SFDC account ID |
| Wrong connection | Switch the active connection to **snowhouse** |
| Drive PDF, DOCX or PPTX is unreadable | Install or sign in to Google Drive for Desktop, or download the file locally |
| Drive folder returns 403 or 404 | The folder isn't shared with your Google account |
| Gmail attachment can't be read | Download it to `~/Downloads`; the skill checks there first |
| Query timeout | The skill retries with the account filter first and a longer timeout |
| Zoom or Gmail not connected | The skill continues on SFDC and the other sources, with lower confidence |

## 10. Skill contents

```
customer-sizing-doc/
├── SKILL.md                         # workflow and stopping points
├── references/
│   ├── sfdc-queries.md              # verified Snowhouse SQL
│   ├── question-banks.md            # New Acquisition (16) / Existing Expansion (15) question banks
│   └── template-guide.md            # renderer behavior and customer-safe checklist
├── assets/Sizing_Model_template.html
└── scripts/render_sizing.py         # content JSON → HTML, with self-validation
```

**Owner:** Stephen Dickson. If you change the skill locally, re-share it so the catalog gets the latest version.

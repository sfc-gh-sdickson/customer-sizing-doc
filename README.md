<img src="Snowflake_Logo.svg" alt="Snowflake" width="160" align="left"/>
<br clear="left"/>

# Customer Sizing

Two Cortex Code skills that take a Snowflake sizing engagement from discovery through to an internal account plan:

1. **`customer-sizing-doc`** builds a **customer-facing**, editable HTML sizing document from Salesforce (Snowhouse), Zoom, Gmail and an optional Google Drive folder. The customer confirms or corrects each working assumption.
2. **`customer-sizing-plan`** reads the HTML the customer returns. It turns their edits into an **internal** sizing account plan for the account team, covering credit and cost estimates (Years 1–3, Low/Expected/High), the account plan, risks and next steps.

![Architecture](docs/architecture.svg)

## How it flows

| Stage | Skill | Output | Audience |
|---|---|---|---|
| Draft | `customer-sizing-doc` | `<SLUG>_Sizing_Model_Working_Assumptions.html` | Customer |
| Customer review | — | The same HTML, saved with **Save / Download** so it includes the customer's edits | Returned to the account team |
| Estimate & plan | `customer-sizing-plan` | `<SLUG>_Internal_Sizing_Account_Plan.html` | Account team only |

The customer document embeds two JSON blocks: `<slug>-original` (our assumptions) and `<slug>-state` (the customer's edits). `customer-sizing-plan` compares the two, so nothing is retyped by hand.

## Install the skills

Both skills are shared in the **snowhouse** account under the *Sales Enablement* category, so you can find them in Cortex Code's **Skills** panel. You can also install them from:

- `snow://skill_catalog/USER$SDICKSON.SKILL_SHARING.CUSTOMER_SIZING_DOC/`
- `snow://skill_catalog/USER$SDICKSON.SKILL_SHARING.CUSTOMER_SIZING_PLAN/`

Before using them, you need:
- an active **snowhouse** connection
- access to `SNOW_CERTIFIED`
- Zoom and Gmail connectors (optional)
- Google Drive for Desktop (optional, for reading Drive files)

## Quick start

```
Build a customer sizing document for <Customer Name>
...customer edits and returns the HTML...
Build the sizing account plan from <returned file>.html
```

Each skill pauses at key checkpoints (sources, draft review, pricing, estimate approval and final review) before writing anything.

## Repository contents

| Path | Description |
|---|---|
| `customer-sizing-doc_USER_GUIDE.md` | Full user guide for both skills |
| `docs/architecture.svg` | Architecture diagram |
| `Sizing_Model_template.html` | Customer document template |
| `EWS_sizing_content.json`, `EWS_Sizing_Model_Working_Assumptions.html` | Worked example (Early Warning Services) |

## Rules

- The customer document never contains internal SFDC fields, deal targets or competitor information.
- The internal plan has a red "Internal – Do Not Share" banner. Its prices are list-price planning assumptions, not a quote.

**Owner:** Stephen Dickson

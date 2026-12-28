# MailBlue

Bring MailBlue marketing automation, CRM, and email into the conversation. This plugin adds MailBlue domain expertise, guided workflows, intelligent reporting, and safe write operations on top of MailBlue's MCP server, so Claude can analyze your account, plan your marketing, and make changes for you, all in plain conversation.

The full experience runs in Claude Code and Claude Co-Work. See [Compatibility](#compatibility).

---

## Table of Contents

- [What's in the Plugin](#whats-in-the-plugin)
- [Compatibility](#compatibility)
- [What the Plugin Can and Can't Do](#what-the-plugin-can-and-cant-do)
- [Getting started](#getting-started)
- [How It Works](#how-it-works)
- [Examples](#examples)
- [Data Handling & Privacy](#data-handling--privacy)
- [Known Limitations](#known-limitations)
- [Support](#support)

---

## What's in the Plugin

### Skills (used automatically)

Skills activate on their own when Claude detects relevant context. You don't need to invoke them. Just describe what you want.

| Skill | Helps with | What it does |
|-------|------------|--------------|
| **Reporting Analyst** | Performance questions, metrics, reports | Pulls your campaign, automation, and deal records and produces structured analysis grounded in your real data |
| **Campaign Strategist** | Campaign planning, email content, targeting | Plans the campaign from your account data, then generates the email itself: a new AI-drafted campaign from a prompt, edits to copy or tone, copies of past sends, subject and preheader changes |
| **Automation Builder** | Workflow design, triggers, drip sequences | Recommends automation patterns and triggers; can enroll contacts and manage the tags that trigger workflows |
| **Contact Operations** | Segmentation, bulk updates, list/field management | Advises on organization strategy and executes contact, tag, list, and field changes with a preview-and-confirm step |
| **Deals & CRM** | Pipelines, stages, deals, owners, custom objects | Builds and operates your CRM: creates pipelines, stages, and deals, moves deals, reassigns owners, models custom objects, all with preview-and-confirm |
| **Deliverability Advisor** | Spam issues, bounces, authentication | Diagnoses deliverability problems and provides SPF/DKIM/DMARC guidance |

### Commands (you trigger)

Type these directly. They produce read-only reports.

| Command | What it produces |
|---------|-----------------|
| `/mailblue:campaign-report` | Performance report for your recent campaigns |
| `/mailblue:weekly-digest` | Weekly summary across campaigns, automations, contacts, and deals |
| `/mailblue:automation-audit` | Automation health read: entry and completion counts, likely drop-off, stale workflows |
| `/mailblue:audience-health` | Contact database health: status counts, list sizes, engagement, data quality |
| `/mailblue:deal-pipeline-review` | Pipeline structure, deals by stage, top deals by value, likely stuck deals |

---

## Compatibility

This package is built for Claude. The skills follow the open [skills format](https://agentskills.io/). Slash commands run in Claude Code. OAuth links the connection to your account on first use.

---

## What the Plugin Can and Can't Do

### Can read
Contacts, tags, custom fields, campaigns, email activities, automations, lists, deals, pipelines, stages, deal activities, custom objects, and groups.

### Can change (with preview-and-confirm)
- **Contacts and data:** create or update contacts, create and apply tags, list membership, custom fields and values, bulk import contacts.
- **CRM and deals:** create and update deals, deal notes, bulk owner reassignment, create or update pipelines and stages, move deals between stages, create custom objects.
- **Automation membership:** enroll or remove contacts from automations, and manage the tags that trigger them.
- **Campaigns:** generate a new AI-drafted email campaign from a prompt (using your brand kit and content-manager images), rewrite copy or tone on an existing campaign, copy a past campaign as a new draft, rename it, and change the subject line, preheader, or sender. Drafts land in your account ready to review.

Every change follows a **read, preview, confirm, execute, verify** flow, and each one also triggers Claude's own permission prompt, a deliberate second check before anything is written to your live account.

### Can't do
- **Send or schedule campaigns.** The plugin creates and edits the draft. You review and send it in the MailBlue UI.
- **Create automations or edit automation steps.** The plugin designs the flow. You build it in MailBlue's automation builder.
- **Compute aggregate metrics** (win rate, completion rate, average deal value, totals). Reports show the underlying records and counts. Use MailBlue's native reporting for true roll-ups.
- **Verify DNS or inbox placement.** The Deliverability Advisor guides SPF, DKIM, and DMARC but can't read your DNS directly.

---

## Getting started

Add MailBlue, then approve access when asked. The connection uses MailBlue's shared MCP endpoint, so there is no account URL to look up. After that, ask a question, run a report, or ask Claude to set something up.

Slash commands are a Claude Code feature. The skills carry the core expertise everywhere else.

---

## How It Works

The plugin connects Claude to MailBlue through the MCP server. From there:

- **Skills** add MailBlue expertise so Claude uses the right data in the right order, with marketing best practices built in.
- **Commands** run pre-built reporting workflows in Claude Code.

Reading your data is seamless. Anything that **changes** your account is always previewed for your confirmation first and gated by a permission prompt, so nothing is modified without your explicit go-ahead.

---

## Examples

- **Analyze:** "How are my recent campaigns performing?"
- **Report:** `/mailblue:weekly-digest`
- **Plan:** "Build me a 30-day re-engagement plan for contacts who haven't opened in 90 days."
- **Organize contacts:** "Tag everyone who hasn't opened an email in 90 days as `cold`." Claude shows you how many match and warns if it would trigger an automation, then applies it on your confirmation.
- **Build CRM:** "Set up a Partnerships pipeline with stages Outreach, Demo, Negotiation, Closed." Claude previews the pipeline, then creates it on your confirmation and verifies the result.
- **Troubleshoot:** "Why are my emails going to spam?"

---

## Data Handling & Privacy

- **What the plugin is.** Configuration only: skills, commands, and an MCP connection. It contains no code of its own and stores none of your data.
- **Where your data goes.** When you use the plugin, Claude calls the MCP server using your authorization. Your MailBlue data flows between your account and Claude to answer your requests, governed by MailBlue's Terms of Service and [Privacy Policy](https://mailblue.io/en/legal/privacy-policy/) and Anthropic's terms for Claude.
- **Authentication.** Access is via OAuth against your own MailBlue account. The plugin does not ask you to paste a secret.
- **Changes are gated.** Every write to your account is previewed for your confirmation and additionally gated by Claude's permission prompt.
- **Scope.** The plugin can only do what the MCP server exposes and what your account permissions allow. It cannot reach other accounts or data outside your MailBlue account.

---

## Known Limitations

1. **Campaigns and automations are guided, not built.** The plugin can read them and design new ones, but creating or sending campaigns and building automations is done in the MailBlue UI.
2. **No aggregate metrics.** Reports present records and counts. Use MailBlue's native reporting for win rates, averages, and totals.
3. **No DNS verification.** The Deliverability Advisor guides authentication but can't read your DNS records directly.

---

## Support

Questions or issues: `info@mailblue.nl`

MailBlue: [mailblue.io](https://www.mailblue.io) (EN), [mailblue.nl](https://www.mailblue.nl) (NL), [Privacy](https://mailblue.io/en/legal/privacy-policy/)

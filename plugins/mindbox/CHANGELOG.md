# Changelog

## 1.0.0

First public release: marketing scenarios and audience filters in a Mindbox project, built
from plain-language requests.

- **`/mindbox:flow-create`** — from a description such as "welcome series for new
  subscribers, three emails over a week", it designs the scenario, resolves the entities it
  needs to real ids, fills and wires the blocks, and verifies each one by reading it back.
  Questions are asked once, in a batch, before anything is written. One mailing is created
  per send step, named but not filled. The flow is handed over as a draft with a link and a
  checklist of what is left to a human.
- **`/mindbox:filter-build`** — from a request such as "customers who bought last month and
  are subscribed to email", it builds the filter, checks the entries it picked from the
  project's catalogues against what you meant, validates the result on the platform, and
  returns a link to the list when one is available. Filter JSON is available on request —
  you need it when another tool or agent configures a mechanic from it. It also edits: give
  it an existing filter together with the change you want.
- **`/mindbox:filter-explain`** — from filter JSON, it explains in plain words which
  audience the filter selects, where its limits are, and what could not be interpreted.

Nothing is launched, paused or deleted, and no filter is saved as a segment: starting a flow
stays your decision. Reports are written in the language you asked in.

Requires the MCP server of the project you want to work with. Scenarios need the flow tools,
the wiki tool and the entity listing; filters need the filter tools. The plugin ships no
`.mcp.json`: the server and the access depend on the project and authorize the user.

## 1.1.0

Emails: two new skills that build an email in the Mindbox visual editor from a plain-language
description and put it into a campaign.

- **`/mindbox:email`** — from a description such as "a sale announcement with a hero banner,
  three products and a button to the catalogue", it lays out the email for the visual editor:
  structure, text, images, buttons, styles, personalization and product rows, with an
  unsubscribe link. It also edits an existing email: give it the email and the change you want.
  It invents no links, ids or fonts; a button whose address is not known yet is left without
  one and listed for you to fill in.
- **`/mindbox:email-ops`** — does everything that touches the project, together with `email`:
  creates and opens campaigns, changes the name, subject, sender, preheader, UTM tags, schedule
  and recipients (a segment, or a filter built by `filter-build`), finds images in the project
  gallery or uploads them from your machine, shows a preview, saves the email into the campaign
  and sends a test to the project's test recipients.
  When several gallery images could fit, you pick one in the gallery panel that opens next to
  the answer in clients that support MCP Apps; elsewhere the candidates are listed in text.

No campaign is sent to customers, activated or deleted. Saving an email, editing a campaign and
a test send each wait for your explicit confirmation, and a save is checked by reading the
campaign back before it is reported as done.

Emails need the campaign, visual template and gallery tools of the project's MCP server.

## 1.2.0

The plugin now installs in Codex, not only in Claude Code, and carries a storefront entry —
display name, description and example prompts — for the ChatGPT plugin catalogue. Packaging
only: the five skills are the same, and so is what they do.

```
codex plugin marketplace add mindbox-cloud/agent-skills
codex plugin add mindbox@mindbox-cloud-plugins
```

Skills keep their names in both clients: `mindbox:flow-create`, `mindbox:filter-build`,
`mindbox:filter-explain`, `mindbox:email`, `mindbox:email-ops`.

## 1.3.0

- **`/mindbox:whypromo`** — new: explains in plain language why a promotion did not apply to an
  order, gave no benefit or gave less than expected. Takes the explanation link from the admin panel
  or a promotion link with an order number, names one reason and who to go to, and gives the detailed
  version on request. Read-only; it never shows the customer's promo code.

## 1.4.0

- **`/mindbox:analytics`** — new: answers questions about a project's figures from its
  analytics data — a metric, why it changed, how a campaign or a flow performed, a summary
  of a period. Answers follow fixed rules, end with a link to the matching report in the
  admin menu, and give no benchmark without a named source. Read-only.

## 1.4.1

Setup only: the Mindbox MCP server now has one address for everyone, https://mcp.mindbox.ru.
Add it as a custom connector and choose the project when you sign in — there is no separate
server per project anymore. The skills are the same, and so is what they do.

## 1.5.0

Emails follow the visual editor's own reference and cover saved templates, library blocks
and segments.

- **`/mindbox:email`**
  - Reads each element's attributes, defaults and allowed values from the editor's reference
    served by the `wiki` tool, instead of a copy bundled with the skill. When the reference
    cannot be read, it stops rather than guesses.
  - Builds an email from a saved template.
  - Takes a block from the editor's library and changes its settings; a block shared between
    emails is inserted as is, without editing its content.
  - Shows a block or a row only to a segment of customers.
  - Keeps the segments and custom fonts of an email it edits, and changes shared styles field
    by field.
  - Adds an unsubscribe link to every new email, except a transactional one or one whose
    wrapper or campaign settings carry the link.
- **`/mindbox:email-ops`** — creates, edits and copies saved templates.

Emails now also need the `wiki` tool of the project's MCP server.

## 1.5.1

- **`/mindbox:email`** and **`/mindbox:email-ops`** reworked for clarity: a preview after every
  change, and before sending, a short list of what the campaign still needs.

## 1.5.2

- **`/mindbox:email-ops`** takes the parameter names for reading, previewing and saving an email
  from the tools themselves instead of naming them in its instructions, so it keeps working as
  the project's MCP server updates its email tools.

## 1.6.0

Filters run on the filter tools of the project's MCP server: `entities_search`,
`filter_compile_core` and `filter_json_to_sql_core`. The server is retiring the filter tools
the earlier skills called, so update the plugin — earlier versions of `/mindbox:filter-build`
and `/mindbox:filter-explain` stop working once those tools are gone.

- **`/mindbox:filter-build`**
  - Finds the records a filter needs — brands, segments, promotions and the like — with
    `entities_search`, all in one step before the draft, and keeps each chosen hit as it came.
    A search shows up to ten hits per catalogue; when there are more, it narrows the query
    instead of paging through the catalogue.
  - Checks and builds the filter in one `filter_compile_core` call. When the platform reports
    a problem, it applies the suggested repair only if the repair changes how a condition is
    written, never which condition or record it is.
  - Reads an existing filter for editing with `filter_json_to_sql_core` and names the
    conditions it could not read.
- **`/mindbox:filter-explain`** reads the filter with `filter_json_to_sql_core`, looks up the
  records it refers to before naming them, and names the conditions it could not read.
- **`/mindbox:email-ops`** uses a filter for recipients only when the platform confirmed it.

To update in Claude Code: `/plugin marketplace update mindbox-cloud-plugins`, then
`/plugin update mindbox@mindbox-cloud-plugins`.

## 2.0.0

Scenarios run on the flow tools of the project's MCP server — `flow_query`, `flow_save` and
`flow_manage` — with the `flows` reference in the `wiki` tool. The server is retiring the flow
tools the earlier skill called, so update the plugin: earlier versions of
`/mindbox:flow-create` stop working once those tools are gone.

- **`/mindbox:flow-create`**
  - Reads and changes a scenario with one script per save. Every save is previewed first, then
    checked by reading the block back; the parts the save itself does not compare — the steps,
    the condition, the start event, the schedule and the scenario's settings — the skill reads
    and checks itself.
  - A save refused because someone changed the scenario meanwhile is rebuilt from a fresh read,
    and an edit someone else made right after a save is kept, not overwritten.
  - A mailing for a send step is created in the channel the step sends through — push, SMS, a
    universal channel and the other channels a campaign can be created for — not only email.
  - A test run starts only on the version you accepted and only when every mailing the version
    uses is ready to send, and the offer says that a test run activates the mailings already
    ready to send. A mailing whose step is in test mode is named separately.
  - The hand-over links to the exact draft version, and says so when a scenario's trigger is not
    yet confirmed after a quick change.
- **`/mindbox:whypromo`** explains external promotions in a max-benefit group: a discount
  dropped for one line while the promotion still applied to its other lines, a discount kept
  on only part of a line's items because another promotion took the rest, a promotion the
  group itself left out, a promotion left without lines because the group's discount cap ran
  out, and a promo code whose pool is archived.
- **`/mindbox:email`** and **`/mindbox:email-ops`** — each description now says when the other
  skill is the right one.

Update the plugin in your client to get the new version.

## 2.0.1

- **`/mindbox:analytics`**
  - The link to a report in the Mindbox admin comes from the `admin_navigation` tool of the
    project's MCP server, with the filters used in the answer. The earlier version relied on a
    tool the server no longer offers.
  - When the skill gives something other than what you asked for — a different metric or
    breakdown, a partial answer, or a link to a report instead of the figure — it says plainly
    what is missing and what you got instead, and reports the gap to Mindbox with the
    `feedback` tool.
  - When the project simply has no data for the question, the skill names that limitation and
    shows the query that confirms it.

Update the plugin in your client to get the new version.

For a first hands-on session, read parts 1 to 4 and 8. The rest is there when you need it.

**Try it without installing anything.** The [interactive demo](solutions/email-templates/demo) has three walkthroughs, with real templates and fictional records. A: a template builds itself before your eyes (table, fields, relationship, condition, table) and the result is computed with the real engine. B: you open the picker from the command bar, choose a template and create the draft. C: you add, edit and remove the button.

## 1. The principle in brief

Email Templates adds an email template editor and a picker to Dynamics 365. A template is a document (JSON) that describes the recipients, the subject and the body of a message, with the record's data, conditions, dynamic tables and parameters typed in by the user. It is meant for teams who often write the same messages from a record (contact, account, opportunity or any other table) and who want to maintain them without development.

The journey takes three steps:

1. **Write a template** in the Éditeur KSGA app: target table, content, conditions, tables, parameters.
2. **Add a button** called "Email template" to the command bar of that table's form, from the Settings screen.
3. **Choose and create**: the user opens the picker from the record, chooses a template, fills in the parameters, checks the preview, then creates an email draft.

| Word | Meaning in this guide |
| --- | --- |
| Template | A message model, stored in the `ksga_emailtemplate` table |
| Target table | The table the template applies to (contact, account, opportunity…) |
| Parameter | A value asked from the user when the template is chosen |
| Mode | What happens on a template click: create, check then create, check, create and send |
| Button | A command bar action that opens the picker on the record on screen |
| Draft | The email that is created, in Dynamics or in Outlook, never sent without the user's action |

**Safety.** Automatic sending is off by default. Sending asks for an explicit confirmation. Nothing is sent without the user's action.

## 2. Installation and prerequisites

The solution is named `KsgaEmailTemplate` (version 1.0.0.0, publisher KSGA Consulting). It can be downloaded from the solution page as a **managed** solution. The **unmanaged** version is available in the `download/` folder of the GitHub repository.

1. In Power Apps, open Solutions, then Import solution, and choose the file. From the command line: `pac solution import --path KsgaEmailTemplate.zip --publish-changes`.
2. Fill in the environment variables if the wizard offers them (see 12). The default values are fine for a first try.
3. Finish the import, then **reload the app** (Ctrl+F5). After an import, the app may show the old form once or twice while the metadata cache refreshes.

**What the solution contains**

| Component | Role |
| --- | --- |
| `ksga_emailtemplate` table | The templates |
| `ksga_emailtemplateparameter` table | The parameters of a template |
| Éditeur KSGA app | Two menu entries: Email templates and Settings |
| Web resources | The editor and the picker (one Angular application), the form and button scripts, the Microsoft sign-in return page, the icons |
| 5 environment variables | `ksga_Delivery`, `ksga_GraphSignIn`, `ksga_GraphClientId`, `ksga_GraphTenantId`, `ksga_AllowSend` |

**Security roles.** The solution does not ship a role: both tables are user-owned, and their privileges are granted like any other table's.

| Who | Privilege needed |
| --- | --- |
| A user who creates emails from the picker | Read on the `ksga_emailtemplate` and `ksga_emailtemplateparameter` tables, and create on email activities |
| A template author | Create, write and delete on both tables, and access to the Éditeur KSGA app |
| A button creator | The right to customize: a button is an app action (see 11) |

The sample templates are not part of the solution, because they are data. The GitHub repository holds the `seed/build-templates.mjs` generator, which produces 26 templates (8 for contacts, 8 for accounts, 10 for opportunities, 4 of them with parameters): the JSON of each one is pasted into the Document tab of a new template (see 5.9). The site demo shows these templates.

## 3. The tables

### 3.1 ksga_emailtemplate

| Column | Role |
| --- | --- |
| Name (`ksga_name`) | Template name, shown on the picker card |
| Table (`ksga_entityname`) | Target table, for example `contact`. It is chosen **at creation** and can no longer be changed |
| Categories (`ksga_categories`) | Labels separated by `\|`, for example `Client\|Suivi`. The picker filters on them |
| Description (`ksga_description`) | 300 characters at most, shown on the card |
| Mode (`ksga_mode`) | Create, Check and create (default) or Check, create and send (see 7) |
| Document (`ksga_jsontemplate`) | The template's JSON, written by the editor |

### 3.2 ksga_emailtemplateparameter

One record per parameter, linked to its template (cascade delete). Its columns are detailed in part 6. The template form lists them in the Parameters tab.

## 4. Create a template

1. Open the Éditeur KSGA app, Email templates table, then New.
2. Enter the **name**, then choose the **table**: a picker offers search by display or logical name, shortcuts (contact, account, opportunity…) and flags custom tables. The table can no longer be changed after saving.
3. Fill in the categories (entered as tags), the description and the mode.
4. Save, then click **Edit** in the command bar: the editor opens full page. The button first saves the form if it was modified.

In this order: the name, the description, the mode, the **table** (required, locked after saving), the **categories** (type, then Add), then Save. The **Edit** command then opens the editor in a popup.

![The template form: table and categories chosen, template saved](docs/img/et-build-form.en.png)

On the form, everything is read-only except the name, the categories, the description and the mode; a preview of the template shows under the fields. Parameters are managed in the Parameters tab (see 6).

### 4.1 A template from A to Z

Walkthrough A of the demo plays this example (an offer on an opportunity); each step matches a gesture of the editor.

1. **Fields and relationship.** In the Data tree, **+ Fields** opens the list of the table's fields (filter, a click on a row adds it); **+ Relationship** gives access to the fields of a linked record, here the contact. A click on **+** to the right of a field inserts it at the cursor: in To, in the subject or in the body. Text is typed straight into the message.

![Adding the opportunity's fields](docs/img/et-build-fields.en.png)

2. **Condition.** The Condition button opens "Show if all (or any) of the rules are true": a field, an operator, a value. The Then and Else texts are typed afterwards in the block.

![The condition on probability](docs/img/et-build-condition.en.png)

3. **Dynamic table.** The Table button asks for the source (a 1-N relationship), then the columns, the rows (filter, sort), the grouping and totals, and the style.

![The built message: recipient, subject, two paragraphs, condition and table](docs/img/et-build-table.en.png)

4. **Result.** The Test tab computes the message with a record's data. With the first opportunity (probability 70), the condition shows the Then text:

![Result with the first opportunity](docs/img/et-build-result.en.png)

With the second one (probability 30), it is the Else text, and the table shows its own rows and its own total:

![Result with the second opportunity](docs/img/et-build-result2.en.png)

## 5. The editor

The editor has three tabs: Editor, Document and Test. The JSON document is the source of truth: unknown keys are kept, and a round trip with no change alters nothing. The **Problems** badge at the top lists what is wrong: invalid structure, unknown data, missing condition or table.

### 5.1 Recipients, subject and body

The header holds the **To**, **Cc** and **Bcc** recipients (Bcc appears once it is filled in), the **subject** and the body. Each recipient is a free address or a piece of data from the tree (for example the contact's email). The subject takes text and data. If no "To" recipient is found for a record, the draft is still created and the preview flags it.

### 5.2 The Data tree

On the left, the Data tree offers what the message can use:

| Group | Content |
| --- | --- |
| The record | Its fields (+ Fields) and its N-1 relationships (+ Relationship), on several levels |
| Signed-in user | Their fields and relationships, for example for the signature |
| Context | The link to the record, the organization address, today's date |
| Environment variables | The organization's (secrets excluded), added with + Variables |
| Parameters | Those of the template's `ksga_emailtemplateparameter` rows (see 6) |
| Tables | The template's 1-N tables (see 5.6) |

A click inserts the data at the cursor. For an environment variable the tag is **dynamic** (value read when the message is built); the "T" button copies the current value as **fixed text**.

### 5.3 Insert a data tag and its options

An inserted piece of data is a blue tag in the body. A double click opens its options:

- **Display**: the value, or the field's label.
- **Format**: number (decimals), money (currency, decimals), date, date and time (free pattern, for example `dd/MM/yyyy`), yes / no (chosen labels).
- **Value if empty**: a replacement text. The document-wide `onEmpty` setting then applies.

### 5.4 Formatting

The formatting panel collapses into a rail: only one side panel is open at a time.

- **Text**: bold, italic, underline, strikethrough, text and background colors (template palette), font, free size in px, superscript, subscript, letter spacing, case. The formatting of a tag applies to its whole value.
- **Styles**: 7 ready-made styles (title, subtitle, lead, text, label, note, legal notice) and template styles created from a paragraph.
- **Paragraphs and lists**: line height, spacing before and after, indents, bulleted lists (disc, circle, square) or numbered ones (1. a. A. i. I.), sub-lists at any level (Tab and Shift+Tab), patterns (bar, info, success, warning, error, quote) and separators (thin, thick, dotted, dashed, double).
- **Layout tables**: insertion (rows × columns), rows and columns, merge and split of cells, cell alignment, background, borders specific to each table (none, all, outline, between cells, horizontal or vertical lines; solid, dashed, dotted, double; color and thickness), table styles (header, alternating rows, spacing, full width), nested tables.
- **Images**: pasted (Ctrl+V), dropped or chosen. They are **embedded as base64**, reduced to 800 px wide (GIFs are kept); PNG, JPEG, GIF and WebP formats. A click on the image sets width, height (proportions can be locked) and text wrapping.
- **Banner**: a 600 px image added at the end of the message, with position and an optional link.
- **Background**: a color and / or an image behind the whole message, with width (full or 480 to 800 px), minimum height, image size, position and repeat, inner margin and visibility from 10 to 100 %.
- **Ready blocks**: two columns, three columns, promotion box, footer with legal notices.

### 5.5 If / Else if / Else conditions

The Condition button opens a "Show if all (or any) of the rules are true" window; it inserts a block with a **Then** part, **Else if** parts (the "+ Else if" button) and an **Else** part. Each part is editable text. The preview evaluates Then, then each Else if in order, then Else.

A rule compares a piece of data with a value: `equals`, `is different from`, `is greater than (or equal to)`, `is less than (or equal to)`, `contains`, `does not contain`, `starts with`, `is in the list`, `is not in the list`, `is empty`, `is not empty`. For a table: `has at least one row`, `has no row`. The operators offered depend on the field type (text, number, money, date, choice, yes / no). Several rules combine with **AND** or **OR**.

A comparison with empty data is false, except `is empty`, `is different from`, `is not in the list` and `does not contain`. Advanced conditions (nested groups) are displayed but can only be edited in the Document tab.

### 5.6 Dynamic tables

A dynamic table displays the rows of a 1-N relationship of the record (an account's opportunities, a contact's tasks, an opportunity's products…).

| Tab | Settings |
| --- | --- |
| Source | The table's 1-N relationship, searched in a list (`entity · lookup column`), and the table's name |
| Columns | Fields, title, alignment, format and order; fields of a relationship, on **2 levels** at most |
| Rows | **Filter** (same rules as conditions), **sort** on up to 3 criteria, row limit, text or nothing when the table is empty |
| Group | **Grouping** by a field, with subtotals, and a **grand total** |
| Style | 8 ready-made styles (blue, green, orange, purple and gray grids, light list, plain, group bands), accent color, colored header, borders, bold first column, alternating rows |

Row color rules (`rowRules`) can only be edited in the Document tab and are not applied to the preview.

### 5.7 Dynamic links and action buttons

A link has a text and an address made of a series of pieces, **fixed text** or **data**, in the order you want. Addresses only accept `https`, `http`, `mailto` and `tel`. Data placed after some text in the address is encoded. A link can open in a new tab or be displayed as a **button**: background, color, radius, size (small, medium, large) and full width. A button is written as a one-cell table, which keeps it compatible with Outlook.

### 5.8 The Test tab

The Test tab computes the message without sending or saving anything. You choose a record with "Choose from a view…" or by GUID, fill in the template's parameters (all of them, used or not), then the preview shows recipients, subject and body. The **Test** button only appears once the record is chosen and the required parameters are filled in, with no value outside the rules.

Preview limits: API calls (`model.apis`) are not run (empty value, flagged); a template field missing from the table is ignored and flagged. The preview is shown in an isolated area, with no script.

### 5.9 The Document tab

The Document tab shows the `ksga_jsontemplate` JSON, with a Format button. It is also where the sample templates are pasted. Minimal structure of an empty document:

```json
{
  "schemaVersion": 1,
  "language": 1036,
  "status": "draft",
  "model": { "root": { "fields": [] } },
  "subject": [],
  "body": ""
}
```

`subject` is an array, `body` an HTML string. The column accepts 1,048,576 characters: the editor warns at 85 % and refuses to save beyond that. Base64 images are the first cause.

### 5.10 Outlook compatibility

Mail clients only honor part of HTML. The editor only writes what they accept: layout tables (`role="presentation"`, `cellpadding`, `cellspacing`, `border="0"`), **inline** styles, background colors both as a style and as a `bgcolor` attribute, widths as attributes or in pixels, no absolute positioning, no form, no script.

What degrades gracefully: rounded corners (square in Outlook for Windows), `text-transform` and `letter-spacing` depending on the version. Base64 images do not display in Outlook for Windows: use an https address for it.

### 5.11 Interface language

The interface of the editor, the picker and Settings exists in **English, French, Spanish, Portuguese and Italian**. By default it follows the user's language in Dynamics (any other language gives English). The language selector in the top bar remembers the choice. The content of emails is never translated.

## 6. Parameters

A parameter is a value the user fills in when choosing the template: a discount, a meeting date, a guest contact. It is declared in the template's Parameters tab, one row per parameter, then inserted into the message from the Data tree.

### 6.1 The columns of a parameter

| Column | Role |
| --- | --- |
| Name (`ksga_name`) | Label shown to the user |
| Key (`ksga_key`) | Technical key: lowercase letters, digits and `_` |
| Type (`ksga_type`) | See 6.2 |
| Required (`ksga_required`) | The message is not shown while it is empty |
| Lines (`ksga_lines`) | Text: above 1, the field is multi-line |
| Min and Max (`ksga_min`, `ksga_max`) | Limits for numbers and money |
| With time (`ksga_withtime`) | Date: adds the time |
| Allowed dates (`ksga_datepolicy`) | See 6.3 |
| Options (`ksga_choices`) | Choices: one option per line, `label` or `value\|label` |
| Table, view, maximum | Lookup: see 6.4 |
| Hint (`ksga_hint`) | Text shown under the field |

There is no default value: the field starts empty, unless the button supplies one (see 11).

### 6.2 The 12 types

| Type | Input | Notes |
| --- | --- | --- |
| Text | One line or an area | Adjustable number of lines |
| Email | Email address | |
| Web address | URL | |
| Phone | Number | |
| Whole number | Integer | Min and max limits |
| Decimal number | Decimal | Min and max limits |
| Floating-point number | Float | Min and max limits |
| Money | Amount | Min and max limits |
| Date | Date, with or without time | Allowed dates |
| Choice | One option | Label shown, value stored |
| Multiple choices | Several options | Check boxes |
| Lookup | A record of a table | See 6.4 |

### 6.3 Allowed dates

| Value | The date must be |
| --- | --- |
| All | Any |
| Today or after | Today or later |
| After today | Strictly after today |
| Today or before | Today or earlier |
| Before today | Strictly before today |

### 6.4 The Lookup parameter

A lookup parameter chooses a record: its **table**, a **view** that filters the records offered (empty: all) and the **maximum number** offered (50 by default). It behaves like the record: in the Data tree it has its own fields and relationships. The tags are `param.<key>` (the name of the chosen record) and `param.<key>.<field>` (one of its fields).

### 6.5 In the message

- Insert `param.<key>` like a piece of data: it can have a format and a value if empty.
- Test a parameter in a condition: all types, including `is empty` and `is not empty` for an unfilled parameter.
- The user sees the **rules** under each field in advance ("The value must be between 0 and 30", "The date must be after today"), then any input errors.

### 6.6 The four templates with parameters that are provided

| Template | Parameters |
| --- | --- |
| Opportunité – Proposition personnalisée | Plan (choice, required), discount in % (decimal from 0 to 30), valid until (date after today, required), personal message (4-line text) |
| Contact – Invitation à un événement | Event name (text), date and time (from today), place (choice), number of seats (integer from 1 to 10), guest colleague (contact lookup with job title and email) |
| Compte – Compte rendu de réunion | Meeting date (up to today), summary (6-line text), budget discussed (money from 0 to 1,000,000), sponsor contact (contact lookup), next step (text) |
| Opportunité – Relance personnalisée | Tone of the message (cordial or firm), reply wanted before (date after today), call-back phone, link to the proposal (web address) |

## 7. A template's mode

The mode, set on the template, decides what a click does in the picker.

| Mode | What the user sees |
| --- | --- |
| **Create** | A click on the card creates the draft and opens it right away. If parameters need filling in, the Check step is shown first |
| **Check and create** (default) | The Check step: parameters, preview and recipients. The Create the email button creates then opens the draft |
| **Check, create and send** | Same Check step, then two buttons: Create the draft only and Create and send. Sending asks for confirmation: "Send now to n recipient(s)" and **Yes, send** |

For the sending mode:

- if sending is not allowed in Settings (see 9), only the draft is created and the picker says so;
- with no recipient, sending is impossible;
- if sending fails, the draft remains created and the error message is shown;
- at the end, the Done screen announces "Email sent" or "Draft created" with Open the email and Close.

## 8. The picker

The picker opens from the Email template button of the command bar. It receives the table and the record on screen; nothing is hard-coded for a table.

1. **Choose**: a grid of cards (name, description, categories, mode badge) for the table's active templates, with search on name and description, and filtering by category. If the button imposes categories, they show at the top and only templates that carry one are offered. If only one is left, it is preselected, but nothing is created before a click.
2. **Check**: the template and its parameters on the left, the preview on the right with To, Cc, Bcc and Subject. The preview is recomputed at every input. The bottom bar says what is going to happen.
3. **Done**: the result and the opening of the email.

![The picker on an opportunity: the table's templates](docs/img/et-selector.en.png)

A template with parameters opens on the Check step, where the rules show under each field:

![Check step of a template with parameters, with the message preview](docs/img/et-check.en.png)

**What is created.** According to Settings (see 9): a Dynamics email activity as a **draft**, linked to the record (the "Regarding" field), with the user as sender and the recipients resolved; or an **Outlook draft**. The Dynamics draft opens and the picker closes.

![The draft created in Dynamics](docs/img/et-draft.en.png)

## 9. Settings

The Settings entry of the Éditeur KSGA app is the only place where the product is configured. The values are Dataverse environment variables (see 12).

![The Settings screen](docs/img/et-settings.en.png)

| Setting | Effect |
| --- | --- |
| **Where to create the email** | CRM email (draft email activity, the default), Outlook draft, or Both, the user chooses. With "Both", direct creation of a Create-mode template is disabled |
| **Microsoft sign-in** | Single sign-on (default) or sign-in window. This choice concerns the connection to Microsoft Graph, not the destination |
| **Application ID and tenant** | The Microsoft Entra app used for Outlook drafts (see 10) |
| **Allow sending** | Master switch, **off by default**. Off, templates in a sending mode only create the draft |
| **Test the connection** | Three checks: app filled in, Microsoft sign-in, Outlook mailbox reachable (right to write drafts) |

Leave sending off in development and test environments.

## 10. Outlook draft (Microsoft Graph)

The Outlook draft is created straight in the user's mailbox, through Microsoft Graph. It needs an app registration in Microsoft Entra, done once:

1. In the Microsoft Entra portal, App registrations, New registration, accounts in this directory, **Single-page application (SPA)** platform.
2. Add as redirect URI the address shown in Settings: `<organization>/WebResources/ksga_EmailTemplateAuth.html`.
3. API permissions, Microsoft Graph, **delegated**: `Mail.ReadWrite` and `User.Read`. Grant consent for the organization.
4. Copy the **application (client) ID** into Settings, with the tenant (`organizations` by default for any work account), save, then test the connection.

The draft opens in Outlook on the web. Base64 images become inline attachments. This draft lives in the Outlook mailbox: it is not a Dynamics email activity and has no "Regarding".

**Sign-in.** With single sign-on, the editor uses the cached token, then a silent sign-in with the Microsoft session Dynamics already holds, and only opens a window if Microsoft requires it. If user consent is forbidden in the tenant, an administrator must grant it once. If third-party cookies are blocked, sign-in goes through the window.

## 11. The "Email template" buttons

A button is a **command bar action** of a table, for an app. It opens the picker on the record on screen. Only tables that have templates are offered. Buttons are managed from Settings, last section: list (icon, table, app, categories, rule), Edit, Remove and Add a button.

![The button in an opportunity's command bar](docs/img/et-bar.en.png)

### 11.1 Create a button

The add window has four steps:

1. **Table and app**: the tables that have templates, with their count; the model-driven app whose bar is concerned.
2. **Appearance**: label, **tooltip title and subtitle** (shown on hover; empty title: the label), categories (free input or chips drawn from the table's templates, empty: all), **icon**.
3. **Position**: the form's real command bar is displayed. You **drag the orange button** to the place you want, or use the arrows. An order number is computed; if no integer separates the neighbors, the contiguous run of Email template buttons is renumbered (never Dynamics' own commands).
4. **Access rule** (optional): see 11.3.

![The add-a-button window, with the real command bar](docs/img/et-dialog.en.png)

**Icons.** Three options: the gallery of 22 icons shipped with the solution, an **image web resource** (SVG or PNG) of the organization, or an **imported SVG file** (200 KB at most, with no `<script>`, `<foreignObject>`, `<iframe>`, `javascript:` or `on…=` attribute), saved as a web resource of the default solution.

### 11.2 Edit and remove

**Edit** reopens the window: table and app are fixed; label, tooltip, categories, icon, position and rule can change. The forced template and the parameters supplied by the button are kept. **Remove** deletes the button.

### 11.3 The access rule

A modern button cannot be hidden or grayed out by a JavaScript rule. The rule is therefore evaluated **on click**: the button stays visible.

1. Write a function in a JavaScript web resource, taking the form context as its argument.
2. Choose it in the window (web resource, then the full function name).
3. The function returns `true` (the picker opens), `false` (an "unavailable" message) or a text (shown to the user).

Function template offered by the window:

```javascript
var Rules = Rules || {};

Rules.canOpen = function (formContext) {
    var status = formContext.getAttribute("statecode");

    if (status && status.getValue() !== 0) {
        return "The record is inactive.";
    }

    return true;
};
```

### 11.4 Publishing and reloading

Each creation, edit or removal is **published**: allow **1 to 2 minutes**, during which the buttons do not show. You then need to **reload the app** with Ctrl+F5: browsers and the app cache keep the old bar.

### 11.5 Calling the picker another way

The `ksga_EmailTemplateSelector.js` web resource exposes two entry points, useful for a classic ribbon button or a custom page:

| Function | Use |
| --- | --- |
| `Ksga.EmailTemplate.Selector.open({ entity, id, categories, templateId, params })` | From any context |
| `Ksga.EmailTemplate.Selector.openFromForm(PrimaryControl, categories, templateId, paramsJson, ruleWebResource, ruleFunction)` | Function of a form button |

`categories` is a list separated by `\|`, `templateId` forces a template (the list is skipped) and `paramsJson` is a JSON object of prefilled parameter values; a value `@column` is read from the form, for example `{"partner":"@parentaccountid","discount":"10"}`.

## 12. Environment variables

The five settings are environment variables: they follow the solution, can be set at import and are changed in Settings.

| Variable | Role | Values | Default |
| --- | --- | --- | --- |
| `ksga_Delivery` | Where to create the email | `crm`, `graph`, `both` | `crm` |
| `ksga_GraphSignIn` | Connection to Microsoft Graph | `sso`, `popup` | `sso` |
| `ksga_GraphClientId` | Microsoft Entra application ID | A GUID | Empty |
| `ksga_GraphTenantId` | Microsoft Entra tenant | A tenant ID or `organizations` | `organizations` |
| `ksga_AllowSend` | Allow sending | Yes / no | No |

They are set in the Settings screen, or in Power Apps, Solutions, Environment variables. Environment variables used in a **message** are a different matter: they are chosen in the Data tree (see 5.2).

## 13. Limits and troubleshooting

| Observation | Explanation and remedy |
| --- | --- |
| The button does not appear | Publishing takes 1 to 2 minutes, then you must reload with Ctrl+F5. After a change, browser caches can delay the result |
| The button is neither hidden nor grayed out | A modern button does not allow it with a JavaScript rule: the rule is evaluated on click |
| Images do not show in Outlook for Windows | Base64 images do not display there: use an https address |
| No email is sent | Sending is off by default (see 9), and the template's mode must be Check, create and send |
| "No recipient" | The address data is empty for this record: fill in the record, or add a fixed recipient |
| The draft refuses a recipient | The organization may refuse sending to an unresolved recipient: the address is linked to a contact, user, lead or account when possible |
| Cannot add a button | Creating a button requires the right to customize, and the table must have at least one template |
| The picker lists nothing | No active template on this table, or none carries the button's category |
| The template is refused on save | The JSON exceeds 1,048,576 characters: shrink or replace the base64 images |
| A value is missing in the preview | A template field missing from the table is ignored and flagged in the remarks |
| Outlook sign-in fails | Check the Entra app (SPA type, redirect URI, delegated permissions) and consent; with third-party cookies blocked, use the sign-in window |

## 14. Guided examples

The three examples follow the demo: a shipped template, a fictional record and the message computed by the editor's engine. The addresses are fictional.

### 14.1 Contact: after a phone call

**Template.** Contact – Suite à notre échange téléphonique (categories Client and Suivi, mode Check and create): a call summary with a table of fixed actions, a **dynamic table** of the contact's open tasks (filter on the open state, sort by due date) and If / Else if / Else conditions that choose the call-back channel from the known contact details (mobile, landline or none).

**Data.** Contact Heriberto Nathan, sales director at Fabrikam, Inc., with a landline and a mobile; two open tasks and one completed task. The signed-in user is Camille Durand.

**Result.**

- To: `heriberto.nathan@fabrikam.example`; Cc: the owner; subject: "Suite à notre échange – Heriberto Nathan".
- The task table only shows the two open tasks, sorted by due date, with formatted date, priority and status.
- Since the contact has a mobile, the condition writes "Je vous rappelle sur votre mobile (+33 6 11 22 33 44)"; for a contact with neither mobile nor phone, the Else branch asks them to reply with a number.

![The picker on a contact: preview of the computed message](docs/img/et-ex1.en.png)

### 14.2 Account: quarterly review

**Template.** Compte – Revue trimestrielle des opportunités (Client and Suivi): key figures, opportunities **grouped by status** with subtotals and a grand total, open support requests grouped by priority, and a paragraph that depends on revenue.

**Data.** Account Fabrikam, Inc.: €6,200,000 revenue, 320 employees, in Lyon; three opportunities (one won, two in progress) and three support requests (two open).

**Result.**

- Subject: "Revue trimestrielle – Fabrikam, Inc."; recipient: the primary contact.
- The project table shows the "Gagnée" group (€9,000), the "En cours" group (subtotal €50,500) and the **grand total of €59,500**, amounts and dates in the template's formats.
- Open requests are grouped by priority (High, then Normal); the resolved request is filtered out.
- From €1,000,000 of revenue, the condition adds a half-yearly steering committee (Trey Research, with €2,400,000, gets it too); below that, the paragraph disappears.

![The picker on an account: grouped opportunities and grand total](docs/img/et-ex2.en.png)

### 14.3 Opportunity: personalized proposal (parameters)

**Template.** Opportunité – Proposition personnalisée (Client and Offre): four parameters asked from the user, used in the text and in conditions on the chosen plan.

**Data and values.** Opportunity "10 Airpot XL Coffee Makers for Alpine Ski House" (€54,000, closing on 29/01/2027). The user chooses the **Pro** plan, a discount of **10** (between 0 and 30), validity until 31/12/2026 (after today) and a personal message.

**Result.**

- Subject: "Votre proposition Pro – 10 Airpot XL Coffee Makers for Alpine Ski House"; To: the opportunity's contact.
- The personal message appears under the plan only if it is filled in (`param.message` not empty).
- The "Remise accordée: 10.0 %" block only appears if a discount is entered; the plan's description comes from a condition on `param.offer`.
- A dynamic link button, "Valider la proposition", closes the message.

![The picker on an opportunity: prefilled parameters and preview](docs/img/et-ex3.en.png)

### 14.4 Contact: webinar invitation

**Template.** Contact – Invitation à notre prochain webinaire (Client and Marketing): a message background, a banner, figure cards (date, time, duration), a four-step agenda, a registration button and a legal notice; a condition adapts one sentence to the contact's job title.

**Result for Heriberto Nathan** (sales director): subject "Heriberto, vous êtes invité(e) à notre webinaire", and the sentence "Pour vous, commercial(e) : une session dédiée aux relances et au suivi du pipeline". A contact with another job title gets another sentence.

![Webinar invitation: banner, cards and agenda](docs/img/et-res1.en.png)

### 14.5 Account: contract renewal

**Template.** Compte – Renouvellement de contrat (Client and Relance): a header band, a **fixed three-option comparison** whose rows each carry an action button, and a dynamic table of ongoing projects, present only if the account has some (the "has at least one row" condition).

**Result for Fabrikam, Inc.**: three options with their buttons, then the two ongoing projects (€32,000 and €18,500) and the grand total of €50,500.

![Renewal: three options with buttons and ongoing projects](docs/img/et-res2.en.png)

### 14.6 Opportunity: closing a lost deal

**Template.** Opportunité – Clôture : affaire perdue (Client and Suivi): a courteous message, a **one-click survey** (one button per reason) and a tone that depends on what was at stake.

**Result for "10 Airpot XL Coffee Makers for Alpine Ski House"**: since the stake is high, the message adds "votre retour nous serait particulièrement précieux", then offers the four reasons (price, delays, another supplier, the need changed).

![Lost deal: one-click survey](docs/img/et-res3.en.png)

The bottom of the demo page shows the result of every shipped template, for the chosen record.

This guide explains how Email Templates works, from the first template to the email created from a record. For a first look, read parts 1, 3, 5 and 8. Read the rest as needed. The Dynamics 365 screens come from a development environment; the editor and the picker are shown in English, the language of the user.

**Try it without installing anything.** The [interactive demo](solutions/email-templates/demo) has four walkthroughs, with real templates and fictional records. A: a template builds itself before your eyes and the result is computed with the real engine. B: you pick a template from a record (with the advanced or the simple picker) and create the draft. C: you add, edit and remove the button. D: you export templates to a file and import them.

## 1. How it works

Email Templates lets you write a standard message **once**, then create it **in one click** from any record (a contact, an account, an opportunity…). The message fills itself in with the record's data, changes its text according to conditions, shows tables, and can ask the user for a few values before it is created.

Three people take part, each at their own moment:

1. **The author writes a template** in the "KSGA Email Templates" app: the text, the record data to insert, the conditions, the tables, the values to ask for (the parameters).
2. **The administrator adds an "Email template" button** to the command bar of the relevant records, from the Settings screen.
3. **The user clicks the button**, picks a template, fills in the parameters if there are any, checks the preview, then creates the email draft. A button can also be set to one template: the click then creates the email right away, with nothing to choose.

This is what the user sees on an opportunity: the buttons in the command bar, then the list of templates offered for that record.

![The Email template buttons in an opportunity's command bar](docs/img/crm-bar.en.png)

![The picker: the templates offered for the displayed opportunity, grouped by category](docs/img/et-selector.en.png)

| Word | Meaning in this guide |
| --- | --- |
| Template | A message model: recipients, subject and body |
| Record | The displayed item: a contact, an account, an opportunity… |
| Parameter | A value the user fills in when choosing the template (a discount, a date…) |
| Category | The title of the group a template appears under in the picker (First contact, Customer follow-up…) |
| Tag | A technical word, never displayed, used to choose which templates a button offers (Client, Follow-up…) |
| Mode | What happens when a template is clicked: create right away, check before creating, or check then send |
| Button | The command bar action that opens the picker on the displayed record, or creates the email of one template |
| Picker | The screen where the template is chosen: advanced (grouped list and preview) or simple (small window with a drop-down) |
| Draft | The email created, in Dynamics or in Outlook: it is never sent without a user action |

**Safety.** Sending is off by default. Once allowed, the picker asks for a confirmation before sending, except for a button set to "Send directly" (see 7.2). Nothing is sent without a user click.

## 2. Install the solution

The solution is named `KsgaEmailTemplate` (version 1.0.0.0, publisher KSGA Consulting). It is downloaded from the solution page, as a **managed** solution.

1. In Power Apps, open Solutions, then Import solution, and choose the file.
2. Fill in the starting settings if the wizard offers them. The default values are fine for a first try (see 9).
3. Finish the import, then **reload the app** (Ctrl+F5). After an import, the app may show the old form for one or two openings, until the cache refreshes.

The import adds the **KSGA Email Templates** app, with two menu entries: **Email templates** (the list of templates) and **Settings** (the settings and the buttons).

| Who | Right needed |
| --- | --- |
| User who creates emails from a record | Read templates and their parameters, and create emails (activities) |
| Template author | Create, edit and delete templates and parameters, and access the KSGA Email Templates app |
| Button administrator | The right to customize: a button is an app action (see 7) |

The solution ships no security role: these rights are granted like for any Dynamics data.

The demo's sample templates are not included: each organization writes its own.

## 3. Create a template

### 3.1 The form

In the KSGA Email Templates app, open **Email templates**: the list shows every template, here those of a test environment.

![The list of templates](docs/img/crm-list.en.png)

Click **New** to create one, or open an existing template. The form asks for, in this order:

1. The **name**: it is the card title in the picker.
2. The **description**: 300 characters at most, shown under the name in the picker.
3. The **mode**: what happens when the user chooses the template (see 6).
4. The **record type** (the **Table** field): contact, account, opportunity… It is the type of record the template will be offered on. A helper offers search by name, shortcuts for common records and flags custom records. This choice is made **at creation**: once saved, it is locked (the padlock).
5. The **category** (the **Category** field): free text, for example "Suivi client". It is the title of the group the template appears under in the picker. Templates without a category are listed first, with no title.
6. The **order** (the **Order** field): a whole number. Within a category, templates are shown from smallest to largest; those without an order come last. Numbering in steps of 10 leaves room to slip a template between two others.
7. The **tags**: type a word then click **Add**. A tag is never shown to the user: it serves the buttons, which can offer only the templates carrying a given tag (Client, Offre, Relance…). See 7.

![A template's form: name, description, mode, record type, category, order and tags](docs/img/et-build-form.en.png)

Save, then click **Edit** in the command bar: the editor opens in a window. The button saves the form first if it was modified.

Under the fields, the form shows a **preview of the template**: you can recognize the conditions (IF / THEN / ELSE) and the inserted data, for example a parameter (see 5).

![The template preview under the form](docs/img/crm-form-preview.en.png)

The owner (Owner) is the user the template belongs to. The **Parameters** tab lists the values the template will ask the user for (see 5).

### 3.2 A template from A to Z

Walkthrough A of the demo plays this example (an offer on an opportunity); each step matches a gesture of the editor.

1. **Choose the record type, the category, the order and the tags, then save.**

![The template form: record type, category, order and tags filled in, template saved](docs/img/et-build-form.en.png)

2. **Insert fields and a relationship.** In the Data tree, **+ Fields** opens the list of the record's fields (filter, a click on a row adds it); **+ Relationship** gives access to the fields of a linked record, here the contact. A click on **+** to the right of a field inserts it at the cursor: in To, in the subject or in the body. Text is typed straight into the message.

![Adding the opportunity's fields](docs/img/et-build-fields.en.png)

3. **Add a condition.** The Condition button opens "Show if all (or any) of the rules are true": a field, an operator, a value. The Then and Else texts are typed afterwards in the block.

![The condition on probability](docs/img/et-build-condition.en.png)

4. **Add a dynamic table.** The Table button asks for the source (the linked records to show as rows), then the columns, the rows (filter, sort), the grouping and totals, and the style.

![The built message: recipient, subject, two paragraphs, condition and table](docs/img/et-build-table.en.png)

5. **Test the result.** The Test tab computes the message with a record's data. With the first opportunity (probability 70), the condition shows the Then text:

![Result with the first opportunity](docs/img/et-build-result.en.png)

With the second one (probability 30), it is the Else text, and the table shows its own rows and its own total:

![Result with the second opportunity](docs/img/et-build-result2.en.png)

## 4. The editor

The editor opens in a window from the Edit button. It has three tabs: **Editor** (you write), **Document** (the template's content as plain text, for advanced use) and **Test** (you see the computed message). The header recalls the name, the record type and the tags, with the interface language and the **No issues** pill (or the list of what is wrong).

![The editor: the data tree on the left, the message on the right](docs/img/crm-editor.en.png)

### 4.1 Recipients, subject and body

The header holds the **To**, **Cc** and **Bcc** recipients (Bcc appears once filled), the **subject** and the body. Each recipient is a freely typed address or a piece of data from the tree (for example the contact's email). The subject accepts text and data. If no "To" recipient is found for a record, the draft is still created and the preview flags it.

### 4.2 The Data tree

On the left, the Data tree offers everything the message can use:

| Group | Content |
| --- | --- |
| The record | Its fields (+ Fields) and the fields of linked records (+ Relationship), over several levels: an opportunity's contact, its owner, its account… |
| Signed-in user | Their fields and relationships, for example for the signature |
| Context | The link to the record, the organization address, today's date |
| Parameters | The values this template asks the user for (see 5) |
| Environment variables | The organization's (secrets excluded), added with + Variables |
| Tables | The template's dynamic tables (see 4.6) |

A click on **+** inserts the data at the cursor. The word **used** shows next to data already present in the message. For an environment variable, the tag is **dynamic** (value read at send time); the "T" button copies the current value as **fixed text**.

### 4.3 Inserting data and its options

An inserted piece of data is a blue tag in the body. A double-click opens its options:

- **Display**: the value, or the field's label.
- **Format**: number (decimals, or a free pattern such as `#,##0.00 €` or `000000`), money (currency, decimals), date, date and time (suggested formats or a free pattern, for example `dd/MM/yyyy`), yes / no (chosen labels).
- **Value if empty**: a replacement text. The template's general setting applies after.

### 4.4 Formatting

The formatting panel collapses into a rail: only one side panel is open at a time.

- **Text**: bold, italic, underline, strikethrough, text and background colors, font, free size in px, superscript, subscript, letter spacing, case. A tag's formatting applies to its whole value.
- **Styles**: 7 ready-made styles (title, subtitle, lead, text, label, note, legal notice) and template styles created from a paragraph.
- **Paragraphs and lists**: line height, spacing before and after, indents, bulleted or numbered lists, sub-lists (Tab and Shift+Tab), patterns (bar, info, success, warning, error, quote) and separators.
- **Layout tables**: insertion (rows × columns), merging and splitting cells, alignment, background, borders, table styles, nested tables.
- **Images**: pasted (Ctrl+V), dropped or chosen. They are built into the message and reduced to 800 px wide (GIFs are kept); PNG, JPEG, GIF and WebP formats. A click on the image sets width, height and text wrapping.
- **Banner**: a 600 px image added at the end of the message, with position and an optional link.
- **Background**: a color and / or an image behind the whole message, with width, minimum height, position, inner margin and visibility from 10 to 100 %.
- **Ready-made blocks**: two columns, three columns, promotion box, footer with legal notices.

### 4.5 If / Else if / Else conditions

The Condition button opens a "Show if all (or any) of the rules are true" window; it inserts a block with a **Then** part, **Else if** parts (the "+ Else if" button) and an **Else** part. Each part is editable text. The preview evaluates Then, then each Else if in order, then Else.

A rule compares a piece of data with a value: `equals`, `is different from`, `is greater than (or equal to)`, `is less than (or equal to)`, `contains`, `does not contain`, `starts with`, `is in the list`, `is not in the list`, `is empty`, `is not empty`. For a table: `has at least one row`, `has no row`. The operators offered depend on the field type (text, number, money, date, choice, yes / no). Several rules combine with **AND** or **OR**.

A comparison with an empty value is false, except `is empty`, `is different from`, `is not in the list` and `does not contain`.

### 4.6 Dynamic tables

A dynamic table shows the rows linked to the record (an account's opportunities, a contact's tasks, an opportunity's products…).

| Tab | Settings |
| --- | --- |
| Source | The rows to show, chosen from a list, and the table's name. Two origins: **Children of the record** (the records linked to the template's record) or **Children of a parent** (the records linked to a record that the template's record points to) |
| Columns | Fields, title, alignment, format and order; fields of a linked record, over **2 levels** at most |
| Rows | **Filter** (same rules as conditions), **sort** on up to 3 criteria, row limit, text or nothing if the table is empty |
| Group | **Grouping** by a field, with subtotals, and a **grand total** |
| Style | 8 ready-made styles, accent color, colored header, borders, bold first column, alternating rows |

Example of "children of a parent": a template on transactions can list the opportunities of the transaction's contact. You pick **Children of a parent**, the lookup field to follow (here the contact), then the opportunities relationship. If that field is empty on the record, the table stays empty and the Test tab says so.

### 4.7 Dynamic links and action buttons

A link has a text and an address made of a series of pieces, **fixed text** or **data**, in the chosen order. Addresses accept only `https`, `http`, `mailto` and `tel`. A link can open in a new tab or be shown as a **button**: background, color, radius, size and full width. A button stays Outlook-compatible.

### 4.8 The Test tab

The Test tab computes the message without sending or saving anything. You choose a record with "Choose from a view…", fill in the template's parameters, then the preview shows recipients, subject and body.

![The Test tab: the test record and the template parameters](docs/img/crm-editor-test.en.png)

Preview limits: calls to external APIs are not run (empty value, flagged); a template field missing from the record is ignored and flagged. The preview is displayed in an isolated area, without scripts.

## 5. Parameters: asking the user for a value

### 5.1 What they are for

A standard message often has a part that changes every time: the offer proposed, the discount granted, a validity date, a personal word. Instead of editing the template each time, you declare a **parameter**. When the user **calls the template** from a record, the picker asks for the value, **checks** it, and the message is written with it: the preview updates as they type.

A parameter's journey takes three steps:

1. **You declare it** on the template (Parameters tab): a name, a type, a rule.
2. **You use it** in the message, like any piece of data (subject, text, condition).
3. **The user fills it in** when calling the template, in the picker's Check step.

The example for this whole part is the template **Opportunité – Proposition personnalisée (paramètres)**, which asks for four values: the offer, the discount, the validity date and a personal message.

### 5.2 Declaring a parameter

On the template's form, the **Parameters** tab lists its parameters: display order, label, key, type and whether it is required.

![The template's Parameters tab: four parameters](docs/img/crm-params-list.en.png)

A click on a parameter opens it; **New Template Parameter** adds one.

![The Formule parameter: a required choice among three options](docs/img/crm-param-form.en.png)

| Setting | Role |
| --- | --- |
| Label | The label shown to the user, for example "Formule" |
| Key | A short name with no space, in lowercase (letters, digits and `_`): `offer`, `discount`. It is what ties the parameter to the message |
| Type | What the user enters (see 5.3) |
| Required | If "Yes", the message is not created while the value is missing |
| Order | The field's place in the picker: 10, 20, 30… |
| Choices | For a choice: the options offered, typed one by one (then Add); to store a value different from the label, type `value\|label` |
| Lines, Min, Max, with time, allowed dates | Depending on the type: text area size, bounds of a number or amount, time of a date, allowed dates |
| Hint | A text shown under the field |

There is no default value: the field starts empty, unless the picker is called with a value (see 7.6).

### 5.3 The types

| Type | Entry | Notes |
| --- | --- | --- |
| Text | One line or an area | Adjustable number of lines |
| Email | Email address | |
| Web address | URL | |
| Phone | Number | |
| Whole number | Integer | Min and max bounds |
| Decimal number | Decimal | Min and max bounds |
| Floating number | Float | Min and max bounds |
| Money | Amount | Min and max bounds |
| Date | Date, with or without time | Allowed dates: any, today or later, after today, today or earlier, before today |
| Choice | One option | Displayed label, stored value |
| Multiple choice | Several options | Check boxes |
| Lookup | A record from a list | See 5.7 |

### 5.4 Using a parameter in the message

In the editor, the template's parameters form a **Parameters** group in the Data tree, with their type and the **used** mention as soon as they appear in the message. You insert them like any piece of data, with **+**.

![The Data tree: the Parameters group, with the four values already used](docs/img/crm-editor.en.png)

In the example, the message subject is "Votre proposition **[Formule]** – **[Sujet]**": the Formule parameter slips into the subject like a field of the record. You can also:

- **insert it in the text**, with a format and a value if empty: "in the **[Formule]** plan";
- **test it in a condition**, with every operator type, including `is empty` and `is not empty` for an unfilled parameter: "If **Message personnel** is not empty, then show the personal message"; "If **Remise (%)** is not empty, then show 'Discount granted: [Remise] %'".

The template's form shows these conditions in its preview: the "Message personnel" block will only show if it is filled, the "Remise accordée" block only if a discount is entered.

![The template preview: conditions that test the parameters](docs/img/crm-form-preview.en.png)

### 5.5 The parameter when the template is called

This is the moment the user clicks the "Email template" button on an opportunity and chooses **Proposition personnalisée (paramètres)**. The picker moves to the **Check** step: the template and its **parameters** on the left, the **message preview** on the right.

**At first, the required values are missing.** The preview does not show the message yet: it says "To show the message: Formule is required · Valable jusqu'au is required", and the **Create the email** button stays greyed out. Under each field, the rule is visible in advance: "The value must be between 0 and 30", "The date must be after today".

![The Check step: required parameters are missing, the message is not shown yet](docs/img/crm-picker-empty.en.png)

**As soon as a value is entered, the message is computed.** Here: the **Pro** plan, a 10 % discount, a validity of 15/12/2026 and a personal message. The subject becomes "Votre proposition **Pro** – KSGA-TEST O1" and the body says "dans la formule **Pro**": the value entered on the left is exactly the one written in the message on the right.

![The Pro plan: the parameter appears in the subject and in the text](docs/img/crm-picker-pro.en.png)

**Changing the value changes the message.** Switching the plan to **Premium**, the subject and the text update with no other action:

![The Premium plan: the preview recomputes right away](docs/img/crm-picker-premium.en.png)

Once everything is filled in, the bottom bar goes from "To continue: … is required" to "A draft is created and opened. Nothing is sent.", and **Create the email** becomes active. The draft contains the message as seen in the preview.

The same entry exists in the editor, in the Test tab (see 4.8): the author sees exactly what the user will see, without creating an email.

### 5.6 The entry rules

The user sees each field's rules in advance, then the entry errors: value out of bounds, forbidden date, empty required field. As long as a rule is not met, the message is not shown and creation is blocked: an email is never created with an invalid value.

### 5.7 The Lookup parameter

A Lookup parameter makes the user **choose a record**: for example an invited colleague or a sponsor contact. You set the list of records offered, a **view** that filters them (empty: all) and the **maximum number** offered (50 by default). The chosen record behaves like the main record: in the Data tree it has its own fields and relationships, and you can insert its name or one of its fields.

### 5.8 The sample templates with parameters

| Template | Parameters |
| --- | --- |
| Opportunité – Proposition personnalisée | Formule (choice, required), discount in % (decimal from 0 to 30), valid until (date after today, required), personal message (4-line text) |
| Contact – Invitation à un événement | Event name (text), date and time (from today), place (choice), number of seats (integer from 1 to 10), invited colleague (contact lookup with job title and email) |
| Compte – Compte rendu de réunion | Meeting date (up to today), summary (6-line text), budget discussed (amount from 0 to 1,000,000), sponsor contact (contact lookup), next step (text) |
| Opportunité – Relance personnalisée | Message tone (friendly or firm), answer wanted before (date after today), callback phone, link to the proposal (web address) |
| Contact – Compte rendu de rendez-vous | Meeting date (up to today), summary of the discussion, company concerned (lookup), budget discussed (amount), next follow-up (date after today), next step |
| Contact – Présentation d’un collègue | Colleague to introduce (lookup, required), reason for the introduction, first meeting proposed (date), way to get in touch (choice) |
| Contact – Relance pour un document | Document name, date wanted back (after today), message tone (choice), link to the document (web address), callback phone |

## 6. A template's mode

The mode, set on the template, decides what the click does in the picker.

| Mode | What the user sees |
| --- | --- |
| **Create** | In the advanced picker, a click on the template creates the draft and opens it right away. If there are parameters to fill in, the Check step is shown first. In the simple picker, the **Create the email** click is still needed |
| **Check and create** (default) | The Check step: parameters, preview and recipients. The Create the email button creates then opens the draft |
| **Check, create and send** | The same Check step, then two buttons: Create the draft only and Create and send. Sending asks for a confirmation: "Send now to n recipient(s)" and **Yes, send** |

For the sending mode:

- if sending is not allowed in Settings (see 9), only the draft is created and the picker says so;
- without a recipient, sending is impossible;
- if sending fails, the draft stays created and the error message is shown;
- at the end, the Done screen announces "Email sent" or "Draft created" with Open the email and Close.

## 7. The "Email template" button

A button is a **command bar action** of a record, for an app (here Sales Hub). It opens the picker on the displayed record, or directly creates the email of one template. Only record types that have templates are offered. Buttons are managed from **Settings**, in the "Email template buttons" section: list (icon, record, app, tags or template, action, rule), Edit, Remove and Add a button.

Each button has its label and its **tags**: the "Customer outreach" button only offers templates carrying the Client tag, "Internal email" those carrying the Interne tag, "Email template" every template. The same record type can therefore carry several buttons, as seen in an opportunity's command bar (part 1).

### 7.1 Creating a button

The add window follows four steps:

1. **Record and app**: the record types that have templates, with their count; the app whose bar is concerned.
2. **Look and content**: label, **tooltip title and subtitle** (shown on hover; empty title: the label), **tags** (free typing separated by `|`, or chips taken from the record's templates; empty: every template), **template** and **action** (see 7.2), **icon**.
3. **Position**: the form's real command bar is shown. You **drag the orange button** to the desired place, or use the arrows.
4. **Access rule** (optional): see 7.4.

![The add button window: tags, template, action and icon](docs/img/et-dialog.en.png)

**Icons.** Three options: the solution's gallery of 22 icons, an **image web resource** (SVG or PNG) of the organization, or the **import of an SVG file** (200 KB at most).

### 7.2 One template and its action

The **Template** list either leaves the choice to the user ("Chosen from the list at each click") or imposes a template. With an imposed template, you choose the **action**:

| Action | What happens on click |
| --- | --- |
| **Create the email and open it** | The draft is created and opened, without going through the picker |
| **Send directly and show the result** | The email is created and **sent without asking for confirmation**, then the result is shown. This requires sending to be allowed in Settings, the email to be created in the CRM and at least one recipient; otherwise a small window opens |
| **Open the picker** | The picker opens on this template, with no list |

If the template has parameters to fill in, a small window asks for them, then the action is performed.

### 7.3 Editing and removing

**Edit** reopens the window: the record and the app are fixed; everything else can change. The parameters the button provides to a template are kept. **Remove** deletes the button.

### 7.4 The access rule

A modern button cannot be hidden or greyed out: it always stays visible. The rule is therefore evaluated **on click**, by a JavaScript function you write: it returns `true` if the template can be opened, otherwise an **error text** shown to the user.

1. Write a function in a JavaScript web resource, with the form context as argument.
2. Choose it in the window (web resource, then the function's full name).
3. The function returns `true` (the action goes on) or a text (the error shown to the user, nothing opens).

Function model offered by the window:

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

### 7.5 Publishing: when do you have to wait?

| What you change | Takes effect |
| --- | --- |
| Tags, template, action, rule | **On the next click**, with no publishing |
| Label, tooltip, icon, position, new button, removal | After **publishing**: 1 to 2 minutes, then reload the app (Ctrl+F5) |

The screen waits for publishing to finish and says so.

### 7.6 Calling the picker from your own code

To write your own rules (a custom button, a form script…), call the picker's function directly: just pass it the record's information.

```javascript
Ksga.EmailTemplate.Selector.open({
    entity: "opportunity",
    id: formContext.data.entity.getId(),
    categories: ["Client"],
    params: { discount: "10" }
});
```

| Information | Role |
| --- | --- |
| `entity` | The record type (required): `contact`, `account`, `opportunity`… |
| `id` | The record's identifier (required) |
| `categories` | Optional: a list of **tags**; only templates carrying one are offered |
| `templateId` | Optional: forces a template, the list is skipped |
| `action` | Optional, with `templateId`: `"open"` (create and open) or `"send"` (send directly) |
| `params` | Optional: parameter values already filled in, by parameter key (see 5.2); the user no longer enters them |

For a form button, `Ksga.EmailTemplate.Selector.openFromForm(PrimaryControl, tags, templateId, paramsJson, ruleWebResource, ruleFunction, action)` takes the form's record: `tags` is a text separated by `|` (`"Client|Offre"`), and `paramsJson` a text like `{"discount":"10","partner":"@parentaccountid"}` where a `@column` value is read from the displayed record. The `ksga_EmailTemplateButton.js` web resource must be loaded on the page.

## 8. Creating an email from a record

The picker opens from the Email template button in the command bar. It receives the displayed record; nothing is hard-coded for a record type. It exists in two forms, chosen in Settings (see 9).

### 8.1 The advanced picker

1. **Choose**: the record's active templates, **grouped by category** and sorted by order, with their description and mode badge ("Creates the email", "Preview, then create", "Preview, create and send"). A search covers name, description and category. If the button carries tags, only the matching templates are offered. If only one is left, it is opened in advance, but nothing is created before a click.
2. **Check**: the template and its parameters on the left, the preview on the right with To, Cc, Bcc and Subject. The preview recomputes on every entry (see 5.5). The bottom bar says what is going to happen.
3. **Done**: the result and the opening of the email.

![The advanced picker on an opportunity: templates grouped by category](docs/img/et-selector.en.png)

![The Check step of a template with parameters, with the message preview](docs/img/et-check.en.png)

### 8.2 The simple picker

A small window: a **drop-down** grouped by category, then, once a template is chosen, its description, its parameters, the recipient ("To") and the action bar. There is no message preview. Buttons with an imposed template and an action always use this small window.

![The simple picker: the chosen template, its parameters and the action bar](docs/img/et-selector-simple.en.png)

### 8.3 What is created

According to the settings (see 9): a Dynamics email activity as a **draft**, linked to the record ("Regarding" field), with the user as sender and the recipients resolved; or an **Outlook draft**. The Dynamics draft opens and the picker closes.

![The draft created in Dynamics](docs/img/et-draft.en.png)

## 9. The app settings (Settings)

The **Settings** entry of the KSGA Email Templates app (the screen is titled "Parameters") is the solution's single place for settings. These settings apply to every template and are not to be confused with a template's parameters (part 5).

![The Settings screen: where to create the email, sending and picker type](docs/img/et-settings.en.png)

| Setting | Effect |
| --- | --- |
| **Where to create the email** | CRM email (draft email activity, default), **Outlook link** (no sign-in to set up, see 10), Outlook draft, or Both (CRM and Outlook draft), the user chooses. With "Both" or "Outlook link", direct creation of a template in Create mode is disabled |
| **Microsoft sign-in** | Single sign-on (default) or sign-in window. This choice concerns the Microsoft Graph connection, not the destination. Shown only for "Outlook draft" and "Both" |
| **Application ID and tenant** | The Microsoft Entra app used for Outlook drafts (see 10) |
| **Allow sending** | General switch, **off by default**. Off, templates in a sending mode only create the draft |
| **Picker type** | **Advanced** (default): list grouped by category, then a check step with preview. **Simple**: small window with a drop-down, no preview (see 8) |
| **Test the connection** | Three checks: app filled in, Microsoft sign-in, Outlook mailbox reachable (right to write drafts) |

Leave sending off in development and test environments. Lower down in the screen, the "Email template buttons" section manages the buttons (part 7).

## 10. Outlook: link or draft

**Outlook link (the simplest).** The "Open in Outlook" button opens a new message in Outlook on the web (work account), already filled in with the recipients, subject and text. No Microsoft Entra registration, tenant or sign-in to set up: the user only needs to be signed in to Microsoft 365 and have an Exchange Online mailbox (a license that includes email). The text is passed as plain text: tables, colors, buttons and images are not carried over.

**Outlook draft (Microsoft Graph).** The Outlook draft is created directly in the user's mailbox, through Microsoft Graph. It needs an app registration in Microsoft Entra, done once:

1. In the Microsoft Entra portal, App registrations, New registration, accounts in this directory, **Single-page application (SPA)** platform.
2. Add as redirect URI the address shown in Settings.
3. API permissions, Microsoft Graph, **delegated**: `Mail.ReadWrite` and `User.Read`. Grant admin consent for the organization.
4. Copy the **application (client) ID** into Settings, with the tenant (`organizations` by default for any work account), save, then test the connection.

The draft opens in Outlook on the web. Images become inline attachments there. This draft is in the Outlook mailbox: it is not a Dynamics email activity and has no "Regarding".

**Sign-in.** With single sign-on, the editor uses the cached token, then a silent sign-in with Dynamics' Microsoft session, and opens a window only if Microsoft requires it. If user consent is forbidden in the tenant, an administrator must grant it once. If third-party cookies are blocked, sign-in goes through the window.

## 11. Creating an email without the interface (Power Automate, plugin)

The solution provides the **`ksga_CreateEmailFromTemplate`** action (a Dataverse Custom API). It creates a template's email for a record, computed the same way as in the picker, and returns the email's identifier. Use it in a Power Automate flow, a plugin or a Web API call.

| Input | Required | Role |
| --- | --- | --- |
| `EntityName` | yes | Logical name of the record type (`contact`) |
| `EntityId` | yes | The record concerned; it becomes the email's "Regarding" |
| `TemplateId` | yes | The template: active and made for this record type |
| `Send` | no (no) | Yes: the email is sent after it is created |
| `Parameters` | no | Parameter values, as JSON: `{"offer":"pro","discount":"10"}` |
| `To`, `Cc`, `Bcc` | no | Addresses separated by `;`, `,` or a new line, added to the email |

The output is `EmailId`.

**Recipients.** The template's recipients are computed first; the `To`, `Cc` and `Bcc` addresses are then added, unless they are already in the email (To, Cc or Bcc, ignoring case). A malformed address makes the call fail before anything is created.

**Parameters.** The keys are the template's parameter keys. A number is written `12.5`, a date `YYYY-MM-DD` (with time: `YYYY-MM-DDThh:mm`), a choice by its value, multiple choices by values separated by `;`, a lookup by the record's identifier. The template's rules apply, and an unknown key is refused.

**Sending.** `Send` = yes really sends, from the mailbox of the calling user. The "Allow sending" setting only concerns the picker: here the caller decides. With no recipient, nothing is created. If sending fails, the draft remains and its identifier is in the error message. The template's mode has no effect.

**Rights.** The action runs with the caller's rights: read the templates, their parameters and the data used, and create emails.

**Power Automate**: the Dataverse action "Perform an unbound action", name `ksga_CreateEmailFromTemplate`, then fill in the inputs.

**C# plugin**:

```csharp
var request = new OrganizationRequest("ksga_CreateEmailFromTemplate")
{
    ["EntityName"] = "contact",
    ["EntityId"] = contactId,
    ["TemplateId"] = templateId,
    ["Send"] = false,
    ["Cc"] = "team@example.com",
    ["Parameters"] = "{\"offer\":\"pro\"}",
};
var emailId = (Guid)service.Execute(request)["EmailId"];
```

**Web API**: `POST /api/data/v9.2/ksga_CreateEmailFromTemplate` with the same names in JSON.

## 12. Copying templates from one environment to another

Did you build your templates in a development environment and want them in test or production? Instead of recreating everything by hand, copy them: the application exports the templates (with their parameters) to a file, which you import into the other environment.

### Export

1. In the **Email Templates** list, select one or more templates. The **Export** button appears in the command bar.

![List with the Export button](docs/img/crm-transfer-list-export.en.png)

2. A window opens on the **Export** tab. Your templates are already ticked; adjust the selection if needed.
3. Click **Copy** or **Download** to get the file.

![Export tab](docs/img/crm-transfer-export.en.png)

### Import

1. Sign in to the destination environment. In the **Email Templates** list, select nothing: the **Import** button appears.

![List with the Import button](docs/img/crm-transfer-list-import.en.png)

2. Choose the file, then click **Analyze**. **Nothing is written at this stage**: the application compares the file with the environment and tells you, for each template and parameter:

| Result | Meaning |
|---|---|
| **Create** | The template does not exist in this environment yet. |
| **Update** | It already exists; the items that change are listed. |
| **Identical** | Nothing to do. |
| **Error** | This template will not be imported (for example, its table does not exist in this environment). |

**Warnings** point out something missing from the environment (a field, a relation, an environment variable, a view). The template is still imported, but check it in the editor afterwards.

![Analysis before import](docs/img/crm-transfer-analysis.en.png)

3. Tick the confirmation box, which names the destination environment, then click **Import**.
4. The log details each step (templates, parameters, active or inactive state). Use **Copy the log** to keep it.

![Import log](docs/img/crm-transfer-log.en.png)

### Good to know

- Importing the same file again simply updates the templates: no duplicates.
- The import **never deletes** anything: a template or parameter missing from the file stays in place.
- A template in error is skipped; the others are imported normally.
- The template's table must exist in the destination environment, and you need the right to create and edit templates.
- The **Export** and **Import** tabs are reachable from both buttons, whichever page you start from.

## 13. Guided examples

The first three examples come from the demo: a shipped template, a fictional record and the message computed by the editor's engine. Addresses are fictional.

### 13.1 Contact: after a phone call

**Template.** Contact – Suite à notre échange téléphonique (category Suivi client, tags Client and Suivi, mode Check and create): a call summary with a table of fixed actions, a **dynamic table** of the contact's open tasks (filter on the open state, sort by due date) and If / Else if / Else conditions that choose the way to call back according to the known contact details (mobile, landline or none).

**Data.** Contact Heriberto Nathan, sales director at Fabrikam, Inc., with a landline and a mobile; two open tasks and one finished task. The signed-in user is Camille Durand.

**Result.**

- To: `heriberto.nathan@fabrikam.example`; Cc: the owner; subject: "Suite à notre échange – Heriberto Nathan".
- The task table only shows the two open tasks, sorted by due date, with date, priority and status formatted.
- Since the contact has a mobile, the condition writes "Je vous rappelle sur votre mobile (+33 6 11 22 33 44)"; for a contact with no mobile or phone, the Else branch asks to share a number by replying to the message.

![The picker on a contact: computed message preview](docs/img/et-ex1.en.png)

### 13.2 Account: quarterly review

**Template.** Compte – Revue trimestrielle des opportunités (category Suivi client, tags Client and Suivi): key figures, opportunities **grouped by status** with subtotals and a grand total, open support requests grouped by priority, and a paragraph that depends on revenue.

**Data.** Account Fabrikam, Inc.: €6,200,000 revenue, 320 employees, in Lyon; three opportunities (one won, two in progress) and three support requests (two open).

**Result.**

- Subject: "Revue trimestrielle – Fabrikam, Inc."; recipient: the primary contact.
- The project table shows the "Won" group (€9,000), the "In progress" group (subtotal €50,500) and the **grand total of €59,500**, amounts and dates in the template's formats.
- Open requests are grouped by priority (High, then Normal); the resolved request is filtered out.
- From €1,000,000 of revenue, the condition adds a biannual steering committee (Trey Research, with €2,400,000, gets it too); below that, this paragraph disappears.

![The picker on an account: grouped opportunities and grand total](docs/img/et-ex2.en.png)

### 13.3 Opportunity: personalized proposal (parameters)

**Template.** Opportunité – Proposition personnalisée (category Offres, tags Client and Offre): four parameters asked from the user, used in the subject, in the text and in conditions on the chosen plan (see part 5).

**Data and values.** Opportunity "10 Airpot XL Coffee Makers for Alpine Ski House" (€54,000, closing 29/01/2027). The user chooses the **Pro** plan, a discount of **10** (between 0 and 30), a validity on 31/12/2026 (after today) and a personal message.

**Result.**

- Subject: "Votre proposition Pro – 10 Airpot XL Coffee Makers for Alpine Ski House"; To: the opportunity's contact.
- The personal message appears under the plan only if it is filled in.
- The "Remise accordée : 10,0 %" block only appears if a discount is entered; the plan's description comes from a condition on the chosen plan.
- A dynamic link button "Valider la proposition" closes the message.

![The picker on an opportunity: prefilled parameters and preview](docs/img/et-ex3.en.png)

### 13.4 Contact: webinar invitation

**Template.** Contact – Invitation à notre prochain webinaire (category Marketing, tags Client and Marketing): a message background, a banner, figure cards (date, time, duration), a four-step agenda, a registration button and a legal notice; a condition adapts one sentence to the contact's job title.

**Result for Heriberto Nathan** (sales director): subject "Heriberto, vous êtes invité(e) à notre webinaire", and the sentence "Pour vous, commercial(e) : une session dédiée aux relances et au suivi du pipeline". A contact with another job title gets another sentence.

![Webinar invitation: banner, cards and agenda](docs/img/et-res1.en.png)

### 13.5 Account: contract renewal

**Template.** Compte – Renouvellement de contrat (category Suivi client, tags Client and Relance): a header band, a **fixed three-option comparison** whose rows each carry an action button, and a dynamic table of ongoing projects, present only if the account has some (the "has at least one row" condition).

**Result for Fabrikam, Inc.**: three options with their buttons, then the two ongoing projects (€32,000 and €18,500) and the grand total of €50,500.

![Renewal: three options with buttons and ongoing projects](docs/img/et-res2.en.png)

### 13.6 Opportunity: closing a lost deal

**Template.** Opportunité – Clôture : affaire perdue (category Clôture, tags Client and Suivi): a courteous message, a **one-click survey** (one button per reason) and a tone that depends on what was at stake.

**Result for "10 Airpot XL Coffee Makers for Alpine Ski House"**: since the stake is high, the message adds "votre retour nous serait particulièrement précieux", then offers the four reasons (price, delays, another supplier, the need changed).

![Lost deal: one-click survey](docs/img/et-res3.en.png)

The bottom of the demo page shows the result of every shipped template, for the chosen record.

## 14. Good to know

### Outlook compatibility

Mail clients only display part of the formatting: the editor writes only what they accept. What degrades cleanly: rounded corners (square in Outlook for Windows), letter case and letter spacing depending on the version. Images pasted into the message do not show in Outlook for Windows: use a hosted image (https address) instead.

### Interface language

The interface of the editor, the picker and the Settings exists in **English, French, Spanish, Portuguese and Italian**. By default it follows the user's language in Dynamics (any other language gives English). The language selector in the top bar remembers the choice. The content of emails is never translated.

### Limits and troubleshooting

| Finding | Explanation and remedy |
| --- | --- |
| The button does not appear, or keeps its old label | Publishing takes 1 to 2 minutes, then reload with Ctrl+F5. Browser caches can delay the change. Tags, template, action and rule apply with no publishing |
| The button is neither hidden nor greyed out | A modern button does not allow it with an access rule: the rule is evaluated on click |
| No email is sent | Sending is off by default (see 9); the template's mode must also be Check, create and send, or the button set to "Send directly" |
| "No recipient" | The address is empty for this record: fill in the record, or add a fixed recipient |
| The draft refuses a recipient | The organization may refuse sending to an unrecognized recipient: the address is attached to a contact, user, lead or account when possible |
| Cannot add a button | Creating a button needs the customize right, and the record must have at least one template |
| The picker lists nothing | No active template for this record, or none carries one of the button's tags |
| The message is not shown, "To show the message: … is required" | A required parameter is not filled in or does not respect its rule (see 5.5) |
| The template is refused at save | It is too large: reduce or replace images |
| A value is missing in the preview | A template field missing from the record is ignored and flagged in the notes |
| Outlook sign-in fails | Check the Entra app (SPA type, redirect URI, delegated permissions) and consent; with third-party cookies blocked, use the sign-in window |

---
title: Brand the decks and reports agents produce
description: Give the decks and reports your agents generate your brand, with a template of palettes, typefaces, logos and assets that every deck wearing it follows.
doc_type: how-to
products: [xtm-one]
personas: [ai-builder, admin]
owner: docs-xtm-one
last_reviewed: 2026-12-28
edition: ee
ee_adds: "The decks and reports your agents make carry your colors, typefaces and logos."
migrated_from:
  - xtm-one:/usage/resources/templates/
---

A template is the design the presentations and reports of your agents wear: a palette for each theme, the heading and body typefaces, the logos drawn on every slide, the assets a deck may place (diagrams, screenshots, partner logos), the layouts it may use, and a few sentences of guidance on how to compose in that brand. Agents find templates by name, kind, aspect ratio, tags and supported themes, so the same request gives everyone on-brand output. This page creates a template, gives it its assets, adds brand packs to the built-in templates, and explains how decks and reports use it; generating decks is in [Presentations](/xtm-one/use/presentations/).

::diagram{id=xtm-one-build-templates-linked}

## Before you start

- Templates are an AI area: the platform runs the Enterprise Edition and AI is switched on. Without the Enterprise Edition, **Add Template** opens the Enterprise Edition notice; with AI switched off, it is dimmed and its tooltip says AI is off.
- Any user can create a private template. Only an administrator can make it **Company-managed template** (shared with all users, editable by administrators only), and choose the platform's **Default Presentation Template** in :menu[Administration > Settings > Platform].
- Sharing a template with a group or with people takes the **Share with groups and people** capability, from a role of one of your groups; see [How access works in XTM One](/xtm-one/concepts/access/).

## How decks use a template

- **A deck stays linked to its template.** The palette, fonts and logos are read from the template every time the deck is drawn, so editing the template restyles every deck wearing it at once. The slides, their text and the images uploaded to the deck belong to the deck: deleting a template leaves its decks intact, in the plain look.
- **You choose it.** **New presentation** asks which template a deck starts in and which of its themes to use. In a chat, when you can see several templates, an agent asked for a presentation without a template named lists yours and asks which one before creating anything. Name one in the request and it does not ask. Ask for a deck without a template, in your own words and language, and the agent creates it in the plain look without asking. Tell the agent to choose and it picks one, then says which template and theme it used.
- **Your usual template is used without a question.** Each person can save a **Usual presentation template** and its **Theme** in their [profile](/xtm-one/use/profile/), or tell an agent "always use the Grand Meridian briefing template, light", which saves the same choice. A new deck asked for in a chat then wears it without asking, and **New presentation** starts on it; a template named in the message still wins, for that deck. With **The template's own theme**, a deck opens in the theme the template's **Deck defaults** set, else dark when the template supports it. When the saved template is deleted or no longer shared with the person, or does not support the saved theme, the agent says so and, when they can see several templates, asks which one to use.
- **Automations use the default.** An assignment, or a chat where the agent cannot ask, uses the platform's default presentation template: the built-in **XTM One Brand Deck** (the **Filigran Brand Deck** on a platform started with `PLATFORM_MODE=copilot`), unless an administrator chose another company template. An automation never reads a person's usual template.
- **Only the design travels.** A template restyles a deck through its palette, fonts, logos and footer pattern; it can never inject styling or scripts into the pages that render it.

The **XTM One Brand Deck** ships with every platform: XTM One's purple palette on dark surfaces, the XTM One logo, and the logos, diagrams and screenshots of the XTM platform as assets. Built-in templates carry the **Built-in** badge and are read-only, because every upgrade rewrites them. To start from it, open it and click **Duplicate** (under **More actions** when the window is narrower than 1280 pixels, with **Export** and **Delete template**): the copy is yours.

## How reports use a template

An executive report wears a template of the **Report** kind, the same way a deck wears a presentation template.

- **A report that names no template wears the platform's brand**: the built-in **XTM One Brand Report**, with a dark navy masthead, the XTM One purple accent, the Geologica and IBM Plex Sans typefaces, and the XTM One logos. On a platform started with `PLATFORM_MODE=copilot`, it is the **Filigran Brand Report**. The **Default Presentation Template** of :menu[Administration > Settings > Platform] applies to decks only.
- **The brand is read when the report is opened**, never stored in it: the viewer, the PDF export and a report written before this brand existed all show it.
- **Name your own template in the request.** An agent passes a template only when you name one, or for a company report template that is not the brand; otherwise it leaves the brand to apply.
- **The report's theme picks the scheme.** A report is light by default, white cards on a light page made for print and PDF, or dark for a screen readout: ask for a dark report to read on screen. The brand report template carries a palette for each, with the masthead dark in both; a template with a single palette is drawn as you designed it, whatever the theme.

The brand report template carries the **Built-in** badge and is read-only, rewritten at every startup: to derive your own report palette, open it and click **Duplicate**.

## Create a template

:::steps
1. Open :menu[Agent Studio > Templates] and click **Add Template**. The **New Template** page opens.
2. Fill **Name**, **Tags** and **Description (optional)**. Agents search templates by name (any part of it), tags, kind, aspect ratio and supported themes, never by semantic search. They read the description in the results: say what the template is for.
3. Choose the **Kind**: **Presentation** for slide decks and pages, **Report** for executive reports. Agents look for a template of the kind they are producing.
4. Fill **Aspect ratio (optional)**, for example `16:9`.
5. For a presentation template, choose the **Themes this template supports**: **Dark**, **Light** or both (both by default, at least one stays on). A deck wearing the template can only use a supported theme.
6. To draft the design instead of typing colors, click **Generate with AI**: write a **Design brief** in plain words, add **Palette hints** (a hex value or a color word each), click **Generate**, judge the live preview, refine with **Refine this result** or start over with **Regenerate from the brief**, then **Apply to form**. Nothing is saved yet.
7. As an administrator, turn on **Company-managed template** to offer it to everyone.
8. Click **Create Template**. The template's page opens.
:::

::screenshot{id=xtm-one-build-templates-design alt="The Overview of the Grand Meridian briefing template: Presentation, 16:9, Light and Company-managed, its dark palette marked Not supported and its navy and brass light palette Supported, and the kind, theme and aspect ratio agents search by."}

## Give it its design and assets

A template's page has three tabs:

| Tab | What it is for |
| --- | --- |
| **Overview** | The description, the palette of each theme marked **Supported** or **Not supported**, the attributes agents search by, the layouts, and how often agents retrieved the template. |
| **Configuration** | The design editor: one palette per supported theme (the first one also carries the fonts), the chart series colors, **Deck defaults** (theme, aspect ratio, transition, title and closing covers), **Header & footer**, **Brand watermark**, **Corner emblem** and the sharing. **Preview the unsaved design** renders a sample deck from what you are editing. The layouts and the agent guidance (`guidance` in **Extra metadata**) are edited as JSON under **Advanced (JSON)**. |
| **Assets** | The files the template brings to a deck. |

On **Configuration**, each color field shows its name above its key (**Background colour**, **Accent colour**, **Series 1**). **Success text**, **Warning text** and **Error text** are darker versions of the three tones, for the places a deck writes them as text (a check mark, a rising figure) when the tone itself is too light to read; left empty, they take the tone. Below **Corner emblem**:

- **Right footer pattern (optional)** replaces the slide number in the footer's right corner, for example `{{page}} · © {{year}}`. `{{page}}` is the slide number on two digits, counted from the first slide after the cover, and `{{year}}` the year the deck is drawn or exported.
- **Emblem size** (**Default size**, or 24 to 96 px) and **Emblem placement** (**In the top margin** or **Level with the slide title**) place the corner emblem.
- **Ink the emblem with the slide accent** draws the mark in the slide's accent color instead of its own colors, so a one-color mark reads on the dark and the light theme.

A template whose **Extra metadata** (under **Advanced (JSON)**) declares the brand cover, `"design": {"cover": "brand"}`, also shows **Cover emblem**, above **Header & footer**: the template's mark drawn faint behind the cover and the closing slide. **Size, % of the slide height** (60 to 140 %), **Cover emblem placement** (**Cropped by the bottom-right corner** or **Inside the right edge**) and **Cover emblem opacity** (3 to 10 %) set it. Left on **Default size** and **Default**, the mark is drawn at 95 % of the slide height, cropped by the bottom-right corner, at 7 %. It is sized on the slide height, so a 16:9 and a 4:3 deck draw it alike.

On **Assets**, click **Upload Assets** and give each file a role and a description:

- The role tells the renderer and the agents what the file is: `logo` (drawn on every slide), `logo_light` (the logo for the light theme), `logo_mark` (the symbol alone, used as watermark and emblem), and `diagram`, `screenshot`, `partner_logo`, `customer_logo` and the other roles of the list for what an agent places on request.
- The description is how an agent picks a file: write what it shows and whether it is drawn for a dark or a light surface.

Replacing a file keeps its identity, so decks that placed it show the new version. SVG files are cleaned of scripts and remote references on upload. **Export** downloads the template with its assets, and **Import** on the Templates page recreates it on another platform.

To build a template around a logo, create it, upload the logo as `logo` on **Assets**, then run **Generate with AI** from **Configuration** with the logo under **Sample colours from a logo**: the palette is sampled from it.

:::example[A Grand Meridian template for the crisis cell's briefings]
The **Crisis briefer** agent drafts the crisis cell's briefing as a deck. Hélène Marchetti, CISO and XTM One administrator, wants it in the Grand Meridian colors rather than the XTM One look. A company-managed template is created by an administrator, so she creates it herself:

| Field | Value |
| --- | --- |
| **Name** | `Grand Meridian briefing` |
| **Tags** | `crisis`, `executive` |
| **Description (optional)** | `Briefings for the crisis cell and the executive committee of Grand Meridian Hotels.` |
| **Kind** | **Presentation** |
| **Aspect ratio (optional)** | `16:9` |
| **Themes this template supports** | **Light** only: the briefings are printed |
| **Generate with AI**, **Design brief** | `A sober light deck for a hotel group's crisis briefings, deep navy and brass, understated, readable when printed.` |
| **Company-managed template** | On |

On **Assets**, she uploads the Grand Meridian logo as `logo_light` and the hotel network map as `diagram`, described `Map of the Grand Meridian hotels in France and Spain, drawn for a light surface`. On **Configuration**, she sets **Right footer pattern (optional)** to `{{page}} · © {{year}} Grand Meridian Hotels`, so every printed page carries its number and the copyright. She then makes it the **Default Presentation Template** in :menu[Administration > Settings > Platform]. The next briefing on Velvet Harbor that **Crisis briefer** generates opens on the Grand Meridian logo and places the hotel map when it lists the exposed hotels.
:::

:::xtm-one[Let an agent design the template]
The built-in **Template Designer** agent creates and refines a template from a conversation: describe the brand, answer its questions, and it writes the palette, the layouts and the guidance, attaches the logos you uploaded to the chat, and renders a preview deck to judge. It cannot read colors out of an image: for that, use **Generate with AI** with **Sample colours from a logo**, then refine with the agent.
:::

## Add brand packs to the built-in templates

A built-in template is read-only: its assets come from brand packs, read when the platform starts. The platform ships its own packs. As an administrator, you can add packs from a GitHub folder, so a built-in template such as the **XTM One Brand Deck** also offers files of your own, kept under version control.

A pack is a folder holding a `manifest.json` next to its files. The manifest names the built-in template it feeds in `container` (`xtm-one-brand` for the **XTM One Brand Deck**), and lists each file with its `role` and its `description`, the same role and description as an upload on **Assets**. A file over 2 MB is skipped.

:::steps
1. In :menu[Tools & Integrations > Integrations], connect a GitHub integration that can read the repository (Contents: Read) and shares its account. An integration where each person uses their own GitHub account is not offered: the folder is read without anyone signed in.
2. Open :menu[Administration > Settings > Platform] and find the **Brand asset source** card.
3. In **GitHub folder**, paste the address of the folder that holds the packs, for example `https://github.com/owner/repository/tree/main/brand-assets`. Each direct sub-folder holding a `manifest.json` is a pack; name it in lower case, digits and hyphens (up to 64 characters), or it is skipped. Without `/tree/`, the root of the repository's default branch is read.
4. Choose the **GitHub integration**, and click **Save**.
:::

Saving downloads the folder and seeds its packs at once; a message counts the packs read and the new or changed files. The folder is read again at every restart, and when you click **Sync now** after a change is merged. A pack whose folder name the platform already ships, or that a folder of `BRAND_ASSETS_EXTRA_DIRS` holds, is not used: the message names it, and the platform keeps its own.

When the folder cannot be read (GitHub unreachable, a token revoked, a path gone), the message gives the reason, and every template keeps the assets it already has. **Clear** stops reading the folder: at the next restart or sync, a picture that only this folder gave a template is removed from it, and from the slides that place it.

A platform engineer can also mount pack folders in the container and name them in `BRAND_ASSETS_EXTRA_DIRS`: see the [Platform mode section of the configuration reference](/reference/xtm-one/configuration/#platform-mode).

## Check that it works

On the template's page, click **Preview**, or **New presentation with this template**: the sample deck shows your palette, fonts and logo. In a chat, ask an agent with **Presentation Generation** for a deck "in the Grand Meridian briefing template": it uses it without asking. Ask an agent with **Report Generation** for a report on Velvet Harbor without naming a template: it opens on the masthead of the **XTM One Brand Report**.

## What's next

- [Presentations](/xtm-one/use/presentations/), to generate, edit and present decks.
- [Share agents and resources](/xtm-one/build/sharing/), to offer a template to a group.
- [Write custom tools](/xtm-one/build/tools/), for the built-in tools that generate files, reports and decks.

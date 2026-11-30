---
title: Block Settings
impact: CRITICAL
impactDescription: Settings define the fields editors fill in for each block. Wrong types or unguarded value shapes produce broken markup or fields that silently never appear in the editor.
tags: settings, setting types, config
---

## Block Settings

Settings are declared in the `settings` array of a block template's config section. Their values are available in the template section through the `settings` variable, with editor content merged over defaults.

### Shared attributes

All setting types accept:

| Attribute            | Description                                                                     | Data Type |
| -------------------- | -------------------------------------------------------------------------------- | --------: |
| `name`               | **Required.** The setting identifier — accesses the value as `settings.<name>` |    String |
| `type`               | **Required.** One of the types below                                            |    String |
| `label` (optional)   | The field label shown in the Canopy editor. Generated from the name if omitted |    String |
| `default` (optional) | The value used until an editor provides one                                     |     Mixed |
| `tab` (optional)     | The editor tab the setting appears under. See [Tabs and groups](#tabs-and-groups) |    String |
| `group` (optional)   | The collapsible group the setting appears in. See [Tabs and groups](#tabs-and-groups) |    String |
| `help` (optional)    | Short hint shown as an info icon (tooltip) next to the field label. See [Help and description](#help-and-description) |    String |
| `description` (optional) | Muted helper text rendered below the input. See [Help and description](#help-and-description) |    String |
| `when` (optional)    | Show the setting only while sibling settings hold given values. See [Conditional settings](#conditional-settings-when) |    Object |
| `required` (optional) | Block saving while the field is empty. See [Validation](#validation) |   Boolean |

A setting with a missing `name`, missing `type`, or unknown `type` is **silently ignored** — no error, the field just never appears.

> **`canopy-fields` flag.** `when`, `required`, the length/pattern constraints, the `range` type, and checkbox `"display": "switch"` are rolling out behind the `canopy-fields` feature flag. They are safe to write today: on sites without the flag, a `range` edits as a `number` input, a switch as a plain checkbox, every `when`-gated setting is shown, and constraints are not enforced — templates keep rendering the same values either way.

### Help and description

Every setting accepts two optional strings that only affect the block edit sheet — neither is available in the template section:

- **`help`** — a short hint shown as an info icon (tooltip) next to the field's label. Use for a one-liner explaining what the field controls.
- **`description`** — muted helper text rendered below the input. Use for longer guidance.

```json
{
    "name": "heading",
    "type": "text",
    "label": "Heading",
    "help": "Shown at the top of the section",
    "description": "Keep it under 60 characters for best results."
}
```

### Tabs and groups

Blocks with many settings can organize them so editors are not shown everything at once. Both attributes are optional and **only affect the editing form** — they change nothing about how values are accessed in the template section (`settings.<name>` stays flat).

- **`tab`** splits the form into tabs. Tabs appear in the order they are first used, and any settings without a `tab` are gathered under a **General** tab. The form only shows tabs when at least one setting declares one.
- **`group`** places **consecutive settings** under a labelled divider. Groups are open by default, and editors can collapse them. Keep grouped settings adjacent in the `settings` array — the grouping is positional.

```json
{
    "title": "Hero",
    "name": "hero",
    "settings": [
        { "name": "title", "type": "text", "tab": "Content" },
        { "name": "description", "type": "textarea", "tab": "Content" },
        { "name": "background", "type": "color", "tab": "Style", "group": "Colors" },
        { "name": "text_color", "type": "color", "tab": "Style", "group": "Colors" },
        { "name": "custom_class", "type": "text", "tab": "Style", "group": "Advanced" }
    ]
}
```

This config gives the block a **Content** tab with two fields, and a **Style** tab where the color settings sit under a **Colors** group and the class setting under an **Advanced** group.

### Conditional settings (`when`)

`when` shows a setting only while its sibling settings hold certain values, so editors only see the fields that apply to the choices they have made. It is a JSON object mapping **sibling setting names** to the value each must hold:

- A single value must match exactly: `{ "layout": "split" }`.
- A **list** means *any of* these values: `{ "layout": ["split", "grid"] }`.
- Several keys must **all** hold (AND): `{ "layout": "split", "show_image": true }`.

```json
{
    "title": "Feature",
    "settings": [
        {
            "name": "layout",
            "type": "radio",
            "options": [{ "value": "stacked" }, { "value": "split" }, { "value": "grid" }],
            "default": "stacked"
        },
        { "name": "show_image", "type": "checkbox", "display": "switch", "default": true },
        { "name": "image", "type": "file", "when": { "layout": ["split", "grid"], "show_image": true } },
        { "name": "image_side", "type": "radio", "options": [{ "value": "left" }, { "value": "right" }], "default": "left", "when": { "layout": "split" } }
    ]
}
```

How values are compared:

- An expected **boolean** compares as a boolean — an unset checkbox counts as `false`, so `{ "show_image": false }` matches a never-touched checkbox.
- Everything else compares **as text**, so `"2"` matches a stored `2`. `null` matches an unset or empty-string value.
- A sibling the editor hasn't touched counts as its **`default`** — give controlling settings a `default` so dependent fields start in the right state.

Rules and pitfalls:

- **`when` only affects the edit form — it does not change what the template receives.** A hidden setting still resolves to its stored value or `default`. Gate the markup with the same condition in the template:

  ```canvas
  {% if settings.layout in ['split', 'grid'] and settings.show_image and settings.image.path %}
    <img src="{{ settings.image.path }}" alt="">
  {% endif %}
  ```

- Keys must name settings **in the same block** (siblings). Conditions are not evaluated across blocks or against a child block's parent.
- Values must be scalars (string, number, boolean, `null`) or lists of scalars. A malformed `when` — an array instead of an object, an empty object, a nested object such as `{ "layout": { "is": "split" } }` — is **silently dropped**, and the setting is always shown.
- A **tab** whose settings are all hidden by their conditions is hidden too.
- Hidden settings are skipped by [validation](#validation) — a `required` field only blocks saving while it is visible.
- Prefer `select`, `radio`, or `checkbox` as the controlling setting; matching on free text is brittle.

### Validation

Settings can declare constraints the editor enforces before a block can be saved. Invalid fields get a red border and a message, the editor's save button is blocked with an "N fields need attention" pill that steps through them, and the save endpoint rejects the same problems server-side.

| Attribute         | Applies to                                  | Description                                                                 | Data Type |
| ----------------- | ------------------------------------------- | --------------------------------------------------------------------------- | --------: |
| `required`        | All types                                   | The field must not be empty (see what counts as empty below)                |   Boolean |
| `min_length`      | `text`, `textarea`, `richtext`, `heading`   | Minimum number of characters                                                |   Integer |
| `max_length`      | `text`, `textarea`, `richtext`, `heading`   | Maximum number of characters. The editor shows a character counter on the label line when focused or near the limit |   Integer |
| `pattern`         | `text`, `textarea`                          | A regular expression the value must match — written **without delimiters**, JavaScript `RegExp` syntax with the `u` flag (e.g. `"^[a-z0-9-]+$"`) |    String |
| `pattern_message` | `text`, `textarea`                          | The error shown when `pattern` fails. Defaults to "<Label> is not in the expected format." |    String |
| `min` / `max`     | `number`, `range`                           | The value must fall within these bounds                                     |    Number |

```json
{ "name": "title", "type": "text", "required": true, "max_length": 60, "default": "Our services" },
{ "name": "summary", "type": "textarea", "min_length": 40, "max_length": 160 },
{ "name": "anchor", "type": "text", "pattern": "^[a-z0-9-]+$", "pattern_message": "Use lowercase letters, numbers and dashes only." },
{ "name": "body", "type": "richtext", "required": true, "max_length": 1200 }
```

What counts as **empty** for `required`:

- `text`, `textarea` — blank or whitespace only.
- `richtext` — no visible text once the HTML is stripped (`<p></p>` is empty).
- `heading` — blank `value` text; the element doesn't count.
- `url` — no `url`, whatever the link text or target.
- `file` — no `path`.
- `entry`, `post` — nothing picked (no `id`, empty `ids`).
- Anything else — `null` or an empty array.

Behaviour worth knowing:

- **Lengths are measured on plain text**: `richtext` without its markup, `heading` on its `value` only. Characters are counted as Unicode code points.
- **Defaults are validated too.** A field the editor never touched is checked using its `default` — a `required` text with the built-in `"New text"` default passes, but `"required": true` with `"default": ""` blocks saving until the editor fills it in. Make sure your defaults satisfy your own constraints.
- `required` errors only appear after a save has been blocked, so a freshly added block isn't covered in red; length, pattern, and bound errors show as soon as the value is invalid.
- Child block settings are validated against their **own** template's constraints.
- `min`/`max` on `entry` and `post` limit how many items can be picked; they are not part of this validation.
- A broken `pattern` never blocks editors — the editor treats an invalid regular expression as passing.
- Constraints are an editor guard, not a template guarantee: blocks saved before a constraint existed (or on sites without the flag) can still hold values that break it, so templates should still handle empty and long values gracefully.

On sites with the flag, the editor also serves JSON Schemas (draft 2020-12) of the config format and of each template's block data at `/admin/canopy/schema` and `/admin/canopy/schema/{template}` — useful for checking a config or block data against the same rules the editor enforces.

### Type reference

#### `text` — single line of plain text

Value: String. Built-in default: `"New text"`. Extra attributes: `placeholder`, plus the [validation](#validation) attributes `min_length`, `max_length`, `pattern`, `pattern_message`.

```canvas
<p>{{ settings.subtitle }}</p>
```

#### `textarea` — multiple lines of plain text

Value: String, empty by default. Extra attributes: `placeholder`, `min_length`, `max_length`, `pattern`, `pattern_message`.

#### `richtext` — formatted text (rich text editor)

Value: **HTML String — always output with the `raw` filter**, otherwise the markup is escaped and shown as literal text. Extra attributes: `placeholder`, `min_length`, `max_length` (counted on the visible text, not the HTML).

```canvas
<div class="prose">{{ settings.body|raw }}</div>
```

#### `select` — dropdown of predefined options

Value: the selected option's `value` as a String. Extra attributes: `options` — an array of objects, each with a `value` and an optional `label`.

```json
{
    "name": "alignment",
    "type": "select",
    "options": [
        { "value": "left", "label": "Left" },
        { "value": "center", "label": "Center" },
        { "value": "right", "label": "Right" }
    ],
    "default": "center"
}
```

```canvas
<div class="text-{{ settings.alignment }}">...</div>
```

#### `radio` — radio buttons

Works exactly like `select`, with the same `options` attribute, but shows every option at once in the editor. Prefer `radio` for 2–4 options an editor should see at a glance; `select` for longer lists.

#### `checkbox` — on/off toggle

Value: Boolean, `false` by default. Extra attributes: `display` — `"checkbox"` (default) or `"switch"`.

`"display": "switch"` renders the setting as a switch toggle instead of a checkbox. It changes only the editor control — the value is still a Boolean. Prefer a switch for settings that turn a feature of the block on or off (show image, autoplay, dark mode); keep a checkbox for agreement-style or list-of-options fields. `checkbox` and `switch` are the only valid `display` values.

```json
{ "name": "show_title", "type": "checkbox", "display": "switch", "label": "Show title", "default": true }
```

```canvas
{% if settings.show_title %}
  <h2>{{ settings.title }}</h2>
{% endif %}
```

#### `file` — file picked from the site's assets

Extra attributes: `accept` — a MIME type filter for the picker (e.g. `application/pdf`, `image/*` style MIME types).

Value: an object —

| Property | Description            | Data Type |
| -------- | ----------------------- | --------: |
| `path`   | The file URL           |    String |
| `name`   | The filename           |    String |
| `type`   | The file's MIME type   |    String |
| `size`   | The file size in bytes |    Number |

```canvas
{% if settings.brochure.path %}
  <a href="{{ settings.brochure.path }}" download>{{ settings.brochure.name }}</a>
{% endif %}
```

#### `url` — link with editable text and target

Extra attributes: `placeholder`.

Value: an object —

| Property | Description                          | Data Type |
| -------- | ------------------------------------ | --------: |
| `url`    | The link URL                        |    String |
| `text`   | The link text                       |    String |
| `target` | The link target, `_self` or `_blank`|    String |

```canvas
<a href="{{ settings.cta.url }}" target="{{ settings.cta.target }}">{{ settings.cta.text }}</a>
```

#### `date` — date picker

Value: formatted date String. Extra attributes: `format` — the date format to store and output, defaults to `Y-m-d`.

#### `color` — color picker

Value: hex color String, `#000000` by default.

```canvas
<section style="background-color: {{ settings.background }}">...</section>
```

#### `heading` — heading with editable text and element

Extra attributes: `elements` — the elements editors can choose from, each with a `value` and an optional `label`. Defaults to `h1` through `h6`. Constrain this when the page structure demands it (e.g. only `h2`/`h3` for mid-page sections). Also accepts `min_length` and `max_length`, applied to the heading text.

Value: an object —

| Property  | Description                    | Data Type |
| --------- | ------------------------------- | --------: |
| `value`   | The heading text               |    String |
| `element` | The HTML element, such as `h2` |    String |

```canvas
<{{ settings.heading.element }}>{{ settings.heading.value }}</{{ settings.heading.element }}>
```

#### `number` — numeric input

Value: Number, `null` by default. Extra attributes: `min`, `max`, `placeholder`. With the `canopy-fields` flag, values outside `min`/`max` block saving.

#### `range` — slider with a number input

A bounded number edited with a slider plus a number input beside it. Use it for values with a natural range — opacity, overlay strength, columns, spacing, image height.

| Attribute | Description                                                   | Data Type |
| --------- | ------------------------------------------------------------- | --------: |
| `min`     | Lowest value. Defaults to `0`                                 |    Number |
| `max`     | Highest value — must be greater than `min`. Defaults to `100` |    Number |
| `step`    | Increment between values, greater than `0`. Defaults to `1` (decimals like `0.1` work) | Number |
| `unit`    | Label shown next to the number input in the editor, e.g. `px`, `%`, `rem`. Defaults to `''` | String |

Value: Number, or `null` when unset — **the built-in default is `null`**, so always give a range a `default` inside its bounds. The editor clamps typed values into `min`..`max`; the save is rejected if a value falls outside them.

`unit` is **display-only**: the template receives the bare number, so append the unit yourself.

```json
{ "name": "overlay", "type": "range", "label": "Overlay opacity", "min": 0, "max": 100, "step": 5, "unit": "%", "default": 40 },
{ "name": "columns", "type": "range", "min": 1, "max": 4, "default": 3 }
```

```canvas
<div class="overlay" style="opacity: {{ settings.overlay / 100 }}"></div>
<div class="grid" style="grid-template-columns: repeat({{ settings.columns }}, minmax(0, 1fr))">...</div>
```

Without the `canopy-fields` flag a `range` edits as a plain `number` input — still bounded by `min`/`max` in the input, same stored value.

#### `list` — repeatable list of text items

Value: Array of Strings, empty by default.

```canvas
<ul>
  {% for item in settings.features %}
    <li>{{ item }}</li>
  {% endfor %}
</ul>
```

#### `media-sources` — media files for HTML5 audio/video

Value: Array of objects, each with a `url` and a `type` (the MIME type). Extra attributes: `placeholder`.

```canvas
<video controls>
  {% for source in settings.video_sources %}
    <source src="{{ source.url }}" type="{{ source.type }}" />
  {% endfor %}
</video>
```

#### `collection` — pick a collection, render all its entries

Lets the editor pick a collection; the template receives the collection **and all of its entries, already hydrated**. Takes only the base attributes (`name`, `type`, `label`, `default`, `help`, `description`, `placeholder`, `tab`, `group`) — `default` may be a collection handle String.

Stored value: the collection handle (String). Resolved value in the template (`settings.<name>`): `null` if nothing is selected or the collection no longer exists, otherwise an object —

| Property  | Description                                  | Data Type |
| --------- | -------------------------------------------- | --------: |
| `id`      | The collection id                            |    String |
| `object`  | Always `"collection"`                        |    String |
| `name`    | The collection name                          |    String |
| `handle`  | The collection handle                        |    String |
| `entries` | All of the collection's entries, presented   |     Array |

Each entry is a presented collection entry — field values accessible by field name (e.g. `entry.title`), plus `id`, `created_at`, `updated_at`.

**Always null-check** — a deleted or unselected collection resolves to `null`:

```canvas
{% if settings.source %}
  {% for entry in settings.source.entries %}{{ entry.title }}{% endfor %}
{% endif %}
```

#### `entry` — pick one or more entries from a collection

Lets the editor pick one or more entries from a collection. Three collection modes and two cardinalities, all driven by config.

**Collection modes:**

- `"collection": "<handle>"` — **hard-declared.** The picker is locked to this collection (no collection dropdown is shown), and at render time this handle always wins over whatever is stored, so stale data can never resolve entries from another collection.
- `"default_collection": "<handle>"` — **pre-selected.** The picker starts on this collection but the editor can switch; switching clears the selected entries. Ignored when `collection` is set.
- Neither — the editor picks the collection first, then the entry.

**Cardinality:**

- `"multiple": false` (default) — single entry select.
- `"multiple": true` — multi entry select; optional `"min"` and `"max"` (Integers) bound the count (the editor enforces `max`).

**Other attributes:**

- `"display_field": "<field name>"` or `["<field>", "<field>"]` — optional, **editor-only.** Picker labels normally show the entry's first non-empty text field; this forces a specific field to be shown while selecting, or — as an array — several fields combined into one label (e.g. `["sku", "title"]` shows both values per entry). Falls back to the default label for entries where the field(s) are empty. It never changes what the template receives.
- `placeholder` — placeholder text for the entry select.

Stored value shapes (what lives in block data):

```json
{ "collection": "<handle>", "id": "<entry id>" }
{ "collection": "<handle>", "ids": ["<entry id>", "..."] }
```

Resolved value in the template (`settings.<name>`):

- **single**: a presented entry — field values by name, e.g. `settings.featured.title` — or `null` when nothing is selected or the entry/collection was deleted.
- **multiple**: an Array of presented entries **in the editor's picked order** (templates can rely on it; deleted entries are silently skipped), or `[]` when empty.

**Always null-check / length-check:**

```canvas
{% if settings.featured %}{{ settings.featured.title }}{% endif %}

{% if settings.related|length > 0 %}
  {% for item in settings.related %}{{ item.title }}{% endfor %}
{% endif %}
```

Full example combining the reference types:

```canvas
{% canopy config %}
{
    "title": "Featured Products",
    "name": "featured_products",
    "settings": [
        { "name": "source", "type": "collection", "label": "Collection",
          "help": "All entries of the chosen collection are rendered." },
        { "name": "featured", "type": "entry", "label": "Featured",
          "collection": "products", "display_field": "sku",
          "description": "Locked to the products collection." },
        { "name": "picked", "type": "entry", "label": "Highlight",
          "default_collection": "products" },
        { "name": "related", "type": "entry", "label": "Related",
          "collection": "products", "multiple": true, "max": 4,
          "display_field": ["sku", "title"] }
    ]
}
{% endcanopy %}
```

Prefer hard-declaring `collection` whenever the block is designed for one specific collection (a "Featured Products" block should lock to `products`); only leave it open when the block is genuinely generic.

#### `blog` — pick a blog

Mirrors `collection`, but for blogs: the editor picks a blog and the template receives the blog **and its posts, already hydrated**. Takes only the base attributes (`name`, `type`, `label`, `default`, `help`, `description`, `tab`, `group`) plus:

| Attribute       | Description                                | Data Type |
| --------------- | ------------------------------------------ | --------: |
| `placeholder`   | Text on the empty option in the picker. Defaults to `''` | String |

```json
{ "name": "source", "type": "blog", "label": "Blog", "placeholder": "Choose a blog" }
```

Stored value: the blog slug (a plain String). Resolved value in the template (`settings.<name>`): `null` if nothing is picked or the slug no longer exists, otherwise **the same shape the `blog()` Canvas module returns**, so existing blog markup ports over unchanged —

| Property       | Description                             | Data Type |
| -------------- | --------------------------------------- | --------: |
| `id`           | The blog id                             |    String |
| `object`       | Always `"blog"`                         |    String |
| `name`         | The blog name                           |    String |
| `slug`         | The blog slug                           |    String |
| `description`  | The blog description                    |    String |
| `uri`          | The blog URI path                       |    String |
| `layout`       | The blog's index layout                 |    String |
| `posts`        | The blog's posts (see the post object below) |     Array |
| `posts_count`  | The number of posts                     |    Number |
| `posts_layout` | The layout used for individual posts    |    String |

**Always null-check** — a deleted or unpicked blog resolves to `null`:

```canvas
{% if settings.source %}
  <h2>{{ settings.source.name }}</h2>
  {% for post in settings.source.posts %}
    <a href="{{ post.slug }}">{{ post.title }}</a>
  {% endfor %}
{% endif %}
```

#### `post` — pick one or more posts

Mirrors `entry`, but for blog posts. Base attributes plus:

| Attribute       | Description                                                                 | Data Type |
| --------------- | --------------------------------------------------------------------------- | --------: |
| `blog`          | **Hard-declares** the blog — hides the blog dropdown and overrides the stored slug at render time, so stale data can never resolve posts from another blog. Defaults to `null` | String |
| `default_blog`  | Pre-selects a blog that the editor can still change. Ignored when `blog` is set. Defaults to `null` | String |
| `multiple`      | Switches to a multi-select; the value moves from `id` to `ids`. Defaults to `false` | Boolean |
| `max`           | Caps selections in `multiple` mode (enforced by the picker). Defaults to `null` | Integer |
| `min`           | Accepted and validated, but **not enforced by the picker** — same as `entry` today. Defaults to `null` | Integer |
| `placeholder`   | Trigger text shown before anything is picked. Defaults to `''`               |    String |

```json
{ "name": "featured", "type": "post", "label": "Featured post", "blog": "news" }
{ "name": "related", "type": "post", "label": "Related", "multiple": true, "max": 3 }
```

Stored value shapes (what lives in block data):

```json
{ "blog": "<slug>", "id": <id> }
{ "blog": "<slug>", "ids": [<id>, <id>] }
```

Resolved value in the template (`settings.<name>`):

- **single**: a post object, or `null` when nothing is picked, the post was deleted, or it is not yet published (see below).
- **multiple**: always an Array **in the editor's picked order** — empty, never `null`.

**Post object properties:**

| Property          | Description                                             | Data Type |
| ----------------- | ------------------------------------------------------- | --------: |
| `id`              | The post id                                             |    Number |
| `blog_id`         | The id of the blog the post belongs to                  |    Number |
| `title`           | The post title                                          |    String |
| `description`     | Short description                                       |    String |
| `content`         | Rich text body — output with the `raw` filter           |    String |
| `slug`            | The **full path** (e.g. `/news/my-post`)                |    String |
| `author`          | Author name                                             |    String |
| `cover_image`     | Cover image URL                                         |    String |
| `seo_title`       | SEO title                                               |    String |
| `seo_description` | SEO description                                         |    String |
| `is_noindex`      | Whether the post is marked `noindex`                    |   Boolean |
| `is_nofollow`     | Whether the post is marked `nofollow`                   |   Boolean |
| `publish_date`    | Publication date — format with `date()`                 |    String |
| `created_at`      | Creation timestamp                                      |    String |
| `updated_at`      | Last update timestamp                                   |    String |

`slug` is the full path, so link to it directly — **never** prefix it with `blog.uri`:

```canvas
{% if settings.featured %}
  <a href="{{ settings.featured.slug }}">{{ settings.featured.title }}</a>
{% endif %}

{% if settings.related|length > 0 %}
  {% for post in settings.related %}
    <a href="{{ post.slug }}">{{ post.title }}</a>
  {% endfor %}
{% endif %}
```

**Behaviour worth knowing:**

- **Scheduled posts split.** Rendering excludes posts with a future `publish_date` (matching `blog()`), but the editor's picker lists them so they can be selected ahead of time. A post scheduled for the future resolves to `null` — or drops out of the array in `multiple` mode — until it publishes. Guard accordingly: a block that looks filled in the editor can render empty.
- **Picker labels are automatic** — the post title, with the publish date as the muted hint. There is no `display_field` equivalent; `entry` needs one because collections have arbitrary fields, posts do not.
- **Order** — posts come back newest-first (`publish_date` descending) in both `blog.posts` and the picker.

Prefer hard-declaring `blog` whenever the block targets one specific blog (a "Latest News" block should lock to `news`); only leave it open when the block is genuinely generic.

#### `form` — pick a form built in the dashboard

Lets the editor pick one of the site's forms, the same way the `collection` type picks a collection. Pair it with the `{% form %}` Canvas tag to render the picked form — together they give editors fully swappable forms inside a block (a "Contact" block whose form the editor can change without touching code).

**Always null-check** — like `collection`, a deleted or unselected form resolves to `null`:

```canvas
{% canopy config %}
{
    "title": "Contact",
    "settings": [
        { "name": "heading", "type": "heading", "default": { "value": "Get in touch", "element": "h2" } },
        { "name": "enquiry", "type": "form", "label": "Form" }
    ]
}
{% endcanopy %}

{% canopy template %}
<section>
  <{{ settings.heading.element }}>{{ settings.heading.value }}</{{ settings.heading.element }}>
  {% if settings.enquiry %}
    {% form settings.enquiry.handle %}
      {# render form.fields — see the form-building skill for the full pattern #}
      <button type="submit">Send</button>
    {% endform %}
  {% endif %}
</section>
{% endcanopy %}
```

When the project has the form-building skill available, use it for the markup inside `{% form %}` — the `form.fields` variable exposes each field's `type`, `name`, `label`, `value`, `errors`, `required`, `placeholder`, and `options`.

### Choosing types

- Single line of copy → `text`; paragraph → `textarea`; formatted body content → `richtext`
- A link or button → `url` (never separate `text` settings for href and label)
- Editor-controlled variants (alignment, theme, columns) → `select`/`radio` with fixed `options`, so editors can't enter invalid values
- Optional sections → `checkbox` (usually `"display": "switch"`) guarding the markup
- A bounded number with a natural range (opacity, spacing, columns, height) → `range` with `min`/`max`/`step`/`unit`; an open-ended number → `number`
- Fields that only matter for some choices (an image only for the split layout, a video URL only when "media: video") → `when` on the dependent settings, plus the same condition in the template
- Copy that must fit the design (card titles, meta descriptions, button labels) → `max_length`; fields the block can't render without → `required`; slugs, anchors, codes → `pattern` with a `pattern_message`
- Images, PDFs, downloads → `file` with an `accept` filter
- Short repeatable items (feature bullets, tags) → `list`
- Anything more structured or shared across pages → a Collection, not block settings; surface it in the block with `collection` (render every entry) or `entry` (editor curates specific entries)
- Editor-curated content from a collection (featured products, related posts) → `entry`, hard-declaring `collection` when the block targets one specific collection
- A whole blog's posts (a news feed section) → `blog`; editor-curated individual posts (a featured post, a hand-picked reading list) → `post`, hard-declaring `blog` when the block targets one specific blog
- An editor-swappable form (contact, enquiry, signup) → `form`, rendered with the `{% form %}` tag
- More than a handful of settings → organize with `tab` (e.g. **Content** / **Style**) and `group` so editors aren't shown everything at once
- Fields that need explanation → a short `help` tooltip on the label, or a longer `description` below the input

This file is the authoritative reference for setting types — only consult the [Canopy Block Settings documentation](https://docs.blutui.com/docs/canopy/canopy-block-settings) for something genuinely not covered here.

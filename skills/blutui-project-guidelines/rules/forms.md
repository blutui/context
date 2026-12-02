---
title: Form Standards
impact: CRITICAL
impactDescription: Strict adherence to Blutui Form Syntax is mandatory. Non-compliant syntax causes silent failures or data submission errors, preventing the form from processing correctly within the ecosystem.
tags: form
---

## Blutui Form standards and examples

### Directory Structure

Ensure your `views` directory is organized as follows:

- `views/`
  - `components/`
    - `form.canvas` (Macro definitions)
  - `forms/`
    - `contact.canvas` (Form implementation)

#### Usage Example (in `views/components/form.canvas`):

```canvas
{% macro input(data) %}
  <input type="{{ data.type }}" name="{{ data.name }}" placeholder="{{ data.placeholder }}" {% if data.required %} required {% endif %} />
{% endmacro %}

{% macro textarea(data) %}
  <textarea name="{{ data.name }}" placeholder="{{ data.placeholder }}" {% if data.required %} required {% endif %}></textarea>
{% endmacro %}

{% macro select(data) %}
  <select name="{{ data.name }}" {% if data.required %} required {% endif %}>
    {% for option in data.options %}
      <option value="{{ option.value }}">{{ option.label }}</option>
    {% endfor %}
  </select>
{% endmacro %}

{% macro errors(data) %}
  {% if data.errors %}
    <ul class="field-errors">
      {% for error in data.errors %}
        <li>{{ error }}</li>
      {% endfor %}
    </ul>
  {% endif %}
{% endmacro %}

{% macro field(data) %}
  <div class="field-wrapper">
    <label>{{ data.label }}</label>
    {% if data.type == 'textarea' %}
      {{ _self.textarea(data) }}
    {% elseif data.type == 'select' %}
      {{ _self.select(data) }}
    {% else %}
      {{ _self.input(data) }}
    {% endif %}
    {{ _self.errors(data) }}
  </div>
{% endmacro %}
```

#### Usage Example (in `views/forms/contact.canvas`):

```canvas
{% import 'components/form' as ui %}

{% form 'contact' %}
  {% for field in form.fields %}
    {{ ui.field(field) }}
  {% endfor %}

  {{ captcha() }}

  <button type="submit" class="">Submit</button>
{% endform %}
```

### Spam Protection (Captcha)

Protect every form with `{{ captcha() }}`, placed inside `{% form %}` just above the submit button.

The honeypot is already handled: `{% form %}` renders the hidden honeypot inputs itself, along with `_form` and the CSRF token.

`captcha()` renders the widget for whichever provider the site has selected under **Settings > Forms** in the dashboard. The same call works for every provider, so templates never change when the provider does:

| Provider (`forms_captcha_provider`) | Widget |
| ----------------------------------- | ------ |
| Google reCAPTCHA v2 (`recaptcha`, the default) | "I'm not a robot" checkbox |
| Google reCAPTCHA v3 (`recaptcha_v3`) | Invisible. A token is fetched on submit and scored against the site's **Minimum score** (default `0.5`) |
| hCaptcha (`hcaptcha`) | Checkbox challenge |
| Cloudflare Turnstile (`turnstile`) | Small, usually non-interactive challenge |
| Friendly Captcha (`friendly_captcha`) | Self-solving proof-of-work puzzle |

Optional named arguments: `theme` (`light`/`dark`), `size` (`normal`/`compact`), `tabindex`, and `callback`, `expired_callback`, `error_callback` (names of global JS functions). These apply to reCAPTCHA v2, hCaptcha and Turnstile. Friendly Captcha only uses `theme`. reCAPTCHA v3 only uses `action` (default `submit`). Unsupported arguments are ignored.

```canvas
{{ captcha(theme = 'dark', size = 'compact') }}
```

**How it behaves:**

- **The secret key turns enforcement on.** Once a secret key is saved, *every* form submission on the site must carry a valid token. A form without `{{ captcha() }}` then fails on every submit. Never leave a form without it on a site that has captcha configured.
- **No site key means an error in the page.** Without a site key, `captcha()` renders an error message where the widget should be. If you don't know whether the site has a provider set up, ask the user before adding it, or tell them to configure it under **Settings > Forms**.
- **reCAPTCHA v3 needs no extra code.** `captcha()` adds a hidden `g-recaptcha-response` input and a submit handler. Don't hand-write `grecaptcha` scripts, `onSubmit` callbacks, form IDs, or `class="g-recaptcha"` buttons.
- **Failed checks** don't save the submission. The visitor is redirected back to the form with their input kept. JSON/`fetch` submissions get a `400` with the message under `errors.captcha`.
- **If the provider is unreachable**, the submission is let through. The honeypot and spam detection still run.

**Never:**

- Add `{{ honeypot_field() }}` inside `{% form %}`. The tag already renders it, so a second copy only duplicates the hidden inputs and their `id`s.
- Use `recaptcha()` or `recaptcha_field()` in new work. They're older aliases of `captcha()`.
- Hard-code a provider's script tag or widget `<div>` (such as `g-recaptcha`, `h-captcha`, `cf-turnstile` or `frc-captcha`). It breaks when the site switches provider, and only `captcha()` follows the dashboard setting.
- Put site keys or secret keys in templates. They live in the dashboard (`settings.forms_recaptcha_key` holds the site key for any provider, despite its name).

### Form Field Constraints

**Allowed field types:**

| Type | Description |
| ---- | ----------- |
| `text` | Single line of text |
| `textarea` | Multi-line plain text |
| `email` | Email address with validation |
| `phone` | Phone number |
| `url` | Web address or link |
| `number` | Numeric value |
| `select` | Dropdown — pick one option |
| `radio` | Choose one option from a visible list |
| `checkbox` | Select multiple options from a list |
| `date` | Calendar date picker |
| `time` | Time of day picker |
| `hidden` | Hidden field not visible to the user |

- Do not use custom field types. If a required type is not in this list, default to `text` and notify the user.
- Always transmit field types to the MCP in lowercase format.

### MCP Workflow

Run `list_forms` first to confirm no form with the same handle exists, then use `create_form` to register the form. Use `list_submissions` or `retrieve_submission` to access submitted data.

Reference: [Link to documentation](https://docs.blutui.com/guides/create-form)

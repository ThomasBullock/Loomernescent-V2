---
name: seed-band
description: Seeds a band into the Loomernescent app via Playwright browser automation. Reads Band Data/{folder}/data.json, maps fields to the /band/new form, uploads images, and verifies creation. Use when the user asks to create a band from a Band Data folder.
disable-model-invocation: true
---

# Seed Band

Automate band creation at `http://localhost:3000/band/new` using the Playwright MCP and a `Band Data/{folder}/data.json` file.

**Prerequisites**: dev server running at `http://localhost:3000`.

**Important**: Playwright MCP uses its **own browser session** — logging into Chrome manually does nothing. Always run Step 3 (login) first. Use the standard MCP tools (`browser_navigate`, `browser_fill_form`, `browser_click`, etc.) — **never** `browser_run_code_unsafe`.

---

## Step 1 — Read and transform data.json

Read `Band Data/{folder}/data.json`. Apply these transforms before touching the browser:

| JSON field                | Form field (`name=`)     | Transform                                                   |
| ------------------------- | ------------------------ | ----------------------------------------------------------- |
| `name`                    | `name`                   | direct                                                      |
| `description`             | `description`            | direct                                                      |
| `personnel`               | `personnel`              | `array.join(", ")`                                          |
| `pastPersonnel`           | `pastPersonnel`          | `array.join(", ")`                                          |
| `labels`                  | `labels`                 | `array.join(", ")`                                          |
| `yearsActive`             | `yearsActive`            | each ISO date → `new Date(d).getUTCFullYear()`, join `", "` |
| `youtubePL`               | `youtubePl`              | direct (note key-case difference)                           |
| `location.address`        | `locationAddress`        | direct (injected via JS — see Step 5)                       |
| `location.coordinates[0]` | `locationLng`            | longitude (injected via JS — see Step 5)                    |
| `location.coordinates[1]` | `locationLat`            | latitude (injected via JS — see Step 5)                     |
| `tags`                    | checkboxes `name="tags"` | tick each matching tag — see Step 6                         |

**Skip entirely**: `vimeoPL`, `spotifyID`, `spotifyURL`, `created`, `photos`, `_id`, `slug`, `author`, `__v`.

---

## Step 2 — Identify images

List files in `Band Data/{folder}/`. Classify by filename:

- **Band image** — file whose name does **not** start with a digit (e.g. `alisons-halo.jpg`). Ignore `data.json`.
- **Gallery images** — files whose names **start with a digit** (e.g. `1-*.webp`, `2-*.jpg`). Sort ascending by numeric prefix.

Construct absolute paths for upload.

---

## Step 3 — Log in as admin

Read credentials from `.env`:

- Email: `motbollox@gmail.com` (admin seed account in `src/seeds/seed-accounts.ts`)
- Password: `SEED_PASSWORD_MOTBOLLOX` if set, else `SEED_DEFAULT_PASSWORD`

```
browser_navigate → http://localhost:3000/auth/login
browser_fill_form → email + password
browser_click → [data-testid="auth.login-form.sign-in-btn"]
browser_wait_for → URL is not /auth/login
```

Then navigate to the form:

```
browser_navigate → http://localhost:3000/band/new
browser_snapshot
```

If still on `/auth/login`, **flag**: seed account missing or wrong password — run `npm run seed:accounts`.

Confirm `[data-testid="bands.add-form.name-input"]` is visible before proceeding.

---

## Step 4 — Fill text fields

Use `browser_fill_form` (or individual `browser_type` calls) for all plain text/textarea fields:

| Target selector                             | Value                                     |
| ------------------------------------------- | ----------------------------------------- |
| `[data-testid="bands.add-form.name-input"]` | transformed `name`                        |
| `textarea[name="description"]`              | `description`                             |
| `input[name="personnel"]`                   | joined personnel                          |
| `input[name="pastPersonnel"]`               | joined pastPersonnel                      |
| `input[name="labels"]`                      | joined labels                             |
| `input[name="yearsActive"]`                 | joined years                              |
| `input[name="youtubePl"]`                   | `youtubePL` value (empty string if blank) |

---

## Step 5 — Inject location (bypass autocomplete)

`band-form.ts` hides `#address` and replaces it with a `gmp-place-autocomplete` web component; `#lng` and `#lat` only populate on user selection. Bypass by injecting values directly:

```js
// browser_evaluate — function body:
() => {
  document.querySelector("#address").value = "LOCATION_ADDRESS";
  document.querySelector("#lng").value = "LOCATION_LNG";
  document.querySelector("#lat").value = "LOCATION_LAT";
};
```

Replace `LOCATION_ADDRESS`, `LOCATION_LNG`, `LOCATION_LAT` with the actual values from the JSON. This works whether or not Google Maps has loaded.

---

## Step 6 — Check tag checkboxes

The form's available tags are:
`Male Vox`, `Female Vox`, `Heavy`, `Creation`, `4AD`, `Melancholy`, `Ethereal`, `Intense`, `Hypnotic`, `Eighties`, `Nineties`, `Noughties`

For each tag in `data.tags`:

- If it matches a form tag, `browser_click` on `input[type="checkbox"][value="{tag}"]`.
- If it does **not** match any form tag, **flag it** as unrecognised (it will be silently dropped on submit).

---

## Step 7 — Upload band image

```
browser_click → input#image (the "Band Image" file input)
browser_file_upload → ["/absolute/path/to/band-image.jpg"]
```

---

## Step 8 — Upload gallery images

```
browser_click → [data-testid="bands.add-form.gallery-input"] (the "Gallery Images" file input)
browser_file_upload → ["/absolute/path/1-image.webp", "/absolute/path/2-image.jpg", ...]
```

Pass all gallery image paths in a single `browser_file_upload` call (sorted by numeric prefix).

---

## Step 9 — Submit

```
browser_click → [data-testid="bands.add-form.submit-btn"]
```

---

## Step 10 — Verify

```
browser_wait_for → URL matches /band/ (not /bands)
browser_snapshot
```

Confirm:

- URL is `/band/{slug}` (not back on the form or `/bands`)
- `[data-testid="bands.detail.name"]` is visible and contains the band name
- No error list (`[data-testid="bands.add-form.error-message"]`) is present

If the form re-renders with errors, capture the error text and **flag** them.

---

## Flags / Known Issues

- **Separate browser**: Playwright MCP ≠ your Chrome. Manual Chrome login is irrelevant — always use Step 3.
- **No unsafe tools**: Do not use `browser_run_code_unsafe`. Use step-by-step MCP tools only.
- **Auth**: `/band/new` is admin-only. If login fails after Step 3, check `.env` passwords and run `npm run seed:accounts`.
- **Location autocomplete**: `#address` is hidden by JS. Always use `browser_evaluate` injection (Step 5) — never try to interact with the `gmp-place-autocomplete` element directly.
- **yearsActive**: JSON stores ISO date strings. Extract year only via `new Date(d).getUTCFullYear()`.
- **Tags whitelist**: Only the 12 hardcoded tags listed above can be ticked. Warn on any tag not in the list.
- **JSON key case**: `youtubePL` (JSON) → `youtubePl` (form `name` attribute). Don't confuse them.
- **Gallery sort**: upload gallery files in ascending numeric-prefix order to preserve intended sequence.

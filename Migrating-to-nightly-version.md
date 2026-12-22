This page is intended to make it easier for users who maintain custom apps/forks to migrate their installations to `develop` branch aka the nightly version. This page assumes that you're on `v17.x.x-dev`

---

### Permission changes can reach sites with custom permissions

When an admin changes the permissions of a DocType, the site keeps its own copy of the rules in Custom DocPerm, and app updates do not change that copy. A standard permission rule now has a **Sync on Migrate** checkbox. When it is ticked, `bench migrate` applies the app's change to that rule on these sites too.

- Migrate applies each change one time, and only the ticks that changed. The admin's other changes stay.
- Migrate does not bring back a rule that the admin removed. It does not replace a rule that the admin added for the same role, level and "If user is the owner".
- To remove a rule from these sites, keep the row and tick **Deleted** and **Sync on Migrate** on it. The row stays in the JSON file only. **Deleted** shows only when **Sync on Migrate** is ticked.
- Rules without the checkbox behave the same as before.

What to change in your app:

- If your app uses a patch such as `execute:frappe.permissions.reset_perms("<DocType>")` to send a permission change, tick **Sync on Migrate** on the rule instead. `reset_perms` removes every change that the admin made.
- Tick **Sync on Migrate** in the same release as the change. A tick in a later release does not reach sites that already have the change. Those sites need a patch.
- In the DocType JSON, the checkboxes are the keys `sync_to_custom_permissions` and `deleted` on a row in `permissions`.

Full guide: [How To Migrate Doctype Changes To Production](https://docs.frappe.io/framework/user/en/guides/deployment/how-to-migrate-doctype-changes-to-production)

Reference: [#48747](https://github.com/frappe/frappe/pull/48747)


### New users get a random ID instead of their email

A new **User** now gets a random ID (`name`), such as `4d4ucasb02`, instead of their email. Administrator, Guest and existing users keep their IDs, so your code has to work with both. A user ID is an identifier, never an address: when you need an address, read the user's email, and when you have an address, look the user up by it.

- Use `get_email_address(user)` or `get_email_addresses(users)` for recipients, `get_mail_sender(user)` for the sender, and `get_user_by_email(email)` to find a user. All are in `frappe.utils`.
- Code that inserts a User and then uses the email as its ID needs `user.name`.
- Site customisations count too: Print Formats, Email Templates, Notifications (messages and conditions), Client and Server Scripts and Webhooks that treat a user ID as an address, such as `{{ doc.owner }}` in an email line or `doc.owner == "jane@example.com"`. Read the email with `frappe.utils.get_email_address(doc.owner)`.
- Users can't be renamed from the UI. An email can't be another user's ID, and an ID can't be another user's email, so when an existing user changes their email, their old address stays their ID and no other user can take it.
- Data Import: Link to User columns take IDs. Emails in them work only for users created before v17. For newer users, put IDs in the file (export User with ID and Email, then look them up); for a few, you can also pick each email's user in the import's Value Mappings.
- Tests: new test users get random IDs too. Set `email_as_user_id_in_tests = True` in `hooks.py` until your tests don't assume ID = email.

Full guide: [User IDs in Frappe v17](https://github.com/frappe/frappe/wiki/User-IDs-in-Frappe-v17)

Reference: [#47933](https://github.com/frappe/frappe/pull/47933)


### `bleach` replaced by `nh3`

If your custom app relies on the `bleach` library, you'll have to add it to your app's dependencies, as this has been replaced by `nh3` in the develop branch. While the actual functionality was backported to v16, the library was left for those that may be reliant on it.


### Stricter `docstatus` validation for non-submittable doctypes

Saving a non-submittable doctype with `docstatus=1` now raises a `DocstatusTransitionError`. If you need to bypass this check, use the new flag:

```python
doc.flags.skip_docstatus_validation = True
doc.save()
```

Reference: [#37009](https://github.com/frappe/frappe/pull/37009)


### Only icons in the Lucide icon set are now supported

If you custom app uses icons belonging to either Font Awesome, Octicons, Espresso (es-), or Timeless icons - they need to be changed to relevant icons in [Lucide](https://lucide.dev). Use the `frappe.utils.icon()` helper method in most places instead of direct `<svg>` tags. 

Reference: [#40571](https://github.com/frappe/frappe/pull/40571)

### `get_label` returns untranslated source labels

`meta.get_label()` (Python) and `frappe.meta.get_label()` (JavaScript) now always return the **untranslated** English source label. Previously, default field labels (`creation`, `owner`, `modified`, …) were translated inside these helpers, while normal DocField labels were not.

Translate at the presentation boundary instead:

```python
# Before — unreliable: default fields were already translated, DocFields were not
label = meta.get_label(fieldname)

# After
label = _(meta.get_label(fieldname), context=doctype)
```

```js
// Before — unreliable for the same reason
const label = frappe.meta.get_label(doctype, fieldname);

// After
const label = __(frappe.meta.get_label(doctype, fieldname), null, doctype);
```

Prefer passing the owning **DocType** as context so per-DocType **Translation** overrides keep working.

If you only store labels for later translation (for example report columns), keep calling `get_label()` without wrapping them.

Default field labels in `DEFAULT_FIELD_LABELS` are marked with `N_()` so gettext still extracts them. `N_` returns the original string and does not look up a translation.

### PKCE is required for public OAuth clients

An **OAuth Client** with `Token Endpoint Auth Method` set to `None` is a public client. It has no client secret, so the authorization code is the only credential in the token exchange. Anyone who intercepts that code can redeem it.

Such a client must now send `code_challenge` and `code_challenge_method` to the authorize endpoint, and the matching `code_verifier` to the token endpoint. A request without a challenge fails at the authorize endpoint:

`{"error": "invalid_request", "description": "Code challenge required."}`

### Report View: group by multiple fields and multiple aggregates

Report View can group by several fields and show several aggregate columns: Count, Sum, Average, and the new Minimum and Maximum. Minimum and Maximum also accept Date, Datetime and Time fields, and "Created On" and "Last Updated On".

The `group_by` key in Report JSON, in user settings and in the `_group_by` URL parameter is now:

```json
{
    "group_by": ["`tabToDo`.`status`"],
    "aggregates": [
        {"aggregate_function": "count"},
        {"aggregate_function": "sum", "aggregate_on": "`tabToDo`.`some_number`"}
    ]
}
```

The old format still loads. No migration is necessary. Reports and links that you save after the upgrade use the new format. If your app supports several major versions, export standard Report Builder reports from the oldest version that you support.

Aggregate columns have the names `_aggregate_column`, `_aggregate_column_1`, `_aggregate_column_2`, and so on. The result is sorted by the first aggregate, descending.

`save_report` rejects group by and aggregate fields from more than one child table. It also rejects an aggregate on a child table field without a group by field from the same child table.

The totals row of Minimum and Maximum columns show the minimum or maximum of the groups, not their sum.

For developers:

- `Report.get_standard_report_order_by()` returns `(order_by, group_by, aggregate_fields)`. `aggregate_fields` maps each column alias to its query field.
- `Report.build_standard_report_columns()` takes `(columns, aggregate_fields, group_by)`.
- `frappe.ui.GroupBy` is rewritten. These properties are removed: `group_by_field`, `group_by_doctype`, `aggregate_function`, `aggregate_on`, `aggregate_on_field`, `aggregate_on_doctype` and the `<select>` elements. These methods are removed: `setup_group_by_area`, `toggle_aggregate_on_field`, `toggle_aggregate_on_field_display`, `get_group_by_field_label`. Use `get_settings()` and `apply_settings()`. `get_settings()` returns the new format.
- `get_group_by_docfield()` needs the column fieldname.

### wkhtmltopdf is removed, every PDF is rendered with Chrome

wkhtmltopdf is no longer used. Prints, email attachments, report PDFs and auto email reports all render with the bundled headless Chromium.

What happens on `bench migrate`:

- Print formats set to wkhtmltopdf, or with no PDF generator, are switched to `chrome`.
- If an app changed the list of PDF generators for Print Format, `chrome` is added to that list. The app's own engines stay.
- The **PDF Generator** field is removed from Print Settings.

What you need to do:

- Run `bench setup-chrome` once on each bench, so the first PDF does not wait for the Chromium download. On a server without internet access, set `chromium_path` in `common_site_config.json` to an installed Chromium or Chrome.
- On Linux, install the libraries Chromium needs if they are missing: `libnss3 libnspr4 libatk1.0-0 libatk-bridge2.0-0 libcups2 libxkbcommon0 libxcomposite1 libxdamage1 libxfixes3 libxrandr2 libgbm1 libasound2 libpango-1.0-0 libcairo2`.
- In your app, change `"pdf_generator": "wkhtmltopdf"` to `"chrome"` in print format JSON files.
- Replace any `import pdfkit` or direct `wkhtmltopdf` call with `frappe.utils.pdf.get_pdf(html, options)`.
- Remove `smart_shrinking` from `get_pdf()` calls. The argument no longer exists.
- Stop calling `frappe.utils.pdf.is_wkhtmltopdf_valid`, `get_wkhtmltopdf_version`, `prepare_options`, `read_options_from_html`, `get_cookie_options`, `inline_private_images` and `cleanup`. They are removed.
- Stop reading `pdf_generator` from Print Settings. A format without a generator uses Chrome.
- In letter head scripts, replace wkhtmltopdf variables read from `document.location.search` with the classes Chrome fills in on every page: `page`, `topage`, `date`, `isodate` and `time`.
- You can remove wkhtmltopdf from your server and CI images.

Reference: [#44253](https://github.com/frappe/frappe/pull/44253)

### File controller split and opt-in File Storage v2

The **File** controller is now split into three classes:

- `file.py`: `File`, the shared base (fields, folders, permissions, naming).
- `file_v1.py`: `FileV1`, the disk-based behaviour from before, moved without changes.
- `file_v2.py`: `FileV2`, the new blob-based storage.

Frappe picks `FileV1` or `FileV2` for each site with the `storage_v2` site config key. It is off by default, so a site keeps the v1 behaviour.

**If you override File:** `override_doctype_class` and `doc_events` for **File** continue to work. Keep your override a subclass of `File`. Frappe puts `FileV1` or `FileV2` between your class and `File`. Disk methods such as `write_file`, `save_file_on_filesystem` and `delete_file_data_content` are now on `FileV1` only, so do not call them on a **File** that can be a `FileV2`.

**If your app stores files somewhere else (for example S3 through `doc_events` or the `write_file` / `delete_file_data_content` hooks):** nothing changes while `storage_v2` is off. When a site turns it on:

- A new **File** links to a **File Blob** in the new `blob` field. Its `file_url` is `/files/<blob>/<filename>` or `/private/files/<blob>/<filename>`.
- The bytes are stored by a storage driver: `local` (default), `s3` or a driver from the `storage_drivers` hook. Do not assume that the bytes are on disk. Use `file_doc.get_content()` to read them. `get_full_path()` raises an error when the driver is not `local`.
- Identical uploads share one **File Blob**. Do not delete or move the bytes of a **File** that has a `blob`. A daily job deletes a blob's bytes when no **File** links to it any more.
- `FileV2` does not call the `write_file` and `delete_file_data_content` hooks.
- `validate_file_url` accepts only `/files/` and `/private/files/` for a **File** with a `blob`. If your app changes `file_url` to another URL, the next save of that **File** fails.

The easiest way to stay compatible is to skip a **File** that has a `blob`. `doc.get("blob")` returns `None` on older versions, so you do not need a version check:

```python
def after_insert(doc, method):
	if doc.get("blob"):  # storage v2 handles these bytes
		return
	...
```

Storage v2 is alpha. Its APIs, URLs and tables can change, so do not build on them yet. See `frappe/storage/SPEC.md` for the design.

Reference: [#42407](https://github.com/frappe/frappe/pull/42407)

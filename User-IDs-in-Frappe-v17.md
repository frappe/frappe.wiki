From v17, new users get a random ID (`name`), like `4d4ucasb02`, instead of their email ([frappe#47933](https://github.com/frappe/frappe/pull/47933), part of [frappe#26189](https://github.com/frappe/frappe/issues/26189)).

- Existing users keep their email as ID. Your code has to work for both.
- Administrator and Guest are unchanged.
- `User.email` holds the address. Only a System Manager can change it.
- Users can't be renamed from the UI any more. A forced `frappe.rename_doc` still works and leaves `User.email` as it is.
- An email can't equal another user's ID, and an ID can't be another user's email. So when an existing user changes their email, their old address stays their ID, and no other user can take it as their email.

**Rule:** a user ID is an identifier, never an address. This covers `name`, `owner`, `modified_by`, `frappe.session.user` and every Link to User. When you need an address, read `User.email`. When you have an address, look the user up by it.

## Helpers (`frappe.utils`)

| helper | returns | available |
|---|---|---|
| `get_email_address(user=None)` | the user's email; `None` if the user doesn't exist | v15+ |
| `get_email_addresses(users, *, enabled=True)` | `set` of emails, leaving out Guest, missing users, users without an email and, by default, disabled users (`enabled=None` keeps them); not aligned with the input | v16.62+ |
| `get_user_display_id(user=None)` | for text shown to people: the email, or the ID for Administrator, Guest and users that no longer exist | v16.62+ |
| `get_user_by_email(email, *, include_standard_users=False, enabled=None)` | the user ID or `None`; strips and lower-cases; leaves out Administrator and Guest unless asked | v16.62+ |
| `get_mail_sender(user=None)` | the sender to pass to `frappe.sendmail` or Communication's `make`: `John Doe <john@example.com>`, or the ID for Administrator and Guest, which `sendmail` and `make` resolve (see below) | v16.62.2+ |
| `frappe.utils.user.get_system_managers(only_email=True)` | system managers' emails | v16.63+ |

Gotcha: `get_email_address(None)` and `get_email_address("")` return the **session user's** email. Guard empty values yourself.

If your app also supports v15, or v16 before 16.62, which don't have these helpers, use:

```python
user = frappe.db.get_value("User", {"email": email})          # get_user_by_email
display = user if user in frappe.STANDARD_USERS else get_email_address(user)   # get_user_display_id
emails = frappe.get_all("User", {"name": ("in", users)}, pluck="email")         # get_email_addresses
sender = None if user in frappe.STANDARD_USERS else get_formatted_email(user)   # get_mail_sender
```

Client side, the session user's email is in `frappe.boot.user.email`, and `frappe.session.user_email` holds it in desk. `frappe.user_info(user)` has `.email` and `.fullname`. `add_user_info` (server) accepts IDs or emails; if a key is one user's ID and another user's email, the ID wins.

## What to use where

| you need | use |
|---|---|
| any address: mail recipient, a stored address field, data sent to another service | `get_email_address(user)` / `get_email_addresses(users)`, for everyone, Administrator included |
| mail sender (`sendmail(sender=...)`, `make(sender=...)`) | `get_mail_sender(user)`, for everyone (see below) |
| text shown to people (comments, messages, logs) | `get_user_display_id(user)` or `get_fullname(user)` |
| user from a typed or received email | `get_user_by_email(email)` |
| permission/ownership checks, `set_user`, `login_as`, realtime `user=`, Link fields | the user ID, unchanged (`set_user` also accepts an email, best effort: it sets the user with that email, or uses the value as given when none has it) |

## Common fixes

```python
# looking a user up by email
frappe.db.exists("User", email)            ->  frappe.db.exists("User", {"email": email})
frappe.get_doc("User", email)              ->  frappe.get_doc("User", get_user_by_email(email))
frappe.local.login_manager.login_as(email) ->  login_as(get_user_by_email(email))

# mailing a user
frappe.sendmail(recipients=doc.owner)      ->  frappe.sendmail(recipients=get_email_address(doc.owner))
frappe.sendmail(recipients=user_ids)       ->  frappe.sendmail(recipients=list(get_email_addresses(user_ids)))

# matching records that store an email against the session user
{"email": frappe.session.user}             ->  {"email": get_email_address()}
{"owner": email}                           ->  {"owner": get_user_by_email(email)}

# creating a user and using it
frappe.get_doc({"doctype": "User", "email": email, ...}).insert()
return email                               ->  user = ....insert(); return user.name
```

- An explicit `"name"` key in the User dict is ignored; autoname wins. If a service user really needs a fixed ID, use `insert(set_name=...)`. A clash on an explicit name raises `DuplicateEntryError` and isn't renamed ([frappe#47949](https://github.com/frappe/frappe/pull/47949)).
- Mail sender: pass `get_mail_sender(user)` (the session user if omitted). For Administrator and Guest it returns the ID: `frappe.sendmail` sends their mail from the outgoing email account, and `make` sends Administrator's as its own email and Guest's from the outgoing account ([frappe#48783](https://github.com/frappe/frappe/pull/48783); before it, `None`, which `make` replaces with the session user's email). Scheduled jobs run as Administrator, so this matters there:

  ```python
  frappe.sendmail(recipients=..., sender=get_mail_sender(), ...)
  ```

  Passing Administrator's email instead sends From `admin@example.com` / `admin@frappe.invalid`, which receivers reject. Don't rely on `sendmail` to drop mail sent as Guest: it goes from the outgoing account. `get_mail_sender`'s result isn't an address to store; a stored address (e.g. `Communication.sender`) uses `get_email_address()`.
- As a recipient, Administrator's placeholder email is unsubscribed once setup is complete, and `.invalid` addresses are skipped. No need to special-case Administrator there.
- Frontend: don't show `session.user` / `user.name` as an email or put it in an email field. Return `email` from your API and use that, or `frappe.boot.user.email`.
- In Comments, `comment_email` is the author's email, not their ID. To match a comment to a user, use `owner`.

## Site customisations

Print Formats, Email Templates, Notifications (messages and conditions), Client and Server Scripts and Webhooks are code too. Look for ones that treat a user ID as an address:

```jinja
{{ doc.owner }}                       ->  {{ frappe.utils.get_email_address(doc.owner) }}
doc.owner == "jane@example.com"       ->  doc.owner == "<Jane's user ID>"
```

Conditions (Notification, Assignment Rule, Workflow) can't read the database, so compare with the user's ID (it's in the User form's URL). Server Scripts can look it up with `frappe.utils.get_user_by_email(email)`.

Templates and server scripts can use the helpers above under the same names, such as `frappe.utils.get_email_address(doc.owner)` and `frappe.utils.get_user_display_id(doc.owner)`. Client scripts can use `frappe.user_info(user).email`. Notification recipients chosen by a User field or the owner already go to the user's email.

## Data Import

Link to User columns take user IDs, such as ToDo `allocated_to` or ERPNext Employee `user_id`. A file with emails in them works only for users created before v17, whose ID is their email. For newer users, put IDs in the file: export User with the ID and Email columns, and look the IDs up by email in your spreadsheet. For a few users, you can instead pick each email's user under "Map To" in the import's Value Mappings table. It has one row per distinct email and no suggestions, and the import waits until every one is mapped.

## Security

When the value in a `{"email": x}` filter comes from a request or webhook payload, make sure `x` is a `str`. A list like `["like", "%"]` becomes a filter operator and matches an arbitrary user. Type-hinted whitelisted arguments (`email: str`) are already validated, and `get_user_by_email` raises on non-strings. Untyped JSON, webhook bodies and client-supplied documents need an explicit `isinstance(x, str)` check.

## Until v18

`frappe.sendmail` replaces recipients and a sender that are exact user IDs with that user's email and logs a deprecation warning. This shim is removed in v18, so fix callers now.

## Tests

Tests give new users random IDs too, like a site does, test records included. If your app's tests still assume ID = email, set this in `hooks.py` until they don't:

```python
email_as_user_id_in_tests = True
```

When any installed app sets it, new test users keep their email as ID across the whole bench. Per user, you can override it either way:

```python
from frappe.core.doctype.user.test_user import test_user

with test_user(roles=["System Manager"], generated_id=True) as user:
    ...  # user.name is random, user.email is the address

with test_user(roles=["System Manager"], email_as_id=True) as user:
    ...  # a user created before v17: user.name == user.email

# or on your own User doc: user.flags.random_id = True / user.flags.email_as_id = True
```

Test records match an existing User by email, so reruns reuse users with random IDs.

Code that runs outside test mode, such as `bench` CLI commands in a subprocess and e2e/UI seed helpers on dev servers, gets random IDs.

### Fixing tests

Examples: [frappe#48056](https://github.com/frappe/frappe/pull/48056), [frappe#48306](https://github.com/frappe/frappe/pull/48306), [frappe#48331](https://github.com/frappe/frappe/pull/48331) (incl. UI tests).

```python
# finding or deleting a test user
frappe.db.exists("User", email)       ->  get_user_by_email(email)
frappe.delete_doc("User", email)      ->  frappe.delete_doc("User", get_user_by_email(email))

# linking to a test user
{"allocated_to": email}               ->  {"allocated_to": user.name}

# helpers that create test users
return email                          ->  return user.name
```

- Pass IDs into every User link: `allocated_to`, `assigned_by`, `owner`, `for_user`, shares, `Has Role.parent`, Dynamic Links. Compare `_seen`, `viewed_by` and similar against IDs.
- Inserting a user whose email already exists now clashes on the email, not the ID:
  - `insert()` raises `UniqueValidationError` (HTTP 417), not `DuplicateEntryError` (409), so `except frappe.DuplicateEntryError` no longer catches it.
  - `insert(ignore_if_duplicate=True)` swallows it and returns an unsaved doc with a random ID that doesn't exist.

  Look the user up by email first, and insert only if it's missing.
- Don't rely on user IDs sorting after `Administrator`. Compare without order.
- `frappe.set_user(email)` can stay as it is.
- UI tests: get the user's ID from its email for User writes, Link values and user forms (frappe's Playwright helper is `Api.user_id(email)`).

## Find candidates

```sh
rg -n 'exists\("User", |get_doc\("User", |get_value\("User", [a-z_.]*email|login_as\(|set_user\(' --type py
rg -n 'recipients=.*(owner|session\.user|\.user\b)' --type py
rg -n 'session\.user' -g '*.{js,ts,vue,html}'
```

Then check each hit: is the value an ID or an address, and does the code use it as the other?

## Examples

[india-compliance#5194](https://github.com/resilient-tech/india-compliance/pull/5194), [lms#3369](https://github.com/frappe/lms/pull/3369), [helpdesk#4080](https://github.com/frappe/helpdesk/pull/4080), [central#772](https://github.com/frappe/central/pull/772), [builder#1101](https://github.com/frappe/builder/pull/1101), [webshop#420](https://github.com/frappe/webshop/pull/420).

---
name: send-files-securely
description: Sends files to people by email as a secure page with an optional password and expiry. Use when the user wants to send, email or share a file or document with someone, has a file too big for email, or asks whether files they sent have been collected.
---

# Send files securely

Uses the GoSendIt tools: `get_account`, `send_files`, `prepare_send`, `list_sends`, `get_send`.

## Steps

1. **Get the details.** You need who it goes to, which files, and a short title. Offer a password for anything private. The page expires after 7 days unless the user says otherwise.
2. **Check with the user.** Read back the email addresses, the files and the expiry, and wait for a yes. Emails go out straight away and cannot be recalled.
3. **Send it.**
   - Files you already have, up to 10MB in total, or files in My Files: use `send_files`.
   - Files on the user's own computer: use `prepare_send` and give them the private page it returns. They add the files there and press Send.
4. **Confirm.** Say who it went to and when it expires. If there is a password, remind the user to give it to the people separately, because it is not in the email.

## Checking a send

Use `list_sends` to find it and `get_send` for detail: which files were collected, how many times and when.

## Rules

- Never add a person the user did not name. If an address looks mistyped, ask.
- If the send is over the plan's limit, say what the limit is and which plan covers it. Do not split files to get round it.
- Deleting a send stops its page working at once and cannot be undone. Ask first.

---
name: manage-my-files
description: Finds, saves and organises files in the user's GoSendIt storage. Use when the user asks to save something to GoSendIt or My Files, find or read a stored file, make a folder, or tidy their stored files.
---

# Manage My Files

Uses the GoSendIt tools: `get_account`, `list_files`, `search_files`, `read_file`, `save_file`, `create_folder`, `delete_file`. My Files comes with the Starter and Business plans.

## Steps

1. If the user names a file, call `search_files`. To look through folders, call `list_files`.
2. Use `read_file` for text files only when the user asks about what is inside.
3. Use `save_file` for something made in the chat, up to 10MB. Say which folder it went into.
4. To send a stored file to someone, follow the send files securely steps.

## Rules

- Before `delete_file`, name the file or folder and wait for a yes. Deleting a folder deletes everything in it and cannot be undone.
- If the account has no storage, say which plans include it rather than trying again.

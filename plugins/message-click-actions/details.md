Double-click a message to act on it without reaching for its toolbar. Double-click **your own** message to edit it; double-click **someone else's** to start a reply. Optionally, delete your own messages with a click while holding a key.

### Settings

- **Double-click your message to edit it**: on by default.
- **Double-click someone else's message to reply**: on by default. The reply is skipped in channels where you can't send.
- **Ping the author when replying**: on by default.
- **Hold a key to double-click**: none by default; choose Shift, Ctrl or Alt to make a plain double-click do nothing, which helps if you often double-click to select words.
- **Delete your messages with a key + click**: off by default. **Delete with** picks the key you hold while you click: Shift, Ctrl, Alt, Ctrl + Shift, Delete or Backspace (Delete and Backspace need MaiCord 0.8.4 or later). Choose a key that double-clicks don't also need, or the first click of the double-click deletes. Backspace also erases text in the message box if it has the cursor; Delete only erases text after the cursor.
- **Ask before deleting**: on by default; MaiCord shows a confirmation first.

It reads the message you click and starts a reply or edit in the composer, or deletes one of your own messages. System messages, local notices and kept deleted messages are left alone. Backspace + click is the key Vencord's plugin uses; here it deletes only your own messages, and asks first unless you turn that off.

Inspired by Vencord's MessageClickActions plugin. Written from scratch for MaiCord; no Vencord code.

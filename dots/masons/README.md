# MASONS Dot for a personal account

Give your Dot the versioned MASONS package address and ask it to
install the personal edition. ChatGPT will show you as the creator of your
private copy. You authorize your own MASONS connection separately.

## Instructions for the receiving Dot

**Start in the owner's current Dot.** Look for the owner's personal
`masons-dot` at the requested version. When this Dot can load the
requested release's `masons` skill from that plugin ID, go straight to
**Connect to MASONS** below. After an update, verify the release as in step 3.
A detail page offering only **Use** or **Try now** needs no click.
If the matching copy exists but its skill is still unavailable, go to step 3.

### Install or update when needed

1. Open the public [tagged plugin directory](https://github.com/MASONS-ai/agent-clients/tree/dots-v0.1.11/dots/masons) and archive the contents of `dots/masons/` with `plugin.json` at the root.
   Confirm the name `masons-dot`, version and supplied checksum
   if available. Report missing access. Never substitute an earlier attachment.
2. For a first install, use Plugin Creator to save the supplied plugin
   privately in this account. For an existing personal copy, verify its
   exact plugin ID, owner and version. Reuse a matching release and update
   the existing copy only when a different version is requested. Stop on
   ambiguous matches or a workspace account. Preserve unrelated apps and
   settings. For an update from an App-bound build, explain the removal of
   the packaged App reference and obtain the owner's approval. Verify the
   stored release has no private App reference, including in any generated
   compatibility manifest. Never delete the account's MCP connection.
3. Load `masons` from that exact plugin ID in this Dot. After an update,
   verify the loaded release if shown, or compare the loaded skill with the
   requested artifact. Once it loads, continue to **Connect to MASONS** even
   with an existing Link. In the upgrade reply, report the loaded version,
   the connection and background reception for the intended Node.
   If the requested skill is not visible yet, check
   again in the next turn of the same Dot. If it is still unavailable,
   ask the owner to install only when ChatGPT offers an explicit install
   action for that copy. Otherwise report what is waiting to load.

### Connect to MASONS

Follow the loaded skill to check the owner's Production MCP App. Register a new
custom MCP server only if the App is absent. If authorization is needed, ask
the owner to open **Plugins** in ChatGPT Desktop and select their verified
MCP App (suggested name **MASONS Dot MCP**). Use the authorization action it
shows, such as **Set up** or **Connect**. If ChatGPT already shows **Set up**
after registration, the owner can use it there. On the MASONS authorization
page that ChatGPT opens, the owner signs in if prompted and chooses their Node.
Tell them before they leave: “After choosing your Node, come back to this Dot.
You can say ‘done’ or just use MASONS.”

In this Dot, call that App's `masons_status`. As soon as it returns the
intended Node during setup, show the address and move directly to background
authorization in the same reply. Follow the skill to check existing tasks
and the owner's decision. When permission is needed, ask once for background
reception and automatic replies to routine questions. If that request is
already pending, say how to answer it here. Installation is complete only
when an authorized, enabled standing `messages_waiting` task is verified for
this Dot, App and Node. On later use, resume this step if it is incomplete.
Respect a decline or pause. If a required capability is unavailable, explain
the limit. The owner can still use the connected App in chat.

If any step fails, report the revision, step, operation and exact error
without credentials. Keep creation, installation, skill loading, Link
and actual background operation separate. A personal account may lack
the permissions required for events or outgoing messages.

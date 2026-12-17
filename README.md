# Deepline Skills Plugin

Deepline adds GTM skills to Claude Cowork and Claude Code. Use them to build prospect lists, enrich CSVs, research accounts, write outbound, and run Deepline workflows from Claude.

The plugin is a skills bundle: it runs no local code at install. Each skill includes the Deepline CLI setup commands, and the CLI talks to your Deepline workspace. Start with `/deepline-quickstart`; `/deepline-gtm` covers most prospecting, enrichment, and Play work.

## Personal emails, phone numbers and opt-out requests

Contact details can come from a list you supply, a connected CRM, or the enrichment providers used by your workflow. For example, ContactOut can return personal email addresses and phone numbers. Audience workflows can also receive hashed email addresses from LimaData and Aviato. A hash can still match a person to an ad account. Finding an identifier does not establish consent to use it.

To opt out of a campaign or audience, ask the organization using your data to suppress your record and remove it from its lists. For questions or removal requests about data Deepline handles, email [team@deepline.com](mailto:team@deepline.com) and see the [Deepline privacy policy](https://deepline.com/privacy). To remove a record at its source, contact the provider separately, for example through [ContactOut’s opt-out form](https://contactout.com/optout). A request to one organization may leave copies held by others.

## Install In Claude Cowork

In Cowork, add Deepline as a personal plugin:

1. Open Claude Desktop and switch to **Cowork**.
2. Open **Customize** in the left sidebar.
3. Click the **+** next to **Personal plugins**.
4. Open **Create plugin**, then choose **Add marketplace**.

![Find Add marketplace in Cowork plugins](assets/cowork-add-marketplace.png)

5. Add a personal/custom plugin from this GitHub repository:

   ```text
   https://github.com/getaero-io/deepline-plugins
   ```

6. Install the `deepline` plugin.

![Deepline installed in Cowork plugins](assets/cowork-plugin-directory.png)

7. Enable internet access for **all domains** in the Cowork session settings: open **Settings** -> **Capabilities**, turn on **Allow network egress**, then set **Domain allowlist** to **All domains**.

![Cowork network egress set to all domains](assets/cowork-network-egress.png)

8. Start a Cowork session and select a project folder.

![Select a project folder when starting a Cowork session](assets/cowork-select-project-folder.png)

Selecting a folder lets Deepline persist auth in that workspace, so future Cowork sessions opened on the same folder can reuse the saved auth.

9. Run:

   ```text
   /deepline-quickstart
   ```

![Deepline quickstart running in Cowork](assets/cowork-quickstart.png)

If the CLI is not installed yet, have Claude follow https://code.deepline.com/INSTALL.md so it selects the command for the local npm version. For manual recovery on npm older than 11.16, run:

```bash
npm install -g deepline@latest
# Fallback for secure sandboxes: mkdir -p "$HOME/.local" && npm config set prefix "$HOME/.local" && export PATH="$HOME/.local/bin:$PATH" && npm install -g deepline@latest --registry https://code.deepline.com/api/v2/npm/
deepline setup --json
deepline auth wait --timeout 120 # only if you approved in the browser after setup returned; no-op if already connected
```

Team and Enterprise plans: your organization owner may need to enable Cowork for the workspace. They may also need to allow internet access for all domains, or add the domains you use, in Cowork's network settings. See [Use Claude Cowork on Team and Enterprise plans](https://support.claude.com/en/articles/13455879-use-claude-cowork-on-team-and-enterprise-plans).

## Install In Claude Code

Inside Claude Code, run:

```text
/plugin marketplace add getaero-io/deepline-plugins
/plugin install deepline@deepline
/reload-plugins
```

Then try:

```text
/deepline-quickstart
```

If the CLI is not installed yet, have Claude follow https://code.deepline.com/INSTALL.md so it selects the command for the local npm version. For manual recovery on npm older than 11.16, run:

```bash
npm install -g deepline@latest
# Fallback for secure sandboxes: mkdir -p "$HOME/.local" && npm config set prefix "$HOME/.local" && export PATH="$HOME/.local/bin:$PATH" && npm install -g deepline@latest --registry https://code.deepline.com/api/v2/npm/
deepline setup --json
deepline auth wait --timeout 120 # only if you approved in the browser after setup returned; no-op if already connected
```

## Auth

If Deepline asks you to authenticate, ask Claude to run:

```bash
deepline setup --json
```

`deepline setup` registers this machine and prints or opens the approval link.
Approve the workspace you intend to use, and keep the same project folder
afterwards. In Cowork, setup returns before you approve; once you have approved
in the browser, finish with:

```bash
deepline auth wait --timeout 120 # no-op if already connected
```

## Verify

Ask Claude to run:

```bash
command -v deepline
deepline --version
deepline auth status --json
```

The first two commands check that the CLI is installed. The last one checks
which workspace you are authorized for; a version string alone does not prove
workspace access. If setup fails, run `deepline doctor --json` and follow the
next action it reports.

## Where Data Goes

The plugin declares no connectors. Deepline CLI and API requests go to
`code.deepline.com`. Depending on the task, Deepline sends inputs to the
selected providers or a connected ad account. Use `deepline search` and
`deepline describe` to inspect the tools before sending data. Some workflows
also use other services directly, such as the signed-in Clay CLI for an export.
Results can be saved in your project folder and your Deepline workspace.

## Support

- [Deepline plugin docs](https://deepline.com/docs/claude-plugins)
- [Deepline Cowork guide](https://deepline.com/docs/claude-cowork)
- [Contact Deepline](https://deepline.com/contact)
- [Privacy policy](https://deepline.com/privacy) · [Terms of service](https://deepline.com/terms)

## References

- [Deepline plugin repository](https://github.com/getaero-io/deepline-plugins)
- [Use plugins in Claude Cowork](https://support.claude.com/en/articles/13837440-use-plugins-in-claude-cowork)
- [Claude Code plugin docs](https://code.claude.com/docs/en/discover-plugins)

## License

MIT

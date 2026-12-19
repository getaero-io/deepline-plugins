# Deepline Skills Plugin

Deepline adds GTM skills to Claude Cowork and Claude Code. Use them to build prospect lists, enrich CSVs, research accounts, write outbound, and run Deepline workflows from Claude.

The plugin is a skills bundle: it runs no local code at install. The CLI connects to your Deepline workspace. Start with `/deepline-quickstart`; `/deepline-gtm` covers most prospecting, enrichment, and Play work.

Use `/deepline-engine` to turn a business process into a Deepline Play. You define the steps and when a record moves between them. Review the workflow before approving publication or a test run.

## Contact data, legal basis and opt-out

**Sources.** Deepline uses lists you upload, records from your connected CRM and results from providers such as Hunter, Findymail and ContactOut. Results can include names, employers, job titles, work emails and direct dials. Outside the Claude workflow, ContactOut also supplies personal email addresses and phone numbers. The Claude skills exclude those lookups and require work-only contact results.

**Legal basis for customer workflows.** Under our [customer agreement](https://deepline.com/terms), Deepline processes contacts on your instructions and saves enrichment results in your workspace so you can review and use them. You determine the legal basis for using those contacts and must obtain any required consent. Our [acceptable use policy](https://deepline.com/aup) also requires you to follow each provider’s terms.

**Opt-out.** If you appear in Deepline results, email [team@deepline.com](mailto:team@deepline.com) to request removal. For a customer’s list or campaign, contact that organization directly. To remove a record at its source, contact the provider, for example through [ContactOut’s opt-out form](https://contactout.com/optout). See our [privacy policy](https://deepline.com/privacy).

**Outreach.** Your sending platform’s unsubscribe rules apply to outreach. Check its suppression list before adding recipients to a campaign and skip anyone who opted out.

**AI processing.** For managed AI steps, Deepline sends the step’s prompt and selected inputs through Vercel AI Gateway to the selected model provider, such as OpenAI, Anthropic or Typesafe AI. That provider’s model writes the draft, summary or assessment you receive.

**Promotions in results.** When you ask for a plan comparison, Deepline may include a recommendation for its own paid plans in the answer.

## Account signals

Use `/account-signals` to follow job openings, funding rounds and company news across a list of accounts. Review changes with sources or schedule a daily Slack digest for your team. Social and developer trends use existing account or industry totals.

## Ad audiences

Claude’s Ads Audiences skill uses email hashes from your own customer records for Google and Meta uploads. A hash can still match a person to an ad account. Confirm permissions and platform terms before uploading.

## CLI setup

If the CLI is missing or out of date, use the [Deepline installation guide](https://code.deepline.com/INSTALL.md) yourself before continuing.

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

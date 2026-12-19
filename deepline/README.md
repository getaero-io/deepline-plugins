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

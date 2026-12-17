# Deepline Skills Plugin

Deepline adds GTM skills to Claude Cowork and Claude Code. Use them to build prospect lists, enrich CSVs, research accounts, write outbound, and run Deepline workflows from Claude.

The plugin is a skills bundle: it runs no local code at install. The CLI connects to your Deepline workspace. Start with `/deepline-quickstart`; `/deepline-gtm` covers most prospecting, enrichment, and Play work.

Use `/deepline-engine` to turn a business process into a Deepline Play. You define the steps and when a record moves between them. Review the workflow before approving publication or a test run.

## Contact data, legal basis and opt-out

**Sources.** Deepline uses lists you upload, records from your connected CRM and results from providers such as Hunter, Findymail and ContactOut. Results can include names, employers, job titles, work emails and direct dials. ContactOut can also return personal email addresses and phone numbers.

**Legal basis for customer workflows.** Under our [customer agreement](https://deepline.com/terms), Deepline processes contacts on your instructions and saves enrichment results in your workspace so you can review and use them. You determine the legal basis for using those contacts and must obtain any required consent. Our [acceptable use policy](https://deepline.com/aup) also requires you to follow each provider’s terms.

**Opt-out.** If you appear in Deepline results, email [team@deepline.com](mailto:team@deepline.com) to request removal. For a customer’s list or campaign, contact that organization directly. To remove a record at its source, contact the provider, for example through [ContactOut’s opt-out form](https://contactout.com/optout). See our [privacy policy](https://deepline.com/privacy).

## Social signals

When enabled, social signals can record who engages with posts on X or LinkedIn or views a connected LinkedIn profile. Deepline saves these events in your workspace and can send your team a Slack digest. **Deepline does not notify the people whose activity it records.** Before enabling signals, confirm you have permission and have given any required notice.

## Ad audiences

Claude’s Ads Audiences skill uses email hashes from your own customer records for Google and Meta uploads. A hash can still match a person to an ad account. Confirm permissions and platform terms before uploading.

## CLI setup

If the CLI is missing or out of date, use the [Deepline installation guide](https://code.deepline.com/INSTALL.md) yourself before continuing.

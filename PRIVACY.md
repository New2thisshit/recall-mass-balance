# Privacy policy: Recall Mass Balance

Last updated: 16 December 2026.

Recall Mass Balance is a Jira app that runs on Atlassian Forge.

**What it reads.** When someone uses the app, it reads the work items of the recalls in that Jira
project: their titles, status, links, comments, attached CSV files, and the display names of the
people who wrote or attached them.

**What it stores.** In Atlassian's Forge storage, for that Jira site only: the recall (lot,
product, quantities, locations, movements, stock counts), work item keys, file names, and the
passage of a comment or pasted text that a person confirmed as evidence. That passage can contain
whatever its author wrote. The app does not store user profiles, names of users or account IDs as
fields of its records.

**What it writes.** Work items, comments, links and attachments in the Jira project, when a person
asks for them, and one comment when a location's work item is closed while its count is open.

**AI.** Find leads and Paste text send the text of comments or of the pasted message to a Claude
model through Atlassian's Forge LLM service. Files are not sent to it. Atlassian's terms apply to
that service.

**What leaves Atlassian.** Nothing is sent by the app. It has no servers of its own, no analytics
and no outside services. If a site admin turns on external MCP access, an assistant the admin
allows can read the same recall figures.

**Logs.** When something fails, the app writes the error to its Forge log so that it can be fixed.
An error can name a work item or a step. The app does not write recall records, comments or pasted
text to the log on purpose. A site admin can turn off the maker's access to the logs at
admin.atlassian.com.

**Deletion.** Remove a recall in the app to delete its stored record. Jira work items stay, because
they belong to the project. After the app is uninstalled, Atlassian keeps its stored data for a
limited time and then deletes it, as described in
[Atlassian's data lifecycle for Forge storage](https://developer.atlassian.com/platform/forge/storage-reference/hosted-storage-data-lifecycle/).

**Contact.** Open an issue in the [public support repository](https://github.com/New2thisshit/recall-mass-balance/issues).
Issues are public, so leave out personal and business data.

# AI Governance Sources: Privacy Policy

## Scope

This policy describes the AI Governance Sources plugin provided by Bossle CPA
for use with compatible AI hosts.

The plugin provides shared research instructions and two source-access paths.
Hosts that use the local MCP tools run the bundled local stdio MCP server. At
startup, it retrieves a release file, source metadata, legal texts and curated
entries over HTTPS from raw.githubusercontent.com/wolfgang-bossle/ai-governance-sources.
It verifies the files and keeps one source commit in memory for its lifetime.
It maintains no persistent source cache.

Other hosts read the legal texts and curated entries bundled with the plugin
with the host's file tools. On these hosts, the plugin does not connect to or
start the MCP server and makes no network requests.

This policy describes the plugin's own data handling. Processing by the AI host
is governed separately by its applicable terms, settings and workspace controls.

## Personal data and purposes

Ask general research questions. Do not submit personal, confidential or
privileged information, including names, contact details, identification numbers
or credentials.

The skill instructs the model to exclude such information from tool inputs and
answers. This is an instruction to the model, not an automated redaction
guarantee. It does not remove information already entered into the conversation.

The local MCP server processes search terms, provision references, language
preferences and pagination values to search and retrieve verified source content.
Its HTTPS requests use fixed source paths. They do not contain tool parameters,
conversation text or answers and do not use a GitHub account or access token.

On other hosts, the host's file tools search and read the bundled files within
the AI host's environment. The skill instructs the host not to retrieve sources
from the web; this is a model instruction, not an automated network filter.

The plugin has no mechanism for collecting your input or answers for Bossle CPA
and does not use them for advertising, profiling or analytics.

## Recipients

On hosts that use the local MCP tools, the AI host sends tool parameters to the
local MCP server and receives source content. On other hosts, the host's file
tools read the bundled files. The host processes the conversation,
tool calls and source content under its applicable privacy terms,
product settings and workspace controls.

On hosts that use the local MCP tools, GitHub receives source-download
requests, their file paths and connection information such as the requesting
IP address and request times. Its processing is described in
the [GitHub General Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).
The local MCP does not send tool inputs or answers to GitHub or Bossle CPA.
On other hosts, the plugin sends no requests to GitHub.

Local operation of the MCP server does not mean that your conversation or the
AI model runs locally.

## Retention

The server processes tool inputs and source results in memory. It does not
persist tool inputs or answers or maintain content logs or a user database.
Downloaded source data is kept only for the lifetime of the server process.
On other hosts, the plugin starts no server and adds no content logging;
conversation records follow the AI host's policies.

The AI host and GitHub may retain data under their respective policies. The
plugin does not control those retention periods. Disabling or removing it does
not itself delete records held by those providers.

## Your controls

You can choose not to use the plugin, disable it or remove it through your AI
host. On hosts that use the local MCP tools, blocking access to
raw.githubusercontent.com prevents a new server process from loading its
sources; an already loaded process keeps its sources until it ends. There is no
offline fallback for a new process. On other hosts, the plugin needs no network
access; if the bundled files cannot be read, the skill reports that limitation.

Use the privacy, data and deletion controls provided by your AI host and, where
applicable, your workspace administrator and GitHub. Conversations, files, tool
records and saved memories may have separate controls.

The plugin provides no tool for deleting records held by your AI host or
GitHub. Bossle CPA cannot delete those records through the plugin.

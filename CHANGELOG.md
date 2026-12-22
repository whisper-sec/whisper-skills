# Changelog

Notable changes to the WhisperGraph skills. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versions follow [semantic versioning](https://semver.org/spec/v2.0.0.html) as defined in
[CONTRIBUTING.md](CONTRIBUTING.md).

A changelog matters more here than in most repositories: once the plugin is listed, updates reach
installed users without them asking, and this is the only place they can see what changed in the
instructions their assistant is following.

## [2.3.1] — 2026-12-22

Codex passes on only the first 8,000 bytes of an installed plugin's skill when the skill is named in full,
and every WhisperGraph skill is longer than that. Content last verified against the live connector on
2026-12-22.

### Changed

- The section that treats everything the graph returns as data, not instruction, now comes first in every
  skill, so it is there even when a client cuts the rest.
- The investigation and bulk triage skills state their main rule near the top: a result with no coverage is
  never reported as clean, and a failed check is unresolved.
- Each skill names its last section up front, so an assistant that received only part of it can tell, and
  read the rest.

## [2.3.0] — 2026-12-22

The playbooks now match how the live server withholds registration contacts, classes threat listings and
reports refusals. Content last verified against the live connector on 2026-12-22.

### Changed

- **The registrar and the registrant are asked for in separate queries.** A registrant organisation,
  contact email or phone number is withheld unless the signed-in account may see it, and a query that
  needs only withheld data comes back with no rows. The skills say "withheld from this account" for that,
  never "no registrant".
- Feed counts leave out listings that do not name the indicator. A shared address that listed domains
  merely resolve to no longer reads as the worst row in a table, and a listing its source has stopped
  publishing is reported as history.
- A report says so when sources list an indicator but cannot be named to this account, when a step was
  refused because of the account's limits, and when a result was too large to return whole.
- A rate limit is retried only when the server says it can succeed. A spent hourly or daily budget stops
  the run and tells the user when it resets.
- The HTTP reference says that a refused API key fails the request, instead of falling back to keyless
  access.
- TLS fingerprints are described as recorded for few addresses, rather than as having nothing to walk.
- Each skill's default prompt names its skill, as OpenAI's authoring guide asks. Without the name, Codex
  often answered straight from the connector's tools.
- Brand protection decodes every punycode look-alike before it reports, with a ready command, so the names
  that render as the brand in a browser are listed first.
- The repository audit scans only zones the repository's owner holds, never the hosting provider's zone.

### Added

- A pattern for the malware files seen on a host, with the filter that keeps ordinary files such as site
  icons out of it.
- The layers the schema notes did not name: files, cell towers, operator-published block locations,
  organisation parents and sanctioned entities.

## [2.2.0] — 2026-12-03

Content last verified against the live connector on 2026-12-03.

### Added

- `whisper-vendor-dependencies`: a vendor list grouped by the DNS, mail, hosting and cloud providers its
  vendors share, with the concentrations ranked, vendors the graph has never seen kept apart, and
  facility and cable findings labelled as network presence rather than hosting.
- `whisper-repo-host-audit`: the hostnames and addresses a repository depends on, who runs each, which
  are flagged, and which DNS records it defines point at a name with no address. It changes no file
  unless asked.
- Brand protection orders each bucket of look-alikes by how they render in the fonts Chrome, Safari and
  Edge paint into the address bar, from an excerpt of the Whisper visual-confusables dataset (CC BY 4.0)
  shipped with the skill. Rendering orders a bucket and never makes a look-alike a finding.

## [2.1.0] — 2026-12-03

The connector's query tool now runs pattern matching only, and every client is given the same tool list.
Content last verified against the live connector on 2026-12-03.

### Changed

- **The skills no longer send procedure calls through the query tool.** It refuses them and names the
  tool to use instead. DNS and registration history, SPF senders, threat context, TLS fingerprints, Tor
  relays, network threat density and URL verdicts now come from the connector's own tool for each, and
  the Cypher patterns that called a procedure point at those tools.
- The investigation playbook routes to the connector's newer investigation tools: attack surface, BGP
  hijack exposure, DNS delegation, threat-actor attribution, vulnerability exposure, URL inspection, and
  company and technology lookups.
- Brand protection builds each takedown package with the connector's takedown tool, takes its watchlist
  from the typosquat report's list of look-alikes the graph has not seen, and says when the split
  between the brand's own registrations and third-party ones could not run.
- A URL is assessed whole, path and apex separately, in a single investigation and in bulk triage.
- The skills read the two newer coverage values. `unassessed`, a host the graph holds that no source
  has judged, is never read as clean and goes with the never-seen rows; `listing-stopped` is reported
  as a past listing. A coverage value the skills do not name is read as unqualified.
- The documentation describes one tool list for every client.

### Added

- Each skill's `agents/openai.yaml` carries a display name, a short description and a default prompt.
  OpenAI refuses an upload whose file lacks them.
- Reading rules for the lookup tools: history horizons, stale registration records, per-layer threat
  coverage and paged results.
- An offline check that fails any procedure call taught in a skill, in a Cypher block or in prose.

## [2.0.0] — 2026-11-24

Everything in the previous release was written against a tool surface that no longer exists. This is a
rewrite, not an edit. Content last verified against the live connector on 2026-11-23.

### Breaking

- **Skills moved from the repository root into `skills/`.** The documented copy command changes from
  `cp -r whisper-skills/whisper-* ~/.claude/skills/` to copying out of `skills/`, and
  `npx skills add whisper-sec/whisper-skills` now does it for you on any client.
- **Removed four tool names that no longer exist on the connector.** The skills previously instructed
  the assistant to call a history tool, a domain-variants tool, and two schema-introspection tools. All
  four are gone; the current surface answers the same questions through the schema tool, the named
  investigation tools, and procedures called inside a query. A first run against the old skills failed.
- **Removed `scripts/format_sweep.py`.** It hand-rolled what a single investigation tool now does
  server-side, and it imposed a Python runtime requirement that no client enforces and several do not
  satisfy. Report formatting moved into the skill body.
- **Removed the sixty-pattern cookbook and the bundled schema dump.** Both were snapshots of a moving
  target and neither was tested. Replaced by a maintained pattern set that CI plans against the live
  graph on every change, and by an instruction to read the schema live.
- **Removed the two contribution tools.** The skills, the subagent and the docs described two connector
  tools that write, one to contribute an indicator and one to send feedback. The connector no longer
  has either, so the instructions about them are gone, and a data problem goes to support.

### Added

- `whisper-bulk-triage`: a fourth skill for a list from a SIEM, EDR or spreadsheet. A pasted list goes to
  the connector's watchlist triage in one call, and results are split into assessed, never-seen and
  check-failed so an unobserved indicator is never counted as clean.
- A Claude Code subagent of the same name, so a large run happens in an isolated context and returns
  only the table.
- `/whisper-setup`: connects the connector, starting from the Claude Connectors Directory listing on
  Claude, or works out why it is not answering.
- Plugin packaging: a Claude Code plugin manifest and marketplace entry, plus an Agent Plugins 1.0.0
  manifest for cross-vendor plugin surfaces.
- ChatGPT and Codex plugin metadata: listing fields, review cases, a commerce declaration and release
  notes under `extensions.com.openai` in `plugin.json`; `mcp.json` declaring the connector with OAuth;
  and `agents/openai.yaml` in each skill naming the connector it calls. `check_manifests.py` holds all of
  it to OpenAI's public-submission limits. Claude Code reads none of these files, so nothing changes
  there.
- CVE IDs and file hashes as indicators, in investigation and in bulk triage.
- Query patterns for mail posture, SPF senders, RPKI ROAs, BGP neighbours and announcement history, DNS
  history, a network's physical presence, URL assessment and threat context, each planned against the
  live graph.
- Coverage semantics throughout. Every skill now reads the coverage fields before reporting a verdict,
  and states plainly that "never seen" is not "clean".
- An identical untrusted-data block in every skill, with a check that fails the build if the copies
  drift apart.
- CI that runs with **no credentials**, so a fork's pull request gets the same verdict a maintainer's
  does: frontmatter validation against the Agent Skills specification, a live check that every tool
  name, resource and workflow slug still exists and that the skills and review cases name only tools
  every client lists, a live check that every Cypher block still plans, a lint that forbids graph
  statistics in prose, link checking, and manifest agreement.
- A nightly drift job that opens an issue when the live surface stops matching the repository.

### Changed

- All three surviving skills rewritten against the current connector: the named investigation tools,
  the schema tool, host identity, documentation on demand, the typed error model, the self-correction
  contract, pagination and parameter binding.
- **The skills call named investigation tools, never a workflow by slug.** Tools such as
  `investigate_indicator`, `find_typosquats` and `triage_watchlist` are on every client's tool list,
  while the generic workflow runner is not on all of them, so a skill that relied on it would break in
  some clients. A workflow with no named tool is out of the skills' reach until the connector adds one.
- Verdicts read against the live coverage vocabulary. A score that could not be computed arrives as
  `UNSCORED` with a null score, never as a zero, and the skills read the coverage qualifier on every row
  before its level.
- Schema claims measured against the live graph rather than repeated from the documentation: a
  variable-length pattern **does** follow a query-time edge and return rows; the threat-listing edge
  carries its first and last sighting and the feed's weight; an address links straight to its country;
  and an ordering comparison on `id()` is refused rather than silently matching nothing.
- `whisper-brand-protection` now calls the connector's typosquat tool instead of a five-step hand-rolled
  sweep, and separates registered from weaponised so a defensive registration is never reported as an
  attack.
- Registrant contact lookups run only when the user asks who registered a domain, and an empty contact
  field is read as withheld, never as "no registrant".
- Skill bodies are client-neutral. Client setup moved to the README and `/whisper-setup`, and no skill
  calls a tool the user did not ask for, a connection probe included.
- Frontmatter reduced to the six fields in the Agent Skills specification. A runtime-specific field
  loads in Claude Code but is rejected outright by claude.ai upload and the Skills API, which would have
  quietly made these Claude-Code-only.
- Every reference to a graph statistic removed from prose, and a lint added to keep it that way.
- `check_cypher.py` no longer fails a block over the contact-data entitlement. The engine qualifies any
  statement that names contact data when the caller lacks that entitlement, and a check without
  credentials never has it. Such a block is still planned and checked, and is listed as needing the
  entitlement to run. Every other advisory still fails the block.

## [1.0.0] — 2026-05-14

Initial release: three skills for threat investigation, Cypher authoring, and brand protection.

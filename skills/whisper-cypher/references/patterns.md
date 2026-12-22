# Patterns, indexed by question

A short, maintained set rather than a long one. Copy the closest pattern and adapt it; values are bound
as parameters, so you can pass them through the `params` argument unchanged.

CI plans every pattern here against the live graph on every change and rejects any that names a label or
edge that does not exist. That means a pattern here is never nonsense. It does **not** mean a pattern
will return useful rows for your particular input: zero rows is a result you still have to interpret.

Blocks fenced `cypher-illustrative` are deliberately wrong and are shown to be recognised, not run.

Some questions are answered by a tool rather than a pattern, because `query` refuses a procedure
`CALL`. Those entries name the tool and say how to read what it returns.

## Contents

- [Who hosts this, and on whose network](#who-hosts-this-and-on-whose-network)
- [What else is on this address](#what-else-is-on-this-address)
- [Which feeds list it, and how recently](#which-feeds-list-it-and-how-recently)
- [Threat context: tags, actors and techniques](#threat-context-tags-actors-and-techniques)
- [Is this URL dangerous](#is-this-url-dangerous)
- [Subdomains](#subdomains)
- [What it resolved to before](#what-it-resolved-to-before)
- [Where does it resolve, geographically](#where-does-it-resolve-geographically)
- [Nameservers and mail servers](#nameservers-and-mail-servers)
- [Mail posture](#mail-posture)
- [Who can send mail as this domain](#who-can-send-mail-as-this-domain)
- [Do two domains share anything](#do-two-domains-share-anything)
- [Batch lookups](#batch-lookups)
- [Routing: neighbours, RPKI and history](#routing-neighbours-rpki-and-history)
- [Physical presence of a network](#physical-presence-of-a-network)
- [Malware files seen on a host](#malware-files-seen-on-a-host)
- [Is this address a Tor exit](#is-this-address-a-tor-exit)
- [Who registered it](#who-registered-it)
- [Patterns that look right and are not](#patterns-that-look-right-and-are-not)

## Who hosts this, and on whose network

The canonical chain, written as separate clauses so a wide hop can be cut with `WITH ... LIMIT`.

```cypher
MATCH (h:HOSTNAME {name: $host})-[:RESOLVES_TO]->(ip:IPV4)
MATCH (ip)-[:ANNOUNCED_BY]->(ap:ANNOUNCED_PREFIX)
MATCH (ap)<-[:ROUTES]-(a:ASN)-[:HAS_NAME]->(n:ASN_NAME)
RETURN ip.name AS ip, ap.name AS prefix, a.name AS asn, n.name AS network
LIMIT 25
```

For the allocated block from the registry rather than the announced one, use `BELONGS_TO` to `PREFIX`.
They answer different questions and often differ.

## What else is on this address

Count before you enumerate: a popular address can host an enormous number of names.

```cypher
MATCH (ip:IPV4 {name: $ip})<-[:RESOLVES_TO]-(h:HOSTNAME)
RETURN count(h) AS cohostedHosts
```

Then, if the count is manageable:

```cypher
MATCH (ip:IPV4 {name: $ip})<-[:RESOLVES_TO]-(h:HOSTNAME)
RETURN h.name AS host
LIMIT 100
```

## Which feeds list it, and how recently

The listing edge carries `firstSeen` and `lastSeen`, as epoch milliseconds, and the feed's `weight`. A
sighting from years ago and one from this morning are different findings.

```cypher
MATCH (ip:IPV4 {name: $ip})-[l:LISTED_IN]->(f:FEED_SOURCE)
RETURN f.name AS feed, l.firstSeen AS firstSeen, l.lastSeen AS lastSeen, l.weight AS weight
ORDER BY l.lastSeen DESC
LIMIT 50
```

Reach the categories by traversing on from the anchored feed, never by scanning the category label:

```cypher
MATCH (ip:IPV4 {name: $ip})-[:LISTED_IN]->(f:FEED_SOURCE)
MATCH (f)-[:BELONGS_TO]->(c:CATEGORY)
RETURN DISTINCT c.name AS category
LIMIT 25
```

For a verdict, rather than a list of listings, use `explain_indicator`: it weighs the feeds and qualifies
the result with its coverage.

## Threat context: tags, actors and techniques

A tool, not a pattern: `get_threat_context` returns the feeds, tags, threat signals, attributed actors
and ATT&CK techniques for one indicator, with its own coverage field.

`found: false` means the graph has no record of the indicator, not that it is clean. `coverage` is
reported per layer: a layer marked `none` or `sparse` holds too little for its empty list to mean
anything. The feed list is unweighted; for a verdict, use `explain_indicator`.

To walk from an anchored host to its attributed actors and their techniques yourself, follow the
attribution edge out of the host. Both edges are computed when you ask, so keep the host anchored. An
empty result here is the sparse actor layer, not "no actor".

```cypher
MATCH (h:HOSTNAME {name: $host})-[:ATTRIBUTED_TO]->(a:ACTOR)
OPTIONAL MATCH (a)-[:USES_TECHNIQUE]->(t:ATTACK_PATTERN)
RETURN a.name AS actor, collect(DISTINCT t.name) AS techniques
LIMIT 25
```

## Is this URL dangerous

A tool, not a pattern. A hostname verdict says nothing about one path under it, and `explain_indicator`
takes the URL itself: it returns `band`, `apexBand` and `pathBand`, and `coverage` with its own
`dataCoverage` and `apexCoverage`. Read the coverage before either band. `inspect_url` writes a full
report on one URL, including the sites that share a phishing-kit path.

## Subdomains

Traverse the hierarchy from the anchored parent. That is indexed and bounded.

```cypher
MATCH (parent:HOSTNAME {name: $apex})<-[:CHILD_OF]-(child:HOSTNAME)
RETURN child.name AS subdomain
LIMIT 200
```

A suffix match also works, but only when the suffix is selective and carries its leading dot. A broad,
common suffix touches a large part of the label and will be slow or refused.

```cypher
MATCH (h:HOSTNAME)
WHERE h.name ENDS WITH $dottedSuffix
RETURN h.name AS host
LIMIT 100
```

## What it resolved to before

`RESOLVES_TO` is today's DNS only. History is a tool, not a pattern: `get_dns_history` returns one row
per record with when it was observed and whether it is current. Pass `direction: "reverse"` for the
names that pointed at an address or name server, and `types` for record types beyond the default
address, alias, name-server and mail records. Read the advisory on the result: it says how far back the
history for that name reaches, and nothing before that date is evidence of absence.

## Where does it resolve, geographically

Anycast, large CDN ranges and carrier NAT frequently have no city. No rows means no data, not a
location: read the owning network's country instead and say which you used.

```cypher
MATCH (h:HOSTNAME {name: $host})-[:RESOLVES_TO]->(ip:IPV4)
OPTIONAL MATCH (ip)-[:LOCATED_IN]->(c:CITY)-[:HAS_COUNTRY]->(co:COUNTRY)
RETURN DISTINCT ip.name AS ip, c.displayName AS city, co.name AS country
LIMIT 50
```

For the country alone, an address has a direct hop:

```cypher
MATCH (ip:IPV4 {name: $ip})-[:HAS_COUNTRY]->(co:COUNTRY)
RETURN co.name AS country
LIMIT 5
```

## Nameservers and mail servers

Both edges point **server → domain**. Written the natural way round, they return nothing.

```cypher
MATCH (d:HOSTNAME {name: $host})<-[:NAMESERVER_FOR]-(ns:HOSTNAME)
RETURN ns.name AS nameserver
LIMIT 25
```

```cypher
MATCH (d:HOSTNAME {name: $host})<-[:MAIL_FOR]-(mx:HOSTNAME)
RETURN mx.name AS mailServer
LIMIT 25
```

## Mail posture

The mail-authentication state of a domain is stored on the hostname itself. `check_email_security`
grades it in a report; this reads the raw values.

Only a covered apex carries these keys: a popular registrable domain with a DMARC record or a DKIM
selector. On any other hostname they are null, and null means not covered, never "none". The `covered`
column says which. `hasDmarc` false is a real answer; a null is not. `hasDkim` false means no selector
was found among those checked, not that the domain never signs its mail. The DMARC and DKIM keys are dated by
`mailAuthValidatedAt`, and the SPF, MTA-STS, TLS-RPT and BIMI keys are observed separately, so the two
sets can be days apart.

```cypher
MATCH (h:HOSTNAME {name: $host})
RETURN h.hasDmarc IS NOT NULL AS covered, h.hasDmarc AS dmarc, h.dmarcPolicy AS dmarcPolicy,
       h.hasDkim AS dkim, h.hasSpf AS spf, h.spfAll AS spfAll, h.hasMtaSts AS mtaSts,
       h.mtaStsMode AS mtaStsMode, h.hasTlsRpt AS tlsRpt, h.hasBimi AS bimi,
       h.mailAuthValidatedAt AS dmarcDkimObservedAt
LIMIT 1
```

## Who can send mail as this domain

A tool, not a pattern: `get_spf_senders` expands the whole SPF chain server-side and returns the
authorised addresses, how many DNS lookups the chain needs, whether it exceeds the lookup limit, any
include it could not resolve, and any loop. An unresolved include is a gap in the answer, not an empty
authorisation.

## Do two domains share anything

The question that is hard to answer anywhere else. Anchor both ends and let the graph meet in the
middle.

```cypher
MATCH (a:HOSTNAME {name: $hostA})-[:RESOLVES_TO]->(ip:IPV4)
MATCH (ip)<-[:RESOLVES_TO]-(b:HOSTNAME {name: $hostB})
RETURN ip.name AS sharedAddress
LIMIT 25
```

```cypher
MATCH (a:HOSTNAME {name: $hostA})<-[:NAMESERVER_FOR]-(ns:HOSTNAME)
MATCH (ns)-[:NAMESERVER_FOR]->(b:HOSTNAME {name: $hostB})
RETURN ns.name AS sharedNameserver
LIMIT 25
```

## Batch lookups

Each unwound element stays an anchored lookup, so a few hundred is fast. For the network owner,
country and band of many names at once, `enrich_indicators` does it in one call.

```cypher
UNWIND $hosts AS host
MATCH (h:HOSTNAME {name: host})-[:RESOLVES_TO]->(ip:IPV4)
RETURN host, collect(DISTINCT ip.name) AS addresses
LIMIT 500
```

## Routing: neighbours, RPKI and history

BGP adjacency is symmetric, so match it without a direction.

```cypher
MATCH (a:ASN {name: $asn})-[:BGP_NEIGHBOR]-(n:ASN)
RETURN n.name AS neighbour
LIMIT 100
```

Which origins RPKI authorises for a prefix. The same edges also carry IRR route objects, so keep the
`authSource` filter for true ROAs.

```cypher
MATCH (r:ROA)-[:ROA_AUTHORIZES_PREFIX]->(p:ANNOUNCED_PREFIX {name: $prefix})
WHERE r.authSource = "rpki-roa"
RETURN r.asn AS authorisedOrigin, r.maxLength AS maxLength, r.trustAnchor AS trustAnchor,
       r.validUntil AS validUntil
LIMIT 25
```

Who announced a prefix over time is a tool, not a pattern: `check_route_health`, given the prefix rather
than the network, reports the origin history with the rest of the routing picture. Given a network, it
skips the steps scoped to one prefix and says so.

A multi-origin conflict is what a hijack looks like and also what legitimate anycast looks like. Report
the conflict; do not report a hijack. The conflict edge points at every origin of the prefix, the
anchored network included, so filter that one out.

```cypher
MATCH (a:ASN {name: $asn})-[:ROUTES]->(ap:ANNOUNCED_PREFIX)
MATCH (ap)-[:CONFLICTS_WITH]->(other:ASN)
WHERE other.name <> $asn
RETURN ap.name AS prefix, other.name AS conflictingAsn
LIMIT 100
```

## Physical presence of a network

Where a network is present, and which exchanges it joins. Presence is not hosting: an address announced
by a network says nothing about which of its buildings serves it. `map_physical_dependencies` does the
whole walk from a domain.

```cypher
MATCH (a:ASN {name: $asn})-[:AS_PRESENT_AT]->(f:FACILITY)
RETURN f.name AS facility, f.city AS city, f.countryCode AS country
LIMIT 100
```

```cypher
MATCH (a:ASN {name: $asn})-[:IX_MEMBER]->(ix:INTERNET_EXCHANGE)
RETURN ix.name AS exchange
LIMIT 100
```

## Malware files seen on a host

Files that malware researchers collected from a host. Keep the `rel` filter: the same edge also joins a
host to ordinary files such as its site icon, which are not malware. Each edge carries the `url` the file
was seen at, with its own `firstSeen` and `lastSeen` in epoch milliseconds: an old sighting is history,
not a current finding.

```cypher
MATCH (h:HOSTNAME {name: $host})-[seen:HAS_FILE]->(f:FILE)
WHERE seen.rel = "payload"
RETURN f.name AS file, f.fileType AS type, f.families AS families, seen.url AS url,
       seen.lastSeen AS lastSeen
ORDER BY seen.lastSeen DESC
LIMIT 50
```

A code host, file-sharing service or content network collects many of these from its users, and one
tenant's file does not condemn the host: report the URL, not the apex. No rows means no malware file
is on record, not that the host is clean. For a verdict on a hash, use `explain_indicator`.

## Is this address a Tor exit

```cypher
MATCH (ip:IPV4 {name: $ip})-[:OPERATES_EXIT_NODE]->(r:TOR_RELAY)
RETURN r.name AS relay
LIMIT 25
```

Descriptive, not accusatory. A Tor exit is a Tor exit; whether that matters is your organisation's
policy, not a verdict.

## Who registered it

The registrar and the registration dates, which every account can read. The dates are epoch
milliseconds. Registration data is sparse, so keep the match optional or a missing field drops the row.

```cypher
MATCH (h:HOSTNAME {name: $host})
OPTIONAL MATCH (h)-[:HAS_REGISTRAR]->(r:REGISTRAR)
RETURN r.registrarName AS registrar, r.name AS registrarId,
       h.registrationDate AS registered, h.expirationDate AS expires
LIMIT 10
```

Who the registrant is, as a separate query. A domain's registrant organisation, contact emails and phone
numbers are contact data, withheld unless the signed-in account may see them. Run this one, and the pivot
below it, only when the user asks who registered the domain.

```cypher
MATCH (h:HOSTNAME {name: $host})
OPTIONAL MATCH (h)-[:HAS_EMAIL]->(e:EMAIL)
OPTIONAL MATCH (h)-[:REGISTERED_BY]->(o:ORGANIZATION)
RETURN e.name AS contactEmail, o.name AS organization
LIMIT 10
```

Read `advisories[]` before you read the rows. None of these means "no registrant":

| Advisory `kind` | What happened | What to say |
|---|---|---|
| `contact-data-not-entitled` | the query needs contact data, so it came back with no rows at all | the registrant is withheld from this account |
| `contact-hop-withheld` | the contact hops were taken out before the query ran, and the columns named in `resolved` read null | those columns are withheld; the other columns are real |
| `contact-data-withheld` | some values in the answer were left out | the empty contact fields are withheld |

The pivot that turns one bad domain into an actor's estate. A privacy service's shared address clusters
nothing: check what the address actually is before drawing a conclusion. Where contact data is withheld
the pivot returns no rows, which does not mean the domain stands alone.

```cypher
MATCH (h:HOSTNAME {name: $host})-[:HAS_EMAIL]->(e:EMAIL)
MATCH (e)<-[:HAS_EMAIL]-(other:HOSTNAME)
WHERE other.name <> $host
RETURN e.name AS sharedEmail, other.name AS relatedDomain
LIMIT 50
```

## Patterns that look right and are not

Each of these is a real failure mode. They are shown so they are recognisable, not to be run.

```cypher-illustrative
// WRONG: no such label. Everything named in DNS is HOSTNAME. The server rewrites this one
// and runs it, flagged TYPE_NORMALIZED; a stale name it cannot map fails instead. Fix the source.
MATCH (d:DOMAIN {name: "example.com"}) RETURN d LIMIT 1
```

```cypher-illustrative
// WRONG: forward DNS only. This returns nothing, with no error.
MATCH (ip:IPV4 {name: "8.8.8.8"})-[:RESOLVES_TO]->(h:HOSTNAME) RETURN h LIMIT 10
```

```cypher-illustrative
// WRONG: an announced prefix sits between an address and its network, and the engine
// refuses a pattern that asks ANNOUNCED_BY for an ASN. Chain the second hop with ROUTES.
MATCH (ip:IPV4 {name: "8.8.8.8"})-[:ANNOUNCED_BY]->(a:ASN) RETURN a.name LIMIT 5
```

```cypher-illustrative
// WRONG: id() is an internal handle, not a key to range over. The validator refuses an
// ordering comparison on it. Page with pageSize and cursor, and anchor on .name.
MATCH (h:HOSTNAME {name: "example.com"}) WHERE id(h) > 100 RETURN h LIMIT 10
```

```cypher-illustrative
// WRONG: scanning the feed label directly is never allowed, at any size.
MATCH (f:FEED_SOURCE)<-[:LISTED_IN]-(x) RETURN f.name, count(x)
```

```cypher-illustrative
// WRONG for history: RESOLVES_TO is today's answer only, so this cannot say what the
// name resolved to last year. Call the get_dns_history tool instead.
MATCH (h:HOSTNAME {name: "example.com"})-[:RESOLVES_TO]->(ip:IPV4) RETURN ip.name LIMIT 50
```

```cypher-illustrative
// WRONG: query runs pattern matching only and refuses a procedure CALL with
// VALIDATION_REJECTED. Its suggestion names the tool to call: here, get_dns_history.
CALL whisper.history.dns("example.com") YIELD rrtype, value RETURN rrtype, value LIMIT 50
```

```cypher-illustrative
// WRONG: a whole-graph aggregate touches every edge and will not finish.
MATCH ()-[r]->() RETURN count(r)
```

The Trino project organizes regular meetings with contributors to improve collaboration with maintainers and among contributors. This space acts is used to plan upcoming meetings and provide meeting minutes after the event.

# General information

* Trino Contributor Congregations are in-person meetings, typically run the day after Trino Fest or Trino Summit.
* Trino Contributor Calls are virtual events, typically scheduled for every fourth Wednesday of the month
* Anyone can attend. 
* Attendees can request invites from the Manfred Moser on slack 
* Attendees can also just join on the day, connections details are announced just prior to the event on slack or on this page.
* Event dates are announced on [slack](https://trino.io/slack), [LinkedIn](https://www.linkedin.com/company/18987599/admin/feed/posts/), and added to the [Trino events calendar](https://trino.io/community#events).
* Topics can be suggested prior to the event by updating this page, pinging a maintainer with the topic on slack, or during the meeting.
* [📹 Video recordings are posted on the dedicated YouTube playlist](https://www.youtube.com/playlist?list=PLFnr63che7wYkKTBWGulzVbzLSV_wrSBq&playnext=1&index=1) starting with the April 2024 call.
* Meeting notes and other details are captured on this page. 
* Support mosabua for hosting, video recording and editing, and notes at https://github.com/sponsors/mosabua

# Trino contributor call 2026-08-26

[📹 Video recording on YouTube with timestamps](https://youtu.be/p6h-Ievj3C0)

**Attendees**

* Manfred Moser ([mosabua](https://github.com/mosabua), host and organizer)
* Erik Anderson ([dprophet](https://github.com/dprophet))
* Dain Sundstrom ([dain](https://github.com/dain))
* Kent Murra ([kmurra](https://github.com/kmurra))
* Raunaq Morarka ([raunaqmorarka](https://github.com/raunaqmorarka))
* Omer Raifler ([OmerRaifler](https://github.com/OmerRaifler))
* Nitesh Yadav ([niteshy](https://github.com/niteshy))
* Oussama Ben Nasr ([oucemabennasr](https://github.com/oucemabennasr))

**Topics**

[00:00](https://youtu.be/p6h-Ievj3C0?t=0) **Trino release status after 483**

No new Trino release since
[483](https://trino.io/docs/current/release/release-483.html), which shipped
just before the previous contributor call and added a large batch of new SQL
statements. The call therefore focuses on the wider Trino ecosystem rather than
the engine release itself.

[00:52](https://youtu.be/p6h-Ievj3C0?t=52) **Product test framework on JUnit,
faster CI, and the merge queue**

Dain and David replaced the TestNG-based product test framework with a new one
based on JUnit, and updated essentially every Docker image used by it. Follow-up
work reorganized the GitHub Actions jobs, cutting a full CI run from about an
hour to roughly 35 minutes by using more of the 500 concurrent jobs available on
the enterprise account. See [PR
#30096](https://github.com/trinodb/trino/pull/30096) for the initial migration,
[PR #30557](https://github.com/trinodb/trino/pull/30557) for the removal of the
legacy framework, [PR #30846](https://github.com/trinodb/trino/pull/30846)
reducing the product test bundle from 5 GB to 250 MB, and [PR
#30863](https://github.com/trinodb/trino/pull/30863) running the suites in
parallel. Both Trino and Trino Gateway now also use a merge queue for
maintainers, which everyone on the call agrees is hard to give up once you have
it.

[02:38](https://youtu.be/p6h-Ievj3C0?t=158) **Engine performance work in Trino**

Raunaq reports that most of the interesting recent engine work comes from Dain,
in particular storing boolean arrays in blocks as packed bit maps for a
significant efficiency gain. See [PR
#30299](https://github.com/trinodb/trino/pull/30299) and [PR
#30185](https://github.com/trinodb/trino/pull/30185). Further related pull
requests with good expected gains are still under review.

[03:32](https://youtu.be/p6h-Ievj3C0?t=212) **Iceberg branch management**

Kent describes branching support as the feature his team at Remitly is most
interested in. He plans to pick up the stalled [PR
#28464](https://github.com/trinodb/trino/pull/28464) from SebastienN15, redo it,
and credit the original author. The SQL syntax for creating and managing
branches already exists in Trino and only needs to be plumbed through to the
Iceberg connector. For review support on branching,
[ebyhr](https://github.com/ebyhr) is the maintainer most familiar with the area.

[05:12](https://youtu.be/p6h-Ievj3C0?t=312) **Trino Grafana data source plugin
1.1.1**

The [Grafana data source plugin](https://github.com/trinodb/grafana-trino) is
unblocked again. Jan Waś, with help from an external contributor, got the test
suite and the compatibility tests for older and newer Grafana versions working
again. [v1.1.0](https://github.com/trinodb/grafana-trino/releases/tag/v1.1.0)
adds row support and client tags, revamps the SDK, and fixes the OAuth handling;
[v1.1.1](https://github.com/trinodb/grafana-trino/releases/tag/v1.1.1) follows
up with further changes. More features and improvements are in progress. Note
that this plugin lets you visualize Trino data in Grafana, not the other way
around.

[06:22](https://youtu.be/p6h-Ievj3C0?t=382) **Native OpenTelemetry metrics from
Airlift**

Dain extended Airlift and jmxutils so that Trino natively exports OpenTelemetry
metrics, including exponential histograms, in addition to the OpenTelemetry
spans it already emitted. This is considerably better than having an
OpenTelemetry collector scrape JMX and convert the result. A further pull
request that exports logs over OpenTelemetry is still stalled.

[08:38](https://youtu.be/p6h-Ievj3C0?t=518) **trino-js-client 0.3.1 and restored
npm publishing**

Publishing of [trino-js-client](https://github.com/trinodb/trino-js-client) to
the npm registry works again after close to a year of being blocked. The current
release is
[v0.3.1](https://github.com/trinodb/trino-js-client/releases/tag/v0.3.1),
published under the new `@trinodb` scope as `@trinodb/trino-js-client`. A batch
of dependencies was updated, more updates are queued, and removing the Axios
dependency entirely is under consideration.

[09:38](https://youtu.be/p6h-Ievj3C0?t=578) **trino-query-ui 0.1.5 and a query
editor for the web UI**

The same publishing fix landed for
[trino-query-ui](https://github.com/trinodb/trino-query-ui), now released as
[0.1.5](https://github.com/trinodb/trino-query-ui/releases/tag/0.1.5). Manfred
and Peter Kosztolanyi are aligning its dependencies with the Trino web UI, after
which the query editor component gets added to the new default Trino web UI. The
component is standalone, so it can be started locally and pointed at a Trino
cluster without waiting for the integration. Thanks go to George Fisher for the
original contribution. Help from anyone comfortable with JavaScript is very
welcome. One quirk to sort out is that trino-query-ui currently bundles its own
JS client instead of using trino-js-client; the two will likely be merged.

[11:05](https://youtu.be/p6h-Ievj3C0?t=665) **Query UI in Trino Gateway and
standardizing on MUI**

Adding the query UI to Trino Gateway came up in discussion and is planned. The
Trino ecosystem is standardizing on Material UI, and the Trino Gateway UI does
not use MUI yet, so it needs to be reworked first.

[12:12](https://youtu.be/p6h-Ievj3C0?t=732) **Versioning for the JavaScript
components**

Both JavaScript components currently carry 0.x versions despite being usable.
Manfred asks whether moving to the Trino model of a single incrementing number
makes sense instead of following the semantic versioning tradition of the
JavaScript ecosystem. The consensus is that semantic versioning matters for
components other things build on, and these are leaves that only sit on the
client protocol and do not advertise Trino compatibility through their version
anyway. A switch is likely with one of the next releases.

[14:32](https://youtu.be/p6h-Ievj3C0?t=872) **Trino Gateway 21 release**

[Trino Gateway 21](https://github.com/trinodb/trino-gateway/releases/tag/21) was
released the night before the call. It adds LDAP bind without user search ([PR
#1205](https://github.com/trinodb/trino-gateway/pull/1205)), working JWT support
with client certificate authentication ([PR
#1022](https://github.com/trinodb/trino-gateway/pull/1022)), and SQL request
body fixes. The spooling protocol now works cleanly for most configurations,
including deletion of the spooled files on object storage, which previously went
stale because some forwarding rules did not pass the requests through. Following
Trino, PowerPC container images are no longer built. Changes for Gateway 22 are
already lined up, with a release expected end of September or in October.

[16:15](https://youtu.be/p6h-Ievj3C0?t=975) **Airlift configuration validation
and HTTPS-only defaults**

Manfred asks about an Airlift update that now fails startup when a configuration
property is unknown or unused, which held up the Trino Gateway 21 Helm chart.
Dain explains this was a deliberate design change: when HTTP is disabled, the
related HTTP options are no longer available, so setting an HTTP port alongside
HTTPS breaks startup. The intent is that everyone should use HTTPS everywhere
and not see HTTP options printed when they are unused. Manfred takes an action
to clean up the affected test case and to check whether the change is called out
in the Trino release notes.

[18:45](https://youtu.be/p6h-Ievj3C0?t=1125) **Nested LDAP group resolution in
Trino Gateway**

Omer Raifler is working on nested LDAP group resolution for Trino Gateway, see
[PR #1197](https://github.com/trinodb/trino-gateway/pull/1197). It is in code
review with Pravin and expected to merge soon.

[19:08](https://youtu.be/p6h-Ievj3C0?t=1148) **How to propose a feature before
building it**

Omer asks where to socialize a design document before opening a pull request.
The advice is to raise it in the `#core-dev` channel on [Trino
Slack](https://trino.io/slack) first, and to file an issue when more discussion
is needed so the plan is findable later. Getting agreement on direction before
investing serious time avoids wasted work when an approach turns out not to fit,
and it also gauges whether anyone is willing to review it. Very esoteric
features can end up with no reviewer available at all. Examples discussed
include a query result cache for Trino Gateway, which has a backlog issue but no
implementation, and driver support for AWS load balancer OAuth, where the token
arrives in an Amazon-specific header without the `Bearer` prefix. A small
configurable option for which header the JWT bearer token is read from is
floated as a possible fix.

[25:08](https://youtu.be/p6h-Ievj3C0?t=1508) **Trino Gateway high availability
and split brain**

Erik describes wiping out a single-instance Trino Gateway through VM sizing and
losing availability for around 90 seconds while a JVM memory dump was written.
Running multiple Gateway instances in Kubernetes for resiliency currently causes
a split brain. The known problems are keeping the database and the per-instance
caches from going stale, and the UI. A related failure mode is losing the
backing database, after which the Gateway fails without telemetry that would
show what went wrong.

[26:38](https://youtu.be/p6h-Ievj3C0?t=1598) **Constant specialized and columnar
scalar functions**

Dain walks through two pull requests that make functions faster. [PR
#30300](https://github.com/trinodb/trino/pull/30300) adds constant specialized
functions, where a constant argument is bound into the function instance so
things like regular expressions can be precompiled without engine-specific
types, with care taken not to blow up the caches by specializing on every
possible constant value. [PR
#30301](https://github.com/trinodb/trino/pull/30301) adds columnar scalar
functions that operate on whole blocks. Naming is still open, since "scalar"
only means not aggregate, window, or table function; "batch", "factorized", or
"vector scalar" were suggested. The speedups are substantial for functions that
just manipulate blocks, such as unnesting deeply nested fields or array
manipulation, in some benchmarks by orders of magnitude. Applying it everywhere
is not automatic, because the existing code generation already auto-vectorizes
well, so it needs significant benchmarking.

[31:35](https://youtu.be/p6h-Ievj3C0?t=1895) **Benchmarking with AI and a new
regular expression engine**

Benchmarking is far easier than it used to be, since an AI agent can drive cloud
instances and produce results across platforms instead of hand-configuring
remote JMH runs. Dain has been building a new regular expression engine since
January, benchmarked across two ARM generations and Intel against a large
corpus. Trino already uses a fork of Joni with Trino-specific extensions, so it
has its own regular expression engine and language; the new one is based on RE2
plus additional algorithms from other engines and is significantly faster.

[32:28](https://youtu.be/p6h-Ievj3C0?t=1948) **Parquet filter pushdown and
virtual threads**

Two more in-flight changes: [PR
#30303](https://github.com/trinodb/trino/pull/30303) pushes filters down into
Parquet, a significant win for needle-in-a-haystack queries and neutral
otherwise, and [PR #30477](https://github.com/trinodb/trino/pull/30477) switches
split execution to virtual threads. The virtual threads change is not a
performance win by itself; it makes it possible to rewrite operators in a
blocking style instead of the current yield-and-replay gymnastics.

[33:40](https://youtu.be/p6h-Ievj3C0?t=2020) **Large pull requests, the Guice
fork, and AI-assisted review**

Several of these changes are very large, and landing them is a real problem. The
regular expression engine alone is around 50,000 lines. Mateusz has been working
on a fork of Guice in Airlift since Google abandoned it, modernizing it and
removing ancient dependencies such as old ASM versions with known
vulnerabilities, and the first pull request is around 100,000 lines, see
[airlift PR #2114](https://github.com/airlift/airlift/pull/2114). Reviewing at
this scale increasingly means using AI for the review alongside strong test
coverage and benchmarks. Manfred cautions against rewriting too much in-house,
with the counterpoint that in these cases the upstream projects are unmaintained
and the APIs stay the same. Well-executed rewrites may also attract other users
and contributors.

[36:40](https://youtu.be/p6h-Ievj3C0?t=2200) **Java 28 and Project Valhalla**

Trino sits on Java 25 and did not upgrade to 26. It will likely skip 27 as well
and target Java 28 next year, which is expected to carry the Project Valhalla
work and significant performance opportunities with it. Mateusz has already
started work towards Java 28.

[37:12](https://youtu.be/p6h-Ievj3C0?t=2232) **Identity propagation and
credential exchange for connectors**

Erik raises the long-standing need to push the identity Trino receives down into
the storage layer, for Apache Polaris and Iceberg as well as for a
Trino-to-Trino connector, so that quality of service levels on S3 and file
transfers can be set per identity. Knowing a user's identity is not enough,
because entitlements live in the underlying system and each system has its own
token format, so a token exchange is required. The earlier attempt in [PR
#29538](https://github.com/trinodb/trino/pull/29538) was abandoned. Separately,
[PR #30125](https://github.com/trinodb/trino/pull/30125) from gertjanal
implements OAuth2 token exchange to obtain per-user credentials for the AI
functions. Dain's feedback there was that the AI-specific version is too narrow
and the right shape is a generic plugin interface, a credential resolver that
lets any connector exchange the user identity for a token, with a handful of
built-in implementations and room to extend. That covers Polaris, Iceberg REST
catalogs, PostgreSQL, Cassandra, and more. The known cost is that per-user
credentials force per-user data, which effectively disables shared caches, as
already seen in the Hive connector. The agreed next step is to coordinate on
Slack and have the contributor build it with Dain reviewing. Since the call,
gertjanal opened [PR #30944](https://github.com/trinodb/trino/pull/30944), which
introduces a `CredentialProviders` SPI with OIDC token exchange and basic auth
providers.

[44:48](https://youtu.be/p6h-Ievj3C0?t=2688) **Trino-to-Trino connector**

Manfred points out [PR #30290](https://github.com/trinodb/trino/pull/30290) from
kkd927, a read-only Trino connector for remote clusters, which appears to be
inspired by but separate from the work Erik and Saj have been doing. The
umbrella [issue #21791](https://github.com/trinodb/trino/issues/21791) collects
the characteristics, the known bottlenecks, and the planned improvements for a
Trino-to-Trino connector, and exists to pull the various stakeholders together,
so getting something into Trino itself avoids repeated reimplementation. Erik's
blocker is the same token exchange discussed earlier, since the current approach
needs a superuser role account that can impersonate any user. The other
bottleneck is transport: row-by-row transfer is far too slow and something
compressed and columnar is needed.

[46:35](https://youtu.be/p6h-Ievj3C0?t=2795) **Apache Arrow for result
transfer**

Kent suggests Apache Arrow as a transport candidate, noting existing interest in
Arrow support at the driver level, as Snowflake does for its JDBC driver, with
Flight SQL as another option. AI workloads move large volumes of data, so
compressing by column beats the row-level compressed JSON used today.

[47:55](https://youtu.be/p6h-Ievj3C0?t=2875) **Keystore-based S3 credentials in
Airlift**

Nitesh Yadav asks for direction on [PR
#30638](https://github.com/trinodb/trino/pull/30638) and [airlift PR
#2100](https://github.com/airlift/airlift/pull/2100), which add keystore-based
S3 credentials because the existing Airlift secret provider does not support the
Hadoop key format. Mateusz responded on the Airlift pull request that this is a
legacy format that should not be added upstream. The guidance on the call is
that Airlift's secret provider mechanism is extensible, so this can be shipped
as a plugin without rebuilding anything; it is straightforward to write one that
resolves configuration secrets from AWS Secrets Manager or similar. This applies
to static credentials bound into configuration at startup, not to live per-user
credential exchange, which is the separate and harder problem discussed earlier.
Nitesh will follow up in the `#core-dev` Slack channel with Dain, David, and
Mateusz.

[51:55](https://youtu.be/p6h-Ievj3C0?t=3115) **Updating the Hadoop dependency**

A question about updating the Hadoop dependency to 3.3.6 is directed to the
`#core-dev` Slack channel. Dependency updates are generally welcome, and the
only remaining real Hadoop dependency is HDFS, since everything else has been
replaced with Trino's own code. Hadoop is still used in tests, where being fully
up to date matters less.


# Trino contributor call 2026-07-22

[📹 Video recording on YouTube with timestamps](https://youtu.be/igKlodQgTqY)

**Attendees**

[mosabua](https://github.com/mosabua) (Host and organizer),
[raunaqmorarka](https://github.com/raunaqmorarka),
[OmerRaifler](https://github.com/OmerRaifler),

**Topics**

[00:00](https://youtu.be/igKlodQgTqY?t=0) **Trino 483 release and SQL
improvements**

Manfred and Raunaq review the recent release cadence and the SQL work in
Trino 482 and 483. The [Summer of Grammar
post](https://trino.io/blog/2026/06/26/summer-of-grammar) covers the Trino 482
grammar additions and the new trysql.io sandbox. Trino 483 adds further SQL
features, including PIVOT, JSON dot notation, and three-dimensional geometry
support. See the [Trino 483 release
notes](https://trino.io/docs/current/release/release-483.html) for the complete
release details and the [A pivotal summer blog post for demos](https://trino.io/blog/2026/07/18/a-pivotal-summer)

[04:06](https://youtu.be/igKlodQgTqY?t=246) **New Trino web UI becomes the
default**

The former preview UI is now the default web UI. The legacy UI remains
available temporarily, but will be removed in a future release. Contributors
are asked to report missing features or contribute them to the new UI. Query
editing is planned as a follow-up improvement.

[05:45](https://youtu.be/igKlodQgTqY?t=345) **Production memory fixes**

Raunaq describes production heap-dump analysis that identified two memory
problems. [PR #30372](https://github.com/trinodb/trino/pull/30372) reduces the
Parquet writer's footprint for dictionary-encoded columns. [PR
#30321](https://github.com/trinodb/trino/pull/30321) prevents large dynamic
filter predicates from filling the compiler cache with generated classes.

[09:02](https://youtu.be/igKlodQgTqY?t=542) **Anonymous S3 access**

[PR #27758](https://github.com/trinodb/trino/pull/27758) adds the
`s3.auth-type=ANONYMOUS` option for public S3 buckets. It lets users access
public data such as ClickBench and NYC Taxi datasets without configuring
credentials, and removes ClickBench's need to rely on the older HDFS
filesystem path.

[11:20](https://youtu.be/igKlodQgTqY?t=680) **CLI themes and Trino packages**

The CLI now supports output color themes. Manfred also notes that
[trino-packages](https://github.com/trinodb/trino-packages) has been updated
for Trino 483, enabling users to build custom container images and tarballs
from the latest release.

[12:41](https://youtu.be/igKlodQgTqY?t=761) **Trino Gateway 21 and the spooled
client protocol**

The next Trino Gateway release is expected the following week. The spooled
client protocol now works with Trino Gateway, including deletion of the
object-storage files used for spooled results. The team requests help reviewing
and testing the remaining Gateway changes.

[13:54](https://youtu.be/igKlodQgTqY?t=834) **Client releases and build
improvements**

The group notes a recent Python client release and continuing work on the
JavaScript components. Raunaq summarizes build-time improvements from updating
Provisio and switching package generation to streaming with compression.
Manfred explains that the Trino Maven plugin creates plugin ZIP archives with
each plugin's dependencies, and plans to apply the same Provisio improvement
to trino-packages.

[17:20](https://youtu.be/igKlodQgTqY?t=1040) **Community call to action**

The next contributor call is planned for the end of August. Contributors are
encouraged to help review pull requests, test changes with their workloads and
data, and share their experience on Slack.

# Trino contributor call 2026-06-24

[📹 Video recording on YouTube with timestamps](https://youtu.be/fXyb7j7Nxn8)

**Attendees**

[mosabua](https://github.com/mosabua) (Host and organizer),
[dprophet](https://github.com/dprophet),
[pettyjamesm](https://github.com/pettyjamesm),
[wendigo](https://github.com/wendigo)
[bbreak](https://github.com/bbreak))

**Topics**

[00:00](https://youtu.be/fXyb7j7Nxn8?t=0) **Intro, Trino query UI, and JavaScript client publishing**

Maanfred Moser introduces the call. The team discusses the upcoming release of
the Trino query UI and the Trino JavaScript client to the trinodb namespace
on the npm registry. They also discuss switching the default UI to the new
one and deprecating the classic UI in a few releases.
(Note: The unrecorded first part of the call also touched on Issue #30020
regarding handling the Oracle Geometry type in Trino, and Issue #20807 to
restrict column dropping operations on Hive tables).

[00:48](https://youtu.be/fXyb7j7Nxn8?t=48) **Autoscaling, KEDA, and Resource-aware admission control**

The team discusses scaling patterns for Trino. James (pettyjamesm) explains
their use case where they run up to 70 concurrent queries per cluster and
route ETL writes to dedicated write clusters. They discuss Kubernetes scaling
using KEDA (https://keda.sh/), which was suggested by dprophet. They also
review PR #29944 (Resource-aware query admission control based on memory/vCPU)
by skagraw16. James notes that since Trino does not autoscale existing
running queries when new nodes are added, it is essential for admission
control to hold the query in WAITING_FOR_RESOURCES until resources are
available.

[08:24](https://youtu.be/fXyb7j7Nxn8?t=504) **Trino Maven plugin rewrite**

Matteo discusses progress on the rewrite of the Trino Maven plugin to
eliminate the Proviso dependency for plugin assemblies, replacing it with the
default Maven assembly plugin. Proviso will still be used for server
packaging.

[09:12](https://youtu.be/fXyb7j7Nxn8?t=552) **TPC-DS Test Suite spec v4 updates**

Manfred and Mateusz discusses updating the TPC-DS test suite data to version 4 of the
specification, which involved regenerating statistics, plans, and missing
queries. The team plans to run benchmarks to establish a new performance
baseline.

[10:26](https://youtu.be/fXyb7j7Nxn8?t=626) **Trino Statement Utils compatibility in Trino Gateway**

The team discusses a bug in Trino Gateway where drift in the StatementUtils
class caused routing failures for new keywords like SHOW BRANCHES. The class
has been updated, and an integration test was added to verify compatibility
and break the build if they drift again during Trino updates.

[11:21](https://youtu.be/fXyb7j7Nxn8?t=681) **New Trino online sandbox: trysql.io**

Wendigo introduces Martin's new Trino sandbox at trysql.io
(https://trysql.io/). It allows you to test queries on a live running Trino instance without
running it yourself. It is used in the [blog post about new SQL grammar support](https://trino.io/blog/2026/06/26/summer-of-grammar)s.



# Trino contributor call 2026-05-27

[📹 Video recording on YouTube with timestamps](https://youtu.be/bK_UMx8OLTo)

**Attendees**

[mosabua](https://github.com/mosabua) (Host and organizer),
[dain](https://github.com/dain),
[dprophet](https://github.com/dprophet),
[pettyjamesm](https://github.com/pettyjamesm),
[raunaqmorarka](https://github.com/raunaqmorarka),
[RoeyoOgen](https://github.com/RoeyoOgen)

**Topics**

[00:00](https://youtu.be/bK_UMx8OLTo?t=0) **Trino 481 release**

Discussion of the latest [Trino 481 release
highlights](https://trino.io/docs/current/release/release-481.html), including
key features and improvements.

[00:30](https://youtu.be/bK_UMx8OLTo?t=30) **trino-packages updated to 481**

Update on the [trino-packages repository](https://github.com/trinodb/trino-packages/) 
which has been aligned with the 481 release.

[01:15](https://youtu.be/bK_UMx8OLTo?t=75) **Trino Gateway 19/20 status**

Trino Gateway version 19 is out, and version 20 is expected in June. The skill
to maintain release notes is confirmed to be working.

[02:45](https://youtu.be/bK_UMx8OLTo?t=165) **C# client build PR**

Call for help with the .NET/C# client build process, specifically on [PR 
#34](https://github.com/trinodb/trino-csharp-client/pull/34).

[03:50](https://youtu.be/bK_UMx8OLTo?t=230) **JS client and query UI npm flow**

Seeking reviews and input for the npm registry publishing workflow for the 
JavaScript client ([PR #953](https://github.com/trinodb/trino-js-client/pull/953)) 
and the query UI ([PR #35](https://github.com/trinodb/trino-query-ui/pull/35)).

[05:10](https://youtu.be/bK_UMx8OLTo?t=310) **Web UI switch for Trino 482**

Plans to merge the new web UI ([PR 
#29285](https://github.com/trinodb/trino/pull/29285)) soon, likely before the 
upcoming 482 release.

[06:20](https://youtu.be/bK_UMx8OLTo?t=380) **Trino Community Broadcast guest call**

Call for guests for upcoming episodes of the Trino Community Broadcast. Reach 
out to Manfred if you have a topic to share!

[07:45](https://youtu.be/bK_UMx8OLTo?t=465) **Geospatial functionality and Iceberg V3**

Discussion on geospatial functionality, Iceberg V3 support, and handling of 
geometry types, linked to [PR 
#27893](https://github.com/trinodb/trino/pull/27893).

[09:15](https://youtu.be/bK_UMx8OLTo?t=555) **New language features (SQL/JSON, Named args, CASE, PIVOT)**

Request for review of several PRs from Martin for new language features:
- [PR #29565](https://github.com/trinodb/trino/pull/29565): SQL/JSON simplified accessor.
- [PR #29530](https://github.com/trinodb/trino/pull/29530): Named arguments for ordinary function calls.
- [PR #29446](https://github.com/trinodb/trino/pull/29446): Support for extended CASE expressions.
- [PR #29404](https://github.com/trinodb/trino/pull/29404): Support for PIVOT.

[11:30](https://youtu.be/bK_UMx8OLTo?t=690) **Connector Updates (Teradata, Hudi)**

Status updates for the Teradata connector (no recent progress) and the Hudi 
connector (ongoing refactoring into an external library).

# Trino Contributor Call 2026-04-29

[📹 Video recording on YouTube with timestamps](https://www.youtube.com/watch?v=FHaMqI5Yxsk)

**Attendees**

[mosabua](https://github.com/mosabua) (Host and organizer)
[dain](https://github.com/dain)
[wendigo](https://github.com/wendigo)
[dprophet](https://github.com/dprophet)
Pratik Deshpande,
Agnes Tevesz 

**Topics**

[0:00](https://www.youtube.com/watch?v=FHaMqI5Yxsk) **Intro and ODBC driver progress**

Discussion on the strategic roadmap for the Trino ODBC driver, specifically
focusing on enabling robust read-only access for Microsoft Excel and PowerBI
on Windows. The goal is to move beyond specific utility toward
a feature-complete driver. Also discussed PR strategy. 

[03:38](https://www.youtube.com/watch?v=FHaMqI5Yxsk?t=218) **Metadata queries for filtering tables in a UI**

The team discussed implementing schema and table metadata caching for lists of catalogs, 
schemas, and tables in a UI and for filtering. This is designed to improve performance 
when BI tools or UIs request metadata frequently. Also applicable to the trino-query-ui, Trino and Trino Gateway.

[24:05](https://www.youtube.com/watch?v=FHaMqI5Yxsk?t=1445) **aws-proxy**

Discussion of the `aws-proxy` subproject, which assists with use cases 
involving AWS S3, metastores, and other storage systems. Plans for continued maintainer help and 
progress with merges.

[26:00](https://www.youtube.com/watch?v=FHaMqI5Yxsk?t=1560) **Azure request limit**

Review of rejection signals and handling for custom gateways when hitting 
Azure-specific API or request limits. Help for contributing to Trino.

[28:05](https://www.youtube.com/watch?v=FHaMqI5Yxsk?t=1685) **OAuth token exchange and trino2trino connector**

Technical talk on implementing a generic "credential broker" flow for OAuth 
token exchange related cross-cloud authentication 
scenarios and the trino2trino connector.

[32:45](https://www.youtube.com/watch?v=FHaMqI5Yxsk?t=1965) **Airlift compression PR**

Wendigo will reach  out to the Jetty team for further feedback on Airlift integration.
Related to PR https://github.com/airlift/airlift/pull/1660 and need in Trino Gateway.

[38:20](https://www.youtube.com/watch?v=FHaMqI5Yxsk?t=2300) **Internal cluster traffic on different HTTP ports**

Discussion on separating internal cluster traffic from external requests 
using different HTTP ports for improved security and routing.

[44:00](https://www.youtube.com/watch?v=FHaMqI5Yxsk?t=2640) **Trino release automation**

Discussion on automating Trino releases and developing a skill to generate 
structured release notes for the community. mosabua to test with Trino Gateway.

[51:15](https://www.youtube.com/watch?v=FHaMqI5Yxsk?t=3075) **Native zstandard input and output streams**

Dain and the team analyzed performance regressions and the implementation of 
native Zstandard streams for high-throughput data transfers.

# Trino Contributor Call, 25 Mar 2026

[📹 Video recording on YouTube with timestamps](https://www.youtube.com/watch?v=wyJDderLr3o)

**Attendees**

[mosabua](https://github.com/mosabua), [wendigo](https://github.com/wendigo), [dprophet](https://github.com/dprophet),[xkrogen](https://github.com/xkrogen), [sc250072](https://github.com/sc250072)

**Topics**

[0:00](https://www.youtube.com/watch?v=wyJDderLr3o) Trino 480 release

The team walked through the highlights of the [Trino 480 release](https://trino.io/docs/current/release/release-480.html), most notably the integration of Iceberg 3. A significant housekeeping note was the removal of the Vertica connector. On the infrastructure side, the project is officially staying with Java 25 for the foreseeable future; Java 26 is not being adopted at this stage

[5:12](https://youtu.be/wyJDderLr3o?t=312) Trino Gateway 18

The discussion moved to the latest updates for [Trino Gateway 18](https://trinodb.github.io/trino-gateway/release-notes/#18). 

[8:45](https://youtu.be/wyJDderLr3o?t=525) Teradata connector PR progress

A deep dive into the Teradata connector revealed some ongoing friction. The contributors discussed specific technical obstacles preventing a smooth merge, alongside a broader conversation about community health. There is a concerted effort to ensure that new connectors have enough long-term maintainer interest to avoid the "abandonware" issues seen with older, now-removed connectors.

[15:20](https://youtu.be/wyJDderLr3o?t=920) Other topics

The call wrapped up with miscellaneous community update. The contributors emphasized the importance of staying active on the Slack channels to help triage smaller PRs that often get lost in the shuffle.

# Trino Contributor Call, 24 Feb 2026

[📹 Video recording on YouTube with timestamps](https://youtu.be/d-cMbfb3xYI)

**Attendees**

[mosabua](https://github.com/mosabua) (Host and organizer),
[dprophet](https://github.com/dprophet),
[wendigo](https://github.com/wendigo), 
[RoeyoOgen](https://github.com/RoeyoOgen),

**Topics**

[[00:13](http://www.youtube.com/watch?v=d-cMbfb3xYI&t=13)] New maintainer - Chen Jian (Jack)
The meeting began with congratulations to Chen Jian (known as chenjian2664 or Jack on Slack), who has officially become a Trino maintainer. Jack has been recognized for his high-quality reviews and consistent contributions over the past year.

[[00:44](http://www.youtube.com/watch?v=d-cMbfb3xYI&t=44)] Trino Gateway 17 and upcoming 18
The release process for Trino Gateway 17 is now fully automated via GitHub Actions, including container publishing to Docker Hub. The team is moving back to a monthly release cadence, with Version 18 expected to be cut next week.

[[01:57](http://www.youtube.com/watch?v=d-cMbfb3xYI&t=117)] Trino 480 and blocker
Development for Trino 480 is ongoing, but it is currently facing a release blocker related to the Delta Lake connector. The team is working to resolve this before shipping the release.

[[02:15](http://www.youtube.com/watch?v=d-cMbfb3xYI&t=135)] Trino packages progress
The Trino packages repository is currently falling behind schedule and requires manual updates. This repository is used for creating custom tar, Docker, and RPM packages; the community is encouraged to submit PRs to help maintain it.

[[02:41](http://www.youtube.com/watch?v=d-cMbfb3xYI&t=161)] C# client looking for help
There is a call for help with the Trino C# client. While the community is sending PRs, there is a lack of maintainers with .NET expertise to manage the release workflow and trusted publishing to NuGet.

[[04:49](http://www.youtube.com/watch?v=d-cMbfb3xYI&t=289)] JS UI and client publish issue
The JavaScript UI and client are facing publishing issues related to "trusted publishing." Setup is required to properly sync GitHub with the npm registry to automate these releases.

[[05:11](http://www.youtube.com/watch?v=d-cMbfb3xYI&t=311)] Plans to switch Trino default UI to preview
The team plans to switch the default Trino UI to the "Preview" version after the 480 release, as it has reached feature parity. The legacy UI will be renamed to "Classic" and will be phased out over several releases. Future plans include adding a query editor directly into the web UI.

[[08:18](http://www.youtube.com/watch?v=d-cMbfb3xYI&t=498)] Iceberg effort - Iceberg V3 Support
Dain and others have put significant work into Iceberg V3 support, including features like geometry types and coordinate conversions (e.g., [PR #27893](https://github.com/trinodb/trino/pull/27893)). However, these PRs are currently "stuck" due to a lack of community reviews.

[[11:23](http://www.youtube.com/watch?v=d-cMbfb3xYI&t=683)] Grafana PR and contributors
The Grafana Trino data source plugin needs more reviewers. Maintainer Jan is currently overwhelmed with multiple projects (including Helm charts and the Faker connector). Since the plugin uses Go and JavaScript, contributors with those skills are encouraged to help with PRs like [#317](https://github.com/trinodb/grafana-trino/pull/317).

[[18:33](http://www.youtube.com/watch?v=d-cMbfb3xYI&t=1113)] OAuth repo move
Erik discussed the status of OAuth 2.0 PRs for the JDBC and Python clients. He specifically needs coordination with Martin, Dain, or David to handle repository creation and permissions for these library moves.

[[23:34](http://www.youtube.com/watch?v=d-cMbfb3xYI&t=1414)] OPA tooling repo
The new [trino-opa-tools](https://github.com/trinodb/trino-opa-tools) repository has been created to host OPA and Ranger connectivity tools. Erik and Pablo are expected to have access to push code there. If any issues arise, Manfred (mosabua) is the point of contact.

Additional Technical Notes:

[[20:59](http://www.youtube.com/watch?v=d-cMbfb3xYI&t=1259)] Internal HTTP/2 has been re-enabled for clusters. It has proven stable in production and is expected to be included in Trino 480 to improve cluster communication and reduce GC pressure.

# Trino Contributor Call, 28 Jan 2026

[📹 Video recording on YouTube with timestamps](https://youtu.be/RocLlLF9UVs)

**Attendees**

[mosabua](https://github.com/mosabua) (Host and organizer),
[dprophet](https://github.com/dprophet),
[kbhatianr](https://github.com/kbhatianr),
Satish Chintahippu ([@sc250072](https://github.com/sc250072)),
Doug Balog, Akintoye Olorode,
Harishankar Mishra, Lalit Murmu

**Topics**

**[00:00:02](https://www.youtube.com/watch?v=RocLlLF9UVs&t=2s)**, **Introduction
and Housekeeping** 

The meeting opens with a brief welcome and an overview of the
agenda for the day, focusing on connector updates and client improvements.

**[00:01:15](https://www.youtube.com/watch?v=RocLlLF9UVs&t=75s)**, **Teradata Connector Review** 

The team discussed the progress of the Teradata connector ([PR
#26731](https://github.com/trinodb/trino/pull/26731)). There is a request for a
final round of reviews from Piotr and David to move toward merging. Mosabua to ask for review

**[00:04:45](https://www.youtube.com/watch?v=RocLlLF9UVs&t=285s)**, **PowerBI
Connector & Microsoft Collaboration** 

Discussions regarding the native PowerBI connector. Manfred is set to follow up
with Microsoft and other stakeholders to improve the integration experience for
PowerBI users.

**[00:08:30](https://www.youtube.com/watch?v=RocLlLF9UVs&t=510s)**, **ODBC Driver Status & Client Improvement Project** 

A deep dive into the Trino client improvement project, specifically targeting
machine-to-machine communication. This includes OAuth2 support for the Python
client ([PR #589](https://github.com/trinodb/trino-python-client/pull/589)) and
the Java implementation.

Also asking for migration of the projects  
https://github.com/dprophet/trino-python-oauth2
and
https://github.com/dprophet/trino-java-oauth2
into the trinodb org. Manfred to ask

**[00:15:20](https://www.youtube.com/watch?v=RocLlLF9UVs&t=920s)**, **Iceberg Migration Challenges** 

Doug shared experiences regarding Iceberg table migrations. He noted that while
Spark is the primary tool used, the process has been problematic and didn't
really work as intended in recent trials.

**[00:22:10](https://www.youtube.com/watch?v=RocLlLF9UVs&t=1330s)**, **Table Functions PR Review** 

A request for input and additional review for the Table Function PR ([PR
#27696](https://github.com/trinodb/trino/pull/27696)). Mosabua to ping maintainers.

**[00:28:50](https://www.youtube.com/watch?v=RocLlLF9UVs&t=1730s)**, **LanceDB Connector Comparison** 

Discussion on the two different LanceDB connectors
([lance-trino](https://github.com/lance-format/lance-trino) vs [PR
#26987](https://github.com/trinodb/trino/pull/26987)). The team referenced
technical details previously discussed during [Trino Fest
2024](https://trino.io/blog/2024/06/24/trino-fest-recap) - also see [the
video](https://www.youtube.com/watch?v=jmOsVbGfon0)

**[00:36:15](https://www.youtube.com/watch?v=RocLlLF9UVs&t=2175s)**, **Conclusion and Q&A** 

Wrap-up of the meeting and final comments from the maintainers.

# Trino Contributor Call, 26 Nov 2025

[📹 Video recording on YouTube with timestamps](https://www.youtube.com/watch?v=d8FRiTcGlZc)

**Attendees**

[mosabua](https://github.com/mosabua) (Host and organizer), 
[pettyjamesm](https://github.com/pettyjamesm), roey ogen, 
raunaq morarka, wendigo (Mateusz),  doug balog
laurence brown, omer raifler, blake jones

**Topics, notes and action items**

[00:27](http://www.youtube.com/watch?v=d8FRiTcGlZc&t=27) Intro & Trino Gateway Release

Manfred (mosabua) opened the call, noting it is likely the last one of the year. He mentioned that Trino Gateway is working towards a release before the end of the year 

[00:48](http://www.youtube.com/watch?v=d8FRiTcGlZc&t=48) Iceberg Support & Roadmap

Roey Ogen raised concerns about Iceberg at scale (dangling deletes, Z-order, v3 support) and asked if Iceberg is considered a "first-class citizen" in Trino . Manfred confirmed it is definitely a first-class citizen. Raunaq Morarka explained the development challenges: complex features require dedicated time, and contributors often rotate in and out. He noted that Z-order is largely superseded by liquid clustering (driven by Databricks/Delta features), making it less of a priority. Suggestion: Keep contributions small and targeted (e.g., procedures for dangling deletes) to get them reviewed and merged faster

[[08:55](http://www.youtube.com/watch?v=d8FRiTcGlZc&t=535)] Resource Groups & Query Management

Roey asked why Resource Groups don't kill queries that exceed quotas 
Raunaq clarified that Resource Groups were designed by Facebook purely for admission control, not runtime resource management 

Advice: To manage memory or "hogging" queries, use query_max_memory_per_node or Fault Tolerant Execution (FTE), which can kill and retry tasks based on resource constraints

[14:48](http://www.youtube.com/watch?v=d8FRiTcGlZc&t=888) Iceberg Production Issues (Split/FileSystem Errors)

Doug Balog reported production issues (referencing #26262 and #26853) involving "cannot open split" errors during concurrent operations and snapshot expiratio

Raunaq and Mateusz (wendigo) suggested using OpenTelemetry traces or enabling debug logging on the file system wrapper to trace the chain of events .

James Petty noted that many "S3-compatible" storage systems have subtle incompatibilities that can cause such issues.

[23:36](http://www.youtube.com/watch?v=d8FRiTcGlZc&t=1416) PR: Iceberg Identifier Fields

Laurence Brown discussed PR #27026, which preserves identifier fields in Iceberg metadata—critical for Flink upsert workflows [].
The group agreed to ping Martin for a final review.

[29:22](http://www.youtube.com/watch?v=d8FRiTcGlZc&t=1762) PR: Ranger Plugin Jetty Downgrade

Laurence also raised a PR regarding a Jetty version downgrade in the Ranger plugin. Mateusz confirmed the change looks fine since the plugin has its own isolated classpath.

[32:46](http://www.youtube.com/watch?v=d8FRiTcGlZc&t=1966) Other Updates

Omer Raifler asked about his metrics PR. Mateusz believed it had already been merged .

Release Automation: Manfred asked about automating Docker releases for Trino Gateway. Mateusz explained the current state of Airlift's release flow (GitHub Packages) and the need for credentials to push to Docker Hub.

# Trino Contributor Call, 22 Oct 2025

[📹 Video recording on YouTube with timestamps](https://youtu.be/OpEUcucckZs)

**Attendees**

[mosabua](https://github.com/mosabua) (Host and organizer), 
[dprophet](https://github.com/dprophet), [pettyjamesm](https://github.com/pettyjamesm), [xkrogen](https://github.com/xkrogen),
[vishalya](https://github.com/vishalya), [sajjoseph](https://github.com/sajjoseph), Satish Chintahippu ([@sc250072](https://github.com/sc250072)), Eden Kiknadze

**Topics, notes and action items**

[00:09](https://www.youtube.com/watch?v=OpEUcucckZs&t=9s) Teradata Connector: PR and Licensing Update

Satish provided an update on the Teradata connector PR. The license is being updated to be similar to the Oracle JDBC driver, which should unblock redistribution. Satish requested help from the Trino team (Dane/David) to configure secrets in the GitHub workflow for the Teradata integration tests. Manfred agreed to start a group chat for provisioning the secrets

[05:43](https://www.youtube.com/watch?v=OpEUcucckZs&t=343s) Iceberg Optimize: Scaling Problems and Parallelism

Eden discussed two scaling problems when running OPTIMIZE on large Iceberg tables due to a single-writer bottleneck.
PR #26632 was mentioned as a proposed solution to use round-robin file reading to allow more than one writer for parallelism between partitions. Issue #27020 discusses scaling up the number of writers per partition based on data size

[12:21](https://www.youtube.com/watch?v=OpEUcucckZs&t=741s) Project Updates: Releases and UI Refactoring\

Releases: The 477 release was discussed; the 478 release is being prepared with plans to publish more binaries.
Preview UI: The Trino Query UI is being refactored into a reusable React component for use in the Preview UI.

[16:51](https://www.youtube.com/watch?v=OpEUcucckZs&t=1011s) Trino Gateway: Resource Groups and Queuing

Vishal proposed a discussion on implementing rate limiting/resource groups in Trino Gateway. The consensus was that queuing should be done at the gateway layer to avoid incorrect routing decisions, with existing implementations from Starburst and others cited as precedent

[24:06](https://www.youtube.com/watch?v=OpEUcucckZs&t=1446s) Client Drivers: OAuth, New APIs, and Spooling

dprophet presented a detailed proposal for modernizing OAuth support in the Python, JDBC, and ODBC drivers. The plan includes support for Client Credentials (M2M), Device Grant, and Protected Resource Metadata for autodiscovery.

[38:28](https://www.youtube.com/watch?v=OpEUcucckZs&t=2308s) Wrap Up

Manfred concluded the call to begin reviewing the Trino 478 release notes.

# Trino Contributor Call, 24 Sep 2025

[📹 Video recording on YouTube with timestamps](https://www.youtube.com/watch?v=YxEo_C2pKHg)

**Attendees**

[mosabua](https://github.com/mosabua), 
[dprophet](https://github.com/dprophet),
[dain](https://github.com/dain),  
[wendigo](https://github.com/wendigo), 
[RoeyoOgen](https://github.com/RoeyoOgen),
[pettyjamesm](https://github.com/pettyjamesm), 
[martint](https://github.com/martint),
[vagaerg](https://github.com/vagaerg),
[sajjoseph](https://github.com/sajjoseph), 
[raunaqmorarka](https://github.com/raunaqmorarka)

**Topics, notes and action items**

Planned topic

* Trino Gateway 16
* trino-odbc
* trino-opa-tools
* Status of 477
* Java 25 adoption

[0:00](https://www.youtube.com/watch?v=YxEo_C2pKHg) Welcome and Introductions 

Manfred kicks off the call.

[0:33](https://www.youtube.com/watch?v=YxEo_C2pKHg&t=33s) Trino Gateway 16 release 

Manfred announced the release of Trino Gateway 16, noting that it still uses the
old release process and that automation efforts are ongoing.

[2:15](https://www.youtube.com/watch?v=YxEo_C2pKHg&t=135s) Trino Release Notes (477/478)

A major discussion on the difficulty of getting release notes ready for Trino
releases (e.g., 477/478). Maintainers are urged to help clarify content in the
release notes PR to avoid release delays. The community is still looking for
ways to improve this process.

[08:42](https://www.youtube.com/watch?v=YxEo_C2pKHg&t=522s) Trino ODBC driver project

The Trino ODBC driver project, donated by Riley, is now running. Eric is
involved in development, which currently focuses on addressing issues like
buffer overflows and improving error handling/mapping to Trino natives.

[13:10](https://www.youtube.com/watch?v=YxEo_C2pKHg&t=790s) Client-side caching and security in ODBC

Eric advocated for integrating DuckDB-like client-side caching into the ODBC
driver to improve performance, especially for BI tools that "waterboard" the
backend with recursive lookups and metadata queries. This led to a discussion
with Dain and Martin about the complexities of building cache keys that account
for access control (e.g., OPA policies).

[19:58](https://www.youtube.com/watch?v=YxEo_C2pKHg&t=1198s) Trino OPA Tools Repository

Manfred and Pablo introduced the new Trino OPA Tools repository as a playground
for tooling around OPA integration, including a policy to help users migrate
away from Ranger.

[22:09](https://www.youtube.com/watch?v=YxEo_C2pKHg&t=1329s) Trino-to-Trino connector

Update	Saj and Eric provided an update on the Trino-to-Trino connector, noting
that the new spooling protocol has led to very quick results, making it harder
for users to realize they are running bad/expensive queries. An idea for a
policy to kill bad queries based on spool size was discussed.

[26:06](https://www.youtube.com/watch?v=YxEo_C2pKHg&t=1566s) Trino-to-Trino and cloud connectivity	

James joined, and the discussion shifted to using the Trino-to-Trino connector
to link cloud services like Athena down to on-premises data centers,
particularly for environments with strict legal constraints (like GDPR).

[28:13](https://www.youtube.com/watch?v=YxEo_C2pKHg&t=1693s) Iceberg maintenance and OPTIMIZE issues

Roy raised an issue where the OPTIMIZE command on large Iceberg partitions can
lead to stuck writer tasks because the split generator initially focuses on one
partition, blocking the pipeline. Potential solutions discussed included
applying table partitioning to the scan part of OPTIMIZE and the possibility of
reintroducing scaled writers for optimize.

[46:04](https://www.youtube.com/watch?v=YxEo_C2pKHg&t=2764s) Final plea for release notes quality

Martin made a final call for all maintainers to improve the quality of release
notes, emphasizing the need to focus on user impact and adopting a non-technical
tone. Ronak suggested creating more detailed guidelines to help maintainers meet
the high standard.


# Trino Contributor Call, 27 Aug 2025

[📹 Video recording on YouTube with timestamps](https://www.youtube.com/watch?v=PPVNeuV4w18)

**Attendees**

[mosabua](https://github.com/mosabua), 
[xkrogen](https://github.com/xkrogen),
[dprophet](https://github.com/dprophet),
[dain](https://github.com/dain),  
[OmerRaifler](https://github.com/OmerRaifler)
[wendigo](https://github.com/wendigo), 
[dain](https://github.com/dain),  
[vishalya](https://github.com/vishalya),
[Praveen2112](https://github.com/Praveen2112), 
[losipiuk](https://github.com/losipiuk)

**Topics, notes and action items**

- [0:00](https://www.youtube.com/watch?v=PPVNeuV4w18) Trino 477 release ETA and discussion 
- [3:25](https://www.youtube.com/watch?v=PPVNeuV4w18&t=205s) Trino Gateway 16 release
- [4:40](https://www.youtube.com/watch?v=PPVNeuV4w18&t=280s) Iceberg v3 support 
- [5:35](https://www.youtube.com/watch?v=PPVNeuV4w18&t=335s) Trino history server development
- [10:00](https://www.youtube.com/watch?v=PPVNeuV4w18&t=600s) Trino ODBC driver project
- [13:30](https://www.youtube.com/watch?v=PPVNeuV4w18&t=810s) Cluster stats endpoint with all worker data for Trino Gateway
- [28:27](https://www.youtube.com/watch?v=PPVNeuV4w18&t=1707s) Java 25 requirement coming in September
- [31:10](https://www.youtube.com/watch?v=PPVNeuV4w18&t=1870s) CatalogHandle removal
- [31:45](https://www.youtube.com/watch?v=PPVNeuV4w18&t=1905s) ODBC driver release plans
- [36:20](https://www.youtube.com/watch?v=PPVNeuV4w18&t=2180s) End

# Trino Contributor Call, 23 Jul 2025

[📹 Video recording on YouTube with timestamps](https://www.youtube.com/watch?v=TpacnxoiuSQ)

**Attendees**

[mosabua](https://github.com/mosabua), 
[xkrogen](https://github.com/xkrogen),
[dprophet](https://github.com/dprophet),
[dain](https://github.com/dain),  
[RoeyoOgen](https://github.com/RoeyoOgen),
[nineinchnick](https://github.com/nineinchnick),
Omar Raifler, 
Others - see video

**Topics, notes and action items**

- [0:00](https://www.youtube.com/watch?v=TpacnxoiuSQ) Introduction and release update
- [6:36](https://www.youtube.com/watch?v=TpacnxoiuSQ&t=396s) Teradata connector
- [24:46](https://www.youtube.com/watch?v=TpacnxoiuSQ&t=1486s) Trino history server
   - https://github.com/trinodb/trino/issues/26238
- [40:45](https://www.youtube.com/watch?v=TpacnxoiuSQ&t=2445s) Client protocol security and slug
- [44:45](https://www.youtube.com/watch?v=TpacnxoiuSQ&t=2685s) Trino views and interoperability with other engines

# Trino Contributor Call, 27 Jun 2025

[📹 Video recording on YouTube with timestamps](https://youtu.be/BJUCHb43loE)

**Attendees**

[mosabua](https://github.com/mosabua), 
[pettyjamesm](https://github.com/pettyjamesm), 
[xkrogen](https://github.com/xkrogen),
[dprophet](https://github.com/dprophet),
[martint](https://github.com/martint),
[wendigo](https://github.com/wendigo), 
[dain](https://github.com/dain),  
[RoeyoOgen](https://github.com/RoeyoOgen),
[vishalya](https://github.com/vishalya),
Carlos Benavides

**Topics, notes and action items**

- [0:00](https://www.youtube.com/watch?v=BJUCHb43loE) Query history server discussion
- [11:31](https://www.youtube.com/watch?v=BJUCHb43loE&t=691s) Performance testing, performance regression testing, and benchto considered legacy
- [17:18](https://www.youtube.com/watch?v=BJUCHb43loE&t=1038s) Java 24
- [21:02](https://www.youtube.com/watch?v=BJUCHb43loE&t=1262s) Trino Software Foundation info and support, and plan for component/plugin maintainers
- [26:40](https://www.youtube.com/watch?v=BJUCHb43loE&t=1600s) Trino packaging next steps - aim for smaller tarball and container
- [30:52](https://www.youtube.com/watch?v=BJUCHb43loE&t=1852s) OPA, rego, and more tooling and improvements
- [33:52](https://www.youtube.com/watch?v=BJUCHb43loE&t=2032s) Subquery caching and other performance work
- [38:30](https://www.youtube.com/watch?v=BJUCHb43loE&t=2310s) Lakehouse connector and metastores
- [41:44](https://www.youtube.com/watch?v=BJUCHb43loE&t=2504s) Access control on storage layer, grant/revoke, and passthrough

More transcript notes at https://notes.granola.ai/d/2181ffde-b0cf-4d2d-b7b4-793e6624d123

# Trino Contributor Call, 23 Apr 2025

[📹 Video recording on YouTube with timestamps](https://www.youtube.com/watch?v=WeQOo_JzYqA)

**Attendees**

[mosabua](https://github.com/mosabua), 
[pettyjamesm](https://github.com/pettyjamesm), 
[xkrogen](https://github.com/xkrogen),
[dprophet](https://github.com/dprophet),
[martint](https://github.com/martint),
[nineinchnick](https://github.com/nineinchnick),
[robertzych](https://github.com/robertzych)
lozbrown, omar raiflerlfer 

**Topics, notes and action items**

[0:00](https://www.youtube.com/watch?v=WeQOo_JzYqA) Introduction

[1:00](https://www.youtube.com/watch?v=WeQOo_JzYqA&t=60s) OpenMetrics, JMX, metrics endpoint access and more 

* https://github.com/trinodb/trino/issues/24725
* https://github.com/trinodb/trino/issues/21056

[29:30](https://www.youtube.com/watch?v=WeQOo_JzYqA&t=1770s) Trino 475 and issues with 474

[32:50](https://www.youtube.com/watch?v=WeQOo_JzYqA&t=1970s) Java 24 adoption status

[34:40](https://www.youtube.com/watch?v=WeQOo_JzYqA&t=2080s) Trino packaging

* https://github.com/trinodb/trino-packages

[38:00](https://www.youtube.com/watch?v=WeQOo_JzYqA&t=2280s) Trino query UI 

* https://github.com/trinodb/trino-query-ui

[43:10](https://www.youtube.com/watch?v=WeQOo_JzYqA&t=2590s) Maintainer per connector/plugin

[46:50](https://www.youtube.com/watch?v=WeQOo_JzYqA&t=2810s) OpenMetrics for Trino Gateway

# Trino Contributor Call, 27 Mar 2025

[📹 Video recording on YouTube with timestamps](https://www.youtube.com/watch?v=xFriHS-2v7M)

**Attendees**

[mosabua](https://github.com/mosabua), 
[wendigo](https://github.com/wendigo), 
[dain](https://github.com/dain),  
[pettyjamesm](https://github.com/pettyjamesm), 
[RoeyoOgen](https://github.com/RoeyoOgen),
[xkrogen](https://github.com/xkrogen),
[monimiller](https://github.com/monimiller),
zhaner08

**Topics, notes and action items**

[0:00](https://www.youtube.com/watch?v=xFriHS-2v7M) Trino 473 and 474, Packaging

* 473 breakage - use 474
* Kudu and Phoenix removal
* Packaging - core tarball and core docker image, demo coming
* Released Trino 474 to fix breaking issues in 473
* Removed Kudu and Phoenix connectors in 473 release due to Java 24 compatibility
* Introduced core tarball with minimal required plugins
* New packaging repository demonstrates custom tarball/Docker container creation
* Docker demo coming in community broadcast in ~3 weeks

[3:07](https://www.youtube.com/watch?v=xFriHS-2v7M&t=187s) Java 24

* used on container now
* wait for release or two before we make it a requirement
* we can roll back to 23
* not using any API
* Planning to make Java 24 a hard requirement in 1-2 releases
* No current usage of Java 24-specific APIs, can rollback to Java 23 if needed
* Major changes addressed:
* Removed security manager affecting Kerberos authentication
* Updated Kafka client to 4.0 for Java 24 compatibility
* Removed Zookeeper mode

[5:30](https://www.youtube.com/watch?v=xFriHS-2v7M&t=330s) Query history storage in Trino and Trino Gateway with UI for access

* Proposal to move query UI from coordinator memory to external backend storage
* Key design considerations:
* Storage options flexible (S3, REST, JDBC, etc.)
* Need robust API for query fetching with search/paging
* Two UI views needed: Summary list view with search capability
* Detailed single query view
* Plan to use new preview UI components (Material UI) rather than current UI
* Long-term goal: disable coordinator UI and centralize through gateway
* Need to determine handling of:
* Running queries tracking
* Query creation/completion events
* Coordinator API extensions for gateway

[30:25](https://www.youtube.com/watch?v=xFriHS-2v7M&t=1825s) Trino cluster status tracking and Trino Gateway, health metric

[36:02](https://www.youtube.com/watch?v=xFriHS-2v7M&t=2162s) Issue with Apache Airflow operator

* https://github.com/apache/airflow/issues/46808
* https://github.com/apache/airflow/pull/46997
* Airflow integration issues with SQL execute operator and XCOM cancellation


[40:05](https://www.youtube.com/watch?v=xFriHS-2v7M&t=2405s) Unity Catalog support removal

* Unity catalog support removed from Trino open source due to deprecated Thrift protocol
* https://github.com/trinodb/trino.io/pull/791

[42:01](https://www.youtube.com/watch?v=xFriHS-2v7M&t=2521s) Partition projection

* https://github.com/trinodb/trino/issues/17641
* Request for partition projection functionality improvements (ticket #4408)

[44:00](https://www.youtube.com/watch?v=xFriHS-2v7M&t=2640s) Iceberg branching and geospatial data types

# Trino Contributor Call, 27 Feb 2025

[📹 Video recording on YouTube with timestamps](https://www.youtube.com/watch?v=_SncZynXMFM)

**Attendees**

[mosabua](https://github.com/mosabua),  [dprophet](https://github.com/dprophet), [dougb](https://github.com/dougb)
[wendigo](https://github.com/wendigo), [dain](https://github.com/dain),  [pettyjamesm](https://github.com/pettyjamesm), [nineinchnick](https://github.com/nineinchnick), [mosiac1](https://github.com/mosiac1), [georgewfisher](https://github.com/georgewfisher), Shoham Yamin,

**Topics, notes and action items**

[0:00](https://www.youtube.com/watch?v=_SncZynXMFM&t=0s) Features from Trino 471

* mosabua chat about .. 
* AI functions, 
* RPM removal and trino packaging work
* local file system
* Python UDF improvements,

[3:35](https://www.youtube.com/watch?v=_SncZynXMFM&t=215s) Secret support

* question from nineinchnick
* CREATE SECRET and such for storage connector and dynamic catalogs
* Secrets as first class citizen in SQL
* CREATE SECRET, DROP SECRET, ALTER SECRET
* snowflake has such commands

[7:12](https://www.youtube.com/watch?v=_SncZynXMFM&t=432s) Dynamic catalog storage

* question from mosiac1
* Storage needs are very simple
* Model after resource group plugin that stores in database if you implement

[10:21](https://www.youtube.com/watch?v=_SncZynXMFM&t=621s) Java 24 

* wendigo mentions jdk 24 coming next month,
* requires Kafka update, release from the coming
* Kudu and Phoenix will not work, dain and mosabua confirmed we will remove
* mosabua to send PRs for removal
* mosabua to write blog post

[12:53](https://www.youtube.com/watch?v=_SncZynXMFM&t=773s) C# client work

* mosabua, dain and georgewfisher working towards release on nuget.org

[15:02](https://www.youtube.com/watch?v=_SncZynXMFM&t=902s) Azure and Hive metastore replacement work

* georgewfisher asks about metastore replacment
* longer discussion around Glue, aws-proxy and more

[23:27](https://www.youtube.com/watch?v=_SncZynXMFM&t=1407s) Kafka event listener and storage

* dougb brings up topics
* trino query metrics json - breaking it into postgresl tables
* https://github.com/bloomberg/datalake-query-ingester

[25:53](https://www.youtube.com/watch?v=_SncZynXMFM&t=1553s) Ai functions testing

* mosabua sharing tips and sending PR to improve
* fun to look at code 
https://github.com/trinodb/trino/pull/24963/files#diff-325c235700dd223981f3c23b9d9ff9c3ef68211f0112b07aa7caed3105bca849R67

[26:20](https://www.youtube.com/watch?v=_SncZynXMFM&t=1580s) DuckDB connector experience

* mosabua tested, sending docs PR

[29:06](https://www.youtube.com/watch?v=_SncZynXMFM&t=1746s) More about aws-proxy

* https://github.com/trinodb/aws-proxy
* overview from mosiac1

[33:05](https://www.youtube.com/watch?v=_SncZynXMFM&t=1985s) Trino storage connector and secrets

* working on improvements
* https://github.com/snowlift/trino-storage

[35:15](https://www.youtube.com/watch?v=_SncZynXMFM&t=2115s) Running fault-tolerant execution mode

* still necessary to use both mode
* FTE is slower and more expensnse

[40:10](https://www.youtube.com/watch?v=_SncZynXMFM&t=2410s) Query analysis and Trino Gateway

* explain plan usage

# Trino Contributor Call, 23 Jan 2025

[📹 Video recording on YouTube with timestamps](https://youtu.be/bRt6mo5yxYY)

**Attendees**

[mosabua](https://github.com/mosabua),  [dprophet](https://github.com/dprophet), [dougb](https://github.com/dougb)
[wendigo](https://github.com/wendigo), [dain](https://github.com/dain),  [electrum](https://github.com/electrum), [edenkik](https://github.com/edenkik), [willmostly](https://github.com/willmostly), [pettyjamesm](https://github.com/pettyjamesm), [pettyjamesm](https://github.com/pettyjamesm), Ratul Dawar, shoham, xuanyu z

**Topics, notes and action items**

[0:00](https://www.youtube.com/watch?v=bRt6mo5yxYY&t=0s) Introduction

[0:44](https://www.youtube.com/watch?v=bRt6mo5yxYY&t=44s) Trino Summit recap

* https://trino.io/blog/2024/12/18/trino-summit-2024-quick-recap

[2:00](https://www.youtube.com/watch?v=bRt6mo5yxYY&t=120s) Trino 2024 recap and survey

* https://trino.io/blog/2025/01/07/2024-and-beyond

[2:50](https://www.youtube.com/watch?v=bRt6mo5yxYY&t=170s) Python user-defined functions

* https://trino.io/docs/current/udf/python.html
* no longer experimental

[3:47](https://www.youtube.com/watch?v=bRt6mo5yxYY&t=227s) Upcoming Trino Community Broadcasts

* Spooling client protocol mode
* Preview Web UI

[5:34](https://www.youtube.com/watch?v=bRt6mo5yxYY&t=334s) Trino 469 status

* Coming soon, one blocker still open

[6:00](https://www.youtube.com/watch?v=bRt6mo5yxYY&t=360s) User survey results - Kinesis connector and client Java requirement

* Kinesis connector will be removed in 470
* Client Java requirement for JDBC driver and CLI will be upped to Java 11 in 470

[8:41](https://www.youtube.com/watch?v=bRt6mo5yxYY&t=521s) View support in the PostgreSQL connector

* Issue and PR will come for further discussion, Trino project

[11:38](https://www.youtube.com/watch?v=bRt6mo5yxYY&t=698s) Trino to Trino connector

* we want contribution
* https://github.com/trinodb/trino/issues/21791
* collaboration ongoing, security credential passing through being worked on
* looking for PR based off https://github.com/sajjoseph/trino/tree/add-trino-to-trino-connector

[15:58](https://www.youtube.com/watch?v=bRt6mo5yxYY&t=958s) Data ingest with Trino

* Reverse use case of spooling
* SQL-based for validation and more
* Also so it works for any catalog

[23:20](https://www.youtube.com/watch?v=bRt6mo5yxYY&t=1400s) Ion, cloud trail  and grok and related serde format support

* AWS engineers looking for review help
* https://github.com/trinodb/trino/pull/24511
* https://github.com/trinodb/trino/blob/master/lib/trino-hive-formats/src/main/java/io/trino/hive/formats/line/openxjson/README.md
* another one cloud trail wrapper around json and openx json payload - separate serde
* grok libs in trino?

[31:38](https://www.youtube.com/watch?v=bRt6mo5yxYY&t=1898s) Query pass through and Clickhouse performance

* mosabua and dain explained how no security is done with query pass through

[35:42](https://www.youtube.com/watch?v=bRt6mo5yxYY&t=2142s) S3 access PR code review request

* EdenKik working on PR for https://github.com/trinodb/trino/issues/24698

[38:05](https://www.youtube.com/watch?v=bRt6mo5yxYY&t=2285s) Timezone database and Java 23 update and Jodatime

* CI will break, working on update but there is no good solution

# Trino Contributor Call, 13 Dec 2024

[📹 Video recording on YouTube with timestamps](https://youtu.be/D_MXADK1-yE)

**Attendees**

[mosabua](https://github.com/mosabua),  [xkrogen](https://github.com/xkrogen), [dprophet](https://github.com/dprophet), [monimiller](https://github.com/monimiller), [georgewfisher](https://github.com/georgewfisher), [robertzych](https://github.com/robertzych)

**Topics, notes and action items**

[0:00](https://www.youtube.com/watch?v=D_MXADK1-yE&t=0s) Introduction

[0:49](https://www.youtube.com/watch?v=D_MXADK1-yE&t=49s) Trino Summit recap 

* including keynote, AI panel, 
* Python UDF demo and explanation, 
* c# client and more

[4:54](https://www.youtube.com/watch?v=D_MXADK1-yE&t=294s) C# client details

[7:47](https://www.youtube.com/watch?v=D_MXADK1-yE&t=467s) JSON pushdown in Pinot connector

* https://github.com/trinodb/trino/pull/23966
* Need to find reviewers, mosabua to chime in as well

[12:54](https://www.youtube.com/watch?v=D_MXADK1-yE&t=774s) Bulk data insertion with SQL

* And Python in the demo 
* demo from dprophet
* discussion around how to bring this to the community
* what next steps are coming in trino for this usecase of inserting lots of data using SQL

[26:20](https://www.youtube.com/watch?v=D_MXADK1-yE&t=1580s) More details about Python user-defined functions

[39:13](https://www.youtube.com/watch?v=D_MXADK1-yE&t=2353s) Spooling protocol and query level retry in FTE

[42:21](https://www.youtube.com/watch?v=D_MXADK1-yE&t=2541s) Closing

# Trino Contributor Call, 28 Nov 2024

[📹 Video recording on YouTube with timestamps](https://www.youtube.com/watch?v=zbAsU6kM2Io)

**Attendees**

[mosabua](https://github.com/mosabua), [wendigo](https://github.com/wendigo), [mosiac1](https://github.com/mosiac1)

**Topics, notes and action items**

[0:00](https://www.youtube.com/watch?v=zbAsU6kM2Io&t=0s) Introduction

[0:30](https://www.youtube.com/watch?v=zbAsU6kM2Io&t=30s) HTTP/2 for internal communication by default

* Users found issues
* Deactivating by default in 467
* Investigation ongoing, let us know

[2:40](https://www.youtube.com/watch?v=zbAsU6kM2Io&t=160s) Spooling protocol 

* Shipped with docs in 466

[5:08](https://www.youtube.com/watch?v=zbAsU6kM2Io&t=308s) Apache Ranger plugin

* Shipped with docs in 466
* Blog post coming

[5:50](https://www.youtube.com/watch?v=zbAsU6kM2Io&t=350s) Java client library requirement 

* Plan to update to Java 11 or 17 as requirement for newer version
* Old versions still available
* Asking for feedback if that causes any issues for anyone
* Decompression with spooling gets more performance with Java 22+

[9:03](https://www.youtube.com/watch?v=zbAsU6kM2Io&t=543s) Kinesis, Phoenix, and Kudu connectors

* Planning to remove Kinesis soon https://github.com/trinodb/trino/issues/23921
* Also potentially for Phoenix (https://github.com/trinodb/trino/issues/24135)  and Kudu
* Asking community if there are active users
* And asking for help if we need to keep the connectors

[10:12](https://www.youtube.com/watch?v=zbAsU6kM2Io&t=612s) Trino Summit 2024

* Trino Summit coming soon - register now https://trino.io/blog/2024/11/22/trino-summit-2024-lineup

# Trino Kubernetes operator discussion, 30 Oct 2024

More details in <https://trino.io/blog/2024/10/10/operator>

Minutes at https://github.com/trinodb/trino-k8s-operator/wiki/Contributor-meetings

# Trino Contributor Call, 24 Oct 2024

[📹 Video recording on YouTube with timestamps](https://youtu.be/G1Q1PkHgzCk)

**Attendees**

[martint](https://github.com/martint), [mosabua](https://github.com/mosabua), [wendigo](https://github.com/wendigo), [dprophet](https://github.com/dprophet), [dougb](https://github.com/dougb), [mosiac1](https://github.com/mosiac1), robert zych (raft)

**Topics, notes and action items**

[0:00](https://www.youtube.com/watch?v=G1Q1PkHgzCk&t=0s) Introduction <br>
[0:30](https://www.youtube.com/watch?v=G1Q1PkHgzCk&t=30s) Trino Summit 2024 <br>

* Call for speakers still open 
* Free, virtual event in Dec
* Register and sponsor
* First sessions announced at https://trino.io/blog/2024/10/17/trino-summit-2024-tease

[1:57](https://www.youtube.com/watch?v=G1Q1PkHgzCk&t=117s) Contribution process doc update<br>

* See https://trino.io/development/process
* Provide feedback, let others know

[3:12](https://www.youtube.com/watch?v=G1Q1PkHgzCk&t=192s) Issues clean up<br>

* Call for help

[4:18](https://www.youtube.com/watch?v=G1Q1PkHgzCk&t=258s) Accumulo connector removal,  Kinesis connector

* https://github.com/trinodb/trino/issues/23792
* need to also discuss upgrade of removal of Kinesis connector

[6:50](https://www.youtube.com/watch?v=G1Q1PkHgzCk&t=410s) Java 23 and JDBC driver 

* will file issue about desire to upgrade requirement for JDBC driver to Java 11
* java 23 in 464 as requirement

[10:15](https://www.youtube.com/watch?v=G1Q1PkHgzCk&t=615s) k8s operator meeting

* See https://trino.io/blog/2024/10/10/operator

[11:05](https://www.youtube.com/watch?v=G1Q1PkHgzCk&t=665s) HTTP/2

* HTTP/2 for internal communication in 463

[12:10](https://www.youtube.com/watch?v=G1Q1PkHgzCk&t=730s) Views, Iceberg views, Coral, different query engines, Substrait and more

* Iceberg view from Trino , doesnt work in Spark
* Explanation of a lot of background and details
* Coral library
* Substrait project
* mosabua to file issue about Coral on by default
* mosabua to file issue about Coral support in Iceberg, Delta Lake

[30:21](https://www.youtube.com/watch?v=G1Q1PkHgzCk&t=1821s) Pushdown connectors, JSON functions, and Pinot connector

* pinot pushdown - robert zych/raft
* working on pushdown via brokers, chat with wendigo
* long discussion and explanations
* json - new and old functions

contains(array, json_extract_scalar(jsonColumn, ‘$.key’)) ->
json_match(jsonColumn, ‘$.key in array’)

json_array_contains(json_extract(jsonColumn, ‘$.array’), value) ->
json_match(jsonColumn, ‘$.array[*] = value’)

[56:00](https://www.youtube.com/watch?v=G1Q1PkHgzCk&t=3360s) LDAP group provider plugin was taken over<br>
[57:00](https://www.youtube.com/watch?v=G1Q1PkHgzCk&t=3420s) Open API spec for Trino client API<br>

# Trino Contributor Call, 26 Sep 2024

[📹 Video recording on YouTube with timestamps](https://youtu.be/AHRDSseNu7c)

**Attendees**

[martint](https://github.com/martint), [dain](https://github.com/dain), [mosabua](https://github.com/mosabua), [xkrogen](https://github.com/xkrogen), [wendigo](https://github.com/wendigo), [nineinchnick](https://github.com/nineinchnick), [dprophet](https://github.com/dprophet), [mosiac1](https://github.com/mosiac1), [osscm](https://github.com/osscm), [vagaerg](https://github.com/vagaerg), [losipiuk](https://github.com/losipiuk), [dougb](https://github.com/dougb), Saravanan Arumugam

**Topics, notes and action items**

* File system switch
  * Breaking change for users done in 458
  * Always ready for feedback
* Java 23 
  * Coming soon
  * Container runtime change is in 459
  * Requirement switch coming in a few releases, looking for reports of any issues
* Submit proposals for Trino Summit
* Trino Gateway 11 is out
* Removal of atop connector - will be 460, no concerns from attendees
* Removal of localfile connector - is in 459, no concerns from attendees
* Removal of Raptor connector
   * Agreed to proceed
   * Enables codebase clean up 
   * mosabua to create PR, https://github.com/trinodb/trino/pull/23588
* Project Swift update
  * From wendigo
  * most spooling features are in current releases
  * JDBC and CLI clients support it 
  * opt in feature, backward compatible
  * s3/azure/gcs for spooling supported
  * supports server side encryption 
  * performance work on clients next
  * Trino Community Broadcast and docs with more info coming soon
  * Implementation help for clients coming
  * work on go, python and js coming
* Aircompressor
  * 3.0 in 458 uses native binaries and FFI from java 22
  * Looking for feedback and report of any issues
* Add LDAP Group Provider
  * mosiac1 cleaned up PR
  * looking for help in getting it finalize
  * dain and electrum will help
  * community help also welcome
  * https://github.com/trinodb/trino/pull/20157
  * http group provider potentially to be contributed by vagaerg
* Richer identity info for access control
  * dprophet talks about attaching more info to user identity for access control/security
  * dain and others provide help and info
  * pablo and team to create proposal with storing attributes and sql functions to retrieve
  * desired to have similar function like current user, current group, parameterized
  * for row filtering and column masking
  * current role statement - mosabua to add docs
* SQL statement analysis after run
  * topic from dprophet
  * xkrogen has similar need, uses data lineage from query history info and analyses that
  * what tables and data where accessed by a specific query
  * directly and in expressions
* Query column limit when running MERGE over Iceberg table
  * problem mentioned by dougb
  * https://github.com/trinodb/trino/issues/15848
  * mosabua to loop in electrum to help on merge statement (discussed with Dain in past)
  * merge explodes and run into limits earlier
  * separate problem - Bytecode generation limit - Dain is looking at potentially,
    very complex, also solutions further up stack and some work is done in Project Hummingbird

# Trino Contributor Call, 22 Aug 2024

[📹 Video recording on YouTube with timestamps](https://youtu.be/0WTE0JQWk9U)

**Attendees**

[mosabua](https://github.com/mosabua), [electrum](https://github.com/electrum), [colebow](https://github.com/colebow)
[xkrogen](https://github.com/xkrogen), [dain](https://github.com/dain), [bitsondatadev](https://github.com/bitsondatadev), [lxynov](https://github.com/lxynov), [pettyjamesm](https://github.com/pettyjamesm), [koszti](https://github.com/koszti)

**Topics, notes and action items**

* Update on [trino-js-client](https://github.com/trinodb/trino-js-client) status
* Work on Preview Web UI in Trino
  * Shipping with 454
  * https://trino.io/docs/current/admin/preview-web-interface.html
  * mosabua showed live
  * only scaffolding in place
  * theme still needs to be adjusted more
  * roadmap item for more info https://github.com/trinodb/trino/issues/22697
* Trino Gateway 10 and related updates
  * https://trinodb.github.io/trino-gateway/release-notes/#trino-gateway-10-24-july-2024
  * Based on airlift now
  * Lots of progress
* Not discussed proposed topic: Discuss proposal to work on CBO improvements - see https://github.com/trinodb/trino/issues/21785, proposed by devozerov

* Process and transparency improvements
  * raised by xkrogen, his specific PRs are discussed
  * mosabua and dain talk more about upcoming planned efforts along more meetings, more transparency, website updates
  * Issue management needs to improve, more in https://github.com/trinodb/trino/issues/23121
  * Reviews, contributor learning, path to maintainership, issue and PR backlog, and more 
* Details for upcoming switch for file system support (disable legacy)
* Slack, matrix, community chat and community knowledge
  * Look at reducing slack channels since a bunch of them are very quiet, see https://github.com/trinodb/trino/issues/23122

# Trino Contributor Call, 25 Jul 2024

[📹 Video recording on YouTube with timestamps](https://youtu.be/G6H6A3PP_sc)

**Attendees**

[mosabua](https://github.com/mosabua), [dprophet](https://github.com/dprophet), [kmurra](https://github.com/kmurra)
[xkrogen](https://github.com/xkrogen), [dain](https://github.com/dain), [martint](https://github.com/martint),  [wendigo](https://github.com/wendigo), [bitsondatadev](https://github.com/bitsondatadev), [nineinchnick](https://github.com/nineinchnick)

**Topics, notes and action items**

* Trino Summit call for speakers, sponsors, and registration - https://trino.io/blog/2024/07/11/trino-summit-2024-call-for-speakers
* Packaging roadmap item in progress - https://github.com/trinodb/trino/issues/22597
* Contributor matrix coming to the website - https://github.com/trinodb/trino/issues/22625
* Effort to refresh UI - https://github.com/trinodb/trino/issues/22697 
* Upcoming switch to file system support from Trino and deactivating old Hive/Hadoop code 
   * Will switch soon
   * Breaking change
   * Old setup will only be for HDFS
   * Azure, S3, GCS, .. will be on new fs
   * Different properties
* Lateral column aliasing work
  * initially requested by kmurra
  * kmurra will not be able to dedicate too much resources
  * Changes SQL scoping rules, difficult to implement
  * Implementation varies between engines, not part of SQL standard
  * No decision on path forward made
  * kmurra will try to do some more research and write it up for martint
  * kmurra will connect martint to SQL standard body stakeholders
* New scheduling driver for workers
  * Based on ideas from fair scheduling algorithm from Linux
  * Seems to have problems with some edge conditions
  * martint asking for issue reports and contact if anyone finds problems
  * goal is to replace old scheduling algorithm
  * Part of project hummingbird
* Query rewriting and changes from dprophet and xkrogen
* AI trained expert system for Trino - idea from bitsondatadev

# Trino Contributor Call, 27 Jun 2024

[📹 Video recording on YouTube](https://youtu.be/NX2GN3cfSqQ)

[mosabua](https://github.com/mosabua), [jkylling](https://github.com/jkylling), [dprophet](https://github.com/dprophet)
[xkrogen](https://github.com/xkrogen), [dain](https://github.com/dain), [martint](https://github.com/martint),  [wendigo](https://github.com/wendigo), [sajjoseph](https://github.com/sajjoseph), [bitsondatadev](https://github.com/bitsondatadev), [mattheusv](https://github.com/mattheusv)

**Topics, notes and action items**

* Recap of Trino Contributor Congregation
* Project Swift - https://github.com/trinodb/trino/issues/22271 and HTTP/2 support
* bitsondatadev - wants to help out more again, specifically around Iceberg and Trino
* Discussed easier install of local Trino for learning - bitsondatadev will create issue with more info
* Discussed packaging - mosabua will create issue as follow up from congregation 
* mattheusv asked about help with https://github.com/trinodb/trino/pull/22099 - bitsondatadev will help
* Trino connector
   * sajjoseph talked about usage and incoming PR
   * https://github.com/trinodb/trino/issues/21791
   * Related issue https://github.com/trinodb/trino/issues/19598 - dain will to look at, erik to send PR, pablo to explain more
   * sajjoseph also mentioned usage of https://github.com/OpenHFT/Chronicle-Queue in his fork

# Trino Contributor Congregation, 14 June 2024

In person only event in Boston following Trino Fest. Contact Manfred Moser for invite and registration info.
9:00 - 14:00 EST

* Slide deck for agenda available at https://trino.io/assets/blog/trino-fest-2024/trino-contributor-congregation-202406.pdf
* Trino Gateway slide deck available at https://trinodb.github.io/trino-gateway/assets/misc/trino-gateway-status-at-tcc-202406.pdf

**Attendees**

[mosabua](https://github.com/mosabua), [dain](https://github.com/dain), [colebow](https://github.com/colebow), [jkylling](https://github.com/jkylling), [dprophet](https://github.com/dprophet), [findinpath](https://github.com/findinpath), [xkrogen](https://github.com/xkrogen), [alprusty](https://github.com/alprusty), [marton-bod](https://github.com/marton-bod), [osscm](https://github.com/osscm), [wendigo](https://github.com/wendigo), [andythsu](https://github.com/andythsu), [vishalya](https://github.com/vishalya), [mattstep](https://github.com/mattstep), [georgewfisher](https://github.com/georgewfisher), [Ishan](https://github.com/Riddle4045), [Oleg Savin](https://github.com/olegsavin), [James Petty](https://github.com/pettyjamesm), 
Chenren	Shao, Dai Osaki, Ruhollah Farchtchi, Xuanyu Zhan, [Y Ethan Guo](https://github.com/yihua), Lei Xu, Vijaj Chakilam and others.

**Topics, notes and action items**

Planning was to talk about the following items: 

* Trino project status and future, looking for contributors and maintainers, [martint](https://github.com/martint) 
* Trino Helm chart status, [mosabua](https://github.com/mosabua)
* Trino K8s operator project, [osscm](https://github.com/osscm)/Manish and [mosabua](https://github.com/mosabua)
* Trino Gateway update with roadmap and planning discussion, [mosabua](https://github.com/mosabua)
* Desire in Trino Gateway to have unauthenticated REST endpoint on Trino with info about worker count and number of running queries [mosabua](https://github.com/mosabua) and TGW team
* Iceberg aggregation pushdown presented and discussed by [osscm](https://github.com/osscm)/Manish
* Incremental refresh on materialized views in Iceberg and beyond [osscm](https://github.com/osscm)/Manish/Marton
* Open Policy Agent standard policies for relational data domain, related tooling and more [vagaerg](https://github.com/vagaerg), [dprophet](https://github.com/dprophet)
* [HTTP/2 support](https://github.com/trinodb/trino/issues/21793) development, testing, and collaboration [dain](https://github.com/dain)
* [Trino connector](https://github.com/trinodb/trino/issues/21791) progress update and discussion ideally [mosabua](https://github.com/mosabua)

Recap notes by mosabua, who will also follow up with lots of action items in the form of github issues and follow up meetings and conversations

* Reassurance of Trino as a project of individuals, the strong commitment to the Apache license and the clarification around the CLA was well received. Manfred will work on updates to the website to make this clear for a larger audience.
* Forks of Trino
  * Everyone admitted to maintaining a fork
   * The call to get more changes upstream was well received. 
   * There was a longer discussion around PR review, expectations of quality and more. 
   * Work on rebasing is considerable for everyone and we offered to help with management justification around reducing the delta in the fork by contributing more and faster to Trino itself.
* Contributor, reviewer, subproject maintainer, and maintainer
   * The call out to get more people to help by reviewing was received and we should follow up.
   * We agreed to try and establish a maintained list of experts for specific parts of the system to allow easier determination who to pull in for reviews.
* Discussed subproject maintainer setup - well received
   * Explained the need to earn trust and build relationships as contributor and importantly also reviewer. The list of experts can help people participate and Dain suggested we create another slack channel for core dev work rather than random dev as found in the current #dev channel. 
* Releases and breaking changes
   * Correctness fixes also seen as breaking changes 
   * Rebasing to newer releases is typically done one release at a time and when issues are found the next newer release is tried. This can result in chains of rebases until a good release is found.
   * We agreed to try and figure out how we can receive that information from other forks 
   * We need to discuss how to then use that information and potentially update release notes or some other documentation so that users can determine the quality of a specific release. Of course this is problematic since what constitutes a breaking issue varies widely. 
* Native file system support is slowly being adopted. So far no issues but we called out to report issues and send fixes.
* Java 22 adoption was questioned quite a bit. Some claim that they will have to hold back until the next Java LTS is used. The fact that this is transparent in the container and pointing that out seemed to help. We explain all the benefits and people reluctantly agreed that the fast pace of release and innovation is better than any alternative, so we just need to fine tune and adjust to feedback and issues.
* Iceberg - There is clear interest in ensuring Apache Iceberg keeps innovating. More details to follow
* Kubernetes - Numerous K8s operators exist, there is clear desire to have one operator in the Trino project, choice of implementation language is not so clear, Go is better since it is the native K8s language and has more support for operators, Java might fit better into the Trino community, Apple is interested in contributing their Go-based operator and also able to provide a subproject maintainer looking after the project Manfred should organize a follow up meeting with Apple, Stackable, Ubuntu, Starburst and others to sort out next steps
* Packaging
   * Only one company seems to be using the RPM, and they use the RPM in a docker container. Removing RPM could motivate them to refactor to the actual docker container and add their customisations 
   * Reproducible builds for Trino also allows anyone to build the exact RPM our build would produce
   * We might be fine with just removing the publishing and update docs initially 
   * A second phase could be to move the RPM out into a separate repo (like the trino-packages repo approach from Manfred)
   * We discussed multiple packages with less plugins and documenting how to add more for tarball and container, at this stage this looks like unavoidable work since we are adding more connectors and some are large due to FFI usage and native libraries (Lancedb), core will also get bigger for the same reason and usage in aircompressor
* Trino connector -  Bloomberg and Comcast are collaborating already and will send PR soon, Saj was not in attendance so not much more discussion happened
*  HTTP/2 -  wendigo provided update that we are close for internal communication, positive feedback from all, potentially need to consider opt in configuration at first to allow wide testing
* Client protocol
   * Dain and Mateusz talked about thought on performance improvements, 
   * Everything was well received as overdue ;-)
   * V2 protocol is also requested but no reason is really given, v1 improvements and other tooling might be sufficient
* OPA
   * Bloomberg talked about their efforts and work with Dain and others. 
   * They have dedicated engineers on it
   * Location of the code on trinodb would still help them progress faster so we should consider setting these repos up and making the subproject maintainers for the work around OPA standard format, rego scripts and tips to start the whole thing with Trino and OPA 
* Trino Gateway
   * Update of the progress was appreciated
   * Numerous attendants already use it or are planning to use it soon
   * Vision for the project overall is rather large and things are to be determined
   * Team got info from Dain on how to proceed around cluster status and authentication 
   * Functionality and library sharing with Trino will have to be looked at closer and it potentially tricky and a lot of work, airlift adoption helps

# Trino Contributor Call, 23 May 2024

[📹 Video recording with time stamps on YouTube](https://www.youtube.com/watch?v=0sWe5utSIqA)

**Attendees**

[mosabua](https://github.com/mosabua), [electrum](https://github.com/electrum), [dain](https://github.com/dain), [nineinchnick](https://github.com/nineinchnick), [brianwmunz](https://github.com/brianwmunz), [dprophet](https://github.com/dprophet), [findinpath](https://github.com/findinpath), [xkrogen](https://github.com/xkrogen), [jkylling](https://github.com/jkylling), [alprusty](https://github.com/alprusty), [marton-bod](https://github.com/marton-bod), [vgankidi](https://github.com/vgankidi), [osscm](https://github.com/osscm), [vagaerg](https://github.com/vagaerg), [walterddr](https://github.com/walterddr), [lxynov](https://github.com/lxynov), [mgorsk1](https://github.com/mgorsk1) Praveen Sadhu, Josh Yeh

**Topics, notes and action items**


* Jan Was ([nineinchnick](https://github.com/nineinchnick)) as new subproject maintainer for go client, grafana plugin, and helm chart
* Trino Fest and Trino Contributor Congregation in June - next Trino Contributor Call in July
* OpenLineage event listener plugin - PR finalization discussion - https://github.com/trinodb/trino/pull/21265, [mgorsk1](https://github.com/mgorsk1), [alprusty](https://github.com/alprusty), 
* Trino to Trino connector update 
   * Incoming PR soon from https://github.com/sajjoseph/trino/tree/add-trino-to-trino-connector
   * Further features to come from others as well
* LDAP group provider plugin
   * https://github.com/trinodb/trino/pull/20157
   * Author will pull out overloaded feature of mapping groups and roles, dain will then review towards merge
* Discussion around realtime dashboards
* Memory and Arrow connector discussion
* Discussion around embedding query engine (LocalQueryRunner test class)
* Pushdown and query passthrough
   * https://github.com/trinodb/trino/blob/master/core/trino-spi/src/main/java/io/trino/spi/connector/ConnectorMetadata.java#L1064
   * Varies across connectors, see for example https://trino.io/docs/current/connector/postgresql.html#pushdown
   * https://trino.io/docs/current/connector/postgresql.html#query-varchar-table
* Iceberg split rate limiting
   * https://github.com/trinodb/trino/pull/18214 dain or findepi to look 
* Client option for redirect
   * https://github.com/trinodb/trino/pull/21027 electrum to follow up
* Agg pushdown for Iceberg
   * https://github.com/trinodb/trino/pull/15832, electrum or findepi to look
* Add retry and jmx metrics while generating Thrift's delegation token [osscm]
   * https://github.com/trinodb/trino/pull/21000 electrum to look/merge
* Support for storage table management of materialized views
   * https://github.com/trinodb/trino/issues/21797
   * agreed to proceed with series of PRs, starting with language, then SPI, then connector
   * osscm to figure out next steps on their team, martint to help with initial PR
* Vectorized instruction usage and Java 22-related update (virtual threads)
   * https://github.com/trinodb/trino/pull/21465

# Trino Contributor Call, 24 Apr 2024

**Attendees**

[martint](https://github.com/martint), [mosabua](https://github.com/mosabua), [sajjoseph](https://github.com/sajjoseph),  [wendigo](https://github.com/wendigo), [nineinchnick](https://github.com/nineinchnick), [brianwmunz](https://github.com/brianwmunz), [bitsondatadev](https://github.com/bitsondatadev), [xkrogen](https://github.com/xkrogen), [virajjasani](https://github.com/virajjasani), [stoty](https://github.com/stoty), [kmurra](https://github.com/kmurra)

**Topics, notes and action items**

[📹 Video recording with time stamps on YouTube](https://youtu.be/k_6A0eOUv10)

* Status of upgrade to required Java 22
   * Trino works with Java 22
   * Trino 444 uses Java 22 in docker container
   * Requirement for Java 22 in general to follow in 446, 447, or 448
   * Java 23 also used in testing
   * No issues reports so far
* Discuss Phoenix connector usage
   * Security issue cause Trino project to contemplate removal
   * martint, mosabua and bitsondatadev discuss options about deprecating, reducing impact or removing connector
   * wendigo explain current and past approaches and issues, looking for help
   * stoty and virajjasani explain options and offer to help
   * see https://github.com/trinodb/trino/pull/20739 and others
   * mosabua to follow up on how to proceed with wendigo and martint
   * we are looking for people to help and people who use the connector
   * reasonable for connector to require phoenix 5.2.0 and explicitly declare and manage dependencies for newer hadoop, phoenix and hbase
* Incremental refresh materialized views ([#18673](https://github.com/trinodb/trino/issues/18673), [#20959](https://github.com/trinodb/trino/pull/20959))
  * mosabua explains that work is ongoing but nothing is there to report
* Lateral column alias support
   * kmurra explains proposal and discusses with martint
   * various complications such as shadowing aliases, usage in aggregation and window functions, and more
   * kmurra will file issue with research on how it works on other engines and more
   * kmurra to reach out to SQL spec workgroup
   * martint will help with input and eventually review of PR for planner and parser
* Trino REST API improvement
  * sajjoseph explains nextURI data in HTTP header values for usage with blue/green deployment and more behind load balancer or Trino Gateway
  * he will file issue to discuss more and probably send a PR 
  * same for some performance improvements

# Trino Contributor Call, 21 Mar 2024

9am PST

**Attendees**

[martint](https://github.com/martint), [electrum](https://github.com/electrum), [dain](https://github.com/dain), [mosabua](https://github.com/mosabua), [sajjoseph](https://github.com/sajjoseph), [jkylling](https://github.com/jkylling), [amoghmargoor](https://github.com/amoghmargoor), [marton-bod](https://github.com/marton-bod), [vgankidi](https://github.com/vgankidi), [osscm](https://github.com/osscm), [wendigo](https://github.com/wendigo), [monimiller](https://github.com/monimiller), [oneonestar](https://github.com/oneonestar), [alprusty](https://github.com/alprusty), [nineinchnick](https://github.com/nineinchnick), [Praveen2112](https://github.com/Praveen2112), [brianwmunz](https://github.com/brianwmunz), xingyuanlin, yathi, manoj narayanan, kasun indrasiri and others

**Topics, notes and action items**

* Request for speaker submissions for Trino Fest - call out by mosabua
* Trino Contributor Congregation after Trino Fest in person in Boston - call out to contact mosabua about attedance
* Discuss plans to move to Java 22, explained by mosabua, wendigo, martint, dain:
  * https://trino.io/blog/2024/03/13/java-22
  * https://github.com/trinodb/trino/issues/20980
  * Build and runtime already work with Java 22
  * One of next release will ship docker container with Java 22
  * A few releases later we will switch to Java 22 as requirement, looking for feedback and testers
  * going to include native code via aircompressor using foreign function support
  * Java 22 should reduce locking problems from gzip
  * JDBC driver and CLI will continue to stay with Java 8
  * various other code base segments will see new language and library feature adoption
  * V2 protocol might see adoption of new language and library features
  * preview features will only be adopted if we see significant benefits
  * we will also adopt Java 23, 24, 25 and so on soon after they are released
* Update on file system lead and related work - update from electrum
  * removal of Hadoop/Hive library usage completed in new native file system support, massive project and refactor
  * new FileSystemAPI is well designed, simple, clean, tested, no unneeded complexity
  * electrum acts as lead 
  * not all legacy features moved
  * looking for feedback from testing
  * docs will be updated more by mosabua
  * see https://trino.io/docs/current/object-storage.html
  * old hdfs code will only be for HDFS, other object storage usage will use new
  * currently planning to have all system disabled by default and require manual activation, looking for feedback on that behavior
  * s3 security mapping and other improvements in progress or based on input
* OpenTelemetry
  * proven to be VERY useful
  * great TCB episode, https://trino.io/episodes/57
  * looking for practical experience and PRs to add in other important places
* Merged separation of IR and AST - discussed by martint
  * separation of IR (internal representation) and AST (abstract syntax tree)
  * massive internal refactor
  * fixed many latent, dormant bugs
  * brings numerous performance improvements
  * great code simplification and improvement
  * separated as of 442 release, after series of very large PR, 
  * more cleanup work still ongoing, opportunity for future changes on IR, brings performance improvement, 
  * avoids lots of duplicate transforms, 
  * also removes internal caching needs, 
  * still a month or two of work ongoing, looking for feedback after that in terms of people working on separate forks and so on
* Discuss OkHTTP related regression around redirect - mosabua, electrum and wendigo
  * https://github.com/trinodb/trino/issues/21026 
  * Brought issue in Trino Gateway sync
  * Two separate fixes now available
  * electrum and mosabua to follow up and sync and help with review and decision making, 
  * redirect with auth can be considered a security risk, might want to restore old behavior, 
  * might also have to go through clients and update them if possible, needs to potentially be made explicit, 
  * also chat about http client in jdbc driver and other clients,
  * jetty client is too heavy, jdbc driver should probably use jvm http client
* Iceberg Aggregate Pushdown - mosabua and osscm will lead discussion to establish approach and then drive into more features and other connectors
* Call for reviewers, contributors, and maintainers - from mosabua, contact for guidance
* mosabua to plan next call in a few weeks
* Next call will be recorded and available on youtube channel

# Trino Contributor Call, 1 Feb 2024

9am PST

**Topics**

* Upgrade to Java 21 with Trino 436
* Test improvements initiative and [developer guide for testing](https://github.com/trinodb/trino/pull/19854)
* Trino Gateway progress update
* Trino Kubernetes Operator
* Default time precision switch to 6 https://github.com/trinodb/trino/pull/20290
* Parallel data transfer (aka V2 protocol) between clients and coordinator (+workers) in JDBC/CLI/other client interfaces.
* Parquet column encryption support
* [#18384 Rewrite partial top-n node to LimitNode or LastNNode](https://github.com/trinodb/trino/pull/18384)

**Attendees**

[martint](https://github.com/martint), [electrum](https://github.com/electrum), [dain](https://github.com/dain), [mosabua](https://github.com/mosabua), [sajjoseph](https://github.com/sajjoseph), [rice668](https://github.com/rice668), alok, [i-93](https://github.com/i-93), [colebow](https://github.com/colebow), [jkylling](https://github.com/jkylling), [amoghmargoor](https://github.com/amoghmargoor), [marton-bod](https://github.com/marton-bod), [vgankidi](https://github.com/vgankidi), [osscm](https://github.com/osscm)

**Notes and action items**

* Update on Java 21 provided, all done, no negative feedback from community
* Test improvements initiative and [developer guide for testing](https://github.com/trinodb/trino/pull/19854) is in progress and living document for further improvements
* Trino Gateway completed release 5, lots more improvements and progress ongoing, dev sync every second Wednesday, release 6 coming soon
* Trino Kubernetes operator - mosabua to start conversation to move forward similar to Trino Gateway subproject, looking for initial code contributions and then ongoing support and maintenance
* Default time precision change to 6
  * PR https://github.com/trinodb/trino/pull/20290
  * amoghmargoor will link to github issue
  * mosabua to update to roadmap issue and add tasks with martint and others
  * feature will need a switch since this will be NOT be backwards compatible
  * lots of impact on connectors, functions, and so on
  * testing need will be significant
* Client protocol
  * no active work going on according to dain
  * parallel transfer to clients probably best to use object storage filesystem as proxy, parallel write by trino, parallel read by client
  * mostly aimed at python and related workloads
  * streaming in parallel from memory is not restartable
  * lots of discussion about Arrow/ADBC, not suitable as protocol for Trino since has limited scope below what Trino offers in terms of data types and such, also tightly tied to Spark only, very limited interoperability, security issues
  * in the long run Trino might end up with arrow support for import/export or so, only for interoperability due to problems of Arrow, 
  * Arrow not suitable for native use in Trino
* Separate aspect is trino to trino cluster communication
  * jdbc just a current approach
  * potential to create separate protocol for trino to trino
  * communication in cluster is implementation details, arrow not suitable at all, no benefits
* Parquet column encryption
  * in progress with amoghmargoor, 
  * blocked by hadoop dependency, 
  * trino filesystem no longer uses hadoop deps
  * amoghmargoor will reimplement in collab with electrum
  * mosabua followed up - details at https://github.com/trinodb/trino/pull/20069
* Alluxio caching
  * PR for Delta Lake from jkylling is ready for merge
  * PR for docs in progress with mosabua
  * Iceberg and Hive support coming in quick follow up PRs
  * Rubix removal PR is ready as well
  * Potential for everything to land together in 439
  * mosabua to follow up on coordination 
* Iceberg agg pushdown
  * osscm working with findepi on multiple PRs
  * including work in Iceberg project, and ideas for future PRs
  * electrum to help
* Secondary index and aggregate index, Iceberg
  * osscm working with Iceberg and Trino community
  * rice668 working on another(?) implementation
  * mosabua to connect and start thread with electrum and findepi
* Rewrite partial top-n node to LimitNode or LastNNode
  * PR from rice668
  * Assumption of all files being sorted and having correct ordering might be problematic
  * martint to chime in with input and potential ideas, https://github.com/trinodb/trino/pull/18384 
  * mosabua to help coordinate meeting / sync

# Prior events

Prior events include various calls and the first Trino Contributor Congregation at Trino Summit 2022.
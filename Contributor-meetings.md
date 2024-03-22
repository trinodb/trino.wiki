The Trino project organizes regular meetings with contributors to improve collaboration with maintainers and among contributors. This space acts is used to plan upcoming meetings and provide meeting minutes after the event.

# General information

* Trino Contributor Congregations are in-person meetings. 
* Trino Contributor Calls are virtual events. 
* Anyone can attend. 
* Attendees can request invites from the Trino dev rel team (Manfred Moser, Cole Bowden, Brian Olsen) on slack. 
* Attendees can also just join on the day, connections details will be announced just prior to the event on slack.
* Event dates are announced on [slack](https://trino.io/slack), [LinkedIn](https://www.linkedin.com/company/18987599/admin/feed/posts/), and added to the [Trino events calendar](https://trino.io/community#events).
* Topics can be suggested prior to the event by updating this page or during the meeting.

# Trino Contributor Call, 21 Mar 2024

9am PST, contact Manfred Moser for invite or use https://starburstdata.zoom.us/j/97118763478?pwd=UU9KRmF6NmpXa0dWTUlXM282WEV1UT09

**Attendees**

[martint](https://github.com/martint), [electrum](https://github.com/electrum), [dain](https://github.com/dain), [mosabua](https://github.com/mosabua), [sajjoseph](https://github.com/sajjoseph), [jkylling](https://github.com/jkylling), [amoghmargoor](https://github.com/amoghmargoor), [marton-bod](https://github.com/marton-bod), [vgankidi](https://github.com/vgankidi), [osscm](https://github.com/osscm), [wendigo](https://github.com/wendigo), [monimiller](https://github.com/monimiller), [oneonestar](https://github.com/oneonestar), [oneonestar](https://github.com/oneonestar), [alprusty](https://github.com/alprusty), [nineinchnick](https://github.com/nineinchnick), [Praveen2112](https://github.com/Praveen2112), xingyuanlin, brian munz,  yathi, manoj narayanan, kasun indrasiri and others

**Topics, notes and action items**

* Request for speaker submissions for Trino Fest - call out by mosabua
* Trino Contributor Congregation after Trino Fest in person in Boston - call out to contact mosabua about attedance
* Discuss plans to move to Java 22, explained by mosabua, wendigo, martint, dain:
  * https://trino.io/blog/2024/03/13/java-22
  * 
* Update on file system lead and related work
* Merged separation of IR and AST
* Discuss OkHTTP related regression - https://github.com/trinodb/trino/issues/21026
* Call for reviewers, contributors, and maintainers
* Iceberg Aggregate Pushdown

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
The Trino project organizes regular meetings with contributors to improve collaboration with maintainers and among contributors. This space acts is used to plan upcoming meetings and provide meeting minutes after the event.

# General information

* Trino Contributor Congregations are in-person meetings, typically run the day after Trino Fest or Trino Summit.
* Trino Contributor Calls are virtual events, typically scheduled for every fourth Thursday of the month.
* Anyone can attend. 
* Attendees can request invites from the Trino dev rel team (Manfred Moser (@mosabua), Cole Bowden (@colebow), Brian Olsen (@bitsondatadev)) on slack. 
* Attendees can also just join on the day, connections details are announced just prior to the event on slack or on this page.
* Event dates are announced on [slack](https://trino.io/slack), [LinkedIn](https://www.linkedin.com/company/18987599/admin/feed/posts/), and added to the [Trino events calendar](https://trino.io/community#events).
* Topics can be suggested prior to the event by updating this page or during the meeting.
* [📹 Video recordings are posted on the dedicated YouTube playlist](https://www.youtube.com/playlist?list=PLFnr63che7wYkKTBWGulzVbzLSV_wrSBq&playnext=1&index=1) starting with the April 2024 call.
* Meeting notes and other details are captured on this page. 

# Trino Contributor Call, 27 Jun 2024

Potential topics:

* Recap of Trino Contributor Congregation
* Project Swift - https://github.com/trinodb/trino/issues/22271
* Discuss proposal to work on CBO improvements - see https://github.com/trinodb/trino/issues/21785, proposed by [devozerov](https://github.com/devozerov)

# Trino Contributor Congregation, 14 June 2024

In person only event in Boston following Trino Fest. Contact Manfred Moser for invite and registration info.
9:00 - 14:00 EST

* Slide deck for agenda available at https://trino.io/assets/blog/trino-fest-2024/trino-contributor-congregation-202406.pdf
* Trino Gateway slide deck available at https://trinodb.github.io/trino-gateway/assets/misc/trino-gateway-status-at-tcc-202406.pdf

**Attendees**

[mosabua](https://github.com/mosabua), [dain](https://github.com/dain), [colebow](https://github.com/colebow), [jkylling](https://github.com/jkylling), [dprophet](https://github.com/dprophet), [findinpath](https://github.com/findinpath), [xkrogen](https://github.com/xkrogen), [alprusty](https://github.com/alprusty), [marton-bod](https://github.com/marton-bod), [osscm](https://github.com/osscm), [wendigo](https://github.com/wendigo), [andythsu](https://github.com/andythsu), [vishalya](https://github.com/vishalya), [mattstep](https://github.com/mattstep), [georgewfisher](https://github.com/georgewfisher), [Ishan](https://github.com/Riddle4045), [Oleg Savin](https://github.com/olegsavin), [James Petty](https://github.com/pettyjamesm), 
Chenren	Shao, Dai Osaki, Ruhollah Farchtchi, Xuanyu Zhan, [Y Ethan Guo](https://github.com/yihua), Lei Xu, Vijaj Chakilam and others.

**Topics, notes and action items**



tbd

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
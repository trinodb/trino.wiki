## JMX

Presto exposes a huge number of metrics via JMX. This list provides a starting point for things you might want to monitor.

### JVM

* Heap size: `java.lang:type=Memory:HeapMemoryUsage.used`
* Thread count: `java.lang:type=Threading:ThreadCount`

### Presto

* Active nodes: `presto.failureDetector:name=HeartbeatFailureDetector:ActiveCount`
* Active queries: `presto.execution:name=QueryManager:RunningQueries`
* Failed queries (all): `presto.execution:name=QueryManager:FailedQueries.FiveMinute.Count`
* Failed queries (internal): `presto.execution:name=QueryManager:InternalFailures.FiveMinute.Count`
* Failed queries (external): `presto.execution:name=QueryManager:ExternalFailures.FiveMinute.Count`
* Failed queries (user): `presto.execution:name=QueryManager:UserErrorFailures.FiveMinute.Count`
* Input data bytes: `presto.execution:name=TaskManager:InputDataSize.FiveMinute.Count`
* Input rows: `presto.execution:name=TaskManager:InputPositions.FiveMinute.Count`
* Queries started: `presto.execution:name=QueryManager:StartedQueries.FiveMinute.Count`
* Execution latency (P50): `presto.execution:name=QueryManager:ExecutionTime.FiveMinutes.P50`
* Free memory (general pool): `presto.memory:type=ClusterMemoryPool:name=general:FreeDistributedBytes`
* Free memory (general pool): `presto.memory:name=general,type=ClusterMemoryPool:FreeDistributedBytes`
* Input data rate (P90): `presto.execution:name=QueryManager:WallInputBytesRate.FiveMinutes.P90`

### Hive Connector

* HDFS NameNode latency (P99): `presto.plugin.hive:name=hive,type=NamenodeStats:ListLocatedStatus.Time.OneMinute.P99`

### Notes

Many of these metrics are actually a complex metric object such as a `CounterStat` that has a collection of related 
metrics. For example, `InputPositions` has `InputPositions.TotalCount`, `InputPositions.OneMinute.Count`, etc.
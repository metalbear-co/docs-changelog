---
title: Operator Changelog
date: 2023-08-15T00:00:00.000Z
lastmod: 2026-12-31T00:00:00.000Z
draft: false
images: []
weight: 100
toc: true
tags:
  - team
  - enterprise
description: >-
  The release changelog for the mirrord operator.
---

## 3.253.0 - 2026-12-31


### Infrastructure

- The branch database CRD accepts the `containerUpload` migration flavor.


### Added

- Container migrations of a database branch can run an uploaded local folder.
- Kafka queue splitting supports apps that subscribe to topics by regular
  expression. A `topic` value that starts with `^` is read as a regular
  expression, the way librdkafka reads it, and every topic it matches is split,
  including one created while the split runs. A matched topic that's deleted
  while the split runs is no longer read, and the split goes on with the
  others. Two kinds of split keep the topics they started with: that of a Kafka
  Streams app, and that of queues in different consumer groups that read the
  topic from the same place in a mounted file. There, a topic created while the
  split runs is not split, and deleting a matched topic can end the split. The
  app picks up the new topic once the split ends, from where its
  `auto.offset.reset` says, so with `latest` it skips what was sent before
  that. The operator's Kafka user needs the `Describe` permission on every
  topic the expression matches, or the app stops reading the topics it lacks it
  on while the split runs. No change to `MirrordSplitConfig` is needed.
- Support `container` migrations on ClickHouse entries of a
  `MirrordSplitConfig`. A session on a mirrord CLI older than 3.302.0 fails if
  it requests a ClickHouse entry that has `migrations`, so set it only once
  everyone who uses the entry has upgraded.


### Fixed

- On a self-hosted license server, replacing the license no longer empties the
  dashboard's Clusters tab and feature gate hits. If the new license has the
  same subscription, users who took a seat in the current billing month keep it
  (the month restarts when the new license has a new start date), and reports
  from operators that still hold the old license, for up to an hour, are
  counted instead of dropped. The server logs each of them with both license
  hashes. Upgrade the license server before you replace the license, so that it
  can link the seats from before the upgrade.

## 3.252.0 - 2026-12-29


### Security

- In a multi-cluster setup, the primary's `PreviewSession`, and `mirrord
  preview wake` through the primary, no longer show the pod output of a preview
  that runs on another cluster, only the first line of why it or its
  `sync.prepare` command failed. `status.failureLogs` is always empty there:
  read the output with `mirrord preview logs`. Upgrade the primary to get this,
  and any member older than 3.244.0, whose messages have the output on their
  first line. The primary also removes the output it already stored once it
  next syncs with that cluster.


### Changed

- In a multi-cluster setup, a session that no client has reached yet is now
  closed after 480 seconds by default instead of 180, because its start may
  first wait for the previous queue split of the same target to shut down. If
  you set `operator.sessionSetupDeadlineSeconds` or
  `operator.multiCluster.sessionSetupDeadlineSeconds` yourself and use queue
  splitting, raise them to 480 or more, and higher if sessions split queues on
  more than two clusters. Upgrade the operator on every cluster, since an older
  one still closes such a session after 180 seconds. The operator logs a
  warning on startup when `operator.maxSessionTimeSeconds` is not above the
  setup deadline.


### Fixed

- A ClickHouse branch no longer fails when a materialized view sorts by name
  before the tables listed with it in copy mode `empty`, or, in any copy mode,
  before a materialized view that its `FROM` starts with. Loading a branch no
  longer runs the materialized views that write to a copied table, which used
  to add its rows again and make totals too high: create such a branch again to
  correct them. The exception is a view that another one needs while the branch
  loads, such as in a `JOIN`: it can still add its rows, and a warning names
  it. A plain view in `copy.tables` no longer fails the branch, a warning names
  the views in `copy.tables` whose filter is not used, and the error for
  entries that match nothing names all of them.
- A ClickHouse branch no longer takes messages meant for the source: its copies
  of tables that take messages or files (Kafka, RabbitMQ, NATS, S3Queue,
  AzureQueue and FileLog) are not connected. A branch created earlier stays
  connected until it expires or you delete it. Such tables, dictionaries, and
  views that run as a named user can now be copied. On the branch, such a view,
  and a dictionary that reads its own server through `localhost`, use the
  branch's own user. A dictionary that logs in to another server with a
  password is created but can't load, because the source hides the password.
  Copy mode `all` also brings the rows of a materialized view that stores its
  rows itself, when its `FROM` starts with a table that takes messages or
  files.
- A branch whose pod is replaced after an admin moved its data to another
  volume fails with the reason, instead of coming back without its own data.
- A preview environment no longer fails at once when the operator restarts
  while the pod of one of its database branches is being replaced. It waits up
  to two minutes for the new pod.
- A preview no longer fails when a Kubernetes API request that reads its
  target, attaches it to its database branches or updates its status is lost or
  fails for a moment, while the preview starts or while a restarted operator
  picks it up again. The operator makes such a request again, also when it gets
  no answer within 30 seconds. Local sessions get the same when they attach to
  their database branches.
- A queue splitting session that starts while the previous split of the same
  target is still shutting down no longer fails with `the session could not
  start in time`. It waits up to 5 minutes for that shutdown, which includes
  the time the target's old pods take to stop, and that wait does not count
  against the time limit of its own start. This applies to every queue type, to
  copied targets, and to preview environments, whose own
  `creation_timeout_secs` still applies.
- In multi-cluster mode, later sessions can reuse a running `copy_target` copy,
  and its queue split and scale-down last until the copied pod is deleted. A
  `helm uninstall` of the Primary deletes the copies in use. Upgrade the
  Primary, and run Operator `3.231.0` or later on the workload clusters.
- When the pod of a PostgreSQL, MySQL, MariaDB, MongoDB or ClickHouse branch is
  replaced, the new pod starts on the branch's volumes without copying the
  source database again, so the branch comes back even while the source is
  down. The source is still copied again when an admin set `dbPod.initVolume`,
  and when the pod was lost before the operator upgrade.
- `mirrord preview status` and the new `BranchesReady` condition of a
  `PreviewSession` say which database branch of a preview is being rebuilt, was
  deleted, or failed, and with which error. The outage does not change the
  preview's phase, and both clear once the branch is back. In a multi-cluster
  install, the Primary needs this release.

## 3.251.0 - 2026-12-28


### Added

- In a multi-cluster install, a preview can use a branch database that was
  built on another cluster, also when that cluster does not run the preview's
  target. Give both services the same branch `id`, in namespaces of the same
  name: the preview runs where its target runs, and reaches the branch through
  the primary operator, with no load balancer and no route between the
  clusters. The branch stays up for as long as such a preview uses it. The
  mirrord policies of the preview's cluster apply to the branch too. The
  primary and the preview's cluster both need this version. A Redis Cluster
  branch cannot be used this way, and the preview fails with the reason.


### Changed

- In a multi-cluster install that builds branch databases on the default
  cluster (`operator.multiCluster.dbBranches.location: default-cluster`, the
  default), a new branch for a target that only another cluster runs fails at
  once. The error names the clusters that run the target, and says how to build
  branches where their target runs, or how a preview can share a branch of the
  default cluster.

## 3.250.0 - 2026-12-28


### Infrastructure

- With `operator.shareIngress.shareDomain` set, the operator listens on port
  4981, exposed as the `share` port of the operator Service, for the share-link
  requests that `mirrord-share-ingress` sends it. The listener doesn't
  authenticate its callers, so allow only `mirrord-share-ingress` to reach that
  port, for example with a NetworkPolicy. The `mirrord-share-ingress` chart
  gets the `shareIngress.operatorUrl` and `shareIngress.operatorCa` values.

  The `mirrordclustersessions` and `previewsessions` CRDs get a status field
  that says which share links go through the operator. If you apply the CRDs
  separately from the chart, apply them before you upgrade the operator:
  without the fields, share links go through the target's Service, and the
  operator refuses to share sessions in mirror and off mode.

  To roll back, roll back the `mirrord-operator` chart with its CRDs rather
  than only `operator.imageTag`. An older operator image can't deliver the
  links that go through the operator, so these links fail for as long as the
  CRDs keep the fields.

  Before you roll back the `mirrord-operator` or `mirrord-share-ingress` chart,
  end the share sessions in mirror and off mode. After the rollback, requests
  to their links reach the target's own application.


### Added

- Preview environments mint a per-service share link
  (`<service>--<key>.<shareDomain>`, or
  `<service>--<key>-<suffix>.<shareDomain>` when
  `operator.shareIngress.stableSlugs` is off) for every shareable service under
  the same preview key when `operator.shareIngress.shareDomain` is set. Each
  service in a multi-service preview gets its own shareable URL, while the
  first shareable session under that key keeps the key-level link
  (`<key>.<shareDomain>`, or `<key>-<suffix>.<shareDomain>` when `stableSlugs`
  is off). Upgrade `mirrord-share-ingress` together with `mirrord-operator`
  (ideally `mirrord-share-ingress` first) so per-service share links route
  without downtime. With mirrord CLI versions before 3.274.0, the key-level
  link can move to another service when several services are replaced at the
  same time.
- Share links can reach the session through the operator instead of the
  target's Service, so the target's own application never receives a visitor's
  request. Sessions in mirror and off mode can therefore be shared too, with a
  mirrord version whose `mirrord exec --share` supports these modes. Such a
  version uses this path for sessions that steal as well, while links of
  sessions started with an older mirrord still go through the Service. Share
  links of previews also use this path, so previews that mirror their ports
  answer visitors from the preview pod. Upgrade the `mirrord-share-ingress`
  chart to this release together with the operator. With an older
  share-ingress, every link goes through the Service, and the operator refuses
  to share sessions in mirror and off mode and asks to upgrade it.
- `mirrord subscribe` reports the requests that share-link visitors send to a
  session with `"mode": "share"`, instead of `"steal"`.


### Changed

- A `databaseName` rule in a mirrord policy's `.dbBranching.block` now also
  limits the row filters in `copy.tables` of the ClickHouse, CockroachDB,
  MariaDB, MySQL, PostgreSQL and SQL Server branches it is checked against,
  whatever their source is called. A filter with a subquery, a `UNION`, a
  comment, a backslash, a function outside the list in the policies docs, or
  syntax that a plain condition does not have blocks the branch, because the
  operator cannot tell whether it reads the blocked database. A branch made
  with such a filter before the upgrade can no longer be used under the rule:
  rewrite the filter and delete the branch. Branches of targets without such a
  rule are not affected.
- A mirrord policy that blocks database branches by `databaseName` now ignores
  case for SQL Server, MySQL, and MariaDB, so a rule for `orders` also blocks
  `ORDERS`, including sessions on branches made before the upgrade. On a server
  that keeps the two apart, the rule blocks both databases.
- A mirrord policy with a `bucket` rule now also blocks every S3 branch whose
  source is an access point, whichever bucket that belongs to, since an access
  point alias got past the rule. This includes sessions and previews on
  branches made before the upgrade. Use the bucket's own name as the source, in
  a branch with a new `id`. In a multi-cluster install, upgrade the cluster
  that builds the branches.
- File sync in preview environments hashes files faster on arm64 nodes.
- When a share link goes through the operator, visitors get an error page while
  the shared application isn't listening on the link's port, instead of the
  target's response. For a local session, the page names the ports the
  application listens on. This applies to previews, and to sessions started
  with a mirrord version that can share sessions in mirror and off mode; links
  of older mirrord versions still get the target's response.


### Fixed

- A CockroachDB, SQL Server or Spanner branch with copy mode `empty` now gets
  the tables listed in `copy.tables` with their rows, narrowed by their
  filters, as documented. Such a branch used to start with no tables at all. It
  gets none of your views, and no foreign keys to tables that are not listed.
  On SQL Server it also gets no function or procedure that is schema-bound to a
  view or to a table that is not listed, and on Spanner no change streams,
  property graphs or roles. An entry that names no table fails the branch with
  a message that names it. So does a listed table that can't exist without one
  that is not listed, such as a Spanner table interleaved in it. Such a branch
  now reads the source, so it needs the same access to it as copy mode `schema`
  with `tables`, and a `MirrordPolicy` that allows only `empty` does not stop
  those rows. If the application or its migrations create the tables
  themselves, remove `tables` from the copy settings to keep starting from an
  empty database.
- A PostgreSQL branch now gets the rows of a partitioned table listed in
  `copy.tables` without a filter, instead of an empty table. A row that two
  entries cover is copied once, where it used to be copied twice, or fail the
  branch on a primary key, when one of the entries had a filter. An entry that
  names a partition decides over the entry of its partitioned table, and of two
  names for one table, such as `users` and `public.users`, the one with a
  filter decides. With `copy.tables`, the rows of a foreign table or partition
  are no longer copied, also with `--include-foreign-data` in `dump_args`,
  since the branch's foreign table reads them itself, and a filtered entry that
  names a view or a foreign table is refused. So is a filter with an `ORDER BY`
  or a `LIMIT` when another entry or a foreign partition holds some of the
  table's rows. A partitioned table is read with all its partitions, also those
  whose rows are then left out, which takes time and fails the branch when a
  foreign partition's server can't be read. To avoid that, add a filter on the
  partition key that rules those partitions out, or list a pattern that matches
  every partition, such as `events*`. An entry or a pattern that matches a
  partitioned table but not its partitions does not follow `dump_args`: the
  rows of a partition that `--exclude-table-data` leaves out are copied, those
  of a partition that `--table` names are copied twice, and the branch fails
  when `--exclude-table` or `--exclude-schema` keeps the partition itself off
  it. Rule the partition out with a filter too, or list a pattern that matches
  the partitions as well, which follows `--exclude-table` and
  `--exclude-table-data`.
- A PostgreSQL branch with copy mode `empty` now gets the tables listed in
  `copy.tables` with their rows, narrowed by their filters, as documented. Such
  a branch used to start with no tables at all. It gets none of your views, and
  no foreign keys to tables that are not listed. A function that is tied to a
  table that is not listed, by an argument or return value of its row type or a
  `BEGIN ATOMIC` body, is left out too, with the defaults, checks and generated
  columns of listed tables that use it, and the branch fails if an index or a
  row-level security policy uses it. An entry that names no table fails the
  branch with a message that names it, and `dump_args` now apply to such a
  branch too. Such a branch now reads the source as copy mode `schema` does, so
  the source user needs access to all its tables, or `dump_args` that leave
  some out, the branch image needs the source's extensions, and a source URL
  with `sslmode=verify-full` or `verify-ca` needs `sslmode=require` instead. A
  `MirrordPolicy` or `MirrordClusterPolicy` whose
  `dbBranching.allowedCopyModes` has only `empty` therefore no longer keeps
  source rows out of PostgreSQL branches. To keep them out, block the database
  under `dbBranching.block`, which blocks its empty branches too. If the
  application or its migrations create the tables themselves, or types and
  functions that the source has, remove `tables` from the copy settings to keep
  starting from an empty database.
- A SQL Server branch now copies the rows of system-versioned (temporal)
  tables, and of other tables with a `PERIOD FOR SYSTEM_TIME`, with the times
  they have on the source. A branch that copied a history table used to fail
  with `Failed to import data for table`. The old rows come along with copy
  mode `all`, or when the history table is listed in `copy.tables`, and the
  history table has to be in the `dbo` schema, like every table whose rows a
  branch copies. If a security policy covers such a table, or a view or
  function created `WITH SCHEMABINDING` reads it, SQL Server can refuse the
  source's times and the old rows. The branch then starts without them.
- A Spanner branch that copies rows now loads each table after the tables it is
  interleaved in or refers to with a foreign key. The branch could fail to
  start when such a table came first by name. Tables that refer to each other
  can still fail it.
- A mirrord policy that blocks ClickHouse branches by `databaseName` now also
  checks the branch's `name`, which is the database the branch copies. Branches
  made before the upgrade are not checked for this again, so delete any that a
  rule should block.
- A mirrord policy that blocks CockroachDB branches of `orders` now also blocks
  `<cluster>.orders`, the form CockroachDB Cloud takes. On a self-hosted
  server, this includes a database whose own name is `eu.orders`. Branches made
  before the upgrade are not checked for this again, so delete any that a rule
  should block.
- A session that asks for copy mode `empty` on a `MirrordSplitConfig` entry
  with another copy mode now gets a branch without the `tables` or
  `collections` that the entry lists for its own mode. On MySQL, MariaDB and
  ClickHouse such a branch used to get the listed tables with their rows. An
  entry whose own copy mode is `empty` keeps its list, and the additional
  databases of a PostgreSQL entry keep their own copy settings.
- Fixed database branches that got past a mirrord policy blocking their source
  by name, because the source name was read as something else: `dbname=orders`
  or `-dorders` for PostgreSQL, `--all-databases` for MySQL and MariaDB, and
  `x/../orders` for Spanner. These names are now taken as written, so a copy
  from a PostgreSQL source whose name is a connection string fails with "does
  not exist". For PostgreSQL, a name longer than 63 bytes is also checked as
  the server shortens it. Branches made before the upgrade are not checked for
  this again, so delete any that a rule should block.
- In a multi-cluster session, the primary operator now closes its connection to
  a cluster that sends nothing for 5 minutes, for example because a firewall
  dropped the connection without notice. When a cluster's connection ends while
  mirrord is connected, mirrord's internal proxy log now names the cluster. As
  before, the session goes on with the other clusters until mirrord needs the
  lost one.
- In a multi-cluster setup, a cluster that does not answer no longer blocks the
  status updates of the other clusters. The primary operator now reports that
  cluster as failing.
- In a multi-cluster setup, a cluster that does not answer no longer delays the
  end of a session on the other clusters.
- In a multi-cluster setup, a cluster that does not answer no longer stops
  changes to `MirrordSplitConfig`, `MirrordPropertyList` and
  `MirrordWorkloadQueueRegistry`, or their deletion, from reaching the other
  clusters. When a cluster fails or does not answer a deletion, the operator
  now tries again for about 90 seconds before the resource goes, and logs which
  clusters may still have a copy to delete by hand.
- In a multi-cluster setup, a cluster that failed to load when the primary
  operator started, for example because of its credentials, is now reported in
  `connected_clusters` with an error, instead of being left out.
- In a multi-cluster setup, one lost connection to a cluster no longer fails
  the requests that create and check a session there. It also no longer makes
  that cluster's operator look too old for a feature, or leaves a workload at
  zero replicas when the connection is lost while a `scale_down` copy target is
  being created. The primary operator now makes these requests up to 3 times,
  the list of the split configs up to 5 times, and gives up on opening a
  connection to a cluster after 30 seconds.
- In a multi-cluster setup, the primary operator now finds out within 45
  seconds when its connection to another cluster's Kubernetes API was dropped
  without notice, for example by a firewall. The requests waiting on it fail,
  and the next one opens a new connection. The same happens when that cluster
  answers nothing at all for that long. Before, requests to a healthy cluster
  could go unanswered for many minutes.
- Share links open when the ingress in front of `mirrord-share-ingress`
  forwards requests over HTTP/2 cleartext (h2c), instead of answering every
  visitor with a 502.
- The operator now tries again when it loses the connection to the Kubernetes
  API server while it reads policies, TLS steal configs, split configs or a
  branch database.
- When a multi-cluster `copy_target` session with `scale_down` ends, the
  primary operator asks a cluster that fails or does not answer again, for
  about 90 seconds, to scale the target back up.
- While a `mirrord exec` session pauses a preview, `kubectl get
  previewsessions` shows it as `Paused` and not ready, and `mirrord preview
  status` as `paused` (`unknown` on a CLI older than 3.251.0), instead of as a
  running preview without pods. When the pause ends, it goes through `Waiting`
  back to `Ready`, or straight to `Idle` if it was idle. If you use share
  links, upgrade the share-ingress chart together with the operator, or the
  link of a paused preview answers "not found".

## 3.249.1 - 2026-12-24


### Fixed

- A PostgreSQL branch reads the schema and the rows of a database from one
  snapshot of the source, so a migration that runs during the copy no longer
  mixes with it. The copy needs a second connection to the source and keeps a
  transaction open there, and starts over when a table it still had to read was
  truncated, rewritten, dropped or renamed. When the source allows only one
  connection or cannot keep the snapshot, the copy runs without one, as before.
  If jobs on the source often truncate tables, raise the branch's
  `creation_timeout_secs` (60 by default), since each start copies the data
  again.
- Fixed Google Pub/Sub splits failing to start when Pub/Sub is slow to answer
  or drops a request that creates a temporary topic or subscription.
- Fixed SQS queue splitting sometimes deleting the temporary queue the deployed
  workload reads, along with a message in it, when a split ended or when the
  operator later found a kept queue empty. SQS's message counts can miss a
  message sent just before them, so the operator now deletes that queue only
  once it stays counted empty for two minutes, and a count that shows messages
  or fails starts those two minutes over. A split that ends with that queue
  empty therefore leaves it for two minutes or more before the operator deletes
  it, while the split config's `Drained` status reports nothing kept. Meanwhile
  the operator logs "Unused SQS main output queue counted empty; counting it
  again before deleting it, since an SQS count can miss a message sent just
  before it", and then "Unused SQS main output queue stayed counted empty;
  deleting it".
- Fixed the mirrord version that the operator names for label targets in
  multi-cluster sessions. They need mirrord `3.300.0` or later, not `3.301.0`
  as the error of a primary that runs no workloads and the 3.249.0 changelog
  say.
- Fixed the operator deleting a Google Pub/Sub topic or subscription of yours
  when a split asked for its name and failed to start. This needed a
  `tmpNameTemplate` without `{{RANDOM}}`. With such a template, the operator's
  service account now also needs `pubsub.topics.get` on the temporary topics,
  next to `pubsub.subscriptions.get` on the temporary subscriptions: without
  them, what the split does not delete itself, for example after a crash or a
  failed start, stays until you delete it. What an earlier operator version
  recorded before the upgrade can still be deleted by name.
- In a multi-cluster setup, a token refresh that Azure rejects with
  `AADSTS700024` no longer cuts off a workload cluster with `authType: aks`
  until the operator restarts. That code means that the operator pod's own
  token had expired or that a clock was off, so the operator now retries, with
  waits of up to 15 minutes. The warning for a failed refresh now says what to
  check in the Azure setup.
- In a multi-cluster setup, one failed lookup of the operator's AWS credentials
  during a token refresh no longer cuts off a workload cluster with `authType:
  eks` until the operator restarts. The operator now retries after 1 second and
  then waits longer after each failure, up to 15 minutes. Each failure logs a
  warning that says what to check in the IAM setup.
- With a share domain configured, a preview environment no longer receives
  requests of a session whose key starts with the preview's key, such as
  `pr-12` for the preview `pr-1`. Special characters in a key, such as `.` or
  `+`, only match themselves, so the share link of a preview with `+` in its
  key works too. For a preview with its own `http_filter`, upper and lower case
  in a key count as different too. Running previews get the fix when the
  operator is upgraded. A preview's own `http_filter` still applies as written,
  and so does the default one that the CLI wrote when it started the preview,
  until the preview is started again with a newer CLI. A preview and a local
  session that both use a header filter for the same key now conflict also when
  the filters are worded differently: a `mirrord exec` session pauses the
  preview, and a preview can't start while such a session runs. A policy whose
  `headerFilter` spells out the `.*` parts of the old share filter literally
  now refuses previews that steal traffic and have share links. Change it
  before the upgrade, for example to `baggage: .*mirrord-session=.+`.

## 3.249.0 - 2026-12-24


### Infrastructure

- The ClusterRole `mirrord-operator-envoy-remote` on the workload clusters of a
  multi-cluster install now grants the primary operator `get` on `jobs` and
  `cronjobs` also when no database branching is enabled, since a session copies
  a Job or a CronJob from the cluster that has it.
- The `mirrord-operator-preview-copies` ValidatingAdmissionPolicy also refuses
  writes of the `operator.metalbear.co/preview-kafka-branch-relay` annotation
  from callers that may not create `mirrordclustersessions` cluster-wide. The
  operator sets it on the copies of a multi-cluster preview that reach the
  Default cluster's Kafka broker through a relay. If you apply that policy
  apart from the chart, add the key to its `annotationKeys`.
- With `kafkaSplitting` and `kafkaBranching` on, the operator's ClusterRole can
  `delete` `mirrordclusterkafkabranches`. In a multi-cluster install, the
  ClusterRole `mirrord-operator-envoy-remote` on the workload clusters grants
  the primary operator `get`, `list`, `watch`, `create`, `patch` and `delete`
  on them, a primary that runs workloads can port-forward to the broker pods of
  its own cluster and, with preview environments or any kind of branching on,
  `get` and `list` `branchtunnels`, the tunnel endpoint of its own operator,
  and the operator's Service and Deployment on every workload cluster open port
  4980, which the Kafka branch relay pods in the operator's namespace connect
  to. If your network policies limit traffic inside that namespace, allow the
  relay pods to reach that port.


### Added

- A multi-cluster session now starts only on the workload clusters that have
  its target, instead of failing when one of them does not. To find them, the
  primary asks its workload clusters for the target when a session starts, and
  a cluster that does not answer within 10 seconds fails that start with its
  name. When the default cluster does not have the target, the first cluster by
  name that has it answers the session's file, environment and DNS requests and
  carries its outgoing traffic. That cluster also creates the temporary queues
  when the session splits queues. Such a session can use database branching
  only with `operator.multiCluster.dbBranches.location` set to
  `target-cluster`; the primary refuses it otherwise. A session with
  `copy_target` runs its copy on that cluster too, and `scale_down` scales the
  target down on every cluster that has it. Only the primary's operator needs
  this version, with two exceptions. Copying a Job or a CronJob off the default
  cluster needs the workload cluster's chart upgraded too, and Kafka branching
  off the default cluster needs the operators of the default cluster and of the
  target's cluster upgraded too.
- In a multi-cluster install, a preview now runs only on the workload clusters
  that have its target. When the default cluster does not have the target, the
  preview runs from the first cluster by name that has it. Such a preview can
  use database branching only with `operator.multiCluster.dbBranches.location`
  set to `target-cluster`, and then runs where its branches were built.
  `mirrord preview status`, `logs` and `wake`, and code sync, follow the
  preview to that cluster. A preview that no cluster can run fails at once with
  the reason, such as a target that no cluster has. Before, a preview whose
  target was not on the default cluster failed, and a cluster without the
  target got a copy that could not start. Only the primary's operator needs
  this version, and `operator.previewEnv` must be on in the charts of the
  primary and of every cluster that has the target.
- In a multi-cluster install, database branches can be built on a cluster that
  has the target instead of always on the default cluster. Set
  `operator.multiCluster.dbBranches.location` to `target-cluster` in the
  primary's chart: a branch is then built on the default cluster when it has
  the target, and otherwise on the first cluster by name that has it. The
  branching values, such as `operator.pgBranching`, must be on in the charts of
  the default cluster and of every cluster whose targets use branches. The
  default, `default-cluster`, keeps building every branch on the default
  cluster, and a branch stays on the cluster that built it when the value
  changes. Sessions that share a branch `id` need targets that run on one same
  cluster.
- In a multi-cluster install, sessions and previews with Kafka branching can
  also run on a workload cluster other than the Default one, and
  `operator.multiCluster.preview.mode: replicas` no longer fails such a
  preview. They share the broker of their session key on the Default cluster:
  the operator of the other cluster starts a relay pod in its own namespace,
  which reaches the broker through the Primary. That cluster also needs
  `operator.kafkaSplitting` and `operator.kafkaBranching` in its chart, and the
  Primary, the Default cluster and that cluster all need this version of the
  operator and its chart.
- Supported label targets in multi-cluster sessions. With mirrord `3.301.0` or
  later, the session runs on every workload cluster that has a pod with the
  labels, which needs operator `3.192.0` or later there. Sessions from an older
  mirrord keep running on the primary cluster only, and a primary that runs no
  workloads keeps refusing them. A target that is a Service with no pods on a
  cluster now leaves that cluster out of the session, instead of failing it.


### Fixed

- A branch database or a preview that a multi-cluster primary puts on a cluster
  that is itself the primary of another fleet now stays on that cluster.
  Before, that cluster sent it on to its own default cluster, and `mirrord
  preview` looked for the preview's status and logs there. Upgrade both
  primaries.
- Fixed previews and database branches of a label, Service or pod target being
  refused for users who may not read the ConfigMap `kube-root-ca.crt`, which
  Kubernetes adds to every running pod and which holds only the cluster's
  public certificate.
- Multi-cluster sessions now follow the client's `profile` and
  `on_concurrent_steal` settings on every cluster. A policy with
  `requireProfile` no longer refuses a multi-cluster session that uses a
  profile.
- On a multi-cluster primary that runs workloads and is not the default
  cluster, a preview no longer disappears right after it is created, and no
  longer takes a second seat. The primary's own operator also started on a
  preview that another cluster runs, and the preview was deleted when the
  primary's status arrived before the copy on that cluster did. On such a
  primary, the copy of a preview that splits queues no longer replaces the
  preview on the default cluster, and deleting that copy no longer deletes the
  preview. Only the primary's operator needs this version.
- Two multi-cluster primaries that share a workload cluster no longer end each
  other's `copy_target` sessions there. Each primary now takes over and deletes
  only the copied pods that it made, once all of them run this version. A
  copied pod that an older primary left on a workload cluster other than its
  own and that no session uses is no longer deleted, since it does not say
  which primary made it. One made with `scale_down` can still receive the
  target's requests. After the upgrade, once no older primary is left and no
  `copy_target` session runs, delete such pods with `kubectl delete pod -A -l
  'operator.metalbear.co/type=mc-copy-target,!operator.metalbear.co/copy-target-primary'`
  on each workload cluster.

## 3.248.0 - 2026-12-23


### Security

- A `copy.tables` filter of a ClickHouse branch stays inside the filtered
  copy's query: the branch refuses a filter that holds a second statement, a
  comment or anything after its expression, before it sends any query to the
  source. The check is part of the setup program that the branch pod copies
  from the operator's image, so it holds for a branch once the operator on the
  cluster that creates the branch runs this release.
- A `copy.tables` filter of a PostgreSQL or CockroachDB branch with a space
  past ASCII, such as a no-break space, right after a `?` or `&>` operator is
  refused: PostgreSQL reads such a space as part of a name, so the filter could
  end at another place than the check reads. Put a plain space there instead.
- A `copy.tables` key or filter of a PostgreSQL or CockroachDB branch stays
  inside the filtered copy's query: the key always names a table, and the
  branch refuses a filter whose strings or comments the source server could end
  at another place than the check.
- A client that hangs up on an SSO request can no longer keep logins with a
  newly rotated identity provider key failing for longer than a minute. Before,
  a hang-up cancelled the download of the provider's keys or discovery document
  but still used up the once-a-minute slot. For the next minute, tokens with an
  uncached key id were refused, and anyone who could reach the operator's API
  routes could repeat that every minute. The download now finishes even when
  its caller hangs up, and the first failed download in a row is logged at
  warn.
- The default Flyway and Liquibase migration images no longer carry the
  critical CVEs of `flyway/flyway:13` (CVE-2026-110879 in the jackson-databind
  of its Databricks and Couchbase drivers) and `liquibase/liquibase:4.33` (its
  Temurin 21.0.7 runtime and jackson-databind 2.18.3). A registry set to a
  patched Liquibase mirror under `migrationImages.liquibase.registry` is no
  longer needed for that.


### Infrastructure

- The `mirrord-operator-preview-copies` ValidatingAdmissionPolicy also refuses
  writes of the `operator.metalbear.co/preview-kafka-branch-elsewhere`
  annotation from callers that may not create `mirrordclustersessions`
  cluster-wide. The operator sets it on the copies of a `default-cluster`
  preview with Kafka branching, and a copy's `split_queues` policy leaves Kafka
  out when it carries it; if you apply that policy apart from the chart, add
  the key to its `annotationKeys`.
- The chart adds `operator.multiCluster.preview.creatorCheck` (`primary`, the
  default, or `eachCluster`), which decides whether a multi-cluster primary or
  each cluster checks who may start a preview. It is rendered as the
  `OPERATOR_MC_PREVIEW_CREATOR_CHECK` environment variable of the operator on
  the primary and on every member; no role or binding changes with it. The
  `mirrord-operator-preview-copies` ValidatingAdmissionPolicy now also refuses
  writes of the `operator.metalbear.co/preview-synced-from` and
  `operator.metalbear.co/preview-primary-uid` annotations from callers that may
  not create `mirrordclustersessions` cluster-wide, as the operator may. The
  workload clusters bind the primary's check to those uids, so a developer
  can't make their own preview look like a copy the primary checked; if you
  apply that policy apart from the chart, add both keys to its
  `annotationKeys`.
- The operator's Role `mirrord-operator` in its namespace can patch Services
  when `kafkaSplitting`, `kafkaBranching` and
  `kafkaBranchConfig.externalListener` are all set, to apply the external
  Service of Kafka branch brokers.
- With `namespaced: true`, the `mirrord-operator` ClusterRole can now `watch`
  namespaces, to find the namespaces with the mirrord label. The
  `mirrord-operator-namespaced` Role is now a ClusterRole with the same name,
  and its RoleBindings are now named `mirrord-operator-namespaced-binding`.
- With `operator.previewEnv` on, the chart installs the
  `mirrord-operator-preview-owner` MutatingWebhookConfiguration, without
  webhooks, and the `mirrord-operator` ClusterRole gets `get` and `patch` on it
  by name. The operator registers its PreviewSession owner webhook there
  instead of in `mirrord-operator-pod-mutator`, which the chart still installs
  and grants `get` and `patch` on with previews on, so the operator can remove
  the entry that versions from 3.245.0 registered there. The chart leaves the
  configuration out when `operator.imageTag` is a plain version older than
  3.248.0, whose operator registers the webhook in
  `mirrord-operator-pod-mutator` instead. Under a chart without the
  configuration, the operator registers the webhook in
  `mirrord-operator-pod-mutator` with `failurePolicy: Ignore`, so while the
  operator can't answer, a PreviewSession created straight through the
  Kubernetes API keeps the owner it names and carries no record of the
  primary's check, so every cluster checks that owner. That entry also replaces
  a `Fail` one that 3.245.0 to 3.247.0 wrote; apply this release's chart to
  keep the webhook failing closed.


### Added

- Add `operator.kafkaBranchConfig.externalListener` for Kafka branch brokers
  that clients outside the cluster reach at `status.externalBootstrapServers`.
- Kafka queue splitting now supports queues in different consumer groups that
  read one topic from the same value in a mounted file. Each group receives
  every message, and a session has to use the same filter for these queues. Not
  supported for Kafka Streams applications.
- Supported Kafka branching in multi-cluster sessions and `default-cluster`
  previews. The broker runs on the Default cluster, which needs
  `operator.kafkaSplitting` and `operator.kafkaBranching` in its chart, and a
  preview with Kafka branching also needs both on the Primary. The other
  clusters split none of the session's Kafka queues, and their `split_queues`
  policies leave Kafka out. A multi-cluster session with `copy_target` and
  Kafka branching is refused before the copy starts, and a preview with Kafka
  branching fails under `operator.multiCluster.preview.mode: replicas`.
- Two Kafka queues of one split can now consume the same topic in the same
  consumer group, when both use the same client config and the same kind of
  consumer ID (`groupId` or `appId`). They share one fallback topic, and a
  session that splits both gets one topic with the messages that match either
  filter. Kafka does not tie a message to one consumer of a group, so a filter
  on one of the queues applies to the whole topic.
- With `namespaced: true`, you can enable mirrord in a namespace without a
  chart change or a restart: add the label `mirrord.metalbear.co/enabled=true`
  to the namespace, and bind the `mirrord-operator-namespaced` ClusterRole to
  the operator's ServiceAccount there with a RoleBinding. To use another label,
  set `namespaceSelector`. When you remove the label, the operator closes the
  mirrord sessions in that namespace, and deletes the agents, copy target pods,
  previews and database branches that it made there. It keeps your
  `MirrordSplitConfig`s there, but removes its finalizer from them. Keep the
  RoleBinding until this cleanup finishes. To also create the RoleBindings in
  `allowedNamespaces` yourself, set `namespacedRoleBindings: false`.
- `operator.<db>BranchConfig.dbPod.migrationImages.<tool>.tag`, also in each
  profile's `dbPod`, sets the tag of the Flyway or Liquibase migration image:
  with a `registry` it replaces the upstream tag `13` or `4.33`, so a mirror of
  MetalBear's images can follow each release, and without one it tags the
  default image.


### Changed

- A Temporal session whose virtual task queue buffer is full no longer stops
  the operator's polls of the task queue: the tasks routed to that session past
  its `max_buffered_tasks` cap (counted for workflow tasks and activity tasks
  apart) are dropped, while the deployed workload and every other session keep
  receiving theirs. Temporal dispatches a dropped task again once its timeout
  is over, as far as the task's retries allow, so a dropped activity spends an
  attempt, and a dropped legacy query fails at its caller's deadline. The
  operator logs `Session virtual queue buffer is full, dropping the tasks
  routed to it` at the first drop and at most once a minute after, with the
  count of drops. A full main virtual task queue still holds the polls, with
  the same `Virtual queue buffer is full, pausing polls of the original task
  queue` warning. Buffered tasks whose Temporal timeout is over leave the
  buffer instead of reaching a worker, so a session's buffer no longer fills up
  with timed-out copies of the same tasks. A workflow task past its third
  attempt whose history is too long for one page has no timeout the operator
  can read, as Temporal's backoff is only in the last page, so it stays until a
  worker takes it or the next task of its workflow run replaces it. From a
  workflow task's fourth attempt, Temporal adds a backoff of up to 10 minutes
  by default to its timeout, so a dropped workflow task can take that long to
  come back.
- Flyway and Liquibase branch migrations run
  `ghcr.io/metalbear-co/mirrord-flyway` and
  `ghcr.io/metalbear-co/mirrord-liquibase` by default, published with each
  operator release under its version, on Java 21 with only the PostgreSQL,
  MariaDB and SQL Server drivers; Liquibase stays on 4.33, the last release
  under the Apache License 2.0, and the default images run as uid 1001. A
  registry in
  `operator.<db>BranchConfig.dbPod.migrationImages.<tool>.registry`, and in
  each profile's `dbPod`, is still used with the tags `13` and `4.33`, so an
  existing mirror keeps working.
- In a multi-cluster setup on the default
  `operator.multiCluster.preview.creatorCheck: primary`, `mirrord preview logs`
  checks `pods/log` on the primary only, in the target's namespace, wherever it
  checked it on the workload clusters before. Readers who were granted
  `pods/log` on the workload clusters need it on the primary too (create the
  namespace there first when the primary runs no workloads). With `eachCluster`
  on the primary, it asks each cluster that holds a copy, as before.
- In a multi-cluster setup, the primary decides who may start a preview, as it
  already does for a mirrord session: it refuses the create, and a developer's
  later edit that changes the preview's creator, target or workload namespace,
  unless the creator may `get` and `proxy` the target in `targets` on the
  primary. Workload clusters on the default setting then run the preview
  without asking their own RBAC, and so does a primary that runs the preview's
  pods itself (one that is also the Default cluster). So a developer who may
  use a target can preview it even when they may not `get` the workload or the
  ConfigMaps and Secrets its pods read, as with a mirrord session on that
  target. Set `operator.multiCluster.preview.creatorCheck` to `eachCluster` on
  a cluster to keep checking the creator there against that cluster's own RBAC,
  as 3.245.0 to 3.247.0 did; set on the primary, every workload cluster checks,
  for a preview the primary marked earlier once the primary next starts or
  writes it. A "may not use target" refusal on such a cluster names the
  setting. Upgrade the primary first, then the workload clusters in any order:
  a workload cluster older than 3.248.0 keeps checking on its own, and a new
  one trusts only a record tied to the primary's preview its copy came from,
  which an older primary never writes, so under one it checks on its own too. A
  primary from 3.239.0 to 3.247.0 still accepts a record a developer writes,
  which an upgraded primary's start check then removes when it names another
  creator or target or its creator fails. A preview created before the upgrade
  carries no record until the primary's webhook sees an update of it (a spec
  change, or an operator-written key added or changed, such as the list of
  clusters it copies to; status writes don't count), so the workload clusters
  keep checking it themselves. At its start and again 10 minutes after that
  first check, a primary on the default setting checks the creator of every
  preview that carries a record again and removes the record when the creator
  fails, keeping it while the check gets no answer (an authorizer that fails to
  decide included), and a primary set to `eachCluster` removes every record.
  That covers a record a developer wrote through a primary from 3.239.0 to
  3.247.0, or through such a pod during a rolling upgrade, before that second
  check. A copy whose record goes is started again on a workload cluster set to
  `primary`, which then checks the creator itself, so it usually fails there,
  since the creator has no binding on that cluster; one set to `eachCluster`
  already checks. A primary that is also the Default cluster starts its own
  preview again the same way, with the full check on the primary. When a
  preview's check of its creator on its own cluster gets no answer, for the
  target or for what its pods read, the preview fails with a message that says
  this may pass, after a few more tries for the target. It no longer asks for
  `create` on `subjectaccessreviews` then.
- PostgreSQL branch init fails when `dump_args` has `--section`; remove it.
- PostgreSQL branches leave `--clean` and `--if-exists` out of `dump_args`.
- PostgreSQL full copies fail with `-s` in `dump_args`; use mode `schema`.
- `copy.tables` filters of a ClickHouse branch that worked before may now be
  refused after the upgrade, and the branch then fails with a message that
  names what was refused. To keep such a branch working, write the filter as
  one expression with no `LIMIT`, `ORDER BY`, `SETTINGS` or `FORMAT` clause
  after it, drop any `#` and any `--` or `/*` comment outside a string, write
  text as a `'...'` string rather than a `$$...$$` heredoc or a curly-quoted
  string, put a name that holds a `$` or a character past ASCII, and a
  curly-quoted name, in backticks, use plain spaces between tokens, keep
  backslashes out of quoted names and of hex and `n'...'` strings, write a
  binary `b'...'` string as a `'...'` string with `\x` escapes, and write a
  `cond ? a : b` choice as `if(cond, a, b)`. ClickHouse syntax that the check
  can't parse is refused too: write `INTERVAL '7 day'` as `INTERVAL 7 DAY`,
  `t.1` as `tupleElement(t, 1)` and `0b101` as `5`, and drop aliases such as
  `(id AS x)`; `GLOBAL IN` is refused.
- `copy.tables` filters of a PostgreSQL or CockroachDB branch that worked
  before may now be refused after the upgrade, and the branch then fails with a
  message that says what to change. To keep such a branch working, drop any
  `--` or `/*` comment from the filter and put a space between an operator and
  a `-` that follows it, start no token with a `$` outside a string other than
  a dollar quote with no tag or a tag of letters, digits and `_` that starts
  with a letter or `_` (so `$€$...$€$`, `$a€$...$a€$` and `$1$...$1$` are
  refused), put a space after a `?` or `&>` operator, and keep backslashes out
  of byte, bit, hex and national strings (`b'...'`, `x'...'`, `n'...'`). On
  PostgreSQL, where `connection_settings` or the source turns
  `standard_conforming_strings` off, also write a string that holds a
  backslash, and any `U&'...'` string, as `E'...'` (where a `U&'...'` string's
  `\XXXX` becomes `\uXXXX`), or set `standard_conforming_strings` to `on` in
  `connection_settings`, which then reads every backslash in a plain string as
  a plain character.


### Fixed

- A PostgreSQL branch's filtered copy (a `copy.tables` entry with a `filter`)
  now loads the source's exact values: under a source `DateStyle` such as `SQL,
  DMY`, dates no longer load with day and month swapped or fail the branch with
  `date/time field value out of range`; floats from a source with
  `extra_float_digits` at 0 or below are no longer rounded to 15 digits;
  `sql_standard` intervals no longer load with a flipped sign; and an
  inheritance child keeps each value in its own column. A branch of a LATIN1 or
  WIN1252 source with non-ASCII text, filtered or not, no longer fails in
  `pg-branch-init` with `stream did not contain valid UTF-8`. A filtered copy
  of a table that other tables inherit from with `INHERITS` (not a partitioned
  table) now copies only that table's own rows, as `pg_dump --table` does,
  where before it also copied its children's rows into it; a child's rows reach
  the branch only when the child is copied too, such as with its own entry in
  `copy.tables`. A filter that turns a date, time or float into text sees it in
  ISO form with full digits. A `SQL_ASCII` source still needs its text to be
  valid UTF-8.
- A rollback of the operator chart to a version before 3.245.0 with queue
  splitting on no longer leaves a PreviewSession owner webhook behind that
  refuses PreviewSession writes. Before, the API server refused PreviewSession
  creates and edits with `failed calling webhook` until someone removed the
  entry by hand. The webhook now has a MutatingWebhookConfiguration of its own,
  `mirrord-operator-preview-owner`, which a Helm rollback or an uninstall
  deletes. The upgraded operator removes the entry earlier versions left in
  `mirrord-operator-pod-mutator`. Under an older chart that installs
  `mirrord-operator-pod-mutator` (queue splitting on), it keeps its entry
  there, as those versions do, but set to let PreviewSession writes through
  while the operator can't answer, so a rollback that leaves it there refuses
  nothing. While the operator can't answer under such a chart, a PreviewSession
  created straight through the Kubernetes API keeps the owner it names; this
  release's chart installs the webhook's own configuration, which refuses those
  writes. It also changes an entry those versions left there the same way.
- A temporary Kubernetes API error (a 5xx, a 429 or a dropped connection) while
  the operator reads a database branch's connection settings off the target now
  retries the branch instead of deleting it as failed.
- An operator that uses a license file without a license key now notices a
  renewed, replaced or deleted file within about a minute, however many
  sessions start. Before, sessions starting more than once a minute could put
  the check off.
- Database branches with Cloud SQL IAM auth now detect the target's Cloud SQL
  Auth Proxy when its instance comes from an env var, such as
  `$(INSTANCE_CONNECTION_NAME)` filled from a Secret, instead of connecting to
  `127.0.0.1` with no proxy.
- Developers whose RBAC is bound on a multi-cluster primary alone can start
  previews again once the primary and then each workload cluster run this
  release with the default `creatorCheck: primary`; from 3.245.0 every workload
  cluster refused them with "may not use target".
- Fail previews and new branches a ResourceQuota can never admit with its
  refusal, and record a full quota's refusal on Ready.
- Fixed Azure Service Bus management requests with Entra ID auth waiting with
  no limit when the identity provider doesn't hand out a token. Such a request,
  a split start's included, now fails after 30 seconds.
- Fixed Azure Service Bus splits failing to start when Service Bus briefly
  throttles or fails a request that creates, changes or deletes a queue,
  subscription or rule.
- Fixed Azure Service Bus splits that silently stopped forwarding messages when
  Service Bus stopped answering on a connection it kept open. The operator now
  gives such a wait up and carries on with a new connection. When a forwarder
  fails to open a receiver, to accept a session or to receive, it warns at the
  first failure of an outage and every 15 minutes while it lasts. A failure
  whose try started within a minute after the forwarder's last failures ended
  belongs to the same outage. After such a failure it waits 2 seconds before
  its next try, and twice as long after each further failure in a row, up to a
  minute. Before, it waited 2 seconds after a failed open or accept and tried a
  failed receive again at once. Unanswered receives, forwards and lock renewals
  warn each time and let go at once. Unanswered sends to an entity, and
  unanswered closes of its senders, warn once per outage of that entity, and
  each message the forwarder gives back after its last try warns too. While it
  forwards, a forwarder logs `Forwarded messages` with the count at info level,
  at most every five minutes. A forwarder of a queue or subscription without
  sessions and without traffic opens a new connection every five to six
  minutes. A message can reach the app twice when its forwarding was given up
  after the send.
- Fixed Kafka client configs whose `Secret` read, and property lists whose
  `Secret` or `ConfigMap` read, fails in a way that may clear, such as a 5xx
  answer or a dropped connection, or gets no answer at all: they now read
  `SourceUnavailable` and are checked again about every 30 seconds while the
  failure may still clear. Before, a client config read `Unresolvable` and a
  property list `SourceUnreadable`, with no timed recheck, and a read with no
  answer left either with no verdict.
- Fixed SQL Server database branches that fail because the source database
  refuses the connection or the login: the branch's error now includes what
  `sqlcmd` reported, such as `Login failed for user`. Before, it only said that
  the source did not become ready after 10 attempts.
- Fixed SQS and Azure Service Bus messages that match a session going to the
  deployed app while the operator shuts down.
- Fixed SQS and NATS queue splitting deleting the queue or stream the deployed
  workload reads when the split ended, along with the messages still in it, or
  when the operator could not check how many messages it held. The operator now
  keeps that queue or stream instead, names it in the split config's `Drained`
  status with its message count, or says the count is unknown, and deletes it
  once it is empty (for NATS, once its consumer has nothing left to process).
  An SQS split whose queue cannot be counted also waits for the workload to
  consume it, as it does for a queue with messages, until `drainTimeout` or 10
  minutes of failed counts in a row, whichever comes first. Splits that were
  already running when the operator was upgraded get the same handling once the
  new operator resumes them. A NATS split config whose `tmpNameTemplate` has no
  `{{RANDOM}}` gives every split and session the same stream names, so while a
  kept stream is there, the next split of that config fails to start with an
  error that names the stream and leaves it as it is, and so does a second
  session of one split.
- Fixed a Kubernetes API request of the operator sometimes hanging for up to
  five minutes behind a watch, which delayed a session, a queue split or a
  database branch.
- Fixed a deleted `MirrordSplitConfig` disappearing before its split sessions
  ended.
- Fixed a split of a Kafka topic and a Temporal task queue of one name: after
  an operator restart the deployed app got no Kafka messages and the split
  stayed draining. A split an older operator saved with the Temporal output
  under that name is built again, which ends its running sessions.
- Fixed database branches, their migrations and their snapshots failing on the
  first failed sign-in to an image registry, on nodes with containerd and
  Kubernetes 1.32 or newer. The pull now gets half a minute, so wrong registry
  credentials are reported that much later.
- Fixed mirrord sessions failing with "Proxy error, connectivity issue or a
  bug: unexpected response" after a target pod was replaced, when the
  application used a file it had opened before the replacement while other file
  operations were still in progress. The application now gets the expected
  error for that file, and its other file operations get their own results.
- Fixed previews closing after a minute while their first agent was still
  starting, when `startup_timeout` gives it longer.
- Fixed previews with `client_cert_source: target` failing to start when the
  mirrord agent on the target's pod was lost while it read the certificate.
- Fixed refused first connections to new PostgreSQL, MySQL, MariaDB, MongoDB
  and ClickHouse branches, which crashed apps that connect once at startup. A
  new branch is reported ready once its address takes connections, which adds a
  few seconds and at most 15 seconds after its pod is ready.
- Fixed regex `jq_filter`s timing out after the Kafka sidecar starts.
- Fixed split configs getting no verdict or a stale one, and deletions hanging
  in `Terminating`, while unrelated workloads change.
- Fixed the `Accepted` condition of TLS steal configs and Kafka client configs,
  and the `Superseded` condition of Kafka topics consumers, staying missing or
  stale while other configs got status updates. Namespaced TLS steal configs
  and topics consumers no longer wait on other namespaces, nor Kafka client
  configs on unrelated ones.
- Fixed the operator getting an Azure Service Bus namespace throttled, so that
  the apps on it saw "server busy" errors, when it started with many running
  topic splits. The passes that read and narrow the rules of a topic's other
  subscriptions, and that no session waits for, now work on at most 16
  subscriptions at a time per namespace in each operator, so every cluster of a
  fleet, and every operator that shares the namespace, has its own 16. After
  Service Bus answers a management request with 429 or 503, these passes send
  nothing for the wait its `Retry-After` asks for, ten seconds at most and when
  it names none. The requests that waited it out then go one at a time, and so
  do the ones that come while they do, until the line is empty or 16 answers in
  a row were not busy. Under steady load the line may never empty, so the 16
  answers are what ends it then. When a split's cleanup puts the rules of a
  subscription back and the namespace is busy, it tries again 30 seconds later
  rather than wait, so a split that starts on the same subscription meanwhile
  keeps its rule. A rule that its owner wrote back can so be narrowed again
  later than `filterCheckIntervalSeconds` says, and a subscription created
  during a split can be narrowed later, so it gets the split's copies for
  longer.
- Fixed the teardown of an Azure Service Bus split that waited forever for its
  queues and subscriptions to drain when Service Bus did not answer the drain
  check. The teardown now waits up to ten minutes of such checks in a row, or
  up to its `drainTimeout` when that is shorter, for all of them at the same
  time. A check that fails counts the same way. It then goes on as if the
  entity were empty: a temporary queue is deleted with whatever it still holds,
  and the app's own subscription is kept. Before, a failed check counted a
  queue or subscription without sessions as empty at once. A queue or
  subscription without sessions that is gone, or that the operator may not
  read, still counts as empty at once.
- Full PostgreSQL branch copies (`all`, no table filters) keep rows mentioning
  cloud extensions.
- Label-target previews now work with live target pods that use topology spread
  constraints with `matchLabelKeys`.
- Multi-cluster previews no longer delete or take over a preview of the same
  name on the other workload clusters that is not their own copy. A
  queue-splitting preview whose name is taken on such a cluster fails instead.
- PostgreSQL branch init no longer loads whole dumps into memory, and no longer
  cuts a function body that names a cloud extension such as `aws_s3`.
- PostgreSQL branches keep schemas whose names contain a cloud extension name.
- The license server migrates CI and preview sessions when
  `database.migrateFromSqlite` is set. It used to exit at startup if its SQLite
  database held any.
- The operator no longer becomes unlicensed when it fails to read its mounted
  license file once. It tries again, and keeps the license it has for up to 24
  hours while the file can't be read, unless it restarts. A deleted, invalid,
  expired or revoked license still stops working as before.
- The operator no longer logs an hourly warning that its license issuer is
  expiring, which renewing the license didn't clear. An issuer's expiry doesn't
  affect licenses, which stay valid until they expire themselves.

## 3.247.0 - 2026-12-17


### Security

- Branch databases honour the target-namespace annotation only in the
  operator's own namespace on a multi-cluster primary that isn't the default
  cluster, where the CLI writes it. When a primary that isn't the default
  cluster copies any other branch database to the default cluster, the copy
  goes to the namespace the branch is stored in. This holds once the primary
  cluster's operator runs this release. On upgrade, the primary deletes a
  branch database whose copy an older operator placed in another namespace and
  whose status that operator already synced back. That copy stays on the
  default cluster until it expires with no session using it, or until you run
  `kubectl delete branchdatabase <branch name> -n <annotated namespace>` there.
- On a multi-cluster primary that isn't the default cluster, such as a
  management-only one, a preview's creator now needs `create` on
  `previewsessions` (`preview.mirrord.metalbear.co`) on the primary in the
  namespace that the session's `mirrord.metalbear.co/target-namespace`
  annotation names, as `mirrord-operator-user` grants. The operator creates,
  wakes and reads the logs of the preview's copies in that namespace on the
  workload clusters. Before, anyone who could create previews in the operator's
  namespace could name any namespace there. The operator's preview owner
  webhook checks it on every create, through `mirrord preview` or straight
  through the Kubernetes API, and on every edit that changes the creator, and
  refuses the write otherwise. The annotation is set when the session is
  created: an edit that adds, removes or changes it is refused unless the
  caller may create `mirrordclustersessions` cluster-wide. The webhook fails
  closed, so while the primary's operator is down, every edit of the annotation
  on a session in the operator's namespace is refused, a cluster admin's too. A
  creator bound to `mirrord-operator-user` with a ClusterRoleBinding passes.
  One bound with a RoleBinding in the operator's namespace alone needs a
  RoleBinding in each target namespace on the primary too, where that namespace
  has to exist. The check runs on the primary's operator alone. A session
  created before the upgrade is not checked again unless an edit changes its
  creator. When `mirrord preview start` runs again without the grant and
  replaces the running preview of the same key and target, it stops that
  preview before the new one is refused. A `--sync` rerun that reuses the
  running preview creates nothing, so nothing is checked.


### Added

- Traces exported with `operator.otelTraceExportUrl` now show how long the
  steps of a session connect took, when `operator.otelLogLevel` is `debug`.
  Copy-target sessions and preview environments show only some of the steps,
  and not under one span named by the session ID.


### Changed

- A system error's text and a failed preview's reason are truncated to 4 KiB in
  telemetry.
- A telemetry event too large to fit in a request on its own is dropped with a
  warning naming its kind, without holding back the events sent with it.
- A telemetry request carries at most 500 events and stops before its body
  would pass the 2 MiB limit of the license server and the analytics backend,
  so a larger `OPERATOR_TELEMETRY_EVENT_BUFFER_SIZE`, or events with unusually
  long text, send a flush as several requests instead of having it refused. The
  setting still sets how many events trigger a flush, up to 5,000.
- After a full telemetry request times out, the operator sends half as many
  events per request, halving again while full requests keep timing out. Each
  request accepted at that size doubles it again, up to the largest size below
  the first one that timed out, and back to full size an hour after the last
  timeout, so a slow license server works through a backlog instead of timing
  out on the same events. A timeout of a smaller request, such as a lone
  heartbeat, leaves the request size alone.
- The license server stores each batch of operator telemetry with one database
  statement per table, in chunks on SQLite, instead of one per event, so a
  batch no longer takes seconds against a PostgreSQL database with network
  latency.
- The operator's Kafka forwarder producer is now idempotent by default, which
  keeps each partition's messages in order through retries, so with MSK IAM
  authentication the operator needs `kafka-cluster:WriteDataIdempotently`, and
  with Kafka ACLs on brokers older than 2.8 `IdempotentWrite` on the cluster.
  To opt out, set `enable.idempotence=false` in the Kafka property list. A
  property list that sets `acks`, `retries`, `max.in.flight`,
  `queue.buffering.backpressure.threshold` or `queuing.strategy` to values that
  rule idempotence out keeps working without it. Without idempotence, a retried
  message can land after a later one of its partition. A split whose brokers
  refuse the idempotent producer fails at once, with an error that names the
  brokers' reason and the opt-out.
- jq filters (queue splitting's `jq_filter` and `keyJqFilter`, and
  sessions-manager task filters) now run in separate worker processes, limited
  to 250 ms of CPU time and 32 MiB of memory per evaluation, so a filter that
  loops, allocates without bound, or nests too deeply can no longer stall or
  crash the operator. With the Kafka Streams sidecar, only compiling a
  `jq_filter` runs in a worker: the sidecar evaluates it in its own process,
  under its time limit but no memory limit. A filter that reaches a limit fails
  its session, as one that ran past the time limit did before. A message whose
  JSON representation is larger than 1 MiB is not evaluated and does not match.
  The workers take up to 136Mi, so the chart's default operator memory limit is
  raised from 200Mi to 384Mi; keep that room when setting a lower limit. The
  BullMQ `jq_time_limit_ms` queue property no longer has an effect and logs a
  warning. Filters run on jaq 3, where indexing a missing field gives `null`
  instead of an error, as in jq. A filter that raises an error before its first
  `true` or `false` doesn't match, as in jq and in the Kafka Streams sidecar;
  add `?` to a step that can fail, for example `.items[] | .sku? == "A1"`.


### Fixed

- A `dbPod.labels` entry for `db-owner-name` or `db-owner-uid` replaced the
  operator's value on the branch pod, and sessions then failed to find the
  branch's pod. The operator's values now win on the branch pod.
- A burst of telemetry events no longer shuts the operator down and restarts
  its pod: the telemetry sender logs a warning with the number of events it
  missed and keeps delivering the rest.
- A hung telemetry request no longer stalls operator telemetry: connecting
  times out after 5 seconds and a request after 60 seconds, and the events are
  retried.
- A telemetry report with a NUL character in its text, such as a client name,
  no longer fails its whole batch on a license server that uses PostgreSQL,
  which the operator then resent forever: the license server removes the
  character before storing the report.
- At shutdown, the operator keeps delivering telemetry for up to 13 seconds,
  retrying what it holds and sending the events that the rest of the operator
  reports while it shuts down, such as sessions ending, without holding back
  the handover to a standby operator. It logs a warning with the number of
  events it drops, whether because time ran out or because the license was
  still unresolved.
- Azure Service Bus leftover cleanup now also runs for a split start or session
  join that comes while a cleanup of the same namespace is running.
- Fixed `env.exclude` patterns such as `*PASSWORD*` dropping the password and
  other values mirrord builds for a database branch, which kept the app from
  connecting to its branch.
- Fixed the operator losing its last OTLP spans and logs when it stops.
- Kafka queue splitting no longer runs the operator out of memory on a
  compressed backlog over many partitions, and is no longer limited to a few
  hundred messages a second: the operator's forwarder and the Java sidecar keep
  many messages in flight, still committing a message only once every copy of
  it is delivered, and a message sent again is followed by its partition's
  later messages, so some arrive twice. The operator's forwarder consumer gets
  fetch defaults that bound its memory, which a property list can override, and
  takes neither a property list's `message.max.bytes`, which only its producer
  uses, nor a `fetch.max.bytes` of 1000000000 or more, which property lists
  used to need. Sidecar properties that turn its Kafka client's default
  idempotence off keep working, but a retried message can then land after a
  later one.
- Operator telemetry retries a flush that a proxy in front of the license
  server or the cloud answers with 408 Request Timeout, as it does a 429 or a
  5xx, instead of dropping its events.
- Sessions on a PostgreSQL, MySQL, MariaDB, MongoDB or ClickHouse branch could
  get the address of another Service next to the branch that carries its
  `db-owner-name` label, such as one made with `kubectl expose pod`, and then
  fail to connect. They now get the operator's own Service.
- Telemetry delivery failures that the operator retries, such as failing to
  connect to the license server or a connection that a proxy closed while a
  request was being sent, are logged as warnings instead of errors.
- The Kafka sidecar no longer logs "Error forwarding records" at ERROR when its
  forwarder is stopped in the middle of a batch.
- The chart no longer warns about a missing license key when
  `license.awsMarketplace` is set.
- The license server stores the system errors of a batch that an operator
  resends, because it got no answer, only once, as it already did with the
  other events. To tell them apart, it adds a nullable `event_id` column and a
  unique index on it to its `operator_errors` table when it starts.
- The operator's Kafka forwarder log lines that name a message, and the lines
  relaying librdkafka's own logs, keep their text in JSON logs, with the
  message in a `record` field and librdkafka's text in a `log_message` field.
- When AWS License Manager denies the operator or the license server from AWS
  Marketplace, the log now says that AWS License Manager may not be set up in
  the AWS account, not only that the IAM role may be wrong.
- When the telemetry backend fails, the operator keeps up to ten requests'
  worth of events for retry, at most 5,000, instead of at most
  `OPERATOR_TELEMETRY_EVENT_BUFFER_SIZE` events of the failed flush, and keeps
  no more than that while its license is unresolved. Events past that limit
  wait in the operator's event queue, which holds 1,024 events and drops the
  oldest past that, with a warning saying how many.

## 3.246.0 - 2026-12-16


### Infrastructure

- The license server chart takes `sa.roleArn`, which annotates the license
  server's service account with an AWS IAM role, so that the license server
  from AWS Marketplace can call AWS License Manager.
- With `license.awsMarketplace: true` and no license server, the operator Role
  may create Secrets in the operator namespace and update the Secret
  `mirrord-operator-aws-marketplace-license`, where the operator keeps its
  license.


### Added

- Added the Helm value `operator.mssqlBranchConfig.toolsImage.registry`, which
  sets the repository of the mssql-tools image that MSSQL database branches
  run, for example to pull it from a registry mirror. The tag is always the
  operator's version.
- The license server chart installs into the namespace of the Helm release when
  `namespace` is empty.
- The license server from AWS Marketplace takes its license from the AWS
  subscription and renews it as the subscription changes, so on Amazon EKS the
  license server chart can be installed with `license.awsMarketplace: true` and
  no license file. Set `sa.roleArn` to give the license server an IAM role that
  may call AWS License Manager.
- The operator chart installs into the namespace of the Helm release when
  `namespace` is empty.
- The operator from AWS Marketplace takes its license from the AWS
  subscription, so on Amazon EKS the chart can be installed with
  `license.awsMarketplace: true` and no license file, license key or cloud API
  key.


### Fixed

- A Kafka queue in a split can read its topic name from a mounted file even
  when another queue of the split, in a different consumer group, consumes the
  same topic. Both queues may read it from the same file when each has its own
  `valueSelector` there; only two queues reading the topic at the same place in
  one file, or through a `valuePattern` or the whole file, are still refused.
- Busy clusters no longer fail queue split starts or copy target scale-down
  after 5 seconds of waiting for the workload patch: both now wait up to 60
  seconds. After an operator restart, a patch request it had already accepted
  is handed back from a fresh read instead of waiting for the operator's first
  list, so a restart under load deletes fewer of them. A patch request deleted
  during that wait now fails the start as an operator error (500) instead of a
  conflict (409). For a queue split start, that error and a wait that runs out
  name the request, and the latter says to search the operator log for it; a
  copy target's scale-down still reports only that it failed.
- Fixed RabbitMQ queue splitting when a session starts while a split is
  draining or within its ttl after the last session left. Neither the new
  session nor the deployed app got messages, and a message held back at that
  moment could fail every session on the split once RabbitMQ's
  `consumer_timeout` passed.
- Fixed a queue split session started just after its `MirrordSplitConfig` was
  applied, for a target no other config applied to: one asking for named queues
  is no longer refused with "no MirrordSplitConfig found", and one asking for
  every queue (`"*"`, as `mirrord up` does) is now split instead of running
  unsplit with no error. This holds when the operator's own view of the configs
  catches up within the lookup's limit (at most 10 seconds); a watch that
  reconnects for longer still gives the old answer.

## 3.245.1 - 2026-12-16

Maintenance build.


## 3.245.0 - 2026-12-16


### Security

- A preview environment now only copies a target its creator may start a
  mirrord session on, and only uses the ConfigMaps and Secrets its creator may
  `get`, whoever created it. A `PreviewSession` created directly with `kubectl`
  is checked like one started with `mirrord preview`. Before, only SSO creators
  were checked, on the workload and on ConfigMaps and Secrets, and a
  `PreviewSession` created directly was not checked at all. The creator now
  needs `get` and `proxy` on the target in `targets`, as
  `mirrord-operator-user` grants. They also need `get` on the workload: `list`
  on pods for a label target, `get` on the Service and `list` on pods for a
  Service target, and `get` on the namespace without a target, which a Role in
  that namespace can grant. A Rollout that takes its template through
  `workloadRef` also needs `get` on the workload it names. And they need `get`
  on every ConfigMap and Secret the target's pods read. Two features also check
  the objects behind the live target, even when the session supplies its own
  copies. They are a database branch `value_pattern` override, and a queue
  split that rewrites the target's env or fills a file from the target's
  volume. The operator records the creating user on every `PreviewSession`
  through an admission webhook and replaces any owner the request names. A
  caller that may `create` `mirrordclustersessions` cluster-wide (the operator,
  a multi-cluster primary or a cluster admin) keeps the owner it names, and
  becomes the owner when it names none. A user who edits a `PreviewSession`'s
  spec becomes its recorded creator. The webhook also refuses a create by
  anyone else that carries a label or annotation only the operator writes for
  the multi-cluster sync, and an edit that adds one or changes its value,
  except a new value of the sync generation stamp, which the primary rewrites
  on every push. Before, where the copy admission policy does not run
  (Kubernetes before 1.30, the policy turned off, or the `mirrord operator
  install` manifest), such a write could make a preview follow another
  developer's synced code. A workload with `.container.` in its name cannot be
  previewed, since no `targets` grant can name it alone. A regular mirrord
  session without a target also accepts that namespaced `get` now, as the API
  server itself does. So does the workload events feed: a namespaced `view`,
  `edit` or `admin` binding now shows the events of sessions without a target
  in that namespace. The check also runs again for previews already running
  when the operator restarts on this version. One created before it names no
  creator, so it fails and must be started again, and so does one whose creator
  lacks the reads above. On GKE, a creator whose reads come only from IAM, with
  no Kubernetes RoleBinding, passes the check when the preview starts. GKE
  answers an IAM grant only with the user's short-lived sign-in details, which
  the operator stores with the creator and which expire within minutes. So the
  check fails that preview at the next operator restart or upgrade, or when a
  mirrord session that paused it ends: grant preview creators their reads
  through RoleBindings. On Kubernetes older than 1.28 the webhook also receives
  updates that leave the spec alone, so removing a `PreviewSession`'s
  finalizers there needs the operator running. Rolling back to an older
  operator leaves the webhook's entry in the `mirrord-operator-pod-mutator`
  MutatingWebhookConfiguration with nothing to answer it. The API server then
  refuses, from any caller, `PreviewSession` creates, spec edits, and edits
  that add or change a label or annotation only the operator writes for the
  multi-cluster sync, such as the copy labels the older operator sets (a new
  value of the sync generation stamp still goes through). Before Kubernetes
  1.28 it refuses every `PreviewSession` update other than writes to its
  status, finalizer removals included. That lasts until you delete the entry
  whose name ends in `preview-owner.mirrord.metalbear.co`, with `kubectl edit
  mutatingwebhookconfiguration mirrord-operator-pod-mutator`. In a
  multi-cluster setup, upgrade the primary and every workload cluster together.
  An older primary records no creator for a `PreviewSession` created directly,
  and an older workload cluster checks only SSO creators. Each workload cluster
  checks the creator against its own RBAC. So the creator's user name or group,
  as the primary sees it, needs the reads above on every workload cluster that
  runs the preview.
- Preview logs on a multi-cluster primary that isn't the default cluster are
  returned to kubeconfig users only if they may `get` `pods/log` in the pods'
  namespace on every cluster that holds a copy of the preview, a cluster that
  only runs its queue split included, as SSO users already needed. Before
  upgrading, grant those users that permission there, or `mirrord preview logs`
  fails with 403 Forbidden. A member cluster on a chart older than 3.241.0
  fails the read with 500 until its chart is upgraded.
- Previews honour the target-namespace annotation only in a management-only
  primary's namespace. Anywhere else the operator places a preview's copies,
  reads its logs and wakes it in the session's own namespace. This holds once
  the primary cluster's operator runs this release. A preview that an older
  operator already placed in an annotated namespace keeps its old copies
  running there until their TTL, or for good when it has none. On a
  management-only primary its session is also deleted on upgrade, as if its
  copy had expired. Delete the old copies on each workload cluster with
  `kubectl delete previewsession <session name> -n <annotated namespace>`.
- The `mirrord-remote-bootstrap` image is now built from only the files that
  its setup container runs.


### Infrastructure

- The `MirrordClusterExternalResource` CRD gains `savedRules` on Azure Service
  Bus records; apply the updated CRDs with this release. Without them, the API
  server drops the saved rules from the cleanup record, and the cleanup after a
  crash puts back only an accept-all `$Default` rule.
- The `MirrordClusterExternalResource` CRD gains the `narrowedSubscription`
  Azure Service Bus kind and `narrowedRules`; apply the updated CRDs with this
  release. An earlier operator skips these records, so after a downgrade during
  a topic split the other subscriptions keep their narrowed rules until you set
  them back by hand. An earlier operator that resumes a topic split this one
  started, as during a rolling update, sends the deployed app no messages until
  the split ends: upgrade when no topic split runs.
- The `MirrordClusterSplitSession` CRD gains `noFilter` on its queues; apply
  the updated CRDs with this release. Without them, the API server drops the
  field, and the queue split status does not list the queues that receive
  nothing because they have no filter.
- With `operator.previewEnv` on, the chart installs the
  `mirrord-operator-pod-mutator` MutatingWebhookConfiguration (before, only
  with queue splitting) and grants the operator `get` and `patch` on it. The
  operator registers one webhook there that records who created each
  `PreviewSession`. The webhook also refuses, from a caller that may not
  `create` `mirrordclustersessions` cluster-wide, a create that carries a label
  or annotation only the operator writes for the multi-cluster sync, or an edit
  that adds one or changes its value (an edit that gives the sync generation
  stamp a new value goes through). It fails closed, so while the operator does
  not answer, the API server refuses, from any caller, `PreviewSession`
  creates, spec edits, and edits that add one of those labels or annotations or
  change its value. Before Kubernetes 1.28, it refuses every `PreviewSession`
  update then, other than writes to its status, finalizer removals included.


### Added

- Added `noFilterQueues` to the queue split status: the queues a session listed
  without a filter that the split config gives no `keyJqFilter` either, so the
  session receives nothing from them.
- The operator now reports why it can't start a session's agent, such as an
  admission policy that denies the agent pod or an agent image that can't be
  pulled, so the mirrord CLI shows that reason instead of timing out. Only the
  session's owner can read it.


### Changed

- Kafka queue splitting upgrades librdkafka from 2.10.0 to 2.15.0 and moves
  OpenSSL from 3.6.2 to the 3.5.10 long-term support release.
- Keep the license through license backend outages: Enterprise 24 hours, Teams
  and Free 1 hour
- Refuse a copy target at once, before its target is scaled down, when the
  operator lacks `create`, `get`, `delete`, `list` or `watch` on pods in its
  namespace. The operator status no longer shows a refused copy pod watch on a
  multi-cluster default cluster.
- When a split RabbitMQ queue holds a message with a NUL byte in a short-string
  property or header key, or with headers nested 64 or more levels deep, every
  session on that queue's split fails once the operator reaches the message,
  and the split is torn down. New sessions fail the same way until the message
  is consumed, removed or dead-lettered.


### Fixed

- Activities scheduled by Temporal workflows during a queue split no longer run
  eagerly on the worker that scheduled them, bypassing the split's filters.
- Fixed PostgreSQL branches failing in the sequence step when `dump_args`
  select only some schemas or tables (`--schema`, `--exclude-table`, and the
  like) and the source has sequences outside that selection. The branch now
  restores only the sequences it copied.
- Fixed an Azure Service Bus topic split replacing the deployed app
  subscription's `$Default` rule with an accept-all one when it ends, which
  dropped a `mirrord_route IS NULL` filter set there and let every message past
  the subscription's other rules. The split now saves the subscription's rules
  (filters and actions) in its cleanup record and puts them back after the
  split, and after a crash. While the split runs, the subscription still holds
  only the split's rule, so its own filters don't apply and their actions don't
  run. A split whose subscriptions' rules take more than 64 KiB together is
  refused. Rules that an earlier operator already reset are not recovered: set
  them again by hand. Downgrade to an earlier operator only when no topic split
  runs: an earlier operator that ends a split started by this one puts back
  only an accept-all `$Default` rule, and the subscription's other rules are
  lost.
- Fixed apps behind a share link building redirects and OAuth callbacks with
  the in-cluster address `<service>.<namespace>.svc:<port>` instead of the
  share link's host. share-ingress now sends `X-Forwarded-Host` with the share
  link's host, along with `X-Forwarded-For`, `X-Forwarded-Proto` and
  `X-Forwarded-Port`. Without an `X-Forwarded-Proto` from the ingress in front
  of share-ingress, the scheme is `https` and the port `443`; with one but no
  port, the port is the share link's own, or else `80` for `http` and `443` for
  `https`. An inbound `Forwarded` header gets the same host and scheme in every
  element. Apps that count trusted proxies in `X-Forwarded-For` see one more
  hop, the ingress in front of share-ingress.
- Fixed other subscriptions of a split Azure Service Bus topic getting the
  split's copies of messages on top of the originals: while a topic split runs,
  the operator narrows their rules to leave out the split's copies, keeps them
  narrowed when their owner writes them back (checked every
  `operator.azureServiceBus.filterCheckIntervalSeconds`, 60 by default), and
  puts the rules back when it ends. A rule it cannot narrow (such as a
  correlation filter on a number or a GUID) stays as it is and is named in the
  session status, and a rule already in the form a split writes, such as
  `mirrord_route IS NULL`, stays as it is during the split and after it. A
  subscription created during a split is narrowed when the next session joins
  the split. Two splits of one topic no longer feed each other's deployed app
  while both run. Turn the narrowing off with
  `operator.azureServiceBus.filterOtherSubscriptions: false`.
- RabbitMQ queue splitting no longer fails a split's broker connection when a
  temporary channel's close races the broker or the connection closing it.
- Temporal workers left patched while a split is torn down, or after it ends,
  keep receiving the real task queue's tasks instead of stalling until their
  pods are replaced. After an operator restart they stall again until the
  restarted operator finishes the teardown, up to 10 minutes, or, when the
  split had already ended, until their pods are replaced.
- `mirrord subscribe` and the operator's `Message Processing` logs report a
  queue message once the broker settles it, not on every failed delivery of it.
  On Kafka, a message whose session left before its copy went out now shows as
  unmatched to the other sessions.

## 3.244.0 - 2026-12-10


### Infrastructure

- Custom roles that give SSO users database branching need `branchdatabases` in
  `operator.metalbear.co` too. A CLI logged in through SSO reaches branch
  databases only through that group, and the operator serves the request only
  when RBAC allows the verb in both groups. The chart's user roles carry both;
  add this next to a custom role's `dbs.mirrord.metalbear.co` rule:

  ```yaml
  - apiGroups: ["operator.metalbear.co"]
    resources: ["branchdatabases"]
    verbs: ["get", "list", "watch", "create", "patch", "delete"]
  ```

  Before it creates a branch for an SSO user, the operator also checks that the
  user may `get` the target workload. The same goes for each ConfigMap and
  Secret the target's pod template or the branch names. The chart's user roles
  grant none of these, so give them where SSO users branch.

  On a primary with a separate default cluster, a branch built in another
  namespace than the request's also needs `create` on `branchdatabases` in that
  namespace on the default cluster. For SSO users, an S3 branch takes its
  bucket only from the target's pod template, such as one of its environment
  variables.

  A multi-cluster member with branching on grants the primary `get` on Jobs and
  CronJobs, so a branch can target them through a primary with a separate
  default cluster.
- The `mirrord-operator-envoy-remote` ClusterRole grants `get` on
  `previews/sync`, which a multi-cluster primary needs on the Default cluster
  to relay `mirrord preview sync`.
- The operator's `pods/portforward` grant on a multi-cluster primary that is
  also a workload cluster now also comes with `operator.previewEnv`, for
  serving synced code to preview replicas.


### Added

- A preview with code sync runs its replicas on every workload cluster of a
  multi-cluster operator in replicas mode: the Default cluster's pod serves the
  synced code to the other clusters' pods through the operator's tunnel, once
  every workload cluster's operator supports it. A target with `hostNetwork`
  keeps such a preview on the Default cluster only, and the
  `preview-replicas-degraded` annotation of the Primary's `PreviewSession` says
  why.
- `mirrord preview sync` works against a multi-cluster primary: the primary
  relays the sync to the operator of the Default cluster, which runs the
  preview's pod.


### Changed

- SSO users see only the first line of branch and preview errors.
- With `operator.sessionsManager` on, an unfiltered steal from a serverless
  target that names no replica now takes the traffic of every task of the
  service, not of one. Such a session covers every replica: requests reach the
  developer whichever task the load balancer picks, and tasks that start during
  the session join it. Set `operator.sessionsManagerMultiReplicaRouting: false`
  to pair each session with a single replica, as before.


### Fixed

- A BullMQ split's teardown no longer puts back a job that another split of the
  same queue is still delivering.
- A DB branch runs one migration Job at a time: when sessions sharing the
  branch set different migrations, a new set waits up to 10 minutes for the
  previous Job to finish instead of failing on the migration tool's lock. A
  migration Job whose pod can never start (for example `ImagePullBackOff`) is
  deleted once its run is recorded as failed, and an earlier Job that targets a
  replaced database pod is deleted instead of waited for. A ready branch that
  is rebuilt on its volumes after its database pod is replaced comes back ready
  when a session's migrations had failed on it, instead of failing for every
  session on it.
- Azure Service Bus: a topic split that starts before the cleanup records of an
  earlier split of the same workload have acted, such as right after that split
  failed to start, keeps working. Before, those records could put back the app
  subscription's accept-all rule, so the deployed app received every message of
  the topic, the session's included, then delete the split's own rule, and
  stamp the split's ingest subscription with the idle expiry of the
  `auto-delete` policy or, under `force-delete`, delete it. A cleanup record of
  any broker leaves a resource alone while another record of the same operator
  that is not being deleted tracks it, so the resource ends with the split or
  session that still uses it.
- BullMQ jobs no longer stay stuck after a failed resume.
- Database branching and `mirrord db-branches` work for CLIs logged in through
  SSO
- Multi-cluster previews reach the other workload clusters when their queue
  splits match no queue on the Default cluster, once the Default cluster's
  operator is updated too.

## 3.243.0 - 2026-12-08


### Infrastructure

- Add the `mirrord-operator-preview-copies` ValidatingAdmissionPolicy and
  ValidatingAdmissionPolicyBinding to the Helm chart, installed with preview
  environments on Kubernetes 1.30 or newer. The manifest `mirrord operator
  install` applies leaves them out. They refuse PreviewSession copy markers
  from callers who may not create cluster sessions. Turn them off with
  `operator.previewCopyAdmissionPolicy=false`. A multi-cluster setup is
  protected only once its primary is upgraded too: an older primary still
  copies a session's markers to the copies it creates.
- Copy-on-write database branching adds the resources and permissions below.
  Unless an item says otherwise, they install when `cowDbBranching.enabled` is
  true or `cowDbBranching.store.bucket` is set, so that the driver and the
  cleanup keep running for the clones and snapshots made before
  `cowDbBranching.enabled` is turned off:

  - The `mirrord-cow-csi` DaemonSet runs on the nodes
  `cowDbBranching.nodeSelector` picks, with the `system-node-critical` priority
  class. Its driver container runs privileged as root and mounts the host's
  `/dev`, `/sys`, `/run/lock/lvm`, `/lib/modules` (read-only) and kubelet's
  directory (`cowDbBranching.kubeletDir`, with bidirectional mount
  propagation), and `cowDbBranching.hostDir` when
  `cowDbBranching.storage.loopFile` is set. The DaemonSet runs
  `ghcr.io/metalbear-co/operator-cow-csi` (`cowDbBranching.image`) and the
  `csi-provisioner`, `csi-node-driver-registrar` and `livenessprobe` sidecars
  from `registry.k8s.io/sig-storage` (`cowDbBranching.sidecars`), and registers
  the CSIDriver `cowDbBranching.driverName` (`cow.csi.metalbear.co`).
  - The DaemonSet's `mirrord-cow-csi` ServiceAccount gets the `mirrord-cow-csi`
  ClusterRole, which may get, list, watch, create, patch and delete
  PersistentVolumes; get, list, watch and update PersistentVolumeClaims; get,
  list and watch StorageClasses, CSINodes and Nodes; list, watch, create,
  update and patch Events; and get and list `branchdatabasesnapshots`. Its
  `mirrord-cow-csi` Role in the operator's namespace manages
  CSIStorageCapacities and may get Pods and DaemonSets.
  - On OpenShift, the `scc-mirrord-cow-csi` SecurityContextConstraints admits
  privileged containers with every capability and host directories for that
  ServiceAccount.
  - The `mirrord-cow-csi-critical-pods` ResourceQuota in the operator's
  namespace admits the DaemonSet's `system-node-critical` pods and limits
  nothing else.
  - The `mirrord-snapshot-builds` NetworkPolicy in the operator's namespace
  limits snapshot builds to DNS, the bucket and the sources in
  `cowDbBranching.buildNetworkPolicy.sources`. Set
  `cowDbBranching.buildNetworkPolicy.enabled` to false to leave it out.
  - The pre-delete hook's ClusterRole may list PersistentVolumes, and its
  `mirrord-hooks` Role in the operator's namespace may list Pods and delete the
  `mirrord-cow-snapshot-key` Secret: the hook waits for clones and snapshot
  builds to be gone before the driver is removed.
  - The operator container gets the store's settings, and the keys in the
  Secret `cowDbBranching.store.operatorCredentialsSecret` names if it is set,
  so that it can delete snapshots' objects.
  - With `cowDbBranching.enabled` only, the operator's ClusterRole may manage
  and watch `branchdatabasesnapshots` and their status, create and delete
  StorageClasses (one per snapshot, named with
  `cowDbBranching.storageClassPrefix`), get, list, patch and delete
  PersistentVolumes (it patches and deletes only those of clones whose node is
  gone), list and watch PersistentVolumeClaims in every namespace, list Events,
  watch and patch Jobs (it creates each snapshot build's Job suspended and
  resumes it once a build slot is free), and watch Pods. Its `mirrord-operator`
  Role in its namespace may get, list, create, patch and delete Secrets and
  ConfigMaps: the copies a snapshot build reads, and the build's upload URLs.
  - On every install, the pre-delete hook's ClusterRole may list, get, watch,
  patch and delete `branchdatabasesnapshots`. Any database branching flag
  installs the new `BranchDatabaseSnapshot` CRD, and the
  `MirrordClusterExternalResource` CRD gains `cowSnapshotBuild`; apply the
  updated CRDs with this release.


### Added

- PostgreSQL, MySQL, MariaDB, MongoDB and ClickHouse branches can start on
  copy-on-write clones of a snapshot of the data their configuration copies. To
  use it, on Kubernetes 1.24 or newer, set `cowDbBranching.enabled`, a disk on
  the nodes in `cowDbBranching.storage.device` and an S3 bucket in
  `cowDbBranching.store.bucket`, and set `dbPod.cow` in the database's
  `<db>BranchConfig`. The operator does not start with an S3-compatible store
  in `cowDbBranching.store.endpoint` whose host the branch's source namespace
  could answer for, since snapshot builds look it up there first: a name of one
  or two labels, a Service port's name such as `http.tcp.minio`, or a name with
  a label `any` or `*`. Name a store in the cluster by its Service's
  `<service>.<namespace>.svc.cluster.local`, an IP address or a name ending in
  a dot. The first branch of a configuration builds the snapshot, and later
  ones start on a clone of it, in seconds on a node that already holds the
  snapshot, and store only what they change. On clusters that enforce
  NetworkPolicies, snapshot builds reach only DNS, HTTPS and the databases
  listed in `cowDbBranching.buildNetworkPolicy.sources`, so list each source
  there.
- With the operator-hosted sessions-manager (`operator.sessionsManager`),
  serverless AWS Batch tasks can be selected by the tags of their jobs:
  `mirrord exec` and the IDE attach to a task whose job tags match, and
  `mirrord up` starts a local process for every matching task. With
  `replace_task`, `mirrord up` can also replace the deployed code of a matching
  task, so that its job ends with the local process's exit code. Only tasks
  that set `MIRRORD_REMOTE_ADMISSION` to `true` or `1` can be replaced. Any
  user with client access to a task's scope can replace it, and the default
  mirrord user ClusterRoles give that access to every scope (see
  `operator.sessionsManagerUserRbac`). The operator reads the tags with its own
  AWS role (`sa.roleArn`), which needs `batch:DescribeJobs`; the comment at
  `operator.sessionsManager` in the chart's `values.yaml` shows the IAM
  statement. Selecting and replacing tasks needs mirrord 3.295.0 or later, and
  jobs that use the `mirrord-remote-bootstrap` image of this release.


### Changed

- A serverless task whose mirrord workload companion exits while it starts, for
  example because the operator's address doesn't resolve, now starts its
  application without mirrord at once. Before, the application waited out
  `MIRRORD_REMOTE_AGENT_STARTUP_TIMEOUT`, 30 seconds by default.
- Temporal splits honor `spec.drainTimeout` and wait up to 60 seconds when it
  is unset; a split that holds no task still waits up to about 30 seconds for
  its polls in flight to end.


### Fixed

- A queue-splitting session whose target pod has a native sidecar (an init
  container with `restartPolicy: Always`) that has exited, even with exit code
  0, now fails with `TargetPodsCannotStart`, naming that sidecar, instead of
  starting with no ready target pod.
- An MSSQL branch in `empty` copy mode whose database cannot be created fails
  with SQL Server's error instead of becoming ready without its database, and
  failures to import table data or restore sequence positions show SQL Server's
  error too.
- MSSQL branches copy the data of tables whose names contain `_`, which they
  used to import under the name with spaces in place of the underscores,
  failing the branch. Tables whose names contain characters a file name cannot
  hold, such as `/`, and tables whose names differ only by `_` versus a space,
  are copied too, instead of pointing at a missing directory or sharing one
  data file.
- MSSQL branches no longer fail on a branch database name that contains `'` or
  `]` in `empty` copy mode, where creating the database failed, or that
  contains `]` in `all` and `schema` copy modes, where importing its table data
  failed, and `sqlcmd` no longer replaces `$(...)` in the name with its own
  variables. In `all` and `schema` copy modes, table data is copied from a
  source database whose name contains `]`, for tables whose names contain `]`,
  and for unfiltered tables whose names hold non-ASCII characters, such as
  `café` or CJK names, instead of failing the data dump; in `all` copy mode it
  is also copied for tables whose names start with a space.
- MySQL and MariaDB branches whose source database can't be reached because
  something drops the packets, such as a NetworkPolicy or a firewall, now fail
  within about two and a half minutes instead of about twenty. When a branch
  can't reach its source, the error now says why: the client's own connection
  error, or that the check did not finish in time, and, when nothing answered,
  what to check in the cluster.
- Once the operator has begun starting a new queue-splitting session, a
  Kubernetes API request that gets no answer, or a status write that keeps
  failing, during the start, such as setting up its Kafka branch or writing the
  session's progress, no longer keeps the operator from deciding the start
  within the 150 seconds it waits for the session. The start fails with a
  timeout error instead, or, for a step the session can start without, goes on
  without it.
- Temporal splits stop polling while they drain and let the deployed worker
  take the tasks they buffered. A poll still in flight at teardown can still
  take a task, which then reaches no worker until it times out. That happens
  only when the split is removed before its drain ends, or after the split
  polled again while another queue of it drained.
- The operator no longer logs an error when a database branch's status update
  loses a race with another update, which it retries, while a status update
  denied by a webhook still shows as an error.
- Tighten validation of split session resources.

## 3.242.0 - 2026-12-08


### Security

- A Kafka client property that librdkafka refuses, or whose value the Java
  Kafka client cannot parse or validate, is now reported by its name only: its
  value, which may be a secret, no longer appears in the session's status, the
  CLI's error or the operator's log.
- A Redis Pub/Sub or BullMQ property list `tls` with whitespace around it, as a
  value read from a file ends in, now turns TLS on for a property list that
  sets `host` rather than `url`. Before, the operator connected over plain TCP
  and sent the password in cleartext.
- A Redis Pub/Sub or BullMQ property list that sets `url` now has its `tls`
  read, where before it was ignored. `tls` on with a `url` that does not
  connect over TLS, such as a `redis://` one, or that is blank or does not
  parse, now fails the split's start and the recovery of a running split after
  an operator restart, the upgrade to this release included, and BullMQ's
  cleanup of its recorded queues retries until the property list is fixed or
  deleted, instead of connecting in plaintext; give a `rediss://` or
  `valkeys://` url. A split already running with such a list ends at the
  upgrade, and its sessions fail. A `tls` that is not a spelling of on or off
  is now refused the same way, even with a `rediss://` url, where before a
  value such as `enabled` was ignored. `tls` off or blank leaves the `url` as
  it is.
- Errors about a `MirrordPropertyList` that cannot be parsed no longer show its
  spec to mirrord users; they say where it fails to parse, and the operator
  logs why.
- The `secure` parameter of a ClickHouse DB branch's source URL now turns TLS
  on for `true`, `yes`, `on` or `1` in any case, with whitespace around the
  value ignored. Before, any other spelling, such as `True` or `yes`, on a port
  other than 9440 or 8443 and a source URL other than an `https` one, made the
  branch's initialization connect to the source in plaintext and send its user
  and password in cleartext. `false`, `no`, `off`, `0` and a blank value leave
  TLS to the port and scheme, and any other value now fails the branch's
  initialization.
- The `tls` property of a NATS, NATS Pub/Sub or Temporal property list, and of
  a Redis Pub/Sub or BullMQ one that sets `host` rather than `url`, now turns
  TLS on for `true`, `yes`, `on` or `1` in any case, with whitespace around the
  value ignored. Before, any other spelling, such as `True` or `yes`, connected
  in plaintext unless another setting turned TLS on. `false`, `no`, `off`, `0`
  and a blank value leave TLS at its default, which other settings, such as a
  `tls://` NATS url or TLS certificates, can still turn on. Any other value, in
  any of these property lists, now fails the split's start, even where another
  setting already turns TLS on. It also fails the recovery of a running split
  after an operator restart, the upgrade to this release included, so a split
  started with such a value, which was ignored before, ends at the upgrade and
  its sessions fail. For NATS and BullMQ, the cleanup of the split's recorded
  resources retries until the property list is fixed or deleted. A property
  list changed while a split runs is read again only at the split's next start,
  recovery or cleanup.


### Added

- Added `heldQueues` to the queue split status: the Temporal task queues the
  operator stopped polling because a virtual queue buffer is full, with the
  full queue and since when.


### Changed

- A multi-cluster primary operator now retries its session connects to each
  cluster's operator as the client's `startup_retry` config says, when the
  mirrord CLI sends it, at most 10 times, at most 10 seconds apart, and with no
  retry starting more than 5 minutes after its first attempt: it retries
  answers of 429, 503 and 504, waiting the longer of its own backoff and an
  answer's `Retry-After`, within those bounds. Otherwise it retries as the
  default `startup_retry` does.
- A queue split session that ends because its target or split config changed,
  for example after a deploy that renames a mounted ConfigMap or Secret, or a
  config edit that drops a Kafka queue, also while the operator was down, is
  logged at WARN instead of ERROR. So is the pod mutator's refusal of a volume
  redirect whose volume is gone from the pod or now names another ConfigMap or
  Secret, so an alert on that ERROR no longer fires.
- A queue-splitting session start that fails because its target pods cannot
  start is now logged by the operator as a warning instead of an error. The
  operator's log line for the session's start, beside the split's own, now
  follows the same rule for every failure the session causes, and so does a
  running session whose split fails for the same reasons.
- A queue-splitting session start that gives up on `MirrordPropertyList` or
  `MirrordKafkaClientConfig` objects the operator is still listing now names
  what the API server answered the operator's last attempt to list them.
- A queue-splitting session that cannot start because of a mistake in its split
  config now fails with a 400 instead of a 500: a volume, property list or
  Kafka client config the split config names that does not exist, queue values
  that do not resolve from the target, a Kafka consumer with no consumer id
  (group id or app id), an SQS queue, Kafka topic, Pub/Sub subscription or
  topic, Service Bus queue, topic or subscription, or NATS stream or consumer
  it names that the broker does not have (for SQS, also a queue the operator
  may not access, which SQS answers alike), a Service Bus topic that detects
  duplicates, Kafka client properties a Kafka client refuses (a property
  librdkafka does not know, or a value the client cannot parse or validate),
  property list connection settings a broker client cannot use (a GCP
  `credentials_json` that is not JSON or not a service account key, a Service
  Bus service principal missing a property or with a value Azure refuses, a
  Service Bus connection string missing a field, a NATS or Redis `url` that
  does not parse, a Redis `host` or `port` the operator refuses, a `tls` value
  it does not recognize, or a `redis://` url with `tls` on), or configs that
  conflict. So does a session whose own queue filter does not compile, or that
  the Java Kafka client cannot run (a composed filter, protobuf payload
  decoding, or a jq builtin it lacks). A start that needs to read a `podFile`
  source from a target with no running or ready pod fails with a 422, and one
  whose workload patch conflicts with a patch already applied to the target
  fails with a 409. Kafka-branch sessions, which got a 500 `KafkaBranchFailed`,
  and previews get the same codes. A connect asking for `*` and a named queue
  on a target with no `MirrordSplitConfig` now gets a 400 instead of a 500. On
  a multi-cluster connect, a target workload the operator fails to read for a
  reason other than its not existing (a refused read, a timeout, or an error of
  the API server) now fails the session with a 500 instead of a 400, as the
  operator's own failure.
- Azure Service Bus: a split config with a Service Bus entry that reads a queue
  now gets the `tmpNameTemplate` checks BullMQ gets: the template must contain
  `{{RANDOM}}`, may use only `{{RANDOM}}`, `{{FALLBACK}}` and `{{ORIGINAL}}`,
  and must fit the 260 characters of a queue name, or the config is refused.
  Without `{{RANDOM}}` every session queue gets one name, and under the default
  cleanup policy an ended session's queue now stays until Azure removes it, so
  the next session could not create its own. Entries that read a topic
  subscription do not use the template and are not checked. A refused config
  refuses its other entries too, and a split running on it at upgrade time is
  not resumed, so fix such a template before upgrading.
- Azure Service Bus: an `auto_delete_on_idle` property shorter than 5 minutes,
  such as `PT1M`, is now replaced with the default of 5 minutes, with a warning
  in the operator log. Service Bus refuses expiries under 5 minutes, so with
  such a value the expiry of every ended session subscription failed and its
  cleanup retried. A value that is not an ISO 8601 duration, such as
  `00:30:00`, is replaced the same way. Set it to `PT5M` or longer.


### Fixed

- A NATS property list `url` that lists a cluster's servers separated by commas
  now connects to the cluster, instead of failing the split's start. A `tls://`
  server anywhere in the list makes the whole connection TLS, so the operator
  does not connect to the list's `nats://` servers in plaintext. A comma
  anywhere in the `url` now separates servers, so a literal comma in it is
  written `%2C`; credentials belong in the `username`, `password` or `token`
  properties, as the client does not authenticate with those in the `url`. A
  `url` with a comma inside a server's credentials now fails with an error
  saying so. A username and password written in the `url` no longer appear in
  the operator's errors about the connection. A `ws://` or `wss://` server in
  the `url` now fails the split's start with an error saying WebSocket URLs are
  not supported, instead of being connected to over plain TCP without TLS.
- A Redis Pub/Sub or BullMQ property list `host` may now end in a port, as
  `redis.example:6380` or `[::1]:6380`, which is used when `port` is unset; a
  `host` and a `port` that name different ports are refused. A `host` with a
  scheme, credentials, path, query, fragment, empty port or port 0 in it, and a
  `port` that is not a port number or is 0, are refused too; a username is
  given through `url`. A refusal fails the split's start, fails the recovery of
  a running split after an operator restart, whose sessions then fail as not
  recovered, and, for BullMQ, makes the cleanup of its recorded queues retry
  until the property list is fixed. Before, with `port` unset, BullMQ connected
  to port 6379 for a `host` with a port, and with `db` set it connected to
  another host for a `host` with a scheme, which without `db` failed with an
  invalid database number. A BullMQ `port` that is not a port number used to
  connect to port 6379, and a BullMQ `port` with a trailing line break now
  connects to that port instead of 6379. For both brokers, whitespace around
  `host`, `port` and `db`, as a value read from a file ends in, is ignored.
- A Redis Pub/Sub or BullMQ property list `password` now reaches the server
  exactly as given, as the operator percent-encodes it in the URL it builds
  from `host` and `port`. Before, a Redis Pub/Sub password with `/`, `?`, `#`
  or `%` broke the URL or was altered, and its tabs and line breaks were
  dropped; a BullMQ password had each `%` followed by two hex digits decoded. A
  password that was percent-encoded by hand must now be given as it is. A Redis
  Pub/Sub password whose value, from a Secret, a ConfigMap or given literally,
  ends in a line break that the server's password lacks, as a Secret created
  with `kubectl create secret --from-file` can, now fails authentication;
  remove the line break, as by creating the Secret with `--from-literal`.
- A Temporal queue-splitting session no longer fails with a queue not resolved
  error after an operator restart when its split config names the same task
  queue under two queue ids, such as an explicit id and a wildcard. The
  restarted operator serves the task queue under both ids, as it does on a
  fresh start.
- A copy target's create is answered within 50 seconds, with a request to retry
  when it cannot finish by then, as while a multi-cluster primary's member
  clusters are still starting its session, instead of being cut off by the
  Kubernetes API server after 60 seconds. The multi-cluster session that create
  started is then deleted once its member clusters finish starting it or time
  out, and is no longer left behind for good when the request was cut while the
  session was being created.
- A multi-cluster primary operator now stops connecting to its member clusters
  when the client leaves while the session is still starting and before the
  client has sent 64 messages, as with a Ctrl-C during a member's cold start.
  The session, and the queue splits on its member clusters, are then cleaned up
  once the session's TTL passes after the client left, instead of only after
  the primary finished its connects to the members, which could take several
  minutes.
- A queue-splitting session that asks for a queue its target's
  `MirrordSplitConfig` does not have, or has only under another broker, is
  refused when it connects, with a 400 that names the queue, the
  `MirrordSplitConfig`s it was looked up in (or the target, when only legacy
  queue objects apply), and the brokers the config has it under. It no longer
  reaches a running split of the target, which rebuilt itself for the queue and
  ended every other session on it, or split the queue as the other broker's.
- A queue-splitting session that starts while the operator is still listing its
  `MirrordSplitConfig`, `MirrordPropertyList` and `MirrordKafkaClientConfig`
  objects, or the legacy `MirrordWorkloadQueueRegistry` and
  `MirrordKafkaTopicsConsumer` ones, as for a while after the operator starts,
  no longer fails or asks for a retry within a few seconds. It waits up to a
  minute for the listing to finish (a copy target up to 40 seconds from its
  create), and then asks for a retry: CLIs from 3.162.0 retry it, older ones
  fail the session, and preview environments and copy targets retry their
  split's start themselves for up to 10 more minutes. Upgrade a multi-cluster
  primary before or together with its member clusters: an older primary takes a
  member's request to retry for a failure. A listing the API server keeps
  refusing fails the start as soon as the API server has refused it again 45
  seconds or more after the first refusal, naming the refusal; a start whose
  wait ends before then is asked to retry as above, with the refusal as the API
  server's last answer. A listing holding an object the operator cannot read
  fails the start at once, pointing to the operator's log, which says why the
  operator could not read it.
- A queue-splitting session whose target pods crash with the split queues, but
  start too slowly to crash three times while the operator waits up to 2
  minutes for a ready target pod, now fails with `TargetPodsCannotStart`,
  naming the crashed container and how it crashed, instead of starting with
  nothing consuming the split. When setting up a new session's split takes
  long, the operator ends that wait in time to give `mirrord` its verdict
  before `mirrord` stops waiting for the session to start, instead of `mirrord`
  timing out.
- Azure Service Bus: a queue split that fails to start, or does not start in
  time, tears down what it created before the workload's next split starts. The
  app's subscription receives every message again right away, and the messages
  caught in the operator's ingest subscription are handed to it before that
  subscription is removed. A split of another broker that fails after its
  queues started, such as when the workload patch fails, now also tears down
  what it created right away, instead of leaving it to the cleanup records. So
  does a split of several brokers for the brokers that started before one of
  them failed. When the patch request itself failed or timed out, pods may
  already read what the split created, so Kafka still leaves its fallback
  topics and temporary group to their cleanup records.
- Azure Service Bus: an ended session's queue gets an idle expiry instead of
  being deleted, as its subscription already did, so an app that still reads it
  keeps it instead of recreating it outside mirrord's cleanup. With
  `per_session_subscription_cleanup: force-delete` both are deleted.
- Azure Service Bus: session subscriptions that a still-running app recreated
  with the accept-all rule, and the session subscriptions and temporary queues
  the operator left behind, are cleaned up whenever a split starts or a session
  joins one. Of the ones left by earlier operator releases, only the recreated
  subscriptions are cleaned up; delete the rest by hand once.
- Azure Service Bus: under the default cleanup policy, a queue split no longer
  deletes its main output queue while target pods may still read it.
- CockroachDB branch databases no longer reserve a ballast file on their
  volume. CockroachDB sized that file from the whole node disk, so on a branch
  without a persistent volume it nearly filled the volume's size limit (1 GiB
  by default) before any data was copied, and the branch pod could be evicted.
- DB branch statuses now show failure logs from the branch's init containers
  and from copy and migration Jobs as plain text instead of raw terminal color
  codes, and the init containers' own logs (`kubectl logs`) are plain text too.
  A status also notes when earlier output was dropped to keep a container's log
  within 8KiB.
- Fixed share links not reaching a preview's own `/health`: share-ingress now
  serves its own health check on `/mirrordhealth` and the chart's liveness and
  readiness probes use it. Use the share-ingress chart and image from the same
  release.
- Pod mutating webhooks of a split workload match only the workload's
  namespace. Pods with the same labels in other namespaces no longer wait on an
  admission call to the operator, up to 5 seconds each, which slowed pod starts
  on clusters running the same workload in several namespaces.
- Queue splits follow a deploy that points a mounted config volume at a renamed
  ConfigMap or Secret. Such a deploy ends the sessions and previews on that
  target
  with an error naming the volume and both objects, and the next session splits
  the
  queues from the new object once it exists and names them. In a multi-cluster
  setup, a cluster other than the
  default one keeps its split on the old object until the split ends there.
- Split Temporal workers start workflows, schedules and activities on the real
  task queue; restored workflow starts skip eager start. Schedules, workflows
  and activities that were put on a virtual task queue (a `mirrord-` name, or
  one rendered from `tmpNameTemplate`), for example by an earlier operator,
  stay there: update those schedules and activity options to the real task
  queue by hand, and terminate those workflows and start them again.
- The operator no longer creates a Kafka topic that a split config names but
  the cluster does not have, on a cluster that creates topics clients ask
  about, and so no longer splits that new, empty topic on the session's next
  start.
- The operator now gives up a list or watch request for its configuration
  objects whose answer does not begin, or a list whose answer stops arriving
  midway, as when its connection to the API server breaks, and makes it again;
  a list answer that keeps arriving is read to its end however long it takes.
  For the `MirrordSplitConfig`, `MirrordPropertyList` and
  `MirrordKafkaClientConfig` objects, and the legacy
  `MirrordWorkloadQueueRegistry` and `MirrordKafkaTopicsConsumer` ones, that a
  queue-splitting session's start reads, it does so after 30 seconds without an
  answer, or without more of one; before, such a request could keep these
  starts failing until the operator restarted. For the watches behind its
  status conditions on `MirrordPolicy`, `MirrordClusterPolicy`,
  `MirrordProfile`, `MirrordClusterProfile`, `MirrordTlsStealConfig`,
  `MirrordClusterTlsStealConfig`, `MirrordPropertyList`,
  `MirrordWorkloadQueueRegistry`, `MirrordKafkaTopicsConsumer` and
  `MirrordKafkaClientConfig` objects, its verdicts on `MirrordSplitConfig`
  objects, and a multi-cluster primary's syncing of `MirrordSplitConfig`,
  `MirrordPropertyList` and `MirrordWorkloadQueueRegistry` objects to its
  member clusters, it does so after 65 seconds without an answer, or without
  more of one; before, such a request could stop these until the operator
  restarted.

## 3.241.0 - 2026-12-06


### Security

- Only a preview's creator may post its secret mounts
- Preview logs through SSO require get on pods/log on every cluster that holds
  a copy of the preview
- Preview sessions created by a client can't carry the operator's multi-cluster
  copy labels
- SSO previews use only the target, Secrets and ConfigMaps their creator may
  read, on every cluster that runs the preview or its queue split


### Infrastructure

- Custom user roles need operator.metalbear.co previewsessions for previews
- The `PreviewSession` CRD gains `spec.dbBranching.genericBranchNames`; apply
  the updated CRDs with this release for preview environments to use generic
  database branches.


### Added

- Azure Service Bus queue splitting supports queues and subscriptions that
  require sessions, forwarding up to `max_concurrent_sessions` (default 8)
  sessions at once.
- Serve preview sessions to developers logged in through SSO


### Changed

- In SQS mirror mode, the deployed workload now gets its copy of a message
  first, and a message the session's temporary queue then refuses is removed
  from the original queue, so the session goes without it. Before, such a
  message was held back from the workload too for as long as the split lasted,
  and then reached it, moved to the dead-letter queue, or expired.
- Queue split start failures caused by the user's config are logged at WARN
  instead of ERROR.
- SQS queue splitting now handles a redelivered message once while the operator
  runs: it isn't counted again in `mirrord_read_sqs_messages_count`, its
  session events aren't published again, a copy a queue already took isn't sent
  again, and a refused message, a left-out session key, or a failure to fetch a
  message's S3 object metadata is logged once instead of every 15 seconds. A
  session's message event is now published only after its copy was sent, so a
  copy the session's queue refuses no longer shows as routed to the session.
- Temporal splits buffer 128 workflow and 128 activity tasks per virtual task
  queue by default (`max_buffered_tasks` in the queue entry's `queueConfig`
  property list changes it, `0` turns it off). While any virtual task queue of
  a split is full for a task kind, the split stops polling that original task
  queue for that kind until the queue is below the cap again, and the backlog
  waits in Temporal; no task is dropped while the split runs, though a buffered
  task's Temporal timeouts keep running while it waits, a query or a Workflow
  Update held past its caller's deadline fails, and an activity left waiting in
  Temporal through a long pause can hit its ScheduleToStart timeout. A
  session's buffered tasks move to the main queue when the session ends, which
  can put the main queue over the cap until the deployed worker brings it
  below, and a split resumed after an operator restart sends a session's
  matching tasks to the main queue until the session re-attaches. A split that
  ends or an operator restart drops the buffered tasks, as before, and Temporal
  dispatches them again when their timeouts run out. A full queue no worker
  polls, the main one of a target scaled to zero or a session worker that is
  not running, holds the split's polls of that task queue until a worker polls
  it or the queue goes away with its session or the split. Operators with
  `max_buffered_tasks` set used to drop new tasks at a full main queue and to
  send a session's tasks to the main queue at a full session queue.


### Fixed

- A preview environment that uses a generic database branch now connects to the
  branch instead of the source database, as a local session does, and keeps the
  branch alive while it runs. This needs a mirrord CLI that sends generic
  branches with the preview.
- A queue split can include several Kafka queue entries that consume the same
  topic in different consumer groups, such as two consumers of one workload
  that each read every message of the topic. Each entry gets its own fallback
  topic, so each entry must read the topic from its own environment variable:
  one variable can't name two fallback topics, and a split whose entries share
  it fails. Entries that share both topic and consumer group are still refused,
  as is a shared topic read from a mounted file. Autoscaler triggers on the
  consumer groups of such entries are not redirected; use
  `scaleTriggerOverrides` for them. `{{<id>.queue}}` in an override resolves
  only for an entry with a single topic; an override using it on an entry with
  several topics is skipped with a warning, and its trigger stays on the
  original topic.
- A split config with Temporal queues is refused when its `tmpNameTemplate`
  would give two workloads splitting the same task queue the same main task
  queue, instead of one workload taking the other's tasks: the template must
  contain `{{FALLBACK}}` or `{{WORKLOAD}}`.
- An Azure Service Bus split whose receiver Service Bus refuses fails at once
  with the reason, instead of timing out after 30 seconds.
- Fixed MongoDB branches reporting ready before they accept connections from
  the application.
- SQS queue splitting now forwards messages as large as the original queue
  accepts. Its temporary queues take messages up to 1 MiB, the largest SQS
  allows, or the original queue's own limit where an SQS endpoint refuses 1
  MiB, and the session key is left off a message it would push over its queue's
  limit. Before, a message routed to a session that was within a few dozen
  bytes of the original queue's limit was refused by the temporary queue on
  every delivery, and reached neither the session nor, in mirror mode, the
  deployed workload while the split lasted.
- Share links of previews and local sessions carry WebSocket connections, such
  as a dev server's live reload. Before, `mirrord-share-ingress` answered the
  upgrade with `101 Switching Protocols` and then closed the connection before
  any frame went through, so a page that waits on such a connection stayed
  blank.
- Splitting an Azure Service Bus topic with duplicate detection fails at start
  instead of delivering nothing.
- Temporal splits keep feeding the target workload when the split config sets a
  custom `tmpNameTemplate`

## 3.240.0 - 2026-12-02


### Security

- The containers that run the operator image in database branch pods (the
  `copy-binary` init containers and the Redis, DynamoDB and Spanner setup
  containers), the preview `mirrord-db-sidecar`, the mssql-tools containers,
  the Kafka branch broker on its default image and the `mirrord-cleanup`
  uninstall hook run without privilege escalation, with every Linux capability
  dropped and the RuntimeDefault seccomp profile; all of them but the
  mssql-tools containers also run as non-root. All of them but the broker also
  get a read-only root filesystem, so a custom-built operator or mssql-tools
  image that writes to its root filesystem no longer works there. The preview
  code-sync install container also gets a read-only root filesystem, and pins
  uid 1000 only when the target pod sets `runAsUser: 0`, so it starts under
  OpenShift's restricted-v2 SCC. A broker on a custom `brokerPod.image` gets
  only the security contexts set in `brokerPod`. The operator, license server
  and share ingress pods also get the RuntimeDefault seccomp profile, and the
  license server's and share ingress's containers drop every Linux capability.
  The operator image runs as the numeric uid and gid 1000, and the mssql-tools
  image as the numeric uid 1654.
- The default Liquibase migration image, `liquibase/liquibase:4.33`, has open
  upstream CVEs in its bundled JRE and in jackson-databind, and no 4.x release
  fixes them. To serve a patched build under the tag `4.33`, set
  `dbPod.migrationImages.liquibase.registry` in the PostgreSQL, MySQL, MariaDB,
  SQL Server and CockroachDB branch configs.
- `mirrord subscribe` and the operator's `events` API only stream the events of
  workloads that the subscriber may `get`, a check that `mirrord exec` also
  makes on its target, so access to `events` no longer exposes the intercepted
  traffic of other teams' workloads. `mirrord exec` also needs `proxy` on the
  operator's `targets`, so a user whose Roles grant `targets` only for some
  workloads, while a broader read role grants `get` on others, sees the events
  of those other workloads too. In a multi-cluster setup, upgrade the operators
  on the Workload clusters too, because the Primary doesn't show events from
  older ones.


### Infrastructure

- Added the `operator.hostNetwork` chart value, off by default, which runs the
  operator pod on the network of its node for clusters whose control plane
  cannot reach pod IPs, such as managed clusters with an overlay CNI like
  Calico. The operator's ports then become ports of the node, NetworkPolicies
  may not apply to the pod, `operator.port` must be from 1024 to 65535, and the
  Kafka splitting sidecar is not supported.
- The operator role gets `get`, `list`, `create`, `update` and `delete` on
  `horizontalpodautoscalers` for preview environments.


### Added

- Each `mirrord subscribe` event names the workload it was intercepted on, in a
  `namespace` field and a `target` field with the target's `kind` and `name`,
  as in `{"namespace": "my-ns", "target": {"kind": "deployment", "name":
  "my-app"}}`. The operator's `events` API also takes a `namespace` parameter
  that streams the events of one namespace only.
- Preview environments can copy the target's HorizontalPodAutoscaler with
  `feature.preview.autoscale`.
- The Free plan dashboard lists the paid features that users tried and mirrord
  refused, with the plan each one needs, how often it was refused in each
  cluster and when it was last refused.
- The dashboard has a cluster filter beside the time range, which limits the
  General, Preview environments and Topology tabs to one cluster. The filter
  lists the clusters whose operators report a cluster id, with their operator
  version and the time of their last report, and the clusters can be named
  there. In the cloud, only admins of organizations that share their data can
  name them.
- `<db>BranchConfig.dbPod.podSecurityContext` and `dbPod.securityContext` set
  the security contexts of database branch pods and of their copy and migration
  Job pods, so they can run in namespaces that enforce the restricted Pod
  Security Standard; `securityContext` applies to every container of those
  pods, init containers and sidecars included.
  `kafkaBranchConfig.brokerPod.podSecurityContext` and
  `brokerPod.securityContext` do the same for Kafka branch brokers.


### Changed

- A split config's `Drained` condition, when `False`, now has the reason
  `QueuesKept` when teardown left temporary queues in place, and
  `QueuesDeleted` when it only deleted queues that still held messages or whose
  messages it could not count, instead of `MessagesRemaining`. The deleted
  queues are listed under each workload's `deletedQueues` in the config's
  status, apart from the queues left in place under `keptQueues`. If you apply
  the operator's CRDs separately, apply the updated ones so the status keeps
  `deletedQueues`.
- During a queue split's teardown, the workload's
  `MirrordClusterWorkloadPatchRequest` now stays in deletion under the
  `operator.metalbear.co/queue-split-teardown` finalizer until the temporary
  queues are counted and deleted. After an operator restart mid-teardown, it
  stays until the next operator start finishes the teardown.
- The `mirrord subscribe` events of a copy-target session that steals from its
  copy pod name the original target in `service_name`, instead of the generated
  copy pod. On a multi-cluster Primary, such sessions still name the copy pod,
  so only users who may `get` that pod see their HTTP events.


### Fixed

- A queue split session that was already running before an operator restart,
  and fails after its split resumes, now ends as a running session: its cleanup
  details are kept and the tools using it are told, instead of it failing as a
  new session.
- A queue split that gets stuck now fails the sessions that join it with an
  error, and lets deleted sessions go, instead of holding them until the
  operator restarts.
- A queue split's phase now reaches a `MirrordSplitConfig` the operator copies
  from the shared CRDs as the split starts, instead of only after the split's
  phase or session count next changes.
- A queue split's teardown that an operator restart cuts short is now finished
  at the next start, before a new split of that workload starts: its temporary
  queues are counted, deleted and reported in the split config's `Drained`
  condition, or, when the operator can no longer rebuild the split, reported as
  a teardown that didn't finish, instead of being deleted unreported.
- A split config's `Drained` condition no longer says the workload consumed
  every temporary queue when teardown deleted one that still held messages or
  whose messages it couldn't count: a Kafka fallback topic, an SQS queue, a
  NATS stream, an Azure Service Bus queue (dead-lettered messages included), or
  a Google Pub/Sub subscription the operator may not read. A Kafka fallback
  topic whose backlog can't be measured, as with a Kafka Streams split resumed
  after an operator restart or a Java client that can't report consumer lag,
  now leaves `Drained` False too, unless the drain had already found it
  consumed.
- A split config's `Drained` condition no longer says the workload stopped
  reading a temporary queue that teardown kept while some target pods weren't
  replaced: such entries now say those pods may still read it.
- A split config's `Drained` condition now lists the temporary queues teardown
  leaves in place that it used to leave out: Kafka fallback topics kept for
  pods that weren't replaced or a forwarder that didn't stop, a RabbitMQ queue
  a consumer still reads, and queues whose delete failed, which their cleanup
  records delete later.
- Fail copy target sessions with a clear error when the operator cannot watch
  copy pods
- MongoDB branches retry a cut connection while listing the source databases,
  and a connection the source closes in the middle of a reply (`early eof`) is
  retried like any other connection error instead of failing the branch at
  once.
- On a self-hosted license server, a usage report on one cluster gives
  `ciMetrics.currentRunningSessions` as `null` instead of `0`, because running
  CI sessions are stored without their cluster.
- Queue splitting no longer waits without limit for the operator to list its
  `MirrordPropertyList`, `MirrordSplitConfig` and `MirrordKafkaClientConfig`
  objects, and fails or retries the lookup instead.
- Queue splitting's SQS and S3 requests that the endpoint stops answering now
  time out and are retried instead of hanging.
- Queue splitting's cleanup of leftover broker resources never builds its
  client from a property list of the same name in the operator's namespace. It
  uses the property list in the namespace the resource was recorded with or,
  for Kafka, a `MirrordKafkaClientConfig` of that name when that namespace has
  no such list. Kafka topics left by older operators always use their
  `MirrordKafkaClientConfig`.
- Redis and NATS Pub/Sub splits keep feeding the deployed workload while no
  session is attached
- The dashboard's error notifications have readable text in dark mode.
- When a queue split's teardown doesn't finish deleting its temporary queues
  within 5 minutes, the split config's `Drained` condition now turns `False`,
  and its status says it's unknown which of them are left. If some target pods
  weren't put back on the original queues, it adds that those pods may still
  read them.

## 3.239.1 - 2026-11-26

Maintenance build.


## 3.239.0 - 2026-11-26


### Infrastructure

- Added the `sso.scopes` chart value for the login scopes.
- For `mirrord preview wake`, when `operator.previewEnv` is on, the
  `mirrord-operator-user` and `mirrord-operator-ci` ClusterRoles, and every
  `roleNamespaces` Role, gain `get` and `list` on `previews/wake` in API group
  `operator.metalbear.co`. In a multi-cluster setup, the
  `mirrord-operator-envoy-remote` ClusterRole gains `get` on `previews/wake` in
  API group `operator.metalbear.co`, which the primary uses to wake the copies
  of a preview on each workload cluster.
- User roles may list namespaces through the operator API; the operator may
  list namespaces.
- User roles may read mirrord profiles through the operator API.


### Added

- Added browser login for `mirrord login --url` on SSO operators.
- SSO logins own sessions and count seats like kubeconfig logins
- The license server and its dashboard list the clusters whose operators report
  a cluster id, with the time of their last report, and let admins name them.
  Requires operator 3.182.0 or later.
- The operator serves `mirrord preview wake`: it wakes every preview under a
  key, keeps them from idling while the command waits for their pods, and on a
  multi-cluster primary also wakes each preview's replicas on the other
  workload clusters. A replica cluster whose operator can't be reached or is
  too old to wake previews is reported to the CLI as a warning.
- The usage, trends and topology reports accept a `cluster_id` parameter that
  limits them to one cluster, and such a report names the cluster in
  `clusterId`. On a self-hosted license server, a report on one cluster leaves
  out the CI and preview environment figures, because they are stored without
  their cluster.
- mirrord ls offers an SSO user the namespaces they may list targets in.
- mirrord sessions and operator commands run through an SSO login.


### Fixed

- A preview session whose `idle.wakeTimeoutSecs` is too large no longer fails
  when it wakes, or when an operator restart finds it waking: the operator caps
  the wake timeout instead of crashing the preview's task.
- A preview that failed because one of its multi-cluster replicas or its queue
  splitting failed no longer comes back and keeps running: once a preview is
  marked failed, the operator keeps it failed.
- Fixed MongoDB branches failing with "Database name not found in URL path"
  when the connection URL has no database in its path, such as an Atlas
  connection string: the branch now copies the database the `name` field names.
- MongoDB branches no longer fail when the image's first start loses its port
  to the init server.
- MongoDB branching keeps a `mongodb+srv` source URL given through connection
  params.
- On multi-pod targets, the operator now waits up to 30 seconds for every agent
  to intercept a port before it confirms the subscription. This stops `mirrord
  preview start` and `listen()` in `mirrord exec` from returning while some
  pods still serve traffic directly.
- `kubectl get previewsessions` no longer shows a stale status while a preview
  starts again: after an operator restart the Ready column no longer reads
  True, and once a `mirrord exec` session that paused a preview that was
  running ends, the preview shows Waiting with Ready False from that moment
  until its pods are ready, instead of Ready until the restarted preview
  finished its setup; a preview that was idle when paused stays Idle. The Idle
  column of the wide output also no longer keeps an old time once a preview
  that was waking when the operator restarted is ready.

## 3.238.0 - 2026-11-25


### Infrastructure

- Member clusters installed with `multiClusterMemberGcpPrincipal` get two new
  ClusterRoleBindings, `mirrord-operator-envoy-gcp` and
  `mirrord-operator-envoy-remote-gcp`, which bind the primary's Google identity
  (a Google service account email, or a workload identity federation
  `principal://`) to the existing `mirrord-operator-envoy` and
  `mirrord-operator-envoy-remote` ClusterRoles. Groundwork for the `gke` auth
  type, which is not yet supported.


### Fixed

- Fixed filtered steal sessions that stopped stealing from a target pod after
  an agent took longer than the agent `startup_timeout` to start. The operator
  now deletes the agent pod of each timed-out start attempt, so it cannot start
  later and remove the traffic redirection of the agent in use.
- On ECS, a process that loads mirrord in the application container while the
  workload-companion still listens on the connection handoff socket set in
  `MIRRORD_REMOTE_HANDOFF_SOCKET` no longer deletes that socket and starts a
  workload-companion of its own. When `MIRRORD_REMOTE_HANDOFF_SOCKET` names a
  file that isn't a socket, mirrord fails with an error instead of deleting it.
- Requests to an ECS service now reach your local process when the application
  accepts them in workers that run as another user, such as the `www-data`
  workers of nginx and php-fpm. Those workers used to serve every request
  themselves.
- The MSSQL tools image no longer ships golang.org/x/net and
  golang.org/x/crypto versions that vulnerability scanners flag as critical.

## 3.237.0 - 2026-11-24


### Security

- Queue splitting jq filters can no longer call `env`, `halt` or `halt_error`,
  which let a filter read the operator's environment variables or stop the
  operator process. A filter that calls one of them is rejected with an
  `Undefined filter` error.


### Fixed

- ECS services with a container health check no longer lose their mirrord
  sessions with `serverlessdataplanes "<id>" not found`. Health checks and `aws
  ecs execute-command` sessions no longer start a workload-companion of their
  own that took over from the application's.
- Fixed a Redis Pub/Sub split that stopped forwarding messages for good when
  the Redis server accepted the connection of an exact or pattern subscription
  but never answered. The operator now gives up after 30 seconds and retries.
- Kubernetes usernames that differ only in letter case count as one user for
  Kubernetes-user seat tracking and license-server usage reports.
- Operators configured with only a cloud API key now report CI and preview
  sessions to the cloud. Stopped sessions can be deleted even when the cloud
  API key has been revoked.
- Retry Kubernetes 410 expiry errors during split-session readiness waits
  within the original initialization timeout.
- Show underlying Kubernetes API diagnostics when multicluster router creation
  fails and in queue-splitting preview failures reported by `mirrord preview
  status`.

## 3.236.0 - 2026-11-20


### Security

- Moved the `operator-kafka-proxy` image to the Debian 13 distroless base and
  raised its `netty` and `jackson-databind` dependencies to fixed releases,
  closing the critical `libbrotli1`, `netty-handler` and `jackson-databind`
  vulnerabilities that image scans reported. The JVM truststore now comes from
  the Debian `ca-certificates` package instead of the Temurin bundled store,
  which drops six roots the previous image trusted (OISTE Server Root ECC G1
  and RSA G1, SwissSign RSA TLS Root CA 2022 - 1, TrustAsia TLS ECC and RSA
  Root CA, emSign ECC Root CA - G3) and re-adds ten it did not (Baltimore
  CyberTrust Root, GlobalSign Root CA, Entrust.net Certification Authority
  (2048), Go Daddy Class 2, Starfield Class 2, XRamp Global CA and the four
  CommScope Public Trust roots), so brokers whose certificates chain only to
  one of the dropped roots, or that want to pin specific roots, need an
  explicit `ssl.truststore.*` configuration.


### Added

- The operator logs, for each target pod of a session, when an agent loads,
  fails to load or is lost, and each port that the agent subscribes.


### Changed

- A preview session's operator log lines name the preview's key as well as its
  target.
- Bumped the bundled Cloud SQL Auth Proxy to 2.28.0.


### Fixed

- Branches of ClickHouse Cloud databases now start: their `Shared*MergeTree`
  tables get the matching plain `*MergeTree` engine.
- ClickHouse branches now copy column names and comments that contain text like
  `ReplicatedMergeTree('…', '…')` as they are, instead of rewriting them along
  with the table engine.
- ClickHouse branches now copy rows when the source user's settings profile
  sets `asterisk_include_materialized_columns` or
  `asterisk_include_alias_columns`.
- ClickHouse branches now copy the rows of tables whose column names contain a
  backtick or a backslash.
- ClickHouse branches now start when a copied table has no rows.
- Database branch init containers retry a source connection that fails for a
  moment instead of failing the branch.
- Liquibase branch migrations fail fast on a changelog that cannot apply.

## 3.235.0 - 2026-11-18


### Security

- Preview environments no longer write the values of credential headers, such
  as `Authorization`, `Cookie` and API key headers, to the operator's logs when
  they receive an HTTP request. With `operator.hideHeadersAndProperties` set to
  `true`, these log lines are left out entirely.


### Infrastructure

- Added SSO setup to the Helm chart: an optional Ingress exposes the operator
  API to OIDC logins at a public URL


### Changed

- Connect failures log the target, CLI version, session mode and multi-cluster
  choice, and client-side refusals log at info.


### Fixed

- A filtered PostgreSQL table whose last row ends in an empty value no longer
  fails the branch with "missing data for column", and trailing spaces in the
  last value are kept.
- Documented that `mssqlBranching` accepts the SQL Server license terms.
- Filtered PostgreSQL copies of tables with generated columns no longer fail.
- Fixed RabbitMQ splitting needlessly requeueing messages held for a missing
  session queue.
- Outgoing connections to cloud metadata and identity endpoints, such as the
  instance metadata service at `169.254.169.254`, and to other link-local
  addresses now always leave from the same pod when targeting a workload with
  multiple pods. Node instance role credentials obtained through AWS IMDSv2 now
  work in such sessions.
- PostgreSQL branches from sources on 14.25, 15.20, 16.16, 17.12, 18.7 or later
  now come up on branch images from before those releases.

## 3.234.0 - 2026-11-17


### Added

- Preview environments can now run without a target to provision branch
  databases alone: the session registers on its branches and keeps them alive
  for its TTL, running no pod. A branch pod takes its connection values from
  literals, Kubernetes Secrets, or ConfigMaps named directly, since there is no
  target pod to read them from or to borrow a cloud identity from; S3 and
  turbopuffer branches, which run no pod, keep their secret manager sources
  too, and Spanner branches still need a target.


### Changed

- A `MirrordSplitConfig` with BullMQ queues now needs `{{RANDOM}}` in its
  `tmpNameTemplate`, as it already does for RabbitMQ, SQS and Kafka queues, so
  that two splits of the same queue never get the same temporary queue names. A
  config whose template lacks it is rejected. Before you upgrade, end the
  sessions on such a config and let its split end: the upgraded operator can't
  resume a split that runs on such a template, and leaves the Redis keys of its
  main queue behind.
- To keep the messages left in a GCP Pub/Sub split's temporary subscription
  when the split ends, the operator needs `pubsub.subscriptions.get` and
  `pubsub.subscriptions.consume` on the temporary subscriptions it creates.
  Without them, it deletes the subscription together with those messages, as
  before.


### Fixed

- A Temporal task that matches a session's filter just as the session ends now
  goes to the deployed worker. Before, it waited in a virtual task queue that
  no worker polled, until Temporal timed it out.
- A Temporal worker now receives a task right away even when another worker on
  the same virtual task queue closed its poll earlier, for example because its
  pod restarted. Before, the task could wait up to 20 seconds.
- Deleting a `MirrordSQSSession` or `MirrordRMQSession` that an older operator
  left behind now ends its queue split and restores the target. Before, the
  split kept running, with the target patched and its temporary queues on the
  broker, and the deleted session could stay in `Terminating`. This affects
  clusters where the operator was upgraded while an SQS or RabbitMQ split
  session was running.
- Ending an Azure Service Bus split in the queue model no longer deletes the
  scheduled messages in the temporary queue that the deployed workload reads.
  The split now waits until they are due and the workload has read them, so
  with `drainTimeout` unset, a message scheduled far ahead keeps the target
  patched until it is due. Set `drainTimeout` to limit the wait.
- In a multi-cluster session, the other workload clusters no longer delete the
  per-session Azure Service Bus queue or BullMQ queue that the Default cluster
  created for the session. Before, a session that ended or failed on another
  workload cluster deleted that queue while the Default cluster still routed
  messages into it.
- Queue splitting now deletes the temporary queues, topics, subscriptions,
  streams and other broker resources it creates when a session or split ends,
  also when a session fails to start, after an operator restart, and when the
  target's namespace is deleted. A BullMQ main queue or GCP Pub/Sub main
  subscription that still holds messages the workload hasn't read when the
  split ends is kept instead of deleted with those messages, and is deleted
  once it is empty. Kafka fallback topics and temporary consumer groups that
  pods not moved back to the original topics within 10 minutes may still read
  are deleted once those pods are gone. If the `MirrordPropertyList` or
  `MirrordKafkaClientConfig` of such a queue, subscription or topic is gone by
  then, for example with the target's namespace, the operator can't reach it
  any more, and it must be deleted by hand.
- Redis Pub/Sub queue splitting of a sharded channel (`appConfig.shardChannel`)
  now forwards messages. Before, the operator never finished subscribing to the
  channel, so neither the deployed workload nor the sessions received any of
  its messages.
- Restart the operator when its session controllers stall.
- The operator no longer deletes a GCP Pub/Sub split's temporary subscription,
  together with the messages the deployed workload hasn't read, when getting an
  access token takes longer than 2 seconds. It now gets the token before it
  checks the subscription for messages. It also keeps the subscription when
  that check fails for a reason other than missing permissions, and deletes it
  once it is empty.
- When a Redis Pub/Sub split ends, the operator now closes its subscriber
  connections to Redis. Before, it kept one open per channel until the operator
  restarted.
- When a Temporal split fails to start, for example because patching the target
  fails, the operator now stops polling the real task queue. Before, it kept
  taking tasks from that queue into a buffer that no worker read, so they
  waited until Temporal timed them out, and each retry of the session started
  another poller.
- While an ending Azure Service Bus split waits for the deployed workload to
  read the messages left for it, the operator no longer sends those messages to
  the dead-letter queue. Each check for messages counted as a delivery, so with
  the default `MaxDeliveryCount` of 10, Service Bus dead-lettered a message
  that the workload hadn't read within about 50 seconds, and in the queue model
  the operator then deleted it with the temporary queue.
- With session key header injection on, the deployed Temporal worker no longer
  receives activity tasks that carry a session's `mirrord-key` header. Before,
  a task that matched a session but went to the deployed worker, because the
  session ended or its buffer was full, carried that header.

## 3.233.0 - 2026-11-16


### Added

- The license server serves an OpenAPI description of its report, adoption and
  deployment endpoints at `/api/v1/openapi.json`.
- The operator now logs a panic as an error event, so it appears in JSON and
  OTLP logs and not only as plain text on stderr.


### Changed

- A Kafka queue split using the librdkafka client gives up on a message it
  cannot deliver after about fifteen minutes (ten minutes of retries after
  librdkafka's default five-minute `message.timeout.ms`), then ends and hands
  the target back its own topics.


### Fixed

- A CronJob preview that fails because its CronJob name is already taken no
  longer suspends the CronJob that holds the name.
- A Kafka queue split no longer fails every session on it when one session
  leaves while the brokers are unreachable.
- A `mirrord exec` session or preview environment whose queue split cannot be
  resumed after an operator restart, including when its Kafka branch fails to
  rejoin, now ends with the split's error.
- A `mirrord exec` session, preview environment, or copy target whose queue
  split fails now hears of it even when the Kubernetes API is briefly
  unreachable or the operator restarts first.
- A copy target whose queue split fails while it runs, or whose split ends
  because its `MirrordSplitConfig` is deleted, now ends every session running
  on it with the reason and removes the copy pod, so the workload goes back to
  normal; a session that connects while the copy pod is going away is refused.
- A failed CronJob preview now also stops the jobs it had started and that have
  not finished, instead of letting them run on.
- A preview environment now fails, and a `mirrord exec` session ends with a
  reason, when its split ends because its `MirrordSplitConfig` is deleted.
- A preview whose queue split fails is now marked failed instead of staying
  ready
- A session that fails to join a queue split no longer leaves message filters
  behind, so the deployed consumer keeps getting the messages they matched and
  the split's other sessions keep running.
- Failed branch messages keep the database container's last output when it
  exits with code 3.
- Fixed Azure Service Bus queue splitting moving messages to the dead-letter
  queue of a split queue or subscription when the operator's connection to
  Service Bus kept dropping: the operator now retries a failed forward before
  it gives the message back to Service Bus.
- Fixed an Azure Service Bus queue split stopping, and failing its sessions,
  when the operator's connection to Service Bus dropped while it forwarded a
  message.
- Kafka splits no longer fail when the brokers become unreachable for a while
- MSSQL branches wait up to three minutes for their SQL Server to start and
  name its log on failure.
- Operator-hosted serverless sessions (`operator.sessionsManager: true`) now
  require the Enterprise plan; with a Team or Free license the Operator refuses
  them as not licensed and `mirrord operator status` hides the feature.
  MetalBear Cloud serverless sessions are unaffected.

## 3.232.0 - 2026-11-14


### Security

- Multi-cluster child session connects count only for callers allowed to create
  cluster sessions.


### Infrastructure

- The `mirrord-operator-envoy-remote` role gains `patch` on
  `mirrordclustersessions`, so the Primary can write a consumer cluster's split
  details on the Default cluster's child session.
- The share-ingress cluster role gets get, list and watch on
  `mirrordclustersessions` cluster-wide to route share links, so share-ingress
  can read each session's owner. The mirrord user roles get the `get` verb on
  `sessions` in the `operator.metalbear.co` API group, which `mirrord exec
  --share` uses to read its link.


### Added

- Added share links for local sessions: with share-ingress set up, `mirrord
  exec --share` prints an HTTPS link that reaches the developer's local version
  of the target through the target's Service of the same name.
- Kafka `jq_filter` now works with the Java client sidecar.
- Multi-cluster queue splitting can be pinned to one cluster with
  `MirrordSplitConfig.spec.consumerCluster`: only that cluster splits the
  queues and patches its workload, and the local application still gets the
  split queue names through the Default cluster.
- Queue splitting reads config files mounted from Secret volumes too; a
  `secret` source needs `valueSelector` or `valuePattern`.
- The operator reports the size of its Kubernetes caches, in
  `mirrord_operator_cache_size_bytes` and `mirrord_operator_cache_objects`, and
  the bytes of mirrord-protocol messages queued for each user's sessions, in
  `mirrord_operator_buffered_messages_bytes`.


### Changed

- A split session's version of a config file from a `podFile` source is kept in
  a Secret owned by the session instead of the session's status.
- Default branch images moved to supported versions: MySQL 8.4, ClickHouse
  26.8, DynamoDB local 3.3.2, Spanner emulator 1.5.59, Flyway 13, Kafka 4.4.0.
  Before upgrading, an install whose `dbPod.image.registry` or
  `initImage.registry` points at a mirror needs the new tags mirrored, or
  `version` pinned on every branch; otherwise branches with no `version`, and
  pods rebuilt after node loss, fail with `ImagePullBackOff`. A
  `migrationImages.flyway.registry` mirror always needs the `13` tag, whatever
  the branches pin, or Flyway `path` migrations without their own `image` fail
  the same way. A MySQL registry pointed at `mysql/mysql-server` has no `8.4`
  tag; point it at `mysql` or pin `version: "8.0"`. A source on the old default
  (MySQL 8.0, ClickHouse 24.8) whose branches set no `version` now gets a newer
  branch, and mirrord warns about the version mismatch on every session of such
  a branch; pin `version` to keep the branch matching the source. MySQL 8.4
  removed options that MySQL 8.0 took, among them
  `--default-authentication-plugin` (which the chart example and the 3.197.0
  release notes once suggested for `dbServerArgs`), `--skip-host-cache`,
  `--expire-logs-days` and `--binlog-transaction-dependency-tracking`; an 8.4
  branch exits on any of them, so drop from `dbServerArgs` what 8.4 removed, or
  pin `version: "8.0"` on the branches. The 8.4 replacement for
  `--default-authentication-plugin=mysql_native_password` is the pair
  `--loose-mysql-native-password=ON` and
  `--authentication-policy=*:mysql_native_password`: 8.4 refuses the policy
  unless the plugin is loaded, and MySQL 8.0 and 9 exit on the policy, so set
  the pair only where every branch runs 8.4.
- Java client Kafka forwarding for plain consumers keeps each record's source
  timestamp, matching Kafka Streams and the librdkafka client. A broker with
  `log.message.timestamp.before.max.ms` set rejects an old backlog, which stops
  the forwarder.
- The `mssql-tools` image no longer ships Microsoft's `sqlcmd` and `bcp`, whose
  license forbids publishing them. MSSQL branches export table data with the
  `bcp` in the branch's own SQL Server image, in a new `mssql-branch-dump-data`
  init container, so a custom branch image needs `bcp` to copy table data. The
  operator pulls `ghcr.io/metalbear-co/mssql-tools:<operator version>` instead
  of `:latest`.
- `consumerCluster` refuses `secret` volume and `podFile` sources off the
  Default cluster. The primary operator does the refusing, so upgrade it before
  the other clusters: an older primary lets such a split start, and the local
  application then reads the original queue names.


### Fixed

- A Kafka `jq_filter` on the Java client that calls a function its jq 1.6
  engine lacks now fails the session at start with the function named, instead
  of matching nothing.
- Agent pods left behind by a lost create call are removed after the startup
  timeout.
- Agent startup timeouts now say why the scheduler rejected the agent pod.
- DNS lookups, file opens and new outgoing connections made while a session has
  no live mirrord-agent, for example while a target pod is being replaced, now
  wait for the next agent instead of failing right away.
- Fixed the Java client sidecar crashing on headers without a value.
- Kafka mirror mode now works with the Java client sidecar.
- MySQL branches load the `mysql_native_password` plugin through the settings
  file every sourced branch starts with (`loose-mysql-native-password=ON`,
  which MySQL 8.0 and 9 ignore), so a declared user that authenticates with
  that plugin on the source (the default on RDS MySQL 8.0) can log in to a
  MySQL 8.4 branch instead of failing it (`roles: full`) or being left without
  a login (`roles: empty`). Other copied accounts stay locked as before. A
  `dbServerArgs` entry such as `--mysql-native-password=OFF` still wins over
  the file. The file reaches the server on images that read
  `/etc/mysql/conf.d`, as the official `mysql` image does; a branch on an image
  that does not (Percona's, Oracle's `community-server`) needs
  `--loose-mysql-native-password=ON` in `dbServerArgs`.
- jq message filters no longer time out while waiting for a thread

## 3.231.0 - 2026-11-11


### Infrastructure

- The `PreviewSession` CRD's `spec.sync` replaces `runCommand`, `workingDir`,
  `install` and `restartOnChange` with `run` (`command`, `workingDir`,
  `restart`) and `prepare` (`command`, `workingDir`, `triggeredBy`, `persist`),
  and `status.sync.install` is now `status.sync.prepare`. A session that an
  earlier `mirrord preview sync` started loses its run command, and runs its
  image's own command once the operator restarts, so upgrade the CLI with the
  operator and run `mirrord preview sync` again.


### Added

- A preview with code sync but without `sync.run` in `mirrord-up.yaml` runs its
  image's own command on the synced files, with the container's own probes, for
  example nginx serving a site that is built locally.
- `POST /splitconfigdbbranches` applies a copy mode the session requests to
  each requested `dbBranches` entry, replacing only its `copy.mode`, and
  refuses one missing from the entry's `copy.allowedModes`. Advertised as
  `DbBranchesSplitConfigCopyMode`.


### Changed

- A Kafka queue entry whose topics come from one environment variable value,
  such as a JSON array read with `valueSelector: ".[]"` or a list split with
  several `valuePattern`s, now fails instead of splitting only the first topic.
  Each topic needs its own environment variable, or a JSON object of topics.
- A `scaleTriggerOverrides` entry that uses `{{<id>.queue}}` of a Kafka queue
  entry with several topics is now skipped with a warning, since each of the
  entry's topics gets its own fallback.
- A queue split of two Kafka queue entries that resolve to the same topic,
  including two topic entries of one `MirrordKafkaTopicsConsumer`, now fails
  instead of feeding both entries from one fallback topic, which broke after an
  operator restart.
- The operator's hourly telemetry heartbeat now includes its memory and CPU
  usage and the number of sessions, agents, copy targets, split sessions, split
  configs, database branches, and preview sessions it is handling. It contains
  only these numbers, no names, and on Enterprise licenses
  `operator.disableTelemetries` turns it off as before.


### Fixed

- A Kafka queue entry in a `MirrordSplitConfig` now splits every topic its
  references resolve to, not only the first one.
- A Kafka queue entry whose group or application id references resolve to
  different values now fails to split instead of splitting under the first one.
- A queue split whose `MirrordSplitConfig` or target changed its queues,
  topics, subscriptions or consumer groups while the operator was down is now
  rebuilt when the operator restarts, ending its sessions so their clients
  start over, instead of resuming with the old ones. A session asking for a
  queue added meanwhile rebuilds the split instead of failing. This covers
  splits started by this operator version or later.
- A queue splitting session that fails because its target or split config
  disappeared, or because the split's queues changed, now has its own temporary
  queues, topics and subscriptions deleted. Before, they could stay on the
  broker for good, for example when the target's namespace was deleted while
  the session ran.
- An operator configured with a cloud API key and no license key now syncs the
  organization's active users from MetalBear, as an operator with a license key
  does. Seat limits now count every user in the organization rather than only
  those the operator pod had seen since it started, users who stopped using
  mirrord free their seats again, and `mirrord operator status` reports the
  organization's active user counts.
- Fixed Azure Service Bus preview recovery after an operator restart when
  multiple topics use the same subscription name.
- Fixed preview queue splits ending when the operator restarts.
- Kafka branching now sets a topic's start offset for every group or
  application id its queue entry's references resolve to, instead of only the
  first, and fails for an entry with several topics and several ids instead of
  reading them all under the first id.
- Reject single-cluster sessions on a management-only multi-cluster Primary
  with a clear error.

## 3.230.0 - 2026-11-04


### Infrastructure

- The `PreviewSession` CRD gains `status.sharePort`; apply the updated CRDs
  with this release for share links to use it.


### Added

- Branch config `dbPod.tolerations`, `nodeSelector` and `affinity` for branch
  pods and Jobs
- Kafka branching supports Job and CronJob targets, swapping the copy's
  bootstrap servers for the branch broker.
- `MirrordSplitConfig` queues accept `keyJqFilter` and `enforceFilter`.


### Changed

- A `MirrordSplitConfig` naming a Job or CronJob now matches; queue splits on
  such a target fail with a clear error instead of being silently dropped, and
  `podFile` refs report that they need a running pod.
- Multi-cluster sessions and cross-cluster `mirrord subscribe` streams now
  require an Enterprise license. A Teams operator with linked clusters
  configured keeps serving ordinary single-cluster sessions and its own event
  stream, refuses an explicit request for multi-cluster orchestration, and no
  longer advertises the multi-cluster features. Copy targets on such an
  operator are refused as unlicensed, as is a reconnect to a multi-cluster
  session once the license no longer covers it, and `mirrord subscribe` now
  needs a valid license like every other operator route.
- The operator's Kafka clients no longer send client metrics to brokers that
  subscribe to them (KIP-714) unless `enable.metrics.push` is set to `true` in
  the `MirrordKafkaClientConfig`. This also lowers operator memory use per
  Kafka split.
- The share-ingress chart's default `server.logLevel` shows share-ingress's own
  logs. Set it to include `share_ingress=debug` to also log the upstream each
  share link request is forwarded to.


### Fixed

- A share link whose target can't be reached fails with a 502 after five
  seconds instead of hanging until the load balancer in front of share-ingress
  times out.
- Cleanup of a temporary broker resource no longer retries every few seconds
  forever when it cannot succeed (for example when the property list holding
  the broker credentials was deleted together with its namespace). After an
  hour in deletion the record reports `Ready: False` with reason `Orphaned` and
  is retried hourly, so the leak is visible instead of buried in log noise.
- Ending a queue split now waits for the target to finish restarting instead of
  force-deleting its patched pods.
- Kafka split sessions wait for the forwarder's partition assignment before
  reporting ready.
- MySQL and MariaDB branch copies no longer fail when another service drops a
  table mid-dump: the dump runs as a single transaction instead of locking
  tables, reruns on a vanished table, and `excludeTables` leaves transient
  tables, and the views reading them, out entirely. Dump args that lock tables
  (`--lock-all-tables`, `-x`, `--lock-tables`) keep locking, without the single
  transaction.
- Outgoing connections to Unix sockets and localhost now always reach the same
  pod when targeting a workload with multiple pods.
- Queue split message filters written as `.*<text>.*` use less operator memory
  per session.
- Queue splitting across many workloads no longer makes operator memory and
  Kubernetes API traffic spike when many sessions start or end together.
- Queue splitting uses less operator memory and fewer Kubernetes API requests
  when a namespace holds many `MirrordSplitConfig`s.
- RabbitMQ queue splitting now declares typed queue arguments such as
  `x-single-active-consumer` (boolean) and `x-message-ttl`/`x-max-length`
  (integer) with the type RabbitMQ requires, instead of as strings that
  RabbitMQ rejects. Temporary quorum queues are now deleted at teardown instead
  of being left on the broker.
- S3 branches no longer fail with "the operator restarted while the branch
  bucket was being prepared": a branch whose bucket clone was lost, to an
  operator restart or to a dropped API reply, is cloned again instead.
- Share links reach previews whose target's Service exposes the stolen
  container port under another port (such as `80` for a container's `8080`).
  This needs both the operator and the share-ingress chart at this version.

## 3.229.0 - 2026-11-01


### Infrastructure

- For preview code sync, when `operator.previewEnv` is on:

  - The `mirrord-operator-user` and `mirrord-operator-ci` ClusterRoles, and the
  namespaced `mirrord-operator-user` Roles, gain `get` and `list` on
  `previews/sync` in API group `operator.metalbear.co`, the websocket that
  `mirrord preview sync` pushes code through.
  - The operator gains `create` and `get` on `persistentvolumeclaims`, `get` on
  `storageclasses` in API group `storage.k8s.io` and `patch` on `secrets`. It
  patches only the sidecar TLS Secret that a deleted preview of the same name
  left behind.
  - The operator container and the operator Service expose port 4980, which the
  sync sidecars dial, also outside a multi-cluster setup, and the operator
  creates the CA Secret of the gateway on that port.
  - The `PreviewSession` CRD gains `spec.sync` and `status.sync`, and
  `spec.image` may be empty for a session with `spec.sync`.


### Added

- Preview sessions can sync local code: `mirrord preview sync` pushes a
  service's `sync` directories into its preview pod through the operator, where
  a sidecar writes them to a code volume that the app container mounts, and a
  supervisor runs the app and its install command. A sync session without an
  image of its own, which `mirrord preview sync` creates for a service without
  `--image`, runs the target's own image. The `operator.preview.codeSync` chart
  values set where that code lives (a claim of each session, 2Gi by default, or
  an `emptyDir`), the most bytes that one push may write, the fsGroup of the
  code volume and the resources of the sidecar. Code sync needs Kubernetes 1.29
  or newer, on the API server and on the nodes.


### Fixed

- A queue split whose forwarder stops now fails its sessions and restores the
  target, instead of staying active with nothing forwarding messages.
- Fixed a bypass of workload-scoped mirrord policies, including Deployment
  policies, when targeting Services or using label selectors.
- Fixed workload selector expressions being ignored during pod selection,
  watches, pod replacement, and queue-splitting readiness checks.
- Target lookups now reject serverless targets, including ones that name a
  replica.

## 3.228.1 - 2026-10-29


### Fixed

- A preview session's `Ready` condition now names what keeps its pod from
  starting (for example an image pull back-off) and carries the failure message
  once the session fails, instead of staying on "waiting for the preview pod to
  become ready".
- The operator no longer uses gigabytes of memory when a namespace holds
  hundreds of `MirrordSplitConfig`s: checking the configs for conflicts and
  tearing down their sessions on deletion read from the operator's cache
  instead of listing every config or split session once per config.

## 3.228.0 - 2026-10-29


### Added

- Added support for configuring the agent's HTTP/2 header size limit with
  `agent.extraConfig.http2_max_header_list_size` in bytes.


### Fixed

- SQS and S3 requests retry a dropped connection for longer, so a brief
  endpoint hiccup no longer fails a queue split session at startup.

## 3.227.0 - 2026-10-28


### Security

- Updated the bundled Cloud SQL Auth Proxy used for Cloud SQL database
  branching to 2.26.3, which fixes known vulnerabilities in its Go runtime and
  dependencies. No known impact or exploitation in mirrord.


### Infrastructure

- Added cluster-scoped `create` permission for `featuregatehits` in API group
  `operator.metalbear.co` to the
  `mirrord-operator-user`, `mirrord-operator-ci`, and
  `mirrord-operator-user-basic` ClusterRoles.
  Custom RBAC must include this permission to allow CLI paid-feature refusal
  reports.


### Added

- Added reporting for paid-feature refusals on the free plan, including
  refusals detected locally by the CLI,
  and telemetry when a Teams license falls back to the free plan.


### Changed

- The operator no longer sends `operator.clusterName` to MetalBear when
  telemetry is anonymized or data sharing is off. It is still sent to a
  self-hosted license server.


### Fixed

- The Java Kafka sidecar no longer runs out of memory when it authenticates to
  MSK with IAM. Kafka clients share AWS credentials providers instead of
  leaking one per client, and the sidecar exits on `OutOfMemoryError` so that
  Kubernetes restarts it.

## 3.226.0 - 2026-10-27


### Security

- Updated dependencies to fix the security advisories reported against them.


### Added

- Redis branches with `cluster: true` run as a one node Redis Cluster owning
  every hash slot, so Redis Cluster clients can use them; `copy.mode: all`
  copies from a standalone or a Redis Cluster source.
- The operator chart accepts `operator.kafkaSplittingSidecar.extraEnv` to set
  additional environment variables on the Java Kafka splitting sidecar.


### Changed

- The cloud API key now takes precedence for licensing, with fallback to other
  configured license credentials.


### Fixed

- Fixed `roles: full` branches replacing an app user that comes from a Secret
  with `root`.
- The operator now reloads its license file when it changes, without a restart.

## 3.225.0 - 2026-10-24


### Added

- Added `dbPod.copyDeadlineSecs` to the branch config: the longest a branch
  copy Job may run before it is stopped and the branch fails (default one
  hour).
- Preview sessions that mark their queue splits as defaults
  (`autoQueueSplitting`, sent by `mirrord preview up`) skip the brokers whose
  splitting is off instead of failing, as `mirrord up` sessions do.


### Fixed

- A database branch whose copy step runs longer than its `ttl_secs` is no
  longer deleted while the copy is still running: the running copy keeps the
  branch alive, the same way an active session keeps a ready branch alive. A
  copy that runs past its deadline, one hour by default, is stopped and fails
  the branch, so a hung copy no longer leaves its branch behind.
- A queue splitting session no longer stays in `ResourcesReady` after it is
  ready when the write of its `Ready` status gets no answer from the Kubernetes
  API. Each status write now gives up after 15 seconds and is retried, and
  failed writes are logged at warn level.
- A queue splitting session that joins a split started before one of the
  `MirrordSplitConfig`'s queues was visible to the operator no longer fails
  with "queue not found in resolved params": the split is rebuilt with every
  queue of the config, and the sessions already on it reconnect.
- DynamoDB branches on clusters with a default storage class no longer fail to
  start. The branch pod hands its data volume to the database user with
  `fsGroup`, so the database can open its files on a provisioned volume.
- MSSQL branches on clusters with a default storage class no longer fail to
  start. The branch pod hands its data volume to the database user with
  `fsGroup`, so SQL Server can copy its system files onto a provisioned volume
  instead of exiting on "Access is denied".
- Starting a mirrord session no longer fails with a 500 "already exists" error
  when the operator is slow to see the session it just created: a resent start
  request now waits for the session the first attempt created instead of
  failing on its name.
- The `Drained` condition a split teardown records on a `MirrordSplitConfig` no
  longer disappears: the operator rewrote the condition list from an outdated
  copy when it rechecked the config, and could drop a `Drained` written moments
  earlier.
- Waking idle previews tolerates image pull failures until `wake_timeout_secs`.
- `tmpNameTemplate` in a `MirrordSplitConfig` names the temporary queues and
  topics for RabbitMQ, SQS, and Kafka too, and for Kafka takes precedence over
  `kafkaSplittingTopicFormat`. It supports `{{RANDOM}}`, `{{FALLBACK}}`
  (`-main-` for the queue the patched workload reads, `-` for a session's) and
  `{{ORIGINAL}}`; SQS FIFO queues keep `.fifo` at the end. With
  `mirrord.temporary_group_id`, Kafka sessions' consumer groups follow the
  template too, with `{{RANDOM}}` derived from the session id; sessions running
  during the upgrade switch to their templated group and start from its reset
  offset. A config with RabbitMQ, SQS, or Kafka queues is no longer accepted
  when its template is missing `{{RANDOM}}`, uses another placeholder
  (including Kafka's `{{ORIGINAL_TOPIC}}`), contains characters the broker does
  not allow in names, or is too long for the broker's name limit. Permissions
  or ACLs scoped to the `mirrord-` prefix must also cover the names the
  template produces.

## 3.224.0 - 2026-10-22


### Security

- Update `webpki-roots`, `webpki-root-certs` and `rustls-webpki` to stop
  trusting the compromised eMudhra intermediate certificate authorities.


### Added

- DB branches read connection values from AWS SSM Parameter Store.
- Teams operators allow `mirrord ci` without a CI API key while retaining
  licensed Teams features. Free and Teams single-cluster CI attach to at most
  one ready target pod per connection.
- The operator dashboard shows a prompt to paste into an AI coding agent, which
  then installs mirrord and sets it up.


### Changed

- Advertise features that the Helm values switch off, so the CLI can tell users
  to enable the value instead of upgrading the operator.
- PostgreSQL branch errors explain unreachable sources and unverifiable
  `sslmode`.
- The dashboard login and sign-up pages have their own browser tab titles. The
  default page title is "mirrord for Teams Dashboard | MetalBear".


### Fixed

- Added `containerNames` to `MirrordSplitConfig` app-config references to avoid
  Kustomize `images:` build failures. The legacy `containers` field remains
  supported; use only one spelling per reference. Upgrade both the operator and
  CRD before adopting `containerNames`, and restore `containers` before rolling
  back to an older operator.
- Fixed SQS queue splitting filters not matching SNS `Number` message
  attributes that carry a custom data type label, such as
  `Number.java.lang.Integer`.
- The operator status reports the header filter each preview environment was
  started with, so the browser extension joins a preview that filters on a
  custom header with that header instead of `baggage`.

## 3.223.0 - 2026-10-19


### Infrastructure

- Opt-in `dbBranchNamespaces` grants `get`/`list`/`create`/`patch`/`delete` on
  namespaces for cluster-wide installations, `list`/`patch`/`delete` on
  ConfigMaps, and `get`/`create`/`patch` on ServiceAccounts


### Added

- Run DB branches in a dedicated namespace per session key, with a configurable
  `operator.dbBranchNamespacePattern` (default `mirrord-{{key}}`); existing
  branches retain their namespace when the pattern changes

## 3.222.0 - 2026-10-18


### Infrastructure

- A `BranchDatabase` spec can no longer change after the branch is created,
  except for `migrations`.
- With `operator.kafkaBranching`, the chart adds the
  `MirrordClusterKafkaBranch` CRD and lets the operator manage Services in its
  own namespace.
- With `operator.sessionsManager` enabled, the `mirrord-operator-user`,
  `mirrord-operator-ci` and `mirrord-operator-user-basic` ClusterRoles are
  granted `proxy` on `serverlessclientassignments` and `get` on
  `serverlessdataplanes` (`operator.metalbear.co`), the resources a developer's
  mirrord uses on the operator-hosted sessions-manager, and a new
  `mirrord-operator-sessions-manager-agent` ClusterRole is created for the
  workload companion's agent with `proxy` on `serverlessagentassignments` and
  `get` on `serverlessdataplanes`. Setting `operator.sessionsManagerUserRbac`
  to `false` leaves the client rules out of the mirrord user ClusterRoles, for
  granting scoped client access through your own roles.


### Added

- Added Kafka branching, which runs a session's Kafka queues against an
  isolated broker shared by its key and wakes idle preview environments.
- DB branching selects one field from JSON AWS/GCP secrets.
- mirrord policies can block database branching, for all branches or by engine
  and source name, and restrict branch copy modes.


### Changed

- Dashboard: the topology "Data store" category is now called "Database".
- Dashboard: the topology map opens with Entry point and Preview env categories
  hidden; the legend chips turn them back on.
- Dashboard: the topology map routes edges between namespaces for up to six
  open namespaces instead of three, so cross-namespace connections stay
  orthogonal on mid-sized clusters.
- Dashboard: the topology toolbar wraps instead of cutting off legend chips,
  namespace, highlight and preview env key filters live under an Advanced
  filters toggle, and an empty time range says so instead of claiming topology
  is off.


### Fixed

- An idle preview environment whose target has no queue to split, and no
  incoming ports, fails with a missing wake source instead of sleeping until
  its TTL.
- Dashboard: topology namespace labels no longer spill past their lane when the
  map is zoomed out.
- Preview environments and copy targets set split queue env vars in every
  container the `MirrordSplitConfig` names, not just the target.

## 3.221.0 - 2026-10-14


### Added

- A `MirrordSplitConfig` can point KEDA triggers that measure a queue through a
  query at the split's temporary queue with `scaleTriggerOverrides`.


### Changed

- Temporal task queues always split in `steal` mode, ignoring `mirror`
  requests.


### Fixed

- Preview sessions that lose their target pods now report the no-live-agent
  timeout and how to raise it, instead of "agent disconnected unexpectedly".
- Replacing a preview with a new image keeps its share host and link.
- Sessions no longer time out while a replacement target pod's agent is still
  starting.

## 3.220.0 - 2026-10-13


### Infrastructure

- The operator role gains `create` and `delete` on Services for the per-branch
  Service, and `patch` on PersistentVolumeClaims to mark a completed first
  load.
- `mirrord-operator-envoy-remote` can watch `events` so the primary relays
  member clusters' events.
- `mirrord-operator-user-basic` no longer grants `create` on
  `previewsecretmounts` and `splitconfigdbbranches`; the `roleNamespaces` Roles
  do.


### Added

- A `MirrordSplitConfig` can select workloads by label with `targetSelector`,
  and every config that applies to a workload is merged.
- MySQL and MariaDB branches can recreate source accounts with their grants and
  definers via the `dbPod.roles: full` chart setting.
- Supporting Free-tier operators allow `mirrord ci` without a CI API key, using
  automatic ordinary client credentials and the same single-pod-per-connection
  limits, feature restrictions, and compatible concurrent-session behavior as
  Free `mirrord exec`.
- `mirrord subscribe` on a multi-cluster primary streams every linked cluster's
  events.


### Fixed

- Database branch pods deleted or evicted are replaced on their existing
  volumes, behind a Service that keeps sessions connected.
- MySQL 5.7 branches leave out stored routines the source user cannot read and
  warn about them, instead of failing.
- Preview `secret_mounts` Secrets are created only for an existing
  `PreviewSession`, and never replace a Secret holding other contents.
- Return Kubernetes type and object metadata from the database branch
  credentials API while retaining the response fields used by older clients.
- Users bound to `mirrord-operator-user` by a `RoleBinding` can use literal DB
  branch connection values.

## 3.219.0 - 2026-10-11


### Infrastructure

- Added `identities` to `agentAsClient` section in the `MirrordTlsStealConfig`
  and `MirrordClusterTlsStealConfig`, letting the agent present a different
  client certificate to the target depending on the identity of the original
  client.
- Branch database CRDs gain `status.sessionInfo.*.instanceId`; apply the
  updated CRDs with this release.
- Keep webhook list and delete for older operator images.
- The chart installs the `mirrord-operator-pod-mutator`
  MutatingWebhookConfiguration and grants `get` and `patch` on that one name.
  `list` and `delete` stay so an older operator image can finish startup
  cleanup.
- The license server chart now applies `database.port`, and sets a Postgres SSL
  mode the server accepts: `require` when `database.tls` or
  `database.auth.awsIam` is set, instead of a misspelled `verify-full` that was
  ignored and fell back to `prefer`. New `database.sslMode` and
  `database.sslRootCert` values enable certificate verification, e.g.
  `verify-full` with the RDS CA bundle.


### Added

- Database branch entries on a MirrordSplitConfig resolve `db_branches: "*"` /
  ids and are shared per session key.


### Changed

- Migration and copy Job pods inherit `dbPod.labels` and `dbPod.annotations`.
- Operator registers mutating webhooks only for queue splitting.


### Fixed

- A database branch whose expiry passes while a session still uses it gets its
  TTL extended, instead of the operator re-checking it continuously.
- Database branches expire by their TTL after an operator restart instead of
  being kept alive by the sessions that ended with it.
- Database branches whose pod or migration Job pod the cluster rejects expire
  by their TTL, releasing their PersistentVolumeClaims instead of keeping them
  indefinitely.
- In multi-cluster setups, branch statuses on the primary cluster drop ended
  sessions and cleared errors, so `mirrord db-branches status` stays current.
- MySQL and MariaDB `dump_args` can leave out objects a copy mode includes,
  such as stored routines with `--skip-routines`.
- MySQL and MariaDB branches leave out stored routines the source user cannot
  read and warn about them, instead of failing.
- MySQL branches load in every copy mode from sources with GTIDs enabled.
- Queue splitting reports why target pods aren't ready while a session waits on
  them, and fails the session at once if they can't start.
- When no pod of a session's target is ready, the session error names the pods
  and why, instead of only saying the target could not be processed.

## 3.218.0 - 2026-10-07


### Infrastructure

- The MirrordSplitConfig CRD schema accepts `dbBranches`, and the CRD plus the
  operator's `mirrordsplitconfigs` permissions are installed when only database
  branching is enabled.
- The `PreviewSession` CRD accepts `spec.specResources`: a pod template,
  ConfigMaps, and Secret key references.


### Added

- Added `dbBranches` to `MirrordSplitConfig` for declaring database branches
  per workload
- Previews can be built from manifest files with `mirrord preview start
  --resource`.


### Fixed

- Clients reconnect as soon as a split's queues change.
- PostgreSQL branches keep the PGDATA a custom image sets.
- Queue splitting now restores the target's pods before deleting the shared
  temporary queue they read from, so ending a session no longer crashes pods
  that treat a missing queue as fatal. A GCP Pub/Sub main output subscription
  that still holds messages at that point is kept, and named in the `Drained`
  condition, instead of being deleted with them. Failed or crash-looping
  patched pods are replaced right away instead of after a timeout.
- The "Read the docs" link on the empty Topology tab opens the Topology docs
  page.

## 3.217.0 - 2026-10-06


### Infrastructure

- The `PreviewSession` CRD gains an optional
  `spec.dbBranching.connectionSources` field, the session's own env var mapping
  for a reused db branch whose spec was written by a different config.
- The rules in the `mirrord-operator` ClusterRole are in a different order, and
  some rules are split in two. They give the same permissions as before.
- With `namespaced: true`, the `mirrord-operator` ClusterRole keeps only the
  rules for cluster-scoped resources. The chart adds a
  `mirrord-operator-namespaced` Role and RoleBinding with the rules for
  namespaced resources in each namespace of `allowedNamespaces` and in the
  operator namespace. With the default `namespaced: false`, the permissions do
  not change.


### Added

- New `namespaced` and `allowedNamespaces` chart values limit the operator to
  some namespaces. The operator refuses sessions in other namespaces.
- Share-ingress chart option `shareIngress.notFound.redirect` (default `true`).
  Set it to `false` to serve a plain "Preview not found" 404 page with no
  redirect, refresh, or JavaScript for share hosts without a live preview;
  `shareIngress.appDomain` is then optional.


### Fixed

- Fixed queue splits stopping for live previews when the API server is
  overloaded.
- Preview pods reusing a db branch get their own env var mapping, with branch
  values delivered via Secret.

## 3.216.0 - 2026-10-05


### Infrastructure

- Add `spec.incoming.tlsDelivery.clientAuthFromTarget` to the `PreviewSession`
  CRD. When it is set, or when the target's `MirrordTlsStealConfig` sets
  `agentAsClient.authentication`, the operator reads the TLS client certificate
  and key from a running target pod through an agent and keeps them in memory
  for the session only.


### Added

- Preview sessions can present a TLS client certificate that already lives in
  the target's container (`tls_delivery.client_cert_source: target`): the
  operator reads it from a running pod of the target instead of requiring a
  copy on the developer's machine. Without any client certificate in
  `tls_delivery`, previews now present the agent's client certificate from the
  target's `MirrordTlsStealConfig` (`agentAsClient.authentication`). A
  certificate read from the target is read again every hour, so previews keep
  working after a sidecar renews it in place.


### Fixed

- Database branches now start on PostgreSQL 18 images.

## 3.215.0 - 2026-10-05


### Security

- Hide the values of headers and message properties with names that often hold
  secrets, such as `Authorization`, `Cookie`, `X-Api-Key` and `Client-Secret`,
  in the operator's request and message logs. The logs show `[REDACTED]` in
  place of these values.


### Infrastructure

- Allow restricted roles to read and connect to generated copy names. The
  operator checks the caller's permissions for the original target.
- Allow the operator chart to create namespaced roles and bindings for access
  to specific targets.
  For operations on copy pods, access to the original target is used.
- ScaledObject get, list, watch, and patch are granted by
  `operator.manageKedaScaledObjects`.
- The `mirrord-hooks` ClusterRole of the `pre-delete` hook is granted list,
  get, watch, delete and patch on
  `mirrordclusterworkloadpatchrequests.mirrord.metalbear.co`, so that the hook
  can clear workload patch requests during `helm uninstall`.


### Added

- Organization admins can edit and reset user display names in the cloud
  dashboard, including labels for anonymized users. Manually assigned names are
  preserved when new session telemetry arrives.
- Set the `operator.hideHeadersAndProperties` Helm value to `true` to remove
  HTTP request headers and queue message properties from the operator's
  `Message Processing` logs.


### Changed

- Split targets scaled by KEDA scale on the temporary queue they consume, down
  to zero, instead of staying at one replica.


### Fixed

- A Flux Kustomization or HelmRelease is suspended for a rescaled workload only
  if it applies that workload, not merely because the labels name it.
- A copy target scaling down a KEDA-scaled workload keeps it at zero instead of
  KEDA scaling it back up, when `manageKedaScaledObjects` is set.
- Argo CD applications paused for a scaled-down copy target resume even when
  the operator restarts during the session.
- Database branch pods pull private images with the target's
  `imagePullSecrets`, so a custom branch `image` needs no extra configuration.
- Fixed cleanup of queue resources for sessions started after an operator
  restart.
- On `s3_event` SQS queues, only jq filters naming `S3Metadata` fetch and see
  it, so other sessions keep receiving messages when S3 cannot answer.
- `helm uninstall` no longer leaves the
  `mirrordclusterworkloadpatchrequests.mirrord.metalbear.co` CRD stuck in
  deletion when a mirrord session was still ending, and no longer leaves a
  workload patched when its patch was removed before the session that patched
  it.

## 3.214.0 - 2026-09-30


### Infrastructure

- The BranchDatabase CRD schema accepts `additionalDatabases` in
  `postgresOptions`.
- `operator.previewEnv` defaults to `true`, so a default installation includes
  the `previewsessions.preview.mirrord.metalbear.co` CRD, and the operator's
  own `mirrord-operator` ClusterRole (not the user role) gains the preview
  environment permissions: creating and deleting Services, Deployments,
  CronJobs and Jobs, managing PreviewSessions, and creating ConfigMaps and
  Secrets for preview sessions. In multi-cluster setups, the workload-cluster
  role also gains `get`/`create` on Secrets. Set `operator.previewEnv: false`
  to keep the previous CRDs and roles.


### Added

- GCP Pub/Sub queue splitting: set `gcs_event: "true"` in the queue config so
  jq filters can match the custom metadata of the Cloud Storage object a
  notification is about, as `.gcsMetadata`. Notifications with the `NONE`
  payload format also need `storage.objects.get` on the bucket for the identity
  of the queue's client config (its `credentials_json` service account, or the
  operator's own identity).
- PostgreSQL branches copy several databases from one source server into one
  branch pod.


### Fixed

- Karpenter can now replace or remove a node that runs a targeted mirrord
  agent, for example in a Kubernetes upgrade. The agent pod has its node as the
  owner, and it stops together with the node. `kubectl drain` also evicts
  targeted agent pods without `--force`.

## 3.213.0 - 2026-09-30


### Infrastructure

- Enabling `operator.turbopufferBranching` grants the operator the database
  branching Secret permissions and installs the `BranchDatabase` CRD, as the
  other branching dialects already do.
- The PreviewSession CRD schema accepts a label selector target.


### Added

- Added turbopuffer namespace branching.
- Preview sessions accept a label target covering several workloads.


### Fixed

- BullMQ queue splitting no longer loses a job when the operator restarts or
  Redis fails while the job is being forwarded.
- Preview `config_mounts` and `secret_mounts` now work at paths inside a
  directory the target mounts from a ConfigMap, Secret, or projected volume.
- RabbitMQ queue splitting no longer deletes a temporary queue that still holds
  unconsumed messages or has a consumer attached, so deliveries a pod holds
  unacked are not lost with it; the split waits for `drainTimeout` and reports
  the kept queue in a `Drained` condition.
- RabbitMQ queue splitting no longer loses messages when a session or main
  output queue is deleted mid-session; they stay on the original queue until
  the queue is back.
- The Kafka splitting Java sidecar can now consume from topics compressed with
  zstd, snappy, or lz4.
  The sidecar gets a writable `/tmp` to unpack the codecs' native libraries
  into.
- The Kafka splitting sidecar no longer leaks admin clients.

## 3.212.0 - 2026-09-25


### Infrastructure

- The operator ClusterRole gains `get` on Secrets to read a preview session's
  TLS client certificate from the Secret it created. The multi-cluster Envoy
  role also gains `get` and `create` on Secrets when preview environments are
  enabled, to replicate session-owned credentials to workload clusters.


### Added

- Database branch connection params layer over a `url` param, so one connection
  string can supply the host, port and database.
- Failed database branches now report the branch pod's last log lines in their
  error and Ready condition, so users see why branching failed without reading
  pod logs.
- Preview sessions present the `tls_delivery.client_cert` client certificate
  when delivering stolen TLS requests to preview pods that require one. Startup
  waits for the CLI credential upload, and session Secrets follow previews to
  the default cluster and additional replicas. The operator advertises preview
  TLS delivery support so newer CLIs can reject incompatible installations
  before replacing a session.
- Queue splitting sessions accept composable message filters (`metadata`
  regexes combined with `any_of` / `all_of`) next to the existing
  `message_filter` map.
- The mirrord UI now shows how many incoming traffic deliveries each active
  port subscription receives.


### Changed

- The operator chart's missing-credential error points AI coding agents at the
  agent-started trial.


### Fixed

- License errors now point at the MetalBear community Slack and the
  `hi@metalbear.com` address, replacing a link to the retired Discord server
  and
  an outdated email domain, and break across lines instead of printing a
  literal
  `\n` between the message, the reason, and the contact details.
- Source database URLs with a `jdbc:` prefix now parse instead of failing with
  a missing host.

## 3.211.0 - 2026-09-23


### Infrastructure

- The operator ClusterRole no longer grants `get`/`create` on `pods/exec`.
- The operator's ClusterRole is granted `patch` on
  `mirrordkafkaephemeraltopics`, which it needs to clear the finalizer on
  leftover objects from an older operator version. Only rendered when Kafka
  splitting is enabled.
- When `operator.topology` is enabled, the operator's own `mirrord-operator`
  ClusterRole (not the user role) gains `get`/`list`/`watch` on
  `discovery.k8s.io` `EndpointSlices`, used to resolve which Service a
  session's outgoing connection reached. The value is off by default, and the
  role is unchanged while it is off.
- With the new `operator.topology` chart value enabled (off by default), the
  operator records service-to-service edges from the outgoing connections a
  session's target opens and the incoming connections it accepts, observed
  during mirrord sessions and preview environments, and serves the resulting
  topology through the new read-only `mirrordclusterservicegraphs` aggregated
  API resource (in-memory only, nothing persisted to etcd, no
  CustomResourceDefinition installed). While enabled, the
  `mirrord-operator-user` ClusterRole gains `get`/`list` on
  `mirrordclusterservicegraphs`.


### Added

- Added a Topology tab to the dashboard: a service map of the connections
  observed during mirrord sessions, with the sessions and users behind each
  edge and node categories derived from well-known ports. Edges are routed
  around services and bundled, large clusters open folded into one box per
  namespace, and the map offers search, namespace and category filters, a focus
  mode for a service's upstream and downstream, a sortable list of every
  connection, and PNG export.
- The license server stores the in-cluster services each session's target, and
  each preview environment's target, exchanged connections with, and serves
  them aggregated with a direction as `GET /api/v1/reports/topology`, the data
  behind the dashboard's topology view.
- The operator now reports on its startup telemetry whether it authenticated
  with a cloud API key, a license file, or a license key.
- When `operator.topology` is enabled, session and preview environment
  telemetry reports carry the in-cluster services the target connected to and
  was connected from (`connected_services`, each with a direction), so usage
  dashboards can show a service topology. A connected service that fronts a
  preview environment also names the preview's key and target (`preview`), so
  the topology can draw preview environments as such. The field is identity
  data: the license server receives it as-is, and the cloud receives it only
  when identity sharing is enabled for the operator's API key.
- mirrord now warns when a database branch's image runs a different server
  version than the source database, naming both versions.


### Changed

- Queue splitting reads `podFile` sources through a mirrord agent instead of
  `pods/exec`, so the container needs no shell or `cat` binary.
- The dashboard fills the full viewport width. The embed CSS template's
  white-label hook is now `.dashboard-embed::before` instead of
  `.max-w-7xl::before`; embedded dashboards using a copied template need the
  new selector.
- The operator dashboard header shows only the mirrord brand; the "Utilization"
  subtitle is gone.


### Fixed

- A workload patch waiting for a pod that has not rolled away is now polled and
  logged less often the longer it waits.
- Fixed CronJob previews failing for source CronJobs with long names.
- Fixed UDP traffic addressed to a target node's stale HostIP being rejected
  after the target scaled down by rewriting it to a live target node.
- Fixed multi-cluster CI sessions not counting towards the concurrent CI
  session limit. A session started with `mirrord ci start` against a
  multi-cluster setup is now reported once, from the cluster coordinating it,
  however many clusters it reaches.
- Fixed the cleanup of leftover `MirrordKafkaEphemeralTopic` objects from older
  operators retrying the same object every 30 seconds for the lifetime of the
  operator when a step failed.
- The operator and license server Deployments no longer render an empty
  `annotations` field when no pod annotations are set.

## 3.210.0 - 2026-09-21


### Added

- The operator chart accepts `operator.communicationTimeoutMillis`, setting how
  long either side of a connected session may go silent.
- `mirrord subscribe` can now stream every session at once, say how each
  message was routed, pair an HTTP request with the response that answered it,
  and report queue messages no session filter took.


### Fixed

- HTTPS stealing works when the original client sends no SNI:
  `agentAsClient.verification.serverName` names the host the agent verifies.
- MySQL and MariaDB branches now include the source's stored routines, and
  copied views, routines and triggers work on the branch.
- MySQL and MariaDB branches run with the source server's SQL mode, character
  set, collation, time zone and transaction isolation.
- Queue splitting session startup now reports 500 when the operator cannot
  watch the split session resources, instead of a misleading 403.

## 3.209.0 - 2026-09-17


### Added

- Preview share hosts can be minted from the session key alone with
  `operator.shareIngress.stableSlugs`.
- The `mirrord_stolen_connections_count` and `mirrord_stolen_requests_count`
  metrics now carry the `client_user` and `client_name` labels alongside the
  existing `user_id`, matching the session metrics, so stolen traffic can be
  attributed without resolving the opaque id.
- The usage dashboard has a Preview Environments card and tab: sessions,
  session time, average duration and peak concurrency for the selected period,
  daily concurrency against the licensed machine-session limit, usage per
  service, and every environment with the services it ran. CI sessions get
  their own view beside Users and Services. The Usage tab is now called
  General.
- The usage report separates preview environment sessions from CI sessions,
  with session counts, session time, average duration and peak concurrency for
  each, the combined peak against the licensed machine-session limit and the
  instant each peak was reached, preview usage per service, the sessions in the
  reporting period, and daily peaks in the trends. The operator records the
  preview environment key with each preview session so an environment's
  services can be reported together. Requires the PostgreSQL backend.
- When the organization has agreed to share identities with MetalBear, preview
  environment sessions reach the cloud usage dashboard with their service,
  namespace and environment key, including sessions that are still running.
  Without that agreement they stay anonymized, as before.


### Changed

- The preview environments table leaves out sessions recorded without a service
  or environment and says how many it left out, and the concurrency card
  shrinks to the billed peak when there is no daily history to plot.


### Fixed

- Deleting a Kubernetes namespace no longer hangs when the operator's license
  has expired. Listing and killing sessions now works whatever the state of the
  license; starting one still requires a valid license.
- Fixed primary buttons in the cloud dashboard, such as Apply on the custom
  date range, rendering without a background and unreadable in light mode.
- The operator reports itself to mirrord cloud as soon as it starts instead of
  waiting for the first telemetry flush.

## 3.208.0 - 2026-09-15


### Infrastructure

- The `PreviewSession` CRD gains an optional `spec.cronjob.schedule` field, and
  the operator role (with `operator.previewEnv`) gains `create`, `delete`, and
  `patch` on `batch/cronjobs` plus `create` on `batch/jobs` to run CronJob
  previews.


### Added

- Added S3 bucket branching (`operator.s3Branching`): a branch of `type: s3`
  clones the target's bucket in the customer's AWS account - configuration,
  tags and (optionally filtered) objects - and points the session at the clone.
  The operator uses its own AWS credentials, so its IAM role needs the S3
  permissions listed in the docs.
- Preview environments can target a CronJob: the preview is an isolated CronJob
  running the user's image, triggered once on start and then on its (optionally
  overridden) schedule.


### Changed

- Operator logs now carry the full error chain, so a failure names its cause
  rather than only the step that failed.


### Fixed

- Fixed long namespace names in the dashboard's session activity and service
  tables wrapping onto several lines or spilling into the next column.
- The operator is granted permission to write `MirrordKafkaClientConfig`
  statuses.

## 3.207.0 - 2026-09-14


### Added

- Added Liquibase migration support.
- Redis branch data copy supports `dbPod.sourceSslmode: verify-ca` to verify a
  TLS source's certificate chain without the hostname check


### Fixed

- Fixed queue modes when applied to queues using a wildcard ("*").

## 3.206.0 - 2026-09-10


### Added

- NATS pub/sub splitting now honors `tmpNameTemplate` for temporary subject
  prefixes.


### Fixed

- Client certificate signing now works when the cluster is reached through a
  proxy that validates requests against the cluster's API discovery (such as
  Teleport). The operator now advertises its client-credential resource in
  aggregated API discovery, so such proxies recognize the resource kind instead
  of rejecting the request.
- Database branches restore sequence and identity positions, so inserts into a
  copied table no longer fail on a duplicate id.

## 3.205.0 - 2026-09-09


### Security

- Source TLS material is now mounted only into the copy container, never the
  branch database container


### Infrastructure

- The operator chart grants the `previews/logs` route to users, and the
  multi-cluster role the `pods/log` access a primary needs to tail each
  workload cluster's preview pods.
- When any queue splitting flavor is enabled, the operator role additionally
  gets `get`/`create` on `pods/exec` (reading `podFile` sources from running
  target pods; the websocket exec handshake authorizes as `get`) and
  `create`/`update`/`delete` on `secrets` (operator-owned Secret copies
  shadow-mounted over `podFile` sources; user Secrets are never modified).


### Added

- DB branching connection params can be read from a ConfigMap entry, including
  a field inside a mounted JSON or YAML config file.
- Queue splitting now resolves queue names from files injected into pods (e.g.
  by vault-agent-injector) via the new `podFile` source in
  `MirrordSplitConfig`.
- The operator captures the last output from a preview environment's pods when
  it fails, and serves it to the CLI from every workload cluster.


### Fixed

- Fixed Redis branch copy failing with permission denied reading source TLS
  files
- Mounted config file rewrites keep the file byte-identical outside the swapped
  queue names
- NATS split teardown no longer trusts a single momentarily-stale empty-backlog
  read
- Namespaced configuration resources have their status written in their own
  namespace.
- Temporal queue splitting accepts gzip and deflate compressed gRPC requests
  from workers.
- Temporal queue splitting forwards gRPC error details so SDKs raise typed
  errors.
- The port lock conflict error now points at `mirrord operator status` to list
  active sessions, replacing a suggestion to run `mirrord sessions`, which is
  not
  a real subcommand.

## 3.204.0 - 2026-09-09


### Added

- Added core NATS (non-JetStream) pub/sub queue splitting behind the
  `operator.natsPubsubSplitting` chart flag. The operator republishes subject
  traffic under per-session temporary subject prefixes with header and jq
  filters, steal and mirror modes; delivery is best-effort since core NATS
  persists nothing.
- Added the `mirrord.group_join_timeout` Kafka property so
  `mirrord.temporary_group_id` splits can wait longer than 3 minutes for slow
  rollouts
- The queue-splitting status API now reports the temporary queues created for a
  split, both the ones shared by the workload and the per-session ones, so
  `mirrord queues status` can show which broker resources belong to which
  session.


### Changed

- Queue splitting tracks the temporary queues and topics it creates in batches.


### Fixed

- Added cluster level route for `Target` and `CopyTarget` so listing resources
  with `--all-namespaces` option works properly.
- Fixed CI session requests failing when a pooled database connection goes
  stale.
- Temporary broker queues and topics are recorded for cleanup before they are
  created, so a crash cannot leave one untracked.

## 3.203.0 - 2026-09-03


### Added

- Added queue splitting support for NATS JetStream.
- Preview environments with database branching now support targets scaled to
  zero pods.

## 3.202.0 - 2026-09-02


### Added

- PostgreSQL branch pods now honour the `dbServerArgs` branch config.
- Sessions from callers that authenticate with a Kubernetes ServiceAccount,
  such as
  cloud agents, are now treated as machine sessions: they don't consume a
  license
  seat and count against the license's concurrent machine session limit
  instead.
  Organizations whose developers authenticate through a shared ServiceAccount
  can
  have this turned off in their license, so those callers each take a seat.


### Fixed

- Fixed Azure Service Bus per-session subscriptions expiring during long-idle
  sessions
- Preview config mounts now carry session queue names for split files
- Preview environments now work on service-mesh-injected targets: the preview
  pod template is
  annotated with `traffic.sidecar.istio.io/excludeInboundPorts` (Istio) and
  `config.linkerd.io/skip-inbound-ports` (Linkerd) for the session's subscribed
  ports, so the
  operator's tunnel connections reach the preview app instead of being captured
  (and, under
  STRICT mTLS, reset) by the injected sidecar. The sidecar itself is kept, so
  the preview app's
  outgoing traffic still flows through the mesh.
- Silenced spurious role errors in Postgres branch pod logs.

## 3.201.0 - 2026-09-01


### Added

- RabbitMQ queue splitting now supports jq filters, which run against a JSON
  representation of the message (`headers`, `properties`, `payload`). This also
  lets `mirrord up` split RabbitMQ queues automatically, with no queue
  splitting configuration from the user.
- Redis branch data copy now supports TLS source databases


### Fixed

- Branch setup container failures now surface on the branch status instead of
  hanging
- Fixed CockroachDB branching failing on source databases containing
  materialized views, and made copy modes refresh them after the data loads so
  they are populated instead of empty.
- Misplaced database branch config keys now fail loudly instead of being
  silently ignored

## 3.200.0 - 2026-08-31


### Changed

- mirrord policies are now inherited from resources owning the session target.
  For example, a policy targeting a deployment also applies to sessions that
  atrget any of its owned pods.
  Additionally, specifying a container in the policy target must now be done
  explicity by including `/container/` in the path.


### Fixed

- Fixed AWS Secrets Manager branch sources for targets with static AWS keys.
- IAM-authenticated apps connect to Postgres branches without a password.
- Postgres and CockroachDB branch copies accept sslmode values in any spelling.
- Preview sessions with an HTTP filter now fail when no incoming ports are
  found instead of silently starting without traffic.

## 3.199.0 - 2026-08-27


### Added

- Added a mirrord policy for enforcing queue splitting filters.
- New `operator.pauseKedaScaleIn` holds a queue-split target up and pauses KEDA
  scale-in for the split, so fallback queues still drain.


### Fixed

- Fixed operators configured with a license server trying to authenticate
  against it with a cloud API key, which failed with a 404 on `/api/v2/token`.
  Such an operator no longer authenticates to the cloud at all and sends no
  identities to MetalBear; product telemetry, when enabled, is still sent
  anonymized.
- Fixed the usage dashboard clipping the largest bubble in the session scatter
  charts and the first letters of long namespace names in the
  sessions-by-namespace chart.

## 3.198.0 - 2026-08-25


### Added

- Added AWS IAM (MONGODB-AWS) authentication for MongoDB DB branching.
- Added AWS Secrets Manager connection sources for DB branching.
- Added `operator.annotations` and `server.annotations` to the mirrord-operator
  and mirrord-license-server charts, which stamp annotations onto the resources
  the charts create (Deployment, Service, RBAC, and so on) rather than only
  onto the pod template like `podAnnotations` does. CustomResourceDefinitions
  are deliberately left out so an ordering annotation cannot delay them past
  the workloads that need them. This lets GitOps tools order the two charts
  against each other, for example with `argocd.argoproj.io/sync-wave`.
- Copy targets report when they become eligible for deletion.
- External resources report when their cleanup keeps failing, and workload
  patches report whether they are in effect and what they conflict with.
- Generic db branches can run a copy Job before turning Ready, with branch
  defaults and copy configurable via profiles.
- Kafka client configurations and queue registries report whether the operator
  can resolve them.
- Legacy Kafka topic consumer configurations now report when a
  MirrordSplitConfig has taken over their workload.
- Policies and property lists report what the operator cannot enforce or
  resolve.
- Resolve queue names from ConfigMaps mounted as files in queue splitting.
- Sessions report when they will be closed for being unused.
- Sessions, multi-cluster sessions, branch databases and preview sessions
  report a `Ready` condition.
- Split sessions report their lifecycle phase, which operator instance serves
  them, and when no patched target pod ever became ready.
- TLS steal configurations report ports declared more than once, and ports
  another configuration with the same targets already claims.
- `MirrordProfile` and `MirrordClusterProfile` report whether the CLI can apply
  them, so a bad field reaches the profile's author directly.
- `kubectl get` shows phase, target and age for every mirrord resource instead
  of bare names.


### Changed

- Diagnostic print columns such as failure detail, hostname and API version
  moved behind `kubectl get -o wide`.
- Preview share links now work with any HTTP filter, not only the default one.
- The operator Helm chart now defaults `operator.jsonLog` to `true`, so
  operator pods emit structured JSON logs out of the box instead of requiring
  an explicit values override.


### Fixed

- A branch database that recovers no longer keeps reporting the error it hit
  before becoming ready.
- A configuration's `Accepted` verdict now updates when an overlapping or
  superseding resource changes, and a cluster-wide TLS steal configuration
  reports conflicts with namespaced ones instead of only with other
  cluster-wide ones.
- A multi-cluster session waits for each cluster to report its own session
  ready, and reports how long it has been running.
- Fixed CockroachDB branch dumps failing on non-public schemas and enum
  columns.
- Fixed MySQL database branching against a source that uses IAM authentication,
  which failed with "did not become ready" because the MySQL client tools were
  not allowed to send the IAM token.
- Fixed PostgreSQL branch copies failing on foreign keys between copied tables
- Fixed Postgres branch init failing when the branch database already exists in
  the base image.
- Fixed Postgres branches reporting ready before the database accepts
  connections
- Fixed Temporal splitting rejecting workflows that schedule activities on the
  default task queue.
- Fixed machine-session duration averages in the license server's Postgres
  usage report: `EXTRACT(SECONDS ...)` returned only the seconds component of
  each session's duration, so any session crossing a minute averaged wrong in
  the report and per-pipeline metrics.
- Fixed preview secret mounts when database branching is disabled
- Multi-cluster sessions no longer lose their copy target configuration.
- Print columns show the target workload, authentication kind and expiry time
  instead of a serialized object or `<invalid>`.

## 3.197.0 - 2026-08-24


### Added

- Added operator free tier that has OSS-equivalent feature set, but includes
  QoL improvements that come with operator (e.g. automatic reconnects, no RBAC
  requirement for users, etc.)
- Operator chart: allow unsetting the default CPU/memory requests and limits by
  setting them to `null`, and configure agent pod resources first-class via
  `agent.resources` instead of `agent.extraConfig`.
- Postgres branch connections now default `sslmode` to the branch pod's TLS
  state, overridable per key by admin `dbPod.queryParams` (incl. profiles) and
  session `query_params`.
- Support splitting zstd-compressed Kafka topics.


### Fixed

- Fixed private migration images by inheriting the target's imagePullSecrets.
- `dbServerArgs` in `mysqlBranchConfig` / `mariadbBranchConfig` (including
  profiles) is now
  passed to the branch pod's database server; previously it was silently
  ignored for those
  engines and only worked for Redis. Use it e.g. to serve MySQL clients that
  cannot do
  `caching_sha2_password` over plain TCP: on 8.0 set
  `["--default-authentication-plugin=mysql_native_password"]`, and on 8.4
  `["--mysql-native-password=ON",
  "--authentication-policy=mysql_native_password"]`, so the
  branch's accounts are created with the legacy plugin. Enabling the plugin on
  its own leaves
  every account on the plugin it was created with.

## 3.196.0 - 2026-08-19


### Security

- Updated the `h2` dependency to 0.4.16, which fixes RUSTSEC-2026-0258: earlier
  versions accept and queue empty HTTP/2 DATA frames without limit, so a stream
  that is not actively drained can grow memory unboundedly or panic on length
  overflow.


### Fixed

- Fixed Kafka queue splitting with `mirrord.temporary_group_id` rejecting
  workloads that consume several topics with one consumer group.
- Granted mirrord users permission to create preview secret mounts

## 3.195.0 - 2026-08-18


### Security

- Released images are now published with signed SLSA build provenance, so you
  can verify that the image you pulled was built by our release pipeline from
  this repository. Verify with `gh attestation verify
  oci://ghcr.io/metalbear-co/operator:<version> --owner metalbear-co`.


### Added

- Added mirrord.temporary_group_id Kafka splitting property supporting KafkaJS
  consumers
- Preview environments that only use queue splitting can now target workloads
  scaled to zero replicas, e.g. consumers scaled down by an autoscaler reacting
  to queue lag. Queue splitting sessions against zero-replica workloads also
  become ready immediately instead of waiting out the target pod readiness
  timeout.

## 3.194.0 - 2026-08-17


### Added

- Kafka queue splitting decodes plain-protobuf payloads for jq filters.
- Keep Kafka splits warm and drain the fallback before teardown.
- Operators reporting to the cloud with identity consent now show per-user and
  per-target usage in the cloud usage report, matching what a self-hosted
  license server already reports.


### Changed

- Branch database pods store data on per-branch PersistentVolumeClaims by
  default
- The operator now distributes outgoing connections between all mirrord-agents
  used in a mirrord session.


### Fixed

- Fixed a race where two agents could be spawned for the same target pod in one
  session, leaving that pod's traffic unstolen for the rest of the session.
- Fixed agent pods that never become ready, for example because they cannot be
  scheduled or cannot pull their image, staying in the cluster instead of being
  cleaned up.
- Fixed the Kafka splitting sidecar dropping messages produced while the split
  was repointing the target workload.
- Fixed the operator running every trace-level span when
  `operator.otelTraceExportUrl` is set, regardless of the configured log level.

## 3.193.0 - 2026-08-12


### Security

- The license server now enforces its Content-Security-Policy on dashboard
  responses instead of only reporting violations, and sends
  `Strict-Transport-Security` alongside it.


### Added

- Added the `cloud.anonymizeData` chart value (default `false`). Operators
  authenticated with a cloud API key that carries identity consent attach the
  same identity fields to cloud telemetry that a self-hosted license server
  receives; setting the value to `true` keeps cloud telemetry anonymized.
- Preview replicas on workload clusters.

## 3.192.0 - 2026-08-10


### Security

- Added a report-only `Content-Security-Policy` to the management dashboard and
  the hosted web services, along with `Strict-Transport-Security` headers where
  they were missing. The policy is report-only, so violations are surfaced
  without blocking any existing behaviour; enforcement follows separately.


### Changed

- The operator can now resolve `target.path.labels` into every matching pod in
  a namespace and coordinate an agent for each eligible pod under one mirrord
  session, enabling incoming traffic interception across multiple workloads
  that share the configured labels.

## 3.191.0 - 2026-08-07


### Added

- Added configurable replication factor for Kafka split topics, including
  copying the source topic's.
- Queue-splitting property lists and their secrets can now live in the
  operator's namespace, shared by all target namespaces.
- The active sessions API now honors Kubernetes `fieldSelector` queries, so
  `mirrord session list --key <key>` filters sessions in the operator instead
  of the CLI. In a multi-cluster setup the selector is forwarded to the other
  clusters as well.
- The onboarding wizard's Install Operator step now asks what's blocking
  installation when setup stalls, so common blockers can be addressed faster.


### Changed

- Container-flavor DB branch migration jobs inherit the target's env and
  envFrom, with connection vars redirected to the branch.
- Raised the operator's default CPU limit from `200m` to `500m`. Override with
  `operator.limits.cpu`.


### Fixed

- Fixed copy-target splitting not stamping the session key on matched messages.
- Fixed sessions being closed while still starting up
- Fixed short sessions lingering instead of expiring promptly
- Wait for the Redis Pub/Sub subscription to be live before treating a split
  session as ready, so a
  message published right after the session starts is no longer dropped.

## 3.190.0 - 2026-08-03


### Added

- Added named profiles to db branch configuration, letting one cluster hold
  multiple pod baselines per database type.


### Fixed

- Fixed CockroachDB branching from multi-region source databases.
- Fixed params-mode CockroachDB source connections being forced to
  sslmode=disable.

## 3.189.0 - 2026-08-01


### Security

- Members holding the read-only organization role can no longer create, rotate,
  or revoke API keys, or change license, billing, and payment details, by
  calling the customer dashboard API directly. These operations now require the
  organization admin role, and the dashboard hides the corresponding controls
  from read-only members.
- Updated the `event-listener` dependency to 5.4.2, which fixes
  RUSTSEC-2026-0221: earlier versions unconditionally implement `Send` and
  `Sync` for the stack-allocated listener created by the `listener!` macro, so
  a `!Send` tag type could be moved across threads.


### Fixed

- Stolen requests are no longer delayed by roughly 40 milliseconds each. The
  operator API server left Nagle's algorithm enabled on the connections it
  accepts, so the second of the two writes it makes per stolen request waited
  for the first to be acknowledged, and that acknowledgement was held by the
  peer's delayed acknowledgement timer. Only the first request on a connection
  escaped the wait. Connections accepted by the API server now set
  `TCP_NODELAY`.
- The license server now fails immediately with the underlying error when it
  cannot bind its configured address, instead of exiting after a delay with a
  misleading background task error. The address it binds is logged.

## 3.188.0 - 2026-07-30


### Added

- Added private CA and mTLS support for CockroachDB branch source copies.
- Operator auth error telemetry now reports which license error occurred, so
  license failures can be diagnosed instead of all reporting as a generic
  failure.
- PostgreSQL branches can recreate source roles with real attributes,
  memberships, and grants via the `dbPod.roles: full` chart setting.


### Changed

- Improved functional logs, adding more information, logs for http, sqs, and
  other queue types.


### Fixed

- Branch databases now fail fast with a clear error when the migration image
  cannot be pulled.
- Fixed database branching failing on older database images by building every
  branch init binary against glibc 2.17.
- Fixed value_pattern connection sources silently ignored for ConfigMap-backed
  env vars.

## 3.187.2 - 2026-07-27


### Fixed

- Faster leader failover and fixed a multicluster startup race.

## 3.187.1 - 2026-07-26


### Fixed

- Fixed a bug where the operator would not delete stale copy_target pods or
  delete them prematurely.
- Fixed an issue where mirrord sessions were sometimes failing with a "session
  configuration does not match" error.
- Preview sessions will no longer leak traffic when their target's underlying
  pods linger in the `Terminating` and still receive incoming requests.

## 3.187.0 - 2026-07-23


### Added

- DB branch migrations support user-provided images and image-native Flyway.


### Fixed

- Added a warning when the `isolatePods` restart strategy is configured for a
  StatefulSet target,
  which uses the standard restart strategy instead.
- Fixed MySQL/MariaDB branch migrations failing when the branch image creates
  no remote root user.
- Fixed TLS failure in IAM token generation.
- Fixed an issue where sessions using both queue splitting and scaledown would
  instantly fail with `no target pod with new temporary environment was found`
  error.

## 3.186.1 - 2026-07-22


### Fixed

- Fix multicluster split queue handoff.

## 3.186.0 - 2026-07-21


### Added

- Add CockroachDB database branching support.
- Add MariaDB database branching support.
- Added IRSA support for AWS RDS branching.
- Operator now servces a no-session diagnostic endpoint used by `mirrord
  diagnose latency` command.
- Support a custom image per DB branch via the `image` field in the mirrord
  config (all db types), restrictable with the per-database
  `dbPod.allowedImages` Helm value.
- `operator.extraEnv` in the mirrord-operator chart now accepts mapped values,
  making it possible to
  define environment variables using `valueFrom` to access the Kubernetes
  downward API.

## 3.185.1 - 2026-07-19


### Fixed

- A queue splitting session whose `jq_filter` exceeds its evaluation time limit
  is now cancelled with an error, instead of staying alive while silently never
  matching a message. Applies to every queue type that supports jq filters:
  SQS, Kafka, GCP Pub/Sub, Azure Service Bus, Redis Pub/Sub, BullMQ, and
  Temporal.
- Idle previews waking on other services' messages.

## 3.185.0 - 2026-07-17


### Added

- Add support for db params with value pattern in preview env.
- Added idle mode for preview environments (`feature.preview.idle`).


### Changed

- Renamed `feature.preview.idle.timeout_secs` to `sleep_after_secs`.


### Fixed

- Fixed `mirrord operator session kill` and `kill-all` not killing
  multi-cluster sessions, and `operator status` showing an id `kill` rejects.
- Fixed operator API requests intermittently failing when running more than one
  replica, after a restart.
- Fixed orphaned Azure Service Bus subscriptions.

## 3.184.0 - 2026-07-14


### Added

- Added testing for INT-380
- Inject `mirrord-key` into all forwarded messages.
- It's now possible to create extra objects alongside the
  operator/license-server helm installations using the `extraObjects` field.
- Preview environments can now selectively filter which labels are copied from
  the target through the `feature.preview.labels.{include,exclude}` options,
  analogous to our existing `feature.env.{include,exclude}` options.
- Redis branch pods can now run TLS-enabled custom images.
- Support CronJob and Job database branching targets.


### Fixed

- DB branching now reports a clear error when required source database
  credential environment variables are missing.
- Fix `ASB` same subscription name config.
- Fixed copy target with an HTTP filter reliably stealing matching requests.

## 3.183.0 - 2026-07-13


### Security

- Added a `Strict-Transport-Security` (HSTS) header to management dashboard
  responses, so browsers only ever connect over HTTPS and cannot be downgraded
  to plaintext HTTP.


### Added

- Add Multi Cluster support for Preview Env Queue Splitting.
- Add `mTLS` support for `Temporal` queue splitting.
- Add a retryable agent error variant.
- Add support for generic db branching.
- Added Redis Pub/Sub support to mirrord subscribe.
- Added `feature.preview.secret_mounts` to mount files into a preview pod from
  a Kubernetes Secret, so sensitive files can be access-controlled via RBAC
  separately from the session.
- Added an operator API to list active mirrord sessions, cluster-wide or scoped
  to a namespace (`GET /sessions`, `GET /namespaces/{namespace}/sessions`).
- Added support for jq filters in Kafka queue splitting (`jq_filter` in the
  mirrord config). The jq program runs on a JSON representation of each Kafka
  message (`topic`, `partition`, `offset`, `timestamp`, `key`, `payload`, and
  `headers`), so sessions can filter on fields inside the message body.
  Combined with a header filter, a message must match both. Not supported with
  the Java Kafka client sidecar.
- Allow sharing preview environments.
- Queue splitting support for mirror mode (`queue_mode: mirror`), delivering
  matched messages to both the session and the deployed application.


### Changed

- Add queue splitting support for mirrord up.


### Fixed

- A database branch whose engine is disabled in the operator's configuration is
  now marked `Failed` with a clear reason, instead of staying `Pending` forever
  and leaving the CLI to time out waiting for it to become ready.
- Fixed `multi-cluster` envoy RBAC probe.
- Fixing dangling resources for `ASB`.
- Helm chart no longer prints a spurious "Missing license key" warning on
  install/upgrade when the operator is configured with only a cloud API key
  (`cloud.apiKey`).

## 3.182.0 - 2026-07-08


### Added

- Add support for ClickHouse.
- Add support for Google Spanner.
- Added BullMQ support to `mirrord subscribe`.
- Added support for RabbitMQ to `mirrord subscribe`
- Implement Flyway migrations.
- Operator telemetry now reports a stable per-cluster identifier (the UID of
  the `default` namespace), so events can be grouped by the cluster they
  originate from. **This requires an additional RBAC permission:** the operator
  ClusterRole now needs `get` on the `default` namespace. The bundled Helm
  chart adds this automatically; if you manage the operator's RBAC yourself,
  grant `get` on the `default` namespace or the identifier will be omitted.
- The operator Helm chart now accepts an optional `operator.clusterName`. When
  set, the operator reports this human-friendly name on its startup telemetry
  events, so the cluster shows up with a recognizable label (instead of only an
  opaque identifier) in the license server and the mirrord cloud.
- Wired up GCP PubSub queue splitting to `mirrord subscribe`.


### Changed

- Dashboard onboarding: revamped the getting-started wizard into a full-screen
  flow with a required operator step (generate an API key, install the
  operator, and verify it via usage) ahead of the CLI step, deriving progress
  from live usage instead of local storage (RFC 0008).


### Fixed

- Fixed cluster-scoped queue split sessions (and their temporary broker
  resources) leaking after a preview environment was stopped. The split session
  is now tracked by an annotation rather than an owner reference to the
  namespaced preview session, so the operator cleans it up when the preview
  session is gone.

## 3.181.0 - 2026-07-05


### Changed

- operator Helm chart: a cloud API key (`cloud.apiKey.key` / `keyRef` /
  `gsmRef`) now satisfies the credential requirement, so the operator can be
  installed without any `license.*` source — it obtains the license over the
  API (RFC 0008).


### Fixed

- operator: `helm uninstall` no longer hangs or strands operator CRs. The
  chart's `pre-delete` cleanup Job now deletes all operator CRs first — letting
  the still-running operator execute their finalizers, and stripping the
  finalizers of any stragglers after a bounded grace — and only then deletes
  the CRDs and the operator. Previously it deleted the CRDs first, which shut
  the operator down mid-cleanup (watch streams breaking is treated as a
  critical error) and could leave CRs stuck `Terminating`, blocking the
  uninstall indefinitely.
- operator: on shutdown, clear the session-TTL finalizer from
  `MirrordClusterSession`s that are already being deleted, so an exiting
  operator no longer strands them — and the sessions CRD — stuck in
  `Terminating`. Live sessions keep the finalizer: in an HA deployment the
  surviving replicas keep honouring the deletion-delay TTL, and live sessions
  present at uninstall are cleaned up by the chart's `pre-delete` hook.
- operator: the queue-splitting workload-splits task now exits on graceful
  shutdown instead of stalling it for the full 15s limit. The stall kept the
  terminating leader pod (and its leadership lease) alive, leaving the operator
  leaderless long enough for reconnecting clients to lose their sessions during
  a rolling upgrade.

## 3.180.0 - 2026-07-05


### Added

- Added Cloud SQL Auth Proxy support for MySQL database branching. When the
  target pod reaches a GCP Cloud SQL MySQL instance only through a loopback
  Auth Proxy sidecar, the branch init container now starts its own proxy to
  copy schema and data, matching the existing PostgreSQL behavior.
- Added support for fetching database branching connection parameters from
  Google Secret Manager. The branch init container fetches the secret at
  data-copy time using the target pod's service account (Workload Identity) via
  Application Default Credentials, so the operator never reads the secret and
  needs no extra permissions.
- Dashboard: a Settings tab to generate, view, and revoke the operator API key
  (RFC 0008).


### Changed

- Updated `kube-rs` to 4.0. The Kubernetes client now falls back to the
  OS-native trust store via the rustls platform verifier when no CA is
  configured, instead of bundled webpki roots.


### Fixed

- Clean up split resoures when the configuration is deleted.
- Preview sessions now expand the `"*"` wildcard in `split_queues`.

## 3.179.1 - 2026-07-03


### Fixed

- Fixed multi-cluster CRD broadcast sync failing with a 409 conflict when a
  resource on a remote cluster had fields owned by another field manager (e.g.
  from a past client-side `kubectl apply`).

## 3.179.0 - 2026-07-02


### Added

- Added a list form for the `split_queues` config so the same queue id can be
  used more than once across different broker types.
- Added a queue-splitting status API that serves a live, namespaced view of
  active split sessions from the operator's in-memory state, surfaced to users
  through `mirrord queues`. Each session reports its target, owner, and
  requested filters, plus a status with the lifecycle phase, the concrete
  queues resolved from the target (topic / consumer group / queue /
  subscription per broker), and per-pod patched/ready state. On the primary
  cluster the view also aggregates split sessions from all connected clusters.
- Added support for DynamoDB database branching. Configure it under
  `feature.db_branches` with `type: dynamodb` and enable it with the
  `operator.dynamodbBranching` Helm option.
- Added the `GET /v1/dashboard/deployments` endpoint that powers the
  deployments view: per-deployment mirrord coverage (Covered / Uncovered /
  Unmatched), defect attribution to the most recent prior deploy of the same
  service and env, per-team defect rates, coverage and defect-reduction KPIs,
  and trend series. Postgres-only.
- operator Helm chart: `cloud.apiKey` value (`key` / `keyRef` / `gsmRef`) to
  configure the operator's cloud API key — the default credential for
  authenticating to the mirrord cloud and obtaining the license over the API
  (RFC 0008).


### Fixed

- Fixed multi-cluster CRD sync failing with a 409 conflict when the source
  resource carried the `kubectl.kubernetes.io/last-applied-configuration`
  annotation from a client-side `kubectl apply`. The broadcast sync now strips
  it before applying to remote clusters.

## 3.178.0 - 2026-07-01


### Added

- Added a Deployments tab to the dashboard (gated by `deploymentsEnabled`):
  coverage and defect-reduction KPIs, staging-defect-rate and defects-prevented
  trends, a per-team defect-rate breakdown, recommended actions, and a
  per-deployment detail table showing whether each release was tested with
  mirrord first (Covered / Uncovered / Unmatched).
- The mirrord Operator can now authenticate to the mirrord cloud with a
  dedicated, rotatable, revocable API key, separate from the license. Generate
  and manage it from the dashboard, then provide it to the chart via the new
  `cloud.apiKey` value — either inline (`key`), a Kubernetes secret (`keyRef`),
  or a Google Secret Manager reference (`gsmRef`). The Operator exchanges the
  key for short-lived tokens to call the cloud. When unset, the Operator keeps
  authenticating with its license key, so existing installs are unaffected
  until they opt in.


### Fixed

- Azure Service Bus topic splitting no longer fails to start when its ingest
  subscription or routing rules already exist from a crashed, aborted, or
  quickly retried prior session; the existing resources are now adopted
  instead.
- Fix sessions receiving messages from unspecified queues.
- Fixed DB branching params mode defaults for when host is not passed in
- Fixed MYSQL had no defaults previously.

## 3.177.0 - 2026-06-30


### Added

- Added a `dashboard.deploymentsEnabled` Helm option (off by default) that
  gates the dashboard's deployments view, wiring
  `DASHBOARD_DEPLOYMENTS_ENABLED` into the license server and requiring
  `database.kind=postgres`, mirroring the existing adoption view gate.
- The PostgreSQL branch initializer now applies `connectionSettings`.


### Fixed

- Fix `mirrord operator session kill` suggestion syntax.

## 3.176.0 - 2026-06-30


### Added

- Added a `POST /v1/defects` license-server endpoint that ingests defect events
  in batches (upsert by id, so a detector can retry without creating
  duplicates), feeding the deployments dashboard backend.
- Added a `POST /v1/deployments` license-server endpoint that records deploy
  events (upsert by id), the first slice of the deployments dashboard backend.
- Added support for Kafka events to `mirrord subscribe` (Kafka Streams not
  supported).
- Added support for SQS to `mirrord subscribe`.


### Changed

- Dashboard: the CSV export is now a button in the top header bar (next to
  settings) instead of only inside the settings panel, and the adoption heatmap
  shows each team's size next to its name (same font) instead of tucked in the
  bottom-left corner.
- More adoption and usage dashboard refinements: choose the trend-chart
  interval (daily / weekly / bi-weekly / monthly) per selected range, dismiss
  suggested actions, hover any status colour to see its meaning and count, the
  usage tab now says "Service" instead of "Target" and shows each engineer's
  team, and the ROI calculator pre-fills the developer count from your data.
- Updated adoption tab copy (bucket labels and tooltips) to match the design
  review.


### Fixed

- Azure Service Bus topic splitting no longer fails to start when its ingest
  subscription already exists.
- Copy target sessions now apply jq message filters for SQS, GCP Pub/Sub and
  Azure Service Bus queue splits.
- Fixed two dashboard search issues: the Session Activity search now matches
  users by display name (not just the raw identifier), and search inputs no
  longer show a duplicate clear button (the browser's native search "x" is
  suppressed in favor of the component's own).
- Queue splitting and other session features now work through ingress proxies
  (e.g. GKE Connect Gateway) that reject the encoded connect URL query string,
  by accepting the connect parameters in a header.

## 3.175.0 - 2026-06-29


### Added

- Added a "Never started" list to the adoption dashboard's engineer-activity
  row and the group detail dialog, surfacing engineers who have never run a
  mirrord session by name. Previously they only appeared as an aggregate count.
- The operator's license key can now be set to a Google Secret Manager secret
  name using the new `license.keyGsmRef` option on the Helm chart.


### Changed

- Polished the adoption dashboard: a single gradual colour scale, shared across
  the funnel, team heatmap, group comparison and services and ordered
  worst-to-best left-to-right; reworded the suggested actions; the scope filter
  now shows the full group-type label; and the header uses a crisp logo in dark
  mode.
- The adoption dashboard API now attributes each service to the teams whose
  engineers actually used it in a session (derived from operator session
  events), in addition to the teams it was explicitly assigned to, so a team
  with active sessions is no longer reported as owning zero services it
  demonstrably used.


### Fixed

- Fixed the adoption trend chart showing less history on the "All" range than
  on shorter ranges, and the group detail dialog now counts the services a team
  actually used in sessions rather than only those explicitly assigned to it.
- Legacy SQS `MirrordWorkloadQueueRegistry` splits again honor
  `operator.sqsSplittingLingerTimeout` as their default drain timeout when they
  do not carry their own.
- Preview Environments no longer fail to start when targetting a workload
  containing multiple containers that expose the same port.

## 3.174.0 - 2026-06-24


### Changed

- Azure Service Bus queue splitting now includes Azure's response body in its
  REST errors and logs failed entity operations, so a failure like a missing
  topic is debuggable. A `NotFound` while creating the operator's ingest
  subscription is now reported as a clear "topic not found" message that points
  at the topic name and the Service Bus namespace to check, instead of a bare
  "resource not found" on an internal subscription name.

## 3.173.0 - 2026-06-24


### Added

- Multi-cluster queue splitting now handles the
  `operator.metalbear.co/skip-mc-sync` label on `MirrordSplitConfig` and
  `MirrordPropertyList`. When set to `true`, the operator does not broadcast
  that resource from the primary to the remote clusters, so users who deploy
  these CRDs to every cluster themselves.


### Fixed

- Fixed a batch of adoption dashboard scoping and edge-case issues: the header
  counts (engineers / services / teams) now reflect the selected scope instead
  of always showing company totals; the funnel's "vs company average"
  comparison now appears when scoping to a business unit, not only a single
  team; the active-users trend now plots zero-activity days instead of dropping
  them and can no longer read above 100%; the service list no longer shows an
  empty page after filtering; the heatmap shows a clear message when a scope
  has no teams; and the user-classification tooltips were corrected, with
  "going cold" alerts now also flagging long-abandoned teams.
- Fixed the adoption dashboard's team comparison chart collapsing back to the
  top-level group view when you scoped to a single team. Scoping to a leaf team
  now keeps the chart at its parent level (e.g. "Teams in Engineering") with
  the selected team outlined, while the rest of the page scopes to that team.
  The scope filter also no longer shows an empty "No options" dropdown once you
  reach a team with no sub-groups.
- Queue splitting `drainTimeout` works as follows: absent value waits
  indefinitely for the fallback queues to drain, and `0` tears down immediately
  so the workload env patch reverts as soon as no sessions remain.

## 3.172.0 - 2026-06-23


### Added

- `GCP Pub/Sub` queue splitting now  `ack_deadline_seconds`,
  `message_retention_seconds`, and `expiration_seconds` keys from a queue's
  `queueConfig` `MirrordPropertyList`, letting you configure the temporary
  subscriptions.

## 3.171.0 - 2026-06-22


### Changed

- The adoption dashboard's trend chart now reflects the selected scope:
  filtering to a team (or any group) shows that group's "% active over time"
  instead of the org-wide series.


### Fixed

- Azure Service Bus queue splitting now authenticates with the operator pod's
  Azure Workload Identity when the property list sets only
  `fully_qualified_namespace`.

## 3.170.0 - 2026-06-19


### Added

- Add `/events` endpoint for `mirrord subscribe` (only HTTP and azure events
  supported).
- Added a `url` property to the RabbitMQ `MirrordPropertyList`, allowing
  connection details (host, port, vhost, username, password, scheme, SASL
  mechanism) to be supplied as a single AMQP URI. Individually set properties
  still take precedence over values parsed from the URL.
- Added a deployment-level option to rewrite how user identifiers are displayed
  on the utilization dashboard (for example, stripping an identity-provider
  prefix such as `keycloak:`), configured via the chart rather than in-app, and
  stopped surfacing raw identifiers (such as certificate fingerprints) next to
  resolved user names.
- Added configurable `pg_dump` and `mysqldump` arguments for PostgreSQL and
  MySQL database branches.


### Changed

- Migrating `Kafka` queue splitting to the unified `operator-queue-splitting`
  crate and `CRDs`.
- Migrating `RabbitMQ` queue splitting to the unified
  `operator-queue-splitting` crate and `CRDs`.
- mirrord admin dashboard: addressed product review of the adoption view —
  consistent active-left bucket order across both charts, swapped the
  distribution and per-group sections, moved bucket definitions into hover
  tooltips with a compact legend, consistent section title at any hierarchy
  depth, and clearer wording on the current-totals note.
- mirrord admin dashboard: group types in the directory upload are now
  free-form labels. The dashboard derives the hierarchy from the uploaded
  relationships and shows each org their own vocabulary instead of the
  previously fixed bu / cio_domain / team set.


### Fixed

- Fix edge case where old active `CRDs` with the `*` selctor were not migrated
  correctly.
- Fixed PostgreSQL branch creation failing when the source schema references
  roles missing on the branch. The source roles are now recreated as empty
  placeholders before the schema is restored.
- mirrord admin dashboard: fixed the directory join diagnostic suggesting
  display names instead of kubernetes usernames, added template downloads to
  the adoption onboarding checklist, clarified team-scoped engineer stats on
  service views, and several small copy and accessibility fixes.

## 3.169.0 - 2026-06-16


### Added

- Added a `valuePattern` field to queue splitting `appConfig` references.


### Changed

- GCP Pub/Sub errors now include the attempted operation and target resource,
  so permission failures report which call was denied instead of a generic
  `PERMISSION_DENIED`.
- Migrating `SQS` to the unified `CRDs` and unfiiying more logic between queue
  splitting services.
- Utilization dashboard's SAML proxy now uses an image from
  ghcr.io/metalbear.co.
- mirrord admin dashboard: the adoption view is now off by default and opt-in
  via the `dashboard.adoptionEnabled` chart value (it requires the Postgres
  backend). When off, the Adoption tab and its directory/service-ownership
  upload sections in Settings are hidden, so deployments on other backends no
  longer surface adoption UI that only returns errors. The frontend learns
  whether the feature is on via a new GET /api/v1/dashboard/config endpoint.


### Fixed

- Fixed two HTTP 500s in the utilization report (GET /api/v1/reports/usage):
  one when a user had mirrord sessions with no recorded duration (null
  aggregate), and one when the selected time range had equal start and end
  (division by zero). The per-user query now counts all sessions, treats
  missing durations as zero time, and guards the daily-average division. Also
  replaced the dev-only "kubectl proxy" error hint shown when the dashboard
  fails to load.

## 3.168.0 - 2026-06-14


### Added

- Add `POST /v1/dashboard/directory` to upload a directory snapshot, returning
  an import report with per-reference skip reasons.
- Add support for `Redis Pub/Sub`.
- Add support for redis with `location: remote`.
- Add the adoption tab to the admin dashboard: org tree scoping, per-group
  adoption funnel, trend, team heatmap, champions, and per-service usage, all
  driven by the directory and operator-session data.
- Added an option to specify a fallback string for the Kafka topic name when
  the expected environment variable does not exist in the workload.
- Added support for splitting [Temporal](https://temporal.io/) task queues
  (experimental/unstable).
- Temporal queue splitting can now filter on headers, search attributes, memo,
  and input for both activity and workflow tasks. `jq_filter` runs against a
  decoded task document exposing these fields (input is under `.input`, and a
  `task_type` field marks `activity` vs `workflow`), and `message_filter`
  supports `header.<name>` and search attribute keys.
- The license server now supports AWS IAM authentication for RDS database
  connections, enabled via the `DATABASE_AWS_RDS_AUTH` environment variable
  (`.Values.database.auth.awsIam=true` via Helm).
- mirrord-license-server chart: optional Cloud SQL Auth Proxy sidecar
  (`database.cloudSqlProxy`) for connecting to a GCP Cloud SQL Postgres
  instance with IAM authentication.


### Fixed

- Fix path for `temporal` emulator for `mc`.
- Fixed an issue where the operator was not able to run queue splitting with
  Kafka clusters configured to use namespace-local broker names.

## 3.167.0 - 2026-06-11


### Added

- A new `mirrord-operator-ci` role has been added, which can be used to manage
  permissions for machine sessions (e.g: `mirrord ci` and `mirrord preview`) in
  CI runners.
- Add an "Export all data" action under Settings in the admin dashboard that
  downloads the full license-server history as a ZIP of CSV files: usage
  metrics, users, targets, session activity, CI, friction action items,
  operator errors, trends, and the adoption directory.
- Added `tls.useExistingSecret` to the operator Helm chart, which mounts the
  secret named by `tls.secret` without the chart creating it (e.g. when it's
  provisioned by an ExternalSecret).
- Azure Service Bus topic queue splitting now uses native Service Bus
  subscription rules, so topics are split without creating a temporary topic..
- DB Branching with PostgreSQL now supports copying data from PostgreSQL
  database over cloud-sql-proxy
- PostgreSQL database branching now supports source instances reached through a
  Cloud SQL Auth Proxy sidecar: when the target pod runs the proxy and
  `gcp_cloud_sql` IAM auth is configured, the branch init container starts its
  own proxy so it can load data from the instance. The init proxy inherits the
  target proxy's private-IP setting, so private-only instances work as well.
- Preview Environments now fail to start when the deployed pods or their
  containers fail, crash or otherwise raise an error, such as failing to pull
  the image, instead of silently succeeding to create the session without
  reporting that something went wrong.
- The admin dashboard now surfaces adoption friction. Connection attempts the
  operator refuses (policy denials, missing or unauthorized targets, disabled
  features, license errors, ...) are reported as ranked action items showing
  the reason, the specific policy/feature/target, and how many distinct users
  each one blocks, so an admin can see exactly what to fix to help their team
  adopt.
- The operator Helm chart now supports `agent.extraEnv` for adding environment
  variables to agent pods.


### Fixed

- Fixed OpenShift SCC template using hardcoded namespace and service account
  name instead of Helm release values, causing agent pods to be rejected by SCC
  when the operator is installed in a namespace other than "mirrord" or with a
  custom service account name.
- Fixed a postgres query failure when getting active CI sessions.
- Fixed the admin dashboard All Time Metrics table showing a user as `unknown`
  when their sessions carried no client username; it now falls back to the
  user's Kubernetes identity instead of letting the `unknown` placeholder mask
  it.
- Fixed the dashboard SAML proxy not forwarding the authenticated user to the
  license server: `X-Remote-User` was sourced from `REMOTE_USER`, which
  `mod_auth_mellon` does not expose as a CGI env var, so the header was never
  set and the dashboard could not load any data after a successful SAML login.
  It is now sourced from the `MELLON_NAME_ID` env var the module does export.
- When doing Kafka splitting set `min.insync.replicas=1` on created ephemeral
  topic.
- `MirrordKafkaTopicsConsumer` now requires exactly one of `groupIdSources` or
  `applicationIdSources` to be set, returning a validation error instead of an
  internal server error when both are absent.

## 3.166.0 - 2026-06-03


### Added

- Added an option to migrate the data from local sqlite to postgress.
- Include the client's mirrord CLI version in the Session Start functional log.
- Preview environments can now control the number of pod replicas in a session
  through the new `feature.preview.replicas` option.


### Fixed

- Fixed `value_pattern` regex not being applied when the init container
  connects to the source database.
- Kafka splitting no longer stops forwarding messages between sessions. The
  forwarder stays subscribed as long as the split is alive.

## 3.165.0 - 2026-05-31


### Added

- Added support for seqpacket outgoing connections.
- Added support for using an existing ServiceAccount in the mirrord Operator
  Helm chart.
- Preview environments now can be temporarily "paused" by a local `mirrord
  exec` session configured to use the same target + key as the preview session.
  While the local session is active incoming traffic won't be directed torwards
  the preview session and the preview pod won't exist, so no outgoing traffic
  is produced either. When the local session ends, the preview environment is
  automatically unpaused.
- Preview environments now survive operator restarts, means that your active
  preview sessions will survive operator upgrades. Note that the session's TTL
  is still respected even across restarts.


### Changed

- Env var to control accepting client certs so you can ignore certs when
  stealing TLS traffic.


### Fixed

- Fixed a transient error during queue splitting where patched resource owner
  reference update error would cause the split to not work.
- Reduced the log noise produced by the preview environment seat controller on
  `preview stop` command.

## 3.164.0 - 2026-05-27


### Added

- Adds support for optional parsing of S3 event notifications in SQS/SNS
  messages. S3 object metadata is exposed to jq filters via S3Metadata.


### Fixed

- Branch database pods now always use a static mock password instead of the
  source database password.
- Fixed branch pod password mismatch when password source is a Secret without
  `env_var_name`.
- GCP Pub/Sub queue splitting now copies source subscription and topic settings
  onto temporary resources instead of using Pub/Sub defaults.
- On licenses using `KubernetesUser` seat tracking, copy-target and
  multi-cluster sessions now consume seats by k8s username, matching regular
  sessions. Previously these paths keyed seats on the client certificate, so a
  single user across ephemeral containers or multiple machines consumed
  multiple seats and reported as multiple users in analytics.

## 3.163.0 - 2026-05-22


### Added

- Added support to license-server with multiple replicas. (Including support
  for postgres database)
- Added total count and session duration metrics for CI and preview.
- Preview environments are now resilient to pod crashes and evictions.
- Preview environments now support mounting user-supplied files in the preview
  pod via a new `spec.config_mounts` field on `PreviewSession`.


### Changed

- Preview sessions are now deleted automatically when their TTL expires, and
  failed sessions are cleaned up automatically after the retention window
  configured by `operator.preview.cleanupAfterMins` in the chart configuration.
  Alongside this change, `mirrord preview status` now only shows active
  sessions by default, and a new `--failed` flag lets you inspect failed
  sessions that haven't been cleaned up yet.


### Fixed

- Fixed an issue where the operator was printing bogus error logs related to
  listing PreviewSession resources.
- Kafka splitting no longer fails with `MessageSizeTooLarge` when the original
  topic has a `max.message.bytes` limit above 1 MB. The forwarder producer's
  client-side cap is lifted, and ephemeral (fallback and session) topics now
  inherit `max.message.bytes` from the original topic.

## 3.162.0 - 2026-05-19


### Added

- Add `iam` auth for `mysql`.
- Add support for unified queue splitting `azure` + `gcp` for preview env.
- Added `authType: aks` for multi-cluster authentication using Azure Workload
  Identity. The operator can now authenticate to remote `AKS` clusters.


### Fixed

- Fixed db branching session env overrides when all connection params use
  literal values or secret sources. The overrides incorrectly returned the
  source database credentials instead of the branch pod's connection details,
  causing the app to connect to the source database instead of the branch.

## 3.161.0 - 2026-05-16


### Added

- Add support for `Azure Servicebus` queue splitting.
- The operator now listens on IPv6 by default for both the kube API/webhook
  port and the Prometheus metrics endpoint, with an automatic IPv4 fallback
  when the primary bind fails. Configurable via `OPERATOR_FALLBACK_ADDR` and
  `OPERATOR_METRICS_FALLBACK_ADDR`.


### Changed

- Add the max concurrent CI session count within a time frame to the license
  server usage report.
- Changes how we display the user name from `identifier` (an id like
  `jx73h371ha9`) to `client_username` (`meowjesty`, when this name is
  available).


### Fixed

- Added missing `branchcredentials` create permission to the
  `mirrord-operator-user` ClusterRole.
- Check if the ci finalizer has been removed before logging the ci_controller
  cleanup BUG message.
- Fixed a bug where the configured keepalive period of unused mirrord-agents
  was not respected.

## 3.160.0 - 2026-05-11


### Security

- Set container-level security contexts for the operator Deployment to run as
  non-root and drop all Linux capabilities.


### Changed

- Update `injectSessionKeyHeader` doc comment to mention HTTP responses and SQS
  messages.


### Fixed

- Dashboard now respects the license seat tracking mode when displaying user
  identifiers, instead of always preferring the Kubernetes username.

## 3.159.0 - 2026-05-10


### Added

- Surface preview environments alongside normal sessions in
  `MirrordOperator.status.sessions` so existing clients (`mirrord ls`, `mirrord
  ui`, browser extension) list them without a separate code path.


### Fixed

- Fixed URL path formatting in MetalBear API client.
- Kafka splitting issue with multiple sessions split the same topics.
- The `APIService` no longer flips to `FailedDiscoveryCheck` after the
  cluster's front-proxy `CA` rotates. The operator now reloads its `TLS` client
  verifier when `kube-system/extension-apiserver-authentication` changes.
- kafka auth on MSK/AWS with pod identity failing after some time

## 3.158.0 - 2026-04-30


### Added

- Added support for GCP Pub Sub.
- Support for single cluster sessions in Multi Cluster.


### Changed

- Cluster-wide Secret permissions for db branching are now gated behind
  `operator.dbBranchingLiteralCredentials` (defaults to `true`).


### Fixed

- Fixed `mirrord dump` failing in multi-cluster setups with 2+ workload
  clusters due to duplicate protocol responses from the multi-cluster router.
- Fixed queue splitting timeout on StatefulSet targets when `IsolatePods`
  restart strategy is enabled. StatefulSets now always use the `Standard`
  restart strategy, since `IsolatePods` relies on orphaning pods from their
  ReplicaSet, which does not apply to StatefulSets.
- Update RMQ splitting logic so if there are 2 entries with the same name but
  different cluster then both clusters will have a split queue and forwarder
  up.
- When splitting multiple Kafka topics on the same workload, the target pod now
  restarts only once instead of once per topic. All topics share a single
  `MirrordClusterWorkloadPatchRequest`.
- kafka ignore transient auth errors

## 3.157.2 - 2026-04-28

No significant changes.


## 3.157.1 - 2026-04-24

No significant changes.


## 3.157.0 - 2026-04-24


### Added

- Support for composite environment variables (with value_pattern regex) and
  multi source connection parameters in db branching.
- Support for pure value credentials in db branching.


### Fixed

- DB branch credentials from a literal value or Secret reference now override
  the local env vars correctly, even when the target pod does not set them.
- Leftover sessions for clusters that do not exist in the registry no longer
  crash the operator during cleanup.

## 3.156.0 - 2026-04-19


### Changed

- Bump mirrord version to 2.203.1
- Removed the 15 minute MAX limit on database branch `ttl_secs`.

## 3.155.0 - 2026-04-16


### Changed

- Adapt text of operator to use mirrord sessions
- Preview environments now ignore the config option
  `feature.network.incoming.http_filter.ports` to prevent accidentally stealing
  traffic without a filter. This means that all HTTP filters now
  unconditionally apply to all intercepted ports.
- Replaced the purple accent line under the operator dashboard's AppBar with a
  subtle top highlight and a theme-appropriate bottom border, matching the
  direction in the session monitor.


### Fixed

- Fixed MySQL branch database init failing on older MySQL images (e.g. 5.7) by
  building `mysql-branch-init` against glibc 2.17.
- Fixed SQS splitting in multi-cluster failing when the queue filter uses a
  wildcard (`*`).
- Fixed bogus error logs printed when preview environments are not disabled.

## 3.154.0 - 2026-04-09


### Changed

- Preview environments no longer override the labels/annotations from the
  target's pod spec.
  As a side effect of this change, pods created by preview environments will
  never be in the "Ready" state, this is intentional.
- mirrord-agent pods and ephemeral container specs now use both `command` and
  `args` instead of just `command`. This is to enable allowlisting with
  [WorkloadAllowlists](https://docs.cloud.google.com/kubernetes-engine/docs/reference/crds/workloadallowlist).

## 3.153.0 - 2026-04-07


### Added

- Branch database status now includes the created pod name.
- Preview env support for Multi Cluster.


### Fixed

- ArgoCD does not like empty array values so we remove them when generating the
  schema.
- Preview environments can now target StatefulSets that contain `volumeMount`s
  in their spec.
- Removed default values in chart templates that makes ArgoCD sync failure
- Value in helm chart of tls.apiService.insecureSkipTLSVerify can cause
  perpetual diff in ArgoCD sync fixed
- some Helm compatability issues resolved

## 3.152.0 - 2026-03-31


### Added

- Added Support for RabbitMQ splitting. This includes new `queueType` for
  `MirrordWorkloadQueueRegistry` resource and new `MirrordPropertyList`
  resource to save connection and queue properties.


## 3.151.2 - 2026-03-29

No significant changes.


## 3.151.1 - 2026-03-29

No significant changes.


## 3.151.0 - 2026-03-28


### Added

- Added operator errors reporting. Error events retention period can be
  configured with `.server.retention.operatorErrors` (defaults to 30 days).
  Error reports are accessible at  `/api/v1/reports/errors`.
- Preview environments now support DB branching and queue splitting.
- Preview environments now support `feature.network.incoming.ignore_ports`.
- Preview environments now support environment variable manipulation
  (`feature.env`).
- Support for Copy Target for Multi Cluster.


### Changed

- OpenAPI schema is generated once and serves an etag to allow caching
- Removed API group and resource pairs that don't exist from cluster role
  template.


### Fixed

- Fixed a minor issue where `license.key` is read for CI counting purpose even
  for regular sessions.
- Fixed incorrect YAML indentation for extraVolumes in the mirrord-operator
  deployment template.
- Fixed protobuf openapi endpoint failing due to schema change introduced.


## 3.150.0 - 2026-03-26


### Added

- Operator now sends agent spawn errors in telemetry.
- Support setting labels/annotations on preview pods using
  operator.preview.labels and operator.preview.annotations in the chart.


## 3.149.0 - 2026-03-21


### Added

- Dashboard tables now have resizable columns using @metalbear/ui.
- Add support for JQ-powered header filters
- Preview environment's usage is now collected through our telemetry system
- Preview environments now respect the cluster's incoming traffic policies.
- Session keys will now be injected into HTTP responses as well (in addition to
  requests).


### Changed

- Add mirrord for ci when license-server is not set up, by using the metalbear
  backend.
- Added a CI flag in operator session event to differentiate regular sessions
  from CI sessions. As a result, CI runners who are identified by
  MIRRORD_CI_API_KEY will not be counted as active users.
- In SQS, the session key header will now be called `mirrord-key` (instead of
  `X-Mirrord-Key`) to match injected header names in regular HTTP
  requests/responses and HTTP conventions.
- Preview environment's incoming traffic router is now more robust, reutilizing
  mirrord's existing `intproxy` logic instead of reimplementing it from
  scratch.


### Fixed

- Fixed detection of message attributes in FIFO SNS envelopes.


## 3.148.2 - 2026-03-10


### Fixed

- Fixed issues with Kafka splitting using the librdkafka client.

## 3.148.1 - 2026-03-10


### Fixed

- MySQL branch init fails when tables have foreign key dependencies.

## 3.148.0 - 2026-03-09


### Added

- Added integration with the Java Kafka sidecar.

## 3.147.0 - 2026-03-05


### Changed

- Make db branching type to be optional, now it always checks for env and
  env_from.


### Fixed

- Fix env_from for db params.
- Fixed some bogus warning and error logs.

## 3.146.0 - 2026-03-04


### Added

- SQS splitting now supports message attribute injection using the existing key
  feature.


## 3.145.0 - 2026-03-02


### Added

- You can now update the configuration and/or image of an existing preview
  environment session by re-running `preview start` with the same key, target,
  image registry and image repository.
- The `feature.preview.ttl_mins`/`--ttl` setting for preview environments now
  accepts the `"infinite"` string value, which makes the session live
  indefinitely until being manually stopped.


### Fixed

- Fixed an issue where session message processing could get stuck, leaving 
  a persistent port lock that could not be released without restarting 
  the mirrord operator.


## 3.144.0 - 2026-02-26


### Added

- Support for jq filters for SQS splitting.


### Changed

- Provide better guidance on what to do on port lock conflict


## 3.143.1 - 2026-02-24


### Fixed

- Fixed a issue where operator telemetry sender strip license server address.
- Fixed preview environment's "request was dropped" error when intercepting
  incoming traffic.

## 3.143.0 - 2026-02-24


### Added

- Add multi cluster session to the CLI status.
- The `mirrord preview status` command will now show the remaining TTL of each
  preview environment session.


### Fixed

- Update reqwest dependency - should solve trusting custom TLS if user provides


## 3.142.0 - 2026-02-19


### Added

- Added more `debug` and `warn` logs when resolving librdkafka configuration
  for Kafka splitting.
- Added operator admin dashboard for visualizing utilization metrics.
- DB Branching pods limits are now configurable. Aligned all limits to be same
  for all db branching pods as baseline.
- Added feature for injecting `Mirrord-Session-Key` headers into HTTP requests.
- mirrord now supports "Preview Environments" - a new type of mirrord session
  that lives directly in the cluster and can be shared with other users.


### Changed

- Lowered log level for `TooManyRequests` errors originating from Kubernetes
  watch streams.
  Such errors are quite common at operator startup.
- Use proper LicenseKey rather than license hash for ci routes.


### Fixed

- When targeting a StatefulSet with `copy_target`, the copy will now correctly
  mount volumes from PersistentVolumeClaims, fixing failed Pod creation.


## 3.141.0 - 2026-02-16


### Added

- Added `format=json` option to `GET /api/v1/reports/usage` endpoint for admin
  dashboard metrics.
- Operator will now suspend flux resources when there's an active workload
  patch that rescales its target.


### Fixed

- Child session can become stale and never cleaned when using multi cluster.
- Multi Cluster sessions were never cleaned when they Fail.
- Single cluster session was always checking for parent session before it was
  created.


## 3.140.1 - 2026-02-12


### Fixed

- Changed duration key to `session_duration` in Session End log as documented.
- Fixed bogus warning on OTEL propagation.
- Reduced per-session memory usage.
- Added IAM auth for Multi Cluster.


## 3.140.0 - 2026-02-09

No significant changes.


## Added

- Support for new multi-cluster sessions.


## 3.139.0 - 2026-02-06


### Changed

- Add concurrent ci sessions count to `mirrord operator status`.
- operator now emits as user_id the hashed k8s user (k8s user + salt of org id)
  to analytics


### Fixed

- Fixed an issue that json log config flag is ignored.
- Fixed an issue where the operator was using wrong images for branch pod init
  containers.


## 3.138.0 - 2026-01-30


### Added

- Added agent metrics (currently only for bypassed requests) to the operator
  metrics.
- The operator now propagates OTel context (`baggage`, `traceparent` headers)
  in http requests. Also, traces and logs can now be exported to URLs given in the 
  operator environment (`OTLP_LOGS_URL`, `OTLP_TRACES_URL`).


### Changed

- SQS error logs that originate in AWS SQS service errors now include the
  original error.

## 3.137.0 - 2026-01-23


### Added

- Add support for db branches IAM.
- Added CI cert verification bypass feature in operator status feature list.
- Db Branching support for MongoDB.
- SQS splitting sessions are now recovered transparently, without restarting
  the target workload again.


### Fixed

- Added test that checks scaledown feature of `copy_target`
- Changed leader election logic to drop leadership only after all background
  tasks are done.
- Fixed potential database corruption at license server shutdown.
- Outgoing network connections will now only request reverse DNS lookups to the
  agent when the user has configured hostname-based outgoing network policies.
  This prevents reverse DNS lookup failures from spamming the logs when they
  aren't even required in the first place.
- Reduced log spam from `operator_session::ci_controller`.


## 3.136.0 - 2026-01-13


### Changed

- Allow bypassing user credentials check when the session is started from
  mirrord ci start.


### Fixed

- Fixed `Session` verbs exposed in operator's `APIResourceList` - replaced
  `list` with `deletecollection`.
- Fixed an issue where `kubectl get v1.operator.metalbear.co.targets` could
  hang indefinitely in some Kubernetes setups.
- Fixed staled copy target state cleanup.


## 3.135.1 - 2026-01-06

No significant changes.

## 3.135.0 - 2026-01-06


### Added

- Support for limiting outgoing connections from mirrord sessions using a
  kubernetes policy has been added to the operator.
- We now log a warning every time a license with an expired issuer is loaded.


## 3.134.0 - 2025-12-24


### Added

- Added `envFrom` as a new type of connection source in DB branching.


### Changed

- Enable iptables cleanup on startup by default (instead of erroring out if
  there are leftover rules).


### Fixed

- Fixed an issue with operator's APIService availability with multiple
  replicas.


## 3.133.0 - 2025-12-21


### Added

- Added the `CiController` to the operator (handles mirrord sessions started
  with mirrord ci start). Also added ci session handling to the backend
  (license-server sql now has a new table for bookkeeping of mirrord sessions
  started from ci, and routes that interact with this table).


### Fixed

- fix openapi v2/v3 spec leading to terraform failing


## 3.132.1 - 2025-12-10


### Fixed

- The docker image will now correctly print the license upon startup

## 3.132.0 - 2025-12-10


### Added

- Added security context config for agent pod.
  [#agent-config.security-context](https://github.com/metalbear-co/operator/issues/agent-config.security-context)
- SQS splitting sessions can now be recovered and resumed after operator
  restart.
- Support for the protocol messages introduced in the newest mirrord version
  has been added, which enable using the `ftruncate` and `futimens` libc functions.

### Fixed

- Ignore `fchown` and `fchmod` requests from the layer for security reasons.
- SQS messages were filtered wrong when the body was JSON and SNS support was
  enabled.


## 3.131.0 - 2025-12-04


### Added

- Added PostgreSQL branching.
- Added a functional log in license server after each session ends.


### Changed

- Changed operator image to be distroless.
- The operator now always uses mutating webhooks for patching targets.


### Fixed

- Fixed a bug where operator was reconciling unused `MirrordClusterSession`s
  too rarely.


## 3.130.0 - 2025-11-19


### Added

- The user report generated by the `/v1/reports/usage` endpoint can now be
  aggregated by a custom key, specified by the new `primary_key` parameter.
  Check the
  [docs](https://metalbear.com/mirrord/docs/managing-mirrord/license-server#getting-a-utilisation-report-from-the-license-server)
  to learn more.


## 3.129.2 - 2025-11-13


### Added

- Added readiness probe in MySQL branch pod.


## 3.129.1 - 2025-11-05


### Fixed

- Fixed a bug where the operator was overloading the Kubernetes API server with
  PATCH requests for `MirrordClusterSessions`.


## 3.129.0 - 2025-10-29


### Added

- Added multiple data copy modes for bootstrapping a MySQL branch.


### Fixed

- Fixed a bug in the `scaledown` feature.
- Operator status not showing data for SQS split queues.


## 3.128.0 - 2025-10-21


### Added

- Added Kafka splitting info to the operator status.


### Changed

- API calls to MetalBear's servers (e.g: fetching the operator's license) now
  have a timeout, avoiding infinite hangs when the requests can't complete
  because of network settings.
- Improved logs for lingering temporary SQS queues.
- Updated the SQS empty-queue check, according to the SQS docs.


### Fixed

- Fixed a bogus error log related to `SingleWatchTask`.


## 3.127.1 - 2025-10-09


### Changed

- Improved pod stability check done during the `isolatePods` restart. Statuses
  of pod's containers are now taken into account.


## 3.127.0 - 2025-10-06


### Removed

- Removed the legacy method of exposing user session statistics with the
  `mirrordoperatoruser` resource.
  Usage can be tracked with the license server.


### Added

- Added a warning when an agent is slow to spawn (taking longer than 5
  seconds).


### Changed

- Adjusted log levels for various reconcilation logs produced by the operator.
- Changed the way how the operator creates empty MySQL database if
  a database name is given by the user. The operator now spawns the
  branch DB pod with a init container which creates the empty database.
  The new approach works around potential network policy that limits
  cross-namespace connections.


### Fixed

- Fix `OperatorSessionInfo::hostname` to return the actual hostname.


## 3.126.0 - 2025-09-16


### Added

- Added support for using an HTTP filter in traffic mirroring.


### Changed

- Create an empty database using the name in db brnaching configuration.
- `MirrordSqsSession` resources now have 4 random letters in their name.


### Fixed

- Fixed an issue where the operator was not detecting conflicts between
  identical `any_of` HTTP filters.
- `MirrordSqsSession` resources that failed to start were not being deleted.


## 3.125.0 - 2025-09-11


### Added

- Add option to disable waiting for patched pods when starting queue splitting
  sessions.

  A new global operator configuration option
  `queue_splitting_wait_for_ready_target` has been added to control whether the
  operator waits for patched pods to become ready when starting Kafka/SQS
  splitting sessions. This option defaults to `true` (maintaining existing
  behavior) but can be set to `false` to speed up session start time in
  environments where pod readiness waiting is not necessary or causes delays
  due to cluster conditions.

  Configuration:
  - Environment variable: `OPERATOR_QUEUE_SPLITTING_WAIT_FOR_READY_TARGET`
  - Command line flag: `--queue-splitting-wait-for-ready-target`
  - Default: `true` (waits for ready pods)
- Report SQS splitting metrics to prometheus.
- The license server now logs the loaded license at startup.


### Changed

- Changed MySQL database branch's maximum TTL to 15 minutes.


### Fixed

- Fixed a bogus error log related to the `TargetWatch` task.
- Fixed a bug in the ArgoCD Rollout restart logic.
- Improved the formatting for license server usage reports, including tab names
  and number display formats.


## 3.124.0 - 2025-09-02


### Added

- Add mysql branch database CR controller and support for using mysql branches
  in connections to targets and copy targets.
- Created an endpoint at `/api/v1/reports/usage` in the license server to
  provide mirrord usage reports in .xlsx format.
- This version of the operator respects the new `workloadRestartTimeout` field
  in `MirrordWorkloadQueueRegistry`, that controls the timeout for the target
  workload to restart on the first SQS session start of a target.


### Fixed

- Fixed a bug where SQS sessions were failing with a `background task
  responsible for target monitoring is dead` error.
- Fixed a bug where sessions were sometimes failing with a port lock conflict
  after reconnecting to the operator.


## 3.123.1 - 2025-09-01


### Changed

- Removed the session ID from labels of Prometheus counters.


### Fixed

- Fixed a compatability issue with openapi v2 for operator CRDs.


## 3.123.0 - 2025-08-27


### Changed

- When the operator fails to find any applicable
  `MirrordWorkloadQueueRegistry`, the returned error contains names of all
  registries found in the session namespace.


### Fixed

- Fixed labels and buckets of the `mirrord_operator_ping_latency` Prometheus
  metric.


## 3.122.0 - 2025-08-22


### Added

- Added rtt metrics (prometheus) for checking mirrord and operator latency.
- Add metrics for stolen connections and stolen requests.
- Added `OPERATOR_SQS_SPLITTING_LINGER_TIMEOUT` configuration option,
  that allows for controlling how long (in millis) SQS splits can be kept alive
  when there are no more SQS sessions,
  but the are unconsumed unfiltered messages.


### Fixed

- Fixed a bug where the operator was not handling stolen TLS messages
  correctly.
- The operator now returns more descriptive errors when it fails to spawn pod
  agents.

## 3.121.0 - 2025-08-13


### Added

- Added support for blocking `scale_down` when using `copy_target`.

## 3.120.0 - 2025-08-08


### Added

- Ignore configured containers and init containers when using the `copy_target`
  feature.

## 3.119.2 - 2025-08-06


### Changed

- Bumped mirrord dependencies version. Default mirrord-agent version is now 3.156.0.


## 3.119.1 - 2025-07-29


### Changed

- The operator now sends telemetry data to MetalBear's analytics server even if a license server is configured
  (unless telemetry is disabled).


### Fixed

- Fixed a bug in the `isolatePods` restart strategy.


## 3.119.0 - 2025-07-29


### Added

- Added support for fetching license files from Google Secret Manager
  (operator and license server).
- Added an option to configure max interval between actions taken during an
  `isolatePods` restart, with a default value of 60 seconds.
  This allows the restart to always make progress, even in case of
  frequent/persistent pod failures.
- Added support for Kafka splitting with MSK.


### Changed

- Workflow dispatched from mirrord triggers operator e2e tests and waits for it
  to finish.
- All errors from failed SQS operations now contain the name or URL of the
  queue.


### Fixed

- Fixed an issue where the operator was prematurely deleting SQS main output
  queues, failing pods in the target workload after the end of the session.


## 3.118.1 - 2025-07-22


### Added

- Added more informative logs to the code that calls MetalBear API.


### Fixed

- Improved SQS splitting code to remove the transient "registry is dirty" error
  that was occasionally failing SQS sessions' startup.


## 3.118.0 - 2025-07-16


### Added

- Added a timeout when waiting for target pods with patched environment (SQS
  session startup).
- Added support for filtering SNS messages by `Number` message attributes.


### Fixed

- Fixed a bug in the `isolatePods` restart strategy related to Argo Rollouts
  `rollouts-pod-template-hash` label.


## 3.117.0 - 2025-07-09


### Added

- Added a custom workload restart `IsolatePods` strategy, that can be enabled
  with `OPERATOR_ISOLATE_PODS_RESTART=true`.
  With this strategy, the operator will restart patched workloads by isolating
  workload pods from their replica set one by one.
  The new strategy can be used with mutating webhooks.
- Added support for selecting SQS queues environment variables with regular
  expressions.
- Added support for specifying a catch-all queue id (specified as `*` queue id)
  to SQS queue splitting. Only for SQS splits currently.

  ```json5
  {
        "split_queues": {
            // * means all queues under this target
            "*": {
                "queue_type": "SQS",
                "message_filter": {
                    "x-pg-tenant": "Aviram"
                }
            }
        }
  }
  ```
- Added support for using queue `fallback_name` in the MirrordWorkloadQueueRegistry.
  If source variables doesn't exist, fallback to that name.


### Changed

- Added validation when running license-gen to generate a new license (now we
  check for a bunch of things that would result in errors or warnings in the
  operator).
- Improved errors and warnings produced by the SQS splitting code.
- Validate a couple more things in license-gen command to avoid invalid license
  being created.


### Fixed

- Fixed issues with mirrord sessions using both the copy target and and the SQS
  splitting features.
- Improved how the operator handles client requests when no mirrord-agent is
  alive for the given session.


## 3.116.2 - 2025-07-01


### Changed

- The operator now prepares and creates copied pods in the background,
  returning an early success response from the create handler. The progress of
  the copied target is exposed in the resource status.

## 3.116.1 - 2025-06-24


### Added

- Add the default agent image version that the operator will use as a label.


### Changed

- Change incorrect license key behavior to not print the used key.
- When attempting to report metrics to Jira, levels of log messages emitted on
  failure are now improved.


## 3.116.0 - 2025-06-17


### Added

- Add session duration reporting when a session ends if a Jira webhook URL has
  been configured.
- Support for getting SQS queue names/urls from env vars that originate in
  config maps.


### Changed

- Update error and code comments about namespaced profile.


## 3.115.0 - 2025-06-10


### Changed

- Bump operator `mirrord` version to `3.144.0`.


### Fixed

- The operator now exits without unnecessary delay when it receives SIGTERM.

## 3.114.2 - 2025-06-09


### Changed

- Change `active_users` field in "Max seat count reached!" log to number
  instead of slice.


## 3.114.1 - 2025-06-04


### Fixed

- Fix issue with scaling where a target pod can remain "unavailble" from
  operator's perspective even though the target has started and is available.


## 3.114.0 - 2025-05-28


### Added

- Add config `OPERATOR_KAFKA_SPLITTING_TOPIC_FORMAT` to control Kafka splitting
  topic names.
  with default value that results in same format as previous versions
  `mirrord-tmp-{{RANDOM}}{{FALLBACK}}{{ORIGINAL_TOPIC}}`


### Changed

- Change operator to always send telemetries when using license server while
  asserting it's not configured to be our endpoint
- The operator now returns 404 response when a requested copied pod is not
  found.

## 3.113.1 - 2025-05-16


### Fixed

- Fixed an issue where the operator was not exposing the OpenAPI V2 schema.

## 3.113.0 - 2025-05-14


### Added

- Add option to toggle our `/openapi/v2` with `OPERATOR_OPENAPI_V2_ENABLE`
  environment variable, this can be useful if there is some incopetability
  issue when operator is installed. (hashicorp's terraform module can
  experiance issues with openapi v2 enabled)

## 3.112.0 - 2025-05-12


### Added

- Add alternative tracking method for license seats where the kuberentes
  username will be the counter.


### Changed

- Renamed CRD `MirrordProfile` to `MirrordClusterProfile`.


## 3.111.0 - 2025-05-06


### Added

- `runAsUser` field in copy-target containers can be configured by operator
  admin.


### Changed

- Adds a reflector for caching mirrord policies.


### Fixed

- Fixed an issue were Kafka splitting sessions without copy target could fail
  on target readiness timeout.


## 3.110.0 - 2025-04-28


### Added

- Added `OPERATOR_LICENSE_KEY` and `OPERATOR_LICENSE_PATH` values to
  operator-license-server (equivalent to `LICENSE_KEY` and `LICENSE_PATH`)
- Added an option to configure TTL for idle Kafka splits.


### Changed

- SQS filters are now case insensitive by default.


### Fixed

- Stopping SQS queue splitters faster at the end of a splitting session.


## 3.109.1 - 2025-04-17


### Fixed

- Fixed a bug where agents were getting OOM killed due a to traffic redirection loop.


## 3.109.0 - 2025-04-15


### Added

- Add initial e2e tests for license-server.
- Add new flag named `OPERATOR_LICENSE_ALLOW_SEAT_OVERAGES` that allows
  enterpirse licenses to go past defined max seats (enabled by default)
- Added support for Kafka splitting without copying the session target.


### Changed

- Names of temporary Kafka topics created during Kafka splitting now end with
  the original topic name.
- Policies can now be applied to copy-targets (based on the original target).


### Fixed

- Kafka splitting sessions now fail early when the operator is unable to create
  temporary topics.
- Put rdkafka compilation behind a feature to fix CI cmake issue.
- More correct dates for fetch of active-users to use the "last billing date"
  as from date not just "last 30 days".
- The operator now correctly removes the `operator.metalbear.co/patched`
  annotation from target workloads that are no longer patched.


## 3.108.0 - 2025-03-29


### Added

- Support for passing queue URL instead of queue name for SQS queue splitting.
- The operator now enforces mirrord profile selection, based on
  `spec.requireProfile` and `spec.profileAllowlist` fields of mirrord policies.


### Fixed

- Fixed an issue where the operator was loosing connections to agents that were
  producing large quantities of messages.
- Reintroduce the openapi v2 endoint after fix verification.


## 3.107.2 - 2025-03-19


### Changed

- Disable `/openapi/v2` route due to critical breakage.


### Fixed

- Remove pod-template-hash from copied pod (fixes copy-target when targeting
  pods).

## 3.107.1 - 2025-03-17


### Fixed

- Fixed a bug where operator was not able to revert scaledown of Rollouts using
  `workloadRef`.
- Small fix to license-server telemetry endpoint.

## 3.107.0 - 2025-03-16


### Fixed

- Session Error status was not being set, and users got a copy-target timeout
  instead of the actual SQS error.
- Add support for `/openapi/v2` with addition of several fixes to the v3
  variant.
- Fix ArgoCD warning and potentially auto sync disable not working


## 3.106.1 - 2025-03-03


### Removed

- Removed per-pod `SubjectAccessReview`s done in the operator during multi-pod
  sessions.


## 3.106.0 - 2025-02-24


### Added

- Added support for filtered stealing of HTTPS requests.


### Fixed

- Added a 30 second timeout for fetching topics metadata from a Kafka cluster.
- Agent and copy-target pod controllers no longer print unnecessary warnings
  when deleting a pod fails with 404.

## 3.105.1 - 2025-02-19


### Fixed

- Fixed issues with Rollout targets without a label selector.


## 3.105.0 - 2025-02-06


### Added

- Added support for enforcing patterns on HTTP header filters.
- Added a configuration option to set the port on which the agents accept
  operator connections.
  The port number can be set with the `OPERATOR_AGENT_PORT` environment
  variable.
- Added support for Kubernetes ReplicaSet targets.


### Fixed

- Fixed a bug where the operator was not able to communicate with the agents
  over TLS.


## 3.104.2 - 2025-01-28


### Fixed

- Fixed how the operator negotiates `mirrord-protocol` version with the client
  during targeted sessions.
- `agent.privileged` no longer affects targetless agents' pods.

## 3.104.1 - 2025-01-27


### Added

- Operator now detects conflicts between port subscriptions with HTTP filters.
  A confict occurs when an active subscription uses an HTTP filter that matches
  a superset of requests matched by the HTTP filter used by the new
  subscription request.


### Fixed

- use correct mirrord dependencies

## 3.104.0 - 2025-01-27


### Added

- Support for `rmdir`, `statfs`, `unlink` and `unlinkat` file requests.
- Support for targeting a Kubernetes `Service`.


### Fixed

- Operator now performs a subject access review on each pod targeted in a user
  session.
- Operator now correctly sends session termination reason to the client.
- Operator no longer fails to start a targetless session when the agent config
  specifies the ephemeral container agent mode. The operator now always spawns
  pod agents for targetless sessions.


## 3.103.0 - 2025-01-14


### Added

- Added policy to control file ops.
- Added policy to exclude env vars.


### Changed

- Updated DataDog dashboard to include list of users in last 30 days.

## 3.102.0 - 2025-01-02


### Added

- Allow users to use the original image for copy target pod by specifying a
  flag.
- Added support for `mkdir` and `mkdirat` hooks.


### Changed

- Added new trusted license issuer valid until January 2027.


### Fixed

- The operator now issues a warning when fetched
  `MirrordPolicy`/`MirrordClusterPolicy` contains an unknown blocked feature.


## 3.101.0 - 2024-12-12


### Added

- Added Prometheus endpoint with `/metrics` route and enabled with
  `OPERATOR_METRICS_ENABLED` environment variable

  - `mirrord_license_valid_seconds` - seconds left for current license validity
  - `mirrord_sessions_create_total` - count of created sessions, labels:
  `client_hostname`, `client_name`, `client_user` and `user_id`
  - `mirrord_sessions_duration` - histogram for session durations after they
  are ended, labels: `client_hostname`, `client_name`, `client_user` and
  `user_id`
- Added support for `MirrordClusterPolicy`.


### Fixed

- Operator no longer changes target container name when copying target.

## 3.100.0 - 2024-12-10


### Added

- Added SQS to `mirrord operator status` reporting.
- Added support for `SASL_SSL` security protocol in Kafka splitting.
- Added support for blocking `mirror` feature in `MirrordPolicy`.
- Allow Kafka properties to be set from the optional `.spec.loadFromSecret`
  field in `MirrordKafkaClientConfig`.
  By default, the operator can only read secrets in the operator's namespace
  (`mirrord` by default).


### Changed

- Update dependencies.


### Fixed

- Fixed a bug where target workload scale was not being restored after operator
  restart (`copy_target` + `scale_down`).
- Added "transaction" like behavour so ArgoCD `Application` will unpatch if any error had
  occured while patching the train.
- Eliminated SQS-operator panic when a container in the target workload does
  not have environment variables.


## 3.99.0 - 2024-11-20


### Added

- Added support for ArgoCD Application auto-sync pausing when mirrord is used
  with `scale_down` enabled.

## 3.98.1 - 2024-11-08


### Changed

- Bump dependencies [mirrord agent version]

## 3.98.0 - 2024-11-06


### Added

- Exposed user session statistics, accessible with `kubectl get
  mirrordoperatorusers -o json`.


### Changed

- Adds a new match for EOF on websocket. Plus some error logs that should help
  showing other potential websocket issues.
- Bump dependencies
- Kafka splitting component now evaluates message filters in order of session
  start. If two user filters match a certain message, this message is received
  by the user that started their mirrord session first.

## 3.97.0 - 2024-10-17


### Added

- Added a configuration option for timeout when a session has no available pod
  targets.
- Added Kafka splitting components.


### Changed

- Bumped dependencies.
- Updated rust version.


## 3.96.0 - 2024-10-13


### Added

- Added a configuration option for timeout when a session has no available pod
  targets.
- Added Kafka splitting components.


### Changed

- Bump dependencies


## 3.95.3 - 2024-10-07


### Changed

- Refactor ResolvedTarget (and many of its checks) to mirrord. Now the GET
  target here is on its way to being deprecated.


### Fixed

- Failed and completed agent pods are now correctly removed by the operator.


## 3.95.2 - 2024-09-24


### Fixed

- Fixed operator unable to handle requests with too much headers


## 3.95.1 - 2024-09-12

No significant changes.


## 3.95.0 - 2024-09-11


### Added

- More logs from the SQS-splitting operator and improved existing logs.


### Fixed

- Fixed `Operator Monthly Users` status not counting users that were last seen
  on the current day.
  [#mau](https://github.com/metalbear-co/operator/issues/mau)
- Update so `SubjectAccessReviewSpec` values that are derived from header
  fields are properly unescaped


## 3.94.0 - 2024-09-03


### Added

- Added support for using multiple HTTP filters in one session.


### Fixed

- Operator container now fails when the default client CA cannot be fetched.
- Update operator to not use Impersonation API.

  Now there is another request to check whether the user should be allowed via
  `SubjectAccessReview`.

## 3.93.0 - 2024-08-21


### Added

- Added `ReadDirBatch` support in the operator.


## 3.92.1 - 2024-08-18


### Fixed

- incompatibility with older clients
  [metalbear-co/mirrord#2675](https://github.com/metalbear-co/mirrord/issues/2675)


## 3.92.0 - 2024-08-17


### Added

- Split SQS queues between multiple mirrord sessions/users.


## 3.91.0 - 2024-08-14


### Fixed

- Update Datadog Mirrord Operator Dashboard to group and disply by user_id and
  not client_name.
- Fixed a bug where initial license fetch failure would stop the operator from
  refreshing the license.


## 3.90.0 - 2024-07-31


### Added

- Adds new env var OPERATOR_SESSION_MAX_TIME allowing the user to put a time
  limit on mirrord sessions.


### Fixed

- Fixed a bug where targetless agents were not terminating after finished
  mirrord session.

## 3.89.0 - 2024-07-31


### Changed

- Allows targeting StatefulSet without the copy_target feature, both as an
  immediate target, and as a workload ref in targeted rollouts.


## 3.88.1 - 2024-07-18


### Fixed

- Handle log messages


## 3.88.0 - 2024-07-17


### Fixed

- Operator API now lists all targetable resources for mirrord CLI versions
  >=3.109.0.


## 3.87.0 - 2024-07-12


### Changed

- Introduce enforcement of client certificates when accessing operator api's
  other than `/health`.
- Changed loglevel of instrument license verify to trace


### Fixed

- Fixed a bug where multi-pod sessions where targeting copied pods. Removed
  copied pods from target list returned by the operator.
- Fixed bogus error log that was often printed during mirrord sessions.
- Removed some unnecessary error logs.


## 3.86.0 - 2024-07-02


### Added

- Functional logs now contain unique client id produced from client's
  certificate.
- Added support for streamed HTTP responses.


## 3.85.0 - 2024-06-25


### Added

- Operator now adjusts to changes in the target state that occur during the
  mirrord session (e.g. scaling targeted deployments/rollouts, targeted
  container restarts).
- Added support for streamed HTTP requests.


### Fixed

- Operator now properly handles case where mirrord CLI uses a higher version of
  mirrord protocol.
- `ImagePullSecrets` on copied pods now respect secrets specified in the agent
  config.
- Fixed panic in a background task responsible for watching agent config file.


## 3.84.0 - 2024-06-18


### Added

- Add support for CronJob and StatefulSets with copy target


## 3.83.0 - 2024-06-12


### Removed

- Removed `pause` feature that is no longer supported in new agent versions.


### Added

- Add hot-reload for agent config file.


### Fixed

- Fix handling rollout with malformed resources spec


## 3.82.0 - 2024-06-02


### Added

- Adds Job as a possible target when copy_target feature is enabled (checked in
  mirrord).
- Add hot-reload for license file.


### Changed

- Use the labels and annotations from agent_config when creating an agent pod.
- `port-locks` subresource is deprecated. The endpoint is left for
  compatibility, but returns nothing.


### Fixed

- Make CopyTarget feature use only pods without jobs.


## 3.81.0 - 2024-05-26


### Changed

- Bump mirrord agent version to have new agent json_log config.
- Begin enforcing `max_seats` and syncing usage with cloud on online licenses.
- Update dependecies


### Fixed

- Refactor how the operator stores the active license to be a watched task. Now
  each part that access the license for information holds a receiver, instead
  of a copy of the license, and has access to the updated license.
- Fixed agent version check performed when using agent TLS connections.


## 3.80.0 - 2024-04-28


### Added

- Operator now passes the TLS cert to the agent, allowing for authentication.
- Add example of DataDog dashboard for operator.
  ([integrations/datadog/Mirrord_Operator_Dashboard.json](/integrations/datadog/Mirrord_Operator_Dashboard.json))


### Changed

- Dropped using `Job` for agents and started spawing `Pods` directly.
- Normalized events for important events.

  * Copy Target
  * Port Steal
  * Port Mirror
  * Port Release
  * Session Start
  * Session End

  |field|description|events|
  |---|---|---|
  |client_hostname|`whoami::hostname` of client|`All`|
  |client_name|`whoami::realname` of client|`All`|
  |client_user|kubenetes user of client (via k8s RBAC)|`All`|
  |http_filter|http filter for stealing http connections|`Port Steal`|
  |port|port number (if relevant)|`Port Steal` `Port Mirror` `Port Release`|
  |scale_down|if target was scaled down|`Copy Target`|
  |session_id|unique id for individial mirrord execution (base64)|`Port Steal`
  `Port Mirror` `Port Release` `Session Start` `Session End`|
  |session_duration|time in seconds of session's existance|`Session End`|
  |target|kubernetes resource targeted|`All`|
- Bump mirrord dependencies to 3.99.0
- On telemetry send error, don't drop all events - just truncate


### Fixed

- Fixed DAU/MAU counters not being reset
- Fixed the issue where stealing/mirroring from multi-pod targets would result
  in duplicate locks in operator status.


## 3.79.0 - 2024-04-14


### Added

- Add option to output logs in JSON format using `OPERATOR_JSON_LOG` = true
- Added an option to connect with the agents using TLS.


## 3.78.1 - 2024-04-10


### Changed

- Make copy job always run as user 1000
- Run operator as user to have better permissions control


### Fixed

- Reworked port locking: system-wide `PortLocks` holds all active port locks,
  layer-scoped `LayerPortLocks` owns port locks made by specific
  `LayerHandler`. Removed separate port locks info from the operator session.
- License validation now properly handles `4xx` responses from the licensing
  server. Such responses are now treated as non-transient and block usage.
- Copy job now sets terminationGracePeriodSeconds to 1 to fix cleanup issues


## 3.78.0 - 2024-04-03


### Changed

- Use the new agent config for agent-image + Bump mirrord version.


## 3.77.1 - 2024-03-06


### Fixed

- Re-add the OperatorSession event on end of session.


## 3.77.0 - 2024-03-03


### Added

- Adds operator's session management API exposed through kube. The new routes
  allows the user to `kill_all`, `kill_one` or `retain_active` sessions, and
  are (currently) available through `mirrord operator session` cli commands.


### Fixed

- Enable telemetry even if the user set OPERATOR_TELEMETRY_ENABLED to false
  (for teams licenses).
- For copy-target feature changed so creation of `pod_template` is done with
  impersonated client before copying said target to check the user is allowed
  to copy the resource.


## 3.76.2 - 2024-02-27


### Changed

- Updated dependencies


## 3.76.1 - 2024-02-27


### Changed

- Updated dependencies


## 3.76.0 - 2024-02-21


### Added

- Added support for Argo rollouts in `copy_target` feature.


### Fixed

- Remove always returning weird answer for any unmatching request, resolving
  issue when kube asks for OpenAPIv2 schema and we just say here take garbage..
- Fixed a bug where duplicate port locks where displayed in operator status
  when targeting multi-pod targets.


## 3.75.1 - 2024-02-13


### Fixed

- Fixed filtered steal port lock being displayed as mirror in operator status.
- Don't impersonate for copy job


## 3.75.0 - 2024-01-24


### Added

- Report port locks and filters in operator status


### Changed

- Make telemetry optional only on Enterprise, failing if no communication is
  done in max time (1h).
- Use the same operator certificate dates (valid_from, valid_to) for user
  certificates (the ones signed by the operator).
- User id is now produced from user certificate public key instead of
  fingerprint.


### Fixed

- Show local name and hostname in mirrord operator status
- Sidecars and init containers are now copied for deployments in copy feature


## 3.74.0 - 2024-01-16


### Added

- Extended certificate extension with additional data, exposed license
  generation methods, added license id to telemetry events


### Fixed

- Increased max headers from 100 to 1000


## 3.73.0 - 2024-01-14


### Added

- Add namespace to the session status
- Adds a LicenseExtension type that we insert into our certificates as an
  extension to distinguish between Teams and Enterprise.


### Changed

- Do not allow a teams license to be added using the local (certificate) file
  flow (reserved for enterprise license).
- Include copy targets in operator status.
- license_server url is now defined at compile-time only (either comptime env
  var, or default value).


### Fixed

- Fixed copy job idle timeout logic - the job now terminates immediately when
  the agent is unloaded.
  [#copy-job-ttl](https://github.com/metalbear-co/operator/issues/copy-job-ttl)


## 3.72.0 - 2024-01-08


### Added

- The operator checks the policies that applies to each run and blocks port
  subscription if forbidden by a policy.


### Changed

- Listing includes container targets for resources with multiple containers.


## 3.71.0 - 2024-01-05


### Added

- Added support for reading agent config from file so we can use configmap


### Changed

- Check if the license has been issued by us (also allows mock values via env
  var OPERATOR_LICENSE_ISSUER_PUBLIC_KEY). Refactored the initialization of
  OperatorLicense to take this into account.
- Change logging/tracing to only log on new/exit of functions instead of each
  enter/leave to reduce logs


## 3.70.0 - 2024-01-01


### Changed

- Operator now can run without certificate, falling back to creating
  self-signed on runtime


## 3.69.1 - 2023-12-26


### Changed

- Do not deny route access if the license check failed due to a network error.
  Implement From for converting between &LicenseError and TelemetryEvent.


### Fixed

- Fixed format of error responses. Errors are now handled properly by the
  `kube` create in the CLI.
- Add copying of init containers and side containers in copy feature
- Create copy target in configured default namespace (not kube's default
  namespace) if not specified.
- Fixed intervals of license checks.


## 3.69.0 - 2023-12-19


### Added

- Added license authorization check (via [axum
  middleware](https://docs.rs/axum/latest/axum/middleware/index.html)) to block
  unlicensed/expired licenses from accessing certain functionalities in the
  operator.


## 3.68.1 - 2023-11-30


### Fixed

- Fixed connectionid reuse when deployment with multiple pods


## 3.68.0 - 2023-11-08


### Added

- Added a `scale down` feature to the `copy target` feature.
- Added support for container selection
- Add initial implementation for `CopyTargetCrd`.


## 3.67.0 - 2023-09-18

No significant changes.


## 3.65.2 - 2023-09-11


### Changed

- When in targetless mode always use non ephemeral containers.


## 3.64.2 - 2023-09-05

No significant changes.


## 3.63.0 - 2023-08-28

No significant changes.


## 3.62.0 - 2023-08-27

No significant changes.


## 3.61.0 - 2023-08-22

No significant changes.


## 3.60.0 - 2023-08-21


### Added

- Add handling for OutOfPods error where nodes are too full.


## 3.59.0 - 2023-08-18

No significant changes.


## 3.58.0 - 2023-08-17

No significant changes.


## 3.57.1 - 2023-08-15


### Added

- Add Towncrier.
- Add startup event and alive event


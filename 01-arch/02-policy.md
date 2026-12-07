## Storage Policy

In NeoFS, storage policy is a flexible way to specify rules for storing objects. The result of storage policy rules application to the network maps is a set of storage nodes, able to store data according to the requested policy. This result maybe called "placement", hence sometimes you may find the term "placement policy" used to denote the same thing as the "storage policy".

Because Storage Policy is attached to the container structure there is a compact definition for system's internal use and some higher level language definitions for humans to use, that are translated to internal representation. For example, there is an SQL-like language to be used by humans, JSON notation to be used in software and there may be many others, like a graphical language using [Blockly](https://developers.google.com/blockly). In our examples we will use SQL-like notation.

Storage Policy internal definition consists of six parts:

1. Filters
2. Selectors
3. Replicas
4. EC rules
5. Container Backup Factor
6. Initial placement

The result of applying a storage policy to the netmap is a set of nodes structured by `Replicas` and used to select candidates to put objects on. The selection algorithm is deterministic, hence on different nodes or clients the same Storage Policy applied to the same version of netmap will give the identical result.

### Filters

Filter is a mechanism to specify which nodes are allowed to store an object. This is done by querying node's attributes and checking if they satisfy certain condition. For example, it allows to precisely specify "Store objects in nodes from Europe, but not from Italy, which have SSD and have a good reputation".

Simple filter can compare a single node attribute with some value.

It has 3 fields:

1. `Key` — name of node attribute
2. `Value` — value to compare attribute with
3. `Op` — operation to be used for comparison

For better understanding, simple filters will be specified as `Key Op Value`.

For example:

1. `Country = Argentina` means use nodes for which `Country` attribute is equal to `Argentina`, i.e. nodes located in USA.
2. `Rating > 4.5` means use nodes with rating better then 4.5

Currently only eight operations are supported, two of which are used for creating compound filters from the other ones.

1. `EQ`/`NE` check if attribute is equal/not equal to the filter's value.
2. `GT`/`GE`/`LT`/`LE` check if numerical attribute is greater-than/greater-or-equal/less-than/less-or-equal than the filter's value.
3. `OR` checks if node satisfies at least one of the filters provided as arguments.
4. `AND` checks if node satisfies all filters provided as arguments.

Compound filter can combine simple filters to specify arbitrarily complex conditions. Consider example from the previous section: we may write `Country = Argentina AND Rating > 4.5` to filter nodes which are located in Argentina and have a good rating at the same time.

If filters are used in selectors or other filters, they should have name. Consider filter `Country = Finland OR Country = Iceland AS ColdCountry`. If we need nodes from these countries but want to vary maximum price depending on the storage type they have, we may write this filter:

```
ColdCountry AND StorageType = SSD AND Price < 100
OR
ColdCountry AND StorageType = HDD AND Price < 10
```

### Selectors

Selector is a mechanism to specify which of the previously filtered nodes will be included in the container. It has 5 fields:

1. `Name` — name that can be referred to
2. `Attribute` — name of the attribute for grouping nodes. When it is set, nodes are grouped in buckets based on `Attribute` value. It can be omitted to create buckets "randomly".
3. `Count` — number of nodes to be included in a bucket or number of buckets, depending on `Clause`. Under flexible CBF (`4294967295`), `Count` specifies the maximum number of nodes (or buckets for `DISTINCT`) to select rather than being multiplied by CBF. Setting `Count` to `0` or omitting it (written as `SELECT *` in NetmapQL) selects all matching nodes and is allowed only with flexible CBF.
4. `Clause` specifies how `Count` is interpreted:
   - `SAME` — choose nodes from the same bucket
   - `DISTINCT` — choose nodes from distinct buckets
5. `Filter` — name of the filter to choose nodes from. If it is omitted or is `*`, all nodes from the netmap are used.

For `SELECT *` (`Count` set to `0` or omitted), node selection depends on `Clause` and `Attribute`:

- `SAME` — selects one bucket that satisfies the minimum node requirement of referencing rules (if any) and includes all nodes in that bucket.
- `DISTINCT` (or unspecified `Clause` with an `Attribute`) — selects one node from every distinct bucket.
- omitted `Attribute` (with `DISTINCT` or unspecified `Clause`) — every filtered node forms its own bucket, so all filtered nodes are selected.

Selector can return different set of nodes for every epoch; however, they are always the same on each storage node having the same netmap. The degree to which this set of nodes is changed also depends on how strict the filter is. For example, if we select a few nodes based on a very specific attribute, this set will always be the same. However, if all these nodes go down, data can be lost.

### Replicas

Replica is an independent set of nodes where object copies are stored. Each replica rule specifies the number of copies to store (`Count`) and an optional `Selector` name. The replica count is required, must not be zero (`REP 0` is prohibited), is limited to `8`, and defines the rule's minimum required number of nodes.

If a replica rule omits a selector name and the policy has no selectors, an implicit selector over all nodes (`*`) with `Count` equal to the replica count is used; if the policy defines selectors, nodes from all selectors are combined.

### EC rules

Erasure coding rules are somewhat similar to replicas definition in that they're
defining a set of nodes storing object data, but this data is split and encoded
according to EC policy settings (data and parity parts). More on EC in the
respective chapter.

An EC rule requires at least `data_part_num + parity_part_num` nodes (used as the minimum under flexible CBF and as the implicit selector count when the policy defines no selectors) and follows the same selector reference and omission behavior as replica rules.

### Container Backup Factor

Container backup factor (`CBF`) controls how deep NeoFS searches for alternative nodes to include in a container's node set. It supports two modes:

- **Flexible CBF (`4294967295`, recommended)** — `Selector.count` specifies the maximum number of nodes to include, while the minimum required number of nodes is defined by the corresponding `Replica.count` or EC rule (`data_part_num + parity_part_num`). Selecting fewer than `Selector.count` nodes is accepted as long as the rule's minimum is satisfied; selecting fewer than that minimum fails node selection.
- **Legacy (multiplier) CBF (any other value; `0` or omitted defaults to `3`)** — targets `Selector.count * CBF` nodes, with `Selector.count` as the selector's minimum. Having fewer than `Selector.count * CBF` nodes down to `Selector.count` is not considered a failure. For example, a placement policy selecting `X` nodes in 2 different countries with `CBF 2` yields from `X` to `X * 2` nodes in each selected country. `SELECT *` (`Selector.count = 0`) is disallowed in this mode.

Unless `Selector.count = 0` (`SELECT *`) is used with flexible CBF (`4294967295`), the resulting node count is limited to `64` per rule (`Replica` or `EC`) and `512` overall. These limits are checked against `Selector.count` directly under flexible CBF (or against the rule's implicit count when no selector is specified), and against `Selector.count * CBF` in legacy multiplier mode.

For example, in NetmapQL, to store 3 replicas using flexible CBF on at most 20 nodes:

```
REP 3 CBF 4294967295 SELECT 20 FROM *
```

Or on all available nodes in the network map:

```
REP 3 CBF 4294967295 SELECT * FROM *
```

### Initial placement

Placement policy can also define optional initial placement rules. They are used only during object creation and allow the network to accept the object before the full placement policy is satisfied. If initial placement is not configured, object creation succeeds only after the full placement policy is satisfied. After successful initial placement, background replication continues working toward the full main placement policy.

Initial placement has three controls:

1. `replica_limits` — per-rule limits for initial placement. The list is aligned with all `Replicas` first and then with all erasure-coding rules. For replica rules, each value limits how many copies are required for the corresponding replica during initial placement. For erasure-coding rules, `0` means that the rule is skipped during initial placement and `1` means that it must be completed. The list must cover all replica and erasure-coding rules, and at least one element must be non-zero.
2. `max_replicas` — the total number of replicas and erasure-coding partitions sufficient for a successful `PUT`. It limits the overall amount of work required during initial placement and cannot exceed the total allowed by `replica_limits` or by the main placement policy if `replica_limits` is not set.
3. `prefer_local` — optimization flag for `max_replicas`. When it is enabled, the receiving storage node first tries to place the initial replicas in locations that include itself. If that attempt does not satisfy the policy, regular placement rules are used.

If initial placement is configured, it must relax the success condition relative to the main policy. Therefore, it cannot repeat the main policy exactly.

# settings

> RouterOS settings reference for /interface/ethernet/switch/qos/settings.

-----------

## interface/ethernet/switch/qos/settings 
**Syscap:** rbswitch and crs_prestera
**Type:** Settings Directory

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="multicast-buffers" typ="num">Maximum amount of packet buffers for multicast traffic (% of total buffer memory).</ArgTableRow>
<ArgTableRow arg="mirror-buffers" typ="num" syscap="!switch-marvell">Maximum number of packet buffers for [mirrored](../../../../../bridging-and-switching/marvell-prestera-switch-chip-features.md#mirroring) traffic (% of the total buffer memory).</ArgTableRow>
<ArgTableRow arg="mirror-profile" typ="enum">The name of the [QoS profile](./profile.md) to assign to the [mirrored](../../../../../bridging-and-switching/marvell-prestera-switch-chip-features.md#mirroring) packets.</ArgTableRow>
<ArgTableRow arg="shared-buffers" typ="num">
Maximum number of packet buffers that are shared between ports (% of the total buffer memory). Setting it to 0 disables buffer sharing. The remaining buffer memory is split between the ports.
All buffers are treated as shared on new generation switch chips that use **Dynamic Buffers**. The switch chip automatically adjusts port and queue buffer limits based on the current congestion level. Using the auto value allows the device to utilize 100% of the available buffer memory, which is the recommended setting for most scenarios. In specific use cases where latency is more important than avoiding packet drops, the buffer limit can be manually reduced.
</ArgTableRow>
<ArgTableRow arg="lossless-buffers" typ="num" syscap="!prestera-ac3">If the device supports multiple shared buffer pools, this setting allows adjusting the size of the lossless pool (% of the shared buffer memory, where 100% means all shared buffers allocated by the `shared-buffers` setting). For example, if shared-buffers=50 and lossless-buffers=80, the lossless pool receives 40% of the total buffer memory (80% of 50% or "0.8 * 0.5 = 0.4"), and the lossy pool receives the remaining 10% of shared buffers. When a lossless traffic class is in use, `auto` splits the shared buffers evenly between the lossy and the lossless pool, so the lossless pool receives half of the shared buffers. Set the value explicitly to give the lossless pool a different share, for example `lossless-buffers=100%` to give it all shared buffers.</ArgTableRow>
<ArgTableRow arg="lossless-traffic-class" typ="multi { array-id, tc: num [ .. 7]
 }" syscap="!prestera-ac3">The list of lossless traffic classes. With `auto` (default), the traffic classes of the enabled PFC profiles are lossless. Traffic classes apply to the whole switch: a class with an enabled PFC profile is lossless and uses the lossless pool on every port, also on ports with `pfc=disabled`. To make such a class lossy, disable its PFC profile or set this list explicitly.</ArgTableRow>
<ArgTableRow arg="cut-through" typ="bool" syscap="switch-marvell">Use the cut-through processing mode for eligible packets</ArgTableRow>
<ArgTableRow arg="cut-through-pcp" typ="multi { array-id, pcp: num [ .. 7]
 }" syscap="switch-marvell">PCP values of the outer VLAN tag allowed to use cut-through forwarding</ArgTableRow>
<ArgTableRow arg="wred-threshold" typ="enum (low | medium | high) { low:1, medium:2, high:3 }" syscap="!prestera-ac3">A relative number of packets above a shared queue cap (`queueX-shared-packet-cap` or `queueX-shared-byte-cap`) where random drops take place. This threshold is applied only to queues with enabled [Weighted Random Early Detection](../../../../../bridging-and-switching/quality-of-service.md#weighted-random-early-detection-wred) (`wred=yes`) that use shared buffers (`use-shared-buffers=yes`). The higher the queue buffer fill level, the higher the packet drop chance. The `low` threshold means the random tail drop starts later; the `high` - sooner.</ArgTableRow>
</ArgTable>

---
title: Performance
description: Understanding and optimizing L7 traffic indexing performance in Kubeshark.
layout: ../../../layouts/MainLayout.astro
---

**L7 traffic indexing** requires significant CPU and memory resources to process and analyze network traffic in real-time. Understanding performance characteristics helps optimize Kubeshark for your environment.

## Resource Consumption

Real-time traffic indexing accounts for most of Kubeshark's resource usage. Traffic capture itself remains comparatively lightweight—parsing operations consume far more compute than the initial packet capture phase.

| Operation | CPU Usage | Memory Usage | Where |
|-----------|-----------|--------------|-------|
| Raw Capture (L4) | Low | Low | Production |
| Real-time Traffic Indexing (L7) | High | High | Production |
| Delayed Traffic Indexing | Low (configurable) | Low (configurable) | Non-production |

## Hub Streaming Capacity

Worker indexing and Hub streaming are separate resource budgets. The Hub aggregates worker results and delivers them to clients; it can lose UI-stream entries under CPU contention even when the workers are keeping up.

The latest published-release reference test used 200 synthetic workers and one client, delivering **20,102.07 entries/s over 30 minutes with zero measured UI-stream drops**. Average/peak process RSS was **449/515 MiB**. This measures prepared-entry delivery, not packet capture, L7 dissection, snapshot queries or browser rendering. Exact versions and inputs are retained in the linked benchmark evidence; unrecorded CPU reservation/limit or producer placement must not be inferred.

Use [Workload Resources](/en/workload_resources#recommended-sizing-by-cluster-size) for starting requests, [Hub Streaming Benchmarks](/en/performance_benchmark) for the measured tiers and their limitations, and the [historical controlled CPU-request comparison](/en/hub_sizing_experiments#controlled-xl-cpu-request-comparison) for the request-sizing evidence. The [methodology page](/en/benchmark_methodology) explains the private perfshark harness and what readers can verify from the public data. Validate real traffic and concurrent clients before treating these numbers as deployment capacity.

## Worker Memory

Worker cost grows with the number of connections as well as with the bytes captured. Every new connection gets its own TCP stream state, and with the default dissectors its own connection record and PCAP in the capture database. Clients that open a new connection for every request multiply that per-connection work.

The sniffer sets a soft Go memory limit at 80% of its container memory limit, so its memory limit must stay set. See [Sniffer Memory Limit](/en/workload_resources#sniffer-memory-limit) for how the limit is derived and how small it can be.

If Workers run close to their memory limit:

- Look for workloads with high connection churn and exclude them with [Capture Filters](/en/pod_targeting) if their traffic is not needed.
- Watch `kubeshark_live_tcp_streams` and the process memory metrics on the Worker [metrics port](/en/metrics) together; memory that rises with the number of live streams points to connection count rather than traffic volume.
- Raise `tap.resources.sniffer.limits.memory` if the traffic is needed.

## Raw Capture vs Real-Time Indexing

![Resource Comparison](/resource_comparison.png)

Most of the heavy lifting in V2.00 involves writing data to disk, which is far less resource-intensive than real-time parsing. This is why [Raw Capture](/en/v2/raw_capture) can run continuously with minimal impact, while real-time indexing should be enabled on-demand.

- **Raw Capture** - Primarily disk I/O, minimal CPU
- **Real-time Indexing** - CPU and memory intensive parsing operations

## Delayed Indexing

To minimize production impact, V2.00 introduces [delayed traffic indexing](/en/v2/l7_api_dissection#delayed-indexing). Indexing is executed on non-production compute resources with low, configurable resource consumption.

This enables:
- Continuous lightweight capture on production nodes
- Indexing processing on non-production compute with configurable resources
- Real-time indexing enabled on-demand only when needed for investigation

## Reducing Resource Consumption

### Automatic Indexing Timeout

To preserve resources, L7 traffic indexing automatically stops after a configurable idle period (default: 5 minutes). This behavior can be overridden. See [Enabling / Disabling L7 Traffic Indexing](/en/on_off_switch) for details.

### Disable Indexing

Disable L7 traffic indexing entirely using `tap.capture.dissection.enabled=false`. Indexing can be [enabled on-demand](/en/on_off_switch) when needed:

```yaml
tap:
  capture:
    dissection:
      enabled: false
```

### Use Capture Filters

Reduce the number of targeted workloads using [Capture Filters](/en/pod_targeting) to lower resource consumption:

```yaml
tap:
  regex: "frontend-.*"
  namespaces:
    - production
```

### Run Raw Capture Only

Let [Raw Capture](/en/v2/raw_capture) run continuously while keeping indexing disabled:

```yaml
tap:
  capture:
    dissection:
      enabled: false        # Indexing disabled
    raw:
      enabled: true         # Raw capture active
```

This retains traffic within the configured raw-capture buffer for later investigation. Available history depends on buffer size and traffic volume; it is not an unlimited or lossless traffic archive.


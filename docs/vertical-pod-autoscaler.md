# Vertical Pod Autoscaler for the Karpenter controller

The Karpenter controller keeps every pod and node of the cluster in memory, so its memory use grows with the cluster. On a large cluster a fixed memory limit gets too small, and the controller is OOMKilled right after it starts. While it crash-loops, no nodes are created, replaced or removed.

You can let a `VerticalPodAutoscaler` (VPA) size the controller's memory instead. It's off by default. Turn it on per cluster in the `karpenter-bundle` values:

```yaml
controller:
  resources:
    requests:
      memory: 1Gi
    limits:
      memory: 1Gi
verticalPodAutoscaler:
  enabled: true
  maxAllowed:
    memory: 4Gi
```

On a cluster created from a cluster chart such as `cluster-aws`, the cluster chart installs the bundle. Put the same values in the cluster's values instead, under `global.apps.karpenter.values`:

```yaml
global:
  apps:
    karpenter:
      values:
        controller:
          resources:
            requests:
              memory: 1Gi
            limits:
              memory: 1Gi
        verticalPodAutoscaler:
          enabled: true
          maxAllowed:
            memory: 4Gi
```

Note that the cluster chart sets the bundle HelmRelease's values on every upgrade, so changes made to that HelmRelease directly don't last.

The VPA then changes only the memory of the `controller` container, between these bounds:

- `minAllowed.memory` is the lowest request it sets. When you leave it empty, it's the controller's memory request, so the VPA never shrinks the controller below its configured size.
- `maxAllowed.memory` is the highest request it sets. Keep it below what the nodes running Karpenter can spare. On Giant Swarm clusters those are the control-plane nodes.

Note that the VPA scales the memory limit together with the request and keeps the ratio between them. Karpenter reads its own memory limit, so the limit has to grow too. Set the request and the limit close together when you turn the VPA on. With the chart defaults (a 50Mi request and a 1Gi limit), a 2Gi request would come with a limit of about 40Gi.

The VPA applies a new size by evicting a pod. Karpenter runs two replicas with leader election, so an eviction at most moves the leader to the other replica.

The cluster needs the VPA installed. Giant Swarm clusters have it by default.

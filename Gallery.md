Browse examples from the synthetic checkout incident.

These captures use synthetic data from the v1.3.3 browser fixtures. Select an image to enlarge it.

## Find the failing Pod

The checkout Deployment has a Pod in CrashLoopBackOff. Select it to compare its memory use with the limit.

![The checkout Deployment has a Pod in CrashLoopBackOff. Select it to compare its memory use with the limit.](images/cover.png)

## Check the rollout

Compare the memory limit in two Pod templates before deciding whether to roll back.

![Compare the memory limit in two Pod templates before deciding whether to roll back.](images/revisions.png)

## Read the timeline

Line up CPU and memory samples with restart events.

![Line up CPU and memory samples with restart events.](images/timeline.png)

## Follow traffic

Trace a route from an Ingress to the Service that handles it.

![Trace a route from an Ingress to the Service that handles it.](images/Network.png)

## Check endpoint readiness

See which Pods can receive traffic on each port.

![See which Pods can receive traffic on each port.](images/service.png)

## Explain a pending Pod

Compare scheduling constraints and available capacity across nodes.

![Compare scheduling constraints and available capacity across nodes.](images/scheduler.png)

## Check autoscaling

Compare the current utilization with the target the autoscaler uses.

![Compare the current utilization with the target the autoscaler uses.](images/autoscaling.png)

## Trace a volume

Follow a persistent volume claim to its volume and StorageClass.

![Follow a persistent volume claim to its volume and StorageClass.](images/Storage.png)

## Trace access

Find the subjects and rules behind a role binding.

![Find the subjects and rules behind a role binding.](images/bindings.png)

## Inspect the cluster

Compare node capacity, requests and usage.

![Compare node capacity, requests and usage.](images/cluster.png)

## Review monitoring changes

Inspect the proposed resource changes and permissions before installing anything.

![Inspect the proposed resource changes and permissions before installing anything.](images/pipeline-review.png)

## Ask an agent

Review the question and selected evidence before sending.

![Review the question and selected evidence before sending.](images/handoff.png)

---

[All guides](https://github.com/eldridgeh/keel/wiki)

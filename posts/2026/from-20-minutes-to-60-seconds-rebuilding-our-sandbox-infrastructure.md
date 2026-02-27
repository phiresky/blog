---
title: "From 20 Minutes to 60 Seconds: Rebuilding Our Sandbox Infrastructure"
subtitle: "How we migrated from imperative provisioning to a convergent, self-healing architecture with Kopf and Incus"
date: 2026-02-27
hidden: false
---

Starting today, new sandbox environments spin up in under 60 seconds. Previously, cold-start deployments took up to 20 minutes. If you're running AI agents that need isolated compute environments, that's the difference between a usable product and an abandoned session.

This post explains how we rebuilt our infrastructure from the ground up — replacing our custom resource manager and certificate manager services with a fundamentally different architecture based on [Kopf](https://kopf.readthedocs.io/) and [Incus](https://linuxcontainers.org/incus/).

## The Problem with Our Previous Architecture

Our original infrastructure followed what seemed like a sensible design: a resource manager service that provisioned VMs on demand, and a certificate manager that handled TLS termination. When you requested a sandbox, we'd:

1. Call the resource manager API to allocate a VM
2. Wait for the VM to boot
3. Call the certificate manager to provision a certificate
4. Configure networking
5. Finally mark the environment as ready

This *imperative* approach had a critical flaw: **it was divergent by design**. Each step assumed the previous step succeeded. If step 3 failed, the system had no idea what state it was in. Retrying meant implementing complex rollback logic. Environmental failures — network blips, transient cloud provider issues, certificate authority rate limits — would leave sandboxes in broken states that required manual intervention.

We spent more time debugging provisioning failures than building features.

## Why We Chose Kopf and Incus

The AI sandbox space has converged on a few patterns. [E2B runs Firecracker with Nomad](https://e2b.dev/blog/firecracker-vs-qemu). [Fly.io built a custom orchestrator](https://fly.io/blog/carving-the-scheduler-out-of-our-orchestrator/). [CodeSandbox contributed memory improvements upstream to Firecracker](https://codesandbox.io/blog/how-we-clone-a-running-vm-in-2-seconds). We evaluated these approaches, but our requirements pointed in a different direction.

**Kopf** is a Python framework for writing Kubernetes operators. It lets you define *how things should be* rather than *what steps to execute*. When the actual state doesn't match the desired state, Kopf reconciles the difference. This is the key insight: instead of imperative "do X, then Y, then Z" logic, you declare "the world should look like this" and let the system figure out how to get there.

**Incus** is a system container and VM manager (forked from LXD) that gives us the isolation guarantees we need without the operational overhead of Firecracker. Crucially, Incus supports features that Firecracker doesn't: GPU passthrough, live migration, and sophisticated storage management.

## Convergent Architecture: What Changed

Here's the fundamental shift. Our old flow:

```
Request → Provision VM → Configure Network → Issue Cert → Ready
           (failure here = broken state)
```

Our new flow:

```
Request → Declare Desired State → Kopf Reconciles Until Actual = Desired
                                   (failure here = retry automatically)
```

The Kopf operator watches for sandbox custom resources. When it sees a new sandbox, it reconciles the actual state toward the desired state. If a VM fails to provision, it retries. If a certificate expires, it renews. If a network configuration drifts, it corrects. The system continuously converges toward the declared state.

This isn't just cleaner code — it's a fundamentally more robust architecture. Environmental failures that used to require manual intervention now self-heal. A transient cloud provider issue at 3 AM no longer means pages and broken customer environments. The operator just keeps reconciling until the world matches the spec.

## The Numbers

The headline improvement — 20 minutes down to 60 seconds — comes from several factors:

1. **Eliminating serial dependencies.** The old system provisioned resources sequentially. The new system declares all resources at once and reconciles them in parallel.

2. **Smarter caching.** Incus's image and storage layer lets us maintain warm base images. We're not pulling and extracting images on every cold start.

3. **Removing the certificate bottleneck.** By integrating cert management into the reconciliation loop rather than treating it as a separate service with its own failure modes, we eliminated a major source of latency and failures.

4. **Incus is just fast.** Container startup is measured in milliseconds. Even full VMs boot in single-digit seconds.

## What This Unlocks

The migration wasn't just about fixing what was broken. It positions us for capabilities we couldn't previously support:

**GPU passthrough.** Incus supports PCIe passthrough, which means we can attach GPUs to sandbox environments. [Firecracker explicitly dropped GPU support](https://e2b.dev/blog/firecracker-vs-qemu). For AI agents that need to run inference or training workloads, this is table stakes.

**Volume and memory snapshotting.** Incus's ZFS/Btrfs integration gives us instant snapshots. We can checkpoint a running environment and restore it later — useful for debugging agent runs or implementing undo functionality.

**Network isolation.** Each sandbox gets its own network namespace with controlled egress. Agents can't reach other customers' environments, and we can enforce allowlists for outbound connections.

**Sub-second startup.** With some provisioning optimizations we're still implementing, we expect to hit sub-second cold starts using pre-warmed containers. The architecture now supports it; we just need to finish the work.

**Generic image configuration.** Moving away from our bespoke image pipeline means customers can bring their own container images. Need Python 3.12 with specific system libraries? Build an image, push it to a registry, reference it in your sandbox spec.

## Challenges We Hit

It wasn't all smooth. A few issues we worked through:

**Kopf's learning curve.** Writing reconciliation logic requires thinking differently than writing imperative code. Early versions of our operator had subtle bugs where we'd reconcile too aggressively or miss edge cases in state transitions. We now have extensive integration tests that simulate failure scenarios.

**Incus networking.** Getting Incus networking to play nicely with our existing infrastructure took iteration. The Incus team's documentation is solid, but our setup — with multiple network interfaces, custom routing, and integration with external load balancers — required some trial and error.

**Migrating existing environments.** We couldn't just flip a switch. We ran both systems in parallel for several weeks, gradually migrating workloads and monitoring for issues. The old system is still running for a small number of legacy environments.

**Certificate management rethink.** We moved from a separate certificate manager service to certificates managed as part of the sandbox lifecycle. This required changes to how we think about certificate rotation and revocation.

## What's Next

We're working on several improvements:

- **Pre-warmed container pools** for sub-second startup
- **Per-second billing granularity** (currently ~5 minute resolution)
- **Expanded GPU SKUs** for different inference and training workloads
- **Environment forking** — clone a running sandbox for A/B testing agent behaviors

## Try It

If you're building AI agents and need isolated, secure compute environments that spin up in seconds rather than minutes, we'd like to help.

The platform supports Docker-in-Docker, API-driven provisioning, and pay-per-use pricing — no capacity reservations required. We're a small team focused on shipping product, not managing infrastructure.

[Get started with the docs →](#)

---

*Questions about the migration or our infrastructure choices? Reach out on [Slack](#) or [open a GitHub issue](#).*

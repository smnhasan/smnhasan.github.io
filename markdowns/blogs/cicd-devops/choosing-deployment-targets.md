---
title: "Choosing a Deployment Target: SSH-to-a-VM vs. Kubernetes"
parent: "CI/CD & DevOps"
grand_parent: "Blog"
nav_order: 11
---

# Choosing a Deployment Target: SSH-to-a-VM vs. Kubernetes

## Learning Objectives
- Compare a simple SSH-based deploy pipeline against an orchestrated Kubernetes deployment
- Identify the concrete capabilities Kubernetes adds and what they cost in complexity
- Recognize signals that indicate it's time to move from one model to the other
- Avoid over- or under-engineering a deployment pipeline relative to actual needs

## Why This Matters
"Should we use Kubernetes?" is one of the most reliably over-debated questions in infrastructure, usually argued from prestige or fear rather than actual requirements. A single VM reached over SSH, running a process manager and pulling a new build on deploy, is a completely legitimate, boring, low-maintenance production architecture for a huge range of real systems. Kubernetes earns its considerable operational complexity only when you actually need what it provides: multi-node scheduling, automated self-healing, fine-grained autoscaling, and a declarative API many services can share. Choosing between them well means being honest about which of those you need today, not which sounds more serious.

## The Concept
**SSH-to-a-VM deploys** are conceptually simple: a pipeline builds an artifact, copies it (or a container image) to one or more known servers over SSH, and restarts the process (often via `systemd` or a lightweight process manager). Scaling means provisioning another VM and adding it to a load balancer, usually by hand or with a small amount of infrastructure-as-code. Failure recovery means `systemd` restarting a crashed process, or manual intervention if the VM itself dies. This model has few moving parts, is easy for one or two engineers to fully understand, and has essentially no idle "control plane" tax.

**Kubernetes deployments** trade that simplicity for a declarative, self-healing system: you describe the desired state (replica count, resource limits, health checks), and the control plane continuously reconciles reality toward it — rescheduling pods when nodes fail, rolling out new versions with configurable strategies, and autoscaling based on load. This is genuinely valuable once you have enough services, enough scale, or enough failure-recovery requirements that manual reconciliation becomes the bottleneck — but it requires a cluster to operate (or pay a managed provider for), YAML for every resource type, and meaningfully more surface area for an engineer to learn before they're productive.

## Diagram
```mermaid
flowchart TD
    subgraph SSH["SSH-to-VM deploy"]
        A1[Build artifact] --> A2[scp / rsync to VM]
        A2 --> A3[systemctl restart ticketforge]
    end
    subgraph K8S["Kubernetes deploy"]
        B1[Build + push image] --> B2[kubectl apply Deployment]
        B2 --> B3[Control plane reconciles\nreplicas, health, rollout]
    end
```

## Code Example
A minimal SSH-based deploy for a fictional service called `ticketforge`, running as a single VM behind a load balancer:

```yaml
# .github/workflows/deploy-ssh.yml
name: deploy
on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Build release artifact
        run: make build

      - name: Copy artifact to server
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.DEPLOY_HOST }}
          username: deploy
          key: ${{ secrets.DEPLOY_SSH_KEY }}
          source: "dist/ticketforge"
          target: "/opt/ticketforge/releases/${{ github.sha }}"

      - name: Symlink and restart
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.DEPLOY_HOST }}
          username: deploy
          key: ${{ secrets.DEPLOY_SSH_KEY }}
          script: |
            ln -sfn /opt/ticketforge/releases/${{ github.sha }} /opt/ticketforge/current
            sudo systemctl restart ticketforge
            sleep 3
            systemctl is-active --quiet ticketforge || (echo "restart failed"; exit 1)
```

The equivalent expressed as a Kubernetes `Deployment`, once the service has outgrown a single VM:

```yaml
# k8s/deployment.yml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ticketforge
spec:
  replicas: 4
  strategy:
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1
  selector:
    matchLabels: { app: ticketforge }
  template:
    metadata:
      labels: { app: ticketforge }
    spec:
      containers:
        - name: ticketforge
          image: ghcr.io/acme/ticketforge:${IMAGE_TAG}
          resources:
            requests: { cpu: "250m", memory: "256Mi" }
            limits: { cpu: "500m", memory: "512Mi" }
          readinessProbe:
            httpGet: { path: /healthz, port: 8080 }
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: ticketforge
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: ticketforge }
  minReplicas: 4
  maxReplicas: 20
  metrics:
    - type: Resource
      resource: { name: cpu, target: { type: Utilization, averageUtilization: 70 } }
```

The second version gets automatic scaling, self-healing across nodes, and controlled rolling updates — but it also requires a running cluster, an image registry, and someone who understands `resources`, `probes`, and `HorizontalPodAutoscaler` semantics well enough to tune them correctly.

## Common Pitfalls
- Adopting Kubernetes for a single low-traffic service "for consistency" or resume value, then spending more engineering time operating the cluster than the service itself would ever need.
- Staying on manual SSH deploys well past the point of needing multi-node scaling or zero-downtime rollouts, and papering over the gap with ad hoc scripts that quietly reimplement a worse version of what an orchestrator provides for free.
- Skipping health checks in either model — an SSH deploy that doesn't verify the process actually came back up, or a Kubernetes `Deployment` with no `readinessProbe`, both fail to detect a broken rollout.
- Underestimating the operational cost of a self-managed Kubernetes cluster specifically (versus a managed offering) — control-plane upgrades, node patching, and etcd health are real, ongoing work.
- Treating the choice as permanent and binary — many systems run a few services on Kubernetes and others on simpler VM deploys, chosen per-service based on actual requirements.

## Try It Yourself
For a small hypothetical service, write down its actual requirements: expected request volume, acceptable downtime during a deploy, number of engineers who'll operate it, and whether load varies enough to need autoscaling. Based only on those answers (not on tooling popularity), decide which of the two models above you'd pick, and justify it in a sentence per requirement.

## Further Reading
- Kubernetes official docs: "Deployments" and "Horizontal Pod Autoscaling" (kubernetes.io/docs)
- Kelsey Hightower, "Kubernetes: Up and Running" (O'Reilly) — including its framing of when Kubernetes is and isn't the right tool
- Martin Fowler / ThoughtWorks Technology Radar entries on deployment platform complexity

## Key Takeaways
- SSH-to-a-VM deploys are simple, cheap to operate, and entirely sufficient for many real production systems.
- Kubernetes earns its complexity through multi-node scheduling, self-healing, and autoscaling — features that matter only past a certain scale or reliability bar.
- Both models need real health checks; the difference is who acts on them (a human/script vs. a control plane).
- The right choice is driven by concrete requirements (scale, team size, uptime needs), not by which tool is more fashionable.

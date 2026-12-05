# Liveness vs Readiness

On EKS, Kubernetes runs our pods. It needs to know two different things about each pod, and it acts differently on each.

| Probe         | Question                | If it fails                                                 |
| ------------- | ----------------------- | ----------------------------------------------------------- |
| **Liveness**  | "Are you alive?"        | Kubernetes **restarts** the container                       |
| **Readiness** | "Can you take traffic?" | Kubernetes **stops sending traffic** to the pod. No restart |

## Concept: why readiness protects customers

During a rolling update, a new pod is started. Until its readiness probe passes, it receives no customers. If the new version is broken, it never becomes ready, the old pods keep serving, and customers notice nothing.

## Interview questions

1. Liveness probe versus readiness probe?
2. A new version never becomes ready. What do customers see?
3. Why should a liveness probe not check other services like the AI?

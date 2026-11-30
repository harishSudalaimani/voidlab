# VoidLab Argo CD bootstrap

Talos owns the operating system and Kubernetes lifecycle. This Pulumi project is the only cluster bootstrap stack: it installs Argo CD and creates the root Application, `voidlab-applications`, that bootstraps GitOps. It does not install Kubernetes, configure the host firewall, or install Cilium. Argo CD tolerates the control-plane taint and leaves node placement to Kubernetes, so it does not depend on the old `cp` hostname.

The Helm release name is fixed as `argocd`, and Helm gets 15 minutes for first-install readiness while images are pulled and components start. Argo CD exposes a ClusterIP service.

## Apply to the existing Talos cluster

Export the Talos kubeconfig and confirm it reaches the existing cluster. Talos already provides Kubernetes, Flannel, kube-proxy, CoreDNS, and the control plane; the supplied status shows the node is Ready.

```bash
talosctl kubeconfig "$HOME/.kube/config"
export KUBECONFIG="$HOME/.kube/config"
kubectl get nodes -o wide

cd infra/argocd/pulumi
pulumi preview --stack snharish85-gmail-com-org/voidlab-argocd/argocd
pulumi up --stack snharish85-gmail-com-org/voidlab-argocd/argocd
```

`pulumi up` creates or updates the root Application, which syncs AppProjects and child Applications under `gitops/`. Cilium is now an Argo CD application and is deliberately configured for manual sync until the Talos CNI transition is ready. Keep repository credentials out of Git; configure them in Argo CD if the repository is private.

## Access

With the Talos kubeconfig active, forward the internal service:

```bash
kubectl -n argocd port-forward svc/argocd-server 8080:443
```

Open `https://localhost:8080`. Retrieve the initial administrator password directly from the cluster when needed:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -D
```

## Talos migration notes

The current node is named `talos-qt8-ykv`; GitOps workload selectors and Longhorn node resources now use that name. Update them if Talos assigns a different node name. Longhorn needs its Talos system extensions, kubelet mount, and storage path prepared before storage workloads can use it; the current manifests still refer to the old Fedora disk mounts. Since `pulumi up` creates the auto-syncing root Application, check these Talos-specific settings before applying this stack.

The legacy kubeadm and host-firewall projects under `infra/kubernetes/pulumi` and `infra/network/pulumi` are not part of the Talos workflow. Do not apply them to the Talos node. Talos currently supplies Flannel and kube-proxy; changing to Cilium requires a coordinated Talos CNI/proxy configuration change followed by a deliberate Cilium sync. See `gitops/README.md` for the required ordering.

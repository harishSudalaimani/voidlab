# Infrastructure

Talos Linux manages the node operating system and Kubernetes. Pulumi is used only to install Argo CD and create the GitOps root Application in `argocd/pulumi`. Cilium, cluster networking policies, and service networking are managed through `gitops/`.

The former kubeadm, Fedora host-firewall, and Pulumi Cilium project sources have been removed. This repository cleanup does not destroy resources or delete the corresponding hosted Pulumi stack state.

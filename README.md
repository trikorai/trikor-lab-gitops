# gitsize lab GitOps repo (local only)

The desired state of the `kind-gitsize` lab cluster, used to test `gitsize pr` end to end.

- `boutique/manifests.yaml`: Online Boutique v0.10.7, applied to namespace `boutique`.
  This is the file gitsize should locate and patch.
- `.lab-build/` (hidden, so gitsize's repo search skips its duplicate manifests): how that file was made (upstream manifests + a kustomize overlay).
  Regenerate with `kubectl kustomize .lab-build > boutique/manifests.yaml`.

Why the overlay: the v0.10.7 images are amd64-only and run under qemu emulation on Apple
Silicon (macOS 12, no Rosetta in Docker Desktop). Startup is slow and uses more memory, so:
- liveness/readiness probes: timeout 5s, liveness initial delay 60s, failureThreshold 6;
- limits raised for the services that crash-looped (cpu 500m; memory 256Mi, ad 512Mi).
Requests are unchanged from upstream, so gitsize still sees realistic over-provisioning.

Apply (lab context only):
    kubectl --kubeconfig ~/.kube/gitsize-kind.yaml --context kind-gitsize -n boutique apply -f boutique/manifests.yaml

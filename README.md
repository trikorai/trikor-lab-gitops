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
- cartservice (.NET) cannot start under qemu at all, so it runs a native arm64 build of the same
  v0.10.7 source. Rebuild and load it after recreating the cluster:
      git clone --depth 1 --branch v0.10.7 https://github.com/GoogleCloudPlatform/microservices-demo.git
      docker build --platform linux/arm64 --build-arg BUILDPLATFORM=linux/arm64 --build-arg TARGETARCH=arm64 \
        -t gitsize-lab/cartservice:v0.10.7-arm64 microservices-demo/src/cartservice/src
      kind load docker-image gitsize-lab/cartservice:v0.10.7-arm64 --name gitsize
Requests are unchanged from upstream, so gitsize still sees realistic over-provisioning.
Note: the other services still run emulated, so their CPU/memory use is higher than native.

Apply (lab context only):
    kubectl --kubeconfig ~/.kube/gitsize-kind.yaml --context kind-gitsize -n boutique apply -f boutique/manifests.yaml

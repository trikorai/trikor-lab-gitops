# gitsize lab GitOps repo (local only)

The desired state of the `kind-gitsize` lab cluster, used to test `gitsize pr` end to end.

- `boutique/manifests.yaml`: Online Boutique v0.10.7, applied to namespace `boutique`.
  This is the file gitsize should locate and patch.
- `.lab-build/` (hidden, so gitsize's repo search skips its duplicate upstream copy): how that
  file was made. Regenerate with `kubectl kustomize .lab-build > boutique/manifests.yaml`.

The manifest is **upstream v0.10.7, unchanged except for image names**: probes, requests and
limits are exactly upstream. The upstream images are amd64-only; on this Apple Silicon Mac they ran
under qemu emulation (slow, inflated CPU/memory, .NET would not start at all). So every service
runs a native arm64 build of the same v0.10.7 source (`gitsize-lab/<service>:v0.10.7-arm64`),
loaded straight into the kind node. redis (`redis:alpine`) is multi-arch already.

## Rebuild the images (after recreating the cluster)

The upstream Dockerfiles hardcode `BUILDPLATFORM=linux/amd64` (Go ones also `TARGETARCH=amd64`),
so both must be overridden:

    git clone --depth 1 --branch v0.10.7 https://github.com/GoogleCloudPlatform/microservices-demo.git
    for s in adservice cartservice checkoutservice currencyservice emailservice frontend \
             loadgenerator paymentservice productcatalogservice recommendationservice shippingservice; do
      d=microservices-demo/src/$s; [ $s = cartservice ] && d=$d/src
      docker build --platform linux/arm64 --build-arg BUILDPLATFORM=linux/arm64 \
        --build-arg TARGETARCH=arm64 --build-arg TARGETOS=linux -t gitsize-lab/$s:v0.10.7-arm64 $d
      kind load docker-image gitsize-lab/$s:v0.10.7-arm64 --name gitsize
    done

If builds fail with `error getting credentials ... docker-credential-desktop`, put Docker
Desktop's helpers on PATH first: `export PATH=/Applications/Docker.app/Contents/Resources/bin:$PATH`.

## Apply (lab context only)

    kubectl --kubeconfig ~/.kube/gitsize-kind.yaml --context kind-gitsize -n boutique apply -f boutique/manifests.yaml

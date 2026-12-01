# displayscreen

Nuxt-app som visar bilder från en Google Drive-mapp som slideshow.
Deployas till `spc.simonbrundin.com` i klustret `cluster1` (Flux, manifests i
`environments/permanent/prod/`).

## Releaser

1. `git tag v1.0.7 && git push origin v1.0.7`
   GitHub Actions bygger en **multi-arch**-image (`linux/amd64` + `linux/arm64`)
   och pushar den till `ghcr.io/simonbrundin/spc-displayscreen:v1.0.7`.
2. Sätt `image:` i `environments/permanent/prod/deployment.yaml` till taggen.
   Flux applicerar inom någon minut.
3. Kolla att poden startar: `kubectl get pods -n displayscreen`

Viktigt: bygg **inte** bilden manuellt med en vanlig `docker build` – den blir
amd64-only och poden crashloopar med `exec format error` på klustrets arm64-noder.
Verifiera en publicerad image med
`docker buildx imagetools inspect ghcr.io/simonbrundin/spc-displayscreen:<tag>`.

# Displayscreen dokumentation

Displayscreen visar bilder från Google Drive som en slideshow.

## Översikt

- Appen hämtar bilder från en Drive-mapp med ett tjänstekonto.
- Slideshowen visar bilder i tur och ordning.
- Tjänsten har ingen databas.

## Arkitektur

- App: `nuxt/` i repot.
- Deploy: deployment `spc-displayscreen` i namespace `displayscreen`.
- Manifests: `environments/permanent/prod`.
- Flux-kustomization: `spc-displayscreen`.
- URL: `https://spc.simonbrundin.com`.

## Hemligheter

- `displayscreen-secrets` innehåller `google-drive-folder-id` och `google-service-account-key`.
- Hemligheterna är krypterade med SOPS.

## Release

- Skapa och pusha en tagg `vX.Y.Z`.
- GitHub Actions bygger en multi-arch-image.
- Uppdatera `image:` i `environments/permanent/prod/deployment.yaml`.
- Följ deploymenten i namespace `displayscreen`.

## Länkar

- [Runbook](runbook.md)
- [README](../README.md)

# Runbook: spc-displayscreen

Slideshow som visar bilder från en Google Drive-mapp på
`spc.simonbrundin.com`.

| | |
|---|---|
| URL | <https://spc.simonbrundin.com> |
| Namespace | `displayscreen` |
| Flux-kustomization | `spc-displayscreen` i `flux-system` (källa: `github.com/simonbrundin/displayscreen`) |
| Manifests | `environments/permanent/prod` |
| CI | `.github/workflows/docker.yml` |

## Vad tjänsten gör

Nuxt-appen kör som deployment `spc-displayscreen` (1 replika) på port 3000 och
hämtar bilder från Google Drive med ett tjänstekonto. Den visar bilder i en
slideshow (`NUXT_PUBLIC_SLIDE_INTERVAL=15000` ms, uppdaterar efter
`NUXT_PUBLIC_IMAGES_BEFORE_REFRESH=10` bilder).

Service `spc-displayscreen-service:80` bakom HTTPRoute `spc-display-route` via
`simons-gateway` i namespace `envoy`. Probes går mot `/api/images` på port 3000.

## Deploy och release

Releaserna är taggstyrda - se även repots README:

1. Skapa och pusha en tagg:

   ```bash
   git tag v1.0.9 && git push origin v1.0.9
   ```

   `.github/workflows/docker.yml` bygger en **multi-arch**-image
   (`linux/amd64` + `linux/arm64`) och publicerar
   `ghcr.io/simonbrundin/displayscreen:v1.0.9`.

2. Peka om `image:` i `environments/permanent/prod/deployment.yaml` till den nya
   taggen och merga/committa till `main`. Flux applicerar inom någon minut.
3. Kontrollera podden:

   ```bash
   kubectl --context admin@cluster1 -n displayscreen get pods
   kubectl --context admin@cluster1 -n displayscreen logs deploy/spc-displayscreen --tail=100
   flux reconcile kustomization spc-displayscreen --with-source --context admin@cluster1
   ```

Viktigt: bygg **aldrig** bilden manuellt med en vanlig `docker build` - den blir
amd64-only och podden kraschar med `exec format error` på klustrets arm64-noder.
Verifiera en publicerad image med:

```bash
docker buildx imagetools inspect ghcr.io/simonbrundin/displayscreen:<tag>
```

## Rollback

Sätt föregående tagg i `environments/permanent/prod/deployment.yaml` och merga
till `main` (eller `git revert`). Flux deployar taggen. Ingen databas eller
persistent tillstånd att rulla tillbaka.

## Databas och backup

Ingen databas. Bilder och tjänstekonto ligger hos Google Drive/Google Cloud;
inget persistent tillstånd i klustret.

## Hemligheter

SOPS-krypterade filer i `environments/permanent/prod/secrets/`, dekrypteras av
Flux med `sops-age`. Klartext ligger i 1Password.

| Secret | Innehåll (namn) |
|---|---|
| `displayscreen-secrets` | `google-drive-folder-id`, `google-service-account-key` |
| `ghcr-secret` | image-pull-credentials till GHCR |

## Felsökning

- **Poden kraschar med `exec format error`:** imagen är amd64-only. Bygg om via
  tagg-workflowet (multi-arch) och uppdatera taggen.
- **Slideshowen är tom eller `/api/images` failar:** kontrollera att
  `displayscreen-secrets` finns och att tjänstekontot har åtkomst till Drive-mappen
  (`google-drive-folder-id`).
- **Podd startar inte:** probes mot `/api/images`; `kubectl -n displayscreen
  describe pod` och loggarna.

## Eskalering

Ägare: `simonbrundin`. Tier: 2. Se tjänstens sida i katalogen för status och
beroenden.

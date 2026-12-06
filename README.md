# SOMBE, applications publiées

Ce dépôt contient les fichiers d'installation (APK) de l'application SOMBE pour Android, signés par l'équipe SOMBE.

## Quelle version choisir

| Ce que tu vois sur la page | Ce que c'est |
|---|---|
| **Pre-release** (case orange), nom `v0.0.1-rc.N` | **SOMBE PRÉ-PRODUCTION** : l'application de test, sur un réseau d'essai. Elle ne manipule aucun vrai argent. |
| **Latest** (version normale), nom `v0.0.1` | L'application publique. Pas encore publiée. |

Si tu n'es pas testeur de SOMBE, tu n'as rien à installer ici.

## Vérifier un fichier avant de l'installer

Chaque version contient l'APK `sombe-staging-<version>.apk` et un fichier `SHA256SUMS`. Le SHA-256 est l'empreinte du fichier : si un seul octet change, l'empreinte change.

1. Télécharge l'APK et `SHA256SUMS` dans le même dossier.
2. Dans un terminal, depuis ce dossier :

   ```bash
   sha256sum -c SHA256SUMS
   ```

   Tu dois lire `OK` à côté du nom de l'APK.
3. L'empreinte attendue est aussi écrite dans les notes de la version. Compare-la avec celle que tu as calculée.

## Vérifier qui a signé l'application

Avec `apksigner` (outils Android), l'empreinte du certificat de l'application de pré-production est :

```
2A:63:1F:22:2B:7C:59:98:F2:25:AB:45:DC:15:D2:B3:AE:D1:51:4A:60:78:C0:8A:AE:39:A1:30:C7:50:54:D5
```

```bash
apksigner verify --print-certs sombe-staging-<version>.apk
```

La ligne `Signer #1 certificate SHA-256 digest` doit donner la même suite de caractères, sans les deux-points et en minuscules.

Un APK dont l'empreinte du certificat est différente n'a pas été signé par l'équipe SOMBE : ne l'installe pas.

## Vérifier d'où vient le fichier (cosign)

Chaque version contient aussi un fichier `<nom de l'APK>.sigstore.json`. C'est une signature Sigstore, faite par la chaîne de fabrication de SOMBE au moment de la publication, sans clé à garder : elle prouve que l'APK sort bien de cette chaîne, et pas d'ailleurs. La signature est aussi inscrite dans un journal public (Rekor), où personne ne peut l'effacer.

1. Installe `cosign` (version 3 ou plus récente) : voir https://docs.sigstore.dev/cosign/system_config/installation/
2. Télécharge l'APK et son fichier `.sigstore.json` dans le même dossier.
3. Pour une **pré-version** (`v0.0.1-rc.N`), depuis ce dossier, en remplaçant `<version>` par le nom de la version :

   ```bash
   cosign verify-blob \
     --bundle sombe-staging-<version>.apk.sigstore.json \
     --certificate-identity https://github.com/sombeProject/sombe-wallet-deploy/.github/workflows/deploy-pp.yml@refs/heads/main \
     --certificate-oidc-issuer https://token.actions.githubusercontent.com \
     sombe-staging-<version>.apk
   ```

   Pour la **version publique**, quand elle existera, le fichier s'appelle `sombe-mainnet-<version>.apk` et l'identité finit par `deploy-prod.yml@refs/heads/main` au lieu de `deploy-pp.yml@refs/heads/main`.
4. Tu dois lire `Verified OK`.

Copie l'identité exactement, sans rien changer. Si `cosign` répond par une erreur (par exemple `no matching CertificateIdentity`), le fichier n'a pas été publié par la chaîne de SOMBE, ou il a changé depuis : ne l'installe pas.

Ces trois contrôles se complètent : le SHA-256 dit que le fichier est intact, l'empreinte du certificat dit que l'équipe SOMBE l'a signé, et `cosign` dit qu'il sort de sa chaîne de fabrication.

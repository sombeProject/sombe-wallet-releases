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

## Ce qui n'est pas encore là

Une preuve publique de la façon dont le fichier a été construit (quel code, quelle chaîne de fabrication) est prévue, mais n'existe pas encore. Aujourd'hui, la confiance repose sur le SHA-256 et sur l'empreinte du certificat ci-dessus.

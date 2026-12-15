# API des logos des établissements de l'académie de Solvaria

API permettant de consulter les logos des établissements scolaires de Solvaria à partir de leur identifiant UAI/RNE.

## Présentation

Cette API centralise les références des logos des établissements scolaires afin de faciliter leur intégration dans les services numériques de Solvaria.

Chaque établissement dispose d'une ressource accessible à partir de son identifiant NSE/RSE.

## Endpoint

```http
GET https://api.ac-solvaria.indevs.in/public/api/etablissements/{NSE}/logo
```

### Exemple

```http
GET https://api.ac-solvaria.indevs.in/public/api/etablissements/9901847C/logo
```

La réponse correspond directement au fichier image du logo de l'établissement.

## Fonctionnement

- Identification de l'établissement par son UAI/RNE.
- Association de chaque identifiant à une URL de logo.
- Stockage des références dans Cloudflare KV.
- Distribution des images par Cloudflare Workers.

## Formats pris en charge

Les formats dépendent des images hébergées et des ressources enregistrées :

- PNG
- JPEG
- WebP
- SVG

## Licence et conditions d'utilisation

Les logos sont soumis à une licence propriétaire.

La consultation publique via l'API ne constitue pas une autorisation de reproduction, de modification, de redistribution ou de réutilisation.

Toute utilisation autre que la simple consultation nécessite une autorisation préalable de l'autorité compétente.

Consultez le fichier `LICENSE.md` pour connaître les conditions applicables.

## Infrastructure

- Cloudflare Workers
- Cloudflare KV
- GitHub

---

**Autorité académique de Solvaria**

*Infrastructure numérique académique.*

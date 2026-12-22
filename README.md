# WestAfriDeal (interface)

Interface d'un comparateur de prix pour les annonces Facebook Marketplace en Afrique de l'Ouest. On cherche un article dans plusieurs villes, puis on compare les prix trouvés.

**Démo :** https://west-afrideal.vercel.app

![Page d'accueil de WestAfriDeal](docs/apercu.webp)

Ce dépôt contient uniquement l'interface. La collecte des annonces est faite par une API Django séparée, dans un dépôt privé.

## Ce que fait l'interface

- **Recherche :** mot-clé, une ou plusieurs villes, prix minimum et maximum.
- **Résultats :** tri par prix ou par ville, chargement progressif au défilement, fiche dans une fenêtre, lien vers l'annonce d'origine.
- **Cache local :** la dernière recherche est gardée 10 minutes dans le navigateur pour ne pas solliciter l'API pour rien.
- **Thèmes :** clair, sombre et trois palettes de couleurs.

## Stack

Next.js 16 (App Router, routes parallèles et interceptées), React 19, TypeScript, Tailwind CSS 4, Radix UI.

## Architecture

```text
app/
  page.tsx                 page de présentation
  LookForProduct/          recherche, en routes parallèles :
    @Navigation/           formulaire
    @ResultPage/           résultats
    @modal/                fiche produit
  api/search/route.ts      relais vers l'API de collecte
src/components/            formulaire, résultats, fiche, contexte de recherche
```

Le navigateur n'appelle jamais l'API de collecte. Il passe par `app/api/search`, qui ajoute la clé côté serveur, de sorte qu'elle n'arrive pas dans le code client.

## Lancer en local

Prérequis : Node.js 20.9 ou plus récent, et pnpm.

```bash
git clone https://github.com/karaag2/westAfrideal-frontend.git
cd westAfrideal-frontend
pnpm install
pnpm dev
```

Variables d'environnement, dans `.env.local` :

| Variable | Rôle |
|---|---|
| `BACKEND_API_URL` | Adresse de l'API de collecte. Par défaut : `http://127.0.0.1:8000/api/scrape/` |
| `BACKEND_API_KEY` | Clé envoyée à l'API dans l'en-tête `X-API-KEY` |

Sans API disponible, la page de présentation fonctionne mais la recherche renvoie une erreur.

## Statut

Prototype. Les prix, le témoignage et les chiffres de la page de présentation sont des exemples. L'API de collecte fonctionne en local et a été testée avec un petit groupe, à travers un tunnel ngrok. Elle n'est pas encore en production, car Facebook bloque les serveurs de data center : sur la démo en ligne, la recherche n'est donc pas disponible.

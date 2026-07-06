# Gbénu

Gbénu est une plateforme EdTech propulsée par l'IA, pensée pour la jeunesse africaine. Elle propose un apprentissage adaptatif en plusieurs langues africaines (français, anglais, fon, mooré, kinyarwanda, swahili, hausa, yorùbá), aligné sur les curricula scolaires de la maternelle à la terminale.

## Structure du projet

```
gbenu/
├── public/
│   └── index.html          # Prototype principal (front-end)
├── netlify/
│   └── functions/
│       └── chat.js         # Fonction serverless : proxy vers l'API Anthropic
├── netlify.toml             # Configuration de déploiement Netlify
└── .gitignore
```

## Déploiement

Ce projet est configuré pour être déployé sur [Netlify](https://www.netlify.com).

### Variable d'environnement requise

Avant le déploiement, configurer dans les paramètres Netlify (Site settings → Environment variables) :

```
ANTHROPIC_API_KEY=your_api_key_here
```

⚠️ Ne jamais committer la clé API directement dans le code.

### Déploiement local (test)

```bash
npm install -g netlify-cli
netlify dev
```

## À propos

Projet finaliste du concours STIC'26 (top ~100 sur 600+ candidatures).

# Veille d'alternance à Toulouse (n8n)

Workflow n8n qui automatise ma recherche d'alternance en Master 1 dans la data,
l'IA et l'automatisation : il récupère les offres, élimine celles qui ne
correspondent pas à mon profil, puis garde une trace des meilleures dans un
Google Sheet.

## Aperçu

![Workflow n8n](images/Screenshot_workflow_altern.png)

## Fonctionnement

1. **Déclencheur** : le workflow démarre automatiquement chaque jour
2. **Collecte** : appel à l'API La Bonne Alternance (offres autour de Toulouse)
3. **Séparation** : la liste d'offres est découpée en une ligne par offre
4. **Filtre par mots-clés** : data, IA, automatisation, Python, SQL...
   (193 offres réduites à environ 5 lors de mes tests)
5. **Analyse par un LLM** (Google Gemini) : conçu pour donner à chaque offre une
   note de 0 à 10 et une justification, selon mon profil
6. **Sélection** : seules les offres notées 7 ou plus sont conservées
7. **Stockage** : ajout dans un Google Sheet, sans doublons (clé : le lien de l'offre)

## Choix techniques

- **Filtrage en amont du LLM** : le quota gratuit de l'API est faible (20 requêtes
  par jour sur le modèle utilisé), donc on n'analyse que les offres pertinentes
- **Sortie structurée** : le LLM répond en JSON, validé par un Structured Output Parser
- **Anti-doublons** : opération « Append or Update Row », avec le lien de l'offre
  comme colonne de correspondance
- **Sécurité** : aucune clé d'API dans ce dépôt, les identifiants sont créés dans n8n

## Technologies

- n8n (Community Edition, auto-hébergé)
- Docker et Docker Compose
- API REST : La Bonne Alternance
- Google Gemini (modèle de langage)
- Google Sheets (OAuth2)

## Lancer le projet

1. Installer [Docker Desktop](https://www.docker.com/products/docker-desktop/)
2. Copier `.env.example` en `.env` et remplacer la valeur par une longue clé secrète :
   ```
   N8N_ENCRYPTION_KEY=votre-cle-secrete-longue
   ```
3. Démarrer n8n :
   ```bash
   docker compose
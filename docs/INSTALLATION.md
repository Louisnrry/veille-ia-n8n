# Installation

Ce guide permet de reproduire la veille sur votre propre serveur. Comptez environ une heure.

## 1. Prérequis

| Élément | Minimum conseillé |
|---|---|
| Serveur | Linux (testé sur Ubuntu 26.04), **4 vCPU, 8 Go de RAM**, ≈ 15 Go de disque libre |
| Logiciels | Docker et Docker Compose |
| Comptes gratuits | [OpenRouter](https://openrouter.ai) (clé API), [Notion](https://www.notion.so) (intégration interne) |
| Accès | SSH **par clé uniquement** ; n8n n'est jamais exposé sur Internet (accès par tunnel SSH) |

> Sans le secours local (Ollama), 2 vCPU et 2 Go de RAM suffisent : il suffit de retirer le service `ollama` et les deux branches « local » du workflow.

## 2. Lancer n8n et Ollama

1. Copiez [`infra/docker-compose.yml`](../infra/docker-compose.yml) sur le serveur, par exemple dans `~/veille/`.
2. Vérifiez la syntaxe, puis démarrez :
   ```bash
   docker compose config --quiet && echo OK
   docker compose up -d
   ```
3. Téléchargez le modèle de secours :
   ```bash
   docker compose exec ollama ollama pull gemma3:4b
   ```
4. Vérifiez que **seul** n8n écoute, et uniquement en local :
   ```bash
   sudo ss -tulnp | grep -E "5678|11434"
   ```
   Une seule ligne attendue : `127.0.0.1:5678`. Ollama (11434) ne doit **pas** apparaître : il n'est joignable que par n8n, sur le réseau Docker interne.
5. Depuis votre ordinateur, ouvrez un tunnel SSH, puis `http://localhost:5678` :
   ```bash
   ssh -L 5678:localhost:5678 utilisateur@votre-serveur
   ```

## 3. Préparer la base Notion

Créez une base de données avec **exactement** ces colonnes (le nom compte, accents compris) :

| Colonne | Type |
|---|---|
| Titre | Titre |
| Date | Date |
| Source | Sélection |
| URL | URL |
| Note | Nombre |
| Résumé | Texte |
| Points clés | Texte |
| Sujet | Texte |
| Pourquoi retenu | Texte |
| Titre original | Texte |
| Texte complet | Case à cocher |
| Moteur IA | Sélection |

Ajoutez une vue **Calendrier** basée sur la colonne *Date*. Créez ensuite une intégration interne sur `notion.so/profile/integrations` et **connectez-la à la page** qui contient la base (menu `•••` → *Connexions*).

## 4. Créer les credentials dans n8n

Les secrets se saisissent **uniquement** dans n8n → *Credentials*, jamais dans un fichier.

| Credential (nom attendu par le workflow) | Type | Réglage |
|---|---|---|
| `OpenRouter account` | OpenRouter API | votre clé OpenRouter |
| `Notion – Veille` | Notion API | le secret de l'intégration (`ntn_…`) |
| `Ollama – VPS` | Ollama API | Base URL `http://ollama:11434`, pas de clé |

## 5. Importer le workflow

1. Dans n8n : *Create workflow* → menu `…` → **Import from File** → [`workflow/veille-auto.json`](../workflow/veille-auto.json).
2. Ouvrez chaque nœud qui affiche un avertissement et choisissez le bon credential.
3. Dans le nœud **créer la page** (Notion), remplacez `REMPLACER_PAR_L_ID_DE_VOTRE_BASE_NOTION` en choisissant votre base dans la liste.
4. Adaptez la liste des sources dans le nœud **création tableau** si vous le souhaitez.
5. Vérifiez que n8n est réglé sur votre fuseau horaire (`GENERIC_TIMEZONE` dans le `docker-compose.yml`). Le déclencheur est réglé sur **6 h 00**.

## 6. Tester, puis publier

1. Cliquez sur **Execute workflow** : comptez 5 à 15 minutes. Les fiches apparaissent dans Notion.
2. Pour tester le secours : donnez un faux nom de modèle aux nœuds OpenRouter (par exemple `test/panne:free`), relancez, puis **remettez les vrais noms**.
3. Cliquez sur **Publish** : la veille tourne seule chaque matin.

## Dépannage rapide

| Symptôme | Piste |
|---|---|
| Une source RSS ne renvoie jamais d'article | Certains sites bloquent le nom `rss-parser` du nœud RSS Read : lisez le flux avec un HTTP Request (User-Agent de navigateur) + un nœud XML, comme pour TechCrunch dans le workflow |
| Ollama répond `token repeat limit reached` | Le petit modèle « boucle » : température ≥ 0.6 et *Repetition Penalty* 1.1 |
| `Cannot convert undefined or null to object` après Ollama | Avec *Output Format = JSON*, Ollama renvoie des champs déjà lus, sans champ `text` : les nœuds « lire la réponse » et « lire le résumé » du workflow gèrent déjà les deux formes |
| Le modèle gratuit OpenRouter renvoie `Rate limit reached` | Quota de 50 requêtes par jour, ou fournisseur saturé : réessayez plus tard ou changez de modèle `:free` |

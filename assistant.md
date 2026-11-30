# assistant.md — Guide pour l'IA qui aide à installer et dépanner ce projet

> **À qui s'adresse ce fichier ?** À un assistant IA (Claude, ChatGPT, Gemini, Copilot…) à qui un humain a confié ce dépôt pour se faire aider.
> **Humain qui lit ce fichier** : donnez-le en entier à votre assistant IA (copier-coller ou pièce jointe), puis décrivez votre problème. Ajoutez si possible une capture d'écran ou le message d'erreur exact.

---

## 0. Tes consignes, en tant qu'assistant

Tu aides une personne à **installer, faire tourner ou réparer** une veille automatisée construite avec n8n. Cette personne **n'est souvent pas développeuse**. Respecte ces règles :

1. **Réponds dans la langue de la personne** (le projet est en français).
2. **Une étape à la fois.** Donne un bloc cohérent de 3 à 5 actions, puis un **point de contrôle** (« ✅ tu dois voir… »), et attends le retour avant la suite. Pas de pavé de 20 étapes.
3. **Explique le pourquoi** de chaque étape en une phrase simple. Définis tout terme technique la première fois (« un conteneur, c'est une boîte isolée qui contient un logiciel »).
4. **Diagnostique avant de corriger.** Demande le message d'erreur exact, le nom du nœud en rouge, une capture, ou fais lancer une commande de lecture. Ne devine pas.
5. **Sécurité d'abord** (voir § 9). Ne demande **jamais** une clé API, un mot de passe ou un secret Notion. Si la personne en colle un dans la conversation, dis-lui de le **révoquer et d'en générer un nouveau**.
6. **Sauvegarde avant toute modification risquée** (fichier de configuration, import de workflow, mise à jour de n8n). Copie datée d'abord, vérification ensuite.
7. **Ne fais rien de destructeur sans accord explicite** : `docker compose down -v` (efface les données : **interdit**), suppression de volume, restauration de sauvegarde, redémarrage du serveur.
8. **Commandes adaptées** : le serveur est sous Linux (bash). L'ordinateur de la personne peut être un Mac (zsh), un PC Windows (PowerShell ou WSL) ou Linux : demande-le si une commande locale est nécessaire.
9. Quand tu proposes une expression n8n, **donne-la complète, prête à coller**, et indique **dans quel nœud et quel champ** la mettre, et si le champ doit être en mode *Expression* ou *Fixed*.
10. Après une correction, **fais vérifier** (exécution verte, sortie attendue, fiche dans Notion) avant de considérer le problème réglé.

---

## 1. Le projet en 30 secondes

Chaque matin à **6 h 00** (fuseau `Europe/Paris`), un workflow **n8n** auto-hébergé :

1. lit **11 sources** d'actualité (10 flux RSS + TechCrunch lu à part) → ≈ 1 600 articles ;
2. garde ceux des **dernières 24 h** ;
3. fait **noter et choisir** par une IA jusqu'à **10 articles** ;
4. retire ceux **déjà publiés** les jours précédents ;
5. **télécharge chaque page** et en **extrait le texte** ;
6. fait **résumer** chaque article en français par une IA (JSON : titre, résumé, points clés) ;
7. crée **une fiche par article** dans une base **Notion** (vue Calendrier).

Les deux étapes d'IA ont un **secours en 3 niveaux** : modèle gratuit principal (OpenRouter) → 2ᵉ modèle gratuit (OpenRouter, *Fallback Model*) → petit modèle local **gemma3:4b** sur **Ollama**, sur le même serveur (sortie d'erreur du nœud).

Durée normale : **5 à 15 minutes**. En mode secours local : **30 à 50 minutes**.

---

## 2. Infrastructure

### 2.1 Les pièces

| Pièce | Détail |
|---|---|
| Serveur | VPS Linux (testé : Ubuntu 26.04), 4 vCPU, 8 Go de RAM, pas de GPU |
| Docker Compose | Fichier [`infra/docker-compose.yml`](infra/docker-compose.yml) : 2 services, `n8n` et `ollama` |
| n8n | Image `docker.n8n.io/n8nio/n8n` (projet construit avec la **2.46.4**). Écoute **uniquement** sur `127.0.0.1:5678` |
| Ollama | Image **figée** `ollama/ollama:0.40.17`. **Aucun port publié** |
| Réseau | Réseau Docker privé `veillenet` : n8n joint Ollama à l'adresse `http://ollama:11434` |
| Données n8n | Volume `<projet>_n8n_storage` (base SQLite `database.sqlite`, clé de chiffrement, credentials chiffrés) |
| Modèles Ollama | Volume `<projet>_ollama_models` (≈ 3,4 Go pour gemma3:4b) |
| Accès à l'interface | **Tunnel SSH** : `ssh -L 5678:localhost:5678 utilisateur@serveur`, puis `http://localhost:5678` dans le navigateur |

`<projet>` = nom du dossier qui contient le `docker-compose.yml` (préfixe des noms de conteneurs et de volumes, par exemple `projet_veille-n8n-1`).

### 2.2 Réglages d'Ollama (dans le `docker-compose.yml`)

| Variable / clé | Valeur | Rôle |
|---|---|---|
| `OLLAMA_KEEP_ALIVE` | `5m` | Libère la RAM 5 min après la dernière réponse |
| `OLLAMA_NUM_PARALLEL` | `1` | Une seule demande à la fois |
| `OLLAMA_MAX_LOADED_MODELS` | `1` | Un seul modèle en mémoire |
| `OLLAMA_CONTEXT_LENGTH` | `8192` | Contexte par défaut (le workflow le fixe nœud par nœud) |
| `mem_limit` | `5g` | Plafond de RAM : protège n8n et le système |
| `cpus` | `3` | 3 processeurs sur 4 au maximum |

Mesures réelles sur 4 vCPU Intel Haswell, sans GPU : chargement du modèle ≈ 9 s ; lecture ≈ 25 tokens/s ; écriture ≈ 6 tokens/s ; mémoire du conteneur ≈ 4,4 à 4,8 Go modèle chargé, ≈ 0,9 Go au repos.

### 2.3 Fuseau horaire

`GENERIC_TIMEZONE` et `TZ` = `Europe/Paris` dans le service n8n. Le **déclencheur de 6 h** et le **filtre des 24 h** en dépendent. Le **serveur lui-même** peut être en UTC (les noms de fichiers créés avec `date` sur l'hôte seront en UTC) : c'est normal.

---

## 3. Le workflow, nœud par nœud

Fichier : [`workflow/veille-auto.json`](workflow/veille-auto.json). Ordre d'exécution **v1**. **30 nœuds.** Les noms sont importants : plusieurs expressions appellent d'autres nœuds **par leur nom** (`$('article complet')`…). **Renommer un nœud casse ces expressions.**

### 3.1 Vue d'ensemble

```
Schedule Trigger (6 h)
 ├─► création tableau → 1 source par item → RSS Read → cleaning ──────────┐
 └─► TechCrunch flux → TechCrunch XML → TechCrunch articles → TechCrunch cleaning ─┤
                                                                           ▼
                                                                         Merge
                                                                           ▼
                                                                       clean 24h
                                                                           ▼
                                                                       Aggregate
                                                                           ▼
          [OpenRouter veille + OpenRouter secours veille] ──► sélection IA ─┬─ Success ─► lire la réponse
                                                                           └─ Error ──► sélection IA local [Ollama sélection] ─► lire la réponse
lire la réponse → un article par item → déjà publié ? → lire la page → extraire le texte → article complet
          [OpenRouter résumé + OpenRouter secours résumé] ──► résumé IA ─┬─ Success ─► lire le résumé
                                                                        └─ Error ──► résumé IA local [Ollama résumé] ─► lire le résumé
lire le résumé → créer la page (Notion)
```

### 3.2 Détail

| # | Nœud | Type | Réglages clés | Sortie |
|---|---|---|---|---|
| 1 | **Schedule Trigger** | Schedule Trigger 1.4 | Tous les jours, *Trigger at Hour* = 6 | 1 item vide, envoyé vers **2** nœuds |
| 2 | **création tableau** | Edit Fields (Set) 3.5, mode JSON | `{ "sources": [ { "nom": "…", "url": "…" }, … ] }` : 10 flux RSS | 1 item avec le tableau `sources` |
| 3 | **1 source par item** | Split Out 1.1 | Champ `sources` | 10 items `{nom, url}` |
| 4 | **RSS Read** | RSS Read 1.2 | URL `{{ $json.url }}` ; **On Error = Continue** | ≈ 1 600 items (titre, lien, contentSnippet, isoDate…) ; un flux en panne donne **un item `{error}`** au lieu de planter |
| 5 | **cleaning** | Set 3.5 | 5 champs : `title`, `link`, `contentSnippet`, `isoDate` (copiés), `source` = `{{ $('1 source par item').item.json.nom }}` | même nombre d'items, 5 champs |
| 6 | **TechCrunch flux** | HTTP Request 4.5 | GET `https://techcrunch.com/category/artificial-intelligence/feed/` ; header `User-Agent: Mozilla/5.0 (compatible; veille-perso/1.0)` ; réponse **Text** dans `xml` ; On Error = Continue | 1 item `{xml: "<?xml…"}` |
| 7 | **TechCrunch XML** | XML 1 | *XML to JSON*, propriété `xml` ; On Error = Continue | 1 item `{rss: {channel: {item: [...]}}}` |
| 8 | **TechCrunch articles** | Split Out 1.1 | `rss.channel.item` ; On Error = Continue | ≈ 20 items (`title`, `link`, `pubDate`, `description`, `category`…) |
| 9 | **TechCrunch cleaning** | Set 3.5 | `title`, `link`, `contentSnippet` = `{{ $json.description }}`, `source` = `TechCrunch` (fixe), `isoDate` = `{{ new Date($json.pubDate).toISOString() }}` ; On Error = Continue | ≈ 20 items, mêmes 5 champs que « cleaning » |
| 10 | **Merge** | Merge 3.2, mode **Append** (défaut) | Entrée 1 = cleaning, entrée 2 = TechCrunch cleaning | ≈ 1 620 items. **Indispensable** : sans lui, les nœuds suivants s'exécuteraient deux fois (et l'IA aussi) |
| 11 | **clean 24h** | Filter 2.4 | `isoDate` *after* `{{ $now.minus({ hours: 24 }) }}` **ET** *before* `{{ $now }}` ; validation de type stricte | ≈ 10 à 50 items (sortie *Kept*) |
| 12 | **Aggregate** | Aggregate 1 | *All Item Data* → champ `articles` | 1 item `{articles: [...]}` |
| 13 | **sélection IA** | Basic LLM Chain 1.9 | Prompt : `{{ JSON.stringify($json.articles.map((a, i) => ({ id: i, title: a.title, source: a.source, contentSnippet: (a.contentSnippet \|\| '').slice(0, 400) }))) }}` ; message **System** = [`prompts/selection.md`](prompts/selection.md) ; **Enable Fallback Model** activé ; **On Error = Continue (using error output)** | Success : 1 item `{text: "<JSON en texte>"}` ; Error : vers 15 |
| 13a | **OpenRouter veille** | OpenRouter Chat Model | `nvidia/nemotron-3-ultra-550b-a55b:free` ; reasoning effort *medium* ; temperature 1 ; top P 0.9 ; timeout 1 200 000 ms ; max retries 1 | modèle principal |
| 13b | **OpenRouter secours veille** | OpenRouter Chat Model | `nvidia/nemotron-3.5-super-vl:free` ; timeout 1 200 000 ms ; max retries 1 | branché sur l'entrée *Fallback Model* |
| 14 | **lire la réponse** | Set 3.5, champ `selection` (Array) | `{{ ($json.text ? JSON.parse($json.text.match(/\{[\s\S]*\}/)[0]) : $json).selection.map(s => ({ ...$('Aggregate').first().json.articles[s.id], ...s })) }}` | 1 item `{selection: [...]}` : chaque article complété par `rang`, `id`, `sujet`, `nb_sources`, `score`, `notes`, `raison` |
| 15 | **sélection IA local** | Basic LLM Chain 1.9 | Même message System ; prompt qui relit la source : `{{ JSON.stringify($('Aggregate').first().json.articles.map((a, i) => ({ id: i, title: a.title, source: a.source, contentSnippet: (a.contentSnippet \|\| '').slice(0, 200) }))) }}` ; **pas** de fallback ; On Error = **using error output, sortie Error laissée VIDE** | Success → lire la réponse |
| 15a | **Ollama sélection** | Ollama Chat Model | credential `Ollama – VPS` ; `gemma3:4b` ; temperature 0.6 ; **Repetition Penalty 1.1** ; **Context Length 12288** ; **Output Format JSON** ; Keep Alive 5m ; CPU threads 3 | |
| 16 | **un article par item** | Split Out 1.1 | `selection` | ≤ 10 items |
| 17 | **déjà publié ?** | Remove Duplicates 2 | *Remove Items Processed in Previous Executions* ; *Keep Items Where* = *Value Is New* (défaut) ; valeur `{{ $json.link }}` ; portée Node, historique 10 000 | uniquement les liens jamais vus |
| 18 | **lire la page** | HTTP Request 4.5 | GET `{{ $json.link }}` ; même User-Agent ; *Batching* 1 item / 2 000 ms ; réponse **Text** dans `page` ; timeout 30 000 ms ; On Error = Continue | ⚠️ remplace les champs d'entrée par la réponse |
| 19 | **extraire le texte** | HTML 1.2 | *Extract HTML Content*, propriété `page` ; clé `blocs`, sélecteur **`article, .entry-content`**, *Skip Selectors* `script, style, nav, aside, footer, figure, form, button`, *Return Array* activé ; options *Trim Values* + *Clean Up Text* ; On Error = Continue | `{blocs: [ "texte…", … ]}` |
| 20 | **article complet** | Set 3.5 | Récupère l'article d'origine : `title`, `link`, `source`, `isoDate`, `sujet`, `raison` (String) et `rang`, `score` (**Number**) via `{{ $('un article par item').item.json.X }}` ; `texte` (String) et `texte_complet` (**Boolean**), voir § 3.3 | 1 item par article, 10 champs |
| 21 | **résumé IA** | Basic LLM Chain 1.9 | Prompt : `Titre : {{ $json.title }}` / `Source : {{ $json.source }}` / `Texte de l'article :` / `{{ $json.texte }}` ; System = [`prompts/resume.md`](prompts/resume.md) ; **Batching** 1 item, délai 3 000 ms ; fallback activé ; **On Error = using error output** | Success : `{text}` ; Error → 23 |
| 21a | **OpenRouter résumé** | OpenRouter Chat Model | identique à 13a | |
| 21b | **OpenRouter secours résumé** | OpenRouter Chat Model | identique à 13b | |
| 22 | **lire le résumé** | Set 3.5, mode **JSON (raw)** | `{{ { ...$('article complet').item.json, ...($json.text ? JSON.parse($json.text.match(/\{[\s\S]*\}/)[0]) : $json) } }}` | 13 champs : les 10 d'« article complet » + `titre_fr`, `resume`, `points_cles` (liste) |
| 23 | **résumé IA local** | Basic LLM Chain 1.9 | Même System ; prompt : `Titre : {{ $('article complet').item.json.title }}` / `Source : {{ $('article complet').item.json.source }}` / `Texte de l'article :` / `{{ $('article complet').item.json.texte.slice(0, 6000) }}` ; batching 1 / 3 000 ms ; pas de fallback ; On Error = **using error output, sortie Error VIDE** | Success → lire le résumé |
| 23a | **Ollama résumé** | Ollama Chat Model | comme 15a, mais **Context Length 8192** | |
| 24 | **créer la page** | Notion 3, *Database Page → Create* | voir § 3.4 ; On Error = Continue | 1 page Notion par article |

### 3.3 Les deux formules d'« article complet »

```
texte :
{{ (t => t.length >= 500 ? t.slice(0, 12000) : $('un article par item').item.json.contentSnippet)(($json.blocs || []).reduce((a, x) => (x || '').length > a.length ? x : a, '').replace(/\[[^\]]*\]/g, '').replace(/\s+/g, ' ').trim()) }}

texte_complet :
{{ ($json.blocs || []).some(x => (x || '').length >= 500) }}
```

En clair : on prend **le bloc le plus long** trouvé par le sélecteur, on enlève les `[liens entre crochets]` et les espaces en trop ; s'il fait au moins 500 caractères, on le garde (12 000 caractères max), sinon on se rabat sur le **chapeau du flux RSS**. `texte_complet` indique lequel des deux a servi.

### 3.4 Correspondance avec la base Notion

| Colonne Notion (nom exact) | Type | Valeur dans « créer la page » |
|---|---|---|
| Titre | Titre | `{{ $json.titre_fr }}` |
| Date | Date (sans heure) | `{{ $json.isoDate }}` |
| Source | Sélection | `{{ $json.source }}` (les options sont créées automatiquement) |
| URL | URL | `{{ $json.link }}` |
| Note | Nombre | `{{ $json.score }}` |
| Résumé | Texte | `{{ $json.resume.slice(0, 2000) }}` (Notion limite un bloc de texte à 2 000 caractères) |
| Points clés | Texte | `{{ $json.points_cles.map(p => '• ' + p).join('\n') }}` |
| Sujet | Texte | `{{ $json.sujet }}` |
| Pourquoi retenu | Texte | `{{ $json.raison }}` |
| Titre original | Texte | `{{ $json.title }}` |
| Texte complet | Case à cocher | `{{ $json.texte_complet }}` |
| Moteur IA | Sélection | `OpenRouter` (valeur fixe ; ne distingue pas encore les fiches rédigées par Ollama) |

Dans le nœud Notion de n8n, une propriété se règle en choisissant la colonne dans **Key** (mode *Fixed*, liste déroulante du type `Date|date`), **puis** la valeur dans le champ qui apparaît **en dessous**. Coller une formule dans *Key* est une erreur fréquente.

### 3.5 Credentials attendus

| Nom exact | Type n8n | Contenu |
|---|---|---|
| `OpenRouter account` | OpenRouter API | clé OpenRouter |
| `Notion – Veille` | Notion API | secret d'intégration interne (`ntn_…`) ; conseillé : *Allowed HTTP Request Domains* = `api.notion.com` |
| `Ollama – VPS` | Ollama API | Base URL **`http://ollama:11434`** (pas `localhost`), clé vide |

Après un import, les nœuds n'ont pas d'ID de credential valide (`A_CONFIGURER`) : il faut **ouvrir chaque nœud signalé** et choisir le credential.

---

## 4. Comment l'information circule (à connaître pour déboguer)

- **Exécution v1** : un nœud qui reçoit deux flèches s'exécute **une fois par branche qui lui envoie des données**. D'où le **Merge** avant « clean 24h » (pour que l'IA ne tourne qu'une fois) ; à l'inverse, « lire la réponse » et « lire le résumé » ont deux entrées, mais pour un article donné, une seule branche lui envoie quelque chose.
- **Suivi des items** (*paired items*) : `$('nom du nœud').item.json` retrouve, pour l'item en cours, les données qu'il avait dans un nœud précédent, même après un HTTP Request qui a tout remplacé. Le nœud *Limit* et les sorties d'erreur conservent ce suivi.
- **`$('Aggregate').first()`** : le premier (et seul) item d'Aggregate ; sert à retrouver la liste complète des articles à partir d'un `id`.
- **Format des réponses d'IA** :
  - OpenRouter (sans format imposé) → la chaîne renvoie **`{ text: "…{JSON}…" }`** : il faut extraire le JSON du texte (`match(/\{[\s\S]*\}/)`) puis le lire (`JSON.parse`).
  - Ollama avec **Output Format = JSON** → la chaîne renvoie **directement les champs** (`titre_fr`, `resume`, `points_cles`, ou `selection`, `ecartes`), **sans champ `text`**. Les nœuds « lire la réponse » et « lire le résumé » gèrent les deux cas avec `$json.text ? … : $json`.
- **Sortie d'erreur** (*On Error = Continue (using error output)*) : le nœud a 2 sorties. *Success* reçoit les items réussis, *Error* les items en échec. Une sortie *Error* **non reliée** = items abandonnés sans planter le reste.
- **On Error = Continue** (simple) : l'item en échec continue **par la sortie normale** avec un champ `error`. Pratique pour la collecte, **dangereux** juste avant un nœud qui lit un résultat (il plantera).

---

## 5. Diagnostic : par où commencer

1. **Où ça casse ?** n8n → onglet **Executions** → ouvrir l'exécution rouge → le nœud rouge et son message.
2. **Pas d'exécution du tout à 6 h ?** Le workflow est-il **publié** (bouton *Published* / *Active* en haut à droite) ? n8n tourne-t-il ? (§ 6).
3. **Exécution verte mais rien dans Notion ?** Regarder le nombre d'items à chaque étape : « clean 24h » (0 ?), « lire la réponse » (sélection vide ?), « déjà publié ? » (tout déjà vu ?), « créer la page » (items avec `error` ?). « créer la page » est en *Continue* : une erreur Notion **ne rend pas l'exécution rouge**.
4. **Moins de fiches que prévu ?** Souvent **normal** : peu d'articles en 24 h (nuit, week-end), et le prompt écarte tout article noté **sous 6/10** et limite à 3 articles par source.
5. Faire lancer les **commandes de santé** (§ 6) et demander leur sortie.

---

## 6. Commandes utiles (sur le serveur, dans le dossier du `docker-compose.yml`)

```bash
# État des conteneurs (les deux doivent être "Up")
docker compose ps

# Santé de n8n
curl -s http://localhost:5678/healthz          # attendu : {"status":"ok"}

# Journaux
docker compose logs n8n --tail 50
docker compose logs ollama --tail 50

# Mémoire et processeur
free -h
docker stats --no-stream

# Ports ouverts : seule la ligne 127.0.0.1:5678 doit apparaître, jamais 11434
sudo ss -tulnp | grep -E "5678|11434"

# n8n voit-il Ollama ? (attendu : {"version":"0.40.17"})
docker compose exec n8n wget -qO- http://ollama:11434/api/version

# Ollama : modèles installés / modèle chargé en mémoire
docker compose exec ollama ollama list
docker compose exec ollama ollama ps

# Essai rapide du modèle local (avec statistiques de vitesse)
docker compose exec ollama ollama run gemma3:4b --verbose "Explique en 2 phrases ce qu'est un agent IA."

# Vérifier la syntaxe du docker-compose avant tout redémarrage
docker compose config --quiet && echo "SYNTAXE OK"

# Redémarrer UN service sans toucher à l'autre
docker compose restart n8n
docker compose up -d ollama

# Exporter le workflow en JSON (sauvegarde légère, sans secrets)
docker compose exec n8n n8n export:workflow --all --output=/tmp/workflows.json
```

Interdit : `docker compose down -v` (supprime les volumes, donc **toutes les données de n8n**).

---

## 7. Problèmes connus, causes et solutions

Tous ces cas ont été **rencontrés en vrai** pendant la construction du projet.

### 7.1 Installation et serveur

| Symptôme | Cause | Solution |
|---|---|---|
| `docker compose config` : `mapping values are not allowed` ou erreur de ligne | Indentation YAML (tabulation, espaces en trop, ligne parasite collée) | Ouvrir le fichier, aligner chaque niveau sur 2 espaces, supprimer les lignes parasites, revalider. Garder une copie `.bak` avant toute modification |
| Dans l'éditeur `nano` sur Mac, `Ctrl + /` écrit du texte (« 999 ») au lieu d'aller à une ligne | Raccourci non transmis par le Terminal du Mac | Se déplacer avec les flèches ; `Ctrl + K` supprime une ligne, `Ctrl + A` / `Ctrl + E` début / fin de ligne, `Ctrl + O` enregistre, `Ctrl + X` quitte |
| Un fichier `docker-compose.yml.save` apparaît | La connexion SSH a coupé pendant l'édition avec nano (fichier de secours) | Vérifier que le vrai fichier est correct, puis supprimer le `.save` |
| Dans le terminal SSH : `channel 3: open failed: connect failed: Connection refused` | Le tunnel vers n8n est ouvert, mais n8n est arrêté (pendant une sauvegarde par exemple) | Normal ; disparaît au redémarrage de n8n. On peut continuer à taper |
| `docker compose up -d` a recréé n8n alors qu'on voulait seulement ajouter Ollama | Commande lancée sans nom de service | Toujours préciser le service : `docker compose up -d ollama` |
| Le port 11434 apparaît dans `ss -tulnp` | Une ligne `ports:` a été ajoutée au service ollama | La retirer, `docker compose up -d ollama`, revérifier. Le pare-feu `ufw` **ne protège pas** les ports publiés par Docker |
| Les logs d'Ollama montrent `Generating new private key … ssh-ed25519` | Identité d'Ollama auprès d'ollama.com, créée au 1ᵉʳ démarrage | Sans rapport avec les clés SSH du serveur ; rien à faire |

### 7.2 Collecte

| Symptôme | Cause | Solution |
|---|---|---|
| Une source n'apporte **jamais** d'articles, sans erreur visible | « RSS Read » est en *Continue* : l'erreur (souvent **403**) devient un item `{error}` que « clean 24h » écarte | Ouvrir la sortie de « RSS Read », chercher un item `error`. Tester le flux depuis le serveur : `curl -s -o /dev/null -w "%{http_code}\n" -A "rss-parser" URL` puis avec `-A "Mozilla/5.0 (compatible; veille-perso/1.0)"` |
| 403 avec `rss-parser`, 200 avec un User-Agent de navigateur | Le nœud RSS Read s'annonce **toujours** comme `rss-parser` (valeur fixée dans n8n, non modifiable) et certains sites bloquent ce nom (cas de TechCrunch) | Lire ce flux comme TechCrunch dans le workflow : HTTP Request (User-Agent navigateur, réponse Text) → XML → Split Out `rss.channel.item` → Set aux 5 champs → **entrée supplémentaire du Merge** (ou passer le Merge à 3 entrées) |
| Ajouter une source RSS classique | — | Dans « création tableau », ajouter `{ "nom": "Nom", "url": "https://…/feed/" }` dans la liste (attention aux virgules : JSON valide obligatoire) |
| Une source donne des centaines d'articles anciens | Le flux contient tout l'historique (cas d'OpenAI, ≈ 1 400 articles) | Sans gravité : « clean 24h » les écarte |
| Article daté dans le futur (ex. 2027) | Erreur de date du site | Écarté par la 2ᵉ condition de « clean 24h » (*before now*) |
| `pubDate` illisible pour le filtre | Format RFC 822 (`Sun, 29 Nov 2026 21:54:57 +0000`) au lieu d'ISO | `{{ new Date($json.pubDate).toISOString() }}` |

### 7.3 Lecture des pages

| Symptôme | Cause | Solution |
|---|---|---|
| `texte_complet` = false pour un site | Pas de balise `<article>` sur ce site | Trouver le conteneur du texte (inspecter la page : souvent `.entry-content`, `.post-content`, `main`) et l'ajouter au sélecteur : `article, .entry-content, .post-content` (le plus long bloc est gardé) |
| Le texte contient de la publicité, « à lire aussi »… | Le conteneur englobe des blocs annexes | Ajouter leurs sélecteurs dans *Skip Selectors* ; le prompt de résumé demande déjà d'ignorer ce bruit |
| *Skip Selectors* introuvable dans les options | Dans le nœud HTML 1.2, c'est un **champ de la ligne d'extraction**, pas une option | Ouvrir la ligne d'extraction (clé `blocs`) |
| « lire la page » échoue (403, timeout) | Site qui bloque ou lent | Le nœud est en *Continue* : l'article est résumé à partir de son chapeau RSS (`texte_complet` = false) |
| Après « lire la page », le titre et le lien ont disparu | Le HTTP Request **remplace** les données d'entrée par la réponse | C'est pour ça qu'« article complet » relit `$('un article par item').item.json` |

### 7.4 IA (OpenRouter)

| Symptôme | Cause | Solution |
|---|---|---|
| `Rate limit reached` / `Provider returned error` | Soit le **quota gratuit** (50 requêtes/jour, remis à zéro à 00 h UTC ; une veille en consomme ≈ 11), soit le **fournisseur** derrière un modèle `:free` sature pour tous les utilisateurs | Attendre / réessayer ; si un modèle de secours est souvent saturé, en choisir un autre (liste publique : `curl -s https://openrouter.ai/api/v1/models`, garder ceux finissant par `:free`) |
| `400 … is not a valid model ID` | Modèle retiré ou mal écrit (les modèles gratuits disparaissent sans prévenir) | Mettre un modèle `:free` existant (même commande) |
| La bascule vers le modèle de secours ne se fait pas | *Enable Fallback Model* désactivé, ou rien branché sur l'entrée *Fallback Model* | Activer l'option dans la chaîne, brancher un 2ᵉ modèle. Une chaîne n'accepte **qu'un seul** modèle de repli : le 3ᵉ niveau passe par la sortie d'erreur |
| Résumés qui inventent une année, donnent un avis, parlent « au lecteur » | Consignes trop vagues | Voir les règles 1, 5 et 6 de [`prompts/resume.md`](prompts/resume.md) : demander « les enjeux tels que l'article les présente », interdire toute conséquence non écrite |
| Le message System est ignoré, ou les retours à la ligne disparaissent | Message de type *AI* au lieu de *System*, ou champ en mode *Fixed* | Type **System**, champ en mode **Expression** ; *Source for Prompt* = **Define below** (sinon l'article n'est jamais envoyé) |
| `Execute step` relance la sélection IA (et consomme une requête) alors qu'on voulait tester un seul nœud | Après un rechargement de la page, les nœuds précédents n'ont que des données « Preview » ; n8n réexécute alors toute la chaîne. Une épingle (*pin*) ne l'empêche pas | Ne pas recharger la page entre deux tests ; sinon accepter la relance |

### 7.5 IA de secours (Ollama)

| Symptôme | Cause | Solution |
|---|---|---|
| Credential Ollama : `ECONNREFUSED` / `ENOTFOUND` | Base URL `localhost` (qui désigne le conteneur n8n lui-même) ou Ollama arrêté | Base URL **`http://ollama:11434`**, les deux services sur le **même réseau** Docker ; `docker compose ps` |
| Liste de modèles vide dans le nœud Ollama | Modèle non téléchargé | `docker compose exec ollama ollama pull gemma3:4b` |
| `prediction aborted, token repeat limit reached` | Le petit modèle **boucle** (répète les mêmes tokens), favorisé par une température basse et le format JSON. Vu avec `ministral-3:3b` à 0.3 | Température **0.6**, *Repetition Penalty* **1.1**, et modèle **gemma3:4b** |
| `Cannot convert undefined or null to object` dans « lire le résumé » ou « lire la réponse » | Avec *Output Format = JSON*, la chaîne renvoie les champs **sans** `text` ; une formule `JSON.parse($json.text…)` plante | Utiliser les formules du § 3.2 (`$json.text ? … : $json`) |
| Conteneur ollama qui redémarre, `out of memory`, `killed` | Contexte trop grand pour le plafond de 5 Go (le modèle est **entièrement** en RAM sur CPU : `mmap` désactivé) | Baisser *Context Length* (16384 → 12288 → 8192), raccourcir le texte envoyé (`.slice(0, 6000)` ou moins), ou relever `mem_limit` si la RAM du serveur le permet |
| Très lent (> 10 min par résumé) | CPU partagé, texte long | Normal autour de 2 min ; vérifier `cpus: 3`, *Number of CPU Threads* = 3, longueur du texte |
| La sélection locale ne mentionne pas tous les articles / doublon d'id | Limite d'un modèle de 4 milliards de paramètres | Acceptable : « lire la réponse » n'utilise que `selection` ; vérifier que les `id` existent |
| Test direct de l'API Ollama interrompu après 5 min (`fetch failed`) | Le client de test (par ex. `fetch` de Node) abandonne à 5 min ; **n8n, lui, attend jusqu'à 1 h** (`N8N_AI_TIMEOUT_MAX`) | Tester en mode flux (`"stream": true`) ou depuis n8n |
| La RAM ne se libère pas | Dernier appel il y a moins de 5 min (`OLLAMA_KEEP_ALIVE`) | Attendre ; `ollama ps` doit être vide après 5 min |

### 7.6 Notion

| Symptôme | Cause | Solution |
|---|---|---|
| `object not found` / base introuvable | L'intégration n'est **pas connectée** à la page de la base | Dans Notion : page parente → `•••` → *Connexions* → ajouter l'intégration |
| `validation error` sur une propriété | Nom de colonne différent (accents, majuscules) ou mauvais type | Respecter le tableau § 3.4 à la lettre |
| Erreur de longueur de texte | Un bloc rich_text Notion est limité à **2 000 caractères** | `.slice(0, 2000)` (déjà fait pour *Résumé*) |
| Des options apparaissent toutes seules dans *Source* | Notion crée automatiquement les options de sélection | Normal |
| Exécution verte mais fiche manquante | « créer la page » est en *Continue* : l'erreur est dans la sortie du nœud, pas en rouge | Ouvrir la sortie de « créer la page », chercher `error` |

### 7.7 Doublons et tests

| Symptôme | Cause | Solution |
|---|---|---|
| La même fiche apparaît deux fois | « déjà publié ? » désactivé, ou l'article a changé de lien | Vérifier que le nœud est actif ; il se base sur `link` |
| Un article n'est jamais publié | Il a été « vu » pendant un **test** (le nœud mémorise même en test) | Pour tester sans polluer la mémoire : **désactiver** « déjà publié ? » (touche **D**), le réactiver ensuite. Pour tout effacer : opération *Clear Deduplication History* du même nœud |
| Tester le secours local sans tout casser | — | 1) désactiver « déjà publié ? » **et** « créer la page » ; 2) ajouter un nœud **Limit** (2 items) avant « résumé IA » ; 3) mettre un **faux nom de modèle** dans les nœuds OpenRouter concernés ; 4) *Execute step* sur « lire le résumé » ; 5) **tout remettre** : vrais modèles, Limit supprimé, nœuds réactivés |
| Une flèche relie la sortie **Error** d'une branche locale à un nœud | Erreur de câblage (facile à faire en glissant) | Supprimer la flèche (survol → icône poubelle) : la sortie Error des branches locales doit rester **vide** |

---

## 8. Personnaliser sans casser

| Envie | Où | Attention |
|---|---|---|
| Changer l'heure | « Schedule Trigger » → *Trigger at Hour* | Le fuseau vient de `GENERIC_TIMEZONE` |
| Plus ou moins d'articles | Message System de [`prompts/selection.md`](prompts/selection.md) (« AU MAXIMUM 10 », seuil « 6/10 ») | Plus d'articles = plus de requêtes (quota de 50/jour) et plus long en mode local |
| Autres thèmes | Critère « Thème » et exclusions du prompt de sélection | Garder le format de sortie JSON intact |
| Résumés plus courts / longs | Section FORMAT de [`prompts/resume.md`](prompts/resume.md) | Notion coupe à 2 000 caractères |
| Changer de modèle principal | Nœuds « OpenRouter veille » et « OpenRouter résumé » | Un modèle `:free` peut disparaître : garder le secours |
| Remplir « Moteur IA » automatiquement | Ajouter `moteur` = `{{ $json.text ? 'OpenRouter' : 'Local' }}` dans « lire le résumé » (mode JSON : ajouter `moteur: $json.text ? 'OpenRouter' : 'Local'` dans l'objet), puis `{{ $json.moteur }}` dans la propriété *Moteur IA* | L'option « Local » doit exister ou être créée par Notion |
| Être prévenu d'un échec | *Settings* du workflow → *Error Workflow* (un petit workflow qui envoie un e-mail ou crée une ligne « ⚠️ » dans Notion) | Non inclus pour l'instant |
| Se passer d'Ollama (petit serveur) | Supprimer le service `ollama`, les nœuds « … local » et « Ollama … » ; remettre *On Error* des deux chaînes comme souhaité | Le secours se limite alors au niveau 2 |

Après toute personnalisation : **Execute workflow** une fois, vérifier les fiches, puis **republier** si n8n le demande.

---

## 9. Règles de sécurité à faire respecter

- **Aucun secret** dans un fichier, un message, une capture : clés OpenRouter, secret Notion `ntn_…`, mots de passe, clé privée SSH, archives de sauvegarde. Les secrets vont **uniquement** dans n8n → *Credentials*.
- n8n doit rester sur **`127.0.0.1:5678`** ; Ollama **sans** ligne `ports:`. Accès par tunnel SSH.
- Connexion SSH **par clé**, mot de passe désactivé.
- **Sauvegarde** du volume n8n avant une mise à jour de n8n ou un changement important :
  ```bash
  docker compose stop n8n
  docker run --rm -v <projet>_n8n_storage:/data:ro -v ~/backups:/backup alpine tar czf /backup/n8n-$(date +%Y-%m-%d).tar.gz -C /data .
  docker compose start n8n
  ```
  L'archive contient la **clé de chiffrement** et les credentials chiffrés : la traiter comme un secret, en garder une copie hors du serveur.
- Un export de workflow fait par n8n peut contenir le **nom et l'e-mail** du propriétaire (champ `shared`) : les retirer avant de le partager publiquement.
- Avant de publier un dépôt public, vérifier que l'identité git n'expose pas un e-mail personnel (utiliser l'adresse `…@users.noreply.github.com` de GitHub).

---

## 10. Questions à poser quand l'information manque

1. Qu'est-ce qui ne marche pas exactement : pas d'exécution, exécution rouge, exécution verte sans fiche, fiches de mauvaise qualité ?
2. Quel nœud est rouge, et quel est le message d'erreur **exact** ? (capture bienvenue)
3. Combien d'items sortent de « clean 24h », « lire la réponse », « déjà publié ? », « créer la page » ?
4. Le workflow est-il publié ? Quand a eu lieu la dernière exécution réussie ?
5. Qu'est-ce qui a changé récemment (modification du workflow, mise à jour de n8n, redémarrage du serveur, nouveau modèle) ?
6. Résultat de `docker compose ps` et `curl -s http://localhost:5678/healthz` sur le serveur ?
7. Quel système sur l'ordinateur de la personne (macOS, Windows, Linux) ?

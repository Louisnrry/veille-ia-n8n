# 🛰️ Veille IA automatisée — n8n + IA open source + Notion

Chaque matin à **6 h**, un agent lit l'actualité de l'IA, du no-code et de l'automatisation, choisit les **10 articles qui comptent**, les lit **en entier**, les résume **en français** et les range dans un **calendrier Notion**. Sans moi, sans abonnement IA payant.

Projet construit pas à pas par un non-développeur, sur un petit serveur personnel.

---

## Ce que ça fait

1. **Collecte** : 11 sources (The Verge, TechCrunch, The Decoder, Siècle Digital, Korben, ActuIA, Blog du Modérateur, OpenAI, Google AI, n8n, Zapier), soit environ 1 600 articles.
2. **Filtre** : on ne garde que ceux des **dernières 24 heures**.
3. **Sélection** : une IA note chaque article sur 10 (thème, fiabilité, utilité, substance, clarté) et garde **au maximum 10 articles**, sans doublon de sujet.
4. **Dédoublonnage** : un article déjà publié un jour précédent n'est jamais repris.
5. **Lecture complète** : chaque page est téléchargée et le texte de l'article en est extrait.
6. **Résumé** : titre en français, résumé en 2 paragraphes (130 à 180 mots), 3 à 5 points clés. Consignes strictes : aucun chiffre inventé, termes techniques expliqués, ton neutre.
7. **Publication** : une fiche par article dans Notion (note, source, lien, résumé, points clés, raison du choix…), visible dans une vue Calendrier.

## Architecture

```mermaid
flowchart LR
    A[⏰ 6 h 00] --> B[10 flux RSS]
    A --> C[TechCrunch<br/>HTTP + XML]
    B --> D[Merge]
    C --> D
    D --> E[Filtre 24 h]
    E --> F{Sélection IA}
    F -->|Top 10| G[Déjà publié ?]
    G --> H[Lecture de la page<br/>+ extraction du texte]
    H --> I{Résumé IA}
    I --> J[(Notion<br/>vue Calendrier)]
```

### Le plan de secours, en 3 niveaux

Les deux étapes d'IA (sélection et résumé) ont chacune trois niveaux :

| Niveau | Modèle | Où | Quand |
|---|---|---|---|
| 1 | `nvidia/nemotron-3-ultra-550b-a55b:free` | OpenRouter (gratuit) | Tous les jours |
| 2 | `nvidia/nemotron-3.5-super-vl:free` | OpenRouter (gratuit) | Si le modèle principal échoue (option *Fallback Model* de n8n) |
| 3 | `gemma3:4b` | **Ollama, sur mon propre serveur** | Si OpenRouter entier échoue (sortie d'erreur du nœud) |

Si même le niveau 3 échoue sur un article, celui-ci est **abandonné proprement** : les autres articles continuent et la veille ne plante pas.

```mermaid
flowchart LR
    X[Article] --> N1[Nemotron 3 Ultra]
    N1 -.échec.-> N2[Nemotron 3.5 Super]
    N1 --> OK[Fiche Notion]
    N2 --> OK
    N2 -.échec.-> N3[Gemma 3 4B local<br/>Ollama]
    N3 --> OK
    N3 -.échec.-> Z[Article abandonné<br/>sans faire planter la veille]
```

## Stack

| Brique | Rôle | Coût |
|---|---|---|
| [n8n](https://n8n.io) (auto-hébergé, Docker) | Orchestration du workflow (30 nœuds) | Gratuit (open source) |
| [OpenRouter](https://openrouter.ai) | Modèles d'IA gratuits (`:free`) | 0 € (50 requêtes/jour, ≈ 11 utilisées par jour) |
| [Ollama](https://ollama.com) + Gemma 3 4B | IA de secours, sur le serveur, sans GPU | Gratuit (open source) |
| [Notion](https://notion.so) | Lecture : une fiche par article, vue Calendrier | Gratuit |
| Un VPS Linux (4 vCPU, 8 Go) | Héberge n8n et Ollama | Location du serveur |

## Un vrai matin, en chiffres

Exécution de test du 30/11/2026, en conditions réelles :

| Étape | Résultat |
|---|---|
| Articles lus | 1 638 (11 sources) |
| Publiés dans les dernières 24 h | 47 |
| Retenus par l'IA | 10 |
| Lus en texte complet | 10 / 10 |
| Fiches créées dans Notion | 10 |
| Durée totale | 14 min |

Le secours local, lui, rédige un résumé en **environ 2 minutes** (lecture ≈ 25 tokens/s, écriture ≈ 6 tokens/s sur processeur seul) : la veille arrive plus tard, mais elle arrive.

## Sécurité

- n8n n'écoute **que** sur `127.0.0.1` : on y accède par un **tunnel SSH**, jamais directement depuis Internet.
- Ollama n'a **aucun port publié** : seul n8n peut le joindre, sur le réseau Docker interne.
- SSH **par clé uniquement**, connexion par mot de passe désactivée.
- Les clés API ne sont stockées que dans les *Credentials* chiffrés de n8n. Ce dépôt n'en contient **aucune**.
- Ollama est plafonné (5 Go de RAM, 3 processeurs) et libère la mémoire 5 minutes après usage.

## Contenu du dépôt

| Chemin | Contenu |
|---|---|
| [`workflow/veille-auto.json`](workflow/veille-auto.json) | Le workflow n8n complet, à importer (credentials et ID Notion à configurer) |
| [`prompts/selection.md`](prompts/selection.md) | Le prompt de sélection (grille de notation, règles anti-doublon) |
| [`prompts/resume.md`](prompts/resume.md) | Le prompt de résumé (règles anti-invention) |
| [`infra/docker-compose.yml`](infra/docker-compose.yml) | n8n + Ollama, avec leurs limites |
| [`docs/INSTALLATION.md`](docs/INSTALLATION.md) | Le guide pour le reproduire chez vous |
| [`assistant.md`](assistant.md) | **Bloqué ?** Donnez ce fichier à votre assistant IA (Claude, ChatGPT…) : il contient tout le détail technique et les solutions aux problèmes connus |

## Limites et prochaines étapes

- [ ] Alerte (Error Workflow) si une exécution échoue
- [ ] Colonne « Moteur IA » remplie automatiquement (OpenRouter ou local)
- [ ] Nettoyage plus fin du texte extrait (liens, fins de page)
- Un modèle de 4 milliards de paramètres est un **secours**, pas un remplaçant : ses résumés sont plus simples.

## Licence

Domaine public ([The Unlicense](LICENSE)) : vous pouvez copier, modifier et réutiliser ce projet comme vous voulez, sans condition et sans avoir à me citer.

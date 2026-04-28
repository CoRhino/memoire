# Plan — Système Agentique de Gestion de Carrière Musicale
**Fichier :** plan_muz_2026.MD  
**Créé le :** 2026-04-28  
**Statut :** En exploration / À construire

---

## Contexte

Il n'existe **aucun outil open-source sur GitHub** dédié à la gestion de carrière musicale avec une architecture agentique complète (agents + skills + workflows). Le créneau est vide.

Les solutions SaaS fermées existantes (Reprtoir, Artist Growth, DropTrack) sont des CRM classiques — elles n'intègrent pas d'agents IA qui agissent de façon autonome.

**Objectif :** Construire (ou assembler) un système d'agents IA pour accompagner un musicien / label indépendant dans les tâches externes et administratives de sa carrière.

---

## Domaines de tâches prioritaires

### 1. Admin / Business
Tâches typiques :
- Rédaction et suivi de contrats
- Facturation, relances clients
- Déclarations SACEM / SOCAN / SOCAN
- Suivi des droits et royalties
- Gestion des subventions et demandes de financement

### 2. Marketing / Promo
Tâches typiques :
- **Réseaux sociaux** (minimum) : Instagram, TikTok, Facebook, YouTube
- Rédaction et planification de posts
- Gestion des hashtags, timing optimal de publication
- **Presse** : rédaction de communiqués de presse, démarchage médias
- **Playlists** : pitching Spotify éditorial, curators indépendants
- **Newsletter** : rédaction, segmentation, envoi (Mailchimp, Substack, etc.)

### 3. Distribution
Tâches typiques :
- Préparation des métadonnées (ISRC, UPC, crédits, paroles)
- Livraison aux DSP (Spotify, Apple Music, Deezer, Tidal, YouTube Music...)
- Suivi des sorties et calendrier de distribution
- Coordination avec l'agrégateur (DistroKid, TuneCore, Amuse, etc.)

### 4. Développement de Carrière
Tâches typiques :
- Sync licensing (placement en films, séries, pubs, jeux vidéo)
- Recherche de partenariats et collaborations
- Veille sur appels à projets, concours, résidences
- Développement de l'audience internationale

### 5. Préparation de Sortie (Release Prep)
Tâches typiques :
- **Fichiers audio** : checklist formats (WAV master, MP3 promo, stems), loudness normalization
- **Graphisme** : brief artwork, format par plateforme (cover 3000x3000, stories, banners)
- **EPK** (Electronic Press Kit) : bio, photos, liens, one-sheet
- Calendrier de sortie (promo → pre-save → release day → post-release)
- Pitch playlist editorial (minimum 7 semaines avant sortie sur Spotify)

### 6. Booking *(moins prioritaire)*
Tâches typiques :
- Démarchage de salles et festivals
- Gestion des riders techniques et hospitalité
- Coordination des dates de tournée
- Suivi des contrats de cession

---

## Architecture agentique envisagée

```
Musicien / Label
       │
       ▼
  [Orchestrateur]  ←── brief, objectif, deadline
       │
  ┌────┼────┬────────┬──────────────┐
  ▼    ▼    ▼        ▼              ▼
[Admin] [Marketing] [Distro] [Career Dev] [Release Prep]
Agent   Agent       Agent    Agent        Agent
```

Chaque agent dispose de :
- **Skills** propres à son domaine
- **Outils** connectés (APIs Spotify, réseaux sociaux, email, Notion/Airtable...)
- **Human-in-the-loop** : validation humaine avant toute action externe

---

## Briques open-source disponibles (à assembler)

### Frameworks d'orchestration
| Outil | Usage | Lien |
|---|---|---|
| **CrewAI** | Orchestration multi-agents avec rôles | https://github.com/joaomdmoura/crewAI |
| **AutoGen (Microsoft)** | Agents conversationnels multi-rôles | https://github.com/microsoft/autogen |
| **MetaGPT** | Pipeline agents → stratégie + docs | https://github.com/geekan/MetaGPT |
| **Agentic Project Mgmt** | Gestion de projet multi-agents | https://github.com/sdi2200262/agentic-project-management |

### Marketing / Réseaux sociaux
| Outil | Usage | Lien |
|---|---|---|
| **social-media-agent** (LangChain) | Sourcing, rédaction, scheduling posts avec human-in-the-loop | https://github.com/langchain-ai/social-media-agent |
| **Smart-Marketing-Assistant-Crew-AI** | Workflow Instagram : contenu, hashtags, scheduling, analytics | https://github.com/praj2408/Smart-Marketing-Assistant-Crew-AI |
| **marketingskills** | Skills Claude Code : campagnes, lancements, social media | https://github.com/coreyhaines31/marketingskills |
| **awesome-n8n-templates** | 280+ templates : upload auto Instagram/TikTok, post multi-plateforme | https://github.com/enescingoz/awesome-n8n-templates |

### Agents multi-domaines
| Outil | Usage | Lien |
|---|---|---|
| **agency-agents** | 147 agents spécialisés (marketing, community, admin...) | https://github.com/msitarzewski/agency-agents |
| **500-AI-Agents-Projects** | 500 cas d'usage multi-industries | https://github.com/ashishpatel26/500-AI-Agents-Projects |
| **awesome-ai-agents** | Répertoire 300+ ressources agentiques | https://github.com/slavakurilyak/awesome-ai-agents |

### Skills Claude Code disponibles
| Outil | Usage | Lien |
|---|---|---|
| **OpenClaw Skills** | Skills musique : ACE-Step, songwriting, scheduling social media 28 plateformes | https://github.com/VoltAgent/awesome-openclaw-skills |
| **awesome-agent-skills** | Skills agents communautaires + officiels | https://github.com/VoltAgent/awesome-agent-skills |

### Automatisation workflow
| Outil | Usage | Lien |
|---|---|---|
| **n8n** | Automatisation no-code/low-code : Gmail, Notion, Slack, OpenAI, réseaux sociaux | https://github.com/n8n-io/n8n |
| **GitHub Actions + GPT-4o** | Pipeline marketing : blog → social posts → publication auto | https://blog.dannycastonguay.com/marketing-automation-w-github-actions/ |

---

## Solutions SaaS existantes (fermées, pour référence)

| Outil | Focus | URL |
|---|---|---|
| **Reprtoir** | Catalogue, droits, contacts, A&R | https://www.reprtoir.com |
| **Artist Growth** | Planning, analytics streaming, AG Intelligence (IA beta) | https://www.artistgrowth.com |
| **DropTrack** | Promo, A&R, distribution | https://www.droptrack.com/record-labels/ |
| **The Label Machine** | Ressources et outils IA pour labels | https://thelabelmachine.com/blog/music-ai-tools-list/ |
| **Made2MasterAI** | Infrastructure label indépendant IA | https://made2masterai.com/blogs/news/the-foundations-of-an-ai-powered-independent-record-label |

---

## Stack technique recommandée pour construire

```
Claude API (Anthropic)     ← moteur IA principal
    + CrewAI               ← orchestration des agents
    + n8n                  ← automatisation des workflows
    + LangChain social agent ← gestion réseaux sociaux
    + Notion / Airtable    ← base de données tâches / contacts / releases
```

- Modèle principal suggéré : `claude-sonnet-4-6` (équilibre coût/performance)
- Modèle pour tâches lourdes : `claude-opus-4-7`

---

## Prochaines étapes suggérées

- [ ] Définir le premier agent à prototyper (recommandé : **Marketing/Social Media** — impact visible immédiat)
- [ ] Choisir le framework d'orchestration (CrewAI vs AutoGen)
- [ ] Identifier les APIs à connecter (Spotify, Instagram Graph API, YouTube Data API, Mailchimp)
- [ ] Définir le niveau d'autonomie des agents vs validation humaine
- [ ] Choisir la base de gestion des données (Notion, Airtable, ou base custom)
- [ ] Prototyper un workflow release-prep complet sur une sortie test

---

*Recherche effectuée le 2026-04-28. Toutes les informations reflètent l'état de l'écosystème open-source à cette date.*

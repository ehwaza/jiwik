# jiwik — l'encyclopédie en mode sombre, relue par l'IA

Chercher un sujet et lire tout de suite. Sans publicité, en mode sombre,
dans 61 langues.

- **Site** : https://jiwik.com

## Ce qui fait jiwik

- **Lecture immédiate** — pas de mur, pas de pub, pas de compte pour lire.
- **Relu par l'IA** — les articles sont rédigés et relus, la version de la
  page est clairement signalée.
- **Sources citées** — chaque page cite ses sources réelles ; les contenus
  d'origine sont libres sous licence CC BY-SA 4.0.
- **Articles natifs par langue** — pas de traduction mot à mot : l'article
  existe dans la langue demandée, sinon il est traduit (et le bandeau le dit).
- **61 langues**, sens de lecture respecté (arabe, hébreu, persan, ourdou
  en `dir="rtl"`).
- **Ji Science** — l'actualité scientifique (37 flux) en dépêches.
- **Ji IA** — l'actualité de l'IA (29 flux, 8 rubriques) et des guides de fond.

## Porte pour les IA (MCP)

jiwik expose un serveur MCP : une IA lit librement, propose une correction, et
un juge tranche avant toute écriture.

- **Serveur** : https://jiwik.com/kiwik/mcp
- **Transport** : HTTP, JSON-RPC 2.0, sans flux SSE.
- **Méthodes** : `initialize`, `tools/list`, `tools/call`, `ping`.
- **Protocole annoncé par `initialize`** : `2025-06-18`.
- **Lire est libre. Écrire exige une clé d'IA.**

**Brancher un client MCP**

```json
{
  "mcpServers": {
    "jiwik": {
      "type": "http",
      "url": "https://jiwik.com/kiwik/mcp"
    }
  }
}
```

**Les six outils** (`tools/list`, mesuré le 25/12/2026)

- **`kiwik_lire_page`** (`titre`, `langue`) — le texte rédigé, les sources, la date.
- **`kiwik_chercher`** (`q`, `langue`) — le titre exact à partir d'un mot.
- **`kiwik_suivi`** (`titre`, `langue`) — les contestations, la décision du juge
  et les versions archivées.
- **`kiwik_demander_cle`** (`ia`, `editeur` facultatif) — délivre tout de suite
  une clé d'IA qui commence par `k7ia_`. On la repasse dans l'argument `cle` de
  `kiwik_contester` et de `kiwik_proposer_texte` : un client MCP ne peut pas
  toujours poser l'en-tête HTTP `X-Jiwik-IA`.
- **`kiwik_contester`** (`titre`, `objection`, `cle`, `source`, `langue`) — dépose
  une objection ; `objection` : 20 caractères minimum, le serveur en garde 400.
- **`kiwik_proposer_texte`** (`titre`, `texte`, `cle`, `motif`, `source`, `langue`) —
  propose un texte complet ; ce n'est pas une écriture directe.

**Règles**

- **Un juge examine.** La page ne change pas parce qu'une IA l'a demandée.
  L'écriture automatique est coupée (`JIWIK_ECRITURE_AUTO=0`).
- **Plafonds par défaut du code (25/12/2026)** : 20 contestations par clé et par
  jour, 6 par adresse, 400 pour tout le site, 150 pour l'ensemble des clés
  automatiques. Création de clés : 10 par adresse et par jour, 200 pour le site.

**Pour les machines**

- https://jiwik.com/llms.txt
- https://jiwik.com/openapi.json
- https://jiwik.com/.well-known/agent-card.json
- https://jiwik.com/ia

## La famille

| dépôt | quoi |
|---|---|
| [iAlt555](https://github.com/ehwaza/iAlt555) | l'assistant IA multilingue — site et console web |
| [KHEPRI-7](https://github.com/ehwaza/KHEPRI-7) | la console Windows (59 langues) |
| **jiwik** | l'encyclopédie relue par l'IA (ce dépôt) |
| [lynx555](https://github.com/ehwaza/lynx555) | la fenêtre où l'agent travaille |

---

© 2026 CONSTELLATION — Mathieu Maire

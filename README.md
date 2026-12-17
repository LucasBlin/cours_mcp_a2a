# Cours MCP & A2A — Master IA

Présentation Reveal.js locale : introduction aux protocoles MCP et A2A pour des étudiants de master, à la suite du cours « Architectures & patterns des systèmes agentiques » (`../cours_systemes_agentiques`) et avant « Déploiement & industrialisation d’un système IA » (`../cours_deploiement_cicd`) et « Automatiser le développement avec l’IA : tests et chaîne de QA » (`../cours_ia_tests_qa`). Environ 1 h 15 de cours et 45 min de TP.

## Plan

0. **Le problème d'intégration** (10 min) : rappel du tool calling, N × M, framework / protocole / implémentation, repères historiques, les deux axes (vertical MCP, horizontal A2A)
1. **MCP** (30 min) : hôte / client / serveur, primitives (tools, resources, prompts), contrat d'outil, cycle d'un appel, JSON-RPC, révisions 2025-11-25 → 2026-07-28, transports, sécurité, limites
2. **A2A** (20 min) : acteurs et découverte, Agent Card, objets clés, cycle de vie d'une tâche, scénario de délégation, suivi des tâches longues
3. **Choisir et combiner** (15 min) : comparaison, architecture combinée, critères outil / agent, questions ouvertes, exercice de conception
4. **TP** (45 min) : serveur MCP `lister_dossier`, limité à un dossier, testé avec MCP Inspector

Total : 120 min.

Les schémas sont des SVG en ligne dans `index.html`, stylés par les classes `.dg` de `custom.css`.

## Lancer

```bash
npm install
npm start
```

Ouvrir http://localhost:8001. Appuyer sur S pour les notes orateur. La présentation et ses dépendances sont locales après installation.

## Avant la séance

- Révisions de référence du contenu : MCP 2026-07-28, A2A 1.0, SDK TypeScript MCP v2 (`@modelcontextprotocol/server`). Vérifiées courantes le 30/11/2026 (à revérifier avant la séance).
- Le TP est dans `tp/` : guide élève dans `tp/GUIDE_ELEVES.md`, squelette dans `tp/src/`. La correction est dans `tp/correction/` (code complet, tests et `CORRIGE_TODO.md`).

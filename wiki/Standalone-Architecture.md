<!-- koa-multilingual-v6-20261129:begin -->
> **Référence de développement multilingue :** [Architecture multilingue du dépôt](../docs/MULTILINGUE_ARCHITECTURE.md). Elle décrit le fonctionnement cible achevé et prévaut sur les anciennes orientations linguistiques. Les [adaptations et vérifications du code](../docs/CODE_A_METTRE_A_JOUR_MULTILINGUE.md) sont suivies séparément. Les états de version, preuves historiques, verrous et contrats d’exécution propriétaires restent inchangés.
<!-- koa-multilingual-v6-20261129:end -->

# Standalone Architecture

**Spek is an independent local-first publishing product**, not a Konstellation plug-in. It needs only Python and local article/realization/layout files. Optional connectors can import data from separate Kristals, Konstellation or other source systems.

Knowledge authority remains upstream. Spek accepts explicitly mapped reader-visible exports, composes typed layouts, and produces derived publications. It never commits to a Kristal state or grants publication approval.

```text
Kristal A  ─┐
Kristal B  ─┼─→ approved export / Spek native input ─┐
Other APIs ─┘                                        │
Konstellation → ResultSet 0.2 → Spek bridge adapter ─┤
                                                     ↓
SemantiK Architect ───────┐            Spek Document Model
                          ├──→ short expressions → layouts → HTML/PDF/LaTeX
Preconstructed AI text ──┘            + Source Explorer
```

**One channel per phrase:** `semantik_architect` OR `ai_preconstructed`; legacy v0.3 fixtures remain labeled `legacy`. A static publication can carry provenance, but cannot automatically enforce a remote reader policy.

See [Source Connectors](Source-Connectors) and [Language Channels](Language-Channels). More precise source code: `docs/STANDALONE_AND_CONNECTORS.md`.

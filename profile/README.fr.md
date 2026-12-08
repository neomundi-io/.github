<div align="center">

[![Français](https://img.shields.io/badge/FR-Fran%C3%A7ais-2563eb?style=flat-square)](README.fr.md) · [![English](https://img.shields.io/badge/EN-English-2563eb?style=flat-square)](README.md)

# NeoMundi
### Des preuves vérifiables du comportement de vos IA.

**Connectez votre infrastructure IA existante.**  
**Mesurez le comportement des IA en continu.**  
**Générez des preuves vérifiables à la demande.**

NeoMundi associe mesure en exécution, traçabilité et provenance pour documenter vos systèmes d'IA sans remplacer votre infrastructure existante.

**Evidence Packs** — EU AI Act, ISO et due diligence : une même infrastructure pour soutenir vos audits, votre supervision et vos démarches de conformité.

**Une couche de mesure.**  
**De multiples cas d’usage.**  
**De multiples infrastructures.**

**INSTALL → TRACE → MEASURE → VERIFY → ACT**

[![Evidence Pack EU AI Act](https://img.shields.io/badge/EU_AI_Act-d%C3%A9monstration_Evidence_Pack-D4A545?style=flat-square)](https://neomundi-io.github.io/neomundi-evidence-gateway/demo/)
[![Version PyPI](https://img.shields.io/pypi/v/neomundi?style=flat-square&label=pip%20install%20neomundi)](https://pypi.org/project/neomundi/)
[![API de mesure](https://img.shields.io/badge/API-REST%20%2B%20SSE-2563eb?style=flat-square)](https://github.com/neomundi-io/neomundi-runtime-measurement)
[![Compatibilités qualifiées](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/neomundi-io/neomundi-integrations/main/badges/qualified-compatibilities.json&style=flat-square)](https://github.com/neomundi-io/neomundi-integrations/blob/main/CATALOG_FR.md)
[![Intégrations](https://img.shields.io/badge/Int%C3%A9grations-Catalogue-7c3aed?style=flat-square)](https://github.com/neomundi-io/neomundi-integrations)
[![Evidence](https://img.shields.io/badge/Evidence-v%C3%A9rificateur%20ind%C3%A9pendant-D4A545?style=flat-square)](https://github.com/neomundi-io/neomundi-evidence-gateway)
[![Station](https://img.shields.io/badge/Station-campagnes-0f766e?style=flat-square)](https://github.com/neomundi-io/neomundi-station-public)
[![Cas d'usage](https://img.shields.io/badge/Cas_d'usage-Explorer-64748b?style=flat-square)](https://github.com/neomundi-io/neomundi-use-cases)

**[→ Portail documentaire et technique de NeoMundi](https://neomundi-io.github.io/neomundi-evidence-gateway/)** — destiné principalement aux DSI, CTO, architectes et équipes techniques souhaitant explorer l'infrastructure, les capacités, les configurations qualifiées, la couverture réglementaire et les modalités d'intégration de NeoMundi.

**[Voir l'Evidence Pack EU AI Act](https://neomundi-io.github.io/neomundi-evidence-gateway/demo/)** · **[Le télécharger et le vérifier](https://neomundi-io.github.io/neomundi-evidence-gateway/demo/#verify)** · **[Vérificateur indépendant](https://github.com/neomundi-io/neomundi-evidence-gateway/tree/main/verifier)**

**[Voir une démo](https://neomundi.io/fr/demo/)** · **[Démarrage rapide](#démarrage-rapide)** · **[Explorer les cas d'usage](https://github.com/neomundi-io/neomundi-use-cases)** · **[Créer un compte](https://controltower.neomundi.io/welcome)**

[Architecture produit](https://github.com/neomundi-io/.github/blob/main/docs/PRODUCT_ARCHITECTURE.fr.md) · [Tous les composants](https://github.com/orgs/neomundi-io/repositories)

**[neomundi.io](https://neomundi.io/)**
</div>

---

## Par où commencer, selon votre rôle

| Qui | Ce dont vous avez besoin | Où |
|---|---|---|
| Dirigeants et décideurs | Comprendre la valeur apportée | [Bénéfices métier](#bénéfices-métier) |
| DPO et responsables conformité | Comprendre la contribution réglementaire | [Evidence Pack EU AI Act](https://neomundi-io.github.io/neomundi-evidence-gateway/demo/) |
| DSI, CTO et architectes | Évaluer l'infrastructure | [Portail documentaire et technique de NeoMundi](https://neomundi-io.github.io/neomundi-evidence-gateway/) |
| Développeurs et intégrateurs | Connecter leurs systèmes | [Bibliothèque d'intégrations](https://github.com/neomundi-io/neomundi-integrations) |
| Auditeurs et chercheurs | Examiner et reproduire les preuves | [Vérificateur indépendant](https://github.com/neomundi-io/neomundi-evidence-gateway/tree/main/verifier) |

## Evidence Packs

Le premier pack, **EU AI Act**, assemble les observations runtime, leur provenance et les preuves disponibles dans un dossier structuré, avec un périmètre explicite, des correspondances à un référentiel versionné et les limites documentaires.

🟢 **Un exemple réel est publié, et vous pouvez le démonter.**
**[Démonstration interactive →](https://neomundi-io.github.io/neomundi-evidence-gateway/demo/)** · **[Télécharger et vérifier →](https://neomundi-io.github.io/neomundi-evidence-gateway/demo/#verify)**

Bâti sur **248 observations instrumentées** d'un dossier gelé, mesurées en version de mesure `3.5.0`. Il porte un PDF de direction, un rapport de preuve détaillé, le pack complet lisible par machine et un manifeste SHA-256. Sans compte, sans clé d'API, sans appel facturé.

| Ce que vous pouvez contrôler | Avec quoi | État |
|---|---|---|
| les octets téléchargés sont ceux publiés | le manifeste SHA-256 — dans votre navigateur, ou `sha256sum` | 🟢 |
| l'enregistrement a été émis par cet instrument et n'a pas été altéré | `GET /v1/rgc/verify/{request_id}` — **sans clé, sans compte** | 🟢 |
| les membres de l'archive sont cohérents entre eux | `sha256sum -c checksums.sha256` dans le pack | 🟢 — et ce **n'est pas** une preuve d'origine |
| un vérificateur indépendant en ligne de commande couvre ce format de dossier | `neomundi-evidence-verify` | 🔴 **pas encore** — il lit des *archives* Evidence, pas le schéma de dossier |

⚠ **C'est un pack de démonstration, pas une offre client.** Il montre le livrable sur un dossier documenté et gelé ; un engagement client exige son propre périmètre, sa propre instrumentation et sa propre qualification.

🔴 Dans ce dossier, **0 des 30 exigences ne sont entièrement documentées par la mesure**, et **aucune des 30 correspondances n'a été relue par un juriste**. Ce sont des résultats, écrits sur la page, pas des oublis.

Les packs ISO et due diligence constituent les prochaines extensions. Un Evidence Pack soutient le travail d'audit et de conformité ; il ne constitue ni une certification ni une déclaration de conformité.

## Le problème

Une fonctionnalité d'IA peut passer tous les tests et rester impossible à justifier.

- **Trois semaines plus tard, un client conteste une réponse.** Vous avez une ligne de journal, pas le comportement.
- **Votre fournisseur publie une moyenne.** Vous ne pouvez pas distinguer un signal mesuré d'un signal qui n'a jamais tourné.
- **Un auditeur demande une preuve.** Tout ce que vous pouvez montrer vient de vous, et c'est précisément le problème.

NeoMundi conserve l'observation, mesure le comportement avec sa provenance attachée, et rend
l'enregistrement vérifiable par quelqu'un qui ne vous fait pas confiance.

## Ce que vous obtenez, en un parcours

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/neomundi-io/.github/main/profile/assets/journey-fr-dark.svg">
    <img alt="Parcours produit NeoMundi en cinq étapes : INSTALL, pip install neomundi ; TRACE, une observation par interaction ; MEASURE, 5 signaux avec provenance ; VERIFY, empreinte et signature, sans clé ; ACT, exporter, attester, transmettre." src="https://raw.githubusercontent.com/neomundi-io/.github/main/profile/assets/journey-fr-light.svg" width="100%">
  </picture>
</p>

| Étape | Ce qu'elle fait réellement | Disponible |
|---|---|---|
| **INSTALL** | `pip install neomundi` — une seule dépendance d'exécution, typé, aucun hôte supposé | **Oui** — [PyPI](https://pypi.org/project/neomundi/) |
| **TRACE** | Vous instrumentez votre propre appel. Le SDK le chronomètre, porte votre identifiant de corrélation, soumet l'interaction et dit si le serveur l'a **enregistrée** — pas seulement accusé réception. | **Oui.** Il n'existe aucune route de traçage seul : une trace est une observation mesurée, et elle est facturée. |
| **MEASURE** | Cinq signaux comportementaux, chacun avec les empreintes de son évaluateur. Un signal non mesuré n'est **jamais** publié comme un nombre. | **Oui** — [sémantique des signaux](https://github.com/neomundi-io/neomundi-metric-contract) · [ce que les évaluateurs peuvent et ne peuvent pas établir](https://github.com/neomundi-io/neomundi-metric-contract/blob/main/EVALUATORS.md) |
| **VERIFY** | Nous recalculons l'empreinte canonique depuis l'observation stockée et vérifions une signature Ed25519 — par des routes qui n'exigent **aucune clé d'API**. L'intégrité d'archive est contrôlée par un vérificateur **séparé et indépendant**. | **Oui** — [Evidence](https://github.com/neomundi-io/neomundi-evidence-gateway) · [`neomundi-evidence-verify`](https://pypi.org/project/neomundi-evidence-verify/) |
| **ACT** | Aujourd'hui : auditer, exporter (PDF / JSON / CSV), attester par signature, transmettre à un tiers. | **Oui, pour ces quatre usages.** Les seuils, les alertes et la surveillance de SLA **ne font pas** partie du produit. |

**Ce que VERIFY ne signifie pas.** Il établit qu'un enregistrement a été émis par cette plateforme
et n'a pas été altéré. Il n'établit **pas** qu'une réponse d'IA était vraie. Nous tenons ces deux
choses séparées à dessein, et toute présentation bâtie sur cette page doit le faire aussi.

## Démarrage rapide

```sh
pip install neomundi
```

```python
import os
from neomundi import NeoMundiClient

with NeoMundiClient(
    api_key=os.environ["NEOMUNDI_API_KEY"],
    base_url="https://api.neomundi.io",
) as client:

    # Vous appelez votre propre modèle. NeoMundi mesure ce qui en revient.
    with client.trace(model_name="gpt-4o") as t:
        answer, usage = my_llm(question)
        t.record(prompt=question, response=answer,
                 token_count=usage.total_tokens)

    r = t.record_
    print(r.request_id)                               # la clé de corrélation
    print(r.result.governance.decision)               # ALLOW / FLAG
    print(r.result.format_score("g_score"))           # un None reste None
    print(r.result.measured_signals)                  # ce qui a été mesuré
    print(r.result.unmeasured_signals)                # et pourquoi le reste ne l'a pas été
    print(r.result.get("log_persisted"))              # est-ce enregistré ?
```

Puis vérifiez le contrat de fil auquel l'API s'engage — **sans clé, sans compte, immédiatement** :

```sh
curl https://api.neomundi.io/v1/contracts/govern-rest-1.0.json
```

`token_count` et `latency_ms` ne sont jamais inventés à votre place : sans eux, rien n'est envoyé.
[SDK Python](https://github.com/neomundi-io/neomundi-python-sdk) ·
[English](https://github.com/neomundi-io/neomundi-python-sdk) ·
[Limites connues](https://github.com/neomundi-io/neomundi-python-sdk/blob/main/KNOWN_LIMITATIONS_FR.md)


## Vous utilisez déjà LangChain, LiteLLM, MLflow, OpenTelemetry, Langfuse, Google ADK, n8n, le SDK OpenAI Agents ou le Microsoft Agent Framework ?

**Intégrez NeoMundi à votre pile d'IA existante.** Une API de mesure. Des intégrations publiées. Des preuves vérifiables.

Vous n'écrivez pas un appel de mesure par point d'appel. Vous attachez la mesure là où votre pile
possède déjà un point d'accroche — un rappel, un gestionnaire de rappels, un processeur de spans,
un processeur de traces — et l'observation porte la latence et le décompte de jetons **que cet hôte
a réellement observés**. Rien n'est inventé pour combler un trou : un décompte que le fournisseur
n'a jamais publié est déclaré absent, pas mis à zéro.

| Votre pile | Paquet | Preuve |
|---|---|---|
| **LangChain** | [`langchain-neomundi`](https://pypi.org/project/langchain-neomundi/) | **E2** |
| **LiteLLM** | [`litellm-neomundi`](https://pypi.org/project/litellm-neomundi/) | **E2** |
| **MLflow** | [`mlflow-neomundi`](https://pypi.org/project/mlflow-neomundi/) | **E2** |
| **Microsoft Agent Framework** | [`agent-framework-neomundi`](https://pypi.org/project/agent-framework-neomundi/) | **E2** |
| **SDK OpenAI Agents** | [`openai-agents-neomundi`](https://pypi.org/project/openai-agents-neomundi/) | **E2** |
| **OpenTelemetry** | [`otel-neomundi`](https://pypi.org/project/otel-neomundi/) | **E2** |
| **Langfuse** | [`langfuse-neomundi`](https://pypi.org/project/langfuse-neomundi/) | **E2** |
| **Google ADK** | [`adk-neomundi`](https://pypi.org/project/adk-neomundi/) | **E2** |
| **n8n** | [`n8n-nodes-neomundi`, construit depuis les sources](https://github.com/neomundi-io/neomundi-integrations/tree/main/integrations/n8n) | **E2** |

```sh
pip install langchain-neomundi
```

Le tableau liste les hôtes dont l'intégration porte le niveau de preuve **E2**. La bibliothèque
publie aussi une intégration en **E1** (CrewAI) ; le catalogue généré, ci-dessous, tient la liste
complète et chaque niveau — c'est la seule surface qui tienne un décompte.

### Également compatibles, via un connecteur existant — pas un paquet séparé

🔴 **Quatre outils de plus, chacun réutilisant un connecteur ci-dessus plutôt que de livrer son
propre paquet.** Une compatibilité obtenue par réutilisation reçoit la même visibilité qu'un
connecteur dédié, et n'est jamais présentée comme un paquet indépendant quand elle ne l'est pas —
voir l'entrée de chacune dans le
[catalogue généré](https://github.com/neomundi-io/neomundi-integrations/blob/main/CATALOG_FR.md)
pour sa preuve complète et ses limites. Aucun logo : les conditions d'usage de marque de ces quatre
plateformes commerciales n'ont pas été vérifiées — le nom seul, jusqu'à ce que ce soit tranché.

| Outil | Réutilise | Preuve | Statut |
|---|---|---|---|
| **Credo AI** | OpenTelemetry (`otel-neomundi`) | **E1** | qualifiée |
| **Fiddler** | OpenTelemetry (`otel-neomundi`) | **E1** | qualifiée |
| **OVHcloud AI Endpoints** | LiteLLM (`litellm-neomundi`) | **E1** | qualifiée |
| **ValidMind** | OpenTelemetry (`otel-neomundi`) | **E1** | qualifiée |

**[→ L'entrée complète de chacune, avec son bénéfice, ses limites et une démonstration reproductible](https://github.com/neomundi-io/neomundi-integrations/blob/main/CATALOG_FR.md)**

**Le niveau de preuve est calculé, pas déclaré.** Une intégration qui annonce **E2** porte sous
`evidence/` une preuve que la CI sait ouvrir et lire, et dont les chiffres doivent concorder avec
ce qu'elle affirme. Sinon la PR ne passe pas.

**[Bibliothèque d'intégrations](https://github.com/neomundi-io/neomundi-integrations)** ·
**[Catalogue](https://github.com/neomundi-io/neomundi-integrations/blob/main/CATALOG_FR.md)** ·
**[Feuille de route des hôtes candidats](https://github.com/neomundi-io/neomundi-integrations/blob/main/README_FR.md#intégrations-futures--feuille-de-route)**

## Architecture et écosystème

| Composant | Rôle | Commencer ici |
|---|---|---|
| **SDK Python** | Transporte et expose les mesures. N'embarque aucun seuil et ne dérive aucun verdict — l'interprétation reste dans votre application. | [SDK](https://github.com/neomundi-io/neomundi-python-sdk) · [PyPI](https://pypi.org/project/neomundi/) |
| **API de mesure** | Mesure, conserve, exporte et signe. REST post-call et proxy de génération SSE. | [Runtime Measurement](https://github.com/neomundi-io/neomundi-runtime-measurement) · [Démarrage](https://github.com/neomundi-io/neomundi-runtime-measurement/blob/main/QUICKSTART.md) |
| **Contrat d'interopérabilité RGC** | Interface JSON publiée pour transmettre des mesures runtime signées et versionnées à des systèmes indépendants. Le système destinataire vérifie et applique sa propre politique ; le contrat ne donne aucune autorité d'exécution. | [Contrat RGC · schémas, exemples et vérification](https://github.com/neomundi-io/neomundi-measurement-interoperability) |
| **Intégrations** | Attacher la mesure là où votre framework possède déjà un point d'accroche. Paquets publiés, chacun avec un niveau de preuve *calculé* et ses refus nommés. | [Bibliothèque d'intégrations](https://github.com/neomundi-io/neomundi-integrations) · [Catalogue](https://github.com/neomundi-io/neomundi-integrations/blob/main/CATALOG_FR.md) |
| **MCP** | Accéder à la mesure depuis les assistants d'IA et l'outillage d'agents, avec validation des contrats de réponse. | [Measurement MCP](https://github.com/neomundi-io/neomundi-measurement-mcp) |
| **Evidence** | Vérification indépendante : intégrité d'archive, liens entre artefacts, attestations Ed25519. Rapporte ce qui est démontré **et ce qui n'est pas éprouvé**. | [Gateway Evidence](https://github.com/neomundi-io/neomundi-evidence-gateway) · [Guide du vérificateur](https://github.com/neomundi-io/neomundi-evidence-gateway/blob/main/verifier/README.md) |
| **Station** | Campagnes contrôlées : exécuter, conserver, capturer le contexte et la provenance, exporter des enregistrements auditables. | [Station](https://github.com/neomundi-io/neomundi-station-public) · [Guide pilote](https://github.com/neomundi-io/neomundi-station-public/blob/main/START_HERE.md) |
| **Control Tower (web)** | Interface opérateur : console de mesure en direct, consommation, rapports, exports, contrats signés. | [Créer un compte](https://controltower.neomundi.io/welcome) |

Comment tout cela s'articule, avec l'état et la limite de chaque capacité :
**[Architecture produit](https://github.com/neomundi-io/.github/blob/main/docs/PRODUCT_ARCHITECTURE.md)** —
et l'audit sur lequel elle repose, affirmation par affirmation :
**[Audit fonctionnel du 2026-11-15](https://github.com/neomundi-io/.github/blob/main/docs/V2_FUNCTIONAL_AUDIT_2026-11-15.md)**.

## Bénéfices métier

| Usage | État | Sur quoi il repose |
|---|---|---|
| **AUDIT** — reconstituer, examiner, prouver | **Disponible aujourd'hui** | Une observation récupérable, la provenance par signal, l'export PDF / JSON / CSV, et deux routes de vérification publiques qui n'exigent aucune clé |
| **SLA** — surveiller, qualifier les écarts | **Feuille de route** | La matière première existe ; il n'y a ni moteur de seuil, ni alerte, ni mesure de dérive. Ce n'est pas un produit aujourd'hui. |
| **EU AI Act** — documenter les preuves techniques | **Pack de démonstration disponible** · offre client en préparation | Observations, provenance et contrats signés ; dossier structuré sans verdict de conformité. [Le voir, le télécharger, le vérifier](https://neomundi-io.github.io/neomundi-evidence-gateway/demo/). |

La qualification des signaux et les tests d'évaluateurs étendus sont des directions de
développement, pas des fonctionnalités. Les mesures soutiennent la supervision humaine et les
décisions techniques ; elles ne certifient ni une vérité, ni une conformité juridique.

## Par où commencer

**1. [Installer le SDK](https://pypi.org/project/neomundi/)** → **2. [Explorer la documentation](https://github.com/neomundi-io/neomundi-runtime-measurement/blob/main/QUICKSTART.md)** → **3. [Lancer votre première mesure](https://controltower.neomundi.io/welcome)**

**Aller plus loin :** [Cas d'usage et pilotes](https://github.com/neomundi-io/neomundi-use-cases) ·
[Qualification expérimentale](https://github.com/neomundi-io/neomundi-metrology-validation) ·
[Contrats d'échange](https://github.com/neomundi-io/neomundi-measurement-interoperability) ·
[Hugging Face · NeoMundi Research](https://huggingface.co/neomundi-research) ·
[Observatoire de l'IA](https://github.com/neomundi-io/neomundi-ai-observatory)

**Gouvernance et données :** [Preuves opérationnelles AI Act & RGPD](https://github.com/neomundi-io/ai-act-rgpd) ·
[Protection des données et confidentialité](https://github.com/neomundi-io/neomundi-io-data-protection).
Les flux de données et la rétention dépendent du chemin d'intégration et de déploiement.

**Discuter d'un pilote :** [contact@neomundi.io](mailto:contact@neomundi.io)

## Infrastructure et programmes de soutien

NeoMundi bénéficie d'un soutien en infrastructure et de programmes pour startups :

- [Infomaniak](https://www.infomaniak.com/) — partenaire d'infrastructure.
- [OVHcloud Startup Program](https://startup.ovhcloud.com/) — participant au programme.
- [NVIDIA Inception](https://www.nvidia.com/en-us/startups/) — membre du programme.

Ces relations n'impliquent aucune certification ni validation de résultats scientifiques.

<div align="center">

**[Découvrir NeoMundi](https://neomundi.io)** · **[Cas d'usage](https://github.com/neomundi-io/neomundi-use-cases)** · **[Discuter d'un pilote](mailto:contact@neomundi.io)**

**Une technologie sophistiquée.**  
**Une expérience simple.**  
**Des preuves vérifiables.**

</div>

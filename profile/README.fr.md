<div align="center">

[![Français](https://img.shields.io/badge/FR-Fran%C3%A7ais-2563eb?style=flat-square)](README.fr.md) · [![English](https://img.shields.io/badge/EN-English-2563eb?style=flat-square)](README.md)

# NeoMundi

**Mesurez le comportement de vos IA en production.**

Une même mesure alimente vos règles de pilotage, vos évaluations et vos dossiers de preuves vérifiables.

Ici, nous vous montrons comment cela fonctionne sur le cas Apple. Suivez une réponse depuis sa mise en revue jusqu’au verdict, puis vérifiez la pièce signée.

**[Voir une mesure, trois bénéfices](https://github.com/neomundi-io/neomundi-use-cases/blob/main/evidence/one-measure-three-results/README_FR.md#apple)**

[![Créer une clé API — 500 observations offertes](https://img.shields.io/static/v1?label=API&message=500%20observations%20offertes&color=1d4ed8&style=flat)](https://controltower.neomundi.io/welcome)

</div>

## Commencez en une étape

| Je veux… | Accès |
| --- | --- |
| Mesurer depuis mon assistant IA | [Serveur MCP](https://github.com/neomundi-io/neomundi-measurement-mcp/blob/main/README_FR.md#essayer-une-première-mesure) |
| Vérifier le nombre de jetons dans un workflow n8n auto-hébergé | [Installer le nœud NeoMundi depuis npm](https://www.npmjs.com/package/n8n-nodes-neomundi) · [Essayer sans clé API](https://github.com/neomundi-io/neomundi-integrations/blob/main/integrations/n8n/README_FR.md) |
| Mesurer dans mon application | [SDK Python](https://github.com/neomundi-io/neomundi-python-sdk/blob/main/README_FR.md#measure) · [Démarrage REST](https://github.com/neomundi-io/neomundi-runtime-measurement/blob/main/QUICKSTART.md) · [Intégrations](https://github.com/neomundi-io/neomundi-integrations/blob/main/GETTING_STARTED.md) |
| Vérifier une vraie preuve, sans compte | [Evidence Pack EU AI Act](https://neomundi-io.github.io/neomundi-evidence-gateway/demo/) |

## Mesurer en cinq lignes

```sh
pip install neomundi
```

```python
import os
from neomundi import NeoMundiClient

with NeoMundiClient(api_key=os.environ["NEOMUNDI_API_KEY"],
                    base_url="https://api.neomundi.io") as client:
    with client.trace(model_name="gpt-4o") as t:
        answer, usage = my_llm(question)
        t.record(prompt=question, response=answer, token_count=usage.total_tokens)

print(t.record_.request_id)          # identifiant de la mesure
print(t.record_.result.measured_signals)
```

À partir de cet identifiant, [demandez l’émission du contrat signé](https://github.com/neomundi-io/neomundi-runtime-measurement/blob/main/QUICKSTART.md#2-request-the-signed-interoperability-contract). Le contrat émis, chacun peut vérifier sa signature et son empreinte sans clé avec `GET https://api.neomundi.io/v1/rgc/verify/{request_id}`.

## Reliez vos outils à NeoMundi

**n8n auto-hébergé.** Installez `n8n-nodes-neomundi` dans **Settings → Community nodes**. Placez NeoMundi après l’appel au modèle et laissez **Submit** désactivé. Vous pouvez vérifier si le fournisseur a indiqué le nombre de jetons avant tout envoi à NeoMundi. Le nœud signale les décomptes absents ou estimés.

**LangChain.** Installez le connecteur avec `pip install langchain-neomundi`.

Le catalogue couvre aussi LiteLLM, MLflow, OpenTelemetry, Langfuse, Google ADK, OpenAI Agents et Microsoft Agent Framework. Il précise ce que chaque connecteur mesure, le niveau de preuve et ce que vous pouvez essayer sans clé.

**[Voir toutes les intégrations →](https://github.com/neomundi-io/neomundi-integrations/blob/main/CATALOG_FR.md)**

## Pourquoi les équipes font confiance à NeoMundi

- **Des preuves signées à partir de vos mesures.** Le contrat RGC émis porte une signature Ed25519 et une empreinte canonique.
- **Vérifiable sans nous.** Un vérificateur open source, [`neomundi-evidence-verify`](https://pypi.org/project/neomundi-evidence-verify/), contrôle les preuves de façon indépendante.
- **Des chiffres honnêtes.** Un signal n'est publié que s'il a été mesuré, avec sa provenance.
- **Prêt pour l'audit.** Exports PDF, JSON et CSV, attestations signées, et [Evidence Packs EU AI Act](https://neomundi-io.github.io/neomundi-evidence-gateway/demo/) qui alimentent votre dossier de conformité.
- **Infrastructure européenne.** Bâti sur [Infomaniak](https://www.infomaniak.com/) et [OVHcloud](https://startup.ovhcloud.com/) ; membre de [NVIDIA Inception](https://www.nvidia.com/en-us/startups/).

## Aller plus loin

[Architecture produit](https://github.com/neomundi-io/.github/blob/main/docs/PRODUCT_ARCHITECTURE.md) ·
[Cas d'usage](https://github.com/neomundi-io/neomundi-use-cases/blob/main/README_FR.md) ·
[Evidence gateway](https://github.com/neomundi-io/neomundi-evidence-gateway) ·
[Station](https://station.neomundi.org/) ·
[Protection des données](https://github.com/neomundi-io/neomundi-io-data-protection) ·
[Tous les dépôts](https://github.com/orgs/neomundi-io/repositories)

<div align="center">

**[Obtenir ma clé API](https://controltower.neomundi.io/welcome)** · **[Parler d'un pilote](mailto:contact@neomundi.io)** · **[neomundi.io](https://neomundi.io)**

</div>

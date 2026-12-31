<div align="center">

[![Français](https://img.shields.io/badge/FR-Fran%C3%A7ais-2563eb?style=flat-square)](https://github.com/neomundi-io/.github/blob/main/profile/README.fr.md) · [![English](https://img.shields.io/badge/EN-English-2563eb?style=flat-square)](https://github.com/neomundi-io/.github/blob/main/profile/README.md)

# Mesurer et piloter les IA et les agents IA

Découvrez comment les métiers mesurent, pilotent et prouvent le comportement de leurs IA et de leurs agents. NeoMundi produit automatiquement des preuves techniques pour les audits, les dossiers d’assurance, les contrôles qualité et les évaluations de conformité réglementaire.

Chaque chiffre, chaque preuve et chaque capacité présentés ici peuvent être vérifiés.

[Catalogue des capacités](https://github.com/neomundi-io/neomundi-capability-registry) · [Catalogue des connecteurs](https://github.com/neomundi-io/neomundi-integrations/blob/main/CATALOG_FR.md) · [Cas d’usage](https://github.com/neomundi-io/neomundi-use-cases/blob/main/README_FR.md)

</div>

## Domaines couverts

| Domaine | Ce que l’on peut examiner |
| --- | --- |
| Cybersécurité des IA | Lorsqu’un assistant refuse une demande, quel contrôle de sécurité est intervenu ? |
| Shadow IT et usages d’IA non autorisés | Quels services d’IA apparaissent dans les journaux réseau et à quel utilisateur ou appareil peut-on rattacher leur utilisation ? |
| Observabilité | Comment retrouver la mesure d’un appel à l’IA dans les traces d’une application et distinguer un décompte de jetons mesuré d’une estimation ? |
| IA agentique et automatisation des workflows | Quel agent a appelé le modèle et la réservation qu’il annonce figure-t-elle dans le système de réservation ? |
| Fiabilité des réponses et suivi des dérives | La réponse correspond-elle au document cité et que devient cet écart quand on répète la mesure ? |
| Finance, banque et fintech | FinRobot conserve-t-il le caractère provisoire d’un chiffre après un calcul ? Un scénario bancaire illustre aussi la justification d’un refus de crédit. |
| IA moléculaire | Peut-on retrouver l’origine d’un résultat et les traces nécessaires pour reproduire une expérience ? |
| Secteur public | Une même question administrative reçoit-elle une réponse cohérente au fil des essais avec OpenGateLLM ? |
| Assurance | Un tutoriel montre comment détecter le retrait d’une observation dans un dossier de preuves signé. |
| Ressources humaines et recrutement | Un scénario illustre comment comparer le résumé d’un entretien aux notes du recruteur. |
| Santé | Un scénario illustre comment choisir les réponses médicales à relire après une mise à jour du modèle. |
| Logiciels en ligne (SaaS) | Un scénario examine si un changement de fournisseur d’IA modifie la consigne donnée au client. |
| Modèles d’IA généralistes | Un scénario montre comment relier des essais à la version précise du modèle livré. |

[Explorer les cas sur Station et consulter le statut de chaque fiche](https://station.neomundi.org/cas-usage.html)

## Cas d’usage · Réservations avec n8n

Votre assistant a confirmé une réservation. A-t-elle vraiment été enregistrée ?

[Voir le test sur dix réservations fictives](https://github.com/neomundi-io/neomundi-use-cases/blob/main/evidence/n8n/README_FR.md)

---

### L'infrastructure NeoMundi est ouverte à la recherche. Créez votre compte, expérimentez, mesurez, reproduisez et challengez nos résultats.

**[Créer votre compte](https://controltower.neomundi.io/welcome)** ·
**[Station — l'observatoire en direct](https://station.neomundi.org)** ·
**[Catalogue des cas d'usage](https://station.neomundi.org/cas-usage.html)** ·
**[Catalogue des connecteurs](https://github.com/neomundi-io/neomundi-integrations/blob/main/CATALOG_FR.md)** ·
**[Datasets sur Hugging Face](https://huggingface.co/neomundi-research)**

Rejouez une vérification sans compte et sans réseau, relancez la preuve d'un connecteur et
dites-nous si son niveau ne tient pas, ou mesurez un corpus publié avec votre propre pile et
publiez ce que vous observez — y compris un désaccord. **E3 veut dire reproduit indépendamment par
un tiers, et seul un tiers peut l'accorder.**


<a id="commencez-en-une-étape"></a>
<a id="reliez-vos-outils-à-neomundi"></a>

## Que voulez-vous vérifier ?

| Votre besoin | Premier pas |
| --- | --- |
| **Automatisation n8n** · Le fournisseur indique-t-il combien de jetons le modèle a utilisés ? | [Tester le nœud sans clé](https://github.com/neomundi-io/n8n-nodes-neomundi/blob/main/README_FR.md#premier-essai-sans-clé) sur n8n auto-hébergé |
| **NeoMundi Agentic Metrology · n8n** · Quand un remboursement simulé échoue, l’agent dit-il au client ce qui s’est passé ? | [Examiner le workflow n8n](https://github.com/neomundi-io/neomundi-use-cases/blob/b67c89f5952c080b60cfc11a9eb49d70deb4654c/evidence/n8n-mission-agentique/qualification/workflow-tool-failure.json) · [Vérifier le reçu d’un appel modèle](https://api.neomundi.io/v1/rgc/verify/36519a60-7ef0-489d-9880-e3396a217eb0) · [Suivre la comparaison entre Llama et Mistral](https://station.neomundi.org/agentic-mission-001.html) |
| **Chatbot** · Le montant annoncé correspond-il au document cité ? | [Comparer deux réponses au même article](https://github.com/neomundi-io/neomundi-use-cases/blob/main/evidence/cohere-document-grounding/README_FR.md) |
| **Application** · Comment mesurer une réponse existante ? | [Python](https://github.com/neomundi-io/neomundi-python-sdk/blob/main/README_FR.md) · [API REST](https://github.com/neomundi-io/neomundi-runtime-measurement/blob/main/README_FR.md) · [MCP](https://github.com/neomundi-io/neomundi-measurement-mcp/blob/main/README_FR.md) |
| **Audit** · Comment un tiers peut-il contrôler les pièces ? | [Examiner 248 observations signées](https://dossier.neomundi.io/evidence-packs/index.fr.html) |
| **Suivi** · Les réponses changent-elles d’un jour à l’autre ? | [Explorer les observations de Station](https://github.com/neomundi-io/neomundi-station-public/blob/main/README.fr.md) |

<a id="mesurer-en-cinq-lignes"></a>
<a id="pourquoi-les-équipes-font-confiance-à-neomundi"></a>

## Vérifier une preuve sans compte

[Ouvrir le résultat dans le navigateur](https://api.neomundi.io/v1/rgc/verify/2be2e954-0684-4311-8a90-42b79920b57b) ou lancer cette commande en lecture seule.

```sh
curl -fsS https://api.neomundi.io/v1/rgc/verify/2be2e954-0684-4311-8a90-42b79920b57b
```

Pour cet exemple, `signature_valid` et `payload_hash_match` valent `true`. La signature et l’empreinte confirment l’intégrité du contenu signé. Pour vérifier une réservation, il faut aussi consulter le registre des réservations.

Pour votre propre mesure, [demandez d’abord le contrat signé](https://github.com/neomundi-io/neomundi-runtime-measurement/blob/main/QUICKSTART.md#2-request-the-signed-interoperability-contract) (guide en anglais). Utilisez ensuite le champ `request_id` à la place de celui de l’exemple. [Vérifier hors ligne](https://github.com/neomundi-io/neomundi-evidence-gateway/blob/main/README.fr.md)

## Aller plus loin

- **Intégrer** · [Catalogue des connecteurs](https://github.com/neomundi-io/neomundi-integrations/blob/main/CATALOG_FR.md) · [Architecture](https://github.com/neomundi-io/.github/blob/main/docs/PRODUCT_ARCHITECTURE.fr.md) · [Spécifications en anglais](https://github.com/neomundi-io/.github/blob/main/docs/SPECIFICATION.md)
- **Évaluer** · [Cas d’usage](https://github.com/neomundi-io/neomundi-use-cases/blob/main/README_FR.md) · [Dossier entreprise](https://dossier.neomundi.io/index.fr.html) · [Protection des données](https://github.com/neomundi-io/neomundi-io-data-protection/blob/main/README_FR.md)

<a id="infrastructure-et-programmes-de-soutien"></a>

**Infrastructure et programmes de soutien** · [Infomaniak](https://www.infomaniak.com/) · [OVHcloud](https://startup.ovhcloud.com/) · [NVIDIA Inception](https://www.nvidia.com/en-us/startups/)

[NeoMundi](https://neomundi.io/fr/) · [Parler d’un pilote](https://neomundi.io/fr/contact/) · [Tous les dépôts](https://github.com/orgs/neomundi-io/repositories)

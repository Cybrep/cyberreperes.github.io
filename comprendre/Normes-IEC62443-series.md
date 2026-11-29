---
layout: default
title: "IEC 62443 : comprendre le référentiel de cybersécurité industrielle"
description: "Découvrir la série IEC 62443, son organisation, ses objectifs et les principales normes qui structurent la cybersécurité des systèmes d'automatisation et de commande industrielles."
category: "comprendre"
tags:
  - IEC 62443
  - IACS
  - OT
  - Cybersécurité industrielle
  - Normes
  - Gestion des risques
  - Zones et conduits
  - Cycle de vie
  - Gouvernance
date: 2026-11-27
revision: 2026-11-27
chapter: "Documentation"
order: 40
comments: true
---


# IEC 62443 : comprendre le référentiel de cybersécurité industrielle

Les systèmes automatisés et de commande industrielles (IACS) répondent à des contraintes particulières : disponibilité des installations, sûreté des procédés, durée de vie +++ des équipements, continuité de service, contraintes temps réel et coexistence de technologies très anciennes avec d'autres très récentes.

La série **IEC 62443** c'est comme un kit d'exploitation de la cyber OT au travers d'un ensemble de normes, de spécifications techniques et rapports techniques pour traiter ces enjeux (les types de publication sont disponibles plus bas dans les différents types de publications IEC). Elle s'adresse aux différents acteurs qui conçoivent, intègrent, exploitent ou maintiennent des systèmes industriels : propriétaires d'installations, intégrateurs, prestataires de services, fabricants et fournisseurs de composants. Elle s'adresse aussi à ceux qui auditent ces systèmes.

<figure class="cr-diagram">
    <img
        src="{{ '/comprendre/images/stormshield-fr-gestion-risques-1024x724.jpg' | relative_url }}"
        alt="Attelage entre ISO 27000 (IT) et Sécurité / Sûreté (OT)">
    <figcaption>
        Articulation entre la cybersécurité IT et Sécurité / Sûreté (OT) - Source Stormshield.
    </figcaption>
</figure>

L'objectif pour moi est de vous donner les clés pour comprendre cette série, identifier les documents les plus utiles selon votre rôle et saisir comment ils peuvent être mobilisés dans un projet industriel.

> **À retenir :** l'IEC 62443 n'est pas une simple liste de mesures techniques à appliquer. Elle fournit un cadre pour organiser la cybersécurité de vos systèmes industriels, pour répartir les responsabilités entre les acteurs et prendre en compte la sécurité tout au long du cycle de vie des installations, et offre un langage universel utile pour travailler avec des acteurs européens ou internationaux.

## Pourquoi un référentiel dédié à la cybersécurité industrielle ?

Les environnements industriels présentent des caractéristiques qui influencent directement les choix de cybersécurité. Une interruption de production, une perte de contrôle d'un procédé ou une modification non autorisée d'un équipement peuvent avoir des conséquences opérationnelles, économiques, environnementales ou humaines.

Les priorités ne sont donc pas les mêmes que dans un système informatique bureautique. La disponibilité et l'intégrité des fonctions industrielles peuvent être déterminantes ; les opérations de maintenance et de mise à jour doivent être préparées ; les équipements peuvent rester en service pendant plusieurs décennies ; enfin, la responsabilité de la sécurité est partagée entre de nombreux intervenants.

L'IEC 62443 apporte un langage commun et un cadre de référence pour aborder ces difficultés. Elle permet notamment de :

-   structurer un programme de cybersécurité pour les installations industrielles
-   définir les responsabilités des propriétaires d'actifs, intégrateurs, prestataires et fabricants
-   conduire une analyse de risques adaptée au système étudié
-   organiser l'architecture de sécurité autour des notions de zones et de conduits
-   définir des exigences de sécurité pour les systèmes et leurs composants
-   intégrer la cybersécurité dans le développement, l'intégration, l'exploitation et la maintenance.
-   disposer de méthodes d'évaluation cohérentes avec certaines exigences de la série.

## Une approche fondée sur les rôles et le cycle de vie

Ce qu'apporte l'IEC 62443 c'est de ne pas limiter la cybersécurité à un seul acteur. La sécurité d'un SI industriel dépend des décisions et des pratiques de toutes les parties prenantes. 
  
| Acteur | Contribution à la cybersécurité |
|---|---|
| **Propriétaire d'actifs / exploitant** | Définit les objectifs, le contexte de risque et le programme de cybersécurité ; organise l'exploitation et le maintien en condition de sécurité. |
| **Intégrateur / concepteur de système** | Conçoit et intègre une solution cohérente avec les exigences et les objectifs de sécurité définis pour le système. |
| **Prestataire de services** | Réalise des activités telles que l'intégration, la maintenance ou l'assistance selon des pratiques de sécurité maîtrisées. |
| **Fabricant / fournisseur de produits** | Développe et maintient des produits en intégrant la cybersécurité dans leur cycle de vie et leurs caractéristiques techniques. |


Cette répartition ne signifie pas que chaque acteur travaille indépendamment. Au contraire, les exigences et les responsabilités doivent être comprises, traduites et coordonnées tout au long du cycle de vie.

## Comment la série IEC 62443 est-elle organisée ?

La série est structurée en plusieurs familles. Chacune aborde un angle différent de la cybersécurité industrielle.

### Série 1 -- Généralités et concepts

La série 1 pose les bases communes : terminologie, concepts, modèles et principes utilisés dans le reste du référentiel. Elle comprend également des travaux relatifs aux profils de sécurité et à l'application de la série à l'Internet industriel des objets (IIoT).

Elle constitue une porte d'entrée utile pour comprendre le vocabulaire et la logique de l'IEC 62443. Pour autant, l'étude détaillée de chaque document de cette famille n'est pas nécessaire à tous les lecteurs pour commencer à travailler avec les normes plus opérationnelles.

**Dans CyberRepères :** une page de synthèse présentera les principaux documents et leur rôle.

### Série 2 -- Politiques et procédures de sécurité

La série 2 traite de l'organisation de la cybersécurité, des programmes de sécurité et des activités des propriétaires d'actifs et des prestataires de services.

Elle aborde notamment :

-   le programme de cybersécurité de l'exploitant.
-   le dispositif de protection de sécurité d'un système industriel.
-   la gestion des correctifs dans les environnements IACS.
-   les exigences applicables aux prestataires de services.

**Dans CyberRepères :** des pages dédiées approfondiront les IEC 62443-2-1, 62443-2-2 et 62443-2-4. Les autres documents de la famille seront situés dans leur contexte.

### Série 3 -- Sécurité des systèmes

La série 3 se concentre sur le système industriel. Elle traite notamment de l'analyse de risques appliquée à la conception, des architectures (zones et conduits) et des exigences de sécurité que l'on applique au système.

C'est une famille particulièrement importante pour faire le lien entre l'analyse de risques, les choix d'architecture et les mesures de cybersécurité attendues.

**Dans CyberRepères :** des pages dédiées présenteront les IEC 62443-3-2 et 62443-3-3.

### Série 4 -- Sécurité des composants

La série 4 porte sur les composants utilisés dans les systèmes industriels. Elle traite à la fois du processus de développement sécurisé des produits et des exigences techniques de sécurité applicables aux composants.

Elle concerne donc directement les fabricants et développeurs, mais aussi les intégrateurs et les exploitants qui doivent comprendre ce que couvrent les exigences associées aux produits.


**Dans CyberRepères :** je vais essayer de dédier une page sur l'IEC 62443-4-1 et 62443-4-2.

### Série 5 -- Profils de sécurité

La série 5 est consacrée aux profils de sécurité de l'IEC 62443. Ces profils ont vocation à adapter ou sélectionner des exigences du référentiel pour un contexte, un secteur ou un besoin particulier, afin de faciliter une lecture cohérente et comparable des exigences applicables.

Il convient de distinguer cette famille de l'IEC/TS 62443-1-5, qui définit un schéma pour élaborer des profils de sécurité. Les deux références ne désignent donc pas la même chose.

**Dans CyberRepères :** une page présentera le principe des profils de sécurité et suivra l'évolution des documents de cette famille.

### Série 6 -- Méthodologies d'évaluation

La série 6 apporte des méthodologies d'évaluation associées à certaines exigences de l'IEC 62443. Elle vise notamment à rendre les évaluations plus reproductibles et comparables.

À ce jour, deux documents sont publiés :

-   **IEC/TS 62443-6-1** : méthodologie d'évaluation par rapport aux exigences de l'IEC 62443-2-4, relatives aux prestataires de services IACS
-   **IEC/TS 62443-6-2** : méthodologie d'évaluation des composants par rapport aux exigences de l'IEC 62443-4-2.

Ces documents ne doivent pas être confondus avec un programme de certification complet : l'IEC/TS 62443-6-2 précise notamment qu'elle ne définit pas, à elle seule, un schéma ou un programme de certification.

**Dans CyberRepères :** une page de synthèse (à venir) expliquera le rôle de ces méthodologies et leur articulation avec les normes évaluées.


## Les différents types de publications IEC

La série IEC 62443 ne se compose pas uniquement de normes internationales. Elle regroupe plusieurs types de publications, qui se distinguent notamment par leur objectif, leur portée et leur processus d'élaboration.

Il faut savoir distinguer ces différents types de publications IEC :

| Type de publication | Abréviation | Description |
|---|---|---|
| Norme internationale | **IEC** | Définit des exigences, des règles ou des recommandations faisant l'objet d'un consensus international. |
| Spécification technique | **IEC/TS** | Formalise des dispositions techniques sur un sujet lorsque le niveau de maturité ou de consensus ne permet pas nécessairement encore l'élaboration d'une norme internationale. |
| Rapport technique | **IEC/TR** | Apporte des informations, des analyses, des explications ou des éléments d'étude sur un sujet technique. |
| Spécification publiquement disponible | **IEC/PAS** | Permet de publier plus rapidement des spécifications techniques ayant recueilli un consensus, sans nécessairement suivre l'intégralité du processus d'élaboration d'une norme internationale. |


### Quelques exemples dans la série IEC 62443

| Référence | Type de publication | Sujet |
|---|---|---|
| IEC/TS 62443-1-1 | Spécification technique | Concepts et modèles |
| IEC/TS 62443-1-5 | Spécification technique | Schéma pour les profils de sécurité |
| IEC/TS 62443-6-1 | Spécification technique | Méthodologie d'évaluation de<br>l'IEC 62443-2-4 |
| IEC/TS 62443-6-2 | Spécification technique | Méthodologie d'évaluation de <br>l'IEC 62443-4-2 |
| IEC/TR 62443-2-3 | Rapport technique | Gestion des correctifs dans les<br>environnements IACS |
| IEC/TR 62443-3-1 | Rapport technique | Technologies de sécurité des <br>systèmes IACS |
| IEC/PAS 62443-2-2 | Spécification publiquement disponible | Dispositif de protection de sécurité <br>des systèmes IACS |
| IEC/PAS 62443-1-6 | Spécification publiquement disponible | Application de l'IEC 62443 à l'IIoT |

**Point de vigilance :** le type de publication ne suffit pas, à lui seul, à déterminer sa portée contractuelle ou son caractère normatif. Il convient de consulter le document concerné, son domaine d'application et son édition.

Les statuts et les éditions évoluant au fil des travaux de normalisation, il est recommandé de vérifier les références dans le catalogue officiel de l'IEC avant toute utilisation dans un projet.

## Par où commencer ?

Le meilleur point d'entrée dépend du rôle du lecteur et de la question qu'il cherche à résoudre.

| Votre préoccupation | Documents à regarder en priorité |
|---|---|
| Structurer le programme de cybersécurité d'une installation | IEC 62443-2-1 |
| Définir et maintenir les mesures de protection d'un système en exploitation | IEC PAS 62443-2-2 |
| Encadrer les exigences de cybersécurité d'un prestataire | IEC 62443-2-4 |
| Réaliser une analyse de risques et définir les zones et conduits | IEC 62443-3-2 |
| Définir les exigences de sécurité d'un système industriel | IEC 62443-3-3 |
| Développer un produit selon un cycle de développement sécurisé | IEC 62443-4-1 |
| Examiner les exigences techniques applicables à un composant | IEC 62443-4-2 |
| Évaluer la conformité à certaines exigences de la série | IEC 62443-6-1 ou IEC 62443-6-2, selon le périmètre |


Cette orientation est volontairement indicative. Le choix des documents applicables dépend du contexte, du périmètre étudié, des risques, du rôle de l'organisation et de l'édition des textes retenus.

## Le dossier IEC 62443 sur CyberRepères

Ce dossier sera enrichi progressivement. L'objectif n'est pas de reproduire les normes, dont les textes sont protégés et doivent être consultés auprès de leurs éditeurs, mais d'aider les professionnels à comprendre leur logique, leur complémentarité et leur utilisation dans les projets industriels.

### Comprendre les fondamentaux

-   **IEC 62443 -- Série 1 : fondamentaux et concepts** --- synthèse des     concepts, modèles et documents de référence.

### Approfondir les normes structurantes

**Organisation et management**

-   **IEC 62443-2-1** --- exigences relatives au programme de cybersécurité du propriétaire d'actifs IACS.
-   **IEC 62443-2-2** --- dispositif de protection de sécurité des systèmes IACS.
-   **IEC 62443-2-4** --- exigences relatives aux prestataires de services IACS.

**Sécurité des systèmes**

-   **IEC 62443-3-2** --- analyse de risques de sécurité pour la conception du système.
-   **IEC 62443-3-3** --- exigences de sécurité des systèmes et niveaux de sécurité.

**Sécurité des composants**

-   **IEC 62443-4-1** --- exigences relatives au cycle de développement sécurisé des produits.
-   **IEC 62443-4-2** --- exigences techniques de sécurité des composants IACS.

### Explorer les autres familles

-   **IEC 62443 -- Série 5 : profils de sécurité** --- principes, usages et évolution des profils.
-   **IEC 62443 -- Série 6 : méthodologies d'évaluation** --- principes d'évaluation associés aux exigences de certaines normes.

Les liens vers les pages seront ajoutés au fur et à mesure de leur publication.

<figure class="cr-diagram">
    <img
        src="{{ '/comprendre/images/IEC-62443_series.png' | relative_url }}"
        alt="Overview des publications de l'IEC 62443">
    <figcaption>
        Overview des publications de l'IEC 62443 - Source https://www.cybersecurity-lighthouse.com/
    </figcaption>
</figure>


## A savoir :

L'IEC 62443 constitue un référentiel structurant, mais elle ne doit pas être appliquée comme une liste uniforme d'exigences à cocher. Les documents pertinents, les exigences à retenir et les niveaux de sécurité visés doivent être déterminés en fonction du système étudié, de son contexte et de l'analyse de risques.

Enfin, l'IEC 62443 ne remplace ni l'analyse de risques propre à l'installation, ni les obligations réglementaires applicables, ni les exigences de sûreté et de sécurité propres au secteur concerné. Elle fournit un cadre pour construire une démarche cohérente et adaptée.

**Une meilleure articulation avec la famille ISO/IEC 27000**

Les évolutions récentes de l'IEC 62443, notamment l'édition 2024 de l'IEC 62443-2-1, renforcent l'articulation avec les systèmes de management de la sécurité de l'information (SMSI) définis par ISO/IEC 27001.

Cette évolution vise notamment à éviter les duplications d'exigences et à faciliter l'intégration de la cybersécurité industrielle dans une démarche globale de management de la sécurité de l'information.

L'IEC 62443 et ISO/IEC 27001 ne sont donc pas des référentiels concurrents : ils sont complémentaires. ISO/IEC 27001 apporte le cadre de management global, tandis que l'IEC 62443 apporte des dispositions adaptées aux spécificités des systèmes industriels (OT/IACS).


## Pour aller plus loin

-   [Catalogue officiel IEC -- recherche des publications IEC 62443](https://webstore.iec.ch/)
-   [ISA -- Présentation de la série ISA/IEC 62443](https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards)
-   [IEC TS 62443-1-5:2023 -- Schéma pour les profils de sécurité](https://webstore.iec.ch/en/publication/67461)
-   [IEC PAS 62443-2-2:2025 -- IACS security protection scheme](https://webstore.iec.ch/en/publication/63886)
-   [IEC TS 62443-6-1:2024 -- Méthodologie d'évaluation de l'IEC 62443-2-4](https://webstore.iec.ch/en/publication/67462)
-   [IEC TS 62443-6-2:2025 -- Méthodologie d'évaluation de l'IEC 62443-4-2](https://webstore.iec.ch/en/publication/67463)


## Glossaire

La série IEC 62443 s'appuie sur une terminologie internationale, issue du monde anglo-saxon. La maîtrise de ces termes et abréviations est importante pour comprendre les concepts du référentiel, mais également pour faciliter les échanges entre les différents acteurs de la cybersécurité industrielle.

Leur définition dans le contexte de l'IEC 62443 mérite parfois une attention particulière.


| Terme | Signification | Description | Référence IEC 62443 |
|---|---|---|---|
| **IACS** | Industrial Automation and Control Systems | Désigne les systèmes d'automatisation et de contrôle industriels. La notion est proche de celle d'ICS (*Industrial Control Systems*), mais l'IEC 62443 privilégie le terme IACS, qui met explicitement l'accent sur les fonctions d'automatisation (*Automation*) en complément du contrôle (*Control*). | Ensemble du référentiel |
| **IT** | Information Technology | Technologies de l'information : systèmes informatiques utilisés pour traiter, stocker, transmettre et exploiter les données de l'organisation. | IEC 62443 (environnement IT en interaction avec les IACS) |
| **OT** | Operational Technology | Technologies opérationnelles : systèmes matériels et logiciels permettant de surveiller, contrôler et piloter les équipements et processus physiques. | Ensemble du référentiel IEC 62443 |
| **PAS** | Publicly Available Specification | Spécification publiquement disponible : document technique publié rapidement pour répondre à un besoin identifié, sans suivre nécessairement l'intégralité du processus d'élaboration d'une norme internationale. | IEC/PAS |
| **TR** | Technical Report | Rapport technique : document apportant des informations, analyses ou éléments d'étude sur un sujet technique. | IEC/TR |
| **TS** | Technical Specification | Spécification technique : document formalisant des dispositions techniques sur un sujet donné. | IEC/TS |


*Dernière vérification des références et des statuts : novembre 2026.*

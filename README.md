---
title: "Principes de durcissement système"
description: "Comprendre le durcissement des systèmes : surface d'attaque, moindre privilège, défense en profondeur, guides et outils"
show_toc: true
---

## Introduction

Salut ! Dans cette ressource, on va plonger dans un concept crucial de la cybersécurité : le **durcissement des systèmes**.

![](images/durcissement-systeme.avif)

## 🤓 Objectifs

- ✅ Comprendre le concept de durcissement des systèmes

## 👮 Durcissement système ?

### Qu’est-ce que le durcissement ?

Le durcissement des systèmes consiste à utiliser des outils, méthodes et pratiques éprouvées pour réduire les points faibles de ton infrastructure. En gros, l'idée est de rendre tes systèmes plus sûrs et moins vulnérables aux attaques.

C'est un peu comme minimiser le nombre de portes et de fenêtres ouvertes dans ta maison pour que les acteurs malveillants aient moins d’endroits par où entrer. Moins ils ont de possibilités, plus tes systèmes sont sécurisés.

L'objectif principal du durcissement est de réduire la **surface d’attaque**.  
Pense au durcissement comme à la première ligne de défense dans ta stratégie de sécurité.

### Intégration dans le cycle de vie des TI

Le durcissement doit être une priorité tout au long du cycle de vie des technologies de l'information :

- **Installation initiale** : Commence par une base solide dès l'installation de tes systèmes. Utilise des **versions logicielles éprouvées et mises à jour**, et configure les **paramètres de sécurité par défaut**. Assure-toi que les systèmes d'exploitation et les applications sont installés à partir de sources fiables. Réalise toutes les mises à jour des composants avant d'installer ton système d'exploitation et tes services.

- **Configuration** : Assure-toi que tous les paramètres sont optimisés pour la sécurité. **Désactive les services inutiles**, **modifie les mots de passe par défaut**, et **configure des pare-feu** pour contrôler le trafic réseau. Implémente les **principes de moindre privilège** en limitant les droits des utilisateurs et des applications uniquement à ce qui est nécessaire pour leur fonction.

- **Maintenance régulière** : Continue de vérifier et d'améliorer la sécurité avec des mises à jour et des audits. Applique régulièrement les correctifs de sécurité et les mises à jour logicielles pour protéger contre les vulnérabilités connues. Utilise des outils de surveillance pour détecter des activités suspectes et réalise des audits de sécurité périodiques pour identifier et corriger les failles.

- **Fin de vie** : Quand il est temps de se débarrasser du matériel ou des logiciels, fais-le de manière sécurisée pour éviter que les données ne tombent entre de mauvaises mains. Utilise des techniques de **destruction des données conformes aux normes de sécurité**, comme l'effacement sécurisé des disques durs et la destruction physique des supports de stockage. Assure-toi également que les licences logicielles sont correctement révoquées et que les accès sont supprimés.

Durcir tes systèmes n'est pas juste une question de sécurité, c’est aussi une exigence légale dans beaucoup de cas.  
Des normes comme le **RGPD** pour la protection des données personnelles et d'autres cadres réglementaires spécifient clairement le durcissement comme une obligation.
{:.alert-info}

## 👉 Les principes à connaître pour s’atteler à la sécurisation d'un système

### Principe de minimisation de la surface d'attaque

Tout système d'exploitation embarque nécessairement une série de composants complexes (logiciels, services, firmwares, pilotes). Or chaque composant correspond à une série de lignes de code potentiellement perfectibles (car produits par des humains). Si on limite notre système aux composants strictement nécessaires, on limite les risques associés.

Il faut absolument éviter toute complexité inutile dans le but de :

- Réduire la surface d'attaque au strict minimum
- Permettre une mise à jour et un suivi des parties conservées du système
- Rendre la surveillance des systèmes plus simple car il y a donc moins de composants à prendre en compte

### Principe de moindre privilège

Ce principe définit que tout objet (dossier ou fichier) ou toute entité (personne, processus système, application) ne dispose pour réaliser ses tâches que des droits strictement nécessaires à leur exécution et rien de plus.

L'objectif est double :

**1 - Une vulnérabilité sur un système sera moins impactante si le dysfonctionnement est effectif sur un système disposant de privilèges "de service" plutôt qu'Administrateur**

Par exemple, le service web Apache de GNU/Linux s'exécute avec un processus "root" (c'est-à-dire disposant des droits maximums) afin de pouvoir lancer une écoute sur les ports TCP 80, 443. Des processus fils sont initialisés pour servir de tampons pour le traitement. Ces derniers disposent de privilèges moindres www-data ou nobody. Les vulnérabilités de type RCE (Remote Code Execution ou exécution de code à distance) impactant la machine ne peuvent ainsi permettre que l'accès à un système avec des privilèges moindres. Le processus root est isolé des processus fils.

On remarque que l'on a multiplié dans cet exemple le nombre de processus à surveiller. Les principes de sécurité se contredisent donc parfois et il peut être nécessaire d'introduire de la complexité pour la sécurité.

**2 - La compromission du système nécessite une escalade de privilèges, ce qui peut rendre cette dernière plus difficile à réaliser quand plusieurs mécanismes de sécurité sont en place**

Dans le cas de la compromission du service Apache, on se retrouve avec des droits www-data très limités et il faut trouver un moyen d'augmenter ses privilèges. Car on ne peut pas avec les droits www-data installer de programmes ou écouter sur des ports TCP. L'accès à l'arborescence du système est réduit.

### Principe de défense en profondeur

Dans un système d'exploitation, il y a plusieurs aspects du système à défendre et on peut voir cela comme une suite de couches à sécuriser :

![](images/couches-defense-en-profondeur.png)

- Pour le **Matériel**, on regarde par exemple les vulnérabilités du [CPU](https://docs.kernel.org/admin-guide/hw-vuln/index.html).
- Pour les **Firmwares**, on peut mettre en place des mécanismes tels que le [secure boot](https://fr.wikipedia.org/wiki/UEFI) ou le [TPM](https://fr.wikipedia.org/wiki/Trusted_Platform_Module).
- S'il y a un **Hyperviseur** qui héberge une machine virtuelle sur laquelle le système d'exploitation est installé, il peut être sujet à des vulnérabilités lui aussi.
- Pour les **Pilotes (et le Noyau)**, nous pouvons traiter les paramétrages des systèmes de sécurité du noyau comme [SELinux](https://fr.wikipedia.org/wiki/SELinux) ou encore [les paramétrages de la pile réseau](https://www.cyberciti.biz/faq/linux-kernel-etcsysctl-conf-security-hardening/).
- Pour les **Services**, on peut intervenir sur [la configuration du service SSH](https://linux-audit.com/audit-and-harden-your-ssh-configuration/) ou encore sur [la suppression des services vulnérables](https://www.linuxjournal.com/content/systemd-service-strengthening).
- Pour l'**OS UI**, on aborderait les vulnérabilités de Xorg ou des environnements de bureau comme Gnome ou KDE.
- Pour le **Middleware**, nous serons plutôt dans un cas plus spécifique aux serveurs et on pourrait traiter le service [Tomcat](https://tomcat.apache.org/tomcat-9.0-doc/security-howto.html).
- Pour les **Applications**, on pourrait agir sur la configuration et le durcissement du navigateur web Firefox ou d'[une application web](https://www.acunetix.com/blog/web-security-zone/web-system-hardening-5-easy-steps/).

Chaque couche de sécurité doit s'accompagner de signaux, d'alarmes (courriels ou popups) ou d'évènements journalisés (logs). L'objectif est de permettre de réagir et d'assurer l'investigation sur le contexte de la compromission.
{:.alert-info}

## 📚 Guides et référentiels

Il n'existe aucune méthode magique pour durcir tes systèmes. Il s'agit principalement de s'informer, d'étudier des guides ou référentiels, et surtout, de mettre à l'épreuve tes différentes configurations dans des **environnements de tests** afin de valider leur mise en production.

Pour t'aider dans ta démarche de durcissement, tu peux te référer à des guides comme ceux de l'ANSSI :

* [Recommandations pour l’administration sécurisée des SI reposant sur AD](https://cyber.gouv.fr/publications/recommandations-pour-ladministration-securisee-des-si-reposant-sur-ad)
* [La défense en profondeur appliquée aux systèmes d’information](https://www.ssi.gouv.fr/guide/la-defense-en-profondeur-appliquee-aux-systemes-dinformation/)
* [Recommandations de sécurité relatives à un système GNU/Linux](https://cyber.gouv.fr/publications/recommandations-de-securite-relatives-un-systeme-gnulinux)
* [Recommandations de configuration matérielle de postes clients et serveurs x86](https://cyber.gouv.fr/publications/recommandations-de-configuration-materielle-de-postes-clients-et-serveurs-x86)

D'autres organisations comme le [CIS](https://en.wikipedia.org/wiki/Center_for_Internet_Security) ou le [NIST](https://fr.wikipedia.org/wiki/National_Institute_of_Standards_and_Technology), formalisent des guides de durcissement pour de nombreux systèmes d'exploitation :

* [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)
* [STIG](https://public.cyber.mil/stigs/)

Et n'oublions pas les recommandations de sécurité et de configuration fournies par les éditeurs eux-mêmes, par exemple celles de Microsoft :

* [Microsoft Security Baseline](https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/windows-security-baselines)

## 🔧 Outils

Il existe aussi une multitude d'outils (automatisés ou non) qui s'appuient sur les guides et référentiels cités précédemment pour t'aider dans cette démarche, comme par exemple :

* [Lynis](https://cisofy.com/lynis/) pour auditer les systèmes Linux
* [OpenScap](https://www.open-scap.org/) solution de sécurité open-source, conçue pour évaluer, mesurer et renforcer la conformité des systèmes aux standards de sécurité
* [HardeningKitty](https://github.com/scipag/HardeningKitty) pour auditer les systèmes Windows

On retrouve aussi des outils spécialisés dans l'audit et la mise en conformité des environnements spécifiques, comme l'Active Directory :

- [Ping Castle](https://www.pingcastle.com/) : outil français dont l'objectif est de réaliser un audit de l'Active Directory et/ou l'Azure Active Directory
- [Purple Knight](https://www.semperis.com/fr/purple-knight/) : outil d'évaluation de la sécurité pour Active Directory. Permet de scanner rapidement les environnements pour identifier et corriger les vulnérabilités critiques et les mauvaises configurations.
- [Netwrix Auditor for Active Directory](https://www.netwrix.fr/netwrix_change_notifier_for_active_directory.html) : solution complète : surveillance et audit détaillés des modifications, configurations et accès dans les environnements Active Directory
- [ADMiner](https://github.com/Mazars-Tech/AD_Miner) : outil d'analyse et de reporting pour Active Directory. Insights détaillés sur les utilisateurs, les groupes et les permissions au sein de l'AD
- [ADTimeLine](https://github.com/ANSSI-FR/ADTimeline) : outil analytique qui permet de visualiser l'historique des événements et des modifications dans Active Directory
- [BloodHound](https://github.com/BloodHoundAD/BloodHound) : outil d'analyse de sécurité utilisé pour identifier les chemins d'attaque complexes et les relations au sein d'Active Directory
- [HardenAD](https://hardenad.net/) : Scripts PowerShell et GPO à exécuter sur le contrôleur de domaine pour une mise en conformité

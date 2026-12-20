# Configuration d'une infrastructure Proxmox

## Informations de développement

La base commune est développée et maintenue par **Baptiste Lavogiez** et **Jonas Facon**, avec pour objectif de proposer une infrastructure serveur fiable, automatisée et reproductible autour de Proxmox VE.

Notre projet commun a vocation à être la source commune de nos infrastructures Proxmox personnelles (templates, outils d'administration type VPN...). Puisqu'ayant chacun un serveur avec des besoins et services différents, ce dépôt est forké par chacun.

Puisque le dépôt doit être public, et pour que les workflows le soient aussi, nous restons sur GitHub par simplicité. 

**Pour des raisons de sécurité vis-à-vis des runners auto-hébergés, les dépôts fork n'autorisent pas de PR (un run non autorisé pourrait être une intrusion sur le réseau privé au PVE). Pour faire une PR en n'étant pas membre, il faut la faire sur le dépôt commun (il n'a aucun runner privé rattaché).** 

Ce projet privilégie une approche Infrastructure as Code et similaire aux principes GitOps.

### Réalisé par

| Auteur            | Email                                                             | GitHub                                                           |
| ----------------- | ----------------------------------------------------------------- | ---------------------------------------------------------------- |
| Baptiste Lavogiez | [baptiste.lavogiez@proton.me](mailto:baptiste.lavogiez@proton.me) | [blavogiez](https://github.com/blavogiez) |
| Jonas Facon       | [jonas.facon@proton.me](mailto:jonas.facon@proton.me)             | [Jonas0o0](https://github.com/Jonas0o0)   |

## Présentation

L’objectif de ce projet est de concevoir un serveur Proxmox VE clé en main.
Il est pensé pour fournir une base solide regroupant les services essentiels dont tout serveur a besoin, comme un VPN, un reverse proxy, ainsi qu’une configuration sécurisée et fiable.
Cela inclut notamment le chiffrement des disques, les sauvegardes automatiques et la gestion de réseaux virtuels isolés (SDN Proxmox : prvvnet1 pour l'admin et pubvnet1 pour les services exposés), injoignables depuis le reste du réseau local. L'accès admin passe uniquement par VPN WireGuard (wg-easy), avec résolution DNS interne via CoreDNS et HTTPS interne via Caddy (challenge DNS-01 Cloudflare, donc aucune IP publique exposée).

Pour plus de détails sur l'architecture réseau et les composants, consultez la **[Documentation de l'Infrastructure](docs/INFRA.md)**.

Les autres docs sont dispos ici :
- [Quickstart](docs/QUICKSTART.md)
- [Déploiement](docs/DEPLOYMENT.md)
- [HTTPS interne](docs/HTTPS-INTERNE.md)
- [Monitoring](docs/MONITORING.md)
- [État distant Terraform](docs/TERRAFORM-REMOTE-STATE.md)

## Conventions de développement

Puisqu'il s'agit d'un projet commun, nous définissons ces conventions :
- Lorsque l'on utilise un nouvel outil, se renseigner rapidement sur les bonnes pratiques
- Appliquer les principes [DRY, KISS, YAGNI](https://scalastic.io/solid-dry-kiss/)
- [Feature branch](https://www.atlassian.com/fr/git/tutorials/comparing-workflows/feature-branch-workflow) et pull requests (à part pour des petits edit / modifications de doc)
- Pour les installations complexes, écrire une documentation / procédure pour que l'autre puisse la reproduire

## Approche GitOps & auto-déploiement

Le projet repose sur une approche GitOps : le dépôt Git constitue la source de vérité de l’infrastructure.

Ainsi, sur les dépôts forks, chaque modification sur la branche `perso` (ou un déclenchement manuel) met à jour les serveurs automatiquement, ce qui garde une configuration cohérente, versionnée et reproductible. Sur ce dépôt commun, la CI ne fait que passer les linters (checkov, tflint, hadolint) sur des runners publics.

Pour résumer rapidement, les déploiements des services d'administration sont réalisés par playbooks, avec un playbook Ansible pouvant assurer le déploiement de n'importe quel service en argument (grâce à l'arborescence du dépôt avec une logique uniforme). En CI/CD, nous itérons donc sur tous les services déployables et appelons ce playbook.

Ce playbook va :
- charger les configurations et secrets déchiffrés depuis `settings.enc.yml` via SOPS ;
- copier la stack vers l'hôte cible (VM ou LXC) ;
- injecter les variables et secrets dans les templates Jinja2 ;
- relancer la stack Docker Compose si des fichiers ont changé.

### Optimisation

Nous utilisons une [action réutilisable](https://github.com/tj-actions/changed-files) qui détecte si un fichier du service a changé dans le dernier commit (configuration conteneur / fichier monté). Ainsi, seuls les services qui ont changé (= ayant besoin d'être redéployés) sont redéployés. C'est dans notre cas plus rapide et optimisé que de faire le playbook ansible sur tous les hôtes car nos services changent rarement, et dans le cas d'une "vérification de changement" uniquement par Ansible on perdrait le temps à contacter tous les hôtes, alors qu'en réalité on peut savoir qui a besoin d'être redéployé avec le dernier commit.

Côté GitHub Actions, le système de matrix permet de paralléliser un job sur lequel est itéré une liste, en l'occurrence les services (obtenus par [cette action réutilisable](https://github.com/philips-labs/list-folder-action))

Ces mises à jour sont appliquées sur les dépôts forks. En voici un exemple (déclenchement manuel, avec tout de déployé) : 
<img width="1198" height="596" alt="image" src="https://github.com/user-attachments/assets/1bae44da-15ec-4ae2-846d-1de670e07528" />

[Run correspondant](https://github.com/blavogiez-org/proxmox-configuration/actions/runs/28758799580)

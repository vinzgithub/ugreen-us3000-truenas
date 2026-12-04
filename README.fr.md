# Faire fonctionner l'UGREEN US3000 sous TrueNAS SCALE

[English version](README.md)

J'utilise un NAS UGREEN DXP4800 Plus sous TrueNAS. Je souhaitais que mon US3000 puisse maintenir le NAS en fonctionnement lors de courtes coupures, l'arrêter proprement lors d'une coupure prolongée et lui permettre de redémarrer au retour du secteur.

Les informations transmises par le support UGREEN m'ont aidé à poursuivre mes recherches. J'ai testé une solution associant un conteneur NUT plus récent au moniteur UPS intégré de TrueNAS. Je partage ici ce qui a fonctionné sur mon installation, pour aider les autres utilisateurs.

## Par où commencer ?

1. [Guide d'installation pas à pas](docs/installation.fr.md) — prérequis, détection USB, conteneur, configuration TrueNAS et récupération facultative.
2. [Tests et dépannage](docs/testing.fr.md) — précautions, résultats attendus et résultats réels.
3. [Exemples de configuration](config/) — remplacez les champs à remplir avant installation.
4. [Scripts d'arrêt et de récupération](scripts/) — exemples facultatifs, à lire avec le guide avant utilisation.

## Matériel et versions testés

| Composant | Version/modèle |
|---|---|
| NAS | UGREEN DXP4800 Plus |
| Onduleur | UGREEN US3000 |
| TrueNAS | 25.10.8 |
| NUT dans Docker | 2.8.5, usbhid-ups / Arduino |
| Moniteur UPS natif | NUT 2.8.0, mode secondaire |

```mermaid
flowchart LR
  A[Onduleur US3000] -->|USB| B[Conteneur NUT]
  B -->|Connexion NUT locale| C[Moniteur UPS TrueNAS]
  C --> D[Arrêt propre du NAS]
  D --> E[Coupure UPS et réveil RTC facultatifs]
```

J'ai retenu une temporisation de 30 minutes de fonctionnement continu sur batterie ou un arrêt anticipé sous 35 % de charge indiquée. Lors du dernier essai du 4 décembre 2026, l'arrêt a commencé après 28 min 51 s à 33 %, la commande UPS a été acceptée, le NAS a redémarré après le retour secteur et tous les pools ZFS étaient sains.

## À lire avant installation

Il s'agit d'une solution communautaire indépendante. Les réglages du pilote et les observations proviennent de mon installation. Les trois scripts reprennent les fichiers originaux testés, avec des chemins anonymisés et une protection supplémentaire contre les champs non renseignés. Le modèle Compose reprend les paramètres inspectés du conteneur, notamment l'image épinglée et l'accès USB restreint ; les variables d'environnement n'ont pas été auditées et le déploiement sur un NAS vierge n'a pas été testé. Les délais électriques exacts, l'origine du redémarrage et les coupures successives restent à vérifier. Aucune adresse de réseau personnel ni aucun secret réel n'est publié.

## Remerciements

Merci au support UGREEN, aux développeurs de Network UPS Tools et à la communauté TrueNAS.

- [J-u-n-o/nut-upsd — projet de l'image Docker](https://github.com/J-u-n-o/nut-upsd)
- [Network UPS Tools](https://networkupstools.org/)
- [Documentation TrueNAS](https://www.truenas.com/docs/)

Contenu original sous licence MIT. Les logiciels tiers conservent leurs licences respectives.

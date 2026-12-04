# Guide d'installation — UGREEN US3000 sous TrueNAS SCALE

[English](installation.md) · [Accueil](../README.fr.md)

## 1. Avant de commencer

J'ai testé cette méthode sur un DXP4800 Plus sous TrueNAS 25.10.8. Le moniteur NUT intégré était en version 2.8.0 ; le conteneur utilisait NUT 2.8.5 avec le sous-pilote HID Arduino. Il s'agit d'une solution communautaire, pas d'un installateur officiellement pris en charge.

Sauvegardez la configuration TrueNAS et vos données importantes. Prévoyez un accès physique au NAS, une plage de maintenance et la possibilité de rétablir immédiatement le secteur. Pour simuler une coupure, débranchez l'alimentation secteur de l'onduleur, jamais sa sortie DC ni son câble USB. Ne commencez pas si un pool est dégradé ou la batterie déchargée.

Le principe est simple : le conteneur dialogue avec l'onduleur en USB ; TrueNAS interroge le conteneur localement et reste responsable de l'arrêt du NAS. Un seul pilote doit accéder au périphérique USB.

## 2. Identifier l'onduleur et préparer le stockage privé

Branchez le câble USB de données et ouvrez le Shell TrueNAS :

```sh
lsusb
```

Recherchez l'identifiant 2b89:ffff. S'il est absent, vérifiez le câble et le port USB. Notez le numéro de bus et de périphérique : il peut changer après un redémarrage.

Créez un dataset privé depuis l'interface TrueNAS, puis deux répertoires nut et control. Remplacez les champs `<POOL>` et `<PRIVATE_DATASET>` par vos propres valeurs avant toute commande. Ne partagez jamais ces dossiers en SMB/NFS. Le dossier control doit appartenir à root (droits 700), les scripts doivent avoir les droits 700 et le fichier de mot de passe les droits 600.

## 3. Préparer le conteneur NUT

Récupérez les exemples dans [config](../config/). Retirez le suffixe .example lors du déploiement. Les réglages du pilote ups.conf ont été testés. Le fichier Compose reprend les paramètres inspectés du conteneur, avec des chemins anonymisés ; ce n'est pas un export complet de l'application.

L'image réellement utilisée lors des essais a été confirmée par docker inspect :

```text
ghcr.io/j-u-n-o/nut-upsd@sha256:1585dffde704770400fa8237d3ed0bc2630d9483653e18fb000c6ab1d55b495d
```

Cette référence épingle le contenu de l'image. Le périphérique USB est transmis directement au conteneur avec les permissions rw ; remplacez les numéros de bus et de périphérique par ceux de votre installation. Le conteneur inspecté utilise `docker-entrypoint.sh`, sans commande supplémentaire ni utilisateur imposé, un réseau d'application standard, un redémarrage `unless-stopped`, aucun mode privilégié, un port accessible uniquement en local et un montage `/etc/nut` en lecture seule. Les variables d'environnement n'ont pas été auditées ; consultez le [projet de l'image](https://github.com/J-u-n-o/nut-upsd) et validez le modèle sur votre installation.

Remplacez les champs à remplir dans compose.yaml et upsd.users. Générez deux mots de passe robustes et différents. Limitez la lecture de upsd.users au compte de service nécessaire. Si l'image exige un montage en écriture, étudiez ses besoins avant de modifier les droits. Évitez le mode privilégié si un accès USB restreint suffit.

Dans Apps > Discover Apps, ouvrez le menu à trois points et choisissez **Install via YAML**. Donnez un nom à l'application (par exemple `nut-us3000`), collez le modèle Compose adapté, relisez et installez. Voir la [documentation TrueNAS sur les applications personnalisées](https://www.truenas.com/docs/scale/25.10/scaleuireference/apps/installcustomappscreens/). N'installez pas de paquets directement sur le système TrueNAS. Désactivez tout pilote USB concurrent avant de démarrer le conteneur, en maintenant une protection pendant la transition.

Publiez le port TCP 3493 uniquement sur 127.0.0.1. L'écoute générique dans le conteneur ne signifie pas que le service doit être exposé au réseau local. Vérifiez depuis le NAS :

```sh
ss -ltn | grep ':3493'
upsc us3000ups@127.0.0.1
upscmd -l us3000ups@127.0.0.1
```

Vous devez obtenir une écoute locale, battery.charge, ups.status, battery.charge.low = 35 et la commande shutdown.return dans la liste. Vérifiez la version du pilote dans les journaux du conteneur. N'envoyez pas encore la commande d'arrêt. En cas d'échec, vérifiez les journaux, les droits USB et la version du pilote. Un mapping USB fixe doit être revérifié après redémarrage.

## 4. Configurer le service UPS intégré de TrueNAS

Dans l'interface TrueNAS, ouvrez System Settings > Services > UPS (les intitulés peuvent varier). Sélectionnez le mode secondaire/SLAVE.

| Paramètre | Valeur |
|---|---|
| Identifiant | us3000ups |
| Hôte distant | 127.0.0.1 |
| Port distant | 3493 |
| Utilisateur de supervision | monitor |
| Mot de passe | Votre mot de passe de supervision |
| Mode d'arrêt | UPS goes on battery |
| Temporisation | 1800 secondes |
| Extinction UPS | Désactivée avec le script personnalisé |

Enregistrez, démarrez le service et activez son démarrage automatique. Conservez d'abord la commande d'arrêt standard TrueNAS jusqu'à ce que la supervision soit vérifiée. Le montage final testé utilisait une commande personnalisée, décrite plus bas.

```sh
systemctl is-active nut-monitor
midclt call ups.config | jq '{mode,identifier,remotehost,remoteport,shutdown,shutdowntimer,powerdown}'
journalctl -u nut-monitor -n 30 --no-pager
```

Résultat attendu : service actif et communication établie. Ne publiez pas la sortie complète de l'API, qui peut contenir des secrets. Si l'authentification échoue, vérifiez les identifiants de supervision et le rôle secondaire côté serveur.

## 5. Comprendre les seuils

Le délai de 1800 secondes correspond à une coupure secteur continue ; il est annulé lorsque le secteur revient. ignorelb et override.battery.charge.low = 35 permettent au pilote de recalculer l'état de batterie faible à partir de la jauge. Cela remplace le signal natif : vérifiez d'abord que la jauge est fiable. Le déclenchement intervient sous 35 %, sans garantie d'une réserve de 35 %. Le moniteur peut nécessiter un délai supplémentaire. Ces valeurs sont mon choix et non une recommandation du constructeur.

OL signifie secteur présent, OB fonctionnement sur batterie, LB batterie faible. J'ai observé OL DISCHRG CHRG sur secteur : je ne considère donc pas DISCHRG seul comme une coupure.

## 6. Facultatif : gérer le redémarrage automatique

Lisez les [scripts](../scripts/) avant toute installation. Ce sont des modèles adaptés, pas un installateur automatique. Copiez shutdown.sh.example dans votre dossier control sous le nom shutdown.sh, adaptez DIR, vérifiez les chemins des exécutables et créez de manière sécurisée le fichier password contenant le mot de passe du compte dédié à l'arrêt. Ne mettez pas ce secret dans l'historique du Shell ni dans Git. Ce compte est limité à shutdown.return.

Voici un exemple concret. Adaptez d'abord la variable suivante (le chemin est fictif) :

```sh
CONTROL='/mnt/<POOL>/<PRIVATE_DATASET>/control'
# Remplacer les champs avant d'exécuter les commandes suivantes.
# Copier les fichiers .example téléchargés dans CONTROL sans le suffixe.
chown root:root "$CONTROL" "$CONTROL"/*.sh
chmod 700 "$CONTROL" "$CONTROL"/*.sh
# Créer le fichier password avec un éditeur privé, pas en ligne de commande.
chown root:root "$CONTROL/password"
chmod 600 "$CONTROL/password"
sh -n "$CONTROL/shutdown.sh"
"$CONTROL/shutdown.sh" --check
```

Effectuez ces vérifications en root. Ce contrôle vérifie l'état, les délais et la présence de la commande ; il ne valide pas la coupure de sortie. L'option --shutdown est DESTRUCTIVE : elle peut éteindre le NAS et la sortie de l'onduleur.

Le script testé demande shutdown.return uniquement si OB est présent et OL absent, puis éteint le NAS même si la demande échoue. Sur secteur, il ne demande pas la coupure de sortie. Le délai offdelay de 180 secondes doit dépasser le temps réel nécessaire à l'arrêt propre du NAS. N'activez pas ce script avant de l'avoir vérifié. Une commande acceptée ne prouve pas une coupure électrique effective.

Dans la configuration UPS supportée par TrueNAS, indiquez comme commande d'arrêt le chemin absolu du script suivi de --shutdown. Si votre version ne propose pas ce réglage, consultez la documentation de son API plutôt que de modifier les fichiers NUT générés. Vérifiez le paramètre BIOS de retour secteur (Power On dans mon cas).

Le script RTC facultatif programme un réveil à 600 secondes et utilise un marqueur destiné à éviter les réveils en boucle. Le script de réarmement reprend le fichier original testé, avec des chemins anonymisés et une protection supplémentaire contre les champs non renseignés. Testez le RTC séparément, notamment au retour secteur et en cas de démarrage sur batterie. Pour reproduire le réglage RTC, copiez les trois scripts sans le suffixe `.example`, adaptez `DIR` dans chacun et appliquez les droits indiqués plus haut. Dans **System > Advanced Settings > Cron Jobs > Add**, indiquez la commande `/mnt/<POOL>/<PRIVATE_DATASET>/control/rtc-recovery.sh` (champs à remplacer), l'utilisateur `root`, la planification personnalisée `* * * * *` (toutes les minutes) et cochez Enabled. Enregistrez. Voir la [documentation des tâches cron](https://www.truenas.com/docs/scale/25.10/scaletutorials/systemsettings/advanced/managecronjobsscale/). Vérifiez la présence de la tâche avec cette commande consultative :

```sh
midclt call cronjob.query | jq '.[] | select(.command | contains("rtc-recovery.sh")) | {user, schedule, enabled}'
```

Résultat attendu : root, cinq champs `*`, enabled true. Après avoir vérifié `shutdown-rtc.sh --check`, indiquez dans le service UPS le chemin absolu de `shutdown-rtc.sh` suivi de `--shutdown`, à la place de `shutdown.sh --shutdown`. Voir la [documentation du service UPS](https://www.truenas.com/docs/scale/25.10/scaleuireference/systemsettings/services/upsservicesscreenscale/). La tâche de réarmement ne supprime le marqueur qu'après un nouveau démarrage et le retour secteur ; elle ne réveille pas elle-même le NAS. Ne déployez pas ce modèle en production sans recette ; la désactivation d'une alarme RTC peut interférer avec d'autres réveils programmés.

## 7. Tester progressivement

Suivez la [procédure de recette et les résultats](testing.fr.md). Commencez par une courte coupure secteur, vérifiez le retour de OL et l'annulation du timer. Ensuite seulement, réalisez un arrêt complet sous surveillance. Gardez une possibilité de retour arrière et restez présent lors des premiers essais.

## 8. Maintenance et retour arrière

Après une mise à jour TrueNAS ou du conteneur, vérifiez le mapping USB, la version du pilote, la communication, l'ordre de démarrage et la commande d'arrêt. Consultez les journaux localement. Pour revenir en arrière, restaurez une commande d'arrêt supportée avant de supprimer les scripts ou le conteneur ; rétablissez rapidement une supervision UPS compatible. Ne laissez pas TrueNAS dépendre d'un script supprimé. Désactivez la tâche de réarmement et annulez uniquement l'alarme RTC dont vous êtes propriétaire.

Dans mon installation, la configuration et les scripts résident sur un pool de données : si ce dernier est indisponible, le script d'arrêt peut l'être aussi. Un mécanisme de repli supporté hors pool reste à définir. Les coupures successives, les délais électriques exacts et l'origine précise du réveil RTC ne sont pas entièrement validés.

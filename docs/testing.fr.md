# Tester la protection du NAS

[English](testing.md) · [Installation](installation.fr.md)

## Avant de toucher à l'alimentation

Sauvegardez vos données, vérifiez l'état des pools, rechargez complètement la batterie et prévoyez un accès physique. Arrêtez les charges inutiles. Débranchez uniquement l'entrée secteur de l'onduleur, jamais sa sortie vers le NAS. N'exécutez pas shutdown.return pour découvrir ce que fait la commande.

## Essai 1 — Coupure courte

Ouvrez deux shells :
```sh
watch -n 5 'upsc us3000ups@127.0.0.1 ups.status; upsc us3000ups@127.0.0.1 battery.charge'
```
```sh
journalctl -fu nut-monitor
```
Débranchez brièvement le secteur de l'onduleur. Vous devez voir OB et le démarrage du timer. Rétablissez le secteur bien avant les seuils d'arrêt. Vous devez retrouver OL et constater l'annulation du timer. Si ce n'est pas le cas, arrêtez les essais et recherchez la cause. DISCHRG seul ne signifie pas une coupure.

## Essai 2 — Arrêt complet

Batterie pleine et NAS sain, reproduisez la coupure sous surveillance. Observez la charge et la durée. Le timer est de 1800 secondes ; l'autre déclencheur est OB + LB sous 35 %. Aucun ne garantit une réserve minimale fixe. Rétablissez immédiatement le secteur si la batterie chute anormalement vite ou si le NAS ne commence pas son arrêt. Ne cherchez pas à vider la batterie.

Avec le script personnalisé, vérifiez que le NAS termine son arrêt avant la coupure de sortie. Dans le cas contraire, n'utilisez plus ce script avant d'avoir revu le délai. Après l'arrêt, rétablissez le secteur et observez le redémarrage ; soyez prêt à redémarrer manuellement. Vérifiez :
```sh
systemctl is-active nut-monitor
upsc us3000ups@127.0.0.1 ups.status
zpool status -x
```

## Résultats réels — 4 décembre 2026

| Événement | Observation |
|---|---|
| Début de la coupure finale | 100 % |
| Charge juste avant LB | 35 % |
| Apparition de LB | 33 % |
| Déclenchement de l'arrêt | 28 min 51 s après la coupure |
| Alarme RTC | Programmée à 600 s |
| shutdown.return | Acceptée |
| Voyant de l'onduleur | Éteint |
| NAS | Redémarré après retour secteur |
| Moniteur NUT | Reconnecté |
| ZFS | Tous les pools sains |

Le seuil batterie a déclenché l'arrêt avant l'expiration des 30 minutes. Un essai préalable sous surveillance avec un seuil temporaire de 95 % a également déclenché l'arrêt. Le seuil final a été remis à 35 %.

La cause précise du dernier redémarrage (RTC ou retour secteur), la tension de sortie, les délais électriques exacts, l'arrêt par expiration du timer de 30 minutes et les coupures successives ne sont pas tous validés indépendamment. Une commande acceptée ne suffit pas à le démontrer.

## Dépannage

| Symptôme | Premier contrôle |
|---|---|
| USB absent | Câble de données, lsusb, permissions USB |
| Pilote en échec | Version NUT réelle et support Arduino |
| Connexion refusée | Journaux du conteneur et port local |
| Authentification en échec | Identifiants distincts et rôle secondaire |
| OL DISCHRG CHRG | Vérifier OL/OB plutôt que DISCHRG seul |
| NAS ne redémarre pas | BIOS, sortie électrique, RTC, accès physique |
| Pool indisponible | Le script personnalisé peut être indisponible |

Ne partagez que des extraits de journaux anonymisés, sans secrets, noms de machines, journaux d'audit bruts ni adresses réseau privées.

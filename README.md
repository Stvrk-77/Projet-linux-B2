# Infrastructure Linux · Routage, DNS et service web

Projet de B2 réalisé en équipe autour d’un routeur Linux, d’un serveur web et d’un client de test. Le lab documente le chemin réseau jusqu’au service, puis les opérations de sauvegarde et de restauration.

## Périmètre technique

| Domaine | Mise en pratique |
| --- | --- |
| Réseau | Adressage statique, routage IPv4, NAT et tests de connectivité |
| Services | Résolution DNS, serveur web Nginx et HTTPS |
| Accès | Filtrage avec iptables et administration SSH |
| Continuité | Sauvegarde avec rsync et procédure de restauration |

## Fichiers à consulter

- [Commandes et diagnostic](Commande.md)
- [Configuration du routeur](setupRouteur.sh), [du serveur web](setupServerweb.sh) et [du client](Setupclient.sh)
- [Historique des commandes](historiquedecommande.md) et [notes de restauration](scriptRestorationwebcloné)

Les scripts modifient la configuration du système. Les lire et adapter les noms d’interfaces, les adresses et les chemins avant de les exécuter sur des VM de lab.

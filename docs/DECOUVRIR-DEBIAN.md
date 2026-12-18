# Découvrir Debian sans installer immédiatement

Debian est un système d'exploitation constitué de nombreux logiciels libres. La procédure ci-dessous permet de préparer un essai; elle ne modifie rien tant qu'aucune opération n'est lancée.

## Préparer l'essai

1. Sauvegarder ses données importantes et vérifier que la restauration fonctionne. Repérer le modèle et l'architecture de l'ordinateur; vérifier dans la documentation officielle la compatibilité du matériel.
2. Consulter la [page de téléchargement Debian](https://www.debian.org/distrib/) et choisir une image **live** adaptée lorsqu'elle existe pour sa machine. La page indique les architectures disponibles. L'image d'installation réseau n'est pas la même chose qu'une session live.
3. Suivre la [méthode officielle de vérification des images](https://www.debian.org/CD/verify) : vérifier la signature du fichier de sommes, puis comparer la somme de l'image. Une somme trouvée sans vérification de sa provenance ne prouve pas l'authenticité.
4. Pour préparer une clé USB, lire les instructions de la version et du matériel dans le [manuel d'installation](https://www.debian.org/releases/stable/installmanual). **L'écriture d'une image efface normalement le contenu du support choisi** : identifier soigneusement la clé et sauvegarder son contenu. Ne pas sélectionner le disque interne.
5. Démarrer sur le support et choisir la session d'essai si elle est proposée, pas l'installation. Tester affichage, réseau et périphériques. Une session live peut ne pas conserver les modifications après arrêt.

L'installation sur disque, le partitionnement et un double démarrage peuvent entraîner une perte de données ou rendre un système inaccessible. Ne pas les lancer avant d'avoir lu le manuel approprié et compris les choix. Certaines configurations nécessitent des pilotes ou firmwares supplémentaires; vérifier leur licence et les conditions propres à chaque composant.

## Ressources

- [Téléchargement et essai Debian](https://www.debian.org/distrib/).
- [Vérifier l'authenticité des images](https://www.debian.org/CD/verify).
- [Manuel d'installation selon l'architecture](https://www.debian.org/releases/stable/installmanual).

Pages officielles consultées le 18 décembre 2026. Aucun fichier système ni image n'est fourni par ce dépôt; vérifier les droits et conditions des composants téléchargés.

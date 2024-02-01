# Table des matières

- [Informations](https://github.com/DylanBerney/BCKP/wiki/Plan-de-backup#informations-)
	- [Données utilisateurs](https://github.com/DylanBerney/BCKP/wiki/Plan-de-backup#donn%C3%A9es-des-utilisateurs-)
	- [Nombre de données sauvegardé chaque semaine](https://github.com/DylanBerney/BCKP/wiki/Plan-de-backup#nombre-de-donn%C3%A9es-sauvegard%C3%A9-chaque-semaine)
		- [Données utilisateurs chaque semaines :](https://github.com/DylanBerney/BCKP/wiki/Plan-de-backup#donn%C3%A9es-utilisateurs-chaque-semaines-)
		- [Données serveurs chaque semaines :](https://github.com/DylanBerney/BCKP/wiki/Plan-de-backup#donn%C3%A9es-serveurs-chaque-semaines-)
- [Stratégie backup choisie](https://github.com/DylanBerney/BCKP/wiki/Plan-de-backup#strat%C3%A9gie-backup-choisie-)
	- [Différencier les données serveur et utilisateurs.](https://github.com/DylanBerney/BCKP/wiki/Plan-de-backup#diff%C3%A9rencier-les-donn%C3%A9es-serveur-et-utilisateurs)
# Informations :

## Données des utilisateurs :

- 30 postes nomades (PC Portable) avec des données dessus (5 Go par postes);
- 1 serveur Web 10Go (Debian)  
- 1 serveur AD 40Go (Windows serveur)
- 1 serveur de fichier qui contient :
    -  des communs pour les 4 secteurs de l'entreprise (10 go par secteurs) :
        - Direction
        - RH
        - Production
        - Recherche
    -  des répertoires personnelles pour les 100 employés (5go par employés)
## Nombre de données sauvegardé chaque semaine

![Backup_Schéma](assets/Schéam_backup.jpg)

### Données utilisateurs chaque semaines :
| Nombre d'éléments | Données à sauvegarder par machines | Données totale par section |
| ---- | ---- | ---- |
| 30 PC portables pour les employés | 5 Gb | 150 GB |
| 4 Espaces commun | 10 Gb | 40 Gb |
| 100 répertoires personnelles | 5 Gb | 500 Gb |
| Total des données à sauvegarder : |  | 690 Gb |

### Données serveurs chaque semaines :
| Nombre d'éléments | Données à sauvegarder par machines | Données totale par section |
| ---- | ---- | ---- |
| 1 Serveur Web | 10 Gb | 10 Gb |
| 1 Serveur AD | 40 Gb | 40 Gb |
| Total des données à sauvegarder : |  | 50 Gb |
# Stratégie backup choisie :

## Différencier les données serveur et utilisateurs.

- Données utilisateurs :
	- Un backup différentiel se fait chaque dimanche des données utilisateurs. (690 GB)
	- Pendant les trois premiers dimanches du mois il y'a trois sauvegardes différentes. (Total des données sauvegardés en trois backup : 2'070 GB)
	- La dernières sauvegarde du mois prend les trois dernières sauvegardes en plus des données modifiés par les utilisateurs durant la dernières semaines et se fait le dimanche. (Total des données sauvegardés pour la dernières backup du mois : 2'760 GB)
	- Les trois dernières sauvegardes sont ensuite effacer après que la dernières sauvegardes du mois à été faites. (Total des données supprimées à la fin du mois : 2'070 GB) 
	- Les données sont gardés durant un an avant d'être transférer le 1er janvier sur des bandes magnétiques. (Total des données transférer sur les bandes à la fin de l'année : 33'120 GB)
- Données serveurs :
	- Un backup se fait le dernier dimanche du mois. (Total des données sauvegardés serveur à la fin du mois : 200 GB)
	- Les données sont gardés durant un an avant d'être transférer le 1er janvier sur des bandes magnétiques. (Total des données transférer sur les bandes à la fin de l'année : 2'400 GB)

Total des données à sauvegarder chaque mois : (Serveurs et utilisateurs)
- 890 GB

Total des données sauvegardées durant l'année : (Serveurs et utilisateurs)
- 35'520 GB
# Table des matières

- [Informations](https://github.com/DylanBerney/BCKP/wiki/Plan-de-backup#informations-)
	- [Données utilisateurs](https://github.com/DylanBerney/BCKP/wiki/Plan-de-backup#donn%C3%A9es-des-utilisateurs-)
	- [Nombre de données sauvegardé chaque semaine](https://github.com/DylanBerney/BCKP/wiki/Plan-de-backup#nombre-de-donn%C3%A9es-sauvegard%C3%A9-chaque-semaine)
		- [Données utilisateurs de départ](https://github.com/DylanBerney/BCKP/wiki/Plan-de-backup#donn%C3%A9es-utilisateurs-de-d%C3%A9part-)
		- [Données serveurs de départ](https://github.com/DylanBerney/BCKP/wiki/Plan-de-backup#donn%C3%A9es-serveurs-de-d%C3%A9part-)
		- [Données utilisateurs incrémentiel à sauvegarder chaque semaines](https://github.com/DylanBerney/BCKP/wiki/Plan-de-backup#donn%C3%A9es-utilisateurs-incr%C3%A9mentiel-%C3%A0-sauvegarder-chaque-semaines-)
		- [Données serveurs incrémentiel à sauvegarder chaque semaines](https://github.com/DylanBerney/BCKP/wiki/Plan-de-backup#donn%C3%A9es-serveurs-incr%C3%A9mentiel-%C3%A0-sauvegarder-chaque-semaines-)
- [Stratégie backup choisie](https://github.com/DylanBerney/BCKP/wiki/Plan-de-backup#strat%C3%A9gie-backup-choisie-)
	- [Différencier les données serveur et utilisateurs.](https://github.com/DylanBerney/BCKP/wiki/Plan-de-backup#diff%C3%A9rencier-les-donn%C3%A9es-serveur-et-utilisateurs)
	- [Feuille de calcul](https://github.com/DylanBerney/BCKP/wiki/Plan-de-backup#feuille-de-calcul)
	- [Solutions de backup possible](https://github.com/DylanBerney/BCKP/wiki/Plan-de-backup#solutions-de-backup-possible-)
		- [Documentation](https://github.com/DylanBerney/BCKP/wiki/Plan-de-backup#documentation-)
		- [Tableau des logiciels](https://github.com/DylanBerney/BCKP/wiki/Plan-de-backup#tableau-des-logiciels-)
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
## Nombre de données sauvegardé chaque semaines

![Backup_Schema](assets/Schema_backup.jpg)

### Données utilisateurs de départ :
| Nombre d'éléments | Données à sauvegarder par machines | Données totale par section |
| ---- | ---- | ---- |
| 30 PC portables pour les employés | 5 Gb | 150 GB |
| 4 Espaces commun | 10 Gb | 40 Gb |
| 100 répertoires personnelles | 5 Gb | 500 Gb |
| Total des données à sauvegarder : |  | 690 Gb |

### Données serveurs de départ :
| Nombre d'éléments | Données à sauvegarder par machines | Données totale par section |
| ---- | ---- | ---- |
| 1 Serveur Web | 10 Gb | 10 Gb |
| 1 Serveur AD | 40 Gb | 40 Gb |
| Total des données à sauvegarder : |  | 50 Gb |
### Données utilisateurs incrémentiel à sauvegarder chaque semaines :
| Nombre d'éléments | Données à sauvegarder par machines | Données totale par section |
| ---- | ---- | ---- |
| 30 PC portables pour les employés | 100 Mo | 3 GB |
| 4 Espaces commun | 500 Mo | 2 Gb |
| 100 répertoires personnelles | 150 Mo | 15 Gb |
| Total des données à sauvegarder : |  | 20 Gb |
### Données serveurs incrémentiel à sauvegarder chaque semaines :
| Nombre d'éléments | Données à sauvegarder par machines | Données totale par section |
| ---- | ---- | ---- |
| 1 Serveur Web | 250 Mo | 1 Gb |
| 1 Serveur AD | 500 Mo | 2 Gb |
| Total des données à sauvegarder : |  | 3 Gb |

# Stratégie backup choisie :

## Différencier les données serveur et utilisateurs.

- Données utilisateurs :
	- Un backup différentiel se fait chaque dimanche des données utilisateurs. (20 Gb)
	- Pendant les trois premiers dimanches du mois il y'a trois sauvegardes différentes. (Total des données sauvegardés en trois backup : 60 Gb)
	- La dernières sauvegarde du mois prend les trois dernières sauvegardes en plus des données modifiés par les utilisateurs durant la dernières semaines et se fait le dimanche. (Total des données sauvegardés pour la dernières backup du mois : 80 Gb)
	- Les trois dernières sauvegardes sont ensuite effacer après que la dernières sauvegardes du mois à été faites. (Total des données supprimées à la fin du mois : 60 Gb) 
	- Les données sont gardés durant un an avant d'être transférer le 1er janvier sur des bandes magnétiques. (Total des données transférer sur les bandes à la fin de l'année : 960 Gb)
- Données serveurs :
	- Un backup se fait le dernier dimanche du mois. (Total des données sauvegardés serveur à la fin du mois : 12 Gb)
	- Les données sont gardés durant un an avant d'être transférer le 1er janvier sur des bandes magnétiques. (Total des données transférer sur les bandes à la fin de l'année : 144 Gb)

Total des données modifiées à sauvegarder chaque mois : (Serveurs et utilisateurs)
- 92 Gb

Total des données à sauvegarder avec les données non modifiées et modifiées pour le premier mois : (Serveurs et utilisateurs)
- 740 Gb + 92 Gb = 832 Gb

Total des données à sauvegarder avec les données non modifiées et modifiées pour les mois suivant : (Serveurs et utilisateurs)
- 832 Gb + 112 Gb =944 Gb --> 944 + 112 = 1'056 Gb --> etc ...

Total des données modifiées sauvegardées durant l'année : (Serveurs et utilisateurs)
- 1'344 Gb

## Feuille de calcul

[Feuille de calcul excel](https://github.com/DylanBerney/BCKP/blob/main/Calcul%20Backup.xlsx)

# Solutions de backup possible :

## Documentation :
Veeam Backup : https://www.veeam.com/virtual-machine-backup-solution-free.html
Amanda : https://doc.ubuntu-fr.org/amanda#:~:text=Amanda%20est%20un%20logiciel%20permettant,%2Fesclaves%20(%20DAT%20%E2%80%A6).

## Tableau des logiciels :
| Logiciels | Licences |
| ---- | ---- |
| Veeam Backup | Community edition |
| Amanda | Open source |


# Table des matières

- [Informations](https://github.com/DylanBerney/BCKP/wiki/Plan-de-backup#informations-)
	- [Données utilisateurs](https://github.com/DylanBerney/BCKP/wiki/Plan-de-backup#donn%C3%A9es-des-utilisateurs-)
	- [Nombre de données sauvegardé chaque semaine](https://github.com/DylanBerney/BCKP/wiki/Plan-de-backup#nombre-de-donn%C3%A9es-sauvegard%C3%A9-chaque-semaine)
- [Stratégie de Backup classique](https://github.com/DylanBerney/BCKP/wiki/Plan-de-backup#strat%C3%A9gie-backup-classique-)
# Informations :

## Données des utilisateurs :

- 30 postes nomades (PC Portable) avec des données dessus (5 Go par postes);
- 1 serveur Web 10Go (debian)  
- 1 serveur AD 40Go (windows serveur)
- 1 serveur de fichier qui contient :
    -  des communs pour les 4 secteurs de l'entreprise (10 go par secteurs) :
        - Direction
        - RH
        - Production
        - Recherche
    -  des répertoires personnelles pour les 100 employés (5go par employés)
## Nombre de données sauvegardé chaque semaine

| Nombre d'éléments | Données à sauvegarder par machines | Données totale par section |
| ---- | ---- | ---- |
| 30 PC portables pour les employés | 5 Gb | 150 GB |
| 1 Serveur Web | 10 Gb | 10 Gb |
| 1 Serveur AD | 40 Gb | 40 Gb |
| 4 Espaces commun | 10 Gb | 40 Gb |
| 100 répertoires personnelles | 5 Gb | 500 Gb |
|  |  |  |
| Total des données à regarder : |  | 740 Gb |
# Stratégie backup classique :

![BackupStrategy](assets/BackupStrategy.png)
Sources : https://www.backupcalculator.com/
Se basant sur :
- 30 PC
- 5GB de données à backup chaque semaine par pc.

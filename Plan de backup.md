# Table des matières

- [Informations](https://github.com/DylanBerney/BCKP/wiki/Plan-de-backup#informations-)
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

# Stratégie backup classique :

![BackupStrategy](assets/BackupStrategy.png)
Sources : https://www.backupcalculator.com/
Sebasant sur :
- 30 PC
- 5GB de données à backup chaque semaine par pc.

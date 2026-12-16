# Compte rendu - **mission 5** : Etude et mise en oeuvre d'un système linux



## **Table des matières** : 

-[Contexte de la mission](#contexte-) \
-[Préparation de l'environnement](#préparation-de-lenvironnement-) \
-[Gestion des utilisateurs et de l'environnement](#gestion-des-utilisateurs-et-de-lenvironnement-) \
-[Manipulation des commandes Linux](#manipulation-des-commandes-linux-) \
-[Extrait Scripts Bash](#extrait-scripts-bash-)

## **Contexte de la mission** : 

L'aéroport de Valmont souhaite modifier son environnement informatique pour le rendre plus performant \ Ici, nous mettrons en place un serveur Linux sécurisé dédié aux services internes de l'aéroport.

## **Préparation de l'environnement** : 

![Image prep de l'environnement](img/image.png)

## **Gestion des utilisateurs et de l'environnement** : 

1. Création Groupe Valmont et Groupe Staff
2. Création des 3 utilisateurs
3. Ajouts des utilisateurs aux groupes
4. Création des dossiers pour les groupes

## **Manipulation des commandes Linux** :

|Commande|Utilité||
|:---|:---:|---:|
|ps aux > processus.txt|Lister les process en cours et les enregistrer dans un fichier|
|find /root -type f -mmin -1440|Trouver fichiers modifiés des dernières 24H|
|wc -l /chemin/du/fichier|Compter nombre de lignes d'un fichier|

## **Extrait Scripts Bash** : 

### Script de backup : 

```bash
#!/usr/bin/env bash
set -euo pipefail

SOURCE_DIR="/srv/valmont"
BACKUP_DIR="/srv/valmont/backups"
TIMESTAMP="$(date +"%Y-%m-%d-%H-%M-%S")"
ARCHIVE_NAME="valmont_backups_${TIMESTAMP}.tar.gz"
ARCHIVE_PATH="${BACKUP_DIR}/${ARCHIVE_NAME}"
RETENTION_DAYS=7

tar -czf "$ARCHIVE_PATH" --exclude="backups" --exclude="./backups" -C /srv valmont

find "$BACKUP_DIR" -maxdepth 1 -type f -name "valmont_backups_*.tar.gz" -mtime +"$RETENTION_DAYS" -delete

echo "SAUVEGARDE TERMINÉE : $ARCHIVE_PATH"
```

### Script de monitoring

```bash
#! /usr/bin/env bash
set -euo pipefail

LOG_DIR="/srv/valmont/monitoring"
LOG_FILE="${LOG_DIR}/monitor.txt"
TIMESTAMP="$(date +"%y-%m-%d %H:%M:%S")"

{
        echo "=== MESURE du $TIMESTAMP ==="
        echo "--- Espace Disque ---"
        df -h
        echo "--- Charge CPU ---"
        uptime
        echo ""
} >> "$LOG_FILE"
```
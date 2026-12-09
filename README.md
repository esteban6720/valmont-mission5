# Compte rendu - **mission 5** : Etude et mise en oeuvre d'un système linux



## **Table des matières** : 

-[Contexte de la mission](#contexte-)
-[Préparation de l'environnement](##)
-[Gestion des utilisateurs et de l'environnement](##)
-[Manipulation des commandes Linux](##)
-[Scripts Bash](##)

## **Contexte** : 

L'aéroport de Valmont souhaite modifier son environnement informatique pour le rendre plus performant, Ici, nous mettrons en place un serveur Linux sécurisé dédié aux services internes de l'aéroport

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
|ps aux > processus.txt|Lister les process en cours et enregistrer dans un fichier|
|find /root -type f -mmin -1440|Trouver fichier modifier des 24H|
|wc -l /chemin/du/fichier|Compter nombre de lignes fichier|

## **Scripts Bash** : 
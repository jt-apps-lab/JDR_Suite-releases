# JDR Suite — versions publiées

Ce dépôt ne contient pas de code : il sert uniquement à distribuer les versions
de **JDR Suite** pour Windows (fiche joueur, interface MJ, serveur relais).

## Télécharger

Ouvrir la page [Releases](https://github.com/jt-apps-lab/JDR_Suite-releases/releases),
prendre la dernière version et télécharger le fichier `JDR_Suite-x.y.z.zip`.

## Installer

1. Décompresser le zip dans un dossier où vous avez les droits d'écriture
   (par exemple `Documents\JDR_Suite`), pas dans `Program Files`.
2. Lancer `Launcher.exe`.

Garder le dossier entier : les `.exe` ont besoin du dossier `_internal` qui les
accompagne.

## Vérifier un téléchargement

Chaque version est accompagnée d'un fichier `.sha256`. Dans PowerShell :

```powershell
Get-FileHash .\JDR_Suite-x.y.z.zip -Algorithm SHA256
```

L'empreinte affichée doit être identique à celle du fichier `.sha256`.

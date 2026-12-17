# Installation

## Ce qu'il te faut
- **Minecraft Java Edition 26.2 ou 26.3**
- **Java 25** (fourni avec le lanceur officiel de Minecraft)
- Un chargeur de mods, au choix :

| Chargeur | Version à installer | À ajouter dans le dossier `mods` |
|---|---|---|
| **Fabric** | Fabric Loader 0.19.5 ou plus | **Fabric API** (0.165.0+26.3 pour la 26.3, 0.161.0+26.2 pour la 26.2) |
| **NeoForge** | 26.3.0.101 (26.3) ou 26.2.0.93 (26.2) | rien d'autre |
| **Forge** | 26.3-66.1.11 (26.3) ou 26.2-65.1.3 (26.2) | rien d'autre |

## Étapes
1. Installe le chargeur de mods de ton choix et lance Minecraft une fois avec lui.
2. Ouvre le dossier du jeu : `Win + R`, tape `%appdata%\.minecraft`, puis ouvre le dossier **mods** (crée-le s'il n'existe pas).
3. Copie dedans le fichier `.jar` de **Survival Core** qui correspond à ta version et à ton chargeur.
4. Pour Fabric, copie aussi **Fabric API** dans ce même dossier.
5. Lance Minecraft avec le bon profil. Dans le menu **Mods**, tu dois voir « Survival Core » avec son icône.

![Survival Core dans la liste des mods](images/liste-des-mods.png)

> **Important :** n'installe qu'**un seul** fichier Survival Core à la fois, celui de ton chargeur et de ta version de Minecraft.

## Premier lancement
Le mod crée un fichier de réglages : `config\survivalcore.properties`. Tu peux aussi tout régler en jeu, avec le bouton **Survival Core** du menu Échap (voir [Configuration](Configuration)).

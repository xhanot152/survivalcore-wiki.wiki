# Configuration

## Dans le jeu : le bouton « Survival Core »
Appuie sur **Échap** : un bouton **Survival Core** apparaît **en haut à gauche** du menu pause.

![Le bouton dans le menu Échap](images/menu-echap-bouton.png)

Il ouvre l'écran de réglages :

![L'écran de réglages](images/ecran-reglages.png)

- **Langue du mod** : *Auto* (langue du jeu / du système), *Français* ou *English*. Elle change les messages **et** les noms des objets.
- **Six interrupteurs** : Soif, Température, Fatigue, Hygiène, Maladies, Nutrition. Un système coupé disparaît du jeu **et** de l'écran (sa barre est cachée).
- **Terminé** pour revenir au jeu. Tout est enregistré automatiquement.

> En **multijoueur**, ce sont les réglages du **serveur** qui comptent.

## Dans le fichier
Le fichier `config\survivalcore.properties` contient les mêmes réglages, plus quelques autres :

| Clé | Rôle | Valeur par défaut |
|---|---|---|
| `language` | `auto`, `fr` ou `en` | `auto` |
| `thirst.enabled` | Activer la soif | `true` |
| `temperature.enabled` | Activer la température | `true` |
| `fatigue.enabled` | Activer la fatigue | `true` |
| `hygiene.enabled` | Activer l'hygiène | `true` |
| `diseases.enabled` | Activer les maladies | `true` |
| `nutrition.enabled` | Activer la nutrition | `true` |
| `thirst.speed` | Vitesse de la soif | `1.0` |
| `fatigue.speed` | Vitesse de la fatigue | `1.0` |
| `hygiene.speed` | Vitesse de la saleté | `1.0` |
| `nutrition.speed` | Vitesse de baisse de la nutrition | `1.0` |
| `diseases.chance` | Risque de maladie (0 = jamais) | `1.0` |

Pour les vitesses : **1.0** = normal, **0.5** = deux fois plus lent, **2.0** = deux fois plus rapide (de 0 à 10). Pour appliquer une modification du fichier, **redémarre le jeu**.

### Exemples
- **Mode détente** : `thirst.speed=0.5`, `fatigue.speed=0.5`, `diseases.chance=0.3`.
- **Mode hardcore** : `thirst.speed=2.0`, `hygiene.speed=2.0`, `diseases.chance=2.0`.
- **Sans maladies** : `diseases.enabled=false`.

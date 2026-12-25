# La Karmine Corp gagne-t-elle plus que prévu ?

Analyse de la saison 2026 de LEC (League of Legends). À partir de l'écart d'or à 15 minutes, un modèle estime combien de parties chaque équipe aurait dû gagner. On compare ensuite cette estimation à ses résultats réels.

**[Voir l'analyse complète](notebooks/pred_KC_results.ipynb)**

Un second notebook cherche à [prédire le vainqueur avant le début de la partie](#prédire-le-vainqueur-avant-la-partie), sur toutes les ligues.

## Résultats

### L'or à 15 minutes suffit-il à prédire le vainqueur ?

En grande partie. L'équipe en avance gagne 68 % des parties, et l'or seul permet de prédire le vainqueur environ 7 fois sur 10. Ajouter l'XP, les CS et les kills n'améliore pas la prédiction.

### La KC gagne-t-elle plus que prévu ?

Oui. Elle gagne 66 % de ses parties, contre 53 % attendus. Cet écart de 13 points (± 8) est le plus grand de la ligue. G2 suit avec 9 points (± 9), mais les marges d'erreur ne permettent pas de départager les deux équipes.

### Est-elle moins forte en playoffs ?

On ne peut pas l'affirmer. Son écart passe de +20 points en saison régulière à +6 en playoffs, mais les marges d'erreur se recouvrent.

### G2 est-il sa bête noire ?

En playoffs 2026, oui : la KC a perdu ses 5 séries contre G2 et gagné 8 de ses 9 séries contre les autres équipes.

| Playoffs | Séries gagnées | Parties gagnées | Attendu | Écart d'or moyen à 15 min |
|---|---|---|---|---|
| Contre G2 | 0 sur 5 | 30 % | 33 % | -1 732 |
| Contre les autres | 8 sur 9 | 73 % | 62 % | +1 560 |

Le problème apparaît dès le début de partie : la KC a déjà du retard à 15 minutes, puis gagne à peu près ce que ce retard laisse prévoir.

### Quels postes ont le plus de retard contre G2 ?

La mid et la jungle, même si les cinq postes sont en retard.

| Poste | Contre G2 | Contre les autres |
|---|---|---|
| Mid | -550 | +298 |
| Jungle | -460 | +398 |
| ADC | -342 | +288 |
| Support | -276 | +83 |
| Top | -103 | +492 |

*Écart d'or moyen avec le vis-à-vis à 15 minutes, en playoffs.*

### Limites

Les résultats contre G2 en playoffs reposent sur 20 parties seulement : ils décrivent la saison 2026, mais ne suffisent pas à prédire les prochains matchs. Le modèle ne tient pas compte du niveau des équipes, des champions ni des objectifs. Les autres limites sont détaillées à la fin du notebook.

## Prédire le vainqueur avant la partie

**[Voir le notebook](notebooks/02_pred_winner.ipynb)**

Le modèle n'utilise que les matchs précédents : un score Elo, qui mesure le niveau de chaque équipe et de sa région, et les statistiques moyennes des 10 dernières parties. Il est testé sur les 1 907 parties les plus récentes, qu'il n'a pas vues pendant l'entraînement.

| Modèle | Bonnes prédictions | Log-loss (plus bas = mieux) |
|---|---|---|
| Toujours le côté bleu | 53 % | 0,692 |
| Forme récente seule | 59 % | 0,662 |
| Elo seul | 65 % | 0,625 |
| Elo + statistiques (LASSO) | **66 %** | **0,617** |

L'Elo fait l'essentiel du travail : les statistiques récentes n'apportent qu'un petit gain.

**Limites**

- **En LEC, rien ne montre encore que le modèle fonctionne :** il a 55 % de bonnes prédictions, sur 67 parties de test seulement.
- La région de chaque équipe est déterminée sur toute l'année 2026, donc en partie avec des matchs postérieurs à ceux prédits.
- Le modèle ne voit ni les changements de joueurs, ni la draft.

## Relancer l'analyse

Le projet a été testé avec Python 3.12.

1. Installer les bibliothèques :

   ```
   pip install -r requirements.txt
   ```

2. Ouvrir l'un des deux notebooks du dossier `notebooks/` dans VS Code ou Jupyter, puis exécuter toutes les cellules.

Au premier lancement, le notebook télécharge les données 2026 (environ 80 Mo) depuis le [Google Drive d'Oracle's Elixir](https://drive.google.com/drive/folders/1gLSw0RLjBbtaNy0dgnGQDAZOHIgCe-HH).

Google Drive bloque parfois le téléchargement quand le fichier est trop demandé. Dans ce cas, réessayer plus tard ou le télécharger à la main et le placer dans `data/`, sans changer son nom.

Le fichier peut être mis à jour : une version plus récente peut donner des chiffres légèrement différents.

## Source

Données : [Oracle's Elixir](https://oracleselixir.com/).

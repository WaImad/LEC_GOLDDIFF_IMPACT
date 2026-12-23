# La Karmine Corp gagne-t-elle plus que prévu ?

Analyse de la saison 2026 de LEC (League of Legends). À partir de l'écart d'or à 15 minutes, un modèle estime combien de parties chaque équipe aurait dû gagner. On compare ensuite cette estimation à ses résultats réels.

**[Voir l'analyse complète](notebooks/pred_KC_results.ipynb)**

## Résultats

- L'équipe en avance en or à 15 minutes gagne 68 % des parties.
- L'or seul prédit le vainqueur environ 7 fois sur 10. Ajouter l'XP, les CS et les kills n'améliore pas la prédiction.
- La Karmine Corp gagne 66 % de ses parties, contre 53 % attendus. Cet écart de 13 points (± 8) est le plus grand de la ligue, devant G2 (9 points, ± 9), mais les marges d'erreur ne permettent pas de départager les deux équipes.

Le modèle ne tient pas compte du niveau des équipes, des champions ni des objectifs. Les autres limites sont détaillées à la fin du notebook.

## Relancer l'analyse

Le projet a été testé avec Python 3.12.

1. Installer les bibliothèques :

   ```
   pip install -r requirements.txt
   ```

2. Ouvrir `notebooks/pred_KC_results.ipynb` dans VS Code ou Jupyter, puis exécuter toutes les cellules.

Au premier lancement, le notebook télécharge les données 2026 (environ 80 Mo) depuis le [Google Drive d'Oracle's Elixir](https://drive.google.com/drive/folders/1gLSw0RLjBbtaNy0dgnGQDAZOHIgCe-HH).

Google Drive bloque parfois le téléchargement quand le fichier est trop demandé. Dans ce cas, réessayer plus tard ou le télécharger à la main et le placer dans `data/`, sans changer son nom.

Le fichier peut être mis à jour : une version plus récente peut donner des chiffres légèrement différents.

## Source

Données : [Oracle's Elixir](https://oracleselixir.com/).

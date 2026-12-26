[English](README.md) · **Français** · [Nederlands](GUIDE.nl.md) · [Tiếng Việt](GUIDE.vi.md)

# Machine Learning with Python

**Kim Phuc Tran** · MADIS · Université de Lille · ENSAIT · GEMTEX

**[Notes de cours · PDF · 167 p.](lecture-notes.pdf)**  ·  [Diapositives · 298](slides.pdf)  ·  [Ouvrir dans Colab](https://colab.research.google.com/github/kimphuctran/machine-learning-with-python/blob/master/notebooks/inspection.ipynb)

## Quels rouleaux faut-il contrôler ?

Un modèle estime à 18 % le risque de défaut sur un rouleau. Faut-il le contrôler ? Comparez d’abord le coût d’un défaut manqué à celui d’un contrôle inutile.

[Quels rouleaux faut-il contrôler ?](notebooks/inspection.ipynb)  ·  [Ouvrir dans Colab](https://colab.research.google.com/github/kimphuctran/machine-learning-with-python/blob/master/notebooks/inspection.ipynb)

## Parcours de lecture

| Pages du PDF | Questions à explorer |
| --- | --- |
| 14–28 | Comment éviter les fuites de données pendant la sélection du modèle ? |
| 30–47 | Quelle référence choisir et quand déclencher une alerte dans une série temporelle ? |
| 49–71 | Comment les réseaux de neurones et les modèles de langue représentent-ils les données ? |
| 73–98 | Une probabilité estimée suffit-elle pour agir ? Qui peut intervenir ? |
| 100–167 | Vérifiez les démonstrations, comparez les métriques et justifiez une décision. |

## Travaux pratiques

Calculez le seuil de coût et comparez six règles de contrôle sur des lots simulés. Fixez la règle avant de consulter les lots de test.

[Travaux pratiques de doctorat](notebooks/doctoral-lab.ipynb)  ·  [Ouvrir dans Colab](https://colab.research.google.com/github/kimphuctran/machine-learning-with-python/blob/master/notebooks/doctoral-lab.ipynb)

Le notebook principal contient 129 vérifications numériques obligatoires. L’exemple facultatif de réseau convolutif nécessite TensorFlow.

## Exécution locale

Dans le dossier du dépôt, activez un nouvel environnement Python 3.12. Exécutez les cellules dans l’ordre. Les PDF et les notebooks sont en anglais.

```bash
python -m pip install -r requirements.txt
python -m jupyterlab
```

[Site universitaire](https://sites.google.com/view/kim-phuc-tran)  ·  [Python for Research](https://github.com/kimphuctran/python-for-research)

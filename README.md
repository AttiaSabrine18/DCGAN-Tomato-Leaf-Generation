# DCGAN – Génération d'images de feuilles de tomates

## Présentation du projet
Ce projet consiste à générer des images synthétiques de feuilles de tomates atteintes par la maladie Early Blight à l'aide des réseaux antagonistes génératifs (GANs), et plus précisément d'une architecture DCGAN.

## Objectif
Explorer l'utilisation du Deep Learning et des GANs pour la génération d'images synthétiques dans le domaine de la vision par ordinateur appliquée à l'agriculture.

## Technologies utilisées
- Python
- PyTorch
- Deep Learning
- GANs / DCGAN
- NumPy
- Matplotlib
- Jupyter Notebook

## Dataset
PlantVillage Dataset.

## Architecture
- Generator : génère des images synthétiques.
- Discriminator : distingue les images réelles des images générées.

## Entraînement
- Images RGB de taille 64 × 64.
- Optimiseur : Adam.
- Fonction de perte : BCEWithLogitsLoss.
- Nombre d'époques : 30.

## Résultats
Les images générées sont présentées dans le notebook et dans le dossier `results`.

## Auteur
Sabrine Attia

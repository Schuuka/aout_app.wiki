### Phase 1 : Analyse et Planification

Déterminer les fonctionnalités principales (surveillance de répertoires, gestion des fichiers, enregistrement des métadonnées).
Définir les cas d'utilisation.
Documenter les besoins en infrastructure (environnement de développement, répertoire cible).
Créer un diagramme UML

### Phase 2 : Développement des fonctionnalités principales
Développement de la fonctionnalité de surveillance de fichiers

Implémenter la classe Monitor pour surveiller les modifications, créations, et suppressions de fichiers.
Implémenter la fonction get_metadata pour extraire les métadonnées des fichiers.
Implémenter la fonction scan_dir pour parcourir le répertoire cible et récupérer les métadonnées de tous les fichiers.
Implémenter la fonction log_event pour enregistrer les événements dans un fichier de log.
Implémenter la fonction write_csv pour écrire les métadonnées dans un fichier CSV.
Vérifier que les données sont correctement formatées et enregistrées.
### Phase 3 : Développement de l'interface en ligne de commande
Développer une interface en ligne de commande pour interagir avec le système de fichiers.
Ajouter les commandes de création et de suppression de fichiers.

Implémenter la classe FileWriter pour permettre la création de fichiers avec du contenu.
Tester la création de fichiers et l'ajout de contenu.
### Phase 4 : Tests et Validation
Tests unitaires

Vérifier l'intégration entre les différentes classes (Monitor, Shell, etc.).
Livraison finale.

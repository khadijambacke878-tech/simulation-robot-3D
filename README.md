🤖 Simulation d’un robot mobile en 3D

Présentation du projet

Ce projet consiste à développer une application en Python permettant de simuler le déplacement d’un robot mobile dans un environnement tridimensionnel (3D) comportant plusieurs obstacles.

L’application dispose d’une interface graphique permettant de contrôler le robot, de définir sa destination, de visualiser ses déplacements et de suivre son parcours.

Réalisé par : Khady Mbacké
Formation : L2 Informatique et Télécommunications
Langage de programmation : Python
Interface graphique : Tkinter

🎯 Objectifs du projet

* Créer et configurer un robot et définir sa position initiale (X, Y, Z).
* Définir une destination dans un espace 3D.
* Commander les déplacements manuellement ou automatiquement.
* Détecter les obstacles présents sur son parcours et les éviter.
* Afficher les coordonnées du robot en temps réel.
* Enregistrer l’historique des déplacements et calculer la distance parcourue.

⚙️ Fonctionnalités

1. Contrôle du déplacement

* Initialisation du robot.
* Définition de la destination.
* Déplacement manuel.
* Déplacement automatique.

2. Sécurité

* Détection des obstacles.
* Évitement des obstacles.
* Arrêt d’urgence.

3. Suivi du parcours

* Affichage des coordonnées du robot.
* Historique des positions successives.
* Calcul de la distance parcourue.

4. Simulation et reprise

* Visualisation des déplacements dans un environnement 3D.
* Réinitialisation de la simulation.

🧠 Modes de déplacement automatique

L’interface propose deux modes de déplacement automatique :

* Évitement simple : mode de déplacement avec évitement des obstacles.
* Algorithme A :* option de recherche de chemin permettant au robot de rejoindre sa destination.

🏗️ Architecture du projet

Le projet est organisé autour de cinq modules principaux :

Module	Rôle
Robot	Gère la position, l’état et les déplacements du robot.
Obstacle	Modélise les zones dangereuses à éviter.
Environnement	Gère l’espace 3D dans lequel évoluent le robot et les obstacles.
ControleurRobot	Définit la destination et calcule la trajectoire à suivre.
Historique	Enregistre les positions successives et calcule la distance parcourue.

Le module ControleurRobot joue un rôle central : il pilote le robot et assure la coordination entre les différents modules.

🖥️ Aperçu de l’application

L’interface permet notamment de définir la position initiale, de choisir une destination, d’ajouter des obstacles et de visualiser le déplacement du robot.

🚀 Perspectives d’amélioration

Plusieurs évolutions sont envisagées :

* Améliorer la visualisation 3D de la trajectoire et des collisions.
* Ajouter de nouveaux capteurs simulés.
* Tester des situations plus variées.
* Envisager une connexion à une version physique du robot.
* Multiplier les tests et conserver une architecture modulaire.

📌 Conclusion

Ce projet m’a permis de travailler sur la programmation Python, la conception d’une interface graphique, la modélisation d’un environnement 3D et la logique de déplacement d’un robot mobile.

Il constitue une première approche de la simulation robotique et de la résolution de problèmes liés à la navigation autonome.

⸻

Projet académique individuel — Khady Mbacké

# Laboratoire 2
## 1. Introduction
Dans le cadre du cours *LOG680: Introduction à l'approche DevOps*, notre équipe a développé un pipeline d'intégration continue (CI) pour l'application Oxygen CS. Ce laboratoire a pour objectif d'automatiser le processus de développement, tester et déployer le logiciel, et intégrer la conteneurisation avec **Docker**.

Dans ce rapport, nous allons détailler notre structure de projet et la manière dont nous avons configuré notre pipeline CI. Nous allons aussi abordé les métriques d'évaluation que nous avons choisis.

## 2. Répartition du travail
Tout comme au laboratoire 1, nous avons utilisé le tableau **Kanban** sur **GitHub** pour gérer nos tâches. Chaque membre de l'équipe sélectionne ainsi les tâches qui lui sont adaptées et pour lesquelles il pense avoir le plus d'expertise. Les tâches à faire sont définies et listées sous forme de _issues_ dans le tableau Kanban.

Nous suivons la méthode Agile en discutant et répartissant les tâches à chaque rencontre de TP. Ensuite, nous les créons ou modifions dans le tableau. À chaque fois qu'une tâche passe l'étape "En cours", les autres membres de l'équipe effectuent une revue par les pairs. Ensuite, la tâche est déclarée "Terminée".

## 3. Mise en place du pipeline d'intégration continue (CI)
Le pipeline assure une validation continue des modifications du code source. Cela garantit la stabilité de l'application. Nous avons choisi **GitHub Actions** comme outil pour notre pipeline CI, qui était facile à configurer puisque notre repo est déjà hosté sur GitHub. Le fichier `.github/workflows/github-actions.yml` est là où repose notre configuration de pipeline CI. Voici les étapes de notre workflow:

### 3.1 Déclenchement du pipeline: Le pipeline se déclenche à chaque "push" sur la branche "main". En effet, chaque modification apportée doit être immédiatement testée.

```
on: 
  push:
    branches:
      - main
```

### 3.2 Installation des dépendances
Cette étape installe toutes les dépendances nécessaires pour exécuter l'application grâce à **pipenv**, un gestionnaire de package.

```
- name: Install Pipenv and dependencies
  run: |
    pip install pipenv
    pipenv install --dev

```

### 3.3 Exécution des tests d'intégration
Nous devons faire des tests d'intégration pour s'assurer que tous les modules fonctionnent correctement ensemble. Nous utilison **pytest**, un framework de tests pour python.

```
- name: Run tests integration
  run: pipenv run python -m pytest test/test_integration.py
```

### 3.4 Linting et formatage du code
Le linting est fait pour uniformiser notre code (notamment, entre développeurs).

```
- name: Lint and format code
  run: |
    pipenv run pylint src
    pipenv run black src test
```

### 3.5 Construction de l'image Docker
Nous devons utiliser **Docker** pour conteneuriser notre application afin qu'elle soit prête à être déployée. Le `Dockerifle` contient les instructions pour créer l'image. Voici le `Dockerfile` que nous utilisons:
```
FROM python:3.8-slim
WORKDIR /app
COPY Pipfile Pipfile.lock /app/
RUN pip install pipenv
RUN pipenv install --deploy --ignore-pipfile
CMD ["pipenv", "run", "start"]
```

### 3.6 Déploiement de l'image Docker sur DockerHub
Une fois que l'image Docker a été construite avec succès, elle est push vers **DockerHub**.

```
- name: Push Docker image to DockerHub
  run: |
    echo ${{ secrets.DOCKERHUB_TOKEN }} | docker login -u ${{ secrets.DOCKERHUB_USERNAME }} --password-stdin
    docker push ${{ secrets.DOCKERHUB_USERNAME }}/oxygencs_container:latest
```

Cela fait le tour de la configuration de notre pipeline CI.

## 4. Choix des métriques d'intégration continue
Des métriques pertinentes doivent être choisies afin de pouvoir vérifier la qualité, performance et stabilité du processus de déploiement. Notre code de métriques se situe dans `app.py`, et sont faites par des requêtes SQL. Nous avons choisi les 4 métriques suivantes pour suivre et améliorer notre pipeline CI:

### 4.1 Temps d'exécution d'un build
Cette métrique est créée automatiquement dès que le build finit.
```
build_runtime=${{ steps.collect_build_metrics.outputs.build_runtime }}
curl -X POST http://localhost:5000/insert_build_metric -H "Content-Type: application/json" -d '{"build_number": "${{ github.run_number }}", "runtime_seconds": "'"$build_runtime"'", "status": "success"}'
```

Nous l'avons choisie pour évaluer l'efficacité du pipeline afin de détecter des goulots d'étranglement.
### 4.2 Temps moyen des builds dans une période
Le calcul du temps moyen est fait par une requête SQL qui récupère et calcule le temps moyen de tous les builds.
```
SELECT AVG(runtime_seconds)
FROM build_metrics
WHERE status = 'success' AND timestamp BETWEEN %s AND %s
```

Nous l'avons choisie pour mieux comprendre les tendances et performance suite à des changements.

### 4.3 Quantité de builds réussis/échoués
Ces données sont également stockées dans la BD. Grâce à l'API, nous récupérons le nombre de builds par leur statut.
```
SELECT status, COUNT(*)
FROM build_metrics
GROUP BY status
```

Nous l'avons choisie pour mesurer la stabilité du code à travers chaque itération.

### 4.4 Quantité de tests réussis/échoués
Cette métrique utilise la même méthode que celle des builds au point 4.3. Elle a été choisie pour mieux connaître la fiabilité des changements à travers chaque itération.

## 5. Conclusion
Notre équipe a réussi à configurer et mettre en place une pipeline d'intégration continue (CI) pour l'application Oxygen CS. Le pipeline inclue des tests automatisés, du linting et formatage, et de la conteneurisation sur Docker. Il est exécuté à chaque changement apporté au code source afin de le valider et de le préparer pour un déploiement stable.

Les métriques d'intégration continue que nous avons choisies permettent de surveiller de près la qualité et la performance du développement. Par exemple, nous pourrions l'utiliser pour identifier des goulots d'étranglement dans le but de savoir où mettre nos efforts.

Pour les étapes futures, nous pourrons améliorer davantage notre pipeline en utilisant des outils de gestion d'infrastructure comme **Ansible** ou **Terraform**. Cela nous permettrait d'assurer une plus grande cohérence des environnements de déploiement. Une autre piste à explorer serait les *Canary Releases* via **Kubernetes**. Ils aideraient à réduire les risques de nouvelles versions en déploiement à des sous-ensembles d'utilisateurs, si cela semble pertinent à la compagnie.
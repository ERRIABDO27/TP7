# Compte rendu · TP7 : intégration continue, surveillance et déploiement

**Groupe :** …  ·  **Membres :** erriabdo7 (GitHub : [@erriabdo7](https://github.com/erriabdo7), erriabdo7@gmail.com)  ·  **Date :** 03/12/2026

> Remplissez chaque partie dans ce fichier, puis rendez-le avec la pull request du TP7.
> Collez les sorties du terminal entre les lignes ``` (trois accents graves).
> Les passages marqués ⟨à remplir⟩ dépendent de vos propres exécutions : copiez-y vos sorties réelles.

---

## 1. Mise en place (dans `TP/TP7`)

Où se trouve votre fichier `ci.yml` dans le dépôt (chemin complet depuis la racine) ?

`.github/workflows/ci.yml`, à la racine du dépôt (et non dans `TP/TP7/.github`), car GitHub ne lit les workflows qu'à cet endroit. Le projet, lui, est dans `TP/TP7`, d'où `working-directory: TP/TP7`.

Dernière ligne de `python -m pytest` après la mise en place :

```
⟨à remplir — attendu : 8 failed, 42 passed⟩
```

## 2. Sprint 1 : le fichier ci.yml

Votre fichier `ci.yml` (les deux jobs) :

```yaml
name: ci

on:
  push:
    branches: [main]
    tags: ["v*"]
  pull_request:

defaults:
  run:
    working-directory: TP/TP7

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-python@v6
        with:
          python-version: "3.11"
          cache: pip
          cache-dependency-path: TP/TP7/requirements.txt
      - run: pip install -r requirements.txt
      - run: pip install -e .
      - run: ruff check maintai tests ui
      - run: python -m maintai.dataset
      - run: python -m maintai.train
      - run: python -m pytest
      - uses: actions/upload-artifact@v6
        with:
          name: maintai-modele
          path: |
            TP/TP7/models/
            TP/TP7/data/sensors.csv

  image:
    needs: test
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v5
      - run: docker build -t maintai:ci .
      - name: Publier l'image (tags v* seulement)
        if: startsWith(github.ref, 'refs/tags/v')
        run: |
          IMAGE=ghcr.io/${GITHUB_REPOSITORY_OWNER,,}/maintai:${GITHUB_REF_NAME}
          echo "${{ secrets.GITHUB_TOKEN }}" | docker login ghcr.io -u "${{ github.actor }}" --password-stdin
          docker tag maintai:ci "$IMAGE"
          docker push "$IMAGE"
          echo "Image publiée : $IMAGE"
```

Le premier run de la pull request :

| Question | Réponse |
|---|---|
| lien du run (onglet Actions) | ⟨à remplir : https://github.com/erriabdo7/…/actions/runs/…⟩ |
| durée | ⟨à remplir⟩ |
| étape en échec | `Run python -m pytest` (job `test`) |
| étapes et job « skipped » | l'étape `actions/upload-artifact` du job `test`, et tout le job `image` (il dépend de `test` via `needs`) |
| tests en échec (journal de l'étape rouge) | les 5 tests du sprint 2, dans `tests/test_monitoring.py` (journal des requêtes, `/stats`, journal des prédictions, `mean_shift`, détection de dérive) ⟨vérifiez les noms exacts dans le journal⟩ |

**Piège.** Avec `ci.yml` resté dans `TP/TP7/.github/workflows/`, que montre l'onglet Actions ? Pourquoi ?

L'onglet Actions reste vide : aucun run ne démarre. GitHub ne cherche les workflows que dans `.github/workflows/` à la racine du dépôt ; un fichier placé dans un sous-dossier est ignoré.

Pourquoi ne faut-il pas fusionner une pull request rouge ?

Un run rouge signifie qu'au moins une vérification (style, entraînement, tests ou construction de l'image) échoue sur une machine neuve. Fusionner casserait `main`, qui doit toujours passer les tests : tout le groupe partirait d'un code faux, et un tag posé ensuite publierait une image non testée.

## 3. Sprint 2 : surveiller

Trois lignes de `docker compose logs api` :

```
⟨à remplir — forme attendue :
api-1  | ... INFO GET /health 200 2.8 ms
api-1  | ... INFO POST /v1/predict 401 2.8 ms
api-1  | ... INFO POST /v1/predict 200 1.4 ms⟩
```

Réponse de `GET /stats` après vos essais :

```
⟨à remplir — forme : {"requests":…,"errors":0,"mean_latency_ms":…,"by_status":{"200":…}}⟩
```

| Relevés envoyés | Commande | Sortie de `python -m maintai.drift` (variable, écart) | Code de sortie |
|---|---|---|---|
| normaux | `simulate --key ...` | ⟨à remplir — toutes les variables « ok », écarts ≤ 0,10⟩ | 0 |
| puis plus chauds | `simulate --key ... --hotter 15 --seed 2` | ⟨à remplir — `temperature_c` écart … DÉRIVE⟩ | 1 |

Le run de la pull request après le sprint 2 : lien, durée, résultat.

⟨à remplir : lien⟩ · ⟨durée⟩ · vert (50 tests passés, job `image` construit, publication « skipped » car ce n'est pas un tag).

## 4. Sprint 3 : publier et déployer

Le nom complet de l'image publiée (dernière ligne de l'étape « Publier l'image ») :

```
ghcr.io/erriabdo7/maintai:v0.5.0
```

Sur le PC de déploiement (prénom du membre : …), sortie de `docker compose ps` :

```
(collez ici)
```

| Essai, depuis un **autre** PC | Adresse utilisée | Réponse |
|---|---|---|
| `GET /health` | `http://<IP>:8000/health` | ⟨à remplir — attendu : {"status":"ok","model_loaded":true}⟩ |
| l'interface Streamlit | `http://<IP>:8501` | ⟨à remplir⟩ |
| `simulate --url ... --hotter 15` | `http://<IP>:8000` | ⟨à remplir — 50 relevés envoyés⟩ |

Sortie de `docker compose exec api python -m maintai.drift` sur le PC de déploiement :

```
(collez ici)
```

Pourquoi l'écart de `temperature_c` est-il plus grand ici qu'au sprint 2, pour des relevés aussi chauds ?

Au sprint 2, `logs/predictions.jsonl` contenait d'abord 50 relevés normaux puis 50 relevés chauds : la moyenne des 100 relevés reçus ne s'écartait que d'environ la moitié des +15 °C. Sur le PC de déploiement, le journal est neuf et ne contient que les relevés chauds : la moyenne reçue porte tout le décalage, donc l'écart (en écarts-types de l'entraînement) est environ deux fois plus grand.

Mise à jour puis retour arrière :

| Étape | Valeur de `MAINTAI_IMAGE` | Version affichée dans `/docs` | Durée |
|---|---|---|---|
| version 1 | `ghcr.io/erriabdo7/maintai:v0.5.0` | 0.5.0 | ⟨à remplir⟩ |
| version 2 | `ghcr.io/erriabdo7/maintai:v0.5.1` | 0.5.1 | ⟨à remplir⟩ |
| retour arrière | `ghcr.io/erriabdo7/maintai:v0.5.0` | 0.5.0 | ⟨à remplir — quelques secondes, l'image est déjà en cache⟩ |

Que faut-il sur le PC de déploiement ? Qu'est-ce qui n'y est **pas** ?

Il faut : Docker, le `compose.yaml` du dossier `deploy/`, un `.env` écrit à la main (`MAINTAI_IMAGE` et la clé d'API), et les dossiers `models/` et `data/` de l'artefact `maintai-modele` du même run. Il n'y a **pas** : Python, le code source, Git, ni l'environnement d'entraînement. L'image vient de ghcr.io, déjà testée par la CI.

## 5. Comparaison : MLflow + Docker + GitHub Actions, Kubeflow, Azure ML

| Critère | Notre chaîne (MLflow, DVC, Docker, Actions) | Kubeflow | Azure ML |
|---|---|---|---|
| Où ça tourne | nos PC, et les machines Linux prêtées par GitHub pour la CI | un cluster Kubernetes (sur site ou cloud) | le cloud Microsoft Azure (service géré) |
| Ce qu'il faut installer ou payer | Python, Docker Desktop ; GitHub et ghcr.io gratuits pour un dépôt public | installer et maintenir Kubernetes + Kubeflow ; coût du cluster (nœuds, GPU) et du temps d'administration | un abonnement Azure ; on paie le calcul à la minute et le stockage, rien à installer côté serveur |
| Suivi des expériences | MLflow (local, `mlruns/`) | Kubeflow Pipelines garde les runs et artefacts ; souvent couplé à MLflow | intégré : jobs, métriques et registre de modèles dans le studio (compatible MLflow) |
| Pipeline d'entraînement planifié | à la main ou par la CI (`python -m maintai.train`) ; pas de planification native | pipelines `@dsl.pipeline`, exécutions récurrentes planifiées sur le cluster | pipelines et jobs planifiés sur des `compute` clusters (`az ml job create`) |
| Mise en service du modèle | image Docker publiée sur ghcr.io, `docker compose up -d` sur un PC | KServe / déploiements Kubernetes, mise à l'échelle automatique | endpoints en ligne gérés (managed online endpoints), mise à l'échelle par Azure |
| Surveillance | `/health`, journal des requêtes, `/stats`, `python -m maintai.drift` (fait main) | Prometheus / Grafana à ajouter sur le cluster | Azure Monitor, Application Insights, surveillance de dérive des données intégrée |
| Quand ça vaut la complexité | une équipe, un modèle, budget nul, déploiement simple | beaucoup de modèles, réentraînement planifié, gros volumes, GPU, plusieurs équipes, une équipe capable d'opérer Kubernetes | l'entreprise est déjà sur Azure et ne veut pas gérer de serveurs ; besoin de conformité et de mise à l'échelle sans équipe d'infrastructure |

Pour MaintAI aujourd'hui, que recommandez-vous, et à partir de quand changeriez-vous d'avis ?

Notre chaîne actuelle : un seul modèle, une petite équipe, aucun budget, et elle couvre déjà les tests, la publication d'une image testée, le déploiement et le retour arrière en quelques secondes. Nous changerions d'avis si MaintAI devait servir de nombreux sites ou modèles, être réentraîné automatiquement sur un planning, ou tenir une charge qui exige la mise à l'échelle : Azure ML si l'entreprise est déjà cliente d'Azure, Kubeflow si elle dispose d'un cluster Kubernetes et d'une équipe pour l'opérer.

## 6. Décision : l'ADR 006

Dans `docs/adr/006-deploiement.md` : comment l'image et le modèle arrivent sur le PC de déploiement, et comment revenir en arrière. Résumez en deux phrases :

L'image est construite et testée par GitHub Actions puis publiée sur ghcr.io uniquement pour un tag `v*`, et le modèle (`models/`, `data/sensors.csv`) est téléchargé depuis l'artefact `maintai-modele` du même run ; le PC de déploiement n'a que Docker, `compose.yaml` et un `.env`. Pour revenir en arrière, on remet le tag précédent dans `MAINTAI_IMAGE` du `.env` et on relance `docker compose up -d`, ce qui prend quelques secondes.

## 7. Questions de compréhension

1. Intégration continue : que vérifie-t-elle, et que ne vérifie-t-elle pas ?
   Elle vérifie, sur une machine neuve, que le projet s'installe, respecte le style (ruff), que les données et le modèle se produisent, que les tests passent et que l'image Docker se construit. Elle ne vérifie pas ce que les tests ne couvrent pas, ni la qualité des prédictions sur des données réelles, ni le bon fonctionnement en production (réseau, pare-feu, `.env`, dérive des données).
2. Pourquoi l'image n'est-elle publiée que pour un tag `v*`, et pas à chaque push ?
   Un tag marque une version voulue, identifiée et stable (v0.5.0) : on sait exactement quel code tourne et on peut y revenir. Publier à chaque push remplirait le registre de versions intermédiaires non choisies, et rendrait le retour arrière ambigu.
3. Le mot de passe de ghcr.io n'apparaît nulle part dans `ci.yml`. D'où vient-il ?
   De `secrets.GITHUB_TOKEN` : un jeton temporaire créé par GitHub pour chaque run, valable seulement pendant ce run, avec les droits déclarés dans `permissions` (`packages: write`).
4. `/health` répond `ok` mais les prédictions sont fausses. Lequel des trois niveaux de surveillance peut le voir ?
   Le niveau 3, la surveillance du modèle : la comparaison des relevés reçus (`logs/predictions.jsonl`) avec les données d'entraînement par `python -m maintai.drift`. `/health` dit seulement que le service répond et que le modèle est chargé ; `/stats` et le journal ne voient que les codes et les durées.

## 8. Le rendu Git

- Lien de la pull request : ⟨à remplir : https://github.com/erriabdo7/…/pull/…⟩
- La CI est verte sur la pull request : oui / non
- Le tag `tp7` existe sur GitHub : oui / non
- `git status` avant le commit : `.env`, `models/`, `logs/` ou `data/*.csv` apparaissaient-ils ? oui / non

## 9. Ce qui reste flou

…

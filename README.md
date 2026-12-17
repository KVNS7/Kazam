<div align="center">

<img src="docs/images/logo.png" alt="Logo Kazam" width="140">

# Kazam

**Gestion de prestations pour professionnels du detailing automobile**

[![Licence](https://img.shields.io/badge/Licence-PolyForm_Noncommercial_1.0.0-blue)](LICENSE) 
![Statut](https://img.shields.io/badge/Statut-en_conception-orange) 
![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white) 
![Django](https://img.shields.io/badge/Django-6.1-092E20?logo=django&logoColor=white) 
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18-4169E1?logo=postgresql&logoColor=white) 
![React Native](https://img.shields.io/badge/React_Native-Expo_SDK_58-61DAFB?logo=react&logoColor=black) 
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) 
![Dernier commit](https://img.shields.io/github/last-commit/KVNS7/Kazam)

</div>

Application de gestion pour professionnels du detailing automobile : fiches de prestation liées à l'immatriculation, tarifs par catégorie de véhicule configurables, suivi des paiements et des impayés.

> **État du projet : en cours de conception.** Le squelette technique est en place (serveur et application mobile qui démarrent). Les fonctionnalités arrivent par phases : cœur (prestations, paiements, tableau de bord), puis confort, puis pilotage.

## Technologies

| Partie | Choix |
|---|---|
| Application mobile | React Native avec Expo, en TypeScript (iPhone d'abord, Android plus tard) |
| Serveur | Python, Django et Django REST Framework |
| Base de données | PostgreSQL |

## Structure du dépôt

```
api/      Serveur Django (API et base de données)
mobile/   Application mobile Expo
```

## Installation en local

Les commandes ci-dessous sont écrites pour macOS. Prérequis : Python 3.13, PostgreSQL 18, une version récente de Node.js (projet testé avec Node 26) et git.

### Serveur

```bash
cd api
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
createdb kazam
cp .env.example .env
```

Ouvrir ensuite `.env` et remplacer :
- `DJANGO_SECRET_KEY` par une clé aléatoire, générée avec :
  ```bash
  python -c "from django.core.management.utils import get_random_secret_key as k; print(k())"
  ```
- `DB_USER` par ton nom d'utilisateur PostgreSQL (sur un Mac avec Homebrew, c'est en général ton nom d'utilisateur macOS).

Puis :

```bash
python manage.py migrate
python manage.py runserver
```

Le serveur répond sur http://127.0.0.1:8000.

Le fichier `.env` contient les secrets : il est ignoré par git et ne doit jamais être envoyé sur GitHub.

### Application mobile

```bash
cd mobile
npm install
npx expo start
```

Installer **Expo Go** sur l'iPhone, créer un compte Expo gratuit (https://expo.dev) et s'y connecter à la fois sur le Mac (`npx expo login`) et dans Expo Go. Le Mac et l'iPhone doivent être sur le même réseau Wi-Fi. Scanner ensuite le QR code affiché dans le terminal avec l'appareil photo de l'iPhone.

## Principes de conception

- Tarifs, catégories de véhicules et paramètres sont configurables par chaque professionnel : rien n'est écrit en dur dans le code.
- Une prestation conserve une copie figée du tarif, de la durée et des noms au moment de sa création.
- Aucune donnée réelle dans le dépôt : uniquement des données de démonstration fictives.

## Licence

Code source consultable et copiable pour tout usage non commercial, sous licence [PolyForm Noncommercial 1.0.0](LICENSE).

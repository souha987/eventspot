# ⚡ EventSpot — Plateforme de Gestion d'Événements & API REST

[![Symfony CI](https://github.com/souha987/eventspot/actions/workflows/ci.yml/badge.svg)](https://github.com/souha987/eventspot/actions/workflows/ci.yml)

**EventSpot** est une application web moderne développée avec **Symfony 7.4** et **API Platform 4.3** permettant de découvrir, filtrer, créer et gérer des événements, lieux, tags et inscriptions avec une gestion complète des rôles (`ROLE_USER`, `ROLE_ORGANISATEUR`, `ROLE_ADMIN`).

---

## 🎬 Démonstration

https://github.com/user-attachments/assets/9f789169-371b-4981-8054-3912020441da

> Une copie locale de la vidéo (H.264, 720p, `faststart`) est également disponible dans [`docs/demo.mp4`](docs/demo.mp4).

---

## ✨ Fonctionnalités Clés

- **Accueil & Découverte** : mise en avant des événements à venir et historique des événements récemment consultés en session.
- **Catalogue & Filtres Multi-Critères** : recherche par mot-clé, catégorie (`Conférence`, `Atelier`, `Meetup`, `Formation`, `Concert`), ville et tags avec pagination (`KnpPaginatorBundle`).
- **Espace Organisateur (`ROLE_ORGANISATEUR`)** : création, modification et suppression d'événements (sécurisées par `EvenementVoter`), gestion des lieux (`/lieux`) et upload d'affiches.
- **Inscriptions & Notifications** : inscription aux événements avec contrôle de capacité maximale et déclenchement d'e-mails via `InscriptionListener`.
- **API REST Documentée (API Platform 4.3 / OAS 3.1)** : endpoints `/api/evenements` et `/api/lieus` accessibles et testables depuis `/api/docs`.

---

## 🛠️ Stack Technique

- **Backend** : PHP 8.2+ / 8.4, Symfony 7.4, Doctrine ORM 3, API Platform 4.3
- **Frontend** : Twig, AssetMapper, Stimulus / Turbo, Bootstrap 5 (Bootswatch Zephyr) & Bootstrap Icons
- **Base de données** : MySQL / MariaDB (avec migrations Doctrine & FakerPHP Fixtures)

---

## 🚀 Démarrage Rapide

### 1. Installer les dépendances
```bash
composer install
```

### 2. Configurer la base de données & charger les données de démonstration
Configurez `DATABASE_URL` dans `.env.local`, puis exécutez :
```bash
php bin/console doctrine:database:create --if-not-exists
php bin/console doctrine:schema:update --force
php bin/console doctrine:fixtures:load --no-interaction
php bin/console asset-map:compile
```

### 3. Lancer le serveur
```bash
php -S 127.0.0.1:8000 -t public
```
- Application web : **`http://127.0.0.1:8000`**
- Documentation API Platform : **`http://127.0.0.1:8000/api/docs`**

### Comptes de Démonstration (`UserFixtures`)
| Rôle | Email | Mot de passe |
|---|---|---|
| **Organisateur** | `orga1@eventspot.com` | `orga123` |
| **Administrateur** | `admin@eventspot.com` | `admin123` |
| **Participant** | Comptes générés par fixtures | `user123` |

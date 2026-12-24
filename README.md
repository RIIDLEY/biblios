# Biblios

Application web de gestion de bibliothèque : livres, auteurs, éditeurs et commentaires. **Projet en cours de développement.**

## État du projet

- Modèle de données : `Book`, `Author`, `Editor`, `Comment`
- Statuts gérés par des énumérations PHP : disponibilité d'un livre (disponible, emprunté, indisponible) et modération des commentaires (en attente, publié, modéré)
- Migrations Doctrine et premières pages Twig

## Technologies

PHP 8.4, Symfony 8.1, Doctrine ORM, Twig, AssetMapper, Stimulus et Turbo, PostgreSQL (Docker)

## Installation

Prérequis : PHP 8.4, Composer, Docker et la CLI Symfony.

```bash
git clone https://github.com/RIIDLEY/biblios.git
cd biblios
composer install
docker compose up -d
```

Définir `DATABASE_URL` dans un fichier `.env.local` si besoin, puis :

```bash
php bin/console doctrine:migrations:migrate
symfony serve
```

## Structure

- `src/Entity` : entités Doctrine
- `src/Enum` : statuts des livres et des commentaires
- `src/Controller` : contrôleurs
- `templates` : vues Twig
- `migrations` : migrations de la base de données

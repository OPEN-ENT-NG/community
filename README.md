# À propos de l'application Communautés

* Licence : [AGPL v3](http://www.gnu.org/licenses/agpl.txt) - Copyright Région Hauts-de-France (ex Picardie), Département de l'Essonne, Région Nouvelle Aquitaine (ex Poitou-Charentes)
* Développeur(s) : ATOS, Edifice
* Financeur(s) : Région Hauts-de-France (ex Picardie), Département de l'Essonne, Région Nouvelle Aquitaine (ex Poitou-Charentes)

* Description : Application qui permet d'organiser l'ENT en espaces de travail collaboratifs appelés "Communautés". Ces espaces de travail sont paramétrables par l'utilisateur (membres, droits, services disponibles).


# Documentation technique

## Construction

<pre>
		./build.sh init clean install
</pre>

Le build tourne dans Docker (front npm + gulp, puis backend Maven). `init` génère le `.env` et le `build.compose.yaml` utilisés par les commandes suivantes.

## Déployer dans ent-core


## Configuration

Dans le fichier `/community/deployment/community/conf.json.template` :

Déclarer l'application dans la liste :
<pre>
    {
      "name": "net.atos~community~${communityVersion}",
      "config": {
        "main" : "net.atos.entng.community.Community",
        "port" : 8078,
        "mongodb" : true,
        "app-name" : "Community",
        "app-address" : "/community",
        "app-icon" : "community-large",
        "app-type" : "END_USER",
        "host": "${host}",
        "ssl" : $ssl,
        "auto-redeploy": false,
        "userbook-host": "${host}",
        "mode" : "${mode}"
      }
    }
</pre>

Il n'y a plus de route à déclarer : dans le springboard, Traefik envoie `/community` au module, que vertx-service-launcher enregistre automatiquement (préfixe tiré de `path-prefix`, ou à défaut du nom de la classe `main` en minuscules).

# Présentation du module

## Fonctionnalités

Communautés permet de rassembler un groupe d’utilisateurs autour d’un intérêt commun pour communiquer, partager ou collaborer en utilisant différentes applis (Blog, Forum, Wiki, Documents...).

Des permissions sur les différentes actions possibles sur les communautés, dont la contribution et la gestion, sont directement configurables dans l'application.
Le droit de lecture, correspondant à qui peut consulter l'espace de travail est également configuré de cette manière.

## Modèle de persistance

Les données du module sont stockées dans le graph neo4j dans différents nœuds dont `Community` et `CommunityGroup`. Les pages des communautés sont stockées dans la collection Mongo `communityPages`.

## Modèle serveur

Le module serveur utilise deux contrôleurs de déclaration :

* `CommunityController` : Point d'entrée à l'application, Routage des vues, sécurité globale et déclaration de l'ensemble des comportements relatifs aux communautés (liste, création, modification, destruction et partage)
* `PagesController` : gestion des pages d'une communauté (collection Mongo `communityPages`)

Des manipulations spécifiques dans le graph sont réalisées par l'intermédiaire d'un service :

* `CommunityService` : Concernant les comportements relatifs à la gestion des communautés

Les événements de dépôt Ent-core (suppression de groupes et d'utilisateurs, export et import) sont gérés par `CommunityRepositoryEvents` et `PagesRepositoryEvents`.

Des jsonschemas permettent de vérifier les données reçues par le serveur, ils se trouvent dans le dossier "src/main/resources/jsonschema".

## Modèle front-end

Le modèle Front-end manipule un objet models :

* `Communities` : Correspondant aux communautés

Il y a une collection globale :

* `model.communities.all` qui contient l'ensemble des objets `community` synchronisé depuis le serveur.

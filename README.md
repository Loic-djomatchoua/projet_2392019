# 1- CONTEXTE ET OBJECTIFS DE LA BASE DE DONNÉES

 Dans un établissement aussi grand que le Cégep de Drummondville où plusieurs livres et différents documents sont mis à la disposition des étudiants et du personnel enseignant, il faut bien que l'institution ait une main mise sur l'inventaire surtout en ce qui concerne le prêt et la reservation de ces livres , car certains livres ne sont pas en grande quantité et la demande est de plus en plus grandissante. Certains étudiants et professeurs peuvent émettre le désir de vouloir emprunter le même livre à une même periode, donc pour permettre un suivi structuré des livres et faciliter une aisante communication entre les délais de remise de livre et les membres désireux de l'emprunter, la base de données mise en place dans le cadre de notre cours de base de données consiste à créer un système de gestion d'une bibliothèque scolaire.

# 2- DESCRIPTION DES PRINCIPALES FONCTIONNALITÉS

- **Gérer l'inventaire des livres** : Cette fonctionnalité consiste tout simplement à savoir clairement la disponibilité d'un livre ou non pour qu'il puisse être emprunter.
- **Effectuer les reservations** : La concurrence pour l'obtention d'un livre  est rude , donc cela facilite l'accès aux étudiants de reserver des livres depuis le chez eux pour juste  venir le récuperer à la bibliothèque scolaire, mais avec un petit hick qui est la mise en place d'un intervalle de jours pour récupérer le livre sinon la reservation sera annulée.
- **Facturer des amendes** :  mettre dans le compte utilisateur des membres des amendes de disponible s'ils le retournent pas un livre avant la date limite de remise ou s'il ne prolonge pas la date de remise en présentiel ou sur leur compte uilisateur.
- **Gérer les emprunts** : conserve des informations relatives aux individus qui empruntent un livre comme leur identifiant , leur nom et prénom, jour d'emprunt et le jour de remise.

# 3- IDENTIFICATION DES PRINCIPALES ENTITÉS ET LEURS ASSOCIATIONS

Ceci met particulièrement en exergue les composantes d'un système de base de données scolaire plutôt complexe qui comporte plusieurs tables telles que:

- La table : *Livre* : Elle constitue le produit principal de la bibliothèque, ce qui comprend les attributs la décrivant à merveille comme l'identifiant du livre, le nom du livre, son auteur, sa date de publication et son genre.
- *Membres*: La table comprend deux entités principales telles que les professeurs et les étudiants qui sont compris dans l'entité type, ensuite l'identifiant du membre qui ne fait aucune distinction entre le type parce qu'il est unique à chaque utilisateur, le nom et le prénom de l'utilisateur, son email et leur programme.
- *Emprunt* : qui contient en clé primaire l'identifiant de l'emprunt, l'identifiant du livre et celui de l'étudiant qui sont des clés sécondaires, puis les attributs date_emprunt, date_retour
- *Amendes* : L'identifiant de l'amende qui est unique à chaque membre qui dépasse la date de remise d'un livre, l'id_membre, le prix_amende, et le nombre de jours de retard que le membre a effectué avec le livre.
- *Bibliothécaire* : id_bibliothécaire qui est la clé primaire, le nom et  le prénom de la bibliothécaire qui sont des informations personnelles.
- *Reservation* : id_reservation, id_livre, date_prise_en_charge
- *Categorie* : qui regroupe le classement des documents, ce qui comprend les attributs décrivant son numéro d'identification, son nom et sa description

## Inclusion de toutes les entités et les attributs

. *Relation* : Livre , entité représentant un livre
. *Attributs* : id_livre, nom_livre, maison_edition, date_publication, annee_publication, genre, auteur
. *Clé primaire* :id_livre

. *Relation* : Membre , entité representant un membre 
. *Attributs* : id_membre, nom, prenom, type, email, programme
. *Clé primaire* : id_membre

. *Relation* : emprunt, entité représentant un emprunt
. *Attributs* : id_emprunt, id_livre, id_etudiant, date_emprunt, date_retour
. *Clé primaire* : id_emprunt

. *Relation* : Amende , entité représentant une amende 
. *Attributs* : id_bibliothecaire, nom_biblio, prenom_biblio
. *Clé primaire* : id_bibliothecaire

. *Relation* : Reservation, entité représentant une reservation
. *Attributs* : id_reservation, id_livre, date_prise_en_charge
. *Clé primaire* : id_reservation

. *Relation* : Catégorie, entité permettant le classement des documents
. *Attributs* : id_categorie, nom_categorie, description
. *Clé primaire* : id_categorie

. *Relation* : Exemplaire, entité qui represente la copie physique d'un livre, base de l'inventaire
. *Attributs* : id_exemplaire, etat, statut, date_acquisition
. *Clé primaire* : id_exemplaire

# 4- CARDINALITÉS 

- Un livre peut être classé dans un ou plusieurs catégories
- Un livre possède un ou plusieurs exemplaires
- Un membre effectue un ou plusieurs emprunts
- Un exemplaire concerne un ou plusieurs emprunts
- Un membre effectue un ou plusieurs reservations
- Un livre est destiné à une ou plusieurs reservations
- Un emprunt génère une et une seule amende
- Un membre reçoit une ou plusieurs amendes

# 5- Modèle Logique de Données (DEA)

```PlantUml

@startuml
skinparam classIconStyle true
hide empty methods
hide empty fields

entity Livre{
   *id_livre: INT
   *nom_livre: VARCHAR
   *maison_edition: VARCHAR
   *auteur: VARCHAR
   *date_publication: date
   *genre: VARCHAR
}

entity Emprunt{
   *id_emprunt:INT
   *date_emprunt:date
   *date_retour:date
}

entity Amende{
   *id_amende:INT
   *prix_amende:INT
   *jour_retard:INT
}



entity Bibliothecaire{
   *id_biblio:INT
   *nom_biblio:VARCHAR
   *prenom_biblio:VARCHAR
}

entity Reservation{
   *id_reservation:INT
   *date_possession_livre:date
}

entity Membre{
   *id_membre: INT
   *nom: VARCHAR
   *prenom:VARCHAR
   *type: VARCHAR
   *email: VARCHAR
   *programme: VARCHAR
}


entity Categorie{
   *id_categorie: INT   
   *nom_categorie: VARCHAR
   *description: VARCHAR
}

entity Exemplaire{
   *id_exemplaire: INT
   *etat : VARCHAR
   *statut: VARCHAR
   *date_acquisition : date 
}

Membre "0" -- "0..*" Amende : reçoit >
Emprunt "1" -- "0..*" Reservation : peut >
Livre "1" -- "0..*" Categorie : classe > 
Livre "1" -- "0..*" Exemplaire : possède >
Exemplaire "1" -- "0..*" Emprunt : concerne >
Membre "1" -- "0..*" Reservation : effectue >
Livre "1" -- "0..*" Reservation : destine >
Emprunt "1" -- "1" Amende : génère > 
Membre "1" -- "0..*" Livre : detient >
Membre "1" -- "0..*" Emprunt : effectue >
Bibliothecaire "1" -- "0..*" Livre : possede >

 
@enduml

```

# 6- Modèle Physique de Données(MPD)

```plantuml
@startuml
!define TABLE(name, desc) class name as "desc" <<(T,#FFAAAA)>>
!define PK(x) <u>x</u>
!define FK(x) <i>x</i>

skinparam classIconStyle false
hide empty methods
hide empty fields

TABLE(Livre, "Livre") {
   *PK(id_livre) : INT
   *nom_livre: VARCHAR(100)
   *maison_edition: VARCHAR(100)
   *date_publication: date
   *genre: VARCHAR(100)
   *PK(FK(id_membre)): INT
   *PK(FK(id_categorie)) : INT
}

TABLE(Membre,"Membre") {
   *PK(id_membre): INT
   *nom: VARCHAR(250)
   *prenom:VARCHAR(250)
   *type: VARCHAR(100)
   *email: VARCHAR(50)
   *programme: VARCHAR(100)
}

TABLE(Emprunt, "Emprunt") {
   *PK(id_emprunt):INT
   *date_emprunt:date
   *date_retour:date
   *PK(FK(id_membre)): INT
   *PK(FK(id_exemplaire)) : INT
}

TABLE(Amende, "Amende") {
   *PK(id_amende):INT
   *prix_amende:INT
   *jour_retard:INT
   *PK(FK(id_emprunt)): INT
   *PK(FK(id_membre)) : INT
}

TABLE(Bibliothecaire,"Bibliothecaire"){
   *PK(id_biblio):INT
   *nom_biblio:VARCHAR(250)
   *prenom_biblio:VARCHAR(250)
   *PK(FK(id_livre)) : INT 
}

TABLE(Reservation, "Reservation") {
   *PK(id_reservation):INT
   *date_possession_livre:date
   *PK(FK(id_membre)) INT
   *PK(FK(id_emprunt)) : INT
}

TABLE(Categorie, "Categorie"){
   *PK(id_categorie): INT   
   *nom_categorie: VARCHAR(100)
   *description: VARCHAR(250)
}

TABLE(Exemplaire, "Exemplaire"){
   *PK(id_exemplaire): INT
   *etat : VARCHAR(50)
   *statut: VARCHAR(50)
   *date_acquisition : date 
   * PK(FK(id_livre)) : INT
}

Membre "1" -- "0..*" Livre : membre_id
Membre "1" -- "0..*" Emprunt : membre_id
Bibliothecaire "1" -- "0..*" Livre : id_biblio
Membre "0" -- "0..*" Amende : id_membre
Emprunt "1" -- "0..*" Reservation : id_emprunt
Livre "1" -- "0..*" Categorie : id_categorie
Livre "1" -- "0..*" Exemplaire : id_livre
Membre "1" -- "0..*" Reservation : id_membre
Emprunt "1" -- "1" Amende : id_emprunt

@enduml

```
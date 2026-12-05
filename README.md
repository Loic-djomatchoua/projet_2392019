# 1- CONTEXTE ET OBJECTIFS DE LA BASE DE DONNÉES

 Dans un établissement aussi grand que le Cégep de Drummondville où plusieurs livres et différents documents sont mis à la disposition des étudiants et du personnel enseignant, il faut bien que l'institution ait une main mise sur l'inventaire surtout en ce qui concerne le prêt et la reservation de ces livres , car certains livres ne sont pas en grande quantité et la demande est de plus en plus grandissante. Certains étudiants et professeurs peuvent émettre le désir de vouloir emprunter le même livre à une même periode, donc pour permettre un suivi structuré des livres et faciliter une aisante communication entre les délais de remise de livre et les membres désireux de l'emprunter, la base de données mise en place dans le cadre de notre cours de base de données consiste à créer un système de gestion d'une bibliothèque scolaire.

# 2- DESCRIPTION DES PRINCIPALES FONCTIONNALITÉS

- **Gérer l'inventaire des livres** : Cette fonctionnalité consiste tout simplement à savoir clairement la disponibilité d'un livre ou non pour qu'il puisse être emprunter.
- **Effectuer les reservations** : La concurrence pour l'obtention d'un livre  est rude , donc cela facilite l'accès aux étudiants de reserver des livres depuis le chez eux pour juste  venir le récuperer à la bibliothèque scolaire, mais avec un petit hick qui est la mise en place d'un intervalle de jours pour récupérer le livre sinon la reservation sera annulée.
- **Facturer des amendes** :  mettre dans le compte utilisateur des membres des amendes de disponible s'ils le retournent pas un livre avant la date limite de remise ou s'il ne prolonge pas la date de remise en présentiel ou sur leur compte uilisateur.
- **Gérer les emprunts** : conserve des informations relatifs aux individus qui empruntent un livre comme leur identifiant , leur nom et prénom, jour d'emprunt et le jour de remise.

# 3- IDENTIFICATION DES PRINCIPALES ENTITÉS ET LEURS ASSOCIATIONS

Ceci met particulièrement en exergue les composantes d'un système de base de données scolaire plutôt complexe qui comporte plusieurs tables telles que:

- La table : *Livre* : Elle constitue le produit principal de la bibliothèque, ce qui comprend les attributs la décrivant à merveille comme l'identifiant du livre, le nom du livre, son auteur, sa date de publication et son genre.
- *Membres*: La table comprend deux entités principales telles que les professeurs et les étudiants qui sont compris dans l'entité type, ensuite l'identifiant du membre qui ne fait aucune distinction entre le type parce qu'il est unique à chaque utilisateur, le nom et le prénom de l'utilisateur, son email et sa technique.
- *Emprunt* : qui contient en clé primaire l'identifiant de l'emprunt, l'identifiant du livre et celui de l'étudiant qui sont des clés sécondaires, puis les attributs date_emprunt, date_retour
- *Amendes* : L'identifiant de l'amende qui est unique à chaque membre qui dépasse la date de remise d'un livre, l'id_membre, le prix_amende, et le nombre de jours de retard que le membre a effectué avec le livre.
- *Bibliothécaire* : id_bibliothécaire qui est la clé primaire, le nom et  le prénom de la bibliothécaire qui sont des informations personnelles.
- *Reservation* : id_reservation, id_livre, date_prise_en_charge

## Inclusion de toutes les entités et les attributs

. *Relation* : Livre , entité représentant un livre
. *Attributs* : id_livre, nom_livre, maison_edition, date_publication, annee_publication, genre
. *Clé primaire* :id_livre

. *Relation* : Membre , entité representant un membre 
. *Attributs* : id_membre, nom, prenom, type, email, technique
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

# 4- CARDINALITÉS 

- Un membre peut emprunter un ou plusieurs livres 
- Un membre peut reserver un ou plusieurs liures
- Un membre peut recevoir une ou plusieurs amendes
- Une bibliothécaire detient un ou plusieurs livres
- Un ou plusieurs emprunts peuvent être une reswrvation


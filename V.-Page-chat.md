# V.1 En tant qu'utilisateur connecté, je veux communiquer avec d'autres utilisateurs et garder une trace de mes conversations, afin de pouvoir interagir avec ces utilisateurs.
### Scénario 1 : Afficher le chat.
* Étant donné que je suis un utilisateur connecté et que je suis sur l'une des pages de la plateforme Learn@Home,
* Lorsque je clique sur l'icône `Chat` de la barre de navigation,
* Alors je suis redirigé sur la page `Chat`.
### Scénario 2 : Mener une conversation.
* Étant donné que je suis un utilisateur connecté et que je suis sur la page `Chat`,
* Lorsque je que je clique sur la zone de texte `Rédiger`,
* Alors je peux rédiger un message puis l'envoyer à un contact.
### Scénario 3 : Accéder à mon historique de conversation.
* Étant donné que je suis un utilisateur connecté et que je suis sur la page `Chat`,
* Lorsque je clique sur la photo de profil d'un de mes contact,
* Alors je peux consulter l'historique de notre conversation.

# V.2 En tant qu'utilisateur connecté, je veux pouvoir gérer (ajouter ou supprimer) d'autres utilisateurs, afin de pouvoir entrer en contact avec ces utilisateurs.
### Scénario 1 : Afficher la gestion des contacts.
* Étant donné que je suis un utilisateur connecté et que je suis sur la page `Chat`,
* Lorsque je clique sur l'icône `Gérer mes contacts`,
* Alors je suis redirigé sur la page `Gestion des contacts`.
### Scénario 2 : Ajouter un utilisateur en tant que contact.
* Étant donné que je suis un utilisateur connecté et que je suis sur la page `Gestion des contacts`,
* Lorsque je clique sur l'icône `Contact` d'un utilisateur qui ne fait pas parti de mes contacts,
* Alors cet utilisateur est ajouté à mes contacts.
### Scénario 3 : Supprimer un utilisateur de mes contacts.
* Étant donné que je suis un utilisateur connecté et que je suis sur la page `Gestion des contacts`,
* Lorsque je clique sur l'icône `Contact` d'un utilisateur qui fait parti de mes contacts,
* Alors cet utilisateur est retiré de mes contacts.

# V.3 En tant que tuteur connecté, je veux pouvoir gérer (ajouter ou supprimer) mes élèves, afin de les suivre en tutorat.
### Scénario 1 : Ajouter un utilisateur en tant qu'élève.
* Étant donné que je suis un tuteur connecté et que je suis sur la page `Gestion des contacts`,
* Lorsque je clique sur l'icône `Élève` d'un utilisateur qui ne fait pas parti de mes élèves,
* Alors cet utilisateur est ajouté à mes élèves.
### Scénario 2 : Supprimer un utilisateur de mes élèves.
* Étant donné que je suis un tuteur connecté et que je suis sur la page `Gestion des contacts`,
* Lorsque je clique sur l'icône `Élève` d'un utilisateur qui fait parti de mes élèves,
* Alors cet utilisateur est retiré de mes élèves.
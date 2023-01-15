# I.1 En tant que nouvel utilisateur, je veux me créer un compte, afin de pouvoir accéder à la plateforme Learn@Home.
### Scénario 1 : L'utilisateur fourni ses informations pour créer un compte.
* Étant donné que je suis un nouvel utilisateur et que je suis sur la page de création de compte,
* Lorsque je remplis les champs du formulaire d'inscription et que je clique sur le bouton `Enregistrer`,
* Alors mon compte Learn@Home est créé. 

# I.2 En tant qu'utilisateur non connecté, je veux récupérer mon mot de passe oublié, afin de pouvoir me connecter à nouveau.
### Scénario 1 : L'utilisateur fourni son adresse mail pour pouvoir recevoir son nouveau mot de passe.
* Étant donné que je suis un utilisateur non connecté et que je suis sur la page de récupération de mot de passe,
* Lorsque je renseigne mon adresse mail et que je clique sur le bouton `Renvoyer`,
* Alors un nouveau mot de passe m'est envoyé. 

# I.3 En tant qu'utilisateur non connecté, je veux me connecter, afin de pouvoir accéder à mon compte Learn@Home.
### Scénario 1 : L'utilisateur se connecte avec des informations d'identification valides.
* Étant donné que je suis un utilisateur non connecté et que je suis sur la page de connexion,
* Lorsque je renseigne une adresse mail et un mot de passe valides et que je clique sur le bouton `Se connecter`,
* Alors j'accède à mon compte Learn@Home.
### Scénario 2 : L'utilisateur se connecte avec des informations d'identification invalides.
* Étant donné que je suis un utilisateur non connecté et que je suis sur la page de connexion,
* Lorsque je renseigne une adresse mail et/ou un mot de passe invalides et que je clique sur le bouton `Se connecter`,
* Alors un message d'erreur m'est adressé et je n'accède pas à mon compte Learn@Home.

## Déroulement de l'échange

Ici, on peut voir que l'échange démarre de _tutu_ et va vers _toto_ en utilisant le protocole **SMTP** (Simple Mail Transfer Protocol, qui effectue le transfert entre les serveurs).
L'échange se découpe en plusieurs étapes que je vais expliquer ci-dessous. 

Tout commence lorsque _tutu_ utilise un **MUA** (Mail User Agent, interface qui permet à l'utilisateur d'interagir avec un système de messagerie électronique) et envoie celui-ci au MTA (Mail Transfer Agent, logiciel qui permet de transférer les mail d'un serveur à un autre) via le protocole SMTP.

Ensuite, avec l'adresse de destination le serveur mail peut identifier le serveur mail du domaine du destinataire. Mais il manque l'adresse IP que l'on peut récupérer avec une requête **DNS **de type **MX** pour d'abord récupérer le nom du serveur mail. Pour ensuite, faire une autre requête **DNS **de type **A** pour enfin récolter l'adresse IP. 

C'est alors le protocole SMTP qui effectue les transfert entre les serveurs. Actuellement le mail est encore stocké dans la mailbox de _tutu_. 
C'est lorsque _toto_ veut consulter ses mails qu'il va utiliser le **MUA** pour se connecter, c'est ici que le protocole **IMAP** (Internet Message Access Protocol, qui permet de stocker les e-mails, ...) entre en jeux et va permettre de récupérer et lire les mails stockés. 

Dans notre cas ici, _tutu_ et _toto_ utilisent le même serveur mail. Par conséquent, la partie avec les deux requête DNS ne sont pas nécessaires.

(exemple pris du cours)
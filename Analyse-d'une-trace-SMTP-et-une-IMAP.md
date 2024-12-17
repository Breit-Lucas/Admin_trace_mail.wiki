## Analyse d'une trace **SMTP**

Port : 25

Protocol de transport : TCP

<hr>

Les deux traces proviennent de traces capturées entre le switch et le serveur mail du labo GNS3. Pour lancer une requête mail j'ai réaliser la commande "telnet mail.woodytoys.lab 25" (SMTP) et "telnet mail.woodytoys.lab 143" (IMAP).

Ici, le moyen de stocker, recevoir et transmettre un mail est **Postfix**. C'est le service que nous utilisons. Le port standard pour SMTP est le **port 25**.

Comme dans l'explication SMTP je vais expliquer étape par étape les parties du fonctionnement **SMTP**. 

## Explication par étape du fonctionnement **SMTP**

### En-tête

![image](https://github.com/user-attachments/assets/127ee0a5-557d-404c-b6e2-e7c3792fdfab)

On peut voir quand dans une commande SMTP on a l'info sur l'expéditeur.

![image](https://github.com/user-attachments/assets/49c6677e-f7c4-4fb9-807d-81470bedfdff)

On peut voir que dans la réponse il est toujours spécifier le client.

### Analyse de la trace et des différentes étapes (**SMTP**)

![image](https://github.com/user-attachments/assets/fe985b99-2371-4a12-9151-3a40b237144d)

* En premier, il y a le "Three Way Handshake" (trois premières trames) qui provient d'une requête TCP pour ouvrir la communication. La connexion TCP se fait de "192.168.0.11" ===> "192.168.0.5". 

* Ensuite on a "_Helo_" qui permet d'identifier le client ("mail.woodytoys.lab") et initialiser l'échange. 

* Puis le "_Mail From_" qui permet d'identifier l'expéditeur du mail et déclarer officiellement le début de l'envoi. 

* Après, il y a l'identification du destinataire grâce à "_RCPT TO_" (pour 'Recipient to'). 

* "_DATA_" qui donne le début du contenu du mail. 

* Et enfin, "_QUIT_" qui spécifie la fin de l'échange.

Donc en finalité, on peut voir que ce sera toujours le même cycle qui se répètera. Initialisation de l'échange (TCP), HELO, MAIL FROM, RCPT TO, DATA et enfin QUIT.

## Analyse d'une trace **IMAP**

Port : 143

Protocol de transport : TCP

<hr>

### En-tête

![image](https://github.com/user-attachments/assets/6d63ff20-3bf5-4915-a585-b46d071ef7b1)

Dans une requête **IMAP**, cela spécifie le LOGIN. Ici "toto".

![image](https://github.com/user-attachments/assets/4135c61c-2302-42ce-9bf0-2bf1422e370f)

Lors d'une réponse **IMAP**, il confirme juste qu'il y a une réponse (cette ligne est interminable)

### Analyse de la trace et des différentes étapes (**IMAP**)

![image](https://github.com/user-attachments/assets/5f81748a-97af-466f-8ca5-4a4600486287)

* En premier, c'est comme pour **SMTP** avec le TCP.

* Ensuite, on peut voir "_LOGIN_" qui permet de faire l'authentification de l'utilisateur avec son _username _et son _password_.

* Après, "_SELECT INBOX_" qui donne l'accès à la boite mail.

* "_FETCH_" qui permet le récupération des mails

* Et enfin, "_LOGOUT_" qui déconnecte l'utilisateur de sa session.
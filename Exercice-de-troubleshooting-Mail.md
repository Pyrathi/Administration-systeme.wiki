# Troubleshooting Mail - Situation 1

- Auteur(s) : Carlier Néo  
- Date : 19/12/25
- Usage des IAGs : 
- Situation : 1




## 1. Bug Report
 
- Le bug est reproductible en utilisant la simulation GNS3 fournie.  Pour cela : 
    - Démarrer le logiciel GNS3 la VM fournie, en s'assurant que cette dernière dispose d'une connectivité Internet. 
    - Démarrer les deux postes clients et les deux serveurs.  
    - Sur le serveur DHCP : lancer la commande "dhcpd -d" dans le répertoire /etc/dhcp/. 
    - Sur le serveur résolveur: lancer la commande "named -g" dans le répertoire /etc/bind/.   
    - Sur le serveur SOA: lancer la commande "named -g" dans le répertoire /etc/bind/.
    - Sur le serveur mail : lancer les services postfix et dovecot 

- Voici le schéma représentant l'infrastructure analysée, avec son adressage IP : 
<img width="316" height="250" alt="image" src="https://github.com/user-attachments/assets/a9547615-decf-4c4b-973f-0a40e88a619d" />

- Pour mettre en évidence le bug, ouvrir une console sur le client "direction" et effectuer la commande telnet mail.woodytoys.lab 25 et essayer d'envoyer un mail : cela échoue au niveau du destinataire



## 2. Collecte des symptômes

- Client(direction) :
  - utilisation de telnet mail.woodytoys.lab 25
     - résultat attendu : le mail s'envoie sans problêmes
     - résultat obtenu : impossible d'atteindre le destinataire
<img width="664" height="258" alt="image" src="https://github.com/user-attachments/assets/ae0ba31e-ef1d-4714-aeaa-7af3bf12cef5" />


- Serveur DNS (SOA) : 
  - utilisation de named -g
     - résultat attendu : le service démarre avec succès
     - résultat obtenu : le service a bien démarré avec succès
<img width="836" height="130" alt="image" src="https://github.com/user-attachments/assets/e92e5896-f98b-414d-ae1d-faabcce80a92" />

- Serveur DHCP :
  - utilisation de dhcpd -d 
     - résultat attendu : le service démarre avec succès
     - résultat obtenu : le service a bien démarré avec succès
<img width="788" height="484" alt="image" src="https://github.com/user-attachments/assets/162e6364-cb0d-4ce4-8753-59840d9768f4" />


- Serveur resolveur : 
  - utilisation de named -g
     - résultat attendu : le service démarre avec succès
     - résultat obtenu : le service a bien démarré avec succès
<img width="496" height="56" alt="image" src="https://github.com/user-attachments/assets/d7121164-3113-4de4-87d1-1e529f7b408d" />

- Serveur mail : 
     - résultat attendu : les 2 services démarrent avec succès
     - résultat attendu : les 2 services démarrent avec succès
<img width="806" height="196" alt="image" src="https://github.com/user-attachments/assets/b4ed3d53-c4b3-47ad-a274-10fe7243e758" />


- Wireshark : 
 - résultat attendu : l'échange se fait sans problème
 - résultat obtenu : l'accès est refusé au moment d'entrer le destinataire
<img width="1592" height="56" alt="image" src="https://github.com/user-attachments/assets/8d2dd061-f538-4dce-b5d3-2603fbf1db5a" />

- Netstat : 
 - résultat attendu : le Soa écoute bien sur la bonne adresse ip
 - résultat obtenu : le Soa écoute sur l'adresse ip voulu
<img width="992" height="248" alt="image" src="https://github.com/user-attachments/assets/10280c98-6f6e-400f-bff1-5078c708908f" />



  

## 3. Identification et description du problème 

- Le bug est l'incapacité à joindre woodytoys.lab depuis le client "direction".
Sur base des indices récolté, on peut voir que le bug vient du fait que le serveur "résolveur" ne parvient pas à atteindre soa.woodytoys.lab et ne peut donc pas répondre à la demande du client.
Le service dhcp se lance sans encombre, lorsqu'on lance le résolveur, il se lance avec succès mais ne parvient pas à atteindre soa.woodytoys.lab, ce qui confirme que le problème se situe dans le soa.
Lorsqu'on lance le soa, il n'y a pas d'erreur apparente

- On peut donc formuler l'hypothèse que le problème se situe dans les fichiers de configuration du serveur "soa", il doit y avoir une erreur dans l'ip qu'utilise le résolveur  




- Après la formulation de l'hypothèse, on regarde dans les fichiers de configurations du serveur mail (/etc/postfix/main.cf):
<img width="756" height="448" alt="image" src="https://github.com/user-attachments/assets/39518eea-0f54-4746-b24c-ec47b4446292" />

- On peut observer que le dans les réseaux acceptés, il est noté 182.168.0.0 ce qui prouve que l'erreur se situe ici car ça devrait être le réseau 192.168.0.0


  

## 4. Proposition de solution 
- Pour réparer le bug, il suffit d'ajouter l'ip physique du soa dans le listen-on de son fichier de configuration

- Pour vérifier que le bug est résolu, on peut taper les commandes nslookup soa.woodytoys.lab et ping www.woodytoys.lab dans le terminal du client "direction"
<img width="383" height="183" alt="image" src="https://github.com/user-attachments/assets/6d46db0f-4ff5-4dfe-a774-82ac46636a10" />

- On voit ici que les ping fonctionnent et que le nslookup également, ce qui montre que le bug est résolu

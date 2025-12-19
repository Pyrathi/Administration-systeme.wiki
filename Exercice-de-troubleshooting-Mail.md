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

- Pour mettre en évidence le bug, ouvrir une console sur le client "direction", se connecter sur l'utilisateur toto et effectuer la commande mutt.
Il faut ensuite envoyé un mail à l'adresse tutu@woodytoys.lab: l'accès au destinataire est refusé



## 2. Collecte des symptômes

- Client(direction) :
  - utilisation de mutt depuis l'utilisateur toto
     - résultat attendu : le mail s'envoie sans problêmes
     - résultat obtenu : impossible d'atteindre le destinataire
<img width="840" height="1206" alt="image" src="https://github.com/user-attachments/assets/4b48bf8f-3d9c-4233-9973-8abed3611563" />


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
<img width="816" height="136" alt="image" src="https://github.com/user-attachments/assets/50071675-6729-4370-8b8f-66d3bf81b793" />
<img width="1030" height="210" alt="image" src="https://github.com/user-attachments/assets/096b07b4-0907-44a5-ace5-13ae0deeec46" />



- Wireshark : 
 - résultat attendu : l'échange se fait sans problème
 - résultat obtenu : l'accès est refusé au moment d'entrer le destinataire
<img width="1592" height="56" alt="image" src="https://github.com/user-attachments/assets/8d2dd061-f538-4dce-b5d3-2603fbf1db5a" />

- Netstat : 
 - résultat attendu : le 2 serveur écoutent bien sur les adresses voulus
 - résultat obtenu : le 2 serveur écoutent bien sur les adresses voulus
<img width="992" height="248" alt="image" src="https://github.com/user-attachments/assets/10280c98-6f6e-400f-bff1-5078c708908f" />



  

## 3. Identification et description du problème 

- Le bug est l'incapacité de joindre un destinataire lors de l'envoi d'un mail à cause d'un access denied. On peut donc formuler l'hypothèse que le problème se situe dans le fichier de configuration du service postfix sur le serveur mail. L'erreur doit se trouver dans la partie contenant les réseaux accepté. Le réseaux sur lequel se situe le pc client ne doit pas être accepté


- Après la formulation de l'hypothèse, on regarde dans les fichiers de configurations du serveur mail (/etc/postfix/main.cf):
<img width="756" height="448" alt="image" src="https://github.com/user-attachments/assets/39518eea-0f54-4746-b24c-ec47b4446292" />

- On peut observer que le dans les réseaux acceptés, il est noté 182.168.0.0 ce qui prouve que l'erreur se situe ici car ça devrait être le réseau 192.168.0.0


  

## 4. Proposition de solution 
- Pour réparer le bug, il suffit de modifier le réseau dans le fichier de configuration en remplaçant 182 par 192 afin que le réseau utilisé par les employés soit accepté.

- Pour vérifier que le bug est résolu, on peut retenter d'envoyer un mail à tutu@woodytoys.lab depuis l'utilisateur toto sur le poste direction : le mail est bel et bien envoyé
<img width="144" height="64" alt="image" src="https://github.com/user-attachments/assets/44999560-837b-4635-8ff0-0cdd4a35d946" />


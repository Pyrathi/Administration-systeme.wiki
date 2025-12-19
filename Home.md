# Troubleshooting DNS - Situation 2
- Date et lien de la première version : 24/11/25 - https://github.com/Pyrathi/Administration-systeme/wiki
- Auteur(s) : Carlier Néo  
- Date : 19/12/25
- Usage des IAGs : 
- Situation : 2




## 1. Bug Report
 
- Le bug est reproductible en utilisant la simulation GNS3 fournie.  Pour cela : 
    - Démarrer le logiciel GNS3 la VM fournie, en s'assurant que cette dernière dispose d'une connectivité Internet. 
    - Démarrer les deux postes clients et les deux serveurs.  
    - Sur le serveur DHCP : lancer la commande "dhcpd -d" dans le répertoire /etc/dhcp/. 
    - Sur le serveur résolveur: lancer la commande "named -g" dans le répertoire /etc/bind/.   
    - Sur le serveur SOA: lancer la commande "named -g" dans le répertoire /etc/bind/.

- Voici le schéma représentant l'infrastructure analysée, avec son adressage IP : 
<img width="316" height="250" alt="image" src="https://github.com/user-attachments/assets/a9547615-decf-4c4b-973f-0a40e88a619d" />

- Pour mettre en évidence le bug, ouvrir une console sur le client "direction" et effectuer la commande nslookup soa.woodytoys.lab : cela échoue
- effectuer la commande ping www.woodytoys.lab : cela échoue également


## 2. Collecte des symptômes

- Client(direction) :
  - utilisation de nslookup soa.woodytoys.lab
     - résultat attendu : le resolveur parvient à contacter le serveur DNS
     - résultat obtenu : le resolveur ne parvient pas à contacter le serveur DNS
<img width="307" height="74" alt="image" src="https://github.com/user-attachments/assets/05fb7f8f-7d7b-4966-bb39-96561c777aee" />


- Serveur DNS (SOA) : 
  - utilisation de named -g
     - résultat attendu : le service démarre avec succès
     - résultat obtenu : le service a bien démarré avec succès
<img width="401" height="55" alt="image" src="https://github.com/user-attachments/assets/45b21155-17a8-4a9c-bac0-73b79134973c" />

- Serveur DHCP :
  - utilisation de dhcpd -d 
     - résultat attendu : le service démarre avec succès
     - résultat obtenu : le service a bien démarré avec succès
<img width="392" height="249" alt="image" src="https://github.com/user-attachments/assets/9d3a33cb-0142-485d-8184-03e4b6608374" />


- Serveur resolveur : 
  - utilisation de named -g
     - résultat attendu : le service démarre avec succès
     - résultat obtenu : le service a bien démarré avec succès mais ne parvient pas à atteindre soa.woodytoys.lab
<img width="379" height="261" alt="image" src="https://github.com/user-attachments/assets/dec7a90e-fe0e-4f8f-b6d8-8cfb931fc41b" />

- Wireshark : 
 - résultat attendu : l'échange se fait sans problème
 - résultat obtenu : il y a une erreur de type "Destination unreachable"
<img width="1152" height="150" alt="image" src="https://github.com/user-attachments/assets/e0e5ff9a-731a-42dd-ac1f-ad0d137a2c66" />

- Netstat : 
 - résultat attendu : le Soa écoute bien sur la bonne adresse ip
 - résultat obtenu : le Soa n'écoute pas sur l'adresse ip voulu
<img width="1122" height="276" alt="image" src="https://github.com/user-attachments/assets/e95c999c-da53-435f-8aed-e6175ee797c6" />



  

## 3. Identification et description du problème 

- Le bug est l'incapacité à joindre woodytoys.lab depuis le client "direction".
Sur base des indices récolté, on peut voir que le bug vient du fait que le serveur "résolveur" ne parvient pas à atteindre soa.woodytoys.lab et ne peut donc pas répondre à la demande du client.
Le service dhcp se lance sans encombre, lorsqu'on lance le résolveur, il se lance avec succès mais ne parvient pas à atteindre soa.woodytoys.lab, ce qui confirme que le problème se situe dans le soa.
Lorsqu'on lance le soa, il n'y a pas d'erreur apparente

- On peut donc formuler l'hypothèse que le problème se situe dans les fichiers de configuration du serveur "soa", il doit y avoir une erreur dans l'ip qu'utilise le résolveur  




- Après la formulation de l'hypothèse, on regarde dans les fichiers de configurations du soa:
<img width="397" height="238" alt="image" src="https://github.com/user-attachments/assets/2a89848f-c66a-4ed3-a59f-166a97dcdc06" />

- On peut observer que le listen-on ne contient pas l'adresse ip physique du soa, ce qui nous explique bel et bien pourquoi le résolveur ne parvenait pas à atteindre le Soa.


  

## 4. Proposition de solution 
- Pour réparer le bug, il suffit d'ajouter l'ip physique du soa dans le listen-on de son fichier de configuration

- Pour vérifier que le bug est résolu, on peut taper les commandes nslookup soa.woodytoys.lab et ping www.woodytoys.lab dans le terminal du client "direction"
<img width="383" height="183" alt="image" src="https://github.com/user-attachments/assets/6d46db0f-4ff5-4dfe-a774-82ac46636a10" />

- On voit ici que les ping fonctionnent et que le nslookup également, ce qui montre que le bug est résolu


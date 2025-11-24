# Troubleshooting DNS

- Auteur(s) : Carlier Néo  
- Date : 24/11/25
- Usage des IAGs : 




## 1. Bug Report
 
- Le bug est reproductible en utilisant la simulation GNS3 fournie.  Pour cela : 
    - Démarrer le logiciel GNS3 la VM fournie, en s'assurant que cette dernière dispose d'une connectivité Internet. 
    - Démarrer les deux postes clients et les deux serveurs.  
    - Sur le serveur DHCP : lancer la commande "dhcpd -d" dans le répertoire /etc/dhcp/. 
    - Sur le serveur SOA: lancer la commande "named -g" dans le répertoire /etc/bind/.   

- Voici le schéma représentant l'infrastructure analysée, avec son adressage IP : 
<img width="316" height="250" alt="image" src="https://github.com/user-attachments/assets/a9547615-decf-4c4b-973f-0a40e88a619d" />

- Pour mettre en évidence le bug, ouvrir une console sur le serveur "resolveur" et effectuer la commande nslookup soa.woodytoys.lab : cela échoue

## 2. Collecte des symptômes

- Client(résolveur) :
  - utilisation de nslookup soa.woodytoys.lab
résultat attendu : le résolveur parvient à contacter le serveur DNS
résultat obtenu : le résolveur reçoit une erreur, connection refused
<img width="365" height="176" alt="image" src="https://github.com/user-attachments/assets/4077f201-a78a-450d-978b-d4cfe1f404cb" />

- Serveur DNS (SOA) : 
  - utilisation de named -g
résultat attendu : le service démarre avec succès
résultat obtenu : le service a bien démarré avec succès
<img width="401" height="55" alt="image" src="https://github.com/user-attachments/assets/45b21155-17a8-4a9c-bac0-73b79134973c" />





  

## 3. Identification et description du problème 

Sur base de vos indices, vous devriez à présent arriver à comprendre le problème.  

1. Décrivez et expliquez, sur base d'une synthèse des indices récoltés et des conclusions que vous en avez tiré, une hypothèse expliquant le bug observé. Il doit y avoir un lien clair entre les indices et l'hypothèse.  


Exemple fictif et non technique :  
   * Mon "bug" est la disparition du chocolat de l'armoire à friandise alors qu'il y avait une tablette complète une heure plus tôt.   
   * J'investigue et récolte un indice : mon fils a du chocolat sur le visage
   * Hypothèse : mon fils a mangé le chocolat.  
Ici, le lien entre l'indice observé et l'hypothèse est assez évident. 


2. Votre hypothèse devrait vous indiquer une erreur probable dans les configurations.  Allez à présent vérifier dans les fichiers de configuration si elle est correcte.  

## 4. Proposition de solution 
Une fois le problème identifié, il faut le corriger.  

- Expliquez les changements effectués pour rétablir l'état attendu du système. 
- Validez votre résolution :
  * donnez les commandes à utiliser pour prouver que le bug est résolu. 
  * montrer une preuve (screenshot) que c'est bien le cas


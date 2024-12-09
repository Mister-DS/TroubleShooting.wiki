
# Analyse de traces réseau avec Wireshark

## Traces effectuées
Cette analyse est basée sur une capture réseau réalisée avec Wireshark sur un site Cisco. Les traces contiennent des connexions TCP et des transmissions UDP.

## Analyse des Connexions TCP

### Première connexion identifiée
**Numéro de trame initiale : 7**

- **Ouverture de connexion** : 
  La connexion TCP commence par un échange de trois étapes (3-way handshake). La trame 7 montre la synchronisation initiale (SYN) envoyée depuis la source `162.159.130.234` au port de destination `443`.
  
- **Évolution des numéros de séquence et d'acquittement** : 
  - **Numéro de séquence initial (Seq)** : 2281430786
  - **Numéro d'acquittement initial (Ack)** : 390024911
  - À chaque trame suivante, ces numéros évoluent en fonction de la quantité de données transmises.

- **Fermeture de connexion** : 
  La fermeture suit généralement le schéma FIN, ACK. (Non présente dans cette analyse, car je n'ai pas quitté le site)

- **Options TCP utilisées** : 
  - Taille de fenêtre (`Window Size`) : Variable, indiquant la capacité de réception.

- **Capture illustrée :** 
  ![TCP Screenshot](screenshot-tcp.png)

### Transmission UDP

**Numéro de trame UDP analysée** : 

- **Protocole au-dessus d’UDP** : 
  Exemples fréquents incluent **DNS**, **DHCP** ou **SNMP**, utilisés pour des communications rapides avec une faible surcharge.

- **Champs d’en-tête UDP** : 
  - **Port source et destination** : Identifient les applications communicantes.
  - **Longueur** : Taille totale du paquet UDP, incluant les données.
  - **Checksum** : Validité des données.

- **Pourquoi UDP ?** 
  - Moins de surcharge comparée à TCP.
  - Pas de gestion de connexions ni de retransmissions.

- **Capture illustrée :** 
  ![UDP Screenshot](screenshot-udp.png)

## Perte de paquets et retransmission
**Perte observée** : Pas de photo dans cette capture.

Si une perte de paquet est visible, elle se manifeste par une retransmission de trame TCP avec le même numéro de séquence. Cette retransmission peut être analysée en observant les délais et les réponses du destinataire.

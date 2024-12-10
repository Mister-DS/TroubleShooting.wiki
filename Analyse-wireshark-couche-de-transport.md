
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
  ![image](https://github.com/user-attachments/assets/a8955aba-0b76-4f65-aa80-f102de793ebd)

### Transmission UDP

## Analyse de la trame UDP

### Informations générales sur la trame

- **Taille sur le fil** : 93 octets (744 bits)
- **Taille capturée** : 93 octets
- **Interface** : \Device\NPF...
- **Protocole analysé** : DNS (requête AAAA)

---

### En-tête Ethernet II
- **Source MAC** : `HonHaiPrecis_94:ab:0f (80:2b:f9:94:ab:0f)`
- **Destination MAC** : `MS-NLB-PhysServer-16_18:43 (02:1a:1b:16:18:43)`
- **Type** : IPv6 (0x86dd)

---

### En-tête IPv6
- **Adresse source** : `2a02:2788:11c4:2b3:694b:f502:2afe:d728`
- **Adresse destination** : `2a02:2788:fff0:7::3`
- **Protocole suivant** : UDP

---

### En-tête UDP
- **Port source** : 62165
- **Port destination** : 53 (DNS)
- **Longueur totale** : 39 octets
- **Checksum** : `0xc414` (non vérifié)

Si une perte de paquet est visible, elle se manifeste par une retransmission de trame TCP avec le même numéro de séquence. Cette retransmission peut être analysée en observant les délais et les réponses du destinataire.

```


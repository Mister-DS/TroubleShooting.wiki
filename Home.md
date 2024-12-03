_Dierickx Simon L2 03/12/2024_

# Situation numéro 1 : 

Tout d'abord, j'ai lancé la simulation et ai démarré les serveurs avec les commandes **dhcpd **pour le serveur dhcp et **named **pour le soa et le resolver.

J'ai essayé de faire un ping vers l'adresse 1.1.1.1 qui à fonctionné : 

![image](https://github.com/user-attachments/assets/70b75399-ebed-4332-9112-e2ec32f052cc)

Cependant, le souci est que je ne sais pas depuis mon poste de direction faire un ping vers l'adresse www.google.com. (voir ci-dessous)

![image](https://github.com/user-attachments/assets/f8f764d9-418c-437c-91bd-9f6b21943855)


## Comment j'ai vérifié les erreurs : 

1. j'ai été voir si la direction recevait bien une adresse ip (ifconfig) : 

![image](https://github.com/user-attachments/assets/7f598fa0-962a-4096-b9a5-5ab6fe0dd1a8) 

Comme on peut voir, la direction reçoit bien l'adresse (192.168.0.12 avec le masque 255.255.255.0) ==> Pas le problème !

2. J'ai réitéré la commande ping en essayant de voir les logs SOA et Resolver (**named -g**). 
Comme on peut le voir, le resolveur à une erreur : (allow-query-cache did not match) 

![image](https://github.com/user-attachments/assets/b7a9b9c0-2985-4246-8af4-cdbbd80d33a1)


3. je fais un dig vers le resolver pour voir si l'erreur vient de là : 

![image](https://github.com/user-attachments/assets/dab3d0e7-cc0e-4f54-a2bf-de996220f1dc)

Comme on peut voir, il y a une erreur grâce au REFUSED.

4. J'ai également regardé sur wireshark pour voir d'où venait mon erreur : 

![image](https://github.com/user-attachments/assets/a261289a-4598-416c-a5b4-c480acc9458e)

On peut remarquer que le DNS renvoie une response Refused

Suite à ça, j'ai inspecté le named.conf du resolver et y ai constaté une erreur : 

![image](https://github.com/user-attachments/assets/4474e13e-881e-4855-9da2-64afb473b2a5)

Le souci vient du fait que le named.conf était mal configuré : 

--> Ici l'erreur vient de l'allow-recursion, car son adresse est externe au réseau (192.168.1.0/24) et que nous faisons des demandes en 192.168.0.0 (adresse du réseau) 
Pour corriger cette erreur, il faut donc faire une modification, pour ça j'utilise la commande "nano named.conf" : 

![image](https://github.com/user-attachments/assets/fff3a168-2748-441c-864a-6c33d5b61aab) 

-> Ici, j'ai modifié l'adresse 192.168.1.0 en 192.168.0.0 Et pour finir, j'ai restart le service comme ceci : 

![image](https://github.com/user-attachments/assets/d36ca065-02cc-427a-9b56-c3b2aa7e39fa)

Et comme on peut voir, je peux donc ping vers google.com : 

![image](https://github.com/user-attachments/assets/459af746-25e0-45bb-9942-62f0dde4f536)

Bien sûr, j'ai fait une vérification pour voir si le ping interne fonctionne bien : 

![image](https://github.com/user-attachments/assets/08f9ab0c-b11d-444d-a4db-b3403565bdc8)

Il fonctionne bien !

# Situation 2 : 

Tout d'abord, j'ai lancé la simulation et ai entamé les serveurs avec les commandes **dhcpd **pour le serveur dhcp et **named **pour le soa et le resolver.

J'ai encore essayé mon ping 1.1.1.1 pour voir si tout fonctionnait (tout fonctionne).

![image](https://github.com/user-attachments/assets/d1010e6f-6d05-40b3-8739-9d6cddf2f519)
 
Cependant, le souci est que depuis le poste client, je ne peux pas ping le réseau interne (www.woodytoys.lab) comme vu ci-dessous :  

![image](https://github.com/user-attachments/assets/9bf664c6-d0cf-4130-8163-728feaa5b5a1)

Ou encore ici dans wireshark : 

![image](https://github.com/user-attachments/assets/caea242d-1719-4cdd-9e06-9447c3a41039)

Cela indique une erreur cotée SOA, on va donc vérifier si le processus est bien lancé : 

![image](https://github.com/user-attachments/assets/baf621c3-47e4-40b2-8ce5-11f9ba7a2096)

Comme on peut voir, il est bien actif, regardons du côté du named.conf : 

![image](https://github.com/user-attachments/assets/eb4ed5df-8833-498b-8d8b-6c77481d19ef)

J'essaye donc le ping en ayant les logs afin de déterminer mon erreur : 

![image](https://github.com/user-attachments/assets/1aa084cc-364b-41ae-8bb2-4b702b218fc1)

Ainsi qu'une vérification avec le netstat -nltpu : 

![image](https://github.com/user-attachments/assets/38e1446a-6d31-4a75-9707-9ffb6e17496e)

Les observations : 
- On peut observer que le processus named.conf est écouté sur plusieurs adresses (127.0.0.1, 192.168.0.2 et ::1) 
- Le souci est également que l'adresse 127.0.0.1 est une adresse locale et donc n'écoute que les requêtes provenant de sa machine et non des autres.

Comme on peut voir, il y a une erreur (network unreachable resolving). 
J'essaie donc avec une trace Wireshark pour déterminer l'erreur : (Resolver)

![image](https://github.com/user-attachments/assets/502b6120-8975-4601-8292-713f22249004)

Analyse des logs de la trace :

![image](https://github.com/user-attachments/assets/a3aef41a-778d-4745-88ec-9ccc24d6682e)


* DNS "No such name" (erreur DNS) : 
- Il y a de nombreuses requêtes DNS qui ne renvoient aucune réponse pour le domaine www.woodytoys.lab
- Les erreurs concernent aussi bien les IPV4 (A) que les IPV6 (AAAA)

* ICMP "Destination unreachable" (erreur Réseau) : 
- Les lignes 17 et 18 nous montrent une erreur indiquant que l'adresse 192.168.0.3 a tenté d'atteindre le port 192.168.0.2, mais que celui-ci n'accepte pas de connexion sur ce port. 

* ARP (Address Resolution Protocol) : 
- Plusieurs requêtes sont répétitives telles que "Who has 192.168.0.2 ? Tell 192.168.0.3" pouvant indiquer une absence de réponse de 192.168.0.2 (Erreur de configuration).

Je vais donc vérifier le fichier du SOA (named.conf) : 

![image](https://github.com/user-attachments/assets/1927734c-633a-4a33-bcf3-f26bce3a01c3)


Il me semble qu'il y ait une erreur, le listen-on est configurée que pour une adresse locale qui tourne en boucle, ce qui empêche les clients d'accéder au service DNS, ainsi qu'une erreur au niveau du allow-query.

On peut le voir dans le netstat -lntpu : 

![image](https://github.com/user-attachments/assets/bced31b4-d0c2-454a-a60f-e4eee9b6a6bb)

Les problèmes sont que le Resolver (192.168.0.2) est mal configuré et ne sait pas transmettre correctement au SOA (192.168.0.3).

Le fichier de zone du SOA est soit inaccessible, soit mal configuré et donc entraine des erreurs dans les tentatives de résolutions.

En conclusion, la communication entre le resolver et le SOA n'est pas correcte et donc empêche la résolution des noms de domaines (DNS)

## Solutions : 
— Modifier le listen-on en ajoutant l'adresse du SOA : 

![image](https://github.com/user-attachments/assets/f33b64c0-5226-41d2-b125-db8f0fc4aa9a)

- Modification du allow-query en ajoutant le localhost et supprimant l'adresse : 

![image](https://github.com/user-attachments/assets/5af321c0-3063-41ee-9add-008f2298d793)

- Restart du service avec la commande service named restart

# Situation 3 : 

Tout d'abord, j'ai lancé la simulation et ai entamé les serveurs avec les commandes **dhcpd **pour le serveur dhcp et **named **pour le soa et le resolver.

Tout comme avant je ping 1.1.1.1 pour vérifier le fonctionnement ainsi que vers www.google.com :

![image](https://github.com/user-attachments/assets/acfb123d-bf10-4470-80dc-5da4499775cd)

Comme on peut le voir, il n'y a pas d'erreur. Cependant, le client ne sait pas communiquer avec les réseaux intérieurs : 

![image](https://github.com/user-attachments/assets/cd283dfa-6935-4d83-8a11-637e1be4f191)

On test donc de ping en regardant les logs et on constate une erreur (network unreachable resolving) : 

![image](https://github.com/user-attachments/assets/9c985315-59e5-4eb4-89fe-9825210ed448)

Voici la trace wireshark qui le démontre : 

![image](https://github.com/user-attachments/assets/7234595c-1276-42c8-a444-29e74a0543e6)

* DNS "No such name" : 
- Les requêtes DNS qui sont envoyées par 192.168.0.10 à 192.168.0.2 échoue systématiquement.

* ARP (address Resolution Protocol) : 
- Les erreurs ARP montrent des requêtes répétées telles que : 
"Who has 192.168.0.2? Tell 192.168.0.10"
"Who has 192.168.0.254? Tell 192.168.0.2"
--> Si une machine ne reçoit pas de réponse, ça peut signaler que le périphérique n'existe pas ou est mal configuré. 

On peut donc voir qu'avec la vérification de lancement de processus (ps -A) il est bien actif : 

![image](https://github.com/user-attachments/assets/a22dceb8-f881-4b47-9856-571c97409cdb)

On fait donc un dig pour vérifier si le SOA est bien configuré et il ne renvoie pas d'erreur (NOERROR) : 

![image](https://github.com/user-attachments/assets/a10b5135-33c1-4169-9f42-ac90682605e8)

On essaie donc un dig vers le resolver qui lui ne nous fait pas de cadeau en affichant une erreur (NXDOMAIN) : 

![image](https://github.com/user-attachments/assets/bdc44cde-b6f9-4510-8ad5-71e88dd3da8b)

On vérifie le named.conf dans le SOA qui ne présente pas d'erreur : 

![image](https://github.com/user-attachments/assets/15505904-7c8e-4f02-9db8-17066e7b005a)

Et on vérifie celui du resolveur qui montre un manquement de zone de type forward et par ailleur un fichier de zone asser faible : 

![image](https://github.com/user-attachments/assets/a6ceb04e-1fb0-439e-9397-9a7e25928c2b)


Pour corriger l'erreur, il faut donc ajouter les instructions manquantes pour configurer les zones manquantes et redémarrer le processus.

Les services www mail ne sont pas accessibles.

Comme ceci : 

![image](https://github.com/user-attachments/assets/ff6b79f5-835f-463d-b5dc-444b0afe3fea)

On configure la zone woodytoys.lab

et voici le résultat : 

![image](https://github.com/user-attachments/assets/92b14c32-9a96-4cf1-aabc-3809bf3b0ea0)


Le client peut ping en interne sans problème.






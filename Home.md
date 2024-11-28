# Situation numéro 1 : 

Le souci est que je ne sais pas depuis mon poste de direction faire un ping vers l'adresse www.google.com. (voir ci-dessous)
![image](https://github.com/user-attachments/assets/f8f764d9-418c-437c-91bd-9f6b21943855)


## Comment j'ai vérifié les erreurs : 

1. j'ai été voir si la direction recevait bien une adresse ip (ifconfig) : 

![image](https://github.com/user-attachments/assets/7f598fa0-962a-4096-b9a5-5ab6fe0dd1a8) 

Comme on peut voir, la direction reçoit bien l'adresse (192.168.0.12 avec le masque 255.255.255.0) ==> Pas le problème !

2. je fais un dig vers le resolver pour voir si l'erreur vient de là : 

![image](https://github.com/user-attachments/assets/dab3d0e7-cc0e-4f54-a2bf-de996220f1dc)

Comme on peut voir, il y a une erreur grâce au REFUSED.

3. J'ai également regardé sur wireshark pour voir d'où venait mon erreur : 

![image](https://github.com/user-attachments/assets/a261289a-4598-416c-a5b4-c480acc9458e)

On peut remarquer que le DNS renvoie une response Refused

Suite à ça, j'ai inspecté le named.conf du resolver et y ai constaté une erreur : 

![image](https://github.com/user-attachments/assets/4474e13e-881e-4855-9da2-64afb473b2a5)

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

Le souci est que depuis le poste client, je ne peux pas ping le réseau interne comme vu ci-dessous :  

![image](https://github.com/user-attachments/assets/9bf664c6-d0cf-4130-8163-728feaa5b5a1)



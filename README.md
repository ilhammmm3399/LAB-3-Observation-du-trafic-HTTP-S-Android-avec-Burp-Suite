# LAB-3-Observation-du-trafic-HTTP-S-Android-avec-Burp-Suite

## FICHE DE TRACE — AUDIT DE FLUX MOBILE

### 1. Informations Générales

    Périmètre : Émulateur de labo (Pixel 6 API 36), cible autorisée (neverssl.com).

    Date/Heure : 24 février 2026 à 15h15.

    Configuration Technique :

    * Version Burp : Burp Suite Community Edition v2026.1.5.

    * IP Hôte (<IP_HOTE>) : 172.26.131.79.

    * Port Proxy (<PORT_PROXY>) : 8080.

### 2. Realisation

#### Phase 1 — Préparation de Burp Suite

1. On cree premierement un projet temporaire avec les reglages par defaut.
2. Ensuite, on modifie le Proxy listener poyr passer de 127.0.0.1 a All Interfaces sur le port 8080, pour permettre a l'emulateur de joindre le proxy via l'IP du PC.

<img width="955" height="702" alt="image" src="https://github.com/user-attachments/assets/0198dc90-4be2-409d-a7a1-6827a24bbe27" />

Burp affiche une alerte, parcequ' en ouvrant l'ecoute sur 'All Interfaces', on devient vulnerable. Du coup j'ai utilise le partage de connexion (Hotspot). En laboratoire, l’idéal est un réseau simple et isolé.

<img width="955" height="702" alt="image" src="https://github.com/user-attachments/assets/b856b920-e7bc-41e4-9213-fb1beb5816f4" />

3. Pour autoriser le trafic entrant, on execute la commande:
> sudo firewall-cmd --add-port=8080/tcp


<img width="791" height="87" alt="image" src="https://github.com/user-attachments/assets/db2ceff2-456e-4ab6-98a5-121400a91c69" />

4. On note ensuite l'adresse IP hote avec la commande:
> ip addr show

<img width="1600" height="1539" alt="image" src="https://github.com/user-attachments/assets/5b8aa8e9-95a2-4bea-8d8d-be89fda99a8f" />

* Notre adresse IPv4 locale est 172.26.131.79 .

#### Phase 2 — Configuration de l'Émulateur (La Cible)

1. Pour ce lab, j'ai utilise l'emulateur Pixel 6 (API 36) via Android Studio.
  
2. Configurer le lien avec Burp:

> Settings > Network & Internet > Internet > Proxy (Choisis Manual).

<img width="346" height="752" alt="image" src="https://github.com/user-attachments/assets/0b959be5-d6a4-4001-82ae-05959ddc7818" />

#### Phase 3 — Tests et Analyse de Sécurité

1. Sur le navigateur de l'emulateur, on tape http://neverssl.com pour vérifier l'apparition des requêtes dans l'onglet Proxy > HTTP HIstory de Burp Suite.

<img width="1600" height="1560" alt="image" src="https://github.com/user-attachments/assets/bc8fb398-5302-40b4-b1a8-b5411a604622" />

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/1e84dfa5-d915-4071-ab7a-d5cf9709ff77" />

<img width="3072" height="1496" alt="image" src="https://github.com/user-attachments/assets/2ebec763-5cc8-48eb-ba07-0a3eb459901b" />

* Observation: Le trafic entre l'emulateur et neverssl.com transite en clair. On identifie les paramètres du navigateur (User-Agent : Chrome 133 sur Android 10) et les chemins de fichiers demandés (/, favicon.ico).
* Risques identifies: Un attaquqnt sur le meme reseau (comme nous avec Burp) peut lire les cookies, les donnes de formulaires et meme modifier le contenu de la page avant qu'elle n'arrive sur le telephone. Le serveur révèle sa version précise (Apache/2.4.62), ce qui facilite la recherche d'exploits ciblés. Et on note aussi l'absence de headers comme HSTS ou X-Frame-Options côté client, augmentant le risque d'attaques par détournement de clic ou de downgrade.
* Recommandations Défensives:

    **Minimisation des données :** Ne transmettre que les informations strictement nécessaires dans les Headers (éviter de divulguer la version précise de l'OS ou du navigateur si possible).

    **Sécurisation des cookies :** Appliquer les attributs Secure (pour imposer le HTTPS) et HttpOnly (pour empêcher l'accès via JavaScript) sur tous les cookies de session.

    **Bonnes pratiques Android :** Forcer l'utilisation de networkSecurityConfig pour interdire le trafic en clair (cleartext traffic) au sein de l'application. Implémenter le Certificate Pinning pour garantir que l'application ne communique qu'avec le serveur légitime, même si un certificat CA de labo est installé.

##### 2. Interception active:

* Dans l'onglet Intercept de Burp, on clique sur Intercept is off, qui devient Interecept is on.
* Puis, on rafraichis la page dans le navigateur. La page se charge indefiniment et la requete est bloque.
* Pour manipuler la reponse (ce que le serveur renvoie), click droit > Do intercept > Response to this request > Forward .

<img width="728" height="816" alt="image" src="https://github.com/user-attachments/assets/cf9954a5-8624-4255-98dd-edb1defd4388" />

* On modifie le titre HTML en "Hacked by Ilham", puis on clique sur Forward.

<img width="1600" height="738" alt="image" src="https://github.com/user-attachments/assets/40f04644-961a-457c-b982-b496f575f7a3" />

<img width="350" height="758" alt="image" src="https://github.com/user-attachments/assets/74450436-13be-45d5-a0df-9caa1fa9f2a2" />

Ceci demontre une attaque par injection de contenu, un attaquant peut manipuler les données reçues par l'utilisateur final si le canal n'est pas sécurisé par HTTPS.

#### 3. Gestion du HTTPS (Certificat CA) :

1. On installe manuellement le CA Certificate dans les parametres de securite Android

<img width="350" height="758" alt="image" src="https://github.com/user-attachments/assets/16244044-7107-4b23-b2b9-8cdf833ff30e" /> <img width="350" height="758" alt="image" src="https://github.com/user-attachments/assets/4b0507ad-b444-41bb-ad32-61a4e0a03887" />

* Le certificat CA sert d'autorite de confiance superieur. C'est le seul certificat qui permet de dechiffrer et d'intercepter le traffic HTTPS total du navigateur. Android affiche un avertissement et impose une installation manuelle via les parametres de securite.
* Le certificat Utilisateur/VPN & App sert principalement a l'authentification du client. Il ne permet pas l'interception ou le dechiffrement, mais il est utilise pour se connecter a un VPN d'entreprise.
* Le certificat Wifi est dedie a la couche reseau, il permet de verifier l'identite du point d'acces Wifi avant de s'y connecter pour eviter les AP malveillants.

  
2. Observation du trafic https://google.com 

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/1120c7d7-ba4a-48ae-9204-b268ecd2ae02" />

#### Phase 4: Fin de lab — Nettoyage (hygiène)

1. Arrêt du listener sur Burp

<img width="1600" height="882" alt="image" src="https://github.com/user-attachments/assets/4cfc32ec-6afe-4084-9f42-9259fe7a46d6" />

2. Désactiver le proxy dans l’émulateur

<img width="1210" height="1596" alt="image" src="https://github.com/user-attachments/assets/85d4c147-88fd-4e83-b7fd-702f23517e0b" />

3.fermeture de l'application

<img width="668" height="192" alt="image" src="https://github.com/user-attachments/assets/d8dc4604-18b1-4b49-b259-96a208c3cc47" />

> Le test est reproductible sur tout environnement disposant de Burp Suite et d'un émulateur configuré sur le même sous-réseau local, à condition que le port 8080 soit ouvert dans le firewall hôte.

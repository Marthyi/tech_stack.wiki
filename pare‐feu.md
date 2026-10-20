1. Setup initial

````
# Autoriser SSH uniquement depuis le VPN
sudo ufw allow from X.X.X.X/32 to any port 22 proto tcp

# Bloquer les autres connexions entrantes par défaut
sudo ufw default deny incoming

# Autoriser les connexions sortantes
sudo ufw default allow outgoing

# Activer le pare-feu
sudo ufw enable
````

1. Revue des règles
````
sudo ufw status numbered
````
````
sudo ufw status verbose
````

3. Observer si les règles fonctionnent
````
sudo journalctl -k -f | grep --line-buffered 'UFW'

````

4. tester son pare-feu
````
 nmap -Pn -sT -T4 --top-ports 1000 --stats-every 5s 92.222.23.242

````
Option | Description
-- | --
-v | Mode verbose, affiche davantage d'informations
-vv | Mode encore plus détaillé
--stats-every 5s | Affiche la progression toutes les 5 secondes
-p- | Scanne les 65 535 ports TCP
-Pn | Ignore la découverte préalable de l'hôte
-sT | Scan TCP Connect
-T4 | Accélère le scan en utilisant des temporisations plus agressives.
--top-ports 1000 |Les 1 000 ports les plus courants





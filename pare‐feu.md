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



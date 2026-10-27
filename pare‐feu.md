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
 nmap -Pn -sT -T4 --top-ports 1000 --stats-every 5s XX.XX.XX.XX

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

---
Journaux système
```
sudo journalctl -k --since "1 hour ago" -f -o json | TZ=Europe/Paris jq -r --unbuffered '
  select(.MESSAGE | test("\\[UFW (BLOCK|ALLOW)\\]")) |
  .MESSAGE as $msg |
  (.__REALTIME_TIMESTAMP | tonumber / 1000000 | localtime | strftime("%H:%M:%S")) as $heure |
  (if $msg | contains("[UFW BLOCK]") then
    "\u001b[31mBLOCK\u001b[0m"
  else
    "\u001b[32mALLOW\u001b[0m"
  end) as $action |
  def field($name):
    ($msg | capture("(^| )" + $name + "=(?<value>[^ ]*)").value);
  "\($heure) | \($action) | \u001b[33m\(field("SRC"))\u001b[0m:\(field("SPT")) \t | \t \u001b[96m\(field("DST"))\u001b[0m:\(field("DPT"))"
'
```




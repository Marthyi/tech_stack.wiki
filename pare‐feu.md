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
sudo journalctl -k -f -o short-iso | awk '
BEGIN {
    printf "%-8s %-7s %s\n", "HEURE", "ACTION", "CONNEXION"
    fflush()
}
/\[UFW (BLOCK|ALLOW)\]/ {
    split($1, t, "T")
    heure = substr(t[2], 1, 8)
    action = ($0 ~ /\[UFW BLOCK\]/) ? "BLOCK" : "ALLOW"
    src = dst = spt = dpt = "-"

    n = split($0, fields, " ")
    for (i = 1; i <= n; i++) {
        split(fields[i], kv, "=")
        if (kv[1] == "SRC") src = kv[2]
        if (kv[1] == "DST") dst = kv[2]
        if (kv[1] == "SPT") spt = kv[2]
        if (kv[1] == "DPT") dpt = kv[2]
    }

    color = (action == "BLOCK") ? "\033[31m" : "\033[32m"
    printf "%-8s %s%-7s\033[0m [src]%s:%s -> [dest]%s:%s\n",
        heure, color, action, src, spt, dst, dpt
    fflush()
}'
```




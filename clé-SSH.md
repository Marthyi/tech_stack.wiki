1. Créer la clé SSH (windows - powershell)
```
ssh-keygen -t ed25519 -f "$HOME\.ssh\lablinux" -N '""' -C "$env:USERNAME@$env:COMPUTERNAME"
```

2. [remote] Copier la clé publique dans le fichier
```
sudo nano /home/ubuntu/.ssh/authorized_keys
```

3. Connexion
```
ssh -i "$env:USERPROFILE\.ssh\lablinux" -o IdentitiesOnly=yes  ubuntu@vps-xxxxxx.vps.ovh.net 
```


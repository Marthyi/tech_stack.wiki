



sudo nano /home/ubuntu/.ssh/authorized_keys


ssh-keygen -t ed25519 -f "$HOME\.ssh\lablinux" -N '""' -C "$env:USERNAME@$env:COMPUTERNAME"
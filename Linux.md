 Consulter les logs ssh
```
sudo journalctl -u ssh --since "24 hours ago" | grep "Failed" | less
````
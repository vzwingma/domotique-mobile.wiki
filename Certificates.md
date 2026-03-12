# Commandes pour générer les certificats


### Extraction de la clé publique depuis un site : 

```bash
openssl s_client -servername domatique.xxx.fr -connect https://domatique.xxx.fr:<port> </dev/null | sed -n -e '/-.BEGIN/,/-.END/ p' > httpddomoticzserver.pem
```

### Transformation d'un .pem en .cer
```bash
openssl x509 -in mycert.pem -outform der -out mycert.cer
```


### Calcul du hash de la clé publique 

```bash
 openssl x509 -in httpddomoticzserver.cer -pubkey -noout | openssl pkey -pubin -outform der | openssl dgst -sha256 -binary | openssl enc -base64
```
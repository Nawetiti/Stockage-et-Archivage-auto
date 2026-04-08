# installation d'OwnCloud sous Docker et mise en place d'un script de sauvegarde automatique sur un FTP

## Contexte du TP :
- Installation d'Owncloud sous Docker
- Présentation et test des fonctionnalités présentes 
- Automatisation d'une sauvegarde via script Bash

Installation de Docker :

```
wget https://raw.githubusercontent.com/Nawetiti/Bilan/refs/heads/main/install_docker.sh
chmod +x install_docker.sh
./install_docker.sh

```

Création d'un dossier pour OwnCloud

```
mkdir owncloud-docker-server 
cd owncloud-docker-server
```


Création du docker-compose.yml qu'on trouve depuis https://doc.owncloud.com/server/next/admin_manual/installation/docker/

Création des variables d'environnement 
```
cat << EOF > .env 
OWNCLOUD_VERSION=10.16.1
OWNCLOUD_DOMAIN=IP:Port
OWNCLOUD_TRUSTED_DOMAINS=IP_VM 
ADMIN_USERNAME=admin 
ADMIN_PASSWORD=admin 
HTTP_PORT=8080 
EOF
```


Lancement du conteneur :

```
docker compose up -d
```

Depuis la page User, on peut ajouter un client, on crée un user Client-Win11 puis on s'y connecte.
On peut aussi installer l'application de bureau disponible pour Mac OS, Windows et Linux.

Afin de simplifier la création des utilisateurs, on peut utiliser un LDAP. On peut aussi lier les fichiers avec SharePoint afin de simplifier le partage.


> [!important]
> ### Script de sauvegarde des fichiers OwnCloud vers un FTP externe. 
> 
> Ce script bash automatise la sauvegarde quotidienne des fichiers déposés dans le dossier **TOIP** d'un serveur OwnCloud vers un serveur FTP distant.
> 
> **Il effectue dans l'ordre les opérations suivantes :**
> 
> 1. **Connexion à OwnCloud via WebDAV** pour lister les fichiers présents dans le dossier TOIP et ne retenir que ceux **créés le jour même**, évitant ainsi tout doublon avec les sauvegardes précédentes.
> 2. **Téléchargement** des fichiers du jour dans le répertoire d'archive local (`/TOIP/archive/`), renommés avec l'horodatage au format `sio2-JJ-MM-AAAA_HH:MM:SS`.
> 3. **Compression** de ces fichiers dans une archive `.zip` portant le même horodatage.
> 4. **Transfert FTP** de l'archive compressée vers le répertoire `archive` du serveur FTP distant.
> 
> Si aucun fichier du jour n'est trouvé, le script s'arrête proprement sans rien faire.
> 
> L'ensemble des opérations est **journalisé** dans `/var/log/backup_toip.log`



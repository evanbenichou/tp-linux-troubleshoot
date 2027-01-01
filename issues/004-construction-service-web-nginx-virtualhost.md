---
id: "ISSUE-004"
title: "Mise en ligne du site avec Nginx sur le port 8650"
module: "M05-web-nginx"
type: "build-deployment"
severity: "medium"
status: "closed"
assignee: "Evan BENICHOU (@evanbenichou)"
---

# ISSUE-004 — Mise en ligne du site avec Nginx sur le port 8650

## 1. Problemes constates & Symptomes (Observation / Instrumentation)

- **Contexte** : module M05, site dans `/var/www/tp-6f8699`, port d'equipe 8650
- **Symptome observe** : Nginx est actif, mais tout le monde a le droit `w` sur le dossier et sur la page.

```bash
$ systemctl status nginx --no-pager
     Active: active (running) since Fri 2027-01-01 21:48:13 CET
$ ls -la /var/www/tp-6f8699/
drwxrwxrwx 2 root root 4096 janv.  1 21:47 .
-rw-rw-rw- 1 root root  201 janv.  1 21:47 index.html
```

## 2. Hypotheses & Journal d'investigation (Impasses incluses !)

### H1 — Mettre le dossier du site dans la ligne root

```bash
$ cat /etc/nginx/sites-available/tp-6f8699.conf
    listen 8650;
    root chmod 755;
```

- **Resultat & Conclusion** : Ecartee, j'avais mis la commande a la place du chemin. Corrige avec `root /var/www/tp-6f8699;`.

### H2 — Activer le site avec un lien symbolique

```bash
$ sudo ln -s /etc/nginx/sites-available/tp-6f8699.conf etc/nginx/sites-enabled/tp-6f8699.conf
ln: impossible de créer le lien symbolique 'etc/nginx/sites-enabled/tp-6f8699.conf': Aucun fichier ou dossier de ce nom
```

- **Resultat & Conclusion** : Ecartee, il manquait le `/` devant `etc`. Le lien n'a pas ete cree et la page http://localhost:8650 etait indisponible, alors que `nginx -t` disait "syntax is ok".

### H3 — Meme commande avec le / au debut

```bash
$ sudo ln -s /etc/nginx/sites-available/tp-6f8699.conf /etc/nginx/sites-enabled/tp-6f8699.conf
$ ls -l /etc/nginx/sites-enabled/
tp-6f8699.conf -> /etc/nginx/sites-available/tp-6f8699.conf
```

- **Resultat & Conclusion** : Confirmee, la page s'affiche dans le navigateur.

### H4 — Le check echoue alors que le site marche

```bash
$ curl -I http://localhost:8650
La commande « curl » n'a pas été trouvée
$ ./tp-cli check M05
[FAIL] M05 (3.0 pts)
```

- **Resultat & Conclusion** : `curl` n'etait pas installe. Apres `sudo apt install -y curl`, le check passe.

## 3. Cause racine identifiee (Root Cause Analysis)

Tout le monde aurait pu modifier mon site, car tout le monde avait le droit `w`. Et le site n'etait pas encore active dans Nginx : il fallait un VirtualHost sur le port 8650 et un lien dans `sites-enabled`.

## 4. Solution appliquee & Justification

```bash
sudo apt install -y nginx curl
sudo chmod 755 /var/www/tp-6f8699
sudo chmod 644 /var/www/tp-6f8699/index.html
sudo cp ~/essai/tp-6f8699.conf /etc/nginx/sites-available/
sudo ln -s /etc/nginx/sites-available/tp-6f8699.conf /etc/nginx/sites-enabled/tp-6f8699.conf
sudo nginx -t
sudo systemctl reload nginx
```

```nginx
server {
    listen 8650;
    server_name localhost;
    root /var/www/tp-6f8699;
    index index.html;
}
```

- **Justification technique** : avec 755 et 644, seul le proprietaire peut modifier le site, les autres peuvent seulement le lire.

## 5. Verification & Tests de non-recurrence

```bash
$ ls -la /var/www/tp-6f8699/
drwxr-xr-x 2 root root 4096 janv.  1 21:47 .
-rw-r--r-- 1 root root  201 janv.  1 21:47 index.html
$ curl -I http://localhost:8650
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
$ ./tp-cli check M05
[PASS] M05 (3.0 pts)
```

## 6. Divulgation IA & References (Pandoc)

### Usage de l'IA sur ce ticket

- **Modele utilise** : Claude Opus 5.6
- **Blocage soumis** : comprendre les droits `rwx` et `chmod`, la configuration d'un VirtualHost Nginx, le check en echec
- **Pistes proposees & validation sur VM** : explication des droits, modele de fichier VirtualHost a adapter, indications tres precises sur quoi remplacer, piste de `curl` manquant, redaction et mise en forme de ce ticket a partir de mes captures et de mes reponses. Commandes lancees par moi sur ma VM, puis verifiees avec `curl`, le navigateur et `./tp-cli check M05`.

### References bibliographiques (`references.bib`)

- Aucune documentation externe consultee.

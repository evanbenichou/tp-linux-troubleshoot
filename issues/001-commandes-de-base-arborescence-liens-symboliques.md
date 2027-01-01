---
id: "ISSUE-001"
title: "Liens symboliques casses et fichiers temporaires"
module: "M01-fs-links"
type: "incident"
severity: "low"
status: "closed"
assignee: "Evan BENICHOU (@evanbenichou)"
---

# ISSUE-001 — Liens symboliques casses et fichiers temporaires

## 1. Problemes constates & Symptomes (Observation / Instrumentation)

- **Contexte** : module M01, dossier `/opt/tp-linux/6f8699/m01`
- **Symptome observe** : les 2 liens en rouge sont des erreurs, ils pointent sur des choses qui n'existent pas.

```bash
$ ls -laR /opt/tp-linux/6f8699/m01
lrwxrwxrwx 1 root root   20 déc.  30 21:33 current -> releases/v99-missing
lrwxrwxrwx 1 root root   28 déc.  30 21:33 etc_link -> /nonexistent/legacy/app.conf

/opt/tp-linux/6f8699/m01/staging:
-rw-r--r-- 1 root root   22 déc.  30 21:33 keep.conf
-rw-r--r-- 1 root root   13 déc.  30 21:33 orphan_1.tmp
-rw-r--r-- 1 root root   13 déc.  30 21:33 orphan_2.tmp
```

## 2. Hypotheses & Journal d'investigation (Impasses incluses !)

### H1 — `current` visait la version 1.0 (deprecated)

```bash
$ cat releases/v1/app.conf
VERSION=1.0-deprecated
```

- **Resultat & Conclusion** : Ecartee, `ls` montre que `current` visait `releases/v99-missing`.

### H2 — Il faut pointer vers la version en production

```bash
$ cat releases/v2/app.conf
VERSION=2.0-6f8699
MODE=production
```

- **Resultat & Conclusion** : Confirmee, comme ca il n'y aura pas d'obsolescence.

### Erreurs commises pendant la reparation

- `sudo ln -sfn DESTINATION NOM_DU_LIEN` : modele lance tel quel, faux lien supprime avec `sudo rm NOM_DU_LIEN`
- `sudo ln -sfn releases/v2 c` : nom du lien incomplet, supprime avec `sudo rm c`
- `sudo rm staging/orphan_21.tmp` : faute de frappe, "Aucun fichier ou dossier de ce nom"

## 3. Cause racine identifiee (Root Cause Analysis)

Les 2 liens ne marchaient pas car ils pointaient sur des choses qui n'existent pas.

## 4. Solution appliquee & Justification

```bash
sudo ln -sfn releases/v2 current
sudo ln -sfn releases/v2/app.conf etc_link
sudo rm staging/orphan_1.tmp
sudo rm staging/orphan_2.tmp
```

- **Justification technique** : current pointe vers la version en production, car comme ca il n'y aura pas d'obsolescence. etc_link pointe vers la version 2. Dans staging, on garde keep.conf.

## 5. Verification & Tests de non-recurrence

Il n'y avait plus de rouge, donc aucune erreur.

```bash
$ ls -l
lrwxrwxrwx 1 root root   11 déc.  30 22:13 current -> releases/v2
lrwxrwxrwx 1 root root   20 déc.  30 22:15 etc_link -> releases/v2/app.conf
$ ls -l staging
-rw-r--r-- 1 root root 22 déc.  30 21:33 keep.conf
$ ./tp-cli check M01
[PASS] M01 (1.5 pts)
```
# Apres redemarrage de la VM, le 1er janvier 2027
$ ./tp-cli check M01
[PASS] M01 (1.5 pts)

## 6. Divulgation IA & References (Pandoc)

### Usage de l'IA sur ce ticket

- **Modele utilise** : Claude Opus 5.6
- **Blocage soumis** : comprendre les liens casses et la syntaxe de `ln`
- **Pistes proposees & validation sur VM** : explication de `ls`, `ln` et `rm`, exemple d'entrainement, indices tres guides pour les commandes, correction de mes erreurs, mise en forme de ce ticket a partir de mes reponses. Commandes lancees par moi sur ma VM, puis verifiees avec `ls -l` et `./tp-cli check M01`.

### References bibliographiques (`references.bib`)

- Aucune documentation externe consultee.

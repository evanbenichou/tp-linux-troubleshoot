---
id: "ISSUE-002"
title: "Classement des serveurs en erreur avec des pipes"
module: "M02-pipes-vars"
type: "automation"
severity: "medium"
status: "closed"
assignee: "Evan BENICHOU (@evanbenichou)"
---

# ISSUE-002 — Classement des serveurs en erreur avec des pipes

## 1. Problemes constates & Symptomes (Observation / Instrumentation)

- **Contexte** : module M02, journal `/opt/tp-linux/6f8699/m02/raw_events.log`
- **Symptome observe** : il y a plusieurs serveurs qui ont un different nom de code et qui n'ont pas le meme message (timeout, crash, missing).

```bash
$ head -n 15 /opt/tp-linux/6f8699/m02/raw_events.log
2026-12-10T10:01:00Z LEVEL=ERROR HOST=srv-alpha-6f CODE=E503 TAG=6f8699 msg="timeout"
2026-12-10T11:01:00Z LEVEL=ERROR HOST=srv-beta-86 CODE=E500 TAG=6f8699 msg="crash"
2026-12-10T12:01:00Z LEVEL=ERROR HOST=srv-gamma-99 CODE=E404 TAG=6f8699 msg="missing"
2026-12-10T13:01:00Z LEVEL=INFO  HOST=srv-alpha-6f CODE=OK   TAG=6f8699 msg="health"
(extrait)
```

## 2. Hypotheses & Journal d'investigation (Impasses incluses !)

### H1 — Reprendre la commande d'entrainement sur le vrai journal

```bash
$ grep "TYPE=VENTE" /opt/tp-linux/6f8699/m02/raw_events.log | awk '{print $3}' | sort | uniq -c | sort -rn
```

- **Resultat & Conclusion** : Ecartee, aucun resultat, car ce texte n'existe pas dans le journal.

### H2 — Chercher une ligne entiere, sans guillemets

```bash
$ grep 2026-12-10T12:03:00Z LEVEL=ERROR HOST=srv-gamma-99 /opt/tp-linux/6f8699/m02/raw_events.log | awk '{print $3}' | sort | uniq -c | sort -rn
grep: LEVEL=ERROR: Aucun fichier ou dossier de ce nom
grep: HOST=srv-gamma-99: Aucun fichier ou dossier de ce nom
      1 HOST=srv-gamma-99
```

- **Resultat & Conclusion** : Ecartee, une seule ligne trouvee car la date est unique, et `grep` prend les mots suivants pour des fichiers.

### H3 — Chercher seulement LEVEL=ERROR

```bash
$ grep LEVEL=ERROR /opt/tp-linux/6f8699/m02/raw_events.log | awk '{print $3}' | sort | uniq -c | sort -rn
      7 HOST=srv-alpha-6f
      4 HOST=srv-beta-86
      3 HOST=srv-gamma-99
```

- **Resultat & Conclusion** : Confirmee, le serveur qui a le plus d'erreurs, c'est le alpha.

### Autre erreur commise

- `TOTAL_ERRORS=$(grep -c "TYPE=VENTE" ...)` : resultat 0, j'avais oublie de remplacer le texte cherche.

## 3. Cause racine identifiee (Root Cause Analysis)

Il y a plusieurs serveurs dans le meme journal. La difference, c'est qu'il y en a un, c'est ERROR, et l'autre, c'est INFO.

## 4. Solution appliquee & Justification

```bash
grep LEVEL=ERROR /opt/tp-linux/6f8699/m02/raw_events.log | awk '{print $3}' | sort | uniq -c | sort -rn | sudo tee /opt/tp-linux/6f8699/m02/top_errors.txt
TOTAL_ERRORS=$(grep -c "LEVEL=ERROR" /opt/tp-linux/6f8699/m02/raw_events.log)
TOP_HOST=$(head -n 1 /opt/tp-linux/6f8699/m02/top_errors.txt | cut -d= -f2)
echo "TOTAL_ERRORS=$TOTAL_ERRORS" | sudo tee /opt/tp-linux/6f8699/m02/summary.env
echo "TOP_HOST=$TOP_HOST" | sudo tee -a /opt/tp-linux/6f8699/m02/summary.env
echo "TEAM_TAG=6f8699" | sudo tee -a /opt/tp-linux/6f8699/m02/summary.env
```

- **Justification technique** : la ligne INFO est juste, ce n'est pas une erreur, donc on cherche seulement LEVEL=ERROR.

## 5. Verification & Tests de non-recurrence

On sait que 14 c'est bon, car on a le total de 7 plus 4 plus 3.

```bash
$ cat /opt/tp-linux/6f8699/m02/summary.env
TOTAL_ERRORS=14
TOP_HOST=srv-alpha-6f
TEAM_TAG=6f8699
$ ./tp-cli check M02
[PASS] M02 (3.0 pts)
```

## 6. Divulgation IA & References (Pandoc)

### Usage de l'IA sur ce ticket

- **Modele utilise** : Claude Opus 5.6
- **Blocage soumis** : comprendre `grep`, `awk`, les pipes, les variables et `$(...)`
- **Pistes proposees & validation sur VM** : exemple d'entrainement avec un faux fichier de ventes, indications tres precises sur quoi remplacer dans les commandes, correction de mes erreurs, mise en forme de ce ticket a partir de mes reponses. Commandes lancees par moi sur ma VM, puis verifiees avec `cat` et `./tp-cli check M02`.

### References bibliographiques (`references.bib`)

- Aucune documentation externe consultee.

---
id: "ISSUE-003"
title: "Processus runaway qui s'emballe"
module: "M03-processes"
type: "performance"
severity: "medium"
status: "closed"
assignee: "Evan BENICHOU (@evanbenichou)"
---

# ISSUE-003 — Processus runaway qui s'emballe

## 1. Problemes constates & Symptomes (Observation / Instrumentation)

- **Contexte** : module M03, dossier `/opt/tp-linux/6f8699/m03`
- **Symptome observe** : entre mes 2 `tail`, rien n'a change a part l'heure. Ce sont donc de nouvelles lignes, une toutes les 2 secondes.

```bash
$ ps aux | grep 6f8699
evanben+    2418  0.0  0.0  50208  3372 pts/0    S    21:30   0:00 bash /opt/tp-linux/6f8699/m03/runaway_6f8699.sh /opt/tp-linux/6f8699/m03/runaway.log
evanben+    2426  0.0  0.0  50208  3352 pts/0    S    21:30   0:00 bash /opt/tp-linux/6f8699/m03/worker_keep_6f8699.sh
$ tail -n 5 /opt/tp-linux/6f8699/m03/runaway.log
20:31:19 [RUNAWAY] busy tick
20:31:21 [RUNAWAY] busy tick
20:31:23 [RUNAWAY] busy tick
20:31:25 [RUNAWAY] busy tick
20:31:27 [RUNAWAY] busy tick
```

## 2. Hypotheses & Journal d'investigation (Impasses incluses !)

### H1 — Les 2 programmes sont runaway et busy tick

```bash
$ ps aux | grep 6f8699
```

- **Resultat & Conclusion** : Ecartee, `busy tick` est seulement le message ecrit par runaway. Le 2e programme est `worker_keep`.

### H2 — C'est le 2418 (runaway) qu'il faut arreter

```bash
$ tail -n 5 /opt/tp-linux/6f8699/m03/runaway.log
20:31:37 [RUNAWAY] busy tick
20:31:39 [RUNAWAY] busy tick
20:31:41 [RUNAWAY] busy tick
20:31:43 [RUNAWAY] busy tick
20:31:45 [RUNAWAY] busy tick
```

- **Resultat & Conclusion** : Confirmee, c'est celui qui s'emballe. Le 2426 (worker_keep) doit continuer.

### Entrainement avant de toucher au vrai processus

```bash
$ sleep 300 &
[1] 2923
$ kill 2923
[1]+  Complété              sleep 300
```

## 3. Cause racine identifiee (Root Cause Analysis)

Le 2418 (runaway), c'est celui qui s'emballe : il ecrit dans `runaway.log` toutes les 2 secondes, sans s'arreter.

## 4. Solution appliquee & Justification

```bash
kill 2418
echo "PID=2418 SIGNAL=SIGTERM" | sudo tee /opt/tp-linux/6f8699/m03/postmortem.txt
```

- **Justification technique** : j'ai arrete le 2418, car c'est celui qui s'emballe. `kill` envoie SIGTERM par defaut, SIGKILL n'a pas ete necessaire.

## 5. Verification & Tests de non-recurrence

Le probleme est regle, car l'heure est restee la meme, 20h36 et 18 secondes.

```bash
$ ps aux | grep 6f8699
evanben+    2426  0.0  0.0  50208  3356 pts/0    S    21:30   0:00 bash /opt/tp-linux/6f8699/m03/worker_keep_6f8699.sh
$ tail -n 2 /opt/tp-linux/6f8699/m03/runaway.log
20:36:16 [RUNAWAY] busy tick
20:36:18 [RUNAWAY] busy tick
$ cat /opt/tp-linux/6f8699/m03/postmortem.txt
PID=2418 SIGNAL=SIGTERM
$ ./tp-cli check M03
[PASS] M03 (3.0 pts)
```

## 6. Divulgation IA & References (Pandoc)

### Usage de l'IA sur ce ticket

- **Modele utilise** : Claude Opus 5.6
- **Blocage soumis** : lire `ps aux`, trouver le PID, comprendre `kill` et les signaux
- **Pistes proposees & validation sur VM** : explication des colonnes de `ps`, exemple d'entrainement avec `sleep`, indications tres precises sur quoi remplacer dans les commandes, mise en forme de ce ticket a partir de mes reponses. Commandes lancees par moi sur ma VM, puis verifiees avec `ps`, `tail` et `./tp-cli check M03`.

### References bibliographiques (`references.bib`)

- Aucune documentation externe consultee.

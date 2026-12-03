# Jeu du code secret

Jeu Java en console : le joueur dispose de dix essais pour deviner un code aléatoire de quatre chiffres. Les indices indiquent les chiffres bien placés, mal placés ou absents.

## Jouer

Avec un JDK 8 ou plus récent, depuis la racine du dépôt :

```bash
javac -encoding UTF-8 -d out src/fr/ex/java/Main.java
java -cp out fr.ex.java.Main
```

Saisir quatre chiffres, sans espaces, à chaque essai. Après la proposition, le jeu affiche les indices et une version masquée du code ; seuls les chiffres bien placés dans l’essai courant sont révélés. Après dix échecs, le programme affiche le code recherché.

La validation de la saisie, le tirage du code et les indices sont dans [Main.java](src/fr/ex/java/Main.java), sans dépendance externe.

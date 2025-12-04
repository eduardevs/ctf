# CTF Writeup - Stéganographie

## Challenge

Ce challenge de stéganographie nous demande de trouver un flag caché dans une image.

![Challenge Image](challenge.png)

## Solution

Après avoir analysé l'image avec `binwalk` et d'autres outils Linux comme `strings`, `hexdump` et `file`, un zoom et un passage visuel minutieux de l'image ont permis de découvrir des lettres rouges cachées en bas de l'image qui forment le flag.

## Flag trouvé

![Flag Found](flag-found.png)

**FLAG**{SPACE_1S_TH3_F1N4L_FR0NT13R}
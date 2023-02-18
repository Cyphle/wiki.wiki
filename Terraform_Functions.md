# Quelques fonctions utiles

* format(<format>, ...<args>): formate les <args> selon le <format>
* tempaltefile(<path>, <vars>): lit le <path> et affiche le rendu et utilise <vars> pour remplacer les placeholders ${...}
    * Attention le path est relatif par rapport au dossier courant
    * Pour les chemins relatifs, des helpers existent
        * path.module: chemin du filesystem du module où l'expression est définie
        * path.root: chemin du filesystem du root module
        * path.cwd: chemin du filesystem du dossier courant
* Array lookup syntax pour récupérer un élément d'une liste
```
ARRAY[<INDEX>]
```
* Array length
```
length(<ARRAY>)
```
* upper(<VALUE>)
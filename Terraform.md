# Terraform

Créé et distribué par Hashicorp

Installation : https://developer.hashicorp.com/terraform/downloads

## Notes

* Modules are used to reuse Terraform code
* Terraform chercher les fichiers .tf dans le dossier courant. Du coup, attention aux resources déclarées dans des dossiers différents
* Attention les noms utilisés pour les resources et autres sont unique par compte AWS. Si un même nom est utilisé dans plusieurs scripts une erreur sera lancée (les paramètres 'name =')
* Pour les chemins relatifs, des helpers existent
    * path.module: chemin du filesystem du module où l'expression est définie
    * path.root: chemin du filesystem du root module
    * path.cwd: chemin du filesystem du dossier courant

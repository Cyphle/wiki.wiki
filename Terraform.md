# Terraform

Créé et distribué par Hashicorp

Installation : https://developer.hashicorp.com/terraform/downloads

## Notes

* Modules are used to reuse Terraform code
* Terraform chercher les fichiers .tf dans le dossier courant. Du coup, attention aux resources déclarées dans des dossiers différents
* Attention les noms utilisés pour les resources et autres sont unique par compte AWS. Si un même nom est utilisé dans plusieurs scripts une erreur sera lancée (les paramètres 'name =')
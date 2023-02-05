# Terraform

Créé et distribué par Hashicorp

Installation : https://developer.hashicorp.com/terraform/downloads

## Commandes

``` terraform init ```
Initialise le projet avec les informations du provider utilisé dans les scripts

``` terraform plan ```
Lance un dry-run des scripts

``` terraform apply ```
Applique les scripts

``` terraform graph ```
Display dependency graph of deployment

``` terraform destroy ```
Clean up everything in the script

# Notes

Les fichiers .tfstate conservent l'état courant des infras gérées par Terraform. Afin de travailler en équipe et qu'il n'y ait pas de conflits avec les states, il faut paramétrer un backend Terraform partagé où sont stockés les états.
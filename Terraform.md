# Terraform

Créé et distribué par Hashicorp

Installation : https://developer.hashicorp.com/terraform/downloads

## Commandes

### Terraform init
``` terraform init ```
* Initialise le projet avec les informations du provider utilisé dans les scripts
* Paramètres
    * -backend-config=<file>: permet de passer une configuration partielle de backend
* La configuration des backends ne permet pas l'utilisation de variables. Solution
    * Utiliser des partial configurations
    * Ne pas mettre certains paramètres et les passer via -backend-config command line arguments when calling terraform init
    * Exemple
        - backend.hcl
        ```
        bucket = "s3_bucket_name"
        region = "aws_region"
        dynamodb_table = "table_name"
        encrypt = true
        ```
        - Then use terraform init -backend-config=backend.hcl
    * Une autre solution est d'utiliser Terragrunt

### Terraform plan
``` terraform plan ```
* Lance un dry-run des scripts

### Terraform apply
``` terraform apply ```
* Applique les scripts

### Terraform graph
``` terraform graph ```
* Display dependency graph of deployment

### Terraform destroy
``` terraform destroy ```
* Clean up everything in the script

### Terraform workspace
``` terraform workspace ```
* Permet de basculer entre workspaces

``` terraform workspace show ```
* Permet de voir le workspace courant

``` terraform workspace new <workspace_name> ```
* Créer un workspace

``` terraform workspace list ```
* Liste les workspaces

``` terraform workspace select <workspace_name> ```
* Bascule sur le workspace workspace_name

### Terraform console
``` terraform console ```
* Permet de tester des fonction
* Récupérer l'état des infra
* En lecture seule

## State

* Les fichiers .tfstate conservent l'état courant des infras gérées par Terraform. 
* Afin de travailler en équipe et qu'il n'y ait pas de conflits avec les states, il faut paramétrer un backend Terraform partagé où sont stockés les états.

## Isolation

* Il faut pouvoir isoler la configuration des différents environnements.

### Workspaces

* Via workspaces: pour des tests rapides et isolées avec la même configuration
* Permet de gérer des états différents par workspace.
* Par défaut, travaille avec le workspace "default"
* Cela va créer des fichiers tfstate différents par workspace

### File layout

* Via file layout: pour de la prod. Séparation forte envtre environnements

## Data sources

* Les data sources permettent de récupérer des informations d'AWS
```
data "aws_vpc" "default_vpc" {
  default = true
}

data "aws_subnets" "subnets_in_default_vpc" {
  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.default_vpc.id]
  }
}
```

## Remote state

* Permet de récupérer les state files d'autres Terraform
```
data "terraform_remote_state" "dbcredentials" {
  backend = "s3"

  config = {
    buckuet = <bucket_name>
    key = "stage-data-stores/mysql/terraform.tfstate"
    region = "eu-west-3"
   }
}
```

## Environment variables

* Pour passer des variables d'environnement à un script Terraform, il faut prefix le nom de la variable par TF_VAR_<nom_de_la_variable_terraform>

## Quelques fonctions utiles

* format(<format>, ...<args>): formate les <args> selon le <format>
* tempaltefile(<path>, <vars>): lit le <path> et affiche le rendu et utilise <vars> pour remplacer les placeholders ${...}

## Notes

* Modules are used to reuse Terraform code
* Terraform chercher les fichiers .tf dans le dossier courant. Du coup, attention aux resources déclarées dans des dossiers différents
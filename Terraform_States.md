# State

* Les fichiers .tfstate conservent l'état courant des infras gérées par Terraform. 
* Afin de travailler en équipe et qu'il n'y ait pas de conflits avec les states, il faut paramétrer un backend Terraform partagé où sont stockés les états.

# Remote state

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

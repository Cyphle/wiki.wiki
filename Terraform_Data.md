# Les sources de data

## Les variables
Exemple de variable
```
variable "db_username" {
  description = "Username of database"
  type        = string
  sensitive   = true
}
```
* Pour utiliser
```
var.<NAME>
```
* Il est possible de définir une default value
* Si pas de défault value, il faut passer la valeur à l'entrée du script
* Ce sont des inputs

## Outputs

* Permet d'exporter des variables de scripts et de les réutiliser ailleurs
* Permet d'afficher dans la console
* Example
```
output "port" {
  value = aws_db_instance.sqldb.port
  description = "The port the database is listening on"
}
```

## Locals

* Il s'agit de variables locales
```
locals {
  VARS...
}
```
* Pour utiliser
```
local.<NAME>
```

## Data sources

* Les data sources permettent de récupérer des informations d'AWS et d'appliquer des opérations dessus (filtrage, paramétrage, ...)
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

## Environment variables

* Pour passer des variables d'environnement à un script Terraform, il faut prefix le nom de la variable par TF_VAR_<nom_de_la_variable_terraform>

## Template string

* Il est possible d'utiliser "${...}
# Terraform conditionals

## Loops

### count
* All resources have the parameter count to tell how many times to create resource
```
variable "user_names" {
  description = "Create IAM useres with these names"
  type        = list(string)
  default     = ["neo", "trinity", "morpheus"]
}

resource "aws_iam_user" "example" {
  count = length(var.user_names)
  name  = var.user_names[count.index]
}
```
* La resource IAM user est maintenant une liste de ressource car créée avec count. Pour y faire référence, il faut accéder à l'index ou * pour toutes
```
<PROVIDER>_<TYPE>.<NAME>[INDEX].ATTRIBUTE
```
* Count parameter peut être utilisé lors d'import de modules
* Ne peut pas être utilisé pour les inline blocks
* Terraform identifie les resources par leur index donc si un élément est supprimé, les resources seront shiftées et la resource supprimée sera la dernière avec chaque élément n+1 remplaçant n avec n l'index du supprimé. Comme pour Terraform les resources sont immutables, elles seront toutes supprimées à partir de n et recréées

### for_each

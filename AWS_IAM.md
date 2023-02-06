# What is IAM

IAM est le gestionnaire d'identité d'AWS.

Il permet de gérer
* Users
* Groupes
* Security policies
* Roles (users et applications)

# Notes
* Ne pas utiliser le root account. Préférer des comptes users
* Privilégier les habilitations sur les groupes
* Roles are used for applications to use other applications
* Not recommanded to use inline policies
* To test policies : 
	* use AWS policy simulator
	* Use the CLI : --dry-run on some commands (ex : aws ec2 run-instances --dry-run --image-id ami-ID --instance-type t2.micro) to decode authorization errors use STS aws decode or add DecodeAuthorizationMessages permission in STS or sts decode-authorization-message command
* STS : Security Token Service
	* Allow to generate temporary tokens to access resources
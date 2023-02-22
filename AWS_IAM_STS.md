# What is IAM & STS ?

* IAM est le gestionnaire d'identité d'AWS.
* STS is Security Token Service

# IAM
* Il permet de gérer
	* Users
	* Groupes
	* Security policies
	* Roles (users et applications)
* Ne pas utiliser le root account. Préférer des comptes users
* Privilégier les habilitations sur les groupes
* Roles are used for applications to use other applications
* Not recommanded to use inline policies
* To test policies : 
	* use AWS policy simulator
	* Use the CLI : --dry-run on some commands (ex : aws ec2 run-instances --dry-run --image-id ami-ID --instance-type t2.micro) to decode authorization errors use STS aws decode or add DecodeAuthorizationMessages permission in STS or sts decode-authorization-message command

# STS
* STS : Security Token Service
	* Allow to generate temporary tokens to access resources
* Allows to grant limited and temporary access to AWS resources (up to 1 hour)
* AssumeRole: assume role within your account or cross account
	* Define an IAM role within an account
	* Define which principals can access IAM role
	* Use STS to retrieve credentials and impersonate IAM role
	* Temporary credentials can be valid between 15min to 1hou
* AssumeRoleWithSAML: return credentials for users logged with SAML
* AssumeRoleWithWebIdentity: return creds for users logged wit an IDP like Cognito Identity Pools
* GetSessionToken: for MFA
	* Need appropriate IAM policy using IAM conditions
	* aws:MultiFactorAuthPresent:true in policies is needed
	* Has access id, secret key, session token, expiration date
* GetFederationToken: obtain temporary creds for federated user
* GetCallerIdentity: return details about IAM user or role used in API call
* DecodeAuthorizationMessage: decode error message when an AWS API is denied

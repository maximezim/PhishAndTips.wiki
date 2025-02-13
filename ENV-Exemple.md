```env
######################################################
# ********* Identifiants d'Authentification **********
######################################################

# Requis: Utilisateur et mot de passe de la base de données d'authentification
AUTH_PG_USER= #postgres
AUTH_PG_PASSWORD= #password

# Optionnel: Email et mot de passe pour le compte Administrateur par défaut, par défaut admin@example.com:password
# NOTE: Vous serez obligé de changer le mot de passe après la 1ère connexion
DEFAULT_ADMIN_EMAIL= #admin@example.com
DEFAULT_ADMIN_PASSWORD= #password

# Optionnel: Liste des domaines email autorisés pour l'inscription des utilisateurs, séparés par des virgules
ALLOWED_EMAIL_DOMAINS= #example.com,mail.com

#################################################### 
# ******** Identifiants de la BDD Formation ********
####################################################

# Requis: Utilisateur et mot de passe de la base de données Formation
FORMATION_PG_USER= #postgres
FORMATION_PG_PASSWORD= #password

##################################################
# ******** Configuration du Serveur SMTP *********
##################################################

# Requis: Nom d'utilisateur et mot de passe SMTP
SMTP_MAIL_USERNAME= #sender@example.com
SMTP_MAIL_PASSWORD= #1234

# Optionnel: Hôte SMTP, si non fourni, mailserver sera utilisé
SMTP_HOST= #mailserver

# Optionnel: Port SMTP, si non fourni, 25 sera utilisé
SMTP_PORT= #25

# Optionnel: Adresse email d'expédition, si non fournie, sender@example.com sera utilisée
SMTP_FROM= #sender@example.com

# Optionnel: Activer TLS, si non fourni, false sera utilisé
SMTP_ENABLE_TLS= #false

##################################################
# *************** Configuration S3 ***************
##################################################

# Requis: Clé d'accès et clé secrète
S3_ACCESS_KEY= #accesskey
S3_SECRET_KEY= #supersecretkey

# Optionnel: Point de terminaison externe, si non fourni, S3 local sera utilisé
S3_ENDPOINT=

# Optionnel: Bucket, si non fourni, S3 local 'assets' sera utilisé
S3_BUCKET=

##################################################
# ************ Configuration GoPhish *************
##################################################

# Requis: Clé API GoPhish
GOPHISH_API_KEY= #supersecretapikey

# Requis: TRUE si TLS désactivé, sinon FALSE (ATTENTION: Sensible à la casse)
IGNORE_TLS_ERRORS= #TRUE

##################################################
# *********** Configuration du Proxy *************
##################################################

# Optionnel: Définit `client_max_body_size` en MB, par défaut 500
MAX_UPLOAD_SIZE_MB= #500
```
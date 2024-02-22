These are the required parameters necessary for the config.sh file on Dev and Prod in order to properly run and connect to the necessary resources. 

```
#!/bin/bash

# Set up secret key for OAuth
export GOOGLE_SECRET_KEY=
export GLOBUS_SECRET_KEY=

# set up DB
export DB_NAME=
export DB_URI=

# Set up the production server https settings 
export SITE_URL=
export SECURE_SSL_REDIRECT=
export ACCOUNT_DEFAULT_HTTP_PROTOCOL=
export S3_STATIC_FILES=
export S3_FILE_DOWNLOADS=

export AMPLICON_ENV=
export AMPLICON_ENV_PORT=
export CAPER_ROOT=

export ACCOUNT_AUTHENTICATED_LOGIN_REDIRECTS=

export EMAIL_HOST_USER=
export EMAIL_HOST_PASSWORD=

# Set up mailjet email settings 
export MAILJET_API=
export MAILJET_SECRETKEY=
export MAILJET_EMAIL=

# Django admin login
export ADMIN_USER=
export ADMIN_PASSWORD=

# in case this tries to start again for some reason
#sudo ufw disable
```
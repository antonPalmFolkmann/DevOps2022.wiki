# Production

Notes on the guide
- Anything enclosed by \<ALL CAPS\> means that you should replace it with your own value. For example, \<YOUR GROUP\> becomes Devopps

## Preliminary Set-up

Bootstrapping the production environment requires preliminary setup of:

1. SSH keys for production
2. Environment variables in a `.env` file
3. Secrets for the bootstrap script in a `secrets` file

### Generate SSH Keys

From the root of the repository execute the command:

```bash
mkdir ssh_key && ssh-keygen -t rsa -b 4096 -q -N '' -f ./ssh_key/terraform
```

### Populate the `.env` File

The contents of the `.env` file should be:

```
POSTGRES_PASSWORD=<ANY SECURE PASSWORD HERE>
COOKIE_PASSWORD=<ANY SECURE PASSWORD HERE>
```

The contents of the `secrets` file should be:
```
export TF_VAR_do_token=<YOUR DO API TOKEN HERE, TALK TO THE DIGITAL OCEAN ACCOUNT OWNER IF YOU DON'T HAVE ONE>
export SPACE_NAME=<FOLLOW GUIDE>
export STATE_FILE=<FOLLOW GUIDE>
export AWS_ACCESS_KEY_ID=<FOLLOW GUIDE>
export AWS_SECRET_ACCESS_KEY=<FOLLOW GUIDE>
```

You can follow [this](https://github.com/itu-devops/itu-minitwit-docker-swarm-teraform#setup-secrets-environment-variables-file) guide for many of the values above.
Skip the part about acquiring a Digital Ocean API key and use the one you should already have.

## Bootstrapping a Production Environment

To bootstrap a new production environment run the following command from the root of the repository:
```sh
make prod
```

To remove the existing production environment run the following command from the root of the repository:
```sh
make destroy-prod
```

# CI/CD Pipeline

![image](https://user-images.githubusercontent.com/74768013/156901248-08222ff1-5420-4f91-8756-07b5c962903a.png)
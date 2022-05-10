A legend of sorts:
- Anything enclosed by \<ALL CAPS\> means that you should replace it with your own value. For example, \<YOUR GROUP\> becomes Devopps

# Developer Environment

## Preliminary Set-up

Provisioning Production environments requires preliminary setup of the `doctl` CLI tool

### Install `doctl`

The API key should be provided by the digital ocean account owner.

[Download, install, and configure the CLI for digital ocean](https://docs.digitalocean.com/reference/doctl/how-to/install/)

## Add Public SSH Key to Digital Ocean Account

```sh
doctl compute ssh-key import --public-key-file </PATH/TO/PUBLIC-KEY-FILE.pub> <meaningful-name>
```

Verify that it was added by observing the output of:

```sh
doctl compute ssh-key list
```

## Provision a Digital Ocean Droplet

From the root of the repository run:

```
./src/scripts/digital_ocean/droplet-up.sh <UNIQUE DROPLET NAME>
```

## Destroy a Digital Ocean Droplet

From the root of the repository run:

```
./src/scripts/digital_ocean/droplet-down.sh <THE TARGET DROPLET'S NAME>
```

# Production Environment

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

Add the contents of the private key to GitHub secrets as `PROD_KEY`.

### Populate the `.env` and `secrts` Files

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

## Creating a new Production Environment

First bootstrap a new production environment by running the following command from the root of the repository:

```sh
make prod
```

Observe the `production IP` that is reported by the bootstrap script and add to to GitHub secrets as `PROD_HOST`.
You should set the `PROD_USER` secret to `root`.

To remove the existing production environment run the following command from the root of the repository:
```sh
make destroy-prod
```

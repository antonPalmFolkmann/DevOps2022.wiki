# Initial Set-up

It is necessary to do this only once.

## Install `doctl`

The API key should be provided by the digital ocean account owner.

[Download, install, and configure the CLI for digital ocean](https://docs.digitalocean.com/reference/doctl/how-to/install/)

## Add Public SSH Key to Digital Ocean Account

```sh
doctl compute ssh-key import --public-key-file </path/to/public-key-file.pub> <meaningful-name>
```

Verify that it was added by observing the output of:

```sh
doctl compute ssh-key list
```
# Provisioning a New Droplet Instance

Assuming that you are in the root of the repo:

```sh
src/scripts/droplet-up <meaningful-name>
```

# Destroying an Existing Droplet Instance

Assuming that you are in the root of the repo:

```sh
src/script/droplet-down <meaningful-name>
```

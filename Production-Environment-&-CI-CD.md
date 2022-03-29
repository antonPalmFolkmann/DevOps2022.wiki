# Production

## First-time setup

### Environment variables

The setup requires docker and docker-compose. Digital Ocean provides Droplet images with these tools preinstalled. You can use the image slug `docker-20-04` for this.

`docker-compose` depends on a `.env` file in the same directory as itself to contain secrets. It should include:

- `POSTGRES_PASSWORD`

A complete list of dependencies for starting production is:

- Git
- Docker
- wget

You should also make sure to configure a floating IP found under Digital Ocean's _Networking_ tab for the droplet.

# CI/CD Pipeline

![image](https://user-images.githubusercontent.com/74768013/156901248-08222ff1-5420-4f91-8756-07b5c962903a.png)

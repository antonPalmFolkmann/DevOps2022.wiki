# CI/CD Pipeline

Here is a textual description of the CI/CD pipeline from a developer's perspective:

1. Developers configure artifact stores
    1. Register for and configure DockerHub
    2. Configure GitHub
2. Developers work on source code
    1. Developers work on source code locally on development machines
    2. Developers synchronize local source code with GitHub
3. Source code creates, configures remote servers at DigitalOcean
4. Developers configure GitHub actions
5. GitHub actions completes the CI/CD Pipeline
    1. GitHub actions builds the source code
    2. GitHub actions runs the test suite
    3. GitHub actions builds docker images
    4. GitHub actions pushes docker images to DockerHub
    5. GitHub actions pulls new docker containers on remote server at DigitalOcean
    6. GitHub actions updates docker stack via SSH on remoate server at DigitalOcean

Below is a visual representation of this textual sequence:

![image](https://user-images.githubusercontent.com/74768013/156901248-08222ff1-5420-4f91-8756-07b5c962903a.png)
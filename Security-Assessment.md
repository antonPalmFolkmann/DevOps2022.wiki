# Risk Identification

1. **Identify assets (e.g. web application)**
    1. Docker container
        1. Server
        2. Website
        3. Database
    2. Client information
    3. GitHub/environment secrets
    4. Host machines
    5. Tools (GitHub, Docker, SonarCloud, VM, digitalOcean, etc.)
2. **Identify threat sources (e.g. SQL injection)**
    1. System failure
        1. One of the platforms breaks down, causing the service to fail
            1. GitHub/Docker/DigitalOcean
            2. Security tools (Snyk/others)
    2. Accidental human interference
        1. Deleting sensitive data
        2. Write code that exposes data
    3. Malicious human actions (interference, interception or impersonation)
        1. SQL injection
            1. Login page
            2. Message page
3. **Construct risk scenarios (e.g. Attacker performs SQL injection on web application to download sensitive user data)**
    1. Scenario 1 - SQL injection
        
        A user with malicious intents performs SQL injection using the login page/add message page to steal sensitive information and drop tables.
        
    2. Scenario 2 - Accidental human interference
        
        A developer writes wrong code, which makes it to production and exposes sensitive data.
        
    3. Scenario 3 - Accidental human interference
        
        A developer writes code that wrongly handles database queries, resulting in loss of data.
        
    4. Scenario 4 - System failure (DigitalOcean)
        
        The DigitalOcean service crashes, causing all web applications to fail
        
    5. Scenario 5 - System failure (Snyk)
        
        While attempting to merge code with security vulnerabilities into the main branch, Snyk crashes and the vulnerabilities make it to production.
        

# Risk Analysis

1. Determine likelihood
    1. Scenario 1:
        1. Very low - GORM has built in features for defending against SQL injections by escaping arguments.
    2. Scenario 2:
        1. Moderate - Developers are aware of that they are error-prone, hence utilizing tools like SonarCloud or Snyk to intercept erroneous code trying to get to production.
    3. Scenario 3:
        1. Moderate - Developers are aware of that they are error-prone, hence utilizing tools like SonarCloud or Snyk to intercept erroneous code trying to get to production.
    4. Scenario 4:
        1. Low - Last time [multiple services by DigitalOcean were down](https://status.digitalocean.com/incidents/pnbfv3th8lfg) was Mar 30, 2022. This is however very unpredictable. 
    5. Scenario 5:
        1. Low - Could not find reports of Snyk crashing.
2. Determine impact
    1. SQL injection
        1. Critical - Access to all information
    2. Accidental human interference
        1. Low - several tools (including Snyk, Sonarcloud, Golang-Cli) act as quality gates to prevent insecurities and errors to make it into the main branch. If they do get into the main branch, it is easy to rollback to an earlier, secure version.
    3. System failure
        1. High - Should e.g. Docker or DigitalOcean crash, the entire web application could go down. 
3. Use a Risk Matrix to prioritize risk of scenarios
    
    
    |  | Low | Intermediate | High |
    | --- | --- | --- | --- |
    | Scenario 1 |  |  | X |
    | Scenario 2 |  | X |  |
    | Scenario 3 |  | X |  |
    | Scenario 4 |  |  | X |
    | Scenario 5 | X |  |  |
4. Discuss what are you going to do about each of the scenarios
    1. Scenario 1: 
        1. No action needed
    2. Scenario 2:
        1. Continue monitoring quality gate
    3. Scenario 3:
        1. Continue monitoring quality gate
    4. Scenario 4:
        1. Switch cloud-service provider to e.g. Vagrant.
    5. Scenario 5:
        1. Chose alternative security monitor.

# Pen-Test

For pen testing we utilized the vulnerability scanning tool [zaproxy](https://www.zaproxy.org/), which managed to detect a missing 'X-Content-Type-Options Header' threat and label it as a low risk. 
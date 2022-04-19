# List of non-functional requirements

**Performance and scalability**. How fast does the system return results? How much will this performance change with higher workloads?

- The service should be able to manage 1,000 messages.
- Logging should be implemented with log-files not exceeding 1 Mb.
- The service should be able to display messages within 5 seconds of the message creation.

**Portability and compatibility**. Which hardware, operating systems, browsers, and their versions does the software run on? Does it conflict with other applications and processes within these environments?

- The core system implementation will be written in Go.
- The service should be cloud hosted via a DigitalOcean Droplet.
- The service should be accessible independently of operating system.

**Reliability, availability, maintainability**. How often does the system experience critical failures? and how much time is it available to users against downtimes?

- The service should be monitored via Prometheus and Grafana
- The service must function the same on the newest versions of Firefox, Google Chrome, Microsoft Edge and Apple Safari.
- The system should handle errors and exceptions, while only displaying user errors and fatal errors to the user.
- A message crashing due to software bugs, should not prevent the user from interacting with other messages.

**Security**. How are the system and its data protected against attacks?

- Snyk should be integrated via GitHub actions.
- SonarCloud should be integrated via GitHub actions.
- The service should integrate GORM to prevent SQL-injections.

**Localization**. Does the system match local specifics?

- The date format for message publication should be *year:month:day*

**Usability**. How easy is it for a customer to use the system?

- Users with experience from other chat services such as Twitter, should be able to write a Twit/Message.
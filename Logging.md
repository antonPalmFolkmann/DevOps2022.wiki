# ELF Stack

We use the ELF Stack for logging. The diagram below illustrates the setup:

![image](https://user-images.githubusercontent.com/74768013/162966158-5619bdfa-10c1-45a5-bcca-d5de6b0eb862.png)

In short, each container produces logs files to `/var/lib/docker/containers/*/*.log`. This includes the containers of the actual ELF stack. The filebeat component parses and structures the log files as JSON objects. These JSON objects are provided to the Elastic Search component for indexing. Kibana is a front-end to visualize the indexed JSON objects and for human inspection of the logs.

# Nginx

Is used for authentication to the front-facing elastic search and kibana containers.

# Log Rotation

For log rotation we use the bash tool `logrotate`. It provides a simple way to define a scheduled job for removing logs files. We have added a logrotate configuration file to `etc/logrotate.d/minitwit` on production defining that files matching with `/var/lib/docker/containers/*/*.log` should:

- Execute rotation every 24 hours
- Files should be removed
- That no error should be thrown if the file doesn't exist
- The job should not run if the file is empty
- Create a new file after removing the file

Link to DO log rotation: https://www.digitalocean.com/community/tutorials/how-to-manage-logfiles-with-logrotate-on-ubuntu-20-04

Command to rotate logs:
```sudo logrotate /etc/logrotate.conf --debug```

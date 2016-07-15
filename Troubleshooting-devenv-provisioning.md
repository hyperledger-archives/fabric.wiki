# Introduction
You may have been directed to this page because your development environment failed to provision.  This page will serve as a community rally point for diagnosing and (hopefully) fixing these issues whenever possible.

# FAQ

## How do I know if my provisioning was successful?

### Prompt
Most any version of devenv will indirectly indicate a successful provision by the command-line prompt that is visible within the _vagrant ssh_ environment.  A successful provision will have a prompt that looks something like:

```
vagrant@hyperledger-devenv:v0.0.10-667d977:~$
```

Do not be too concerned on the exact numbers, as they change with release/commits.  However, if the prompt looks wildly different, such as "vagrant@ubuntu", something is likely wrong.

### MOTD
More recent versions of devenv will display a very loud message-of-the-day (MOTD) upon login.

## Common Provisioning Problems

### Problem: Users in China lack access to some of the external repositories such as dockerproject.
#### Solution: TBD

The Location Request Tool (LRT) is a command-line interface tool
to manage [requests for new SolarNetwork locations][loc-req-api].

# Credentials

You access the LRT through SSH. You must provide an SSH public key to SNF to be granted
access. Your SSH public key typically resides in a file like `~/.ssh/id_ed25519.pub` or
`~/.ssh/id_rsa.pub`. If you do not have one, you can generate one with `ssh-keygen`:

```sh
ssh-keygen -t ed25519
```

# ECS service

The LRT runs in an ECS service on AWS. The service by default is stopped, to avoid incurring costs.
When you want to use the LRT, you must start the `snf-location-tool` service first. When done
using the LRT, you should stop the `snf-location-tool` service again. The 
[`snf-ecs-service`][snf-ecs-service] shell helper function is the easiest way to accomplish this
(also note the [`sshq`][sshq] alias is used as well):

```sh
# start the location request tool
snf-ecs-service start snf-location-tool

# after a minute or two... connect to the tool
sshq -C -p 9023 loctool.internal.solarnetwork.org.nz

# when finished, stop the tool
snf-ecs-service stop snf-location-tool
```

# SSH access

Access the LRT through SSH to `loctool.internal.solarnetwork.org.nz:9023`, for example:

```sh
sshq -C -p 9023 loctool.internal.solarnetwork.org.nz
```

> :point_up: **Note** the [`sshq`][sshq] shell alias is used.

# Use

Once connected to the LRT over SSH, you will be presented with a command prompt. You can execute
`help` for a list of the available commands. The tool supports tab-completion, so you can press
the <kbd>Tab</kbd> key after typing a few letters to auto-complete the commands. The common
commands are outlined next.

## `location-request-list`

List location requests. To list just the newly submitted requests, add a `--submitted` argument:

```
location-request-list --submitted
```

## `location-request-process`

Process submitted location requests. After discovering the ID of a submitted request, this 
command will walk you through handling that request. For example if the request ID is `123` you
would execute

```
location-request-process --id 123
```

### About location requests

A location request is actually a request for a set of location datum stream metadata to be created,
where each stream is associated with a SolarNetwork location. The most common type of location 
datum stream metadata is _weather_, where there are _day_, _weather_, and _forecast_ streams
collected for a given location.

The location request process is thus two steps:

 1. Identify a SolarNetwork location record to use
 2. Create the location datum stream metadata record(s), associated with that location

When you run the `location-request-process` command, the tool will first search for an **existing**
SolarNetwork location that matches the details in the request. If that is not found, it will
prompt you to create a **new location** record. Then the tool will prompt you create the
metadata records.

[loc-req-api]: https://github.com/SolarNetwork/solarnetwork/wiki/SolarUser-Location-Request-API
[snf-ecs-service]: AWS-shell-helpers#startstop-ecs-service
[sshq]: https://github.com/SolarNetworkFoundation/solarnetwork-ops/wiki/AWS-shell-helpers#ssh-ignoring-host-identity
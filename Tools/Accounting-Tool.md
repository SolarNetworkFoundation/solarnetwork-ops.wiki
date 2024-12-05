The Accounting Tool (ACT) is a command-line interface tool to manage SNF accounting tasks.

# Credentials

You access the ACT through SSH. You must provide an SSH public key to SNF to be granted
access. Your SSH public key typically resides in a file like `~/.ssh/id_ed25519.pub` or
`~/.ssh/id_rsa.pub`. If you do not have one, you can generate one with `ssh-keygen`:

```sh
ssh-keygen -t ed25519
```

# ECS service

The ACT runs in an ECS service on AWS. The service by default is stopped, to avoid incurring costs.
When you want to use the ACT, you must start the `snf-accounting-cli` service first. When done using
the ACT, you should stop the `snf-accounting-cli` service again. The
[`snf-ecs-service`][snf-ecs-service] shell helper function is the easiest way to accomplish this
(also note the [`sshq`][sshq] alias is used as well):

```sh
# start the accounting tool
snf-ecs-service start snf-accounting-cli

# after a minute or two... connect to the tool
sshq -C -p 9022 accounting.internal.solarnetwork.org.nz

# when finished, stop the tool
snf-ecs-service stop snf-accounting-cli
```

# SSH access

Access the ACT through SSH to `accounting.internal.solarnetwork.org.nz:9022`, for example:

```sh
sshq -C -p 9022 accounting.internal.solarnetwork.org.nz
```

> :point_up: **Note** the [`sshq`][sshq] shell alias is used.

# Use

Once connected to the ACT over SSH, you will be presented with a command prompt. You can execute
`help` for a list of the available commands. The tool supports tab-completion, so you can press
the <kbd>Tab</kbd> key after typing a few letters to auto-complete the commands. The common
commands are outlined next.

## `accounts-list`

List accounts. Several filter arguments are available, such as `--email EMAIL` to find a particular
email address. Run `accounts-list --help` for information on all available options.

```
accounts-list
```

## `invoices-list`

List invoices. The `--minMonth YYYY-MM` and `--unpaid-only` arguments are helpful for limiting the
results to a minimum month and/or outstanding invoices only.

```
invoices-list --minMonth 2024-11
```

> :point_up: **Note** the `--minMonth` argument represents the _invoice period_, so `2024-11` means
> show invoices for _usage in Nov 2024_ and later. This is not to be confused with the date the
> invoice is created, which is typically in the month _following_ the invoice period.

## `payment-add`

Add invoice payment information. A typical invocation looks like this:

```
payment-add --accountId 1 --paymentDate 2024-12-06 --amount 1.23 --invoices 111
```

[snf-ecs-service]: AWS-shell-helpers#startstop-ecs-service
[sshq]: https://github.com/SolarNetworkFoundation/solarnetwork-ops/wiki/AWS-shell-helpers#ssh-ignoring-host-identity
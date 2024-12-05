Here are some shell helper aliases and functions that are useful for working with the `aws` command
line interface. The `aws` command is typically provided by a `awscli` package. For example on macOS
you can install this using Homebrew like

```sh
brew install awscli
```

# SSH ignoring host identity

Many SNF SSH-based tools are started on-demand, and their server identity can change each time.
By default `ssh` clients will store the identity of each server you connect to, and then warn
you if the server's identity changes. For these SNF tools, that is not desired. You can pass
arguments to `ssh` to turn off this feature, so it can be handy to create a shell alias, like
`sshq` (`q` for _quiet_), in your shell configuration. For example in zsh, edit `~/.zshrc` to
add the following:

```
alias sshq="ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o LogLevel=ERROR"
```

Then, when you want to ignore SSH's host identity feature, run `sshq` in place of `ssh`.

# AWS CLI profile

The various shell helpers below rely on AWS configuration to work smoothly. By default the
helpers make use of a profile named `snf`. To configure this profile, edit (or create) a
`~/.aws/config` file with content like this:

```
[profile snf]
region = us-west-2
```

Then you can save your AWS credentials to the `~/.aws/credentials`. Make sure that file has 
appropriate permissions, like read/write only for you:

```sh
touch ~/.aws/credentials
chmod 600 ~/.aws/credentials
```

Then add content like this:

```
[snf]
aws_access_key_id = ACCESS_KEY_ID_HERE
aws_secret_access_key = ACCESS_KEY_SECRET_HERE
```

# Start/stop ECS service

This helper is especially useful for ECS services SNF runs only intermittently, like the
[Location Request Tool](Location-Request-Tool). To use that tool, for example, you might do this:

```sh
# start the location request tool
snf-ecs-service start snf-location-tool

# after a minute or two... connect to the tool
sshq -C -p 9023 loctool.internal.solarnetwork.org.nz

# when finished, stop the tool
snf-ecs-service stop snf-location-tool
```

Here is the helper function, known to work in `zsh` on macOS:

```sh
function snf-ecs-service () {
	local action="$1"
	local app="$2"
	local count=""
	if [ -z "$action" ]; then
		echo 'Must provide action (start|stop) and service name (e.g. solarin).'
	elif [ -z "$app" ]; then
		echo 'Must provide service name (e.g. solarin).'
	else
		case "$action" in
			start) count="1";;
			stop)  count="0";;
			*) echo "Unknown action $action: supported actions are: start, stop."
		esac
		if [ -n "$count" ]; then
			local arn="$(aws ecs list-services --profile snf --output json --cluster "$app" |grep 'arn:aws' |tr -d \" |sed 's/^ *//g')"
			if [ -n "$arn" ]; then
				echo "Updating service [$arn] count to $count..."
				aws ecs update-service --desired-count $count --profile snf --cluster "${arn##*/}" --service "$arn"
			fi
		fi
	fi	
}
```
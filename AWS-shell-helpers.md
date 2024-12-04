Here are some shell helper functions that are useful for working with the `aws`
command line interface. The `aws` command is typically provided by a `awscli`
package. For example on macOS you can install this using Homebrew like

```sh
brew install awscli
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

The helper assumes an `awscli` profile named `snf` is available, and that is where you can
configure the AWS credentials so you are not prompted for them every time. Add an entry to
the `~/.aws/credentials` file like this:

```
[snf]
aws_access_key_id = ACCESS_KEY_ID_HERE
aws_secret_access_key = ACCESS_KEY_SECRET_HERE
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
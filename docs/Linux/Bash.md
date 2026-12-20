# Bash

Run previous command with sudo: `sudo !!`
Check sudo permissions: `sudo -llU <USERNAME>`
Log timestamp in ISO-8601 format: `date -u +"%Y-%m-%dT%H:%M:%SZ"` result in `2023-02-22T09:52:58Z`
Get yesterday's timestamp on 00:00: `date -d "yesterday 00:00" +%Y-%m-%dT%TZ`
Run a bash script in verbose mode: `bash -x <BASH_SCRIPT_FILE>`
Check if file is empty: `[ -s <FILENAME> ] || echo "file is empty"`


### Exit Options

**Exit immediately if a command fails:** `set -o errexit`
**Exit as soon as a command in a pipeline (bad command | good command) fails:** `set -o pipefail`
**Fail if expected variables are not defined:** `set -o nounset`


### Control Operators

`A ; B` Run A and then B, regardless of success of A
`A && B` Run B if A succeeded
`A || B` Run B if A failed
`A &` Run A in background


### `[]` vs `[Bash](.md)`

`[[` is bash's improvement to the `[` command. It has several enhancements that make it a better choice if you write scripts that target bash. My favorites are:
1. It is a syntactical feature of the shell, so it has some special behavior that `[` doesn't have. You no longer have to quote variables like mad because `[[` handles empty strings and strings with whitespace more intuitively. For example, with `[` you have to write
```bash
if [ -f "$file" ]
```
to correctly handle empty strings or file names with spaces in them. With `[[` the quotes are unnecessary:
```bash
if [ -f $file ](%20-f%20$file%20)
``` 
2. Because it is a syntactical feature, it lets you use `&&` and `||` operators for boolean tests and `<` and `>` for string comparisons. `[` cannot do this because it is a regular command and `&&`, `||`, `<`, and `>` are not passed to regular commands as command-line arguments.    
3. It has a wonderful `=~` operator for doing regular expression matches. With `[` you might write
```bash
if [ "$answer" = y -o "$answer" = yes ]
``` 
With `[[` you can write this as  
```bash
if [ $answer =~ ^y(es)?$ ](%20$answer%20=~%20^y(es)?$%20)
``` 
It even lets you access the captured groups which it stores in `BASH_REMATCH`. For instance, `${BASH_REMATCH[1]}` would be "es" if you typed a full "yes" above.
4. You get pattern matching aka globbing for free. Maybe you're less strict about how to type yes. Maybe you're okay if the user types y-anything. Got you covered:
```bash
if [ $ANSWER = y* ](%20$ANSWER%20=%20y*%20)
``` 
Keep in mind that it is a bash extension, so **if you are writing sh-compatible scripts then you need to stick with `[`**. Make sure you have the `#!/bin/bash` shebang line for your script if you use double brackets. [Source]([What's the difference between [ and [[ in Bash? - Stack Overflow](https://stackoverflow.com/questions/3427872/whats-the-difference-between-and-in-bash))



## Error Handling

```bash
# Bash settings
## Exit immediately if a command fails
set -o errexit
## Exit as soon as a command in a pipelie ( bad command | good command ) fails
set -o pipefail
## Fail if expected variables are not defined
set -o nounset
```


## Parameter expansion: 

If unset or null abort: `MY_VAR=${MY_VAR:?"Variable is unset or null and it is required!"}` 
*[Source](https://www.gnu.org/software/bash/manual/html_node/Shell-Parameter-Expansion.html)*


## Multi-line Variable

If you define a multi-line variable and use it in a 'for' loop, only the first element/line will be returned.You can resolve this issue by using your variable alongside a Bash array expansion, such as `${YOUR_ARRAY_VARIABLES[@]}`. Here is an example: 

```bash
    for YOUR_VARIABLE in ${YOUR_ARRAY_VARIABLES[@]}; do
      echo "$YOUR_VARIABLE"
    done
```


## Calculate Execution Time

```bash
start=`date +%s`
# Your commands/script, in this example only a sleep
sleep 5
end=`date +%s`
executiontime=$((end-start))
echo $executiontime
```

## Start a Script in Background

```bash
# Start a script in background
bash <YOURSCRIPT>.bash &

# Bring the script to the foreground
fg
```

## Functions
### Handling positional parameters

```bash
# Helper function with information how to use the function
function helper {
    echo -e "Usage: $0 [OPTION]..."
    echo -e "\t  -h             \t Show this help"
    echo -e "\t  -u, --username \t Username only used by an echo (required, default: None)"
    echo -e "\t  -p, --password \t Password only used by an echo (default: defaultpassword)"
}
function test_arguments {
    # handling positional parameters
    while true ; do
        case "$1" in
            -h|--help)     local helper="true" ; helper ; shift ;;
            -u|--username) local USERNAME_ARGUMENT="$2" ; shift 2 ;;
            -p|--password) local PASSWORD_ARGUMENT="$2" ; shift 2 ;;
            --)            shift ; break ;;
            ?)             local helper="true" ; helper ; shift ;;
            -*)            echo "ERROR: Unknown option: $1" >&2 ; break ;;
            *)             break ;;
        esac
    done
	
    # Check if variables are set
    if [ "$USERNAME_ARGUMENT" != "" ](%20"$USERNAME_ARGUMENT"%20!=%20""%20); then echo -e "\033[32mSUCCESS\033[m: Parameter '-u' or '--username' has the argument: $USERNAME_ARGUMENT"; fi
    if [ "$PASSWORD_ARGUMENT" != "" ](%20"$PASSWORD_ARGUMENT"%20!=%20""%20); then echo -e "\033[32mSUCCESS\033[m: Parameter '-p' or '--password' has the argument: $PASSWORD_ARGUMENT"; fi
    if [ "$helper" != "true" ](%20"$helper"%20!=%20"true"%20) && [ "$USERNAME_ARGUMENT" == "" ](%20"$USERNAME_ARGUMENT"%20==%20""%20) && [ "$PASSWORD_ARGUMENT" == "" ](%20"$PASSWORD_ARGUMENT"%20==%20""%20); then echo "ERROR: Not all required parameters are defined! (run '--help' for more information's)"; fi
}	
```

You can also use `getopts` to pass arguments like the example above, but there are some limitations:
- Is neither able to parse GNU-style long arguments `--myargument` nor XF86-style long arguments `-myargument`
- I had a lot of weird behaviors with functions

More about getopts: https://wiki.bash-hackers.org/howto/getopts_tutorial
More about positional parameters: https://wiki.bash-hackers.org/scripting/posparams#using_a_while_loop
More about echo color codes: https://stackoverflow.com/questions/5947742/how-to-change-the-output-color-of-echo-in-linux


### Header Size Limit Test Script

```bash
#!/bin/bash
# test-header-size.sh

SIZE_KB=${1:-50}  # Default: 50KB
URL=${2:-http://localhost:8080/}

# Create header in specified size
HEADER_SIZE=$((SIZE_KB * 1024))
LARGE_HEADER=$(head -c $HEADER_SIZE < /dev/zero | tr '\0' 'X')

echo "Testing with ${SIZE_KB}KB header (${HEADER_SIZE} bytes)..."
echo ""

HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" -H "X-Large-Header: $LARGE_HEADER" "$URL")

echo "HTTP Response Code: $HTTP_CODE"

if [ "$HTTP_CODE" == "431" ]; then
    echo "❌ FAILED: Request Header Fields Too Large"
elif [ "$HTTP_CODE" == "400" ]; then
    echo "❌ FAILED: Bad Request (Header too large)"
elif [ "$HTTP_CODE" == "200" ] || [ "$HTTP_CODE" == "302" ]; then
    echo "✅ SUCCESS: Header accepted"
else
    echo "⚠️ Response: $HTTP_CODE"
fi
```

How to use it:

```bash
chmod +x test-header-size.sh

# Example test with 50KiB
./test-header-size.sh 50 http://localhost:8080/<PATH_IF_NEEDED>
```


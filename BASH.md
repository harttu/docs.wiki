#### Make BASH script safer and make them stop at errors
```bash
set -euo pipefail  
```
### Make program output to a variable
```bash
var=$(command-name-here) 
var=$(command-name-here arg1) 
var=$(/path/to/command) 
var=$(/path/to/command arg1 arg2) ...
var=`command-name-here` 
var=`command-name-here arg1` 
var=`/path/to/command` 
var=`/path/to/command arg1 arg2`
```
### Search by date
```bash
find . -type f -ls | grep Nov
```
### Determine if a parameter is empty
```bash
if [ -z "$var" ]
then
      echo "\$var is empty"
else
      echo "\$var is NOT empty"
fi
```

### Redirect STDERR to STDOUT
```bash
bash command_with_output_to_err > output.txt 2>&1
```

### print only seconds, hours and minutes
```bash
date +"%T"
```

### Associative array
```bash
# ASSIGN
declare -A array
array[foo]=bar
array[bar]=foo

# LOOP
for i in "${!array[@]}"
do
  echo "key  : $i"
  echo "value: ${array[$i]}"
done
```

### for loop array
```bash
## define it
distro=("redhat" "debian" "gentoo")
 
## get length of $distro array
len=${#distro[@]}
 
## Use bash for loop 
for (( i=0; i<$len; i++ )); do echo "${distro[$i]}" ; done
```
Or
```bash
#!/bin/bash
# declare an array called array and define 3 vales
array=( one two three )
for i in "${array[@]}"
do
	echo $i
done
```
### Function barebone
```bash
#!/bin/bash

modify () {
  echo "Hello $1" > &2 # write to stderr, to get on screen
  echo "$1 is in love." # this will be captured
  return 0 # only ints as return code, not necessary
}
modified_str=$(modify "Joe")
```

### Best way to get command-line arguments
https://stackoverflow.com/questions/192249/how-do-i-parse-command-line-arguments-in-bash
```bash
for i in "$@"
do
case $i in
    -bs=*|--batch_size=*)
    batch_size="${i#*=}"
    shift # past argument=value
    ;;
    -lr=*|--learning_rate=*)
    learning_rate="${i#*=}"
    shift # past argument=value
    ;;
    --default)
    DEFAULT=YES
    shift # past argument with no value
    ;;
    *)
          # unknown option
    ;;
esac
done
```

### If examples
For strings
```bash
#!/bin/bash
 
str1="Hello Bash"
str2="Hello Bash"
 
if [ "$str1" == "$str2" ]; then
    echo "Strings are equal"
else
    echo "Strings are not equal"
fi
```
-eq	is equal to if [ "$a" -eq "$b" ]
-ne	is not equal to if [ "$a" -ne "$b" ]
-gt	is greater than if [ "$a" -gt "$b" ]
-ge	is greater than or equal to if [ "$a" -ge "$b" ]
-lt	is less than if [ "$a" -lt "$b" ]

### Testing if file exists
```bash
if [ -f test.log ]; then
 rm test.log
fi

[ -d "/path/to/dir" ] && echo "Directory /path/to/dir exists."
[ ! -d "/path/to/dir" ] && echo "Directory /path/to/dir DOES NOT exists."
```

## RSYNC
Copy and exclude
```bash
rsync -av --progress sourcefolder /destinationfolder --exclude thefoldertoexclude --exclude another_dir
```

# do math
https://www.shell-tips.com/bash/math-arithmetic-calculation/
```bash
i=4
e=7
$((i-1+e))
```
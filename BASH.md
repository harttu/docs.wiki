#### Make BASH script safer and make them stop at errors
```bash
set -euo pipefail  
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
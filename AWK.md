### Some examples
Use external file
```bash
awk -f awk_script.awk file_to_be_awked
```
Straight from cmd line
```bash
awk '{ print $1" "$2 }' file_to_be awked
```
Like cut, from one column to end
```
awk '{for(i=3;i<=NF;++i)print $i}' 
```
Use custom field separator
```bash
cat tmp | awk 'BEGIN {FS="\t"}; {print $1}'
```

Filtering conllu-format
```
{
if( /[pP]atients?|[pP]articipants?|[wW]oman|[wW]omen|^[mM]en\t|[gG]irls?|[bB]oys?|[pP]eoples?|[Cc]hild(ren)?|[Ii]nfants?|[Pp]ersons?/ ) { print $1"\tO"; } 
else if ( /^$/ ) { print ""; } 
else { print $1"\t"$2  }
}
```
Will match and print all he lines that matches the criteria
```bash
awk ' ~ "START" ||  ~ "modeldir" ||  ~ "accuracy"' *.out
```
Will match any of the criteria
```bash
awk ' ~ "START" ||  ~ "modeldir" ||  ~ "accuracy"' *.out
```
will match any crit
```bash
awk '$1 ~ "START" || $1 ~ "modeldir" || $1 ~ "accuracy"' *.out
```

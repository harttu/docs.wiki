### Some examples

Muutetaan |*key*|value| muoto JSONiksi
```bash
cat tiketti_2236.txt | awk 'BEGIN {FS="|"}; {print "\""$2"\":\""$3"\","}'
```

From csv to JSON
```bash
cat SR-2210.tsv | awk 'BEGIN {FS="\t"; print "{"} {print "\t\"" $1 "\" : \"" $2 "\", "} ENDFILE {print "\t\"" LOPPU "\" : \"" LOPPU "\" " } END { print "}"}' | jq
```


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

Take first column, insert sep and add the rest of the row
```awk
awk '{ printf $1"\t"; for(i=2;i<=NF;++i)printf $i" "; print ""}' ICD8.txt
```

Use custom field separator
```bash
cat tmp | awk 'BEGIN {FS="\t"}; {print $1}'
```
Use gsub
```
for i in *; do echo $i | awk '{ old=$0; gsub(/\_gold/,"",$0); print old" "$0 ;}'│ich deserves special attention in biofortification of food crops with Zn. 
; done 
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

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
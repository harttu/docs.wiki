# # purrr
```R
# general idea of map
my_list %>% map(mean)
# specific map
my_list %>% map_dbl(mean) # returns mean as double
my_list %>% map_chr(mean) # returns mean as characters
# anonymous functions
my_list %>% map( ~ . * 2) # tilde for anonymous functions(?) , period stands for what is in the list, multiply everything by two





my_list %>% map(mean)
# same as
map(my_list,mean)
```
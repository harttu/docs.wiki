##dbplyr 
```R
#
## Viritetään yhteys PostgreSQL-serveriin
con <- DBI::dbConnect(RPostgreSQL::PostgreSQL(), 
host = "TIETOKANTA",
user = "KAYTTIS",
password = readLines("SALASANAFILU"))

palvelut_db <- dplyr::tbl(con,
                          dbplyr::in_schema('stage_ura','mv_palv'))

palvelut_db %>% 
  dplyr::mutate(vuosi := year(tapahtuma_aikaleima) ) %>%
  dplyr::filter( 2015 <= vuosi && vuosi <= 2020 ) %>%  
 collect() -> muuttuja
```

# # purrr
```R
# general idea of map
my_list %>% map(mean)
# specific map
my_list %>% map_dbl(mean) # returns mean as double
my_list %>% map_chr(mean) # returns mean as characters
# anonymous functions
my_list %>% map( ~ . * 2) # tilde for anonymous functions(?) , period stands for what is in the list, multiply everything by two
```

Regexillä ryhmän valinta
```R
gsub("\\((.*?) :: (0\\.[0-9]+)\\)","\\1 \\2", "(sometext :: 0.1231313213)")
```

my_list %>% map(mean)
# same as
map(my_list,mean)
```

```R
# MARGIN one stands for row wise
 apply(X = data_table_goes_here, MARGIN = 1, FUN = function(rivi) {
rivi$VARIABLE_NAME ...
}  
```
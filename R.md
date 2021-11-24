### lauseiden irrotus

```R
  ## Apufuktio, jolla irroitetaan regexeja lausunnoista ymparistoineen ja muotoillaan tulokset omille riveilleen, nopia
  {
    
    irrota_lauseet = function( ARG_df_josta_etsitaan, 
                               ARG_regex_sana,
                               ARG_irrota_lause = F,
                               ARG_ympariston_pituus = 100,
                               ARG_teksti_sarake="TEKSTI", 
                               ARG_sarakkeet=c("HENKILOTUNNUS",
                                               "TEKSTI",
                                               "TAPAHTUMA_AIKALEIMA") ) {
      # Debuggausta varten 
      {
        if(F){
         ARG_df_josta_etsitaan = tmp 
         ARG_regex_sana = "malform"
         ARG_sana = "malformaatio"
         ARG_irrota_lause = F
         ARG_ympariston_pituus = 90
         ARG_teksti_sarake="TEKSTI" 
         ARG_sarakkeet=c("HENKILOTUNNUS",
                         "TEKSTI",
                         "TAPAHTUMA_AIKALEIMA")
        }
      }      
      
      # Apufunktio, jonka avulla voidaan seurata haun etenemista
      pipe_message = function(.data, status) {message(status); .data}
      #
      ## Debuggausta varten
      if(F){
          ARG_df_josta_etsitaan = radu_joissa_lausunnot[1:1000]
          ARG_regex_sana = reg_sana["REG"]
      }
      ##
      #
      
      ARG_df_josta_etsitaan %>% 
        dplyr::filter( str_detect(!!sym(ARG_teksti_sarake),fixed(ARG_regex_sana,ignore_case = T) ) ) %>%
      #  dplyr::filter(      grepl(ARG_regex_sana,!!sym(ARG_teksti_sarake),ignore.case=T) ) %>%
        pipe_message("Filtteröinti valmis") %>%
        dplyr::select(all_of(ARG_sarakkeet)) ->
          tulos_filtteroinnin_jalkeen
      
      tulos_filtteroinnin_jalkeen
      
      #
      ## Jos filtteroinnilla ei löytynyt tuloksia, palautetaan tyhja data.table
      if( nrow(tulos_filtteroinnin_jalkeen) == 0 ){
        tulos_filtteroinnin_jalkeen
#          palautettava = data.table()
          return( 
           data.table(HENKILOTUNNUS = numeric(), TAPAHTUMA_AIKALEIMA = numeric(), LOUHITTU_LAUSE = numeric(), ETSITTAVA_REGEX = numeric() )#,ETSITTAVA_SANA=NA )
#             palautettava %>% tidyr::add_column(HENKILOTUNNUS = NA,
#                                        LAUSUNTO_ID = NA,
#                                        TAPAHTUMA_AIKALEIMA = NA,
#                                        LOUHITTU_LAUSE = NA,
#                                        ETSITTAVA_REGEX = NA )
          )
      } 
      
      tulos_filtteroinnin_jalkeen %>%
        # pilko lausuntoteksti, pilkuista omiksi lauseiksiin
        dplyr::mutate(STR_PAIKAT := str_locate_all(!!sym(ARG_teksti_sarake),fixed(ARG_regex_sana,ignore_case = T))) %>%
        pipe_message("Paikat löydetty") %>%
        dplyr::distinct() %>%
        dplyr::mutate(STR_PAIKAT2 := map(STR_PAIKAT , ~ lapply( seq_len(nrow(.)), function(i) .[i,] ) )) %>%
    #    dplyr::filter("STR_PAIKAT_2" %in% colnames(.)) %>%
        pipe_message("Matriisit eroteltu") %>%
        tidyr::unnest_longer( c("STR_PAIKAT2") ) %>%
        dplyr::mutate( YMPARISTON_PITUUS := ARG_ympariston_pituus ) %>%
        dplyr::mutate( ETSITTAVA_SANA    := ARG_sana ) %>%
        dplyr::mutate( ETSITTAVA_REGEX   := ARG_regex_sana ) %>%
        dplyr::mutate( PAIKAN_PITUUS     := str_length(ARG_regex_sana) ) %>%
#        browser() %>%
        dplyr::mutate( PAIKAN_ALKU       := unlist( lapply(STR_PAIKAT2, function(x) x[["start"]] ) ) ) %>%
        pipe_message("'start' irrotettu omaksi sarakkeeksi") %>%
        dplyr::mutate( PAIKAN_LOPPU      := PAIKAN_ALKU + PAIKAN_PITUUS ) %>%
        dplyr::mutate( LAUSEEN_ALKU_RAW  := PAIKAN_ALKU - YMPARISTON_PITUUS ) %>%
        dplyr::mutate( LAUSEEN_ALKU      := ifelse(LAUSEEN_ALKU_RAW < 0, 0, LAUSEEN_ALKU_RAW) ) %>%
        dplyr::mutate( LAUSEEN_LOPPU     := PAIKAN_LOPPU + YMPARISTON_PITUUS) %>%#%T>%
        pipe_message("vielä edessä lauseiden irroitus") %>%
        dplyr::mutate(LOUHITTU_LAUSE_RAW := str_sub(!!sym(ARG_teksti_sarake), start=LAUSEEN_ALKU, end=LAUSEEN_LOPPU) ) %>%
        dplyr::mutate(LOUHITTU_LAUSE     := str_replace(LOUHITTU_LAUSE_RAW,fixed(ARG_regex_sana,ignore_case = T),toupper(ARG_regex_sana)) ) %>%
        pipe_message("   Valmista tuli") %>%
        dplyr::select(c("LOUHITTU_LAUSE",dplyr::all_of(ARG_sarakkeet)) ) ->
          loppu_tulos
        
        return(loppu_tulos)
    } 
}
```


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
### Pakettien asennus
Tietyn versionumeron asennus: https://support.rstudio.com/hc/en-us/articles/219949047-Installing-older-versions-of-packages
```R
packageurl <- "http://cran.r-project.org/src/contrib/Archive/ggplot2/ggplot2_0.9.1.tar.gz"
install.packages(packageurl, repos=NULL, type="source")
```

### Aikaerotuksen laskeminen
```R

time_length(difftime(as.Date("2000-01-01"),as.Date("1999-01-01")),"years" ) # 1 
time_length(difftime(as.Date("2001-01-01"),as.Date("2000-01-01")),"years" ) # 1.00274
time_length(difftime(as.Date("2001-01-01"),as.Date("1999-01-01")),"years" ) # 2.00274


difftime(as.Date("2000-01-01"),as.Date("1999-01-01"),units="weeks" )  # 365 / 7 = 52.14286
difftime(as.Date("2001-01-01"),as.Date("2000-01-01"),units="weeks" )  # 366 / 5 = 52.28571
difftime(as.Date("2002-01-01"),as.Date("2001-01-01"),units="weeks" ) # 52.14286
difftime(as.Date("2003-01-01"),as.Date("2002-01-01"),units="weeks" ) # 52.14286
difftime(as.Date("2004-01-01"),as.Date("2003-01-01"),units="weeks" ) # 52.14286
difftime(as.Date("2005-01-01"),as.Date("2004-01-01"),units="weeks" ) # 52.28571
```

### sapply - vector apply
```R
pitkassa_muodossa_alle_viisi_turva = sapply(pitkassa_muodossa,function(sarake){ifelse(sarake > 5,as.character(sarake), ifelse(sarake == 0,"0","<=5"))})```

### not-in operaattori
```R
`%notin%` <- Negate("%in%")
"ville" %notin% c("janne","jorma")
"ville" %notin% c("janne","jorma","ville")
c("julia","ville") %notin% c("janne","jorma","ville")
c("julia","ville") %in% c("janne","jorma","ville")
```

### syntymapaiva
```R
syntymapaiva_hetusta <- function(hetu){
    #      1234567
    # esim 011142-123K
    vuosiloppu  = str_sub(hetu,5,6)
    vuosimerkki = str_sub(hetu,7,7)
    vuosialku   = ifelse(vuosimerkki == '+', '18', ifelse(vuosimerkki == '-', '19','20' ) )
    vuosi = paste0(vuosialku,vuosiloppu)
    paiva = str_sub(hetu,1,2)
    kuukausi = str_sub(hetu,3,4)
    syntymapaiva = as.Date(paste0(vuosi,"-",kuukausi,"-",paiva))
    syntymapaiva
}
```

### lauseiden irrotus
```R
  #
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
        dplyr::mutate( PAIKAN_ALKU          := unlist( lapply(STR_PAIKAT2, function(x) x[["start"]] ) ) ) %>%
        pipe_message("'start' irrotettu omaksi sarakkeeksi") %>%
        dplyr::mutate( PAIKAN_LOPPU         := PAIKAN_ALKU + PAIKAN_PITUUS ) %>%
        dplyr::mutate( TEKSTIALUE_ALKU_RAW  := PAIKAN_ALKU - YMPARISTON_PITUUS ) %>%
        dplyr::mutate( TEKSTIALUE_ALKU      := ifelse(TEKSTIALUE_ALKU_RAW < 0, 0, TEKSTIALUE_ALKU_RAW) ) %>%
        dplyr::mutate( TEKSTIALUE_LOPPU     := PAIKAN_LOPPU + YMPARISTON_PITUUS) %>%#%T>%
        pipe_message("vielä edessä lauseiden irroitus") %>%
        dplyr::mutate(LOUHITTU_TEKSTIALUE_RAW := str_sub(!!sym(ARG_teksti_sarake), start=TEKSTIALUE_ALKU, end=TEKSTIALUE_LOPPU) ) %>%
        dplyr::mutate(LOUHITTU_LAUSE := "alustus") %>%
   #     browser() %>%
        dplyr::mutate(LOUHITTU_LAUSE_RAW := str_extract(dplyr::pull(.,LOUHITTU_TEKSTIALUE_RAW),
                                                     regex(
                                                      paste0('[^.]*',ARG_regex_sana,"[^.]*"), 
                                                      ignore_case = T) ) )   %>%
        dplyr::mutate(LOUHITTU_LAUSE := trimws(str_replace(LOUHITTU_LAUSE_RAW,
                                                    fixed(ARG_regex_sana,ignore_case = T),toupper(ARG_regex_sana)) ) ) %>%
        dplyr::mutate(LOUHITTU_TEKSTIALUE := str_replace(LOUHITTU_TEKSTIALUE_RAW,fixed(ARG_regex_sana,ignore_case = T),toupper(ARG_regex_sana))  )%>%
    #    browser() %>%        
        pipe_message("   Valmista tuli") %>%
        dplyr::select(c("LOUHITTU_LAUSE","LOUHITTU_TEKSTIALUE",dplyr::all_of(ARG_sarakkeet)) ) %>%
        dplyr::arrange(HENKILOTUNNUS ) ->
          loppu_tulos
#        ?str_replace
        return(loppu_tulos)
    } 
  }
#fixed(paste0("[A-Z].*","ARG","\\."),ignore_case = T)
  ##
  #

  {

    regex_sanoja = list(
          c(SANA="syndrooma"     , REG="syndr"),
          c(SANA="mikrokefalia"  , REG="mikrokefa"),
          c(SANA="makrokefalia"  , REG="makrokefa"),
          c(SANA="malformaatio"  , REG="malform"),
          c(SANA="dysplasia"     , REG="dysplas"),
          c(SANA="heterotopia"   , REG="heterotop"),
          c(SANA="agenesia"      , REG="agenes"),
          c(SANA="hypoplasia"    , REG="hypoplas"),
          c(SANA="hydrokefalus"  , REG="hydrokefa"),
          c(SANA="skitsenkefalia", REG="skitsenkefa")
        )    

    haku_tulokset = data.table();
    for(reg_sana in regex_sanoja) {
      irrota_lauseet(tmp,reg_sana["REG"]) ->
        haun_tulos
      if(nrow(haun_tulos) != 0)
      {
        cbind(haun_tulos,ETSITTAVA_SANA=reg_sana["SANA"]) ->
          haun_tulos
        rbind(haku_tulokset,
              haun_tulos
              )->
                haku_tulokset
      }
    }
  }
```


##dbplyr 
```R
#
## Viritetään yhteys PostgreSQL-serveriin
con <- DBI::dbConnect(RPostgres::Postgres, 
host = "TIETOKANTA",
user = "KAYTTIS",
password = readLines("SALASANAFILU"))

palvelut_db <- dplyr::tbl(con,
                          dbplyr::in_schema('stage_ura','mv_palv'))

palvelut_db %>% 
  dplyr::mutate(vuosi := year(tapahtuma_aikaleima) ) %>%
  dplyr::filter( 2015 <= vuosi && vuosi <= 2020 ) %>%  
  dplyr::inner_join(head(dgn_min_ika_histologiset_CBC,10),by="HENKILOTUNNUS",copy=TRUE) %>%
  head(50) %>%
  dplyr::collect() -> tmp

# by = c("a" = "b"), kun on eri nimikkeet

labrat_db %>%  
  dplyr::inner_join(kohortti_suodatettu_db, by=c("henkilotunnus" = "hetu")) %>% 
  dplyr::filter( grepl('brca', tutkimus, ignore.case = T ) | grepl('brca', paatutkimuspaketti, ignore.case = T ) ) %>% # WHERE (("tutkimus") ~ ('brca'))
  dplyr::show_query()

labrat_db %>%  
  dplyr::inner_join(kohortti_suodatettu_db, by=c("henkilotunnus" = "hetu")) %>% 
  dplyr::filter( sql("(\"tutkimus\") ~* ('brca') OR (\"paatutkimuspaketti\") ~* ('brca')") ) #%>%
  dplyr::show_query()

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
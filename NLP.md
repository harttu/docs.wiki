# Dependency Parsing
## Spacy

```python
doc = nlp("Ensiapuun tullessa korkeat verenpaineet 200/100 ja pneumonia.")
for token in doc:
    print(f"{token.text:15s} {token.lemma_:15s} {token.pos_:10s} {token.tag_:10s} {token.dep_:10s} {str(token.head):15s}  {token.shape_:10s} {token.is_alpha} {token.is_stop}")
```
Esim. verenpaineen arvot saadaan kiinni token.head -ominaisuudella ja nummod-attribuutilla
```
Ensiapuun       Ensiapuun       NOUN       N          obl        tullessa         Xxxxx      True False
tullessa        tulla           VERB       V          ROOT       tullessa         xxxx       True False
korkeat         korkea          ADJ        A          amod       verenpaineet     xxxx       True False
verenpaineet    verenpaineet    NOUN       N          nsubj      tullessa         xxxx       True False
200/100         200/100         NUM        Num        nummod     verenpaineet     ddd/ddd    False False
ja              ja              CCONJ      C          cc         pneumonia        xx         True True
pneumonia       pneumoni        NOUN       N          conj       verenpaineet     xxxx       True False
.               .               PUNCT      Punct      punct      tullessa         .          False False
```
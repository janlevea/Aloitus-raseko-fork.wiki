# Javascript Object Notation
JSON on menetelmä objektien ominaisuuksien tallentamiseen avain-arvo-pareina. JSON-objektit ovat tekstimuotoisia (merkkijonoja) ja ne voidaan tallentaa suoraan tekstitiedostoon joko yksittäisinä objekteina tai objekteista muodostuvana listana. JSON-tuki on Pythonin sisäänrakennettu kirjasto.

## Python sanakirjan tallennus JSON-muotoon
```Python
# Määritellään Python sanakirja
jumppari = {
    'nimi': 'Erkki',
    'pituus': 171,
    'paino': 75.5, 
}

# Luodaan JSON-merkkijono sanakirjasta
json_jumppari = json.dumps(jumppari)
print(json_jumppari)
```
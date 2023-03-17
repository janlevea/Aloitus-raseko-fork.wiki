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
JSON-muotoon muuttaminen on perusteltua silloin, kun tiedot halutaan tallentaa tiedostoon. Tiedostoksi tallennettaessa käytetään metodia `json.dump(data, tiedosto)`, jossa toisena parametrina on tiedosto, johon JSON-objekti (data) halutaan tallentaa. Kirjoittamisen jälkeen tiedosto on muistettava sulkea, jotta sitä voidaan myöhemmin lukea uudelleen. Seuraavassa taulukossa on tiedoston käsittelyyn liittyvät tärkeimmät komennot:

| Komento tai parametri | Tarkoitus |
|---|---|
`open(file, mode)` | Avaa nimetyn tiedoston (file) haluttuun tilaan (mode).
`file.close()` | Sulkee tiedoston file.
`'r'` | Lukutila (moodi = read): Tiedostoa voi vain lukea, mutta ei muokata.
`'w'` | Kirjoitustila (write): Tiedosto ylikirjoitetaan, vanhat tiedot häviävät.
`'a'` | Lisäystila (append): Tallennus tapahtuu tiedoston loppuun, vanhat tiedot säilyvät.
`'x'` | Luontitila (create): Luo uuden tiedoston, antaa virheen, jos ennestään olemassa.

Edellisiin moodeihin voidaan vielä yhdistää `t` -tekstimuoto tai `b` -binäärimuoto. Tekstimuoto on oletus.

## Uuden tiedoston luominen
Perinteistä tapaa noudattaen uusi tiedosto voidaan luoda seuraavasti:

```Python
# Luodaan tiedosto
try:
    file_to_use = open("kuntoilijat.json", "x")
    file_to_use.close() # Suljetaan tiedosto
except:
    print("Tiedosto on jo olemassa") # Tiedosto olemassa tai muu virhe
finally:
    file_to_use.close()
```

## Sanakirjan tallennus JSON-tiedostoksi
Perinteisellä tavalla toteutettu tallennus näyttää seuraavalta:
```Python
# Kirjoitetaan tiedostoon JSON-objekti
file_to_use = open("kuntoilijat.json", "w")
# Muutetaan sanakirja JSON-muotoon ja tallennetaan tiedostoon
json.dump(jumppari, file_to_use, indent=4) 
# indent=4 objektin sisältö tulee eri riveille sisennettynä (ilman indenttiä, koko kasa tulee yhdelle riville)
file_to_use.close()
```

## JSON-tiedoston lukeminen takaisin sanakirjaksi
Perinteisellä tavalla toteutettuna lukuoperaatio on seuraava:
```Python
# Luetaan tiedostosta JSON-objekti
file_to_use = open("kuntoilijat.json", "r")
data = json.load(file_to_use)
file_to_use.close()
print("Luettu data:", data)
```

## Tiedostoon lisääminen with-rakenteen avulla
Seuraavassa esimerkissä on käytetty `with`-rakennetta, joka huolehtii automaattisesti tiedoston sulkemisesta ja muistin siistimisestä kirjoitusoperaation jälkeen:
```Python
# Lisätään toinen JSON-objekti tiedoston loppuun
with open('kuntoilijat.json', 'a') as file_to_use:
    json.dump(jumppari2, file_to_use, indent=4)
```

## Useamman sanakirjan tallennus JSON-tiedostoksi
Sanakirjoista voi muodostaa listan. Listaa puolestaan voi käyttää pinona, josta saadaan ensimmäisenä sinne viimeksi lisätty sanakirja. Luodaan rakenne esim. seuraavasti:
```Python
# Luodaan tyhjä lista pinon perustaksi
jumppari_lista = []

# Määritellään Python sanakirjat
jumppari = {
    'nimi': 'Erkki',
    'pituus': 171,
    'paino': 75.5, 
}
jumppari2 = {
    'nimi': 'Essi',
    'pituus': 165,
    'paino': 60.5,
}

# Lisätään jumpparit listaan
jumppari_lista.append(jumppari)
jumppari_lista.append(jumppari2)
print(jumppari_lista)

# Avataan tiedosto kirjoitustilaan ja tallennetaan lista
with open('kuntoilijat.json', 'w') as file:
    json.dump(jumppari_lista, file, indent=4)

# Avataan tiedosto lukutilaan
with open('kuntoilijat.json', 'r') as file:
    read_data = json.load(file) # Luetaan lista
    last_data = read_data[-1] # Haetaan viimeinen alkio listasta
    print(last_data) # Tulostetaan viimeinen alkio
```

> :bulb: Jos haluaa tehdä JSON-objektilistasta helposti luettavan voi lisätä sarkauksen dump-komentoon: `json.dump(jumppari_lista, file, indent=4)` jolloin saadaan 4 välilyönnin mittainen sisennys.

```json
[
    {
        "nimi": "Erkki",
        "pituus": 171,
        "paino": 75.5
    },
    {
        "nimi": "Essi",
        "pituus": 165,
        "paino": 60.5
    }
]
```
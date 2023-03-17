# Päivämäärät ja kellonajat
Python ei suoraan sisällä päivämäärä-kellonaika tietotyyppejä. Ne saa käyttöön pythonin perusasennukseen kuuluvan kirjaston avulla.

```Python
import datetime # Pythonin sisäinen kirjasto aikamuotojen käsittelyyn

# Päiväyksen muodostaminen
year = 2023
month = 3
day = 17

date = datetime.datetime(year, month, day)

print(date)
```
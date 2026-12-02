# Auschwitz Victims (Chronology of Transports) - Postman

Unofficial Postman collection for the JSON API behind [victims.auschwitz.org](https://victims.auschwitz.org/en/victims), the Auschwitz-Birkenau State Museum's "Information about victims - Chronology of Transports to KL Auschwitz".

Found in the site's own front end, December 2026. Undocumented, so it may change. No key needed.

## Import
In Postman: **Import > Link** and paste
`https://raw.githubusercontent.com/mikeyeves/Auschwitz-Victims-Postman/main/Auschwitz_Victims_Chronology.postman_collection.json`

## Use
`GET https://chronologia-django.lm.r.appspot.com//people/search/?pattern=Hausmann` returns an array of people. Field names are Polish (`nazwisko` surname, `imie` given name, `data_ur` date of birth, `miejsce_ur` birthplace, `numer_auschwitz` camp number, `los_data` fate events). The search is a substring match and can take 10-30 seconds.

People killed on arrival were mostly never registered, so many deportees are missing. Check Yad Vashem and the Arolsen Archives too.

## Please be polite
These are records of murdered people. Send one request at a time and cite the Auschwitz-Birkenau State Museum. Not affiliated with the Museum.

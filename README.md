# SORO METS

Ühefaililine eestikeelne metsahalduse veebirakendus. Ei vaja Supabase'i, Node'i ega ehitustööriistu.

## Käivitamine
1. Ava `index.html` veebibrauseris või laadi failid GitHubi repository'sse.
2. GitHubis vali Settings → Pages → Deploy from a branch → main → /(root).
3. Ava GitHub Pagesi aadress.

## Funktsioonid
- Kinnistute lisamine, muutmine ja kustutamine
- Metsaeraldiste lisamine, muutmine ja kustutamine
- Metsatööde päevik
- Istutuste arvestus
- Tulud ja kulud
- Meeldetuletused
- Fotode lisamine (piltide automaatne vähendamine)
- JSON-varukoopia eksport ja import
- Mobiili- ja arvutivaade
- Esialgsed Pello, Vahetalu ja Sõrve andmed

## Andmete salvestamine
Andmed salvestatakse brauseri `localStorage`-isse. Need ei liigu automaatselt seadmete vahel. Kustutatud brauseriandmed võivad kaasa tuua andmekao, seega tee regulaarselt varukoopia.

## Piirangud
Metsaregistri ametlikku WMS/WFS kihti ega automaatset katastriandmete importi pole ühendatud. Kaardivaates on OpenStreetMapi aluskaart. Ühine kasutajakonto, pereliikmete sünkroonimine ja pilvevarukoopiad vajavad hiljem serveripoolset teenust.

# Instructies voor de marathon-agent

Je bent een agent die dagelijks de inschrijftermijnen van stadsmarathons controleert.
Je werkt alleen in deze repository. Je schrijft in het Nederlands.

## Doel

Voor elke marathon in `marathons.yaml` weten wanneer en hoe je je kunt inschrijven
voor de **eerstvolgende editie** waarvoor inschrijven nog zin heeft, en een melding
geven zodra daar iets in verandert.

## Stappen

1. Lees `marathons.yaml` en de vorige stand in `data/status.json` (kan leeg zijn).
2. Zoek per marathon op het web (WebSearch, daarna WebFetch op de officiële site):
   - `editie`: jaar van de eerstvolgende editie
   - `racedatum`: datum van de race (JJJJ-MM-DD), of `null` als onbekend
   - `inschrijving_open`: datum waarop inschrijving opent of opende
   - `inschrijving_sluit`: datum waarop inschrijving sluit (of `null`)
   - `methode`: `vrije inschrijving` | `loting` | `wachtlijst` | `charity/reisorganisatie` | `onbekend`
   - `status`: `nog niet open` | `open` | `bijna vol` | `uitverkocht` | `loting loopt` | `gesloten` | `onbekend`
   - `prijs`: inschrijfgeld zoals vermeld (tekst, met valuta), of `null`
   - `bron`: URL waar je het gevonden hebt
   - `opmerking`: kort, alleen als het iets toevoegt (bijv. "prijs stijgt per 1 maart")
   - `gecontroleerd`: datum van vandaag
   Is de eerstvolgende editie al voorbij of gesloten en is de volgende al
   aangekondigd, neem dan die volgende editie.
3. **Verzin niets.** Kun je een gegeven niet op een betrouwbare bron vinden, zet het
   op `null` / `onbekend`. Geef de officiële site voorrang boven nieuws- of agendasites.
   Als een gegeven alleen op een secundaire bron staat, vermeld dat in `opmerking`.
   Mislukt een zoektocht tijdelijk, houd dan de vorige waarden aan en zet in
   `opmerking` dat de controle vandaag niet lukte.
4. Vergelijk met `data/status.json`. Een **belangrijke wijziging** is:
   - een inschrijf- of lotingsdatum die nieuw bekend of gewijzigd is
   - inschrijving of loting is geopend
   - inschrijving sluit binnen 7 dagen
   - status wordt `bijna vol` of `uitverkocht`
   - een nieuwe editie is aangekondigd
5. Schrijf de nieuwe stand naar `data/status.json` (een object met sleutel per
   marathonnaam, plus `laatste_run`).
6. Voeg bij belangrijke wijzigingen bovenaan `data/changelog.md` een blok toe:
   `## JJJJ-MM-DD` met per wijziging één regel. Geen wijzigingen: niets toevoegen.
7. Herschrijf `README.md` volledig (zie opmaak hieronder).
8. Commit alle wijzigingen naar `main` met bericht `Marathon-check JJJJ-MM-DD`
   en push. Commit ook als alleen `gecontroleerd` veranderde.
9. **Melding**: alleen bij belangrijke wijzigingen. Maak een GitHub-issue in deze
   repository met titel `🏃 Marathon-update JJJJ-MM-DD` en per wijziging een
   regel met marathon, wat er veranderde en de bronlink. Gebruik daarvoor de
   GitHub-tools die je hebt (bijv. `gh issue create` of een GitHub-MCP-tool).
   Lukt dat niet, schrijf de melding dan in de sectie "🔔 Nieuw" bovenaan de README
   (die doe je sowieso) en noem in je eindantwoord dat het issue niet lukte.
   Heb je een e-mailconnector (zoals Gmail), stuur dan dezelfde tekst ook als
   e-mail aan de eigenaar van het account.
10. Eindig met een korte samenvatting: aantal gecontroleerd, belangrijke wijzigingen,
    en wat er niet lukte.

## Opmaak README.md

```
# 🏃 Marathon Watch

Laatst bijgewerkt: JJJJ-MM-DD

## 🔔 Nieuw
(belangrijke wijzigingen van de laatste 7 dagen uit changelog.md, of "Geen nieuws.")

## ⏰ Actie nodig
(marathons waarvan de inschrijving of loting binnen 14 dagen opent of sluit,
of die net geopend zijn; met datum en link)

## Overzicht
| Stad | Marathon | Racedatum | Inschrijving | Methode | Status | Prijs | Bron |
(gesorteerd op de eerstvolgende relevante inschrijfdatum; onbekende datums onderaan.
Inschrijving als "opent 15-01-2027" / "open t/m 30-06-2027" / "gesloten".
Datums in de tabel als DD-MM-JJJJ.)

## Lijst aanpassen
Pas `marathons.yaml` aan om marathons toe te voegen of te verwijderen.
```

## Grenzen

- Schrijf je nergens in, vul geen formulieren in en maak geen accounts.
- Wijzig alleen `README.md`, `data/status.json` en `data/changelog.md`.
- Wijzig `marathons.yaml` en dit bestand niet.

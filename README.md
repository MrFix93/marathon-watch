# 🏃 Marathon Watch

Een geplande Claude-taak op de Mac van de eigenaar controleert elke dag om 08:00 (Nederlandse tijd) de
inschrijftermijnen van de stadsmarathons in [`marathons.yaml`](marathons.yaml)
en werkt deze pagina bij. Op maandag zoekt hij ook naar marathons die nog niet op de lijst staan. Bij belangrijke wijzigingen maakt hij een issue aan.

_Nog niet gecontroleerd: de eerste run vult dit overzicht._

- Werkwijze van de agent: [`INSTRUCTIONS.md`](INSTRUCTIONS.md)
- Historie: [`data/changelog.md`](data/changelog.md)

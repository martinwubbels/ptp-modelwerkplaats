# PTP Modelwerkplaats

Client-side webapp voor kandidaat-notarissen om geanonimiseerde Word-modellen te analyseren, Codex/PTP-vragenlijsten voor te bereiden en modelversies bij te houden.

Draait volledig in de browser (Chrome/Edge op Windows). Geen backend, geen API-kosten, geen installatie. Alle verwerking van Word-bestanden, register en exports gebeurt lokaal.

## Publicatie via GitHub Pages

1. Upload de inhoud van deze map (of alleen `index.html`) naar de `docs/`-map (of root) van je repository.
2. Zet in de repository-instellingen **GitHub Pages** aan op de branch met de `docs/`-map (of root).
3. De app is dan bereikbaar op `https://<gebruikersnaam>.github.io/<repo>/`.

De huidige publicatie op `https://martinwubbels.github.io/ptp-modelwerkplaats/` blijft intact totdat je deze nieuwe versie hebt getest en eventueel vervangt.

## Workflow

1. **Bron inlezen** — Kies een geanonimiseerd `.docx`. Vul model-ID, versie, vragenlijst (bijv. 2001), dossiersoort en beoogd gebruik in. Optioneel: hergebruik een bestaande hoofdvraag.
2. **Analyseopdracht** — Kopieer de gegenereerde opdracht naar Grok of ChatGPT. Vraag om het resultaat in het vaste JSON-formaat.
3. **Resultaat beoordelen** — Plak de JSON of open een JSON-bestand. Controleer vragenlijst, keuzematrix, open punten en Word-wijzigingen. Selecteer welke veilige wijzigingen je wilt toepassen.
4. **Conceptpakket** — Download één ZIP met:
   - oorspronkelijk Word-bestand
   - herzien Word-concept (alleen veilige wijzigingen)
   - vragenlijst, keuzematrix, coderegister, wijzigingslog
   - concept-TSV voor AutoHotkey v5.7 (lijst 2001)
   - test- en vrijgaveoverzicht
5. **Modellenregister** — Tabblad met één regel per model, aanklikbare versiegeschiedenis, zoeken/filteren op status. Lokaal opgeslagen. Export/herstel via JSON. Import van bestaande `REGISTER_MODELLEN.csv`.

## Codex / AutoHotkey v5.7

- TSV voor lijst 2001: exacte kolommen `ID | Ouder-ID | Vraag | Hulptekst | Soort vraag | Actie | Bestaande code`, UTF-8 met BOM, CRLF.
- Nieuw modelblok: alle regels `NIEUW`.
- Bestaand model uitbreiden: hoofdvraag `HERGEBRUIK` + bevestigde code, nieuwe vragen `NIEUW` onder die ouder.
- De app voert niets in Codex in. Controleer eerst de juiste lijst en een proefvraag, daarna syntaxis, menu’s, subvragen, opslag en volledige Word-uitvoer in Windows/RDP.

## Fictief voorbeeld

Zie `sample_model.docx` en `example_analysis.json` (en `example_analysis_reuse.json`) om de hele workflow te testen zonder echte dossiers.

## Privacy

Publiceer uitsluitend de appcode. Gebruik alleen fictieve of geanonimiseerde gegevens voor tests. Het register en alle verwerking blijven lokaal in de browser.
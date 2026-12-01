# Automatische analyse

GitHub Pages publiceert de browserapp vanuit `docs/`. Voor automatische analyse kan deze Worker op een eigen Cloudflare-account draaien. Stel `OPENAI_API_KEY` en `PTP_ACCESS_TOKEN` in als Worker-geheimen. Gebruik als toegangscode minstens 32 willekeurige tekens. Deel beide waarden alleen via de daarvoor bestemde invoer. Optioneel stelt `PTP_OPENAI_MODEL` het gebruikte model in.

Vul in de app het HTTPS-adres van de Worker in met `/analyse` erachter, en de toegangscode. De Worker aanvaardt alleen verzoeken vanaf de GitHub Pages-origin met een geldige toegangscode. De Worker stuurt modeltekst en intake naar OpenAI. Gebruik geanonimiseerde modellen. De OpenAI API kan gebruikskosten rekenen.

Zonder gekoppelde Worker werkt de route **Analyse via ChatGPT**. Het inlezen, verwerken en downloaden van Word en TSV gebeurt in de browser.

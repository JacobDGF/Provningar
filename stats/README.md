# Statistik

Så här används [Prövningar](https://xn--prvningar-17a.se). Siffrorna samlas in av
appens egen räknare (`collector/`) och skrivs hit av
[`.github/workflows/stats.yml`](../.github/workflows/stats.yml) en gång per dygn — det
finns ingen instrumentpanel någon annanstans, och ingen tredje part som ser besökarna.

**Filen är genererad.** Ändringar här skrivs över vid nästa körning; räkningen ändras i
`collector/worker.js` och i `src/lib/analytics.ts`.

## Senaste 30 dygnen (t.o.m. 2026-12-10)

| Besök | Sidvisningar | Till anmälan |
| ----- | ------------ | ------------ |
| 76 | 218 | 40 |

### Per dygn

| Dygn | Besök | Sidvisningar | Till anmälan |
| ---- | ----- | ------------ | ------------ |
| 2026-12-10 | 4 | 17 | 2 |
| 2026-12-09 | 3 | 5 | 9 |
| 2026-12-08 | 0 | 8 | 4 |
| 2026-12-07 | 1 | 2 | 0 |
| 2026-12-06 | 1 | 1 | 0 |
| 2026-12-05 | 2 | 2 | 2 |
| 2026-12-04 | 3 | 7 | 0 |
| 2026-12-03 | 1 | 3 | 0 |
| 2026-12-02 | 2 | 4 | 1 |
| 2026-12-01 | 1 | 1 | 0 |
| 2026-11-30 | 1 | 1 | 0 |
| 2026-11-29 | 2 | 11 | 0 |
| 2026-11-28 | 1 | 5 | 0 |
| 2026-11-27 | 2 | 11 | 1 |
| 2026-11-26 | 5 | 18 | 3 |
| 2026-11-25 | 1 | 2 | 0 |
| 2026-11-24 | 6 | 6 | 1 |
| 2026-11-23 | 4 | 14 | 6 |
| 2026-11-21 | 3 | 5 | 0 |
| 2026-11-20 | 3 | 3 | 0 |
| 2026-11-19 | 3 | 5 | 1 |
| 2026-11-18 | 5 | 13 | 3 |
| 2026-11-17 | 4 | 9 | 1 |
| 2026-11-16 | 1 | 1 | 1 |
| 2026-11-15 | 3 | 5 | 4 |
| 2026-11-14 | 2 | 7 | 1 |
| 2026-11-13 | 4 | 6 | 0 |
| 2026-11-12 | 5 | 32 | 0 |
| 2026-11-11 | 3 | 14 | 0 |

### Flikar

| Namn | Antal |
| ---- | ----- |
| Upptäck | 158 |
| Mina prövningar | 19 |
| Community | 16 |
| AI-prövning | 12 |
| Historik | 10 |
| Profil | 3 |

### Händelser

| Namn | Antal |
| ---- | ----- |
| Prövning öppnad | 108 |
| Till anmälan | 40 |
| AI-fråga ställd | 4 |
| Kalenderfil hämtad | 2 |
| Prövning sparad | 2 |
| Bevakning skapad | 1 |

### Kommuner i öppnade prövningar

| Namn | Antal |
| ---- | ----- |
| Stockholm | 41 |
| Sollentuna | 28 |
| Södertälje | 20 |
| Laholm | 15 |
| Göteborg | 9 |
| Hudiksvall | 6 |
| Örebro | 6 |
| Eskilstuna | 5 |
| Vetlanda | 5 |
| Malmö | 4 |

### Ämnen

| Namn | Antal |
| ---- | ----- |
| Flera ämnen | 43 |
| Engelska | 16 |
| Matematik | 16 |
| Fysik | 13 |
| Kemi | 10 |
| Moderna språk | 6 |
| Svenska | 3 |
| Samhällskunskap | 2 |
| Svenska för invandrare | 1 |
| Svenska som andraspråk | 1 |

## Vad som inte står här

Inga besökar-id, inga IP-adresser, ingen user agent och ingen fritext — det som skrivs i
sökrutan eller till AI-prövning lämnar aldrig enheten. Raderna är summor per dygn, så två
besök går inte att skilja åt ens i råtabellen, och "besök" räknas en gång per
webbläsarsession utan något som följer med till nästa. Statistiken finns bara för dem som
sagt ja i appens samtyckesruta.

<sub>Uppdaterad 2026-12-10T16:57:18.355Z.</sub>

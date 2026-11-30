# Statistik

Så här används [Prövningar](https://xn--prvningar-17a.se). Siffrorna samlas in av
appens egen räknare (`collector/`) och skrivs hit av
[`.github/workflows/stats.yml`](../.github/workflows/stats.yml) en gång per dygn — det
finns ingen instrumentpanel någon annanstans, och ingen tredje part som ser besökarna.

**Filen är genererad.** Ändringar här skrivs över vid nästa körning; räkningen ändras i
`collector/worker.js` och i `src/lib/analytics.ts`.

## Senaste 30 dygnen (t.o.m. 2026-11-30)

| Besök | Sidvisningar | Till anmälan |
| ----- | ------------ | ------------ |
| 86 | 327 | 36 |

### Per dygn

| Dygn | Besök | Sidvisningar | Till anmälan |
| ---- | ----- | ------------ | ------------ |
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
| 2026-11-10 | 6 | 15 | 1 |
| 2026-11-09 | 2 | 10 | 2 |
| 2026-11-08 | 1 | 1 | 0 |
| 2026-11-07 | 1 | 1 | 0 |
| 2026-11-06 | 2 | 4 | 2 |
| 2026-11-05 | 8 | 20 | 4 |
| 2026-11-04 | 3 | 3 | 2 |
| 2026-11-03 | 1 | 1 | 0 |
| 2026-11-02 | 2 | 100 | 1 |
| 2026-11-01 | 2 | 4 | 2 |

### Flikar

| Namn | Antal |
| ---- | ----- |
| Upptäck | 183 |
| Mina prövningar | 42 |
| Community | 40 |
| AI-prövning | 28 |
| Historik | 27 |
| Profil | 7 |

### Händelser

| Namn | Antal |
| ---- | ----- |
| Prövning öppnad | 109 |
| Till anmälan | 36 |
| AI-fråga ställd | 6 |
| Kalenderfil hämtad | 2 |
| Prövning sparad | 2 |
| Bevakning skapad | 1 |

### Kommuner i öppnade prövningar

| Namn | Antal |
| ---- | ----- |
| Stockholm | 48 |
| Sollentuna | 26 |
| Södertälje | 19 |
| Örebro | 11 |
| Laholm | 10 |
| Göteborg | 9 |
| Eskilstuna | 7 |
| Malmö | 4 |
| Hudiksvall | 2 |
| Linköping | 2 |

### Ämnen

| Namn | Antal |
| ---- | ----- |
| Flera ämnen | 33 |
| Matematik | 29 |
| Engelska | 15 |
| Fysik | 14 |
| Kemi | 11 |
| Naturkunskap | 2 |
| Samhällskunskap | 2 |
| Svenska | 2 |
| Biologi | 1 |
| Moderna språk | 1 |

## Vad som inte står här

Inga besökar-id, inga IP-adresser, ingen user agent och ingen fritext — det som skrivs i
sökrutan eller till AI-prövning lämnar aldrig enheten. Raderna är summor per dygn, så två
besök går inte att skilja åt ens i råtabellen, och "besök" räknas en gång per
webbläsarsession utan något som följer med till nästa. Statistiken finns bara för dem som
sagt ja i appens samtyckesruta.

<sub>Uppdaterad 2026-11-30T11:48:58.598Z.</sub>

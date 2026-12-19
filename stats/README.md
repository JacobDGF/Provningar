# Statistik

Så här används [Prövningar](https://xn--prvningar-17a.se). Siffrorna samlas in av
appens egen räknare (`collector/`) och skrivs hit av
[`.github/workflows/stats.yml`](../.github/workflows/stats.yml) en gång per dygn — det
finns ingen instrumentpanel någon annanstans, och ingen tredje part som ser besökarna.

**Filen är genererad.** Ändringar här skrivs över vid nästa körning; räkningen ändras i
`collector/worker.js` och i `src/lib/analytics.ts`.

## Senaste 30 dygnen (t.o.m. 2026-12-19)

| Besök | Sidvisningar | Till anmälan |
| ----- | ------------ | ------------ |
| 67 | 157 | 34 |

### Per dygn

| Dygn | Besök | Sidvisningar | Till anmälan |
| ---- | ----- | ------------ | ------------ |
| 2026-12-18 | 1 | 1 | 0 |
| 2026-12-17 | 1 | 1 | 0 |
| 2026-12-16 | 6 | 9 | 1 |
| 2026-12-15 | 2 | 5 | 0 |
| 2026-12-14 | 7 | 11 | 4 |
| 2026-12-13 | 2 | 2 | 0 |
| 2026-12-11 | 1 | 1 | 0 |
| 2026-12-10 | 5 | 18 | 2 |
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

### Flikar

| Namn | Antal |
| ---- | ----- |
| Upptäck | 112 |
| Mina prövningar | 15 |
| Community | 13 |
| AI-prövning | 7 |
| Historik | 7 |
| Profil | 3 |

### Händelser

| Namn | Antal |
| ---- | ----- |
| Prövning öppnad | 79 |
| Till anmälan | 34 |
| Kalenderfil hämtad | 4 |
| AI-fråga ställd | 3 |
| Prövning sparad | 2 |
| Bevakning skapad | 1 |

### Kommuner i öppnade prövningar

| Namn | Antal |
| ---- | ----- |
| Stockholm | 40 |
| Sollentuna | 23 |
| Laholm | 11 |
| Södertälje | 10 |
| Hudiksvall | 6 |
| Vetlanda | 5 |
| Eskilstuna | 4 |
| Göteborg | 4 |
| Östersund | 3 |
| Kalmar | 2 |

### Ämnen

| Namn | Antal |
| ---- | ----- |
| Flera ämnen | 36 |
| Matematik | 11 |
| Engelska | 10 |
| Fysik | 7 |
| Moderna språk | 7 |
| Kemi | 4 |
| Svenska | 4 |
| Samhällskunskap | 1 |
| Svenska för invandrare | 1 |
| Svenska som andraspråk | 1 |

## Vad som inte står här

Inga besökar-id, inga IP-adresser, ingen user agent och ingen fritext — det som skrivs i
sökrutan eller till AI-prövning lämnar aldrig enheten. Raderna är summor per dygn, så två
besök går inte att skilja åt ens i råtabellen, och "besök" räknas en gång per
webbläsarsession utan något som följer med till nästa. Statistiken finns bara för dem som
sagt ja i appens samtyckesruta.

<sub>Uppdaterad 2026-12-19T08:02:48.121Z.</sub>

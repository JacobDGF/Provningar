# Statistik

Så här används [Prövningar](https://xn--prvningar-17a.se). Siffrorna samlas in av
appens egen räknare (`collector/`) och skrivs hit av
[`.github/workflows/stats.yml`](../.github/workflows/stats.yml) en gång per dygn — det
finns ingen instrumentpanel någon annanstans, och ingen tredje part som ser besökarna.

**Filen är genererad.** Ändringar här skrivs över vid nästa körning; räkningen ändras i
`collector/worker.js` och i `src/lib/analytics.ts`.

## Senaste 30 dygnen (t.o.m. 2027-01-02)

| Besök | Sidvisningar | Till anmälan |
| ----- | ------------ | ------------ |
| 39 | 82 | 25 |

### Per dygn

| Dygn | Besök | Sidvisningar | Till anmälan |
| ---- | ----- | ------------ | ------------ |
| 2027-01-01 | 0 | 0 | 1 |
| 2026-12-23 | 1 | 4 | 1 |
| 2026-12-20 | 3 | 5 | 1 |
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

### Flikar

| Namn | Antal |
| ---- | ----- |
| Upptäck | 59 |
| Mina prövningar | 8 |
| Community | 7 |
| AI-prövning | 4 |
| Historik | 3 |
| Profil | 1 |

### Händelser

| Namn | Antal |
| ---- | ----- |
| Prövning öppnad | 55 |
| Till anmälan | 25 |
| Kalenderfil hämtad | 2 |

### Kommuner i öppnade prövningar

| Namn | Antal |
| ---- | ----- |
| Stockholm | 27 |
| Sollentuna | 16 |
| Laholm | 9 |
| Hudiksvall | 6 |
| Södertälje | 6 |
| Vetlanda | 5 |
| Östersund | 3 |
| Falun | 2 |
| Kalmar | 2 |
| Tyresö | 2 |

### Ämnen

| Namn | Antal |
| ---- | ----- |
| Flera ämnen | 28 |
| Fysik | 8 |
| Moderna språk | 7 |
| Engelska | 4 |
| Kemi | 3 |
| Matematik | 2 |
| Svenska | 2 |
| Svenska som andraspråk | 1 |

## Vad som inte står här

Inga besökar-id, inga IP-adresser, ingen user agent och ingen fritext — det som skrivs i
sökrutan eller till AI-prövning lämnar aldrig enheten. Raderna är summor per dygn, så två
besök går inte att skilja åt ens i råtabellen, och "besök" räknas en gång per
webbläsarsession utan något som följer med till nästa. Statistiken finns bara för dem som
sagt ja i appens samtyckesruta.

<sub>Uppdaterad 2027-01-02T09:17:44.077Z.</sub>

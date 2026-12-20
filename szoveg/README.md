# A 60 perces nyugtató szöveg

Ebben a mappában van a felolvasandó szöveg, fejezetenként külön fájlban.
A hang: Zsófi („Zsófia – Soft and Inviting”), eleven_v4 modell, a második ElevenLabs fiókból.

## Fejezetek

| # | Fájl | Téma | Becsült perc |
|---|------|------|-------------:|
| 1 | `01_megerkezes.md` | Megérkezés | 4 |
| 2 | `02_legzes.md` | A légzés lassítása | 7 |
| 3 | `03_testpasztazas.md` | Testpásztázás | 10 |
| 4 | `04_biztonsagos_hely.md` | A biztonságos hely (tópart) | 8 |
| 5 | `05_gondolatok_elengedese.md` | A gondolatok elengedése (felhők) | 8 |
| 6 | `06_kedvesseg_onmagunk_fele.md` | Kedvesség önmagunk felé | 8 |
| 7 | `07_megnyugtato_mondatok.md` | Megnyugtató mondatok | 6 |
| 8 | `08_csendes_pihenes.md` | Csendes pihenés | 5 |
| 9 | `09_visszateres.md` | Visszatérés | 4 |

A becslés kb. 95 szó/perc lassú beszéddel és a szünetekkel számol.
A pontos hossz csak a hang elkészülte után derül ki; a szünetek hosszával lehet finomhangolni.

## Jelölések

- A `---` vonal feletti rész (cím, becsült hossz, megjegyzés) **nem** kerül felolvasásra.
- `[szünet: N]` = N másodperc csend. Ezt **nem** az ElevenLabs olvassa fel:
  a hangot a szünetek mentén darabokra generáljuk, és a csendet utólag, a vágáskor tesszük be.
  Így a szünet pontos, és nem függ attól, hogy a hangmodell mennyit vár.
- Egy sor = egy rövid mondat. A rövid mondatok lassú, tiszta beszédet adnak, ez a hallást is segíti.

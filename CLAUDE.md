# AnonymusAI Media

## Cél
60 perces, megnyugtató, szorongásoldó, magyar nyelvű hanganyag és videó YouTube-ra, ElevenLabs hanggal.
Először kézi próba Laszlo számára, később automatizált folyamat.

## Folyamat
1. Szöveg megírása fejezetekre bontva
2. Hang generálása fejezetenként (ElevenLabs)
3. Háttérzene hozzáadása
4. Összefűzés videóvá
5. Feltöltés YouTube-ra (csak jóváhagyással)

## Eszközök
- **ElevenLabs:** a második fiók („ElevenLabs” kapcsoló), nem a BL3Labs fiók.
- **GitHub Actions:** az automatizáláshoz.
- **YouTube Data API:** a feltöltéshez.
- **VS Code:** helyi szerkesztés és a `.env` fájl kezelése.

## Szabályok
- API-kulcs csak helyi `.env` fájlban vagy GitHub Secretsben lehet. Soha nem kerül kódba, chatbe vagy commitba.
- A `.env` fájl soha nem kerül a repóba (legyen a `.gitignore`-ban).
- Push, YouTube-feltöltés és bármilyen nyilvános közzététel csak Laszlo jóváhagyásával.

## Nyelv és tanulás
- Laszlóval magyarul kommunikálj.
- Laszlo tanulni szeretne: minden lépésnél röviden magyarázd el, mit csinálsz, mit nem, és miért.
- Mondd ki, melyik eszközt mire használjuk: Claude (tervezés, beszélgetés), Claude Code (kód és automatizálás a repóban), VS Code (helyi szerkesztés), GitHub (verziókezelés, Secrets, Actions).

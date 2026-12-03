# CrazyGames requirements check (3 Dec 2026)

Checked against https://docs.crazygames.com/requirements/ and https://pegi.info/what-do-the-labels-mean

## Content (PEGI 12)
| Item | Status |
|---|---|
| Illegal drugs, alcohol, tobacco (always PEGI 16+) | Pass: replaced with sneakers, glow-crates, mixtapes; no smoking |
| Violence: must be non-realistic towards human-like characters | Pass: paint guns, cartoon knockouts, no blood, everyone gets back up |
| Bad language | Pass: none found in text or rap lyrics |
| Gambling | Pass: none |
| Crime theme (car theft, police chases, unlicensed trading) | Judgment call by CrazyGames QA |
| Not aimed at kids | Pass |

## Basic Launch
| Item | Status |
|---|---|
| Initial download 50 MB or less | Pass: about 90 KB, one file |
| English | Pass |
| Readable at 800x450 to 1920x1080 | Pass after fix (footer overlap on short screens) |
| Physics same at 144/165 Hz | Pass: fixed 60 Hz timestep |
| No custom fullscreen button | Fixed: removed |
| Avoid Escape key | Fixed: pause is P only |
| Originality | Fixed: removed "GTA 2-inspired" from the menu |
| No external ads, links or login | Pass |
| No console errors | Pass in headless Chromium |
| user-select: none for tablets | Fixed: added |

## Still needed for Full Launch
- CrazyGames SDK: gameplayStart/gameplayStop, midgame ads at natural breaks, mute while ads play
- Use SDK system info instead of `pointer:coarse` to choose touch controls
- Consider landing straight in gameplay (1 click is the maximum allowed)

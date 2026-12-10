# Golden Hour

A browser visual novel in episodes about Marco Hale. He's 41, he used to teach shop class, and today is his first shift as a rookie paramedic in Los Angeles. You get a tough preceptor, a crew that turns into family, and a day that goes from funny to devastating and back to warm by golden hour. It takes about 15 minutes to play, and your choices change how Ruth, the crew and your daughter Lily remember the day.

## Episodes
1. **Day One at Forty-One**: Marco's first shift on Rescue 27.
2. **Night Shift**: three weeks in. A veteran under the freeway, a 3 a.m. birthday, a mistake on the 101, and sunrise at Griffith. Your Episode 1 choices carry over.

## Play
**▶ https://bmkoscak.github.io/golden-hour/**

Or run `python -m http.server` in this folder and open `http://localhost:8000`.

Controls: click, Space or Enter to advance. Press 1–3 to pick a choice.

## Art
All art is meant to come from **Nano Banana 3**. See `NANO_BANANA_3_PROMPTS.md` for the style bible, the character sheets, and every filename. Put images in `assets/bg/` and `assets/char/`. Any file you haven't added yet uses built-in placeholder art, and the in-game **Art Checklist** shows what's been found.

## Writing more episodes
The whole story is the `S` array in `index.html`. Each step is one plain object: `{bg}`, `{show:[id,pos,expr]}`, `{say,t}`, `{narr}`, `{think}`, `{radio}`, `{card:[time,place,sub]}`, `{phone:"open"}`, `{text:["them",msg]}`, `{choice:[{t,set,go}]}`, `{cond,go}`, `{label}`, `{jump}`, `{end}`. To add a character, give them a `CAST` entry. To add a location, give it a `BGS` entry.

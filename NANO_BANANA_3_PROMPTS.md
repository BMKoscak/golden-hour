# Golden Hour: Nano Banana 3 Art Pack

This pack has every image Episode 1 needs, with the exact filename for each. Put them in `assets/bg/` and `assets/char/`. Any file you haven't made yet shows as placeholder art, so you can add images bit by bit and replay to see them in place. The in-game **Art Checklist** marks each file it has found.

Use **Google Flow** or the **Gemini app** with Nano Banana 3. For the character work, these NB3 features matter most:
- **Multiple reference images.** Each character gets one reference sheet, and you attach it to every expression prompt for that character. This keeps the face the same across the whole episode.
- **Transparent background.** Use it for every character sprite.
- **Select / multi-turn edits.** If an expression comes out slightly wrong, select the face and fix it rather than regenerating the whole image. The rest of the image stays as it was.

---

## 1. Style bible (paste this at the start of EVERY prompt)

> **STYLE:** Painterly semi-realistic 2D illustration, prestige graphic-novel look, soft brush texture, warm cinematic Los Angeles light. Golden-hour palette of amber, coral and dusty violet, with deep warm shadows. Gentle film grain, subtle rim lighting. Grounded, human, hopeful mood. Characters drawn as real working adults, not glamorized. No text, no logos, no real fire-department insignia. Badges and patches stay generic and unreadable.

Make your first image (`title.png`) with this style. Then **attach `title.png` as a style reference** to every later prompt. This does more for consistency than any amount of prompt wording.

---

## 2. Character reference sheets (make these first, do not put them in the game)

Make one sheet per character. Save each one somewhere outside `assets/`, for example `refs/ruth_sheet.png`.

**Prompt template:**
> [STYLE] Character reference sheet on plain light-grey background: front view, three-quarter view, and three small head close-ups (neutral, smiling, serious). Same person in every view. Full uniform visible. [CHARACTER DESCRIPTION]

| id | Character description |
|---|---|
| ruth | Ruth Okafor, 52, Nigerian-American paramedic preceptor. Short natural grey-flecked hair, reading glasses pushed up on her head. Calm, unreadable face with laugh lines she rarely uses. Navy EMS uniform shirt with sleeves rolled, worn trauma shears in her cargo pocket. Stocky, grounded posture. |
| theo | Theo Park, 24, Korean-American rookie paramedic. Neat undercut, black hair, slightly too-perfect crisp new navy uniform. Earnest, eager face, the "trying very hard" energy of a top student. Lean build. |
| biscuit | "Biscuit" Alvarez, 35, Mexican-American fire engineer and station cook. Big, warm, broad-shouldered, short beard, curly dark hair, laugh lines. Navy station t-shirt, a dish towel over one shoulder. |
| walter | Walter Abernathy, 84, slight elderly white man. Thin white hair combed neatly, wire glasses, beige cardigan over a collared shirt. Kind, a bit embarrassed. |
| mia | Mia, 8, Korean-American girl. Dark hair in a slightly messy ponytail, oversized hoodie, sneakers. |
| rosa | Rosa Delgado, 60s, Mexican-American woman. Silver-streaked hair pinned back, an apron over a cardigan, reading glasses on a chain. |
| marco *(optional, for title/key art)* | Marco Hale, 41, rookie paramedic, ex-shop teacher. Mixed heritage, salt-and-pepper stubble, tired kind eyes, sturdy hands. Brand-new navy uniform, creases still visible. |

---

## 3. Character sprites → `assets/char/`

**Settings:** transparent background, portrait **3:4**, 2K. Attach **that character's sheet** and `title.png` as references.

**Prompt template:**
> [STYLE] Visual novel character sprite, waist-up, facing slightly toward camera, centered, full head and shoulders with space above head. Transparent background. Same person as the reference sheet. Expression: [EXPRESSION]. Soft warm key light from the left.

| Filename | Expression |
|---|---|
| `ruth_neutral.png` | composed, attentive, the look of someone assessing a scene |
| `ruth_stern.png` | firm, eyebrows slightly lowered, no-nonsense, arms crossed |
| `ruth_smile.png` | a rare dry half-smile, one corner of the mouth |
| `ruth_soft.png` | gentle, eyes kind and tired, the face she uses with grieving families |
| `theo_neutral.png` | attentive, standing very straight |
| `theo_nervous.png` | trying to look confident and failing a bit, tight smile, hand rubbing back of neck |
| `theo_grin.png` | big open genuine grin, relieved |
| `biscuit_neutral.png` | relaxed, thoughtful, dish towel on shoulder |
| `biscuit_grin.png` | huge warm laugh, eyes crinkled, holding a ladle |
| `walter_neutral.png` | slightly shaken, sitting posture, hands on knees, polite smile |
| `walter_smile.png` | fond, glowing, thinking about his wife |
| `mia_scared.png` | frightened, shoulders hunched up by her ears, hands on knees (tripod position), breathing hard |
| `mia_smile.png` | relieved, unimpressed eye-roll smile, nebulizer mask pushed down onto her chin |
| `rosa_grief.png` | quiet devastation, hands holding a dish towel to her chest, eyes wet |
| `lily_avatar.png` | **1:1, NOT transparent.** Phone contact photo: Lily, 16, Marco's daughter, sarcastic smirk, peace sign, selfie angle, bedroom fairy lights behind her |

**Tip:** once one expression for a character looks right, open it and use the **Select** feature on the face. Prompt "change only the expression to [X]" and the hair, uniform and lighting stay identical.

---

## 4. Backgrounds → `assets/bg/`

**Settings:** **16:9**, 2K (upscale to 4K if you want), no people. Attach `title.png` as a style reference.

**Prompt template:**
> [STYLE] Visual novel background, wide establishing shot, no people, eye-level camera, clear empty space in the lower-middle for characters to stand. [SCENE]

| Filename | Scene |
|---|---|
| `title.png` | **Make this first.** Rooftop view over Los Angeles at golden hour. A red rescue ambulance parked below, palm trees silhouetted, sun low and enormous, hazy hills. Two old lawn chairs and a cooler on the roof edge. Epic, warm and hopeful. Leave empty sky in the upper-middle for the title text. |
| `apt_kitchen_dawn.png` | Small Silver Lake apartment kitchen, 5:50 a.m., blue-violet pre-dawn light through a window, a single warm under-cabinet light, a steaming coffee machine, a folded new navy uniform on a chair, a teenager's sneakers by the door. |
| `station_bay.png` | Inside a Los Angeles fire station apparatus bay in the morning. The big roll-up door is open to bright sky, with a red rescue ambulance and a fire engine parked. Lockers, hanging turnout gear, a slightly broken ice machine in the corner. |
| `street_morning.png` | Sunset Boulevard and Vermont intersection, morning. A beige older Buick with a crumpled front fender by the curb, palm trees, storefronts, bright clean light, a coffee cup on the sidewalk. |
| `laundromat.png` | Koreatown laundromat at midday, harsh fluorescent light mixed with sun from the front windows. Rows of washers and dryers, a plastic chair knocked slightly askew, a hoodie hanging from an open dryer door, bilingual Korean/English signs with unreadable text. |
| `station_kitchen.png` | Fire station kitchen in late afternoon. Long scuffed wooden table, a big pot of chili on the stove, mismatched mugs, a TV on the wall, warm amber light through a back window that shows a bench outside. |
| `echo_park_evening.png` | Hallway view into a modest Echo Park apartment kitchen at dusk. A pot on the stove, family photos on the wall, rosary on a hook, violet evening light through the window, Echo Park lake palms visible outside. Quiet and heavy, respectful, nothing graphic. |
| `truck_dusk.png` | Interior of an ambulance cab at dusk, seen from the back seat between the front seats. Dashboard glow, the windshield full of LA streetlights and a purple sky, nobody visible. |
| `rooftop_golden.png` | The same station roof as the title, closer in. Two lawn chairs, a cooler, bowls of chili and soda cans on a ledge, the city glowing amber below, the sun just touching the hills. |

---

## 5. Order of work (fastest route to "it feels real")

1. `title.png`, which locks the style
2. `ruth_sheet` → `ruth_neutral`, `ruth_stern`, `ruth_soft` (she carries the episode)
3. `station_bay`, `rooftop_golden`
4. everything else

Open `index.html` → **Art Checklist** after each batch to see your progress.

**Running locally:** browsers block local images in some cases when you double-click the file. Run `python -m http.server` in the folder and open `http://localhost:8000`, or push the folder to GitHub Pages.

# Wellesley Quiz Game: build instructions

Build a mobile-first web app. It is a trivia game about Wellesley, Massachusetts, for people who live there. Design for a phone screen 390 pixels wide first. Then adapt the design for tablets and computers.

## Files

| File | Contents |
|---|---|
| `public/data/questions.json` | 1,000 questions |
| `public/data/image_credits.json` | Author, license, source, and both paths of each of the 171 pictures |
| `public/data/image_paths.csv` | The same two paths in one table, with one row for each picture |
| `public/images/large/` | One WebP picture for each picture question. Up to 1,280 pixels on the long side. Eight maps and drawings can be up to 1,920 pixels. Total: 30 MB, about 176 KB each. |
| `public/images/small/` | The same pictures in a smaller size. Up to 640 pixels on the long side. Total: 8.7 MB, about 51 KB each. |
| `public/map/` | One map of Wellesley without street names, as `wellesley_map.svg` (240 KB). `map_limits.json` gives the map limits and the formula that turns latitude and longitude into a place on the map. |

Do not write new questions, and do not change the text, the answers, or the credits.

## Choose where the pictures come from

Each picture has two paths. Both paths are in the `image` field of the question, in `image_credits.json`, and in `image_paths.csv`. The question `id` connects them.

| | Path A: files in the app | Path B: web addresses |
|---|---|---|
| Field | `image.local.large`, `image.local.small` | `image.web.large`, `image.web.small` |
| Where the picture is | In `public/images/` | On Wikimedia Commons |
| Works without internet | Yes | No, unless the build step copies the pictures into the app |
| Effect on app size | 8.7 MB for the small pictures, 30 MB for the large ones | Adds nothing if the app loads each picture when needed |

You decide which path to use. The recommended choice is a mix:

1. Use the small pictures in the app. On Android, pack only the small pictures into the app.
2. On a large screen, load the large picture from `public/images/large/`, or from `image.web.large`, when the player needs it.
3. If one path fails, use the other path for the same question.

Do not make the player download all pictures before the first round.

Rules for Path B:

- Use the web addresses exactly as written. Do not ask for a bigger size when `image.web.max_width` has a number. At a bigger size, words in those pictures give away the answer.
- If you copy pictures at build time, copy each one once and wait a short time between pictures.
- When `image.local.cropped` is true, the file in the app shows only part of the original. The web picture shows the full original, so its shape is different. Do not apply `image.local.width` and `image.local.height` to a web picture.
- `first_view` can be different for the two paths. Read it from `image.local` or `image.web`, to match the picture that you show.

Credits are required for both paths.

The map has one path only. Use the map in `public/map/`. Do not load map tiles from other websites. The map has no names, because names would give away answers.

## Question fields

Each question has these fields: `id`, `category`, `difficulty` (easy, medium, hard, expert), `type`, `prompt`, `options`, `correct_answer`, `correct_order`, `groups`, `map`, `image`, `did_you_know`, `source`, and `avoid_with`.

After each answer, show if the player was right, the correct answer, the `did_you_know` text, and a link to the `source`.

## The six question types

1. **`multiple_choice`**: Show four `options`. The player taps one. Compare it with `correct_answer`.
2. **`two_truths_one_lie`**: Show three statements from `options`. The player taps the lie. The lie is `correct_answer`.
3. **`chronological_order`**: Show four events from `options`. The player drags them from earliest to latest. Also offer up and down buttons. Compare the result with `correct_order`.
4. **`category_connect`**: Mix the 16 items from the four `groups`. The player selects four items that belong together. Show `group_title` when the player finds a group.
5. **`map_pin_drop`**: Show the Wellesley map. The player taps to place a pin, and can zoom and move the map. The answer is right if the pin is within `map.tolerance_meters` of `map.lat` and `map.lng`. After the answer, show the right place, `map.label`, and the distance.
6. **`visual_detective`**: Show the picture and four `options`. Compare the choice with `correct_answer`.

## Pictures

- Use the small picture on phones and the large picture on bigger or sharper screens. Use `srcset`.
- Reserve the space with `image.local.width` and `image.local.height`, so that the page does not jump.
- `first_view` tells which part to show before the answer: `full`, `center`, `top_left`, or `architectural_detail`. For `architectural_detail`, show the center at two times zoom. After the answer, always show the full picture.
- If `image.zoomable` is true, let the player pinch to zoom before the answer.
- Never enlarge a picture past its own width. Some old pictures are small.
- Before the answer, use the neutral alternative text "Picture for this question". Do not show the caption, credit, or file source yet, because they can give away the answer.
- Load the next picture while the player answers the current question.

## Picture credits

Credits are required by the picture licenses.

- After the answer, show `caption_after_answer` and `credit_line` below the picture. Link the credit line to `source_url`. If `license_url` is not empty, also link the license name to it.
- Add a page named "Picture credits". List every entry in `image_credits.json` with its caption, author, license, and source. If you use the files in the app, also show `local_changes`. The licenses require it.
- On every map, show "© OpenStreetMap contributors" with a link to https://www.openstreetmap.org/copyright.

## Game rules

- A round has 10 questions. Let the player choose a difficulty or a mix, and one category or all categories.
- Do not put two questions in the same round if one lists the other in `avoid_with`.
- Do not repeat a question until the player has seen all others that fit the chosen settings. Save progress on the device.
- Players do not need an account.

## Accessibility and offline use

- Make every action possible with a keyboard and with a screen reader. Do not use color alone to show right and wrong.
- Make the web app installable. Save the questions and the map on the device. Save the small pictures too, in the background after the first round starts. If a picture is not available without internet, choose a question without a picture.

## Android app

Build and test the web app first. Then add the Android app in the same Lovable project. Use the same questions, pictures, map, and credits.

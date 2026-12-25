Build me an iPhone and Android app for WellesleyWise, a fast, joyful trivia party game about Wellesley, Massachusetts, for the people who live there. Also build the web version of the same game in this project. The website and the phone app share one backend, one question bank, and one leaderboard.

Start building now, in this message. Do not stop at a plan and do not ask me questions first. If something is unclear, choose the simplest option that fits this brief and list your choices at the end. Build both the website and the phone app. Do not leave placeholder screens or buttons that do nothing.

## 1. Get the real content first

All content is finished and fact-checked: 1,000 questions, 171 pictures in two sizes, one town map, and picture credits. It is in this public repository: https://github.com/birdofnofeather/WellesleyWise

1. Download https://codeload.github.com/birdofnofeather/WellesleyWise/tar.gz/refs/heads/main and copy everything in its `public/` folder into this project's `public/` folder. Read `DATA_GUIDE.md` in the repository. It explains every field.
2. If you cannot download the archive, download the files one at a time. `FILES.txt` in the repository lists every address.
3. If you cannot download at all, use the files that I attached. Load pictures while the game runs from `https://raw.githubusercontent.com/birdofnofeather/WellesleyWise/main/public/...`.

Never write, reword, or invent a question, answer, fact, or credit. Never use sample questions. Server code must import `questions.json` directly. Do not retype the questions into the database. In the phone app, bundle the questions, the map, and the sounds that you make. Load the small pictures from the website, keep them on the phone after the first load, and load a game's pictures before that game starts.

## 2. The feeling

A new player must be answering a question within 10 seconds of opening the app. There is no account, no tutorial, and no setup. Each screen has one obvious thing to do. Buttons are large, text is short, and thumbs can reach everything. All the excitement comes from how the game reacts. The player never has to do extra work for it.

**Home screen:** the WellesleyWise name over an illustrated Wellesley skyline, then three big buttons: **Play now** (solo, starts at once), **Play with friends**, and **Daily Challenge**. Small icons open the leaderboard, saved facts, and settings. A switch labeled **Fun | Extra Fun** is always visible here and in the game header.

- **Extra Fun** (the default) is outrageous. Use confetti cannons, bouncing buttons, flying points, a glowing streak flame, lightning, screen shake, a dancing mascot, phone vibration, and all the sounds. Every correct answer feels like winning a game show. Vary the celebration, so that it stays surprising.
- **Fun** is calm. Use the same colors and layout with simple fades. It has no sounds, vibration, or fancy animations.
- Start in Fun if the device asks for reduced motion. Extra Fun also has a mute button. Never flash more than three times in one second. An animation must never delay or block a tap.

## 3. Look

A modern New England town meets a live game show. Use warm cream `#FAF8F5`, white cards, pine green `#1B4332`, Lake Waban blue `#2B5B6C`, brick red `#9B2226`, and brass gold `#D4A331`, with brighter tints of these for Extra Fun. Use Fraunces for headlines and Plus Jakarta Sans for everything else. Do not use generic purple gradients or stock icons as decoration.

Draw one consistent set of flat, colorful vector illustrations in code. Do not generate AI images. Use the repository photos as drawing references:

- Wellesley Town Hall, a stone building with round red-roofed towers that looks like a small castle (`wel_0902`, `wel_0953`)
- The clock tower in Elm Park, Wellesley Hills (`wel_0199`)
- The Hunnewell gardens with their clipped trees, beside Lake Waban (`wel_0250`, `wel_0989`)
- The giant Babson globe (`wel_0525`)
- The Waban Arches (`wel_0324`), Galen Stone Tower (`wel_0914`), a Wellesley Square trolley (`wel_0724`), and an old railroad station (`wel_0774`)
- The parts of the town seal (`wel_0124`): an open book, a flower, arrows, and a tomahawk. These are optional small details, for example in badges or borders. Draw them simply and with respect, never as weapons in use. Do not copy the whole official seal.

**Mascot:** Topie, a cheerful clipped garden tree with eyes, inspired by the Hunnewell gardens. Topie thinks during questions, dances after right answers, and shrugs kindly after wrong ones. Topie is this game's own character. Do not use any school or college logo or mascot.

**Scenes that fit the question:** before the answer, use only a background for the question's `category`. After the answer, use the question's `scene` field to animate a matching moment. For example, `train` sends a train across the screen, `trolley` rings a trolley past, `clock_tower` chimes, `lake` ripples, `globe` spins, `marathon` brings a cheering crowd, and `snow` drops a flurry. `DATA_GUIDE.md` lists all 18 scenes. Never show the scene before the answer, because it can give a hint.

**Sounds:** make all the sounds yourself. The repository has none. Create a matching set with one character: warm, playful, and a little old-fashioned, like a town fair meets a game show. Make short, original sounds, save them as small audio files in the project, and use the same files on the website and in the phone app. Do not use recordings or music that belong to someone else. Make these:

- a button tap, an answer locking in, and a friend joining a room
- a bright right answer that climbs in pitch as a streak grows, and a soft, kind wrong answer
- a quick build-up before the reveal, a confetti pop, and a big fanfare for the winner
- a 10-second heartbeat countdown that gets faster in the last three seconds
- a crack of thunder for the Lightning Round
- a train whistle, a trolley bell, a clock chime, and a cheering crowd for the matching scenes
- sleigh bells for the holiday edition

Keep them at a similar volume, and never let two loud sounds play over each other.

**Holiday edition:** from December 1 through January 15 each year, in New York time, turn on a Christmas theme automatically. Add soft snow behind the content, lights on Town Hall and the clock tower, a Santa hat and scarf for Topie, snowflake confetti, and sleigh bells at the start of a game. Text must stay easy to read. Settings has a switch to turn it off.

## 4. One game: 10 questions, about five minutes

| Question | Type | Default level |
|---|---|---|
| 1 | `multiple_choice` | easy |
| 2 | `visual_detective` | easy |
| 3 | `two_truths_one_lie` | easy |
| 4 | `multiple_choice` | medium |
| 5, Lightning Round, double points | `visual_detective` | medium |
| 6 | `chronological_order` | medium |
| 7 | `multiple_choice` | hard |
| 8 | `map_pin_drop` or `category_connect`, by turns | hard |
| 9 | `two_truths_one_lie` | hard |
| 10, Final Question, double points | `multiple_choice` or `visual_detective` | expert |

Ten questions are one complete game with a winner. Settings can change the level or the category. Never put two questions in one game if one lists the other in `avoid_with`. Skip retired questions.

**Fresh questions:** the bank holds about 100 games with no repeats. Protect that.

- Record every question that a player sees, in every mode, on the device and in the backend.
- Solo: choose only unseen questions. If none fits the table, try a near level first, and then another type, before you repeat anything.
- Group: choose questions that nobody in the room has seen. If that is not possible, choose the ones that the fewest players have seen, and then the ones seen longest ago.
- When a player has seen every question that fits, bring back the ones they got wrong first, and then the ones seen longest ago. Do not repeat a question within 60 days if any other choice exists.
- Choose the Daily Challenge questions seven days ahead, starting with the ones that the fewest players have seen. Keep them out of the other modes until their day has passed.

**Timers:** 20 seconds for `multiple_choice` and `visual_detective`, 25 for `two_truths_one_lie`, 40 for `chronological_order`, 45 for `map_pin_drop`, and 60 for `category_connect`. Start the timer only when the question and its picture are on the screen, with a limit of three seconds for loading. Solo players can turn on **No timer** in settings. Those games give no speed points and do not enter the leaderboard.

**The six question types:**

1. `multiple_choice`: four large cards. One tap locks the answer.
2. `two_truths_one_lie`: the headline "Spot the lie" and three cards. One tap locks the answer. Then the cards flip to show TRUE or LIE.
3. `chronological_order`: four cards to drag, with the labels "Earliest" at the top and "Latest" at the bottom. Also give each card up and down arrows. Then **Lock in**.
4. `map_pin_drop`: show `public/map/wellesley_map.webp`. Pinch to zoom, drag to move, and tap to place a pin. Then **Lock in**. Use `map_limits.json` to turn a tap into latitude and longitude. Do not use Leaflet, Google Maps, or map tiles. The reveal drops every player's pin at once, draws a line to the right place, and shows the distance.
5. `category_connect`: a grid of 16 shuffled tiles. Select four tiles that belong together. The fourth tap checks the group. A right group slides up in its own color with its title. A player can make four mistakes. In group play, each player solves their own grid.
6. `visual_detective`: the picture and four large cards. Obey `first_view`, `zoomable`, and the picture rules in `DATA_GUIDE.md`. Show the full picture after the answer.

**Points for each question, before doubling:**

- A right answer gives 700, plus up to 300 for speed. The speed points fall steadily to 0 as time runs out.
- `map_pin_drop`: inside `tolerance_meters` gives 700 plus speed. From there to four times that distance, points fall from 500 to 100. Farther gives 0.
- `chronological_order`: 175 for each event in its right place. All four right also earns speed points.
- `category_connect`: 175 for each group. All four groups also earns speed points.
- From the third right answer in a row, add 100 for each one and light the streak flame. For this rule, only a full score on the question counts as right.

**After each answer:** show right or wrong, the correct answer, the points, and a card named "Did you know?" with `did_you_know`. Add the picture caption and credit when there is a picture, and a small link to the source. A heart saves the fact. The feedback buttons in section 7 are at the bottom.

**After the game:** a podium, the score, accuracy, best streak, a list of all 10 questions with answers, one large **Play again** button, and **Share**. Play again starts at once with new questions. Share makes a short text with colored squares for right and wrong, the score, and a link. It must not reveal any answer.

## 5. Ways to play

**Solo:** keep the player's best score, total games, accuracy, and town rank on the device and in the backend. Ranks depend on how many different questions the player has answered right: Newcomer (0), Commuter Rail Regular (25), Town Meeting Member (100), Select Board Chair (300), Town Historian (600), Wellesley Legend (900). During a game, a slim line shows if the player is ahead of or behind the pace of their own best game. A new best score gets the biggest celebration in the app. Solo works without internet, but offline scores do not enter the leaderboard.

**Daily Challenge:** everyone gets the same 10 questions each day, New York time. Each player gets one try. Show how many days in a row they have played. One missed day in a week does not break the run.

**Play with friends, 2 to 20 players.** Each person uses their own iPhone, Android phone, tablet, or computer. They can be in the same room or in different cities:

- One tap creates a room with a four-letter code, a link, and a QR code. A friend opens the link or types the code, enters a nickname, and is in. Give each player a random landmark picture that they can change. Website and phone app players can share a room.
- Any player in the room can start the game when at least two are there. Someone who joins late starts with the next question.
- Everyone sees the same question at the same time. Small player pictures show who has locked in, but not what they chose.
- **The 10-second rule:** when all active players except one have answered and more than 10 seconds remain, cut the time to exactly 10 seconds. Show a large countdown to everyone, and play the heartbeat countdown. If the last player does not lock in before 0, they get 0 points for that question and the game moves on. This also applies with two players. When everyone has answered, reveal at once.
- The reveal stays for 10 seconds. Then the next question starts by itself. It starts sooner if everyone taps **Ready**.
- After each reveal, show the live ranking with rows that slide past each other. Name one round star, such as Fastest Finger, Closest Pin, or Only One Who Knew It. The only player with a right answer in a group of three or more gets 300 extra points.
- Before question 10, each player has 8 seconds to tap one of three buttons: **Play it safe**, **Bet half**, or **All in**. A right answer adds the bet to the score. A wrong answer subtracts it. No tap means safe. Solo games have no bet.
- **Play again** keeps everyone in the same room for another game with new questions. There is no fixed number of games. The room lasts as long as people want to play. A small crown count next to each name shows how many games that player has won in this room. Friends can join or leave between games. When someone taps **Finish**, show the final crown count and name the champion of the night. Close a room after 30 minutes without activity.

**Challenge a friend:** after any solo game, one tap on **Challenge a friend** shares a link such as "I scored 8,200. Can you beat me?" The friend plays the same 10 questions at any time. Then both see the two scores side by side, and **Rematch** starts a new set. Mark any question that the friend had already seen, and keep these scores off the leaderboard.

**The server runs every room.** Store the current question, its start time, and its end time in the backend. The server checks answers, gives points, applies the 10-second rule in one database transaction, and moves the game forward. No player's device is the host, so the game continues if any phone sleeps or leaves. Any connected device can ask the server to move on when time is up, and the server does it only once. Correct each device's clock against the server. If the live connection drops, check the room every two seconds. A player who returns gets their place and score back. A player who is gone for 10 seconds becomes "away" and does not hold up the others. Do not send the right answer to other devices through the room before the reveal.

**Leaderboard:** it is permanent and has the tabs Today's Challenge, This Week, All Time, and Neighborhoods. Rank each player by their best single game. Leave out bets and the 300-point group bonus, so that solo and group games compare fairly. The server calculates every ranked score. After the first finished game, ask once, "Which part of town do you cheer for?" Offer Wellesley Hills, Wellesley Square, Lower Falls, Wellesley Farms, Cliff Estates, The Fells, Just visiting, and Skip. A neighborhood appears when it has three players, and its score is their average best score. Always show the player's own place and the points they need to pass the person just above them. This Week starts again each Monday, so new players have a chance. Block rude nicknames, including common letter swaps.

## 6. Reasons to come back

Keep this simple. The player only plays, and the game does the rest.

- **Town Knowledge:** one friendly page shows 10 landmark badges, one for each category. Each badge fills with color as the player answers more of its 100 questions right, for example "Lakes and Parks: 37 of 100". Use these names: Before 1881, Becoming a Town, Neighborhoods and Estates, Lakes and Parks, Wellesley College, Babson and Schools, Writers and Stars, Trains and Shops, Modern Times, and Picture Detective. They follow the category order in `DATA_GUIDE.md`.
- **Beat your best:** the home screen shows the player's best score next to **Play now**.
- **One nudge at a time:** after a game, show only the most exciting message, such as a new best, a badge that is almost full, or a rival who is 120 points ahead. Never show a stack of pop-ups.
- **Second device:** settings can show a short, one-time code that moves the same progress to another phone or computer. No account is needed.
- Use no coins, shops, lives, ads, or penalties for time away. Do not ask for notifications.

## 7. Player feedback that improves the game

At the bottom of every answer reveal, show the quiet line "Something wrong with this question?" with four one-tap choices: **Wrong answer**, **Confusing**, **Inappropriate**, and **Broken**. Broken means that something did not work, such as a picture, the map, a button, or the timer. Show all four on every question. After a tap, say "Thanks! We'll check it." and offer an optional one-line comment. This must never stop the game or its timer. Players can also flag from the list at the end of the game.

- Give each player a private anonymous ID. Count one flag for each player and question. Accept a flag only from a player who was given that question.
- After one flag, do not show the question to that player again.
- After two different players flag it, choose it half as often for everyone.
- After three different players flag it, for any reasons, retire it from every mode automatically. Rooms already in progress finish normally. Do not change old scores.
- Save each reason, comment, and time. For Broken, also save the question type, the device type, and the app version, so that I can tell a bad question from an app fault. Devices get the list of retired questions each time they connect.

**Private review page at `/admin`:** only I can open it. Show retired questions first, then flagged ones, each with the full question, answer, source link, picture, reasons, and comments. Let me filter by reason, and restore all questions retired only for Broken at once after a fault is fixed. For each question, give me three buttons: **Restore** (clears the count, but keeps the history), **Keep retired**, and **Retire now**. Let me hide a leaderboard name and download the reports as a CSV file. Check my access on the server, and never through a hidden link or a password in the code. Read my email address from a backend secret named `ADMIN_EMAIL`. Finish the build first, and then ask me to set it.

## 8. Quality rules

- Design for a phone 390 pixels wide first. Then make good layouts for tablets and computers. Nothing may scroll sideways, and the answers must fit on a phone screen without a hunt.
- The website works in current Safari, Chrome, Edge, and Firefox, and can be installed. Prepare sound on the first tap, because browsers block it before then.
- Every action works with a keyboard and a screen reader. Never use color alone to show right and wrong.
- Database rules protect all tables. A player can read only what the game needs and can never edit scores, flags, or rooms directly.
- Collect no email addresses, locations, or contact lists from players. Add a simple privacy page and support page for the app stores.
- Add a "Picture credits" page from `image_credits.json`. Show "© OpenStreetMap contributors" on every map. Add the line "An independent game, not connected with the Town of Wellesley or any school or college."

## 9. Build order and final test

Build in this order, so that the game is playable at each step: content, solo game with all six question types, website and phone app screens, group play, leaderboard, daily challenge, and friend challenge, reasons to come back, feedback and review page, Extra Fun and holiday edition. Complete all of them.

Then test the running game and fix every problem that you find:

1. `questions.json` has 1,000 questions, and pictures load for five different picture questions.
2. A new player can start and finish a solo game on the website and in the phone app.
3. Each of the six question types works with touch and gives the right points.
4. Two players in separate browser windows join one room and finish a game. After one answers, the other gets exactly 10 seconds. If that player does nothing, they get 0 points and the game continues.
5. A player reloads the page during a group game and returns with the same score.
6. Three different players flag one question. It never appears again, and its reasons are on the review page. **Restore** brings it back.
7. Fun is silent and calm. Extra Fun has sounds and celebrations, and every sound in section 3 plays on the website and in the phone app. The holiday theme turns on for December 25 and off for January 16.
8. Solo play still works when the backend cannot be reached.
9. One player finishes three solo games and sees 30 different questions. Two players then finish two group games in one room. No question repeats for either player, and the crown count is right.

At the end, tell me in plain words what works, what does not, and exactly what I must do next. I do not write code.

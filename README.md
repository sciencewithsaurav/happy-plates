# Happy Plates

A 3D cartoon restaurant cooking game you play by tapping. It works on phones and in desktop browsers.

## How to play

1. **Guests seat themselves.** People walk in at the bottom-left and sit at any free table. If every table is full, they wait in line.
2. **Take orders.** When a table shows a yellow **!**, tap it. The waiter walks over and writes the order, and a ticket appears in the kitchen panel.
3. **Cook.** The board shows the ingredients the dish needs. Tap those ingredient boxes and the chef starts cooking.
4. **Watch the ring.** A dot moves around the pan. Tap the pan while the dot is in the green part. If you wait too long the food burns and you make it again.
5. **Serve.** Tap the finished plate on the counter and the waiter carries it to the table.

Guests who get their food in time pay you, plus a tip if they're happy. If a group waits too long, they leave unhappy and you lose a star.

## Levels

There are 1000 levels, shown 50 at a time in the level list (use the arrows to flip pages). Each one starts with 5 stars. An unhappy group costs a whole star and a wrong ingredient costs half a star. You need some stars left to pass and unlock the next level. Your best stars are saved in the browser.

There are 31 dishes. A new one arrives at every level up to 9, then every 3 levels from level 11 to 74.

From level 10 on, each level has its own menu of 6 to 8 dishes, picked at random from every dish you've unlocked. A dish that's new in that level is always on the menu. The menu is the same each time you play that level, and the kitchen shows only the ingredients that menu needs.

| Level | New dish | Recipe |
| --- | --- | --- |
| 1 | Fries | Potato |
| 2 | Burger | Bread, meat |
| 3 | Salad | Lettuce, tomato |
| 4 | Pizza | Dough, tomato, cheese |
| 5 | Omelette | Egg, cheese |
| 6 | Sushi | Rice, fish |
| 7 | Curry | Rice, chicken, chili |
| 8 | Veggie soup | Carrot, potato, onion |
| 9 | Tempura | Shrimp, egg |
| 11 | Sandwich | Bread, cheese, tomato |
| 14 | Hot dog | Bread, meat, onion |
| 17 | Pancakes | Egg, milk, butter |
| 20 | Taco | Dough, meat, lettuce |
| 23 | Fried rice | Rice, egg, carrot |
| 26 | Ice cream | Milk, chocolate |
| 29 | Spaghetti | Dough, tomato, meat |
| 32 | Dumplings | Dough, meat, onion |
| 35 | Smoothie | Banana, strawberry, milk |
| 38 | Ramen | Dough, egg, mushroom |
| 41 | Apple pie | Apple, dough, butter |
| 44 | Skewers | Chicken, onion, mushroom |
| 47 | Popcorn | Corn, butter |
| 50 | Paella | Rice, shrimp, tomato |
| 53 | Cake | Egg, milk, strawberry |
| 56 | Pita wrap | Dough, chicken, cucumber |
| 59 | Donut | Dough, chocolate |
| 62 | Bento box | Rice, chicken, broccoli |
| 65 | Burrito | Dough, rice, avocado |
| 68 | Waffle | Egg, milk, honey |
| 71 | Cookies | Butter, chocolate, egg |
| 74 | Croissant | Dough, butter |

Families of 3 or 4 start visiting in level 3. They need a big table for four, order two dishes and pay more. Your team also gets a little faster and more skilled each level.

## Your restaurant grows

As you go up the levels, the room gets bigger and new tables appear, so more guests can sit down at once. Each phase also has its own soft colour palette for the floor, walls, windows, chairs and tables. Levels also get longer, with more groups to serve: about 10 groups at level 10, 32 at level 100, and up to 41 by level 1000.

| Levels | Room | Tables | Look |
| --- | --- | --- | --- |
| 1–9 | Cozy café | 2 at first, up to 6 | Cozy sage: sage tables, warm stone tiles |
| 10–19 | Bigger dining room | 7 to 9 | Seaside: dusty blue tables, driftwood floor, striped blue walls |
| 20–39 | Wide hall | 10 to 12 | Peach blossom: peach tables, checkered floor, dotted peach walls |
| 40–74 | Grand hall | 13 to 16 | Lavender: lilac tables, soft grey tiles, striped lilac walls |
| 75–124 | Garden hall | 17 to 20 | Garden: butter-yellow tables, wood floor, leafy green walls |
| 125–199 | Royal hall | 21 to 25 | Mint and cream: mint tables, checkered floor, mint walls |
| 200–299 | Palace hall | 26 to 30 | Rose garden: rose tables, blush marble, damask walls |
| 300–449 | Crystal hall | 31 to 36 | Moonlight: blue-grey tables, cool marble, gold pinstripes |
| 450–649 | Golden hall | 37 to 42 | Autumn: terracotta tables, honey wood, warm sand walls |
| 650–849 | Diamond hall | 43 to 49 | Forest: forest-green tables, sage tiles, leafy walls |
| 850–1000 | Grand palace | 50 to 56 | Pearl and gold: pearl tables, cream chairs, ivory marble |

From the Garden hall on, the restaurant is wider than the screen: swipe left or right on it to look around. A guest waiting at a table you can't see shows their bubble at the edge of the screen, and you can tap it there. A big room means more walking, so hiring more waiters in the shop helps a lot.

## Shop

You start with 1 waiter, Chef Bruno and 2 stoves. Money you earn is saved, and you can spend it in the shop from the level screen, before a level or after one.

| Item | Price | What it does |
| --- | --- | --- |
| Waiters 2, 3, 4 and 5 | $1500, $2500, $3500, $4500 | More waiters take orders and serve at the same time |
| Chefs 2, 3, 4 and 5 (Meera, Kai, Rosa, Omar) | $2000, $3000, $4000, $5000 | Each extra chef makes dishes cook faster |
| Stoves 3 and 4 | $500 each | Cook more dishes at once |

When there are several waiters, each new job goes to whoever is least busy.

## Saving your progress

- Your levels, stars, money and team are saved on your device automatically.
- If you leave in the middle of a level, the game saves where you were. Tap **Resume** on the main menu to carry on.
- Tap **Save code** on the main menu to get a 10-character code (like `62QEUNDNTV`) that holds your level, money and team. Type it on another phone or browser to carry on there. Stars for each level stay on the device where you earned them.

## Android app

The `android/` folder holds a small Android app (app ID `io.github.sciencewithsaurav.happyplates`) that shows the game full screen. Everything the game needs is bundled inside it, so it plays offline and asks for no permissions. It targets Android 16 (API level 36).

- **Building:** the "Build Android app" GitHub workflow builds the app bundle (`.aab`) and a test APK whenever anything in `android/` changes, or when you run it from the Actions tab. The files are saved to the `android-builds` branch.
- **Signing:** if the repository secret `ANDROID_SIGNING` is set, the bundle is signed with the upload key and is ready for Google Play. Without it, the bundle is unsigned.
- **New version:** raise `versionCode` and `versionName` in `android/version.properties`.
- **Store listing:** text and graphics for Google Play are in `store/`, and the privacy policy is `privacy.html`.

## Running it

It's one file, `index.html`, with no build step. The 3D graphics come from [three.js](https://threejs.org/) r128, loaded from cdnjs, so the game needs an internet connection and a browser with WebGL. Open the file in a browser, or turn on GitHub Pages for this repository (Settings → Pages → deploy from the `main` branch) to play it online.

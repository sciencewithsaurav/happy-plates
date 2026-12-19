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

There are 12 levels. Each one starts with 5 stars, and you need at least one left to pass and unlock the next level. Your best stars are saved in the browser.

| Level | New dish | Recipe | Team |
| --- | --- | --- | --- |
| 1 | Fries | Potato | 1 waiter, Chef Bruno, 2 stoves |
| 2 | Burger | Bread, meat | |
| 3 | Salad | Lettuce, tomato | |
| 4 | Pizza | Dough, tomato, cheese | 2nd waiter, Chef Meera, 3 stoves |
| 5 | Omelette | Egg, cheese | |
| 6 | Sushi | Rice, fish | |
| 7 | Curry | Rice, chicken, chili | 3rd waiter |
| 8 | Veggie soup | Carrot, potato, onion | Chef Kai, 4 stoves |
| 9 | Tempura | Shrimp, egg | |
| 10–12 | Everything, busier | | |

Families of 3 or 4 start visiting in level 3. They need a big table for four, order two dishes and pay more. When there are several waiters, each new job goes to whoever is least busy.

## Running it

It's one file, `index.html`, with no build step. The 3D graphics come from [three.js](https://threejs.org/) r128, loaded from cdnjs, so the game needs an internet connection and a browser with WebGL. Open the file in a browser, or turn on GitHub Pages for this repository (Settings → Pages → deploy from the `main` branch) to play it online.

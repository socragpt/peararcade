# Pear Arcade

A small collection of browser games. More games will be added here.

| Game | Status |
| --- | --- |
| [Duck ascending](#duck-ascending) | Playable |
| [Late Checkout](#late-checkout) | Playable |

## Duck ascending

![Duck ascending gameplay: a rubber duck rides bubbles through fairy tales, coloring in the page, then battles an alien duck](media/duck-ascending.gif)

A browser game. You are a toy rubber duck riding soap bubbles out of the bathtub, up through eight fairy tales and into outer space. The world starts as coloring-book line art and fills with gouache paint wherever you go.

### Play

Open `index.html` in a browser. There is nothing to install or build. The lettering loads from Google Fonts and falls back to system fonts when offline.

### Controls

| Input | Action |
| --- | --- |
| Left / right arrows, or A / D | Steer the duck and the bubble under it |
| Space, up arrow or W | Hop; press again in the air to flutter |
| Mouse or finger | Press to hop that way, hold to steer |
| P or Esc | Pause |

- The number on a bubble is how many seconds it lasts: 2, 4 or 6.
- Storybooks are checkpoints. Fall, and you drop back to the last one.
- In the final battle, grab a story object and hop to throw it.

### Code

All of Duck ascending is in `index.html`: plain HTML, CSS and JavaScript, drawn on a canvas with no image files or libraries. Sounds are generated with Web Audio.

## Late Checkout

![Late Checkout gameplay: climbing a hill of rolling pins, riding a water slide past grumpy ducks, and hopping rooftop signs](media/late-checkout.jpg)

A 3D obstacle course in a hotel. Mr. Mothbury, the moth who runs it, loves his guests so much that he hid the way out. Hop, dodge and puzzle through 24 rooms on six floors, racing five computer-controlled guests.

### Play

Open `late-checkout/index.html` in a browser. There is nothing to install or build, and it works offline.

### Controls

| Input | Action |
| --- | --- |
| Arrow keys or WASD, or the on-screen stick | Move |
| Space, or the Jump button | Jump; press again in the air in Easy mode |
| Drag (right side of the screen on touch) | Look around |
| P or Esc | Pause |

- A game controller also works where the browser allows it.
- Room signs and corner landings are checkpoints.
- After four falls in one room, a button lets you skip it.
- Dress up sets your name and outfit. Finding the 72 keys unlocks trails.
- Progress is saved in the browser on each device.

### Code

All of Late Checkout is in `late-checkout/index.html`. It includes [three.js](https://threejs.org) r147 (MIT license) and the Lilita One and Nunito fonts (SIL Open Font License). The game's own code is in the last script; levels are in the section marked `7 rooms`.

When the hotel is finished, the page sends a `late-checkout-score` event that a high-score board can listen for. Search for `ARCADE HOOK`.

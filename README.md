# Pear Arcade

A small collection of browser games. Duck ascending is the first one, and more games will be added here.

| Game | Status |
| --- | --- |
| [Duck ascending](#duck-ascending) | Playable |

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

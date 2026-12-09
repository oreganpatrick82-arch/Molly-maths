# Molly's Maths

Molly's Division Challenge as an installable iPad app, with a welcome screen
("Maths is the language of the universe"), its own icon, full-screen launch and
offline play.

## The games

- **Division Challenge** (`index.html`): 100 long division questions following the Irish
  primary maths curriculum, from 4th class revision to 5th class.
- **Meteor Maths** (`meteors.html`): an arcade game. Meteors with numbers on them fall towards
  Planet Molly, and she taps the one with the right answer before it lands. Missions:
  times tables, division facts, "how many 7s fit into 50?" (the Divide step of long division),
  and fractions, decimals and percentages. Pick which tables to use and how fast the meteors
  fall. Anything she misses goes into a "Tricky ones" mission and comes up more often until
  she gets it right twice in a row. The "For grown-ups" panel lists those facts.

  **Mission to Mars** is the geometry mission, following the Shape and Space strand of the Irish
  primary maths curriculum. Each question comes with its own picture.
  - Stage 1, 5th class: kinds of angles and estimating angles, naming 2-D shapes, sides and
    corners, lines of symmetry, 3-D shapes with their faces, edges and vertices, the angles in a
    triangle, area and perimeter of rectangles, co-ordinates, and parallel and perpendicular lines.
  - Stage 2, 6th class (unlocks after finishing Stage 1): angles on a straight line and round a
    point, the angles in a quadrilateral, equilateral/isosceles/scalene triangles, radius,
    diameter and circumference, nets of 3-D shapes, volume of a cuboid, and area of L-shapes.

Extras in Meteor Maths:
- **Boss meteor** at the end of every mission (not Tricky ones): a giant angry meteor that takes 3
  hits. Its answer meteors always fall at Turbo speed, whatever speed is chosen. Beating it is
  worth 100 bonus points.
- **Trophies**: 21 to win, shown on the menu and announced in the game.
- **Customise your rocket**: cannon colours, lasers, planets, meteor styles and zap sounds. Each is
  unlocked with stardust (every point she has ever scored) or by winning a particular trophy.

The welcome screen lets her pick either game.

## Put it online (once, about 5 minutes)

1. On a computer, unzip `molly-maths-app.zip`.
2. Go to https://app.netlify.com/drop and drag the `molly-maths-app` folder onto the page.
3. Sign up for a free Netlify account when it offers, so the site is claimed and stays up.
4. Rename the site if you like (Site settings → Change site name), e.g. `mollys-maths.netlify.app`.

GitHub Pages or Cloudflare Pages work just as well. Any HTTPS host does.

## Install on Molly's iPad

1. Open the site in **Safari** (not Chrome).
2. Tap **Share** → **Add to Home Screen** → **Add**.
3. Open it once from the new icon while on Wi-Fi so it saves itself and the fonts for offline use.

## Notes

- Progress is saved on the iPad, inside the app. Deleting the app icon deletes the progress.
- To update the app later, change the files, bump `VERSION` in `sw.js`, and drag the folder
  onto the site's Deploys page in Netlify. The iPad picks it up on the next launch or two.

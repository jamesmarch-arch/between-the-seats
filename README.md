# Between the Seats

A 3D browser game about a brother (11) and sister (8) who live in a trailer house on a couple of acres in rural Missouri. Their dad runs a body shop out back: he buys wrecked cars at the auction in St. Louis, one smashed in the front and one smashed in the back, then cuts them in half and welds the good ends together.

Before he does, the kids get to search the cars for treasure left behind by the old owners: under the seats, between the seats, in the glove box, behind the sun visor, in the back seat and in the trunk.

## Play

Open `index.html` in a browser, or play the GitHub Pages version.

- **WASD / arrow keys** to walk, **Shift** to run
- **Drag** (left or right mouse button) to look around, **mouse wheel** to zoom
- **Hold E or Space** at a sparkle to search
- **B** opens the treasure box
- On phones: joystick to walk, press and hold the yellow card to search

Progress is saved in your browser.

## Features

- Play as Brother (fast at jammed trunks and glove boxes) or Sister (fast under and between seats)
- A new pair of late-80s to late-90s wrecks every day, with crumpled fronts and backs
- 41 trinkets in four rarities: mixtapes, pogs, beepers, virtual pets, bag phones, class rings and more
- Loose change fills the piggy bank; spend it on a flashlight, a magnet on a stick and a lucky rabbit's foot
- Each night Dad welds the pair together, and the next morning it's for sale by the road
- Watch out, Sister: Dad's big red rolling toolbox has it in for you. Every so often it rolls out of the shop after you and tips over. Outrun it or sidestep it!
- Ride the tire swing: hold E to pump higher, then press a walk key to jump off and stick the landing

## Tech

A single HTML file using [three.js](https://threejs.org/) r128 from cdnjs. No build step. The GitHub Actions workflow in `.github/workflows/pages.yml` publishes it to GitHub Pages on every push to `main`.

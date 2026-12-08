# Deuce Court

A one-thumb tennis game that runs in the browser. Play a set against a CPU opponent in a cartoon night stadium.

Play it at https://ashwin.top/tennis-game/

## Controls

| Input | Shot |
| --- | --- |
| Tap as the lime ring closes | Topspin rally ball |
| Hold, release on the ring | Flat drive (longer hold, more pace, more risk) |
| Swipe up / swipe down | Lob / drop shot |
| Release on the left or right of the screen | Aim |
| Tap, then tap again at the top | Serve |

Keyboard: Space to tap or hold, arrow left and right to aim, arrow up for a lob, arrow down for a drop shot, P or Esc to pause.

Three opponents (Rookie, Pro, Legend) and two match lengths (Fast set to 4 games, Full set to 6), with deuce, advantage and tiebreaks.

## How it is built

One self-contained `index.html`: canvas 2D, no libraries, no assets to download apart from Google Fonts. The players are 3D skeletons projected onto the screen, animated with keyframed strokes, two-bone IK for arms and legs, and procedural footwork. Sound is synthesised with the Web Audio API.

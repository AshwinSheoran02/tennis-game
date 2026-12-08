# Deuce Court

A one-thumb tennis game that runs in the browser. Play a set against a CPU opponent in a cartoon night stadium.

Play it at https://ashwin.top/tennis-game/

## Controls

| Input | Shot |
| --- | --- |
| Let go as the ring closes | The ring goes red, orange, yellow, then green at perfect timing |
| Tap | Topspin rally ball |
| Hold, let go on green | Flat drive (longer hold, more pace, more risk) |
| Short swipe up / long swipe up | Heavy topspin / lob |
| Short swipe down / long swipe down | Slice that curves and skids / drop shot |
| Let go on the left or right of the screen | Aim |
| Tap, then tap again on green | Serve (swipe up for a kick serve, down for a slice serve) |

Hit from inside the court and you follow the ball to the net, where you volley, and lobs become smashes.

Keyboard: Space to tap or hold, arrow left and right to aim, arrow up for topspin, arrow down for slice, add Shift for a lob or drop shot, P or Esc to pause.

Three opponents (Rookie, Pro, Legend) and two match lengths (Fast set to 4 games, Full set to 6), with deuce, advantage and tiebreaks.

## How it is built

One self-contained `index.html`: canvas 2D, no libraries, no assets to download apart from Google Fonts. The players are 3D skeletons projected onto the screen, animated with keyframed strokes, two-bone IK for arms and legs, and procedural footwork. Sound is synthesised with the Web Audio API.

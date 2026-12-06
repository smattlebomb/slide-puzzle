# Slide Puzzle

A kid-friendly sliding number puzzle for iPad (and iPhone). Play it offline after adding it to the Home Screen.

This folder is a static web app. It is not hosted anywhere yet.

## Open it on the iPad

The game needs to be served over https (or localhost) so Safari can use Add to Home Screen and offline play. Opening `index.html` as a file will work for a quick try, but the Home Screen app and offline mode need a real server.

On the Mac, from this folder:

```
python3 -m http.server 8765
```

Then on the iPad, visit that computer’s address (for example `http://192.168.x.x:8765`) on the same Wi-Fi.

## Add to Home Screen

1. Open the game in Safari (not Chrome).
2. Tap the Share button.
3. Tap **Add to Home Screen**.
4. Tap Add. The teal puzzle icon should appear.

After that, it opens full-screen and works offline.

## How to play

- Tap a tile next to the empty space to slide it. Tapping a tile in the same row or column slides the whole run.
- You can also swipe a tile toward the gap.
- **New Game** shuffles a fresh, solvable board every time.
- Pick a size: Easy 3×3, 4×3, 4×4, or 5×5.
- **Peek**: press and hold to see the solved layout.
- **Pause** hides the board and stops the timer. The timer also pauses if you leave the app.
- **Skins** has 12 looks. The choice is remembered.
- Fastest times (top 10 per size) are saved on the device.

A game in progress is saved automatically, so closing the app does not lose it.

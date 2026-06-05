# tennis-audio-app

A small browser-based tennis scoring app with audio score calls.

## Usage

Open `index.html` in a browser, then:

1. Tap **音声ON** once to unlock browser audio playback.
2. Tap **サーバー +1** or **レシーバー +1** to add points.
3. Tap **デュース / ノーデュース 切替** to switch scoring mode.

The app expects MP3 files under an `audio/` directory using these names:

- `love-all.mp3`
- `fifteen-all.mp3`
- `thirty-all.mp3`
- `forty-all.mp3`
- `love-fifteen.mp3`, `fifteen-love.mp3`, etc. for normal score combinations
- `deuce.mp3`
- `advantage-server.mp3`
- `advantage-receiver.mp3`
- `game-server.mp3`
- `game-receiver.mp3`

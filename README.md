# Breathing Record

A black disc spins like a record. Two fingers in front of the camera drag a small red dot across it, and the rotation turns that movement into a drawing. Speak, and everything already drawn breathes with your voice.

By Idan Attar.

## Gestures

| Gesture | What happens |
|---|---|
| Pinch thumb and finger | Sets the dot on the centre |
| Open the fingers | Drags the dot outward in a straight line |
| Speak or sing | The finished drawing breathes like a circular equalizer |
| Click your tongue | Changes the line colour |
| Make a fist | Holds the disc still |
| Blow | Scatters the drawing and clears the disc |

You can also draw with a mouse or by touch. Hold space in place of voice.

## Running it

The page needs a camera and a microphone, so it has to be served over HTTPS or from localhost. Opening the file directly will not work.

```
python3 -m http.server 8000
```

Then open http://localhost:8000 in Chrome. Camera and sound are processed in the browser. Nothing is recorded or uploaded.

## Files

- `index.html`: the whole piece, including design, drawing, gestures and sound
- `vision.js`, `vision_wasm_internal.*`, `hand-model.txt`: hand tracking from [MediaPipe](https://github.com/google-ai-edge/mediapipe) 0.10.21 by Google, under the Apache License 2.0 (`LICENSE-mediapipe.txt`)

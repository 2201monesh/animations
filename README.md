# Animations

Two small painted worlds you can touch, drawn live in the browser with WebGL2. No libraries, no build step.

- **Low Tide**: drag across the sea to pull the tide back and find a shipwreck. Let go and the waves roll home.
- **Morning Mist**: drag through the mist to uncover a lake garden. Let go and the mist drifts back.

## Look at them

Open `index.html` in a browser and use the tabs on the left to switch scenes. If your browser blocks local files, run this in the folder and open http://localhost:8000:

```bash
python3 -m http.server 8000
```

To link straight to a scene, add `#low-tide` or `#morning-mist` to the address. Each scene also works on its own: `low-tide/index.html`, `morning-mist/index.html`.

Sound starts the first time you drag.

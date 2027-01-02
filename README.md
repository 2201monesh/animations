# Animations

Three small painted worlds you can touch, drawn live in the browser with WebGL2. No libraries, no build step.

- **Low Tide**: drag across the sea to pull the tide back and find a shipwreck. Let go and the waves roll home.
- **Morning Mist**: drag through the mist to uncover a lake garden. Let go and the mist drifts back.
- **Petal Pond**: drag through the fallen blossom to find koi swimming underneath. Let go and the petals float home.

## Look at them

Open `index.html` in a browser and use the tabs on the left to switch scenes. If your browser blocks local files, run this in the folder and open http://localhost:8000:

```bash
python3 -m http.server 8000
```

To link straight to a scene, add `#low-tide`, `#morning-mist` or `#petal-pond` to the address. Each scene also works on its own: `low-tide/index.html`, `morning-mist/index.html`, `petal-pond/index.html`.

In Low Tide, sound starts the first time you drag. Morning Mist has a very quiet brook in the background: it starts with your first click, tap or key press (browsers don't allow it sooner), and the button at the bottom right turns it off. To change how loud it is, edit `WATER` in `morning-mist/index.html`. Petal Pond has the same kind of quiet sound and button.

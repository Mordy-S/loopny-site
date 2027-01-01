# loopny.net

Loop's website. 1 page, Edition 02 brand, logo drawn inline (NetFree blocks logo image files).

- Since 2026-12-31 the live page is `docs/index.html` (the Glide page, 1 file, made in Codex). Edit that file. Do not run `build.py`: it writes the old October page over it.
- Keep `docs/signature/`: the email signature loads its icons from there.
- Old way: edit `src/index.src.html`, then run `python build.py`. It writes `docs/`, which GitHub Pages publishes.
- Contact form address: the `data-endpoint` attribute of `form#enquiry` in `docs/index.html`. To send the form somewhere else, edit it there. `form-endpoint.txt` is for the old build only.
- Form script (Apps Script, owned by sterneizer@gmail.com): `form-script/`. It emails each message to admin@loopny.net (since 2026-12-31). Change `SEND_TO` in `Code.js` to send elsewhere.
  - Editor: https://script.google.com/d/1CD_KIa_NNnTw-Ih0emNniP0tJn7byNSH5OoMSpX5KPwgZw1IZXA4jhBo/edit
  - Push: `clasp -P form-script/.clasp.json push -f`, then `clasp -P form-script/.clasp.json create-deployment -i [deployment id]` to update the live address in place. Run clasp with `-P`: a `.clasp.json` in the home folder catches it otherwise.
- Preview: the "loopny site (port 8766)" entry in `clients/We Trash/.claude/launch.json`.

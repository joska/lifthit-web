# lifthit-web

Static site for the LiftHit iOS app — landing page, support contact, and privacy policy.

Lives at https://lifthit.sekava.dev.

## Layout

- `index.html` — landing / support page
- `css/style.css` — its styles, plain CSS with no build step
- `fonts/` — Archivo, cut down to the weights, widths and Latin characters the page uses
- `img/` — app icon and App Store badges; `img/app/` has the app screens
- `files/` — externally linked legal docs (privacy policy)

## Changing the app screens

The page follows the App Store images in the `lifthit` repository (`assets/app-store/`). Its screens are the plain captures from `source/` there, scaled to 780 px wide and saved as WebP. Phone, watch and barbell are drawn in CSS.

`next-set`, `goal-reached` and `journal` are cut out of `today-folded`, `maximums-goals` and `progress-journal`.

## Local preview

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000/>.

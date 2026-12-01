# Snowmates

Snowmates is a Vue 3 app using Vue's Options API, bundled and served by Vite, with GSAP for screen and image transitions. A player name that has already submitted is blocked from starting another game in that browser. Three snowman images are configured. There is no backend yet: each browser stores its own submissions in `localStorage`.

## Start the app

Install Node.js, open a terminal in this folder, and run (this installs Vue, Vite, the Vue SFC plugin, and GSAP):

```sh
npm install
npm run dev
```

Open the local URL Vite prints (usually `http://localhost:5173`). To make a production bundle, run `npm run build`; Vite writes it to `dist/`. Publish `dist/` to a static host to create a link.

## Add snowman pictures and answers

1. Put each image file in `public/assets/`, for example `public/assets/snowman-04.jpg`.
2. Open `app.js` and find the `defaults` array at the top.
3. Add one object per image. Give each image a unique ID, point `image` at its file, and enter the correct employee name in `answer`:

```js
const defaults = [
  { id: 'snowman-01', image: '/assets/snowman-01.png', answer: 'Sandeep' },
  { id: 'snowman-02', image: '/assets/snowman-02.png', answer: 'Nithin' },
  { id: 'snowman-03', image: '/assets/snowman-03.png', answer: 'Shreeram' },
];
```

The number of pictures in this list sets the number of rounds. Save the file and Vite refreshes the page. You can also update names in the admin page's Answer key section. If you change IDs or reset the image list after trying the game, clear old submissions in Admin so the old answers don't affect the scores.

## Admin

Select the gear icon and use the starter password `snowday2026`. The dashboard shows each player's score, lets you expand their guesses, and exports a CSV. To change the password for your browser, open the browser developer console and run:

```js
localStorage.setItem('snowmates.admin.password', 'your-new-password')
```

## Important for sharing with the office

Vite gives you the full Vue/npm project, but submissions are still saved separately in each player's browser. The repeat-name check is also per browser until a shared backend is connected. A hosted static site alone cannot collect all 50 people's scores in the admin dashboard. To do that, the next step is connecting a backend/database (for example Supabase) and moving admin authentication to the server. The starter password is a demo convenience and isn't secure for a public site.

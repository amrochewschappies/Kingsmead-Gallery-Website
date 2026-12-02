# Kingsmead DigiDay Digital Exhibition

A static, responsive HTML/CSS/JavaScript website for the Kingsmead DigiDay 2026 student showcase.

## Run it
1. Extract the ZIP.
2. Open `index.html` in Chrome, Edge or Firefox.
3. No build tools or installation are required.

For best results, use VS Code and the Live Server extension while editing.

## Add the real student work

Open `script.js` and edit the `projects` array.

### Grades 2–4: PNG images
Put PNG files in `assets/images/`, then update the `file` value:
```js
file: "assets/images/grade2-01.png"
```
Each project object can have a different `name`, `student` label and `description`.

### Grade 5: animations
Put MP4 videos in `assets/videos/` and update the `file` value:
```js
file: "assets/videos/grade5-01.mp4"
```
MP4 (H.264) is the safest browser format. Keep videos reasonably compressed for quick loading.

### Grade 6: websites
Use a screenshot of the website as the card image in `assets/images/`, then set `url` to the student's published website:
```js
file: "assets/images/grade6-01.png",
url: "https://the-students-website.example"
```

### Grade 7: Tinkercad projects
Use a screenshot of the 3D model as the card image, then paste the public Tinkercad share URL into `url`:
```js
file: "assets/images/grade7-01.png",
url: "https://www.tinkercad.com/things/..."
```
A screenshot is used for the preview because Tinkercad projects are best opened on Tinkercad itself.

## Important before publishing
- Replace all filler names, descriptions, images, videos and example links.
- Check that Grade 6 websites and Grade 7 Tinkercad projects are publicly viewable.
- Get the appropriate school/parent permission before publishing student names, faces, voices or identifiable information. Consider using first names only, initials or project titles.
- Keep a backup of the original student files.
- Publish the folder to a static host such as GitHub Pages, Netlify or the school's web hosting. Keep the folder structure intact.

## Design notes
The colour palette is inspired by the DigiDay proposal: deep navy, cyan, magenta and lime. The event title and date follow the proposal: “Enabling Digital Intelligence”, Wednesday, 25 November 2026.

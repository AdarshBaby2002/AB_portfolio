# Portfolio project data

Edit `data/projects.json` to change project names and image URLs. Add as many image paths or URLs as you want to a project's `imageUrls` list. The portfolio displays them as a previous/next gallery.

```json
{
  "name": "My Project",
  "type": "WEB APP · DASHBOARD",
  "description": "A short project summary.",
  "tags": ["JavaScript", "CSS"],
  "imageUrls": [
    "./images/my-project/dashboard.jpg",
    "./images/my-project/mobile-view.png",
    "https://example.com/another-project-image.jpg"
  ]
}
```

For local images, put the files inside the `images/<project-id>/` folder and use relative paths such as `./images/my-project/dashboard.jpg`. Keep the JSON valid: use double quotes and commas between entries.

Run this folder as static files to load the JSON data. From this folder, run:

```powershell
python -m http.server 8000
```

Then open `http://localhost:8000`. No application backend is involved.

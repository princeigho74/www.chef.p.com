# Chef Peculiar: Website

Developed by Prince Igho.

## What's already inside `index.html`
Her portrait and video are built into the file, so they show without any other files. Only `index.html` is needed to publish.

## Adding her dish photos
The twelve dishes show a food icon until you add a photo. Create a `media` folder next to `index.html` and add photos with these exact names (lowercase, `.jpg`):

`ohwo-soup.jpg` (Owho soup), `banga-soup.jpg`, `eba-semo.jpg`, `egusi-soup.jpg`, `jambalaya.jpg`, `alfredo-pasta.jpg`, `seafood.jpg`, `seafood-okro.jpg`, `chinese-rice.jpg`, `jollof-rice.jpg`, `fried-rice.jpg`, `pepper-soup.jpg`

Keep each photo under about 1 MB. Or send the photos to Claude and ask for them to be built into the page.

## Editing
Open `index.html` in a text editor. Find `EDIT YOUR WORDS BELOW` for her story and services, and the dish list under `id="menu"`. Her contact number is in the `CONTACT` line near the bottom.

## Publish with GitHub Pages
1. Sign in at github.com, click **+** > **New repository**, name it `chef-peculiar`, choose **Public**.
2. Click **uploading an existing file**, add `index.html` (and the `media` folder if you have dish photos), then **Commit changes**.
3. Open **Settings > Pages**, set **Source** to **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. After a few minutes the link is `https://YOUR-USERNAME.github.io/chef-peculiar/`

## Troubleshooting
- **404:** wait a few minutes; the file must be named exactly `index.html`.
- **Dish photo not showing:** check the name and that it is inside `media`. Names are case-sensitive.
- **Old version showing:** hard refresh or use a private window.

## Privacy
The site is public, including her phone number, photos and video. Only publish what she is happy to share.

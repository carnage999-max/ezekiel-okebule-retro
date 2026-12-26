# ezekiel-okebule-retro

The retro edition of [ezekielokebule.com](https://ezekielokebule.com).
Same content as the main site, built like it is 1999: table layout, tiny
Verdana, a scrolling marquee, a 64-colour dithered GIF of me, and zero
JavaScript.

Inspired by the look of early-2000s sites such as RoadsideAmerica.com.

## What is in here

```
public/
  index.html     the whole site, one hand-editable HTML 4.01 page
  404.html       a period-appropriate "404 Not Found"
  style.css      all styling (about 150 lines)
  favicon.ico
  images/profile.gif
  resume/ezekiel-okebule-resume.pdf
wrangler.jsonc   Cloudflare Workers static-assets config
```

There is no build step, no framework and no package.json. Edit the HTML and
refresh.

## Preview locally

Open `public/index.html` in a browser, or serve the folder:

```
npx http-server public
```

## Deploy (Cloudflare Workers)

1. In Cloudflare, create a Worker from this GitHub repo (Workers Builds).
2. Build command: leave empty.
3. Deploy command: `npx wrangler deploy`
4. Add the custom domain (for example `retro.ezekielokebule.com`) under the
   Worker's Settings, Domains & Routes.

## Notes

- The page declares `https://ezekielokebule.com/` as its canonical URL, so
  search engines treat the main site as the original and this one as a copy.
- The text content is generated from the main site's data, so if the
  main site changes, this page needs regenerating or editing by hand.

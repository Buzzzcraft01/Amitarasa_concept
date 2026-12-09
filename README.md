# Amitarasa — website concept

An interactive homepage concept for **Amitarasa**, the exclusive-use heritage estate for weddings and celebrations in the Nandi Hills foothills, Karnataka.

## What's in it

- **Diamond opening:** a solid ◆ from the Amitarasa wordmark grows into a window onto the estate film, then opens to a full-screen hero.
- **Sections:** story, destination, the five spaces, styling and décor, a jaali-lattice film band, events, event support, stay, gallery, guest book, visit, FAQ and enquiry.
- **Film:** Amitarasa's own footage, encoded as AV1 (2560 px on desktop, 1080p on phones), with H.264 fallbacks for browsers without AV1.
- **Built with:** plain HTML, CSS and JavaScript, with GSAP and ScrollTrigger from cdnjs. There's no build step.

## Run it locally

Serve the folder with any static server, for example:

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Notes

- This is a design concept. The enquiry form validates but doesn't send anything.
- The décor images and the Akasha villa image are labelled placeholders waiting for client photography.
- "Load Amitarasa media" in the footer lets a presenter drop in replacement photos or film. Those files stay in that browser only.

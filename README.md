# Exhibition lead demo sites

Five website design proposals built for leads met at a Solapur exhibition,
hosted on GitHub Pages so they can be opened on a phone during a pitch.

| Path | Business | City |
|---|---|---|
| `/kavach/` | Green N Eco Solution (KAVACH) | Jalgaon |
| `/gokul/` | Gokul Sheti Farm / Green Grover | Pandharpur |
| `/vconagro/` | Vijay Agro Industries (VCONAGRO) | Solapur |
| `/sudarshan/` | Sudarshan Solar Energy | Solapur |
| `/penkool/` | Pen Kool (Prathamesh Marketing) | Islampur |

Each page is one self-contained HTML file. No build step, no dependencies.
English by default with a Marathi toggle; call and WhatsApp links are live.

## These are proposals, not live client sites

The pages use the real business names and phone numbers of leads who have
not yet signed. `robots.txt` and a `noindex` tag on every page keep them out
of search results, but **a GitHub Pages site on a free account is public to
anyone with the URL.** Don't post the link anywhere public, and take a site
down once that lead is closed or lost.

Each page carries a banner reading "Design proposal prepared by Dhanraj —
not a live website". Leave it in place.

`/penkool/` also contains a dark internal note at the foot of the page about
the product's advertising claims and the AYUSH licence. Remove that block
before anything goes live for the client.

## Publishing

    git init
    git add .
    git commit -m "Demo sites for exhibition leads"
    git branch -M main
    git remote add origin git@github.com:<you>/<repo>.git
    git push -u origin main

Then: repo **Settings → Pages → Source: Deploy from a branch → main → / (root)**.
The site appears at `https://<you>.github.io/<repo>/` in a minute or two.

Make the repo **private** if your account allows Pages from private repos
(GitHub Pro and above). On a free account the repo must be public for Pages
to work — the code is then readable by anyone who finds it, which is why the
noindex tags matter.

# occsymbol.com — the live demo site

The static page served at **https://occsymbol.com**, the live demo this package's
README links to. Recovered from pingpigeon-vps during the 2026-09-29 VPS audit —
it existed **only on that box**, in no repository.

- Served from `/var/www/occsymbol-site/` on pingpigeon-vps (nginx `occsymbol.com.conf`).
  A near-identical copy sits at `/root/occsymbol-site/` (differs only in whether the
  "← chiefsmurph" links are relative or absolute); the `/var/www` copy captured here
  is the one actually served.
- Zero build step — plain HTML plus one image.
- Deploy: `rsync site/ root@pingpigeon-vps:/var/www/occsymbol-site/`

`index.html.bak-nostats` on the box is a pre-Umami-opt-out backup and is not tracked.

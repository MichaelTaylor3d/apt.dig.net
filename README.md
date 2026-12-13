# apt.dig.net (GitHub Pages deploy)

Built output of the apt.dig.net site. Source lives in
`dig_ecosystem/modules/services/apt.dig.net` (repo DIG-Network/apt.dig.net).

To update: copy `site/` from the source repo here, replace `%%APP_VERSION%%`
in index.html and version.js with the package.json version (what
`packaging/inject-site-version.sh` does), keep CNAME, .nojekyll, README.md, and push.
This is only the landing page: the apt repo itself (`pool/`, `dists/`, `dig.gpg`)
is built by `make repo` on Linux with the GPG signing key and is NOT published here.

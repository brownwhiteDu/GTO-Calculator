# GTO Calculator

A single-page calculator for GregTech GTOCore generators: steam, gas and rocket turbines, combustion engines and Elite Naquadah reactors, plus a voltage and FE/RF converter.

It is a static site with no build step. Open `index.html` in a browser, or deploy the repository to Vercel with the default settings (framework preset "Other", no build command, no output directory).

The CHEATS button (top right, password needed) opens a world rules editor. It takes a GTO world's `level.dat`, changes the locked rules and gives back a new `level.dat` with the matching `gtocore-rules.txt`. Files are handled in the browser. The password check also runs in the browser, so it only keeps casual visitors out.

The rules editor is made for GTO 0.6.0 dev33 (GTOCore 26.11.10).

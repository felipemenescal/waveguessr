WAVELENGTH — COLOUR GUESSING GAME

A static browser game in which players estimate the wavelength (380–700 nm)
represented by a displayed RGB colour. Each game has five rounds.

FILES
- index.html: the game.
- algorithm.html: explanation of the wavelength-to-RGB algorithm.
- README.txt: these instructions.

RUN LOCALLY
No installation, server, or external library is required. Keep all three files
in the same folder and open index.html in a modern browser.

GAME MODES
- Standard: round(max(0, 100 * (1 - error / 100))).
- Merciless: an exponential score normalised to give 100 points at zero error
  and 0 points at an error of 100 nm:
  round(100 * (exp(-error / 25) - exp(-100 / 25)) / (1 - exp(-100 / 25))).

Error is the absolute wavelength difference in nm. Scores are integers from
0 to 100; the total is out of 500.

PUBLISH WITH GITHUB PAGES
1. Sign in to your existing GitHub account.
2. Create a new repository, e.g. wavelength-game. For the simplest setup with
   GitHub Free, make it Public.
3. Upload index.html, algorithm.html and README.txt to the repository's top
   level (not inside an extra folder).
4. Open the repository's Settings > Pages.
5. Under Build and deployment, choose Deploy from a branch.
6. Select branch main and folder /(root), then save.
7. Wait for GitHub Pages to publish. The URL will be:
   https://YOUR-USERNAME.github.io/wavelength-game/
   Replace YOUR-USERNAME and wavelength-game with your account and repository
   names.

When you update the files later, commit or upload the changed files to the
same repository. GitHub Pages will publish the update after deployment.

NOTES
- GitHub Pages hosts static websites, which is all this game needs.
- Anyone with the Pages URL can play. Do not put private information in a
  public repository.
- Displayed RGB values are an approximation and depend on the display and
  viewing environment.

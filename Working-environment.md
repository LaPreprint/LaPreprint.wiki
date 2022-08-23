# Working environment
For most people, using [Overleaf](https://www.overleaf.com/) is great for collaborative writing. They are however also [owned by Holtzbrinck](http://bjoern.brembs.net/2021/09/algorithmic-employment-decisions-in-academia/), one of the big wigs in publishing, and a major [surveillance publishing](https://osf.io/preprints/socarxiv/j6ung/) actor that make money from selling our data. So I'll also propose an alternative solution using Visual Studio Code (or even better the non-tracking alternative VSCodium):

## Overleaf
Import into Overleaf is incredibly simple:  
1. On the `Projects` page, click `New Project`
2. `Import from Github`
<img width="208" alt="Screenshot 2022-08-23 at 10 10 10" src="https://user-images.githubusercontent.com/25629697/186129407-f0937a57-fda3-4d06-af5e-d5b54ac25937.png">

## VSCode
1. Install [VSCode](https://code.visualstudio.com/) or [VSCodium](https://vscodium.com/).
2. Install [Tex](https://www.tug.org/texlive/)
3. Open `VSCode`
4. Install extension `LaTeX Workshop` by James Yu
5. Open `User Settings (JSON)`: `Cmd+Shift+P`, `Preferences: Open User Settings (JSON)`
6. Add the following:
```json
    "latex-workshop.view.pdf.viewer": "tab",
    "latex-workshop.latex.autoClean.run": "onFailed",
    "latex-workshop.latex.outDir": "build",
    "latex-workshop.view.pdf.internal.synctex.keybinding": "double-click",
    "[latex]": {
        "editor.wordWrap": "on"
    }
```
7. Clone your new repository to your device
8. `File`, `Open Folder` and select your newly cloned repository.
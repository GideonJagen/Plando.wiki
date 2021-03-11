In order to maintain a maintainable and extensible file structure we will opt for a file structure where components are collected in a single `./components/` folder.
Within this folder, there is a folder that contains `.py`, `.css`, `.js`, and so on for each component.

Such that the file structure will look like the following:
```
./
  components/
    one/
      one.css
      one.js
      one.py
    two/
      two.css
      two.js
      two.py
    callbacks.py
    main.py
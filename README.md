# Organogram HC Sparta

Sdílený, editovatelný organogram HC Sparta Praha – webová verze běžící na GitHub Pages.

- **Adresa:** https://hrubymartinn-hub.github.io/HCS_orgchart/
- **Data:** Firebase Firestore (projekt `hcsorgchart`, region europe-west3). Každá změna se uloží hned a uvidí ji všichni, kdo mají stránku otevřenou.
- **Historie:** záložka Data – seznam změn (kdo, co, kdy), verze „Před úpravami“ a ruční verze, ke kterým se dá vrátit.
- **Přístup:** zatím bez přihlášení – číst a upravovat může každý, kdo zná adresu. Stránka se nezobrazuje ve vyhledávačích.

`index.html` se generuje ze stejné aplikace jako organogram v Claude (`tools/build_web.py`); ručně ho neupravujte.

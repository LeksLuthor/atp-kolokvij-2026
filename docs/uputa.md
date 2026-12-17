# Kako Pandocom pretvoriti Markdown datoteku u HTML
## Cilj
Cilj ove upute je pretvoriti datoteku formata .md u datoteku formata .html koristeći Pandoc.
## Preduvjeti
Preduvjeti za postupak su radno okružje (pisac koristi VSCode), program Pandoc, te terminal u kojem korisnik unosi određene naredbe do svog cilja.
## Koraci
1. [Preuzeti Pandoc klikom na ovaj tekst](https://github.com/jgm/pandoc/releases/latest)
2. Instalirati Pandoc
3. Provjeriti instalaciju komandom ```pandoc --version```
4. Koristeći terminal, doći do direktorija gdje se nalazi datoteka koju treba pretvoriti u drugi format, navigirajući komandama ```cd```, ```pwd```, i ```ls```
5. U željenom direktoriju, izvršiti komandu ```pandoc zeljenadatoteka.md -o zeljenadatoteka.html```
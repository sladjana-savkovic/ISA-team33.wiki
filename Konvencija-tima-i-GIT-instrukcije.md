# Konvencije tima

> ### Imenovanje grana

Grane imenovati u formatu prefiks-opis, gdje je:

Prefiks neka od mogućih riječi:
- feature za rad na funkcionalnosti
- bugfix za bugove
- hotfix za jako hitne ispravke
- refactor za refaktorisanje
- documentation za dodavanje dokumentacije
- test za dodavanje testova

> ### Pisanje commit message-a

Commit message pisati u formatu tip: opis, gdje je:

Tip nešto od:
- feat - izmjena ili dodavanje koda koji direktno doprinosi nekoj funkcionalnosti
- fix - rad na ispravci buga
- refactor - refaktorisanje koda
- style - stilske ispravke, formatiranje koda i slično
- test - izmjena ili dodavanje testova
- chore - izmjena pomoćnih fajlova, kao što je gitignore i slične stvari
- merge - za merge commitove (pošto smo odlučili da ne koristimo rebase)
- gui - za estetske izmjene na frontendu


# GIT instrukcije

> ### Kloniranje repozitorijuma

git clone https://github.com/sladjana-savkovic/ISA-team33.git 

Prebaciti se u folder u kom se nalazi repozitorijum

Napraviti main granu: git checkout main 

> ### Pravljenje nove grane

git checkout main 

(main) git pull

(main) git checkout -b nova-grana

(nova-grana) git push -u origin nova-grana

> ### Pravljenje commitova

git checkout neka-grana

(neka-grana) git add . 

(neka-grana) git commit -m "commit message"

(neka-grana) git push

> ### Brisanje grane (lokalno)

git branch -d ime-grane

> ### Povlačenje izmjena sa main-a na drugu granu

git checkout main 

(main) git pull

git checkout neka-grana

(neka-grana) git merge main -m "commit message" (commit message napisati u skladu sa konvencijom!)

(neka-grana) git push


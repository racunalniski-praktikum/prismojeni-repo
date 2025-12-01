# Prismojeni repo

Dobrodošli na zadnjem delu naloge!

V zgodovini tega repozitorija se skriva namig, ki vas bo pripeljal do konca naloge, samo poiskati ga morate.

1. [Klonirajte ta repozitorij v VSCode](https://racunalniski-praktikum.github.io/G-git.html#git-vscode) z naslovom
   `https://github.com/racunalniski-praktikum/prismojeni-repo.git`.
   Naloga od vas ne bo zahtevala, da zabeležite vnos, repozitorij boste samo prebrskali.
   Zato ne potrebujete svoje kopije na GitHubu, samo eno na svojem računalniku.
2. Ko VSCode odpre repozitorij, s paleto ukazov odprite še ukazno vrstico (_Terminal: Create New Terminal_).
   Z ukazom `pwd` preverite, da ste v pravem imeniku: na koncu poti mora pisati `prismojeni-repo`.
3. Oglejte si zgodovino repozitorija z ukazom `git log --pretty=format:"%h - %an, %ar : %s"`.
   V resnici bi zadoščalo napisati samo `git log`, ampak boste lažje našli željeno s prvim ukazom.
4. Namig se nahaja na samo enem mestu v zgodovini repozitorija. 
   Poskusite uganiti na podlagi sporočil, ki ste jih izpisali v prejšnji točki, kateri vnos bi to bil.
   Ko ga najdete, se premaknete na tisto mesto v zgodovini z ukazom `git checkout ⟨id-vnosa⟩`.
   Na primer, če bi se hoteli premakniti na prvi vnos, bi napisali `git checkout a11dea8`.
5. Namig je programček, spravljen v datoteki `namig.sh`.
   Da ga boste lahko pognali, morate najprej uporabiti ukaz `chmod +x namig.sh`,
   ki datoteki `namig.sh` da dovoljenje, da jo lahko zaganjamo (`x` v `+x` pomeni _execute_).
6. Poženite programček tako, da v ukazno vrstico napišete `./namig.sh`.
7. Na prvi pogled ni videti, da se je kaj spremenilo.
   Programček je nekoliko spremenil nekatere od datotek, ki so v repozitoriju.
   Z ukazom `git status` poglejte, katere datoteke so se spremenile.
   Spremenjene datoteke so ključ, s pomočjo katerega lahko uganete ime datoteke,
   v kateri se skriva nadaljevanje naloge.

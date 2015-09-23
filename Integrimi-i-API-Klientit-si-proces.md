# Integrimi si proces
Nëse aplikacioni i juaj i shitjes është zhvilluar në ndonjë gjuhë tjetër, apo për arsye të caktuara nuk preferoni që ta referenconi API klientin, atëherë keni mundësi që t'i shfrytëzoni funksionalitetet e tij duke e startuar atë si proces. Për dallim nga mënyra paraprake, komunikimi bëhet përmes file-ve hyrëse dhe dalëse. Pra, ju duhet që t'i eksportoni të dhënat e shitjes në një format të caktuar në një file, dhe pastaj lokacionin e këtij file ta përcillni si parametër hyrës kur e thirrni procesin. Pasi të ketë përfunduar puna me shitjen, procesi ruan rezultatet në një file tjetër, të cilin mund ta lexoni për t'i marrë rezultatet e shitjes.

## Formati i komunikimit me procesin
Siq u tha edhe më lartë, ju duhet t'i përcillni një file të tipit CSV procesit, i cili do t'i përmbajë të dhënat e shitjes, të ndara me presje. Një shembull i përmbajtjes të këtij file është si mëposhtë: 
	
	10390112,Coca Cola 3.5,Pijet,5,0.5
	10285852,Uje rugove,Pijet,4,0.3
	2915828,Garnier Fructis,"Shampona, Produkte zbukurimi, etj.",3,3.5
	
Cdo rresht përmban të dhëna për shitjen të ndara me presje, ku secili element ka kuptimet si mëposhtë:

- Elementi i parë = barkodi i produktit
- Elementi i dytë = titulli i produktit
- Elementi i tretë = kategoria e produktit
- Elementi i katërt = njësitë e blera
- Elementi i pestë = cmimi për njësi

Pasi të ketë përfunduar punën procesi, atëherë ju duhet të lexoni rezultatet nga një CSV file tjetër. Ky file krijohet në të njejtin folder ku gjendet edhe file i cili përmban të dhënat e shitjes. 

Emri 'default' i files është `saleInfo.csv` (mund të ndryshohet në `Mana.Cards.Client.exe.config` te parametri `Client.WriteToFile`). 

Një shembull i formatit të këtij file është si vijon: 

	10393,0,0,14,14.2

Ky file përmban vetëm një rresht, dhe sikurse më parë, secili element ka kuptimet e mëposhtme:

- Elementi i parë = ID e shitjes
- Elementi i dytë = Vlera monetare e shfrytëzuar
- Elementi i tretë = Pikët e shfrytëzuara
- Elementi i katërt = Pikët e fituara
- Elementi i pestë = Totali (pa zbritje)

## Integrimi

Për ta thirrur si proces librarinë, fillimisht duhet ta shkarkoni verzionin e përshtatshëm nga këtu. Pastaj, duhet t'i vendosni filet në një folder të caktuar, dhe nga aplikacioni juaj duhet ta thërrisni filen e ekzekutueshëm `Mana.Cards.Client.exe`

Një shembull se si do të dukej kjo thirrje nga command-line është si mëposhtë:

	Mana.Cards.Client.exe "C:\Users\xyz\Documents\shitja.csv"
	
Para se ta integroni këtë ju lutemi të siguroheni që kushtet e mëposhtme janë plotësuar: 

- Kompjuteri i klientit e ka të instaluar minimum .NET Framework 4.0
- Folderi ku e vendosni filen e shitjes nuk ka restrikcione për shkrim apo lexim të fileve.

### Të dhënat e shitjes që shkruhen në filen saleInfo.csv


Në mënyrë që ta keni më të lehtë menaxhimin e shitjeve me Kartelën MANA si dhe raportimin në aplikacionin tuaj për POS, sygjerojmë që të shtoni tri produkte si më poshtë:

- Mana të fituara, i cili do ta merrte vlerën e pikëve të fituara, respektivisht `Elementi i katërt` nga file që gjenerohet nga shitja.
- Mana të shpenzuara, i cili do ta merrte vlerën e pikëve të shfrytëzuara, respektivisht `Elementi i katërt` nga file që gjenerohet nga shitja.
- Mana EURO të shpenzuara, e cila do ta merrte vlerën monetare (EURO) të shfrytëzuar, respektivisht `Elementi i katërt` nga file që gjenerohet nga shitja. 

Kuptohet, këto produkte do të shtoheshin në shitje vetëm kur shitja bëhet me Kartelën 'Mana'. Për 'produktin' e fundit, preferohet që vlera e tij të jetë gjithmonë me minus (-) për shkak se kjo vlerë do të shfaqet në faturë fiskale, dhe do të figurojë si zbritje në totalin e shitjes. 
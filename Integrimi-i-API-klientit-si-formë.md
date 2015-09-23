# Integrimi si formë
Nëse gjuha programuese është një nga gjuhët e .NET platformës, atëherë integrimi i këtij komponenti bëhet me lehtësi të madhe. Thjesht, kjo është një formë, të cilën ju do ta thirrni nga aplikacioni i juaj, p.sh pas inicimit të shitjes, dhe e cila më pastaj do t'ju kthejë si përgjigje një objekt të tipit `SaleInfo` i cili përmban informata në lidhje me shitjen si pikët e fituara (`RewardedPoints`), pikët e shfrytëzuara (`RedeemedPoints`), vlera monetare e shfrytëzuar (`RedeemedMonetaryValue`), vlera të cilat mund t'i përdorni për të mbajtur shënime në aplikacionin tuaj. 

## Formati për komunikim me API Clientin

Për t'i përcjellur të dhënat e shitjes klientit, duhet të përdoret klasa `SalesLineItem`, e cila reprezenton informata për secilin artikull në faturë. Kjo klasë ka atributet e mëposhtme:

- **Barcode** (string) - Barkodi i produktit
- **Category** (string) - Kategoria e produktit
- **Title** (string) - Titulli i produktit
- **Quantity** (int) - Sasia e produktit
- **Price** (decimal) - Cmimi i produktit për copë

Këto objekte duhet t'i përcillen si **listë** konstruktorit të SalesForm

Pasi të përfundojë me sukses procesi i shitjes, instance variable `saleInfo` e klasës SalesForm do të përmbajë të dhënat e shitjes, duke përfshirë edhe pikët e fituara për secilin produkt të blerë.

## Integrimi

Janë dy mënyra për ta integruar API klientin në aplikacionin tuaj:
1. Duke përdorur NuGet Package Manager
2. Duke e kompajluar kodin burimor

### Duke e përdorur NuGet Package Manager

Për ta instaluar librarinë, në Package Manager Console, duhet të shkruani komandën:

    install-package Mana.Cards.Client

### Duke e kompajluar kodin burimor
Nëse e zgjidhni rrugën e dytë, atëherë duhet ta bëni "Build" në një nga konfiguracionet ``ProductionLib`` ose ``TestLib``. 

Në të dyja rastet, duhet t'i importoni referencat (.dll filet) në aplikacionin tuaj, e të kërkuarat janë: 
* Mana.Cards.API.dll
* Mana.Cards.Client.dll
* Mana.Cards.Client.Registration.exe
* Mana.Cards.Client.Registration.exe.dll
* Mana.Cards.OfflineAPI.dll
* MetroFramework.dll
* Newtonsoft.Json.dll

Poashtu, kujdesuni që në `App.config` të aplikacionit tuaj, në sekcionin `appSettings` të jenë edhe këto vlera, që iu mundësojnë komunikimin me API

	<add key="ManaAuthID" value="Auth ID e pikës së shitjes"/>
	    
    <add key="ManaAPIKey" value="API key i pikës së shitjes"/>
    
**Shënim**: Këto dhe vlerat e tjera mund t'i merrni nga `Mana.Client.Cards.exe.config`. Ky file përmban edhe vlera të tjera të cilat i nevojiten API librarisë për të komunikuar me serverat e MANA-s.

Në momentin e shitjes e thirrni komponentën si vijon:

```
#!csharp

	var items = new List<SalesLineItem>();
	
	var item1 = new SalesLineItem(){
		Barcode = "1029391",
		Title = "Coca Cola 0.5L",
		Category = "Pijet",
		Quantity = 5,
		Price = 0.5
	};
	
	var item2 = new SalesLineItem(){
		Barcode = "1029475",
		Title = "Fanta 0.5L",
		Category = "Pijet",
		Quantity = 5,
		Price = 0.45
	};
	
	items.Add(item1);
	items.Add(item2);
	
	var form = new Mana.Cards.Client.SalesForm(items);

    form.ShowDialog();

    SaleInfo saleInfo = form.SaleInfo;
    
    /**
    * Manipuloni me të dhënat e kthyera nga objekti saleInfo
    **/
```
### Të dhënat e shitjes që kthehen në objektin e tipit SaleInfo

Në mënyrë që ta keni më të lehtë menaxhimin e shitjeve me Kartelën MANA si dhe raportimin në aplikacionin tuaj për POS, sygjerojmë që të shtoni tri produkte si më poshtë:

- Mana të fituara, i cili do ta merrte vlerën e pikëve të fituara apo `RewardPoints` 
- Mana të shpenzuara, i cili do ta merrte vlerën e pikëve të shfrytëzuara apo `RedeemedPoints`
- Mana EURO të shpenzuara, e cila do ta merrte vlerën monetare (EURO) të shfrytëzuar apo `RedeemedMonetaryValue`. 

Kuptohet, këto produkte do të shtoheshin në shitje vetëm kur shitja bëhet me Kartelën 'Mana'. Për 'produktin' e fundit, preferohet që vlera e tij të jetë gjithmonë me minus (-) për shkak se kjo vlerë do të shfaqet në faturë fiskale, dhe do të figurojë si zbritje në totalin e shitjes. 
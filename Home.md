# Mana API Library

Kjo komponentë ju mundëson qasje më të lehtë në API-n e 
kartelës MANA, nga gjuhët programuese të platformës .NET, si dhe nga gjuhët dhe platformat tjera. 

Kjo librari përbehet nga dy komponenta

- API Libraria, e cila ju mundëson qasje në API në mënyrë programatike, nga gjuhët e .NET Framework-ut
- API Klienti, e cila është një komponentë e ekzekutueshme, të cilën mund ta thirrni nga aplikacionet tuaja, duke i përcjellur disa parametra të caktuar të shitjes, dhe e cila pastaj kujdeset për procesin e shitjes dhe komunikimin me serverat e karteles MANA. API Klienti veq të tjerash menaxhon edhe rastet kur shitja nuk është e sukseshme për shkak të problemeve të komunikimit me server, duke ofruar mundësi për t'i sinkronizuar shitjet më vonë.

## Integrimi i API Klientit në aplikacionet tuaja

Ekzistojnë dy mënyra se si mund të integrohet API klienti në aplikacionin tuaj: 

- Mënyra e parë është që klienti të shtohet si referencë dhe forma të thirret nga aplikacioni juaj, me parametra hyrës. Më shumë informata mund të gjeni [kētu](https://github.com/MANACard/MANA-API-Library/wiki/Integrimi-i-API-klientit-si-form%C3%AB).
- Mënyra e dytë është që aplikacioni të startohet si proces, duke e pasur si parametër hyrës një file i cili përmban detajet e shitjes. Më shumë informata mund të gjeni [kētu](https://github.com/MANACard/MANA-API-Library/wiki/Integrimi-i-API-Klientit-si-proces).

## Konfigurimi
Pa marrë parasysh se cilën mënyrë të integrimit e përdorni, në të gjitha rastet duhet t'i keni parasysh disa parametra të aplikacionit të cilat mund të ndryshohen në config filen përkatës. Ato janë si mëposhtë:

- **ManaAuthID** - Auth ID e pikës së shitjes
- **ManaAPIKey** - API Key i pikës së shitjes
- **Client.WriteToFile** - File në të cilin aplikacioni eksporton rezultatin e shitjes (vlen për integrimin e API klientit si proces)
- **OfflineAPI.StorageFolder** - Folder-i ku aplikacioni i ruan shitjet të cilat nuk janë të suksesshme, për t'i sinkronizuar ato më vonë me server. **Sigurohuni që folderi të lejojë qasje për të shkruar në të për përdoruesin aktual të sistemit**
- **PrintCouponOnCollect** - (true/false) Varësisht se a dëshironi të printohet kupon me rastin e fitimit të pikëve
- **PrintCouponOnRedeem** - (true/false) Varësisht se a dëshironi të printohet kupon me rastin e shfrytëzimit të pikëve
- **OpenCouponFile** - (true/false) Varësisht se a dëshironi që në fund të shitjes të hapet file i kuponit si fotografi
- **CouponsPath** - Folderi ku do të ruhen kuponat


# Úvod

Tento dokument slouží jako dokumentace k projektu ESHOP pro TRAINEE program skupiny 2. Cílem projektu je vytvoření jednoduchého eshopu v rámci stáže ve společnosti Alza. Dokumentace je dělena do několika částí: Popis projektu, Požadavky zadavatele, Analýza a Návrh.

# Popis projektu
Naším cílem je vytvořit eshop zaměřený na prodej knih. Uživatel bude mít možnost registrovat se, přihlásit se a změnit své údaje; následně vyhledat knihy, přidat je do košíku a nakonec odeslat objednávku. Knihy budou setřízené do kategorií, aby bylo umožněno pohodlné vyhledávání a filtrování. Grafický design stránky by měl být jednoduchý a praktický, zaměřujeme se hlavně na funkčnost aplikace.

# Požadavky 

## FURPS+

**F**unkcionality

Požadavky na funkcionalitu.

- Přihlašování uživatelů
- Odhlašování uživatelů
- Změna údajů uživatele

**U**sability

Požadavky na použitelnost.

- Jedná se o základní eshop, takže hlavním požadavkem je jednoduchost používání. Z pohledu architektury je požadováno, aby bylo řešení snadno rozšiřitelné, jelikož se plánuje v budoucnu eshop rozšířit o další funkčnosti.

**R**eliability

Požadavky na spolehlivost.

- Eshop musí splňovat požadavky na dostupnost SLA 99.5%.

**P**erformance

Požadavky na výkon.

- Eshop musí být schopen odbavit alespoň 10 klientů najednou.

**S**upportability

Požadavky na spravovatelnost.

- Eshop nemusí být lehce spravovatelný, není tedy zapotřebí žádný admin modul.

**P**lus

Další požadavky.

- Eshop nesmí vybočovat od zaběhnutých standardů pro eshopy. Není tedy žádoucí snažit se vymyslet převratnou variantu eshopu (kulatá varianta ... etc.), ale použít standardní komponenty. (Výpis, detail ... etc.)

# Analýza

 

# Návrh

## Moduly Alza.Core.Module a Alza.Core.Identity
V těchto modulech se nachází kód částečně převzatý od zadavatele. Alza.Core.Module obsahuje pouze [DTO](https://en.wikipedia.org/wiki/Data_transfer_object), určený pro předávání dat mezi service a controllery, který zároveň poskytuje informace o případných chybách. DTO jsme převedli do generické podoby AlzaAdminDTO<TObj>, což umožňuje přístup k datům bez nutného přetypování.
Alza.Core.Identity je upravenou verzí ASP.NET Identity. Umožňuje registraci, přihlášení a odhlášení uživatele, vyhledání dle e-mailu apod. Kromě toho je pro náš projekt důležitý parametr user.Id, pomocí něhož je ASP.NET profil navázán na UserProfile s dodatečnými údaji.

## Moduly Trainee.Core a Trainee.User
Pro přístup k databázi je použit repository pattern. Repozitáře poskytují metody pro CRUD operace, které jsou následně využívány UserService a CountryService pro implementaci business logiky.

![Schéma](http://i.imgur.com/cuoNGyI.png)

Tabulka UserProfile obsahuje údaje o uživatelském profilu, které se nenachází v Identity profilu. Tabulka ProfileState obsahuje seznam stavů profilu – v aplikaci pracujeme se stavy "Complete" a "Incomplete" (pokud je profil neúplný, nelze odeslat objednávku), při rozšíření by bylo například možné přidat stav "Deleted". Tabulka Country obsahuje seznam většiny zemí.

## Moduly Trainee.Catalogue a Trainee.Business
V Modulu Trainee.Catalogue jsou uloženy základní entity, které se týkají samotných produktů; v tabulce Trainee.Business jsou pak rozšiřující entity – Reviews, CategoryRelationships a ProductRatings.

![svg](http://svgshare.com/i/2Zj.svg)

Tabulka Reviews obsahuje seznam hodnocení produktů uživateli, jednotlivá hodnocení lze jednoznačně identifikovat pomocí UserId a ProductId. CategoryRelationships a ProductRatings jsou na úrovni databáze reprezentovány database view. CategoryRelationships obsahuje seznam vztahů otec-potomek mezi kategoriemi a umožňuje vypsání všech produktů, které náleží do jednotlivých podkategorií. V ProductRatings se pro každý produkt nachází jeden řádek s průměrným hodnocením. Pokud produkt nebyl ohodnocen žádným uživatelem, hodnota v příslušném řádku je null.

V modulu Trainee.Business se navíc odehrává veškeré filtrování a stránkování. Data o filtrování jsou z controlleru do BusinessService odesílána pomocí QueryParametersWrapperu. Pokud je některý z parametrů null, rozumí se, že uživatel podle daného parametru nechce filtrovat. Po procesu filtrování jsou data zaslána do controlleru v QueryResultWrapperu. Toto probíhá v metodě GetProducts, ve které však produkty nemají přiřazená svá reviews, neboť by to příliš zpomalovalo výpočet a u seznamu všech produktů není třeba je zobrazovat. V metodě GetProduct už k produktu reviews přiřazena jsou.

## Technologie

Použité technologie – Backend
* C# a Dotnet Core
* ASP.NET Core MVC 1.0.0
* MSSQL Server
* Python a Selenium – generování náhodných dat

Použité technologie – Frontend
* HTML 5
* CSS 3
* SASS
* Javascript
* jQuery 2.2.0
* Typescript
* Bootstrap Framework 3.3.7

# Implementace

DOPLNIT
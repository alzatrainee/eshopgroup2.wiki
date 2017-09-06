# Úvod

Tento dokument slouží jako dokumentace k projektu ESHOP pro TRAINEE program skupiny 2. Cílem projektu je vytvoření jednoduchého eshopu v rámci stáže ve společnosti Alza. Dokumentace je dělena do několika částí: Popis projektu, Požadavky zadavatele, Analýza, Návrh a Implementace.

# Popis projektu
Naším cílem je vytvořit eshop zaměřený na prodej knih. Uživatel bude mít možnost registrovat se, přihlásit se a změnit své údaje; následně vyhledat knihy, přidat je do košíku a nakonec odeslat objednávku. Knihy budou setřízené do kategorií, aby bylo umožněno pohodlné vyhledávání a filtrování. Grafický design stránky by měl být jednoduchý a praktický, zaměřujeme se hlavně na funkčnost aplikace.

# Požadavky 

## FURPS+

**F**unkcionality

Požadavky na funkcionalitu.

- Registrace uživatelů
- Přihlašování uživatelů
- Odhlašování uživatelů
- Změna údajů uživatele
- Katalog produktů
- Nákup produktů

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

Projekt je rozdělen na základě Třívrstvé architektury aplikací na Prezentační vrstvu, skrze kterou může uživatel přistupovat k eshopu, Business vrstvu, která obsahuje aplikační logiku, a DAL (data access layer) určený pro přístup k databázi.

![svg](http://svgshare.com/i/2tx.svg)

Pro přístup k databázi je použit repository pattern. Repozitáře poskytují metody pro CRUD operace, které jsou následně využívány UserService a CountryService pro implementaci business logiky. V původní verzi jsme pro přístup k databázi používali v repozitářích EF core; nicméně jsme narazili na několik problémů. EF core v tuto chvíli neumí zpracovat vztah many-to-many, není možná práce s databázovými view nebo table valued functions. Jelikož by obcházení těchto omezení bylo příliš pomalé anebo nemožné, rozhodli jsme se v některých částech aplikace (obzvláště v modulu Trainee.Business) použít obecnější ADO.NET.

Jednotlivé moduly jsou logickým rozvrstvením aplikace. Modul **Alza.Core.Identity** zapouzdřuje registraci a přihlašování, při rozšíření eshopu by bylo možné pracovat s uživatelskými rolemi. Uživatelské profily jsou rozšířeny v modulu **Trainee.User**, kde se nachází pouze osobní data o uživateli bez zatížení logikou přihlašování. Modul **Trainee.Core** obsahuje entity, které by mohly být referencovány z několika modulů; v tuto chvíli pouze entita Country. **Trainee.Catalogue** obsahuje veškeré základní informace o produktech a jejich kategoriích, rozšiřující vztahy se však nacházejí v modulu **Trainee.Business**. Tento modul je také propojením modulu Trainee.Catalogue a Trainee.User. Na základě funkčnosti tento modul poskytuje dvě services – OrderService, která zapouzdřuje košík a objednávky, a BusinessService, která zapouzdřuje Reviews a filtrování. Ostatní moduly poskytují pouze jednu obecnou service.

# Návrh

## Moduly Alza.Core.Module a Alza.Core.Identity
V těchto modulech se nachází kód částečně převzatý od zadavatele. Alza.Core.Module obsahuje pouze [DTO](https://en.wikipedia.org/wiki/Data_transfer_object), určený pro předávání dat mezi service a controllery, který zároveň poskytuje informace o případných chybách. DTO jsme převedli do generické podoby AlzaAdminDTO\<TObj\>, což umožňuje přístup k datům bez nutnosti explicitního přetypování.
Alza.Core.Identity je upravenou verzí ASP.NET Identity. Umožňuje registraci, přihlášení a odhlášení uživatele, vyhledání dle e-mailu apod. Kromě toho je pro náš projekt důležitý parametr user.Id, pomocí něhož je ASP.NET profil navázán na UserProfile s dodatečnými údaji.

## Moduly Trainee.Core a Trainee.User
![Schéma](http://svgshare.com/i/2_J.svg)

Tabulka UserProfile obsahuje údaje o uživatelském profilu, které se nenachází v Identity profilu. Tabulka ProfileState obsahuje seznam stavů profilu – v aplikaci pracujeme se stavy "Complete" a "Incomplete" (pokud je profil neúplný, nelze odeslat objednávku), při rozšíření by bylo například možné přidat stav "Deleted". Tabulka Countries obsahuje seznam většiny zemí.

## Modul Trainee.Catalogue
V Modulu Trainee.Catalogue jsou uloženy základní entity, které se týkají samotných produktů.

![svg](http://svgshare.com/i/2ty.svg)

Funkcionalita produktů je dále rozšiřována v modulu Trainee.Business.

## Modul Trainee.Business
V modulu Trainee.Business se nachází entity, které reprezentují rozšířenou logiku mezi produkty a jinými moduly. CategoryRelationships a ProductRatings jsou na úrovni databáze reprezentovány database view. CategoryRelationships obsahuje seznam vztahů otec-potomek mezi kategoriemi a umožňuje vypsání všech produktů, které náleží do jednotlivých podkategorií. V ProductRatings se pro každý produkt nachází jeden řádek s průměrným hodnocením. Pokud produkt nebyl ohodnocen žádným uživatelem, hodnota v příslušném řádku je null.

![svg](http://svgshare.com/i/2t1.svg)



![svg](http://svgshare.com/i/2tj.svg)

Dále je zde poskytován přístup k filtrování, které probíhá na úrovni databáze. Data o filtrování jsou z controlleru do BusinessService odesílána pomocí QueryParametersWrapperu. Pokud je některý z parametrů null, rozumí se, že uživatel podle daného parametru nechce filtrovat. Filtrování probíhá v databázi nad databázovým view CompleteProductsExtended, které na jednom řádku obsahuje všechna data příslušící dvojici produkt-autor (jelikož autoři jsou s knihami ve vztahu many-to-many). Po procesu filtrování jsou data zaslána do controlleru v QueryResultWrapperu. Toto probíhá v metodě GetProducts, ve které však produkty nemají přiřazená svá reviews, neboť by to příliš zpomalovalo výpočet a u seznamu všech produktů není třeba je zobrazovat. V metodě GetProduct už k produktu reviews přiřazena jsou.

Speciálním případem filtrování je úvodní stránka. Business service poskytuje obecnou metodu pro filtrování produktů pro úvodní stránku, GetFrontPage. Pro snadnější používání této metody slouží metody GetFrontPageItem, GetActivePageItems a GetPageSlots. Správce eshopu si může na úrovni databáze vytvořit předdefinované objekty FrontPageItem, které obsahují konkrétní parametry metody GetFrontPage. FrontPageSlot je pak ručně indexovaná entita, která reprezentuje určitou část úvodní stránky a obsahuje odkaz na právě jeden zvolený FrontPageItem.

![svg](http://svgshare.com/i/2uv.svg)

Tento modul také umožňuje práci s košíkem a objednávkami a to jak pro anonymní, tak pro registrované uživatele. Košík je ke konkrétnímu uživateli vázán prostřednictvím VisitorId; jedná se o anonymní Guid, případně je rovno UserId. Pokud si anonymní uživatel uloží zboží do košíku a poté se přihlásí nebo registruje, toto zboží je mu přeneseno do košíku přihlášeného účtu. Jestliže si navíc do tohoto košíku uložil nějaké produkty při minulém přihlášení, může si tyto produkty ponechat nebo je smazat. Metody pro tyto akce poskytuje OrderService.

![svg](http://svgshare.com/i/2ti.svg)

Na stránce objednávky si poté lze vybrat různé způsoby doručení a platby. Registrovaný uživatel má možnost zobrazit si všechny své předešlé objednávky (včetně jejich stavu) v detailu svého profilu.

# Implementace
## Technologie

Použité technologie – Backend
* C# a .NET Core
* ASP.NET Core MVC 1.0.0
* MSSQL Server
* Entity Framework Core, ADO.NET – komunikace s databází
* Python a Selenium – generování náhodných dat

Použité technologie – Frontend
* HTML 5
* CSS 3
* SASS
* Javascript
   * Loadash
   * jQuery 2.2.0
     * jQuery UI
     * Bootstrap-select
     * Ajax
* Bootstrap Framework 3.3.7


## Implementační detaily
### Login
K loginu je přistupováno nejčastěji jako k partial view, který je zobrazován pomocí Javascriptu. Také je možné jej zobrazit na samostatné stránce (/Account/Login), avšak ve většině případů se na tuto stránku uživatel sám nedostane.

### Košík
Pro přidání produktu do košíku je použit Ajax, který volá jednu z metod controlleru. Na samostatné stránce košíku je možné upravit množství objednaných produktů; výsledná hodnota je odeslána až poté, co uživatel 0,5 s danou hodnotu nemění (knihovna loadash).

### Front page
Produkty na úvodní stránce jsou zobrazovány pomocí View Component. Ta oproti Partial views umožňuje parametrizaci a umožňuje tedy snadnou obměnu zveřejněných produktů.

### Responzivita
Stránka je za použití Bootstrapu upravena tak, aby bylo umožněno pohodlné prohlížení na počítači, tabletu i mobilu. Veškerá funkčnost by měla být zachována pro všechna zařízení. Stránka byla otestována v prohlížečích Google Chrome, Vivaldi a Microsoft Edge, Firefox.

### Cookies
Technologie Cookies je využívána k přihlašování, zachování košíku a převodu anonymního košíku na přihlášeného uživatele. 
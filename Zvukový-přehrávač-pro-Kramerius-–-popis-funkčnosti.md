Modul **Zvukový přehrávač pro Kramerius** zajišťuje přístup k digitalizovaným zvukovým nahrávkám uloženým v digitálních knihovnách, které využívají systém Kramerius. 
Umožňuje vyhledávat a procházet alba, umělce, žánry a sklady, přehrávat skladby přes integrovaný přehrávač, vytvářet frontu skladeb a po uživatelském přihlášení také vytvářet vlastní playlisty a přidávat alba a umělce do své knihovny.

Součástí softwarového řešení je serverová vrstva, která sjednocuje data a ukládá uživatelské informace - playlisty a knihovnu.

**Vytvoření modulu Zvukový přehrávač pro Kramerius bylo podpořeno z programu MK ČR NAKI v rámci realizace projektu „Nový fonograf: naslouchejme zvuku historie“ (DG18P02OVV032).**

_Portál, který je aplikací vyvinutého modulu je dostupný na http://music.kramerius.org a obsahuje zvukové dokumenty z Krameriů Národního muzea, Moravské zemské knihovny v Brně, Krajské knihovny Františka Bartoše ve Zlíně a Městské knihovny v Praze._

## Rozcestník - úvodní stránka
Jako úvodní stránka se uživateli načítá obrazovka s přehledem objektů rozdělených do jednotlivých Žánrů.
Menu umožňuje Přihlášení uživatele, Hledání a Procházení.
Uživatel pracuje napříč zdrojovými digitálními knihovními.

<img alt="home" src="https://user-images.githubusercontent.com/6432774/147942140-2e900196-a86e-4a31-88fb-69b34c6843bd.png" width=50% height=50%>



## Anonymní přístup
Systém umožňuje procházení a hledání pro nepřihlášené uživatele.

## Přihlášení uživatele
Přihlášení je možné kliknutím na položku v menu - Přihlásit. Uživatel se přihlašuje prostřednictvím Google účtu.
Přihlášenému uživateli se zobrazí profilový obrázek. Kliknutím na něj se uživatel může Odhlásit.

Autorizovaný uživatel má možnost sestavování vlastních Playlistů a procházení své Knihovny Alb a Interpretů, které si v rámci procházení označí. 

<img alt="menu" src="https://user-images.githubusercontent.com/6432774/147942944-3e039fc5-9a36-4516-95f1-f46b040376cf.png" width=10% height=10%>

## Vyhledávání
Hledání probíhá formou našeptávání při zadávání jednotlivých písmen dotazu a doporučovány jsou objekty ve formě Alba, Skladby a Interpreta.
Výsledek vyhledávání je uspořádán do formy panelu s náhledem a základním metadatovým popisem. Z výsledku hledání je možnost zahájit přehrávání zvoleného objektu.
U objektu Album a Skladba je zobrazována zdrojová digitální knihovna formou loga.
Stejně jako v klientu systému Kramerius je možné omezit hledání pouze na veřejně dostupné zvukové dokumenty.


<img alt="resultlist" src="https://user-images.githubusercontent.com/6432774/147943231-9796e429-807c-4676-a8f5-c403d0d7f8a3.png" width=50% height=50%>


## Zobrazení
### Album
Pro Album se zobrazuje přehled skladeb. 
Ve spodní části obrazovky jsou doporučené - dle Žánru a Interpreta.

<img alt="album" src="https://user-images.githubusercontent.com/6432774/147943353-72e693d0-4e14-446a-9d65-fb2446191d72.png" width=50% height=50%>

## Přehrávačka
Na spodní liště klienta se po volbě přehrát zobrazí přehrávaná skladba.
Ta může být přehrána jednotlivě nebo v rámci přehrávané fronty skladeb. Tu lze otevřít ikonou šipky v pravé části panelu.
V případě nedostatečných práv se zobrazí informace : Skladba není veřejně přístupná.

<img alt="prehravacka" src="https://user-images.githubusercontent.com/6432774/147943451-a9681a0a-1537-4d8f-820d-2487af8078d8.png" width=50% height=50%>

## Procházení
Digitální knihovnu lze procházet podle Žánru a Interpreta. Rozkliknutím vybrané položky přechází uživatel do zobrazení přehledu Alb, kterém do zvolené kategorie patří dle metadatovéhéo popisu.

## Playlisty
Přihlášený uživatel má možnost vytváření Playlistů, do kterých lze zařazovat skladby a mít je pojmenované.
<img alt="playlist" src="https://user-images.githubusercontent.com/6432774/147943490-defd5fdd-7d39-4ec2-b267-3b7bed49e16a.png" width=50% height=50%>


## Embed prvek
Samostatnou funkcí je tzv embed prvek určený pro vsazení zvukového dokumentu do externí webové stránky. 
Příklad kódu:

`__<iframe width="100%" height="90px" scrolling="no" frameborder="no" src="http://music.kramerius.org/embed/uuid:54716b08-1189-4cf0-9352-c9d267e444cf"></iframe>__`


<img alt="embed" src="https://user-images.githubusercontent.com/6432774/147943602-baf936c7-c572-47e0-bc49-dd7e23e8bdd6.png" width=50% height=50%>
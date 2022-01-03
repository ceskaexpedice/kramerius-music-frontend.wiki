
Aplikace **Klient pro zvukové dokumenty** je rozcestník usnadňující přístup k digitalizovaným zvukovým nahrávkám uloženým v digitálních knihovnách, které využívají systém Kramerius. 
Umožňuje výhledávat a procházet alba, umělce, žánry a sklady. Přehrávat skladby přes integrovaný přehrávač, vytvářet frontu skladeb a po přihlášení si mohou uživatelé vytvářet vlastní playlisty a přidávat alba a umělce do své knihovny.

Součástí je serverová vrstva, která sjednocuje data z a ukládá uživatelské informace - playlisty a knihovnu.

_Portál, který je aplikací vyvinutého modulu je dostupný na http://music.kramerius.org a obsahuje zvukové dokumenty z Krameriů Národního muzea, Moravské zemské knihovny v Brně, Krajské knihovny Františka Bartoše ve Zlíně a Městské knihovny v Praze._

## Rozcestník - úvodní stránka
Jako úvodní stránka se uživateli načítá obrazovka s přehledem objektů rozdělených do jednotlivých Žánrů.
Menu umožňuje Přihlášení uživatele, Hledání a Procházení.
Uživatel v rámci modulu pracuje napříč zdrojovými digitálními knihovními.

<img alt="home" src="https://user-images.githubusercontent.com/6432774/147942140-2e900196-a86e-4a31-88fb-69b34c6843bd.png" width=50% height=50%>


## Anonymní přístup
Systém umožňuje procházení a hledání pro nepřihlášené uživatele.

## Přihlášení uživatele
Přihlášení je možné kliknutím na položku v menu - Přihlásit. Uživatel se přihlašuje prostřednictvím Google účtu.
Přihlášenému uživateli se zobrazí profilový obrázek. Kliknutím na něj se uživatel může Odhlásit.

Autorizovaný uživatel má možnost sestavování vlastních Playlistů a procházení své Knihovny Alb a Interpretů, které si v rámci procházení označí. 

<img alt="menu" src="https://user-images.githubusercontent.com/6432774/147942944-3e039fc5-9a36-4516-95f1-f46b040376cf.png" width=30% height=30%>

## Vyhledávání
Hledání probíhá formou našeptávání při zadávání jednotlivých písmen dotazu a doporučovány jsou objekty ve formě Alba, Skladby a Interpreta.
Výsledek vyhledávání je uspořádán do formy panelu s náhledem a základním metadatovým popisem. Z výsledku hledání je možnost zahájit přehrávání zvoleného objektu.
U objektu Album a Skladba je zobrazována zdrojová digitální knihovna formou loga.
Stejně jako v klientu systému Kramerius je možné omezit hledání pouze na veřejně dostupné zvukové dokumenty.

![vysledky](images/resultlist.png width=50% height=50%>)


## Zobrazení
### Album
Pro Album se zobrazuje přehled skladeb. 
Ve spodní části obrazovky jsou doporučené - dle Žánru a Interpreta.

![Detail](images/album.png)

## Přehrávačka
Na spodní liště klienta se po volbě přehrát zobrazí přehrávaná skladba.
Ta může být přehrána jednotlivě nebo v rámci přehrávané fronty skladeb. Tu lze otevřít ikonou šipky v pravé části panelu.
V případě nedostatečných práv se zobrazí informace : Skladba není veřejně přístupná.

![Prehrávačka](images/prehravacka.png)

## Procházení
Digitální knihovnu lze procházet podle Žánru a Interpreta. Rozkliknutím vybrané položky přechází uživatel do zobrazení přehledu Alb, kterém do zvolené kategorie patří dle metadatovéhéo popisu.

## Playlisty
Přihlášený uživatel má možnost vytváření Playlistů, do kterých lze zařazovat skladby a mít je pojmenované.
![Playlist](images/playlist.png) ![menu_playlist](images/menu_playlist.png)

## Embed prvek
Samostatnou funkcí je tzv embed prvek určený pro vsazení zvukového dokumentu do externí webové stránky. 
![Embed prvek](images/embed.png)
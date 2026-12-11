<a id="faq"></a>

# Często zadawane pytania

[README](../../../README.md) · [Centrum pomocy](README.md) · [Poradniki](tutorials.md) · [Languages](../README.md)

## Kategorie często zadawanych pytań

- [Łączenie i parowanie](#faq-group-connection-and-pairing)
- [Problemy z połączeniem](#faq-group-connection-troubleshooting)
- [Problemy z aplikacją i narzędziami](#faq-group-app-and-tool-troubleshooting)
- [Polecenia i uprawnienia](#faq-group-commands-and-permissions)
- [Odzyskiwanie danych](#faq-group-data-recovery)
- [Korzystanie z funkcji i nauka](#faq-group-features-and-learning)
- [Prywatność i bezpieczeństwo](#faq-group-privacy-and-security)

[Ograniczenia debugowania na różnych urządzeniach](device-debugging-restrictions.md)

Znajdź kroki rozwiązywania problemów według modelu urządzenia z Androidem lub wyświetlanego komunikatu. Obejmują trudności ze znalezieniem debugowania USB lub bezprzewodowego, problemy z połączeniem po sparowaniu, rozłączenia i brak uprawnień.

<a id="faq-group-connection-and-pairing"></a>

## Łączenie i parowanie

<a id="faq-connection-methods"></a>

### Które urządzenie chcesz podłączyć?

W adb toolbox otwórz **Urządzenia → Dodaj nowe urządzenie**. Wybierz **Połączenie lokalne**, aby podłączyć telefon z uruchomionym adb toolbox. Wybierz **Połączenie zdalne** dla innego urządzenia. Jeśli zdecydujesz się skonfigurować debugowanie bezprzewodowe z poziomu komputera, przygotuj komputer i kabel USB do transmisji danych.

#### Podłącz własny telefon · Połączenie lokalne

W adb toolbox dotknij **Dodaj nowe urządzenie**, a następnie wybierz **Połączenie lokalne**.

[Podłącz własny telefon](local-connection.md#section-1)

##### Shizuku · Zalecane

Na telefonie z Androidem 11 lub nowszym, który obsługuje debugowanie bezprzewodowe, otwórz okno parowania. Następnie rozwiń panel powiadomień i wpisz kod parowania. Nie potrzebujesz komputera.

[Obejrzyj film o bezprzewodowym parowaniu własnego telefonu](https://youtube.com/shorts/5k7PbHxuu_8)

##### Metoda uniwersalna

Wpisz adres i port tego telefonu. Przy ręcznym parowaniu użyj podzielonego ekranu, aby okno z kodem parowania pozostało otwarte.

[Obejrzyj film o łączeniu własnego telefonu metodą uniwersalną](https://youtube.com/shorts/ePioznkFEVg)

##### Metoda terminalowa

Wprowadź polecenie ADB w terminalu adb toolbox, aby połączyć się z tym telefonem.

[Obejrzyj film o łączeniu własnego telefonu przez terminal](https://youtube.com/shorts/PPmwlESYqkw)

#### Podłącz inne urządzenie · Połączenie zdalne

Aby połączyć inny telefon, tablet lub Android TV, połącz oba urządzenia z tą samą siecią Wi-Fi. Jeśli łączysz system samochodowy obsługujący debugowanie sieciowe, podłącz go do hotspotu telefonu zgodnie z poradnikiem dla samochodu.

[Podłącz inny telefon lub tablet](remote-connection.md#section-1)

[Podłącz Android TV lub przystawkę telewizyjną](android-tv.md#section-1)

[Podłącz system samochodowy z Androidem](automotive.md#section-1)

##### Metoda uniwersalna · Zalecane

Wprowadź adres drugiego urządzenia i port połączenia. Jeśli wymaga parowania, wprowadź także port parowania i kod.

[Obejrzyj film o połączeniu zdalnym metodą uniwersalną](https://youtube.com/shorts/zF-EuqXL35c)

##### Metoda terminalowa

Wprowadź polecenie ADB w terminalu adb toolbox, aby połączyć się z drugim urządzeniem.

[Obejrzyj film o połączeniu zdalnym przez terminal](https://youtube.com/shorts/07cEMJ6YHII)

#### Włącz debugowanie bezprzewodowe z komputera

Konfiguracja za pomocą komputera działa na systemie Android 5.0 i nowszych, w tym na Androidzie 11 i nowszych. Twój telefon musi obsługiwać ADB i umożliwiać włączenie debugowania USB. Włącz **Debugowanie USB**, podłącz telefon do komputera kablem USB do transmisji danych i dotknij **Zezwól** na telefonie, jeśli pojawi się monit. Gdy komputer poinformuje, że debugowanie bezprzewodowe jest włączone, odłącz kabel i wybierz **Metoda uniwersalna** w adb toolbox. Aby podłączyć telefon z systemem Android 5 lub 6, uruchom adb toolbox na osobnym telefonie z systemem Android 7.0 lub nowszym.

[Zobacz, jak włączyć debugowanie bezprzewodowe z komputera](open-wireless-debugging.md#download)

**Port parowania i port połączenia:** port parowania i kod znajdziesz w oknie **Sparuj urządzenie za pomocą kodu parowania**. Przy połączeniu przez systemową funkcję **Debugowanie bezprzewodowe** adres IP i port połączenia znajdziesz na jej głównym ekranie. Wpisz te dane w odpowiednie pola. Nie wpisuj portu parowania w polu portu połączenia.

**Nie możesz znaleźć debugowania bezprzewodowego?** Najpierw sprawdź **Opcje programistyczne**. Jeśli telefon nie ma tego przełącznika, możesz włączyć debugowanie za pomocą komputera. W przypadku telewizora sprawdź w poradniku Android TV, czy obsługuje debugowanie sieciowe.

**Urządzenie jest sparowane, ale nie łączy się:** jeśli używasz systemowego debugowania bezprzewodowego, sprawdź, czy nadal jest włączone, i odczytaj aktualny port połączenia z głównego ekranu. Przy łączeniu innego urządzenia połącz oba z tą samą siecią Wi-Fi. Jeśli sieć gościnna blokuje połączenia między urządzeniami, spróbuj w zwykłej sieci Wi-Fi.

<a id="faq-connection-setup"></a>

### Czego potrzebuję do podłączenia urządzenia?

Na urządzeniu, które chcesz połączyć, znajdź przełącznik **Debugowanie bezprzewodowe**. Przy łączeniu innego telefonu, tabletu lub telewizora połącz oba urządzenia z tą samą siecią Wi-Fi. Jeśli łączysz system samochodowy przez hotspot telefonu, wykonaj kroki z poradnika dla samochodu.

**Sparuj bez komputera.** Użyj telefonu z systemem Android 11 lub nowszym i funkcją **Debugowanie bezprzewodowe**. Przed włączeniem debugowania połącz go z Wi-Fi.

W przypadku własnego telefonu zobacz [jak włączyć debugowanie bezprzewodowe](local-connection.md#section-1).

W przypadku innego telefonu lub tabletu zobacz [jak skonfigurować debugowanie na tym urządzeniu](remote-connection.md#section-1).

**Włączenie za pomocą komputera:** przygotuj komputer i kabel USB do przesyłania plików. Tego sposobu możesz spróbować na telefonie z Androidem 5.0 lub nowszym, który obsługuje ADB.

Wykonaj [kroki włączania debugowania USB na telefonie](open-wireless-debugging.md#prepare-phone), aby go podłączyć i autoryzować komputer. Następnie włącz debugowanie bezprzewodowe w aplikacji na komputerze. Gdy się uda, [wpisz adres i port w adb toolbox zgodnie z instrukcją](open-wireless-debugging.md#connect-in-adb-toolbox).

**Telewizor lub system samochodowy:** najpierw sprawdź, czy urządzenie obsługuje debugowanie ADB, a następnie wykonaj kroki dla danego typu urządzenia. Sam przełącznik **Debugowanie USB** nie oznacza, że można już połączyć się bezprzewodowo.

[Podłącz Android TV](android-tv.md#section-1)

[Podłącz system samochodowy z Androidem](automotive.md)

<a id="faq-local-connection"></a>

### Jak podłączyć własny telefon?

Telefon z Androidem 5.0 lub nowszym, który obsługuje ADB, może korzystać ze stałego portu 5555 włączonego za pomocą komputera. Przy łączeniu nie trzeba wtedy wpisywać kodu parowania. Ta metoda działa także na Androidzie 11 i nowszych. Jeśli w ustawieniach telefonu jest przełącznik **Debugowanie bezprzewodowe**, możesz też sparować urządzenie bezpośrednio na telefonie.

#### Bez komputera: telefon obsługujący debugowanie bezprzewodowe

1. Otwórz **Urządzenia** w adb toolbox i dotknij **Dodaj nowe urządzenie**.
2. Wybierz **Połączenie lokalne → Shizuku**, a następnie dotknij **Kontynuuj**.

Skorzystaj z [przewodnika dotyczącego podłączania własnego telefonu](local-connection.md), aby włączyć debugowanie, zezwolić na dostęp i wprowadzić kod parowania.

**Włączenie za pomocą komputera:** najpierw wykonaj [kroki włączania debugowania za pomocą komputera](open-wireless-debugging.md#download). Po pomyślnym włączeniu na telefonie z Androidem 7.0 lub nowszym wykonaj [kroki połączenia lokalnego](open-wireless-debugging.md#connect-own-phone). Telefon z Androidem 5 lub 6 połącz [zdalnie z innego telefonu](open-wireless-debugging.md#connect-another-phone).

Jeśli telefon jest sparowany, ale nie łączy się, sprawdź w zakładce **Urządzenia**, czy pod jego nazwą widnieje **Tryb parowania** czy **Tryb bezprzewodowy TCP/IP**. Następnie wykonaj [kroki ponownego połączenia własnego telefonu](local-connection.md#connection-check).

<a id="faq-local-connection-without-computer"></a>

### Jak połączyć własny telefon bez komputera?

Telefon z Androidem 11 lub nowszym, który obsługuje **Debugowanie bezprzewodowe**, możesz połączyć bez komputera.

1. Połącz telefon z siecią Wi-Fi.
2. Sparuj telefon zgodnie z [poradnikiem łączenia własnego telefonu](local-connection.md).

Jeśli telefon ma Androida 10 lub starszego albo nie ma przełącznika **Debugowanie bezprzewodowe**, do pierwszego włączenia zwykle potrzebny jest komputer. Wykonaj [kroki włączania debugowania bezprzewodowego za pomocą komputera](open-wireless-debugging.md#prepare-phone). Po potwierdzeniu włączenia odłącz kabel i połącz się z telefonu.

Jeśli stały port 5555 jest nadal aktywny, [wprowadź adres i port w adb toolbox](open-wireless-debugging.md#connect-own-phone), aby ponownie się połączyć. Po ponownym uruchomieniu telefonu zwykle konieczne będzie ponowne włączenie stałego portu.

<a id="faq-wireless-pairing-code"></a>

### Gdzie znaleźć kod parowania bezprzewodowego i gdzie go wprowadzić?

Na urządzeniu, które chcesz połączyć, otwórz **Opcje programistyczne → Debugowanie bezprzewodowe → Sparuj urządzenie za pomocą kodu parowania**. Zobaczysz sześciocyfrowy kod. Przy łączeniu własnego telefonu metodą **Shizuku** rozwiń panel powiadomień, rozwiń powiadomienie **Parowanie bezprzewodowe** i dotknij **Wprowadź kod parowania**. Przy łączeniu innego telefonu lub tabletu pozostaw otwarte okno parowania na tamtym urządzeniu, a dane wpisz w adb toolbox na swoim telefonie.

Jeśli komputer już potwierdził, że debugowanie bezprzewodowe jest włączone, wyłącz **Kod parowania** w adb toolbox. Użyj adresu i portu z [kroków połączenia](open-wireless-debugging.md#connect-in-adb-toolbox).

[Wprowadź kod w panelu powiadomień](local-connection.md#section-2)

W przypadku innego telefonu lub tabletu [wprowadź ręcznie szczegóły parowania](remote-connection.md#section-2).

Aby połączyć własny telefon ręcznie, wyświetl Ustawienia i adb toolbox na podzielonym ekranie. Jeśli telefon nie obsługuje podziału ekranu, sparuj go przez powiadomienie.

Przy łączeniu innego telefonu pozostaw na nim otwarte okno z kodem parowania. Dane wpisz na swoim telefonie. Nie musisz dzielić ekranu.

#### Połącz własny telefon na podzielonym ekranie

1. W adb toolbox wybierz **Połączenie lokalne → Metoda uniwersalna**, a następnie dotknij **Kontynuuj**.
2. Włącz **Kod parowania** i wyłącz **Włącz TCP/IP 5555 (zalecane)**. Użyj portu połączenia z głównego ekranu **Debugowanie bezprzewodowe**.
3. Umieść Ustawienia i adb toolbox na podzielonym ekranie, aby oba pozostały widoczne.
4. Na głównym ekranie **Debugowanie bezprzewodowe** w telefonie zanotuj adres IP i port połączenia.
5. Otwórz okno z kodem parowania, zanotuj port i kod parowania, a następnie pozostaw to okno otwarte.
6. W adb toolbox wprowadź adres IP, port połączenia, port parowania i kod. Pozostaw otwarte okno parowania w Ustawieniach.
7. Dotknij **Sparuj**. Gdy zobaczysz **Urządzenie sparowane. Możesz teraz się połączyć.**, dotknij **Połącz**.

Po ponownym otwarciu okna z kodem parowania kod i port mogą się zmienić. Wpisz wartości aktualnie wyświetlane na telefonie.

<a id="faq-wireless-pairing-port"></a>

### Który port wpisać podczas parowania?

Port połączenia znajdziesz na głównym ekranie **Debugowanie bezprzewodowe**, a port parowania w oknie **Sparuj urządzenie za pomocą kodu parowania**. Każdy port to liczba po dwukropku w odpowiednim adresie.

Port połączenia może się zmienić, jeśli wyłączysz i włączysz debugowanie bezprzewodowe. Przy ponownym łączeniu użyj aktualnego portu widocznego na głównym ekranie.

**Jeśli stały port 5555 został już pomyślnie włączony:** wpisz `5555` jako port połączenia i wyłącz **Kod parowania**. Nie musisz wpisywać portu ani kodu parowania. Zobacz [przykład wpisywania adresu](open-wireless-debugging.md#connect-in-adb-toolbox).

W przypadku innego telefonu lub tabletu zobacz [przykład formularza parowania](remote-connection.md#section-2).

<a id="faq-group-connection-troubleshooting"></a>

## Problemy z połączeniem

<a id="faq-connection-troubleshooting"></a>

### Co zrobić, gdy po sparowaniu nie działa połączenie bezprzewodowe lub komputer nie wykrywa telefonu?

Jeśli urządzenie jest sparowane, ale nie można się połączyć, otwórz główny ekran **Debugowanie bezprzewodowe** na tym urządzeniu. Wprowadź jego aktualny adres IP i port połączenia w adb toolbox i dotknij **Połącz**. Ponowne parowanie jest potrzebne tylko wtedy, gdy poprzednie parowanie już nie działa.

**Komputer nie wykrywa telefonu?** Odblokuj telefon, włącz **Debugowanie USB** i dotknij **Zezwól**, jeśli pojawi się monit o autoryzację. Podłącz telefon ponownie do komputera kablem USB do przesyłania danych. Jeśli nadal nie ma go na liście, wykonaj [kroki sprawdzania kabla, sterownika i uprawnień](open-wireless-debugging.md#computer-usb-problems).

#### Urządzenie nie łączy się

1. Jeśli korzystasz z wbudowanego debugowania bezprzewodowego systemu Android, upewnij się, że przełącznik jest nadal włączony. Jeśli używasz stałego portu 5555, zazwyczaj będziesz musiał go ponownie włączyć po ponownym uruchomieniu telefonu.
2. W przypadku innego telefonu, tabletu lub telewizora podłącz oba urządzenia do tej samej sieci Wi-Fi. Zmień sieć, jeśli Twoja gościnna sieć Wi-Fi blokuje połączenia między urządzeniami.
3. Przy systemowym debugowaniu bezprzewodowym otwórz jego główny ekran na urządzeniu, które chcesz połączyć, i sprawdź adres IP oraz port połączenia. Przy stałym porcie 5555 sprawdź adres i port zgodnie z [krokami połączenia przez stały port](open-wireless-debugging.md#connect-in-adb-toolbox).

**Włączenie za pomocą komputera:** na telefonie obsługującym ADB z Androidem 5.0 lub nowszym, w tym Androidem 11 i nowszym, wykonaj [kroki włączania debugowania bezprzewodowego za pomocą komputera](open-wireless-debugging.md#prepare-phone).

**Czy komputer potwierdził, że debugowanie jest włączone?** Możesz pominąć parowanie. Sprawdź typ połączenia, adres IP i port zgodnie z [krokami w adb toolbox](open-wireless-debugging.md#connect-in-adb-toolbox).

**Czy przełącznik wyłączył się lub debugowanie USB zostało zatrzymane w trybie samego ładowania?** Sprawdź [Ustawienia debugowania USB dla Twojego modelu](device-debugging-restrictions.md#usb-debugging).

Jeśli trzeba sparować urządzenie ponownie, wybierz poniżej kroki dla urządzenia, które chcesz połączyć.

Twój własny telefon: [sparuj poprzez powiadomienie](local-connection.md#section-2).

Inny telefon lub tablet: [sparuj ręcznie](remote-connection.md#section-2).

Jeśli własny telefon jest sparowany, ale nadal się nie łączy, wykonaj [kroki ponownego połączenia](local-connection.md#connection-check).

#### Urządzenie jest połączone, ale narzędzie wyświetla błąd

1. Na ekranie **Urządzenia** dotknij koła zębatego obok urządzenia i wybierz **Rozłącz**.
2. Połącz się ponownie, a następnie ponownie otwórz menu koła zębatego i wybierz **Wybierz urządzenie**.
3. Otwórz ponownie narzędzie, które pokazało błąd.

Jeśli błąd nadal się pojawia, sprawdź dostępność aktualizacji tam, gdzie pobrano aplikację, a następnie otwórz ją ponownie. Jeśli zainstalowano ją z Google Play, sprawdź [stronę adb toolbox w Google Play](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).

Odinstalowanie może usunąć dane aplikacji. Przed ponowną instalacją zapisz potrzebne pliki i ustawienia oraz upewnij się, że nadal możesz pobrać aplikację z tego samego źródła.

<a id="faq-unauthorized-device"></a>

### Co zrobić, gdy ADB wyświetla `unauthorized` (brak autoryzacji)?

Jeśli ADB wyświetla `unauthorized` lub `$ADB_VENDOR_KEYS`, zwykle oznacza to, że telefon, z którym chcesz się połączyć, nie zezwolił jeszcze na debugowanie. Przy połączeniu przez USB lub stały port odblokuj ten telefon i potwierdź autoryzację. Przy połączeniu kodem parowania usuń stare parowanie na tym telefonie, a następnie sparuj go ponownie.

1. Odblokuj telefon, z którym chcesz się połączyć. Jeśli jest podłączony przez USB, uruchom **Open Wireless Debugging** na komputerze. Jeśli używasz stałego portu, dotknij **Połącz** w adb toolbox.
2. Gdy telefon poprosi o zezwolenie na debugowanie, dotknij **Zezwól**. Po autoryzacji urządzenia łączonego przez stały port sprawdź na ekranie **Urządzenia** w adb toolbox, czy ma status **Połączono**.

Jeśli po parowaniu bezprzewodowym nadal widzisz brak autoryzacji, otwórz **Debugowanie bezprzewodowe** na telefonie, który chcesz połączyć. Usuń z niego zapis parowania adb toolbox i sparuj ponownie.

Twój własny telefon: [sparuj poprzez powiadomienie](local-connection.md#section-2).

Inny telefon lub tablet: [sparuj ręcznie](remote-connection.md#section-2).

Jeśli nadal brakuje autoryzacji, możesz zresetować klucz ADB w adb toolbox. Inne urządzenia, które wcześniej autoryzowały tę aplikację, mogą później wymagać ponownego parowania lub zezwolenia na połączenie.

#### Zresetuj klucz ADB

1. W ustawieniach adb toolbox dotknij **Zresetuj klucz ADB**.
2. Sparuj ponownie lub zezwól na połączenie na telefonie.

<a id="faq-pairing-client-error"></a>

### Co zrobić, jeśli adb toolbox nie może uruchomić klienta parowania?

Na telefonie, z którym chcesz się połączyć, otwórz **Debugowanie bezprzewodowe → Sparuj urządzenie za pomocą kodu parowania**. Pozostaw okno dialogowe otwarte.

1. W przypadku innego telefonu połącz oba telefony z tą samą siecią Wi-Fi.
2. W telefonie, z którym chcesz się połączyć, wyłącz i włącz **Debugowanie bezprzewodowe**, a następnie stuknij **Sparuj urządzenie za pomocą kodu parowania**.
3. Pozostaw okno parowania otwarte i spróbuj ponownie z aktualnie wyświetlanym portem parowania i kodem.

#### Brak powiadomienia o parowaniu na Twoim telefonie

1. Zezwól na powiadomienia z adb toolbox w Ustawieniach Androida.
2. Wróć do przewodnika połączeń w aplikacji i dotknij **Połącz**.

Możesz też wybrać opcję **Metoda uniwersalna** i [ręcznie wpisać dane parowania](#faq-wireless-pairing-code).

Jeśli parowanie nadal się nie powiedzie, sprawdź dostępność aktualizacji w miejscu pobrania aplikacji, a następnie otwórz ją ponownie i spróbuj jeszcze raz. Jeśli aplikacja została zainstalowana z Google Play, sprawdź [stronę adb toolbox w sklepie](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox). [Przewodnik parowania bezprzewodowego Androida](https://developer.android.com/tools/adb#wireless)

Twój własny telefon: [sparuj poprzez powiadomienie](local-connection.md#section-2).

Inny telefon lub tablet: [sparuj ręcznie drugie urządzenie](remote-connection.md#section-2).

Jeśli parowanie nie udaje się zaraz po wpisaniu kodu albo aplikacja stale szuka usługi parowania, wykonaj [kroki rozwiązywania problemów z parowaniem bezprzewodowym](device-debugging-restrictions.md#wireless-pairing).

Jeśli masz komputer, na telefonie z Androidem 5.0 lub nowszym możesz zamiast tego [włączyć debugowanie bezprzewodowe za pomocą komputera](open-wireless-debugging.md#prepare-phone). Włącza się je przez USB. Gdy się uda, wróć do adb toolbox i połącz telefon, bez kolejnych prób parowania bezprzewodowego.

<a id="faq-adb-server"></a>

### Co zrobić, jeśli usługa ADB nie uruchamia się lub nie odpowiada?

1. W adb toolbox otwórz **Urządzenia** i dotknij **Uruchom ponownie** na karcie **Usługa ADB**.
2. Poczekaj, aż usługa wyświetli **Działa**, a następnie podłącz urządzenie.
3. Kliknij koło zębate obok urządzenia i wybierz **Wybierz urządzenie**.
4. Zmień **Port usługi ADB** w ustawieniach tylko wtedy, gdy błąd mówi, że port jest już używany.

**Port usługi ADB** to port używany przez sam adb toolbox.

Podczas podłączania do telefonu lub telewizora wprowadź port połączenia pokazany na tym urządzeniu.

<a id="faq-unstable-connection"></a>

### Co zrobić, gdy połączenie ADB jest niestabilne?

#### Wbudowane debugowanie bezprzewodowe systemu Android

1. Sprawdź, czy telefon jest nadal podłączony do sieci Wi-Fi, a **Debugowanie bezprzewodowe** jest nadal włączone.
2. Po zmianie sieci Wi-Fi lub ponownym włączeniu debugowania bezprzewodowego sprawdź adres IP i port połączenia na głównym ekranie debugowania bezprzewodowego. Wpisz aktualne dane w adb toolbox.

**Jeśli włączyłeś już stały port 5555.** W przypadku własnego telefonu nadal używaj `127.0.0.1:5555`. W przypadku innego telefonu sprawdź nowy adres IP tego telefonu po przełączeniu sieci i zachowaj port `5555`.

#### Połączenie zrywa się tylko po zablokowaniu ekranu lub przejściu aplikacji do tła

1. W ustawieniach adb toolbox dotknij **Ignoruj optymalizację baterii**, aby zezwolić aplikacji na działanie w tle.
2. Jeśli Twój telefon ma osobne ustawienia dla aplikacji działających w tle, zezwól tam adb toolbox na działanie w tle, a następnie połącz się ponownie.

Przy łączeniu własnego telefonu możesz wyłączyć Wi-Fi po pomyślnym włączeniu TCP/IP 5555. Zobacz [jak włączyć stały port przy połączeniu lokalnym](local-connection.md#tcpip-on-pairing).

Po ponownym uruchomieniu telefonu zwykle konieczne będzie ponowne włączenie stałego portu. Jeśli korzystałeś z komputera, wykonaj [kroki, aby ponownie włączyć debugowanie](open-wireless-debugging.md#after-restart). Jeśli parowanie odbyło się poprzez powiadomienie, wykonaj [kroki, aby ponownie podłączyć własny telefon](local-connection.md#tcpip-reconnect).

<a id="faq-slow-connection"></a>

### Co zrobić, gdy nie można się połączyć lub polecenie długo nie zwraca wyniku?

#### Aplikacja cały czas wyświetla „Łączenie”

1. Jeśli urządzenie było parowane kodem, sprawdź, czy **Debugowanie bezprzewodowe** jest włączone, i porównaj adres IP oraz port połączenia z danymi na jego głównym ekranie. Jeśli używasz stałego portu, upewnij się, że nadal jest włączony. Po ponownym uruchomieniu telefonu zwykle trzeba ponownie włączyć stały port.
2. W przypadku innego telefonu upewnij się, że oba telefony są w tej samej sieci Wi-Fi i połącz się ponownie.

#### Urządzenie jest podłączone, ale polecenie nic nie zwraca

1. Otwórz **Terminal** i wybierz sesję, w której nie jest uruchomiona żadna inna komenda.
2. Wpisz `pwd`, aby wyświetlić ścieżkę bieżącego folderu.

**Widać ścieżkę folderu:** połączenie działa, a poprzednie polecenie może nadal przetwarzać pliki lub dane.

**Brak wyniku:** wykonaj [kroki dla urządzenia połączonego, na którym nie działają polecenia](#faq-command-not-working), aby połączyć je ponownie, i spróbuj jeszcze raz.

Polecenia skanujące wiele plików lub wyświetlające dużo treści mogą wymagać chwili oczekiwania. Polecenia wyświetlające na bieżąco dzienniki działają bez przerwy i trzeba je zatrzymać ręcznie.

<a id="faq-multiple-devices"></a>

### Jak wybrać pomiędzy kilkoma urządzeniami lub emulatorami?

Otwórz **Urządzenia** i wybierz **Wybierz urządzenie** przy telefonie, telewizorze lub emulatorze, na którym chcesz pracować. Gdy zobaczysz **Urządzenie wybrane**, wróć do narzędzia lub terminala.

1. Otwórz **Urządzenia** w adb toolbox. Jeśli brakuje urządzenia, dotknij **Odśwież listę**.
2. Znajdź urządzenie, dotknij koła zębatego po prawej stronie i wybierz **Wybierz urządzenie**.
3. Gdy zobaczysz **Urządzenie wybrane**, wróć do terminala i wprowadź polecenie.

Jeśli wpisujesz polecenia ADB bezpośrednio, na przykład w terminalu komputera, wskaż urządzenie za pomocą jego numeru seryjnego.

[Przykłady wyboru urządzenia](#r7-adb-设备选择命令) · [Dokumentacja Android ADB](https://developer.android.com/tools/adb)

<a id="r7-adb-设备选择命令"></a>

#### Polecenia ADB służące do wyboru urządzenia

Jeśli chcesz tylko włączyć TCP/IP 5555, skorzystaj z [Open Wireless Debugging](open-wireless-debugging.md). Otwórz aplikację, wybierz telefon i kliknij **Enable wireless debugging**. Nie musisz osobno instalować ADB. Poniżej znajdziesz przykłady ręcznego wyboru urządzenia.

Te polecenia wykonuj na komputerze. Jeśli nie masz jeszcze ADB, pobierz pakiet dla swojego systemu z [oficjalnej strony Platform-Tools](https://developer.android.com/tools/releases/platform-tools) i rozpakuj go.

Przejdź do rozpakowanego folderu `platform-tools` i otwórz w nim terminal.

W Windows PowerShell zamień `adb` na początku każdego polecenia na `.\adb`. W systemie macOS lub Linux użyj `./adb`. Pozostaw resztę polecenia, jak pokazano.

1. Wpisz następujące polecenie, aby wyświetlić listę urządzeń.

   ```sh
   adb devices
   ```

   W tym przykładzie wymieniono telefon, telewizor i emulator. Użyj numeru seryjnego wyświetlonego na Twoim komputerze.

   ```text
   List of devices attached
   R58N123ABCD           device
   192.168.1.50:5555     device
   emulator-5554        device
   ```

2. Znajdź urządzenie, na którym chcesz pracować, i skopiuj jego identyfikator z pierwszej kolumny. Wartość `device` w drugiej kolumnie oznacza połączenie. W powyższym przykładzie:

   `R58N123ABCD` to telefon podłączony kablem USB.

   `192.168.1.50:5555` to telewizor podłączony przez Wi-Fi.

   `emulator-5554` to emulator Androida działający na Twoim komputerze.

   Użyj identyfikatora i portu z własnej listy urządzeń.

3. Poniżej znajdziesz osobne przykłady dla telefonu i telewizora. Przed wykonaniem polecenia zastąp identyfikator po `-s` skopiowanym identyfikatorem urządzenia.

   Sprawdź wersję Androida w telefonie

   ```sh
   adb -s R58N123ABCD shell getprop ro.build.version.release
   ```

   Sprawdź wersję Androida telewizora

   ```sh
   adb -s 192.168.1.50:5555 shell getprop ro.build.version.release
   ```

4. Przeczytaj numer wersji zwrócony przez polecenie.

   Przykładowy wynik (nie wpisuj go):

   ```text
   14
   ```

   Tutaj `14` oznacza, że wybrane urządzenie ma system Android 14. Twoje urządzenie może wyświetlać inną wersję.

Opcja `-s` wskazuje urządzenie tylko dla bieżącego polecenia. Do każdego kolejnego polecenia dodaj `-s IDENTYFIKATOR_URZADZENIA`.

Stan `unauthorized` na liście oznacza brak autoryzacji. Najpierw zobacz [co zrobić z nieautoryzowanym urządzeniem](#faq-unauthorized-device).

Stan `offline` oznacza problem z połączeniem. Połącz urządzenie ponownie zgodnie z [rozwiązywaniem problemów z połączeniem](#faq-connection-troubleshooting).

<a id="faq-group-app-and-tool-troubleshooting"></a>

## Problemy z aplikacją i narzędziami

<a id="faq-app-not-working"></a>

### Co zrobić, gdy adb toolbox nie otwiera się lub nie działa?

#### Aplikacja nie otwiera się lub ulega awarii

1. Sprawdź dostępność aktualizacji tam, gdzie pobrałeś aplikację. Jeśli aplikacja została zainstalowana z Google Play, otwórz [stronę adb toolbox w sklepie](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).
2. Otwórz ponownie aplikację.

Jeśli aktualizacja nie pomoże, spróbuj zainstalować ponownie. Odinstalowanie może spowodować usunięcie danych aplikacji. Najpierw zapisz wszystkie potrzebne pliki i ustawienia, a następnie sprawdź, czy nadal możesz pobrać aplikację z tego samego miejsca.

#### Aplikacja otwiera się, ale narzędzie nie działa

1. Otwórz **Urządzenia** w adb toolbox i sprawdź, czy urządzenie, na którym chcesz pracować, ma status **Połączono**.
2. Jeśli urządzenie nie jest połączone, sprawdź ustawienia debugowania, adres IP i port zgodnie z [przygotowaniem do połączenia](#faq-connection-setup).
3. Kliknij koło zębate obok urządzenia i wybierz **Wybierz urządzenie**.
4. Jeśli tylko jedno narzędzie wyświetla błąd, zobacz [co zrobić, gdy narzędzie wyświetla błąd](#faq-tool-errors).

<a id="faq-toolbox-initialization"></a>

### Co zrobić, gdy urządzenie pokazuje „Połączono”, ale narzędzia się nie otwierają?

Na ekranie **Urządzenia** otwórz menu koła zębatego obok podłączonego telefonu lub telewizora i wybierz **Wybierz urządzenie**. Otwórz narzędzie, gdy zobaczysz **Urządzenie wybrane**. Jeśli nadal się nie ładuje, połącz się ponownie i spróbuj jeszcze raz.

1. Na ekranie **Urządzenia** dotknij koła zębatego obok urządzenia i wybierz **Rozłącz**.
2. Podłącz ponownie urządzenie, a następnie wybierz **Wybierz urządzenie** z menu koła zębatego.
3. Otwórz ponownie narzędzie.

Jeśli polecenia terminala działają i nie można otworzyć tylko jednego narzędzia, zobacz [co zrobić, gdy narzędzie wyświetli błąd](#faq-tool-errors).

Niektóre narzędzia wymagają odczytu informacji o urządzeniu lub dostępu do funkcji systemowych. Samo połączenie z urządzeniem nie oznacza, że masz uprawnienia do wszystkich operacji.

Jeśli pojawi się błąd uprawnień ADB, znajdź odpowiednie kroki w [opisie uprawnień debugowania urządzenia](device-debugging-restrictions.md#adb-permissions). System nadal ogranicza część operacji.

<a id="faq-tool-errors"></a>

### Co powinienem zrobić, jeśli narzędzie wyświetla błąd?

1. Na ekranie **Urządzenia** w adb toolbox znajdź urządzenie, na którym chcesz pracować, i sprawdź, czy ma status **Połączono**.
2. Naciśnij koło zębate po prawej stronie i wybierz **Wybierz urządzenie**.
3. Otwórz ponownie narzędzie, które zgłosiło błąd, i powtórz czynność. Zapisz pełny komunikat o błędzie lub zrób jego zrzut ekranu.
4. Jeśli błąd nadal się pojawia, zanotuj model telefonu, wersję Androida i wersję aplikacji. Opisz, które przyciski naciśnięto przed błędem, i dołącz pełny komunikat do zgłoszenia.
5. Przed udostępnieniem zrzutu ekranu ukryj kody parowania i inne prywatne informacje.
6. Zgłoś problem w sekcji **Pomysły na funkcje · Informacje zwrotne** w aplikacji lub wyślij e-mail na adres `support@nextaix.com`.

<a id="faq-app-info-redirect"></a>

### Co zrobić, gdy aplikacja ciągle przekierowuje do ekranu „Informacje o aplikacji” w Androidzie?

Sprawdź dostępność aktualizacji w miejscu, w którym pobrałeś aplikację, a następnie otwórz ją ponownie. Jeśli aplikacja została zainstalowana z Google Play, użyj [strony adb toolbox w sklepie](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).

#### Przekierowanie przy otwieraniu pliku lub zapisywaniu zrzutu ekranu

1. W telefonie przejdź do **Ustawienia → Aplikacje**, znajdź adb toolbox i sprawdź jego uprawnienia do plików.
2. Na Androidzie 11 lub nowszym wyszukaj w Ustawieniach **Dostęp do wszystkich plików**, znajdź adb toolbox i przyznaj ten dostęp. Na starszych wersjach Androida przyznaj uprawnienie do pamięci.
3. Wróć do adb toolbox i spróbuj ponownie otworzyć plik lub zapisać zrzut ekranu.

Jeśli przy każdym uruchomieniu otwiera się ekran **Informacje o aplikacji**, ale nie ma wyjaśnienia, jakie uprawnienie trzeba przyznać, zgłoś to w aplikacji i opisz czynności wykonane przed wystąpieniem problemu.

<a id="faq-libfs-error"></a>

### Co zrobić, jeśli plik `lib/arm/libfs.so` jest niedostępny lub nie można go znaleźć?

Przeczytaj cały komunikat po `lib/arm/libfs.so`. Inaczej postępuje się przy błędzie ładowania składnika aplikacji, a inaczej przy braku pliku wskazanego w poleceniu.

1. Sprawdź dostępność aktualizacji tam, gdzie pobrałeś aplikację. Jeśli aplikacja została zainstalowana z Google Play, otwórz [stronę adb toolbox w sklepie](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox). Po aktualizacji otwórz aplikację ponownie i spróbuj jeszcze raz.
2. Jeśli błąd dotyczy polecenia wpisanego samodzielnie, sprawdź, czy zawiera ono ścieżkę do pliku ze starszej wersji aplikacji i czy plik nadal znajduje się w tym miejscu.
3. Jeśli nadal pojawia się ten sam błąd, prześlij przez **Informacje zwrotne** w aplikacji pełny komunikat o błędzie, wersję aplikacji i opis czynności wykonanych przed błędem.

<a id="faq-storage-permission"></a>

### Dlaczego adb toolbox potrzebuje dostępu do plików na moim telefonie?

adb toolbox potrzebuje dostępu do pamięci telefonu, aby przeglądać pliki lokalne, zapisywać pliki z innego urządzenia lub zapisywać zrzuty ekranu.

Na Androidzie 11 lub nowszym system wymaga **Dostępu do wszystkich plików**. Na starszych wersjach wymaga uprawnienia do pamięci.

To uprawnienie dotyczy pamięci w telefonie z uruchomionym adb toolbox. Na innym telefonie dostęp do plików zależy od uprawnień systemowych tego telefonu. Prywatne foldery innych aplikacji pozostają chronione. [Uprawnienia do współdzielonej pamięci Androida](https://developer.android.com/training/data-storage/manage-all-files)

<a id="faq-app-installation-source"></a>

### Dlaczego na moim telefonie jest adb toolbox?

1. Otwórz **Ustawienia → Aplikacje**, znajdź adb toolbox i otwórz **Informacje o aplikacji**.
2. Poszukaj źródła instalacji lub **Szczegóły aplikacji**. Jeśli znajduje się tam link do sklepu z aplikacjami, otwórz go i sprawdź nazwę aplikacji i jej twórcę.

Aplikacja mogła zostać zainstalowana przy przenoszeniu danych z innego telefonu lub przywracaniu kopii zapasowej. Po samej nazwie nie da się ustalić, kto ją zainstalował. Jeśli już jej nie potrzebujesz, możesz ją odinstalować w ustawieniach systemu.

<a id="faq-group-commands-and-permissions"></a>

## Polecenia i uprawnienia

<a id="faq-command-not-working"></a>

### Co zrobić, gdy ADB jest połączone, ale nie można wykonywać poleceń?

#### Najpierw sprawdź połączenie

1. Otwórz **Urządzenia** w adb toolbox i sprawdź, czy urządzenie, na którym chcesz pracować, ma status **Połączono**.
2. Kliknij koło zębate obok urządzenia i wybierz **Wybierz urządzenie**.
3. Otwórz **Terminal** i w sekcji **Lista urządzeń** dotknij karty terminala z nazwą urządzenia. Jeśli jego terminal jest już otwarty, użyj dotychczasowej karty. Jeśli nie widzisz listy, wróć do niej ikoną domu. Wpisz `pwd` i wyślij polecenie.

**Widać ścieżkę folderu:** połączenie działa. Sprawdź pisownię, ścieżkę pliku i uprawnienia w pierwotnym poleceniu.

#### Jeśli polecenie nic nie zwróci

1. Wróć na ekran **Urządzenia**, dotknij koła zębatego obok urządzenia i wybierz **Rozłącz**.
2. Otwórz ponownie menu koła zębatego, wybierz **Wybierz urządzenie** i poczekaj na **Urządzenie wybrane**.
3. Wróć do terminala tego urządzenia i ponownie wprowadź `pwd`.

Jeśli polecenie zgłasza ograniczone uprawnienia ADB, zobacz [opis uprawnień debugowania urządzenia](device-debugging-restrictions.md#adb-permissions). Jeśli komunikat mówi, że plik nie istnieje, najpierw sprawdź, czy jest on na obecnie połączonym urządzeniu, a potem sprawdź ścieżkę.

<a id="faq-command-errors"></a>

### Co zrobić, gdy polecenie kończy się błędem lub zwraca nieprawidłowy wynik?

1. Najpierw sprawdź w **Urządzeniach**, które urządzenie jest wybrane. Własny telefon i inne urządzenie mogą mieć inne ścieżki plików, wersje Androida i uprawnienia.
2. Jeśli polecenie nie może znaleźć pliku, sprawdź, czy znajduje się on na urządzeniu, z którym się łączysz, oraz zweryfikuj jego nazwę i pełną ścieżkę.
3. Jeśli zobaczysz błąd uprawnień, sprawdź, czy polecenie musi czytać prywatne pliki innej aplikacji lub zmieniać chronione ustawienie.

Użyj pełnej ścieżki do pliku na tym urządzeniu, np. `"/sdcard/Download/My File.txt"`. Zastąp ją rzeczywistą ścieżką. Jeśli ścieżka zawiera spacje, umieść całą ścieżkę w cudzysłowie.

Niektóre polecenia działają tylko w określonych wersjach Androida lub na określonych modelach urządzeń. Zanim wykonasz polecenie usuwające pliki lub zmieniające ustawienia systemowe, upewnij się, że wiesz, do czego służy.

<a id="faq-permission-denied"></a>

### Co zrobić, gdy wykonanie polecenia kończy się błędem `Permission denied`?

`Permission denied` oznacza, że system Android na połączonym urządzeniu zablokował polecenie. Najpierw sprawdź, co ono robi, a następnie wybierz poniżej odpowiedni przypadek.

#### Czytanie prywatnych plików innej aplikacji

1. Android chroni te pliki. Otwórz oryginalną aplikację na urządzeniu, na którym je przechowujesz, i poszukaj opcji **Eksportuj** lub **Udostępnij**.
2. Jeśli ta opcja jest dostępna, zapisz pliki w zwykłym folderze, takim jak **Pobrane**, a następnie wróć do adb toolbox.

**Uruchamianie skryptu:** Android nie pozwala uruchamiać plików bezpośrednio z pamięci współdzielonej `/sdcard`. Zobacz [jak uruchomić skrypt z katalogu tymczasowego ADB](#faq-sdcard-execute-permission).

**Zmiana ustawień systemu.** Niektóre akcje są dostępne tylko dla samego Androida lub aplikacji z określonymi uprawnieniami.

Jeśli błąd dotyczy dodatkowych ustawień ADB w telefonie, sprawdź [dodatkowe ustawienia debugowania dla swojego modelu](device-debugging-restrictions.md#adb-permissions). Nawet po ich zmianie dostęp do prywatnych plików innych aplikacji i chronionych funkcji systemu nadal jest ograniczony.

<a id="faq-stdin-error"></a>

### Co zrobić, gdy `sh: <stdin>` zgłasza brak dostępu lub brak pliku?

1. Sprawdź pisownię polecenia i nazwy pliku.
2. Upewnij się, że plik znajduje się na urządzeniu, z którym się łączysz.
3. Jeśli sama nazwa pliku nie wystarcza, podaj pełną ścieżkę, np. `/sdcard/Download/nazwa_pliku`. Zastąp przykład rzeczywistą lokalizacją pliku.
4. Jeśli plik istnieje, ale nadal nie możesz uzyskać do niego dostępu, sprawdź, czy polecenie może go odczytać.

`<stdin>` to standardowe wejście powłoki — tutaj jest nim tekst wpisany w terminalu. Przeczytaj dalszą część błędu, aby ustalić, czy brakuje pliku, czy uprawnień do jego odczytu.

<a id="faq-sdcard-execute-permission"></a>

### Dlaczego nie mogę nadać skryptowi w `/sdcard` uprawnień do wykonywania?

`/sdcard` to pamięć współdzielona telefonu. Android blokuje bezpośrednie wykonywanie skryptów i programów z tej lokalizacji. `chmod +x` nie może zmienić tego ograniczenia.

#### Uruchom zaufany skrypt powłoki

1. W adb toolbox otwórz terminal urządzenia, na którym znajduje się skrypt. W tym przykładzie użyto `example.sh` w folderze **Pobrane** na tym urządzeniu.
2. Wpisz `cp -i "/sdcard/Download/example.sh" "/data/local/tmp/example.sh"`, aby skopiować skrypt do katalogu tymczasowego ADB. Użyj rzeczywistej ścieżki do skryptu. Jeśli plik o tej samej nazwie już tam istnieje, przed ponowną próbą użyj innej nazwy docelowej.
3. Po skopiowaniu wpisz `sh "/data/local/tmp/example.sh"`. Jeśli zmieniłeś nazwę docelową, użyj tej nazwy również tutaj.

Jeśli przy kopiowaniu pojawi się błąd uprawnień, sprawdź, czy możesz odczytać skrypt i czy urządzenie pozwala ADB zapisywać w katalogu tymczasowym. Jeśli błąd pojawia się dopiero po uruchomieniu skryptu, sprawdź, które polecenie zablokował system.

<a id="faq-slow-commands"></a>

### Co zrobić, gdy polecenia wykonują się zbyt wolno?

1. Otwórz **Terminal** i w oknie, w którym nie działa inne polecenie, wpisz `pwd`, aby sprawdzić ścieżkę bieżącego folderu.
2. Jeśli `pwd` też działa wolno, rozłącz urządzenie i połącz je ponownie. Przy łączeniu innego telefonu lub telewizora sprawdź również stabilność Wi-Fi na obu urządzeniach.
3. Jeśli wolno działa tylko jedno polecenie, sprawdź, czy skanuje wiele plików lub wyświetla dużo danych.

Polecenia wyświetlające na bieżąco dzienniki działają bez przerwy i zwykle trzeba je zatrzymać ręcznie.

<a id="faq-group-data-recovery"></a>

## Odzyskiwanie danych

<a id="faq-deleted-files"></a>

### Czy mogę odzyskać usunięte pliki?

adb toolbox nie może odzyskać usuniętych plików. Funkcja **Pobierz z urządzenia** pozwala kopiować tylko pliki, które nadal można odczytać na urządzeniu.

Zacznij od sprawdzenia kosza i wszelkich kopii zapasowych. Jeśli nie wiesz, gdzie znaleźć kopie zapasowe, zapytaj producenta telefonu.

#### Zdjęcia i filmy

1. Otwórz **Ostatnio usunięte** lub **Kosz** w aplikacji galerii. W Zdjęciach Google przejdź do **Kolekcje → Kosz**.
2. Wybierz zdjęcia lub filmy, które chcesz odzyskać, i dotknij **Przywróć**. [Przywracanie zdjęć w Zdjęciach Google](https://support.google.com/photos/answer/9343482)

#### Dokumenty i pobrane pliki

1. Otwórz aplikację, w której usunięto plik, i poszukaj w niej kosza. W Files by Google otwórz menu w lewym górnym rogu i wybierz **Kosz**.
2. Wybierz plik i dotknij **Przywróć**. Pliki usunięte z terminala zwykle nie trafiają do kosza aplikacji. [Przywróć pliki w Files by Google](https://support.google.com/files/answer/10607740)

Jeśli pliku nie ma w koszu, poszukaj kopii w chmurze, na komputerze lub na karcie pamięci.

Przywrócenie ustawień fabrycznych usuwa dane aktualnie znajdujące się w telefonie i nie przywraca usuniętych plików.

<a id="faq-sms-and-chat-recovery"></a>

### Czy mogę odzyskać SMS-y lub wiadomości na czacie?

adb toolbox nie może odzyskać usuniętych SMS-ów ani wiadomości na czacie. Sprawdź, czy istnieją kopie zapasowe utworzone przez system Android lub aplikację, w której zapisano wiadomości.

#### Wiadomości tekstowe

1. Zapytaj producenta telefonu, gdzie znaleźć kopie zapasowe wiadomości tekstowych dla Twojego modelu i jak je przywrócić.
2. Jeśli korzystałeś z kopii zapasowej Google, wyszukaj w Ustawieniach Androida opcję **Kopia zapasowa** i sprawdź, czy obejmuje ona SMS-y i MMS-y.
3. Przed rozpoczęciem sprawdź, co zawiera kopia zapasowa i jak ją przywrócić. [Utwórz kopię zapasową i przywróć dane Androida](https://support.google.com/android/answer/2819582)

Jeśli odzyskanie SMS-ów wymaga resetu telefonu, pamiętaj, że reset usuwa dane lokalne. Nie resetuj telefonu tylko po to, by spróbować odzyskać wiadomości.

#### Wiadomości na czacie

1. W oryginalnej aplikacji do przesyłania wiadomości poszukaj opcji **Kopia zapasowa**, **Transfer** lub oficjalnych instrukcji odzyskiwania.
2. Sprawdź, które konto zostało użyte do wykonania kopii zapasowej i kiedy została wykonana.
3. Dowiedz się, czy przywrócenie zastąpi bieżące wiadomości. Najpierw zapisz wszystkie najnowsze wiadomości, których potrzebujesz.

<a id="faq-group-features-and-learning"></a>

## Korzystanie z funkcji i nauka

<a id="faq-capabilities"></a>

### Co mogę zrobić z adb toolbox?

Podłącz i wybierz telefon, tablet lub telewizor, aby uruchamiać polecenia, przeglądać dzienniki, zarządzać aplikacjami i przesyłać pliki. Możesz także robić zrzuty ekranu, sterować telewizorem, wprowadzać tekst lub sprawdzać stan procesora, pamięci i baterii.

Dostępne narzędzia zależą od modelu urządzenia, wersji Androida i uprawnień, jakie przyznaje Android.

<a id="faq-photos-and-videos"></a>

### Czy mogę przeglądać zdjęcia i filmy zapisane na innym urządzeniu?

Możesz odtwarzać filmy bezpośrednio w przeglądarce, bez konieczności ich wcześniejszego pobierania.

1. Na ekranie **Urządzenia** podłącz się do urządzenia, na którym znajdują się zdjęcia lub filmy i wybierz **Wybierz urządzenie**.
2. Otwórz **Pliki urządzenia** i przejdź do folderu ze zdjęciami lub filmami. Na liście wyświetlane są miniatury zdjęć i filmów.
3. Dotknij nazwy pliku, aby otworzyć podgląd. Jeśli to film, naciśnij przycisk odtwarzania w przeglądarce.

Jeśli film nie zostanie odtworzony, sprawdź, czy Twoja przeglądarka obsługuje jego format. Aby zapisać zdjęcie lub film w telefonie, użyj **Pobierz z urządzenia**.

#### Zapisz zdjęcie lub film na swoim telefonie

1. Otwórz **Ustawienia → Pliki lokalne → Domyślny folder pobierania**. Przejdź do folderu, w którym chcesz zapisywać pliki, i dotknij **Ustaw jako domyślny folder pobierania**.
2. Wróć do widoku **Pliki urządzenia**, znajdź plik, dotknij trzech kropek po jego prawej stronie i wybierz **Pobierz z urządzenia**.
3. Gdy aplikacja potwierdzi, że plik został zapisany, otwórz wybrany folder w menedżerze plików w telefonie.

<a id="faq-scheduled-screenshots"></a>

### Czy mogę robić zrzuty ekranu z timerem lub w regularnych odstępach czasu?

Tak. Najpierw wybierz urządzenie i otwórz **Zrzut ekranu**. Aby zrobić jeden zrzut po określonym czasie, wybierz **Opóźniony zrzut ekranu**. Aby robić zrzuty w odstępach czasu, wybierz **Zrzut ekranu w pętli**. Obrazy trafią do ustawionego folderu zrzutów ekranu.

#### Opóźniony zrzut ekranu

1. W ustawieniach adb toolbox wybierz **Folder zrzutów ekranu**.
2. Wybierz urządzenie, z którego chcesz zrobić zrzut, otwórz **Zrzut ekranu** i wybierz z menu **Opóźniony zrzut ekranu**. Jeśli system poprosi o dostęp do plików, dotknij **Zezwól**.
3. Wpisz opóźnienie od 1 do 60 sekund i dotknij znacznika wyboru w prawym górnym rogu, aby rozpocząć odliczanie. Po jego zakończeniu znajdziesz zrzut w wybranym folderze.
4. Przy łączeniu własnego telefonu możesz przejść do aplikacji, z której chcesz zrobić zrzut. Nie zamykaj narzędzia do zrzutów ekranu.

#### Zrzut ekranu w pętli

1. W menu **Zrzut ekranu** dotknij **Zrzut ekranu w pętli**. Wprowadź odstęp od 1 do 60 sekund i dotknij znacznika wyboru w prawym górnym rogu. Każdy obraz jest zapisywany w folderze zrzutów ekranu.
2. Utrzymuj połączenie urządzenia. Kiedy skończysz, dotknij ikony zatrzymania w prawym dolnym rogu narzędzia do zrzutów ekranu.

Jeśli narzędzie najpierw poprosi o folder, wybierz go i ponownie dotknij **Opóźniony zrzut ekranu** lub **Zrzut ekranu w pętli**. Przed zrobieniem zrzutu urządzenie musi pozostać połączone. Podczas odliczania nie zmieniaj wybranego urządzenia. Odliczanie trwa także po przejściu na inną stronę. Aby je zakończyć, dotknij ikony zatrzymania lub zamknij narzędzie.

<a id="faq-shell-profiles"></a>

### Jak korzystać z historii poleceń i profili powłoki?

#### Wykonaj ponownie polecenie z historii

1. Na pasku narzędzi **Terminal** dotknij ikony zegara, aby wyświetlić historię poleceń.
2. Stuknij polecenie, aby umieścić je w polu wprowadzania. Polecenie nie zostanie wykonane, dopóki go nie wyślesz.
3. Sprawdź wybrane urządzenie oraz ścieżki i argumenty w poleceniu przed jego uruchomieniem.

#### Użyj zapisanego profilu

1. W adb toolbox otwórz **Ustawienia → Zmienne środowiskowe** i zapisz często używane zmienne, aliasy poleceń lub `PATH`. Zmienna `PATH` określa foldery, w których powłoka szuka poleceń.
2. Wróć do terminala, rozwiń pasek narzędzi i dotknij ikony profilu w kształcie terminala, aby otworzyć **Zastosuj zmienne środowiskowe**.
3. Wybierz profil lokalny lub zdalny, którego chcesz użyć. Gdy pojawi się potwierdzenie zastosowania zmiennych środowiskowych, wprowadź polecenie.

Po przełączeniu urządzeń sprawdź, czy ścieżki w poleceniu istnieją na nowo wybranym urządzeniu.

<a id="faq-apk-backup-and-installation"></a>

### Jak zapisać lub zainstalować plik APK?

Aby zapisać pakiet instalacyjny już zainstalowanej aplikacji, otwórz jej szczegóły i dotknij **Pobierz tę aplikację**. Jeśli uzyskany plik APK można zainstalować samodzielnie, otwórz go w systemowym menedżerze plików.

Dotknięcie pliku APK w adb toolbox powoduje wyświetlenie komunikatu i otwarcie menu działań na plikach. [Zasady Google Play dotyczące uprawnień do instalacji aplikacji](https://support.google.com/googleplay/android-developer/answer/12085295)

#### Zapisz pakiet instalacyjny

1. Na ekranie **Urządzenia** wybierz urządzenie, na którym znajduje się aplikacja. Otwórz **Aplikacje**, a następnie otwórz szczegóły tej aplikacji.
2. Dotknij **Pobierz tę aplikację**. Jeśli telefon poprosi o dostęp do plików, najpierw go przyznaj. Jeśli nie wybrano jeszcze folderu zapisu, wybierz go zgodnie z komunikatem.
3. Gdy zobaczysz potwierdzenie zapisania pliku, otwórz podaną w nim ścieżkę w menedżerze plików telefonu.

Pakiet instalacyjny zawiera tylko pliki potrzebne do zainstalowania aplikacji. Nie zawiera historii rozmów, kont ani ustawień. Te dane zapisz osobno za pomocą kopii zapasowej w oryginalnej aplikacji lub Androidzie. [Kopia zapasowa i przywracanie danych Androida](https://support.google.com/android/answer/2819582)

Niektóre aplikacje składają się z kilku plików APK. Zapisanie tylko jednego nie gwarantuje ponownej instalacji. W takim przypadku zainstaluj aplikację z dotychczasowego sklepu lub poproś wydawcę o pełny pakiet instalacyjny dla swojego urządzenia. [Informacje o pakietach aplikacji na Androida](https://developer.android.com/guide/app-bundle/)

#### Zainstaluj samodzielny plik APK

1. Sprawdź, czy ufasz źródłu. Na urządzeniu, na którym chcesz zainstalować aplikację, otwórz plik APK w menedżerze plików Androida.
2. Postępuj zgodnie z instrukcjami instalatora Androida. Jeśli aplikacja znajduje się w Google Play, możesz ją również zainstalować stamtąd.

<a id="faq-battery-simulation"></a>

### Co mogę zrobić dzięki symulacji baterii?

Symulacja baterii tymczasowo zmienia poziom naładowania lub stan ładowania pokazywany przez system. Możesz na przykład obniżyć wskazany poziom i sprawdzić, czy pojawi się ostrzeżenie o słabej baterii. Symulacja nie zmienia rzeczywistego poziomu naładowania ani nie uruchamia i nie zatrzymuje ładowania.

1. Wybierz urządzenie, otwórz **Bateria** i dotknij **Rozpocznij symulację baterii**.
2. Ustaw symulowany poziom naładowania baterii lub stan ładowania, a następnie sprawdź reakcję Androida.
3. Kiedy skończysz, dotknij **Przywróć rzeczywisty stan baterii**. Strona Bateria ponownie pokaże aktualny poziom i stan ładowania.

<a id="faq-learn-adb"></a>

### Gdzie mogę nauczyć się obsługi ADB?

Zacznij od [oficjalnego przewodnika ADB Androida](https://developer.android.com/tools/adb).

Obejmuje połączenia Wi-Fi, wyświetlanie i wybieranie urządzeń oraz uruchamianie poleceń powłoki.

<a id="faq-group-privacy-and-recovery"></a>

<a id="faq-group-privacy-and-security"></a>

## Prywatność i bezpieczeństwo

<a id="faq-suspicious-device"></a>

### Co zrobić, jeśli podejrzewam włamanie do telefonu, złośliwe oprogramowanie lub monitorowanie?

1. Skontaktuj się z producentem telefonu. Podaj model i to, co zauważyłeś, aby mogli pomóc Ci sprawdzić urządzenie.
2. Jeśli Twój telefon ma Google Play, dotknij swojego zdjęcia profilowego w sklepie, przejdź do **Play Protect → Ustawienia** i włącz skanowanie aplikacji. [Pomoc dotycząca bezpieczeństwa Androida](https://support.google.com/accounts/answer/9924802?co=GENIE.Platform%3DAndroid)
3. Sprawdź dostępność aktualizacji zabezpieczeń w Ustawieniach Androida.
4. Jeśli zauważysz nieznane logowanie, użyj innego zaufanego urządzenia, aby sprawdzić aktywność związaną z bezpieczeństwem i urządzenia, na których jesteś zalogowany na danym koncie. W przypadku konta Google sprawdź jego ustawienia zabezpieczeń.

Jeśli nie możesz się zalogować, skorzystaj z oficjalnych kroków odzyskiwania podanych przez dostawcę konta. [Zabezpiecz konto Google](https://support.google.com/accounts/answer/6294825)

Jeśli rzeczywiście potrzebujesz przywrócić ustawienia fabryczne, najpierw zapisz ważne dane. Zanim zaczniesz, sprawdź, czy możesz otworzyć kopię zapasową i zalogować się na dotychczasowe konto.

Przywrócenie ustawień fabrycznych usuwa dane lokalne. [Przed przywróceniem ustawień fabrycznych](https://support.google.com/android/answer/6088915)

<a id="faq-forgotten-lock-screen-password"></a>

### Czy adb toolbox może odblokować mój telefon, jeśli zapomniałem kodu PIN, wzoru lub hasła?

adb toolbox nie potrafi odzyskać ani ominąć kodu PIN, wzoru czy hasła blokady ekranu. Weryfikuje je Android. Funkcja **Odblokuj ekran** w aplikacji również wymaga tej weryfikacji.

Zapytaj producenta telefonu o oficjalne kroki dotyczące Twojego modelu. [Pomoc dotycząca blokady ekranu Androida](https://support.google.com/android/answer/7663172)

Jeśli producent zaleca reset, najpierw przeprowadź poniższe kontrole. Reset usuwa dane lokalne, a telefon może poprosić o weryfikację konta, które już się na nim znajduje.

#### Zanim zresetujesz

1. Sprawdź, czy masz wcześniejszą kopię zapasową. Do przywrócenia niektórych kopii potrzebny jest dotychczasowy kod lub hasło blokady ekranu.
2. Na innym urządzeniu sprawdź, czy możesz zalogować się na konto używane dotychczas w telefonie.
3. Jeśli niedawno zmieniłeś hasło do konta Google, Google zaleca odczekanie 24 godzin przed zresetowaniem telefonu.
4. Po sprawdzeniu kopii zapasowej i konta zdecyduj, czy postępować zgodnie z instrukcjami producenta dotyczącymi resetowania. [Przed przywróceniem ustawień fabrycznych](https://support.google.com/android/answer/6088915)

<a id="faq-privacy-and-security"></a>

### Jakie dane zbiera adb toolbox?

Aplikacja zapisuje informacje o korzystaniu z niej, na przykład o otwieranych ekranach. Zbiera też raporty o awariach i braku odpowiedzi, które pomagają nam diagnozować problemy.

Powiązane usługi mogą też przetwarzać adres IP, model urządzenia, wersję systemu i aplikacji lub określać przybliżoną lokalizację na podstawie adresu IP.

Jeśli prześlesz opinię, raport będzie zawierał wprowadzone dane i załączone pliki.

W [polityce prywatności](https://nextaix.com/droidkit/privacy) znajdziesz informacje o tym, jakie dane przetwarzają usługi reklamowe i inne usługi zewnętrzne, do czego je wykorzystują i jak się z nami skontaktować.

<a id="faq-tracking-components"></a>

### Dlaczego skaner oznaczył komponenty śledzące?

Skanery czasami klasyfikują komponenty reklamowe, analityczne i diagnostyczne jako moduły śledzące.

**Składniki reklamowe** wczytują i wyświetlają reklamy.

**Statystyki użytkowania** pokazują, jak użytkownicy korzystają z ekranów i funkcji aplikacji.

**Diagnostyka** pomaga ustalić przyczyny awarii, zawieszania się i braku odpowiedzi aplikacji.

Więcej informacji o danych przetwarzanych przez te usługi znajdziesz w [polityce prywatności adb toolbox](https://nextaix.com/droidkit/privacy) i [dokumentacji Firebase dotyczącej awarii i ANR](https://firebase.google.com/docs/crashlytics/troubleshooting).

<a id="faq-malware-check"></a>

### Czy adb toolbox jest złośliwym oprogramowaniem?

adb toolbox to narzędzie do debugowania i zarządzania urządzeniami z Androidem, na których zezwolono na połączenie. Jeśli masz wątpliwości co do wersji na swoim telefonie, najpierw sprawdź źródło jej instalacji.

1. Otwórz **Ustawienia → Aplikacje**, znajdź adb toolbox i otwórz **Informacje o aplikacji**. Poszukaj źródła instalacji lub **Szczegóły aplikacji**.
2. Porównaj nazwę dewelopera i informacje o aplikacji z [oficjalną stroną adb toolbox w sklepie](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).

<a id="faq-phone-monitoring"></a>

### Czy adb toolbox może monitorować telefon innej osoby?

Aplikacja nie ma ukrytej funkcji monitorowania. Przed połączeniem uzyskaj pozwolenie właściciela, a następnie włącz debugowanie i zezwól na połączenie na tym telefonie.

<a id="faq-unauthorized-access"></a>

### Czy adb toolbox może włamać się do cudzego urządzenia?

adb toolbox nie może ominąć hasła blokady ekranu ani weryfikacji konta innej osoby. Przed połączeniem z telefonem trzeba zezwolić na debugowanie na tym telefonie. Jeśli nie pamiętasz hasła do własnego telefonu, zapytaj producenta o sposób postępowania.

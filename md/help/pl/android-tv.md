<a id="tutorial-android-tv"></a>

# Podłącz Android TV

Włącz debugowanie na Android TV lub przystawce telewizyjnej obsługującej debugowanie ADB przez sieć. Na telefonie wpisz kod parowania telewizora albo jego adres i port. Po połączeniu możesz sterować telewizorem z telefonu.

[README](../../../README.md) · [Centrum pomocy](README.md) · [Często zadawane pytania](FAQ.md) · [Poradniki](tutorials.md) · [Languages](../README.md)

## Spis treści poradnika

- [Zanim zaczniesz](#preparation-title)
- [Włącz debugowanie w telewizorze](#section-1)
- [Sparuj telewizor, który wyświetla kod](#section-2)
- [Gdy telewizor podaje tylko adres IP i port](#section-3)
- [Potwierdź połączenie](#connection-check)

Ten poradnik dotyczy Android TV i przystawek telewizyjnych obsługujących debugowanie ADB przez sieć. Jeśli telewizor udostępnia kod, najpierw sparuj go z telefonu. Jeśli producent umożliwia bezpośrednie połączenie, wpisz adres i port telewizora w adb toolbox. Po połączeniu i wybraniu telewizora otwórz **Pilot TV** i spróbuj przesunąć zaznaczenie na ekranie telewizora.

<a id="preparation-title"></a>

## Zanim zaczniesz

- Połącz telefon i telewizor z tą samą siecią Wi-Fi. Przygotuj pilota.
- Standardowa sześciocyfrowa metoda parowania w systemie Android TV wymaga systemu Android 13 lub nowszego. Jeśli Twój telewizor oferuje **Sparuj urządzenie za pomocą kodu parowania**, wykonaj [kroki parowania telewizora](#section-2). Zobacz [Przewodnik debugowania bezprzewodowego systemu Android](https://developer.android.com/tools/adb#wireless).
- Jeśli debugowanie sieci jest już włączone, a do połączenia Twój telewizor potrzebuje jedynie adresu IP i portu, postępuj zgodnie z instrukcją [Połącz za pomocą adresu i portu](#section-3).
- Jeśli telewizor ma tylko przełącznik **Debugowanie USB**, sprawdź w dokumentacji producenta, czy ten model obsługuje połączenie przez sieć.
- Po połączeniu możesz [sprawdzić w terminalu, czy telewizor jest połączony](#connection-check).
- Jeśli po ponownym uruchomieniu telewizora TCL jego adres i port są oznaczone jako niedostępne, zobacz [jak ponownie połączyć telewizor TCL](#tcl-google-tv-debug-port-unavailable).
- Fire TV pokazuje port 5555, ale się nie łączy? Najpierw [sprawdź, czy działa na nim Fire OS, czy Vega OS](#fire-tv-vega-os).

Ustawienia mogą wyglądać inaczej w zależności od wersji Androida. Użyj adresu IP, portów i kodu parowania wyświetlonych na urządzeniu, z którym się łączysz.

<a id="section-1"></a>

## Włącz debugowanie w telewizorze

1. Otwórz ustawienia telewizora pilotem. Wejdź w Device Preferences (Preferencje urządzenia), a następnie About (Informacje).

   ![Otwórz About (Informacje), aby przejść do informacji o wersji.](../assets/tutorials/t101.webp)

   Otwórz About (Informacje), aby przejść do informacji o wersji.

2. Podświetl **Kompilacja systemu operacyjnego Android TV** i naciskaj przycisk potwierdzenia na pilocie, aż zostaną włączone opcje programisty.

   ![Podświetl Android TV OS build (Numer kompilacji) i kilkakrotnie naciśnij przycisk potwierdzenia na pilocie.](../assets/tutorials/t102.webp)

   Podświetl Android TV OS build (Numer kompilacji) i kilkakrotnie naciśnij przycisk potwierdzenia na pilocie.

3. Wróć do **Preferencji urządzenia** i otwórz **Opcje programistyczne**.

   ![Otwórz Developer options (Opcje programistyczne).](../assets/tutorials/t103.webp)

   Otwórz Developer options (Opcje programistyczne).

4. Włącz **Debugowanie USB** lub opcję **Debugowanie ADB** w telewizorze.

   ![Znajdź debugowanie USB lub debugowanie ADB w opcjach programisty.](../assets/tutorials/t104.webp)

   Znajdź debugowanie USB lub debugowanie ADB w opcjach programisty.

5. Jeśli telewizor ma **Debugowanie bezprzewodowe**, otwórz tę opcję i ją włącz.

   ![Wybierz Enabled (Włączone), aby włączyć debugowanie bezprzewodowe.](../assets/tutorials/t105.webp)

   Wybierz Enabled (Włączone), aby włączyć debugowanie bezprzewodowe.


<a id="sony-bravia-developer-options"></a>

### Opcje programistyczne nie pojawiają się po siedmiokrotnym naciśnięciu numeru kompilacji na telewizorze Sony BRAVIA

Poniższe kroki dotyczą monitorów komercyjnych Sony BRAVIA BZ40P, BZ35P i BZ30P.

1. Naciśnij **Opcje** na pilocie. Przejdź do **Ustawienia → Informacje** i zaznacz **Kompilacja systemu operacyjnego Android TV**.
2. Naciśnij przycisk potwierdzenia 10 razy, następnie przejdź do **Ustawienia → System → Opcje programistyczne** i włącz Debugowanie bezprzewodowe.

- [Instrukcja obsługi komercyjnego wyświetlacza Sony BRAVIA](https://helpguide.sony.net/tv/nusltn3/v1/en-003/contents/TP1002274403.html)

### Komputer nie może znaleźć urządzenia SHIELD TV nawet przy włączonym debugowaniu USB

Jeśli Twój SHIELD TV ma dwa porty USB-A i nie ma portu debugowania Micro-USB, wykonaj poniższe kroki, aby podłączyć go do komputera.

1. Upewnij się, że **Opcje programistyczne → Debugowanie USB** jest włączone. Następnie postępuj zgodnie z instrukcjami NVIDIA i podłącz komputer do portu USB znajdującego się najdalej od HDMI.
2. Po zakończeniu debugowania przełącz port z powrotem na domyślny tryb USB przed ponownym podłączeniem dysku flash, klawiatury lub innego akcesorium.

- [Przewodnik po portach NVIDIA SHIELD TV MTP i ADB](https://nvidia.custhelp.com/app/answers/detail/a_id/4367/)

<a id="tcl-wireless-debugging-missing-pairing-code"></a>

### TCL pokazuje adres IP i port, ale nie ma opcji kodu parowania

Może się to zdarzyć w przypadku TCL 85Q9M Pro i 75Q9L Pro z wersją V8-0015T11-LF1V487.

1. W telewizorze otwórz **Ustawienia → Informacje** i sprawdź model i wersję oprogramowania.
2. Jeśli włączenie ADB pokazuje tylko adres IP i port i nie ma opcji **Sparuj urządzenie za pomocą kodu parowania**, podaj TCL swój model i wersję oprogramowania sprzętowego oraz zapytaj, jak autoryzować połączenie.


<a id="insignia-f30-developer-options-sign-in"></a>

### Opcje programistyczne nie pojawiają się po siedmiokrotnym naciśnięciu nazwy telewizora w Insignii F30

Jeśli Insignia F30 działa pod kontrolą Fire OS i nie zalogowano się jeszcze na konto Amazon, najpierw się zaloguj, a potem poszukaj opcji programistycznych.

1. Zaloguj się do swojego konta Amazon w telewizorze.
2. Przejdź do **Ustawienia → Mój Fire TV → Informacje**. Podświetl nazwę telewizora i naciśnij siedmiokrotnie przycisk potwierdzenia na pilocie. Wróć o jeden ekran i poszukaj **Opcji programistycznych**.

- [Wskazówki konfiguracji Home Assistant dla Insignia F30](https://www.home-assistant.io/integrations/androidtv/#device-preparation)
- [Przewodnik konfiguracji ADB Amazon Fire TV](https://developer.amazon.com/docs/fire-tv/connecting-adb-to-device)

<a id="fire-tv-vega-os"></a>

### Fire TV ma opcje programistyczne, ale ADB nie łączy się

Dotyczy to modeli Fire TV z systemem Vega OS, takich jak Fire TV Stick 4K Select (2025).

1. Sprawdź system w **Ustawienia → Mój Fire TV → Informacje** lub wyszukaj model w tabeli urządzeń Amazon.
2. Jeśli urządzenie ma Vega OS, wykonaj instrukcje debugowania VDA firmy Amazon. Nawet jeśli widzisz port 5555, nie możesz połączyć go według opisanych tutaj kroków ADB.

- [Modele i systemy operacyjne Amazon Fire TV](https://developer.amazon.com/docs/device-specs/identify-fire-tv-devices)
- [Przewodnik debugowania Vega OS firmy Amazon](https://developer.amazon.com/docs/vega/0.22/vda-over-tcpip)

<a id="fire-tv-smart-tv-usb-adb"></a>

### Komputer nie może znaleźć telewizora Smart TV Fire TV przez USB

W przypadku telewizorów z wbudowanym Fire OS instrukcja Amazon przewiduje połączenie ADB przez Wi-Fi.

1. W telewizorze włącz **Debugowanie ADB** w **Opcjach programistycznych**.
2. Połącz telewizor i urządzenie z adb toolbox z tą samą zaufaną siecią Wi-Fi, a następnie wykonaj [kroki wpisywania adresu i portu](#section-3).

- [Przewodnik debugowania Smart TV Amazon Fire TV](https://developer.amazon.com/docs/fire-tv/fire-tv-edition-faq)

<a id="fire-tv-usb-debugging-accessories"></a>

### Dysk flash lub klawiatura przestają działać po włączeniu debugowania USB

Fire TV z systemem Fire OS i włączonym osobnym przełącznikiem **Debugowanie USB**.

1. Po zakończeniu debugowania wyłącz **Debugowanie USB** w **Opcjach programistycznych** Fire TV.
2. Podłącz ponownie dysk flash lub klawiaturę i sprawdź, czy działa.

- [Przewodnik debugowania USB Fire TV firmy Amazon](https://developer.amazon.com/docs/fire-tv/connecting-adb-to-device)

<a id="section-2"></a>

## Sparuj telewizor, który wyświetla kod

1. Na głównym ekranie **Debugowanie bezprzewodowe** w telewizorze zanotuj adres IP i port połączenia.

   ![Wpisz adres IP z głównego ekranu debugowania bezprzewodowego w polu adresu, a port w polu Port połączenia.](../assets/tutorials/t106.webp)

   Wpisz adres IP z głównego ekranu debugowania bezprzewodowego w polu adresu, a port w polu Port połączenia.

2. W telewizorze otwórz okno dialogowe parowania. Zanotuj port i kod parowania i pozostaw otwarte okno dialogowe.

3. Na swoim telefonie otwórz adb toolbox. Na ekranie **Urządzenia** dotknij **Dodaj nowe urządzenie → Połączenie zdalne → Metoda uniwersalna → Kontynuuj**.

4. Włącz **Kod parowania** i wyłącz **Włącz TCP/IP 5555 (zalecane)**.

5. Na telefonie wpisz adres IP i **Port połączenia** z głównego ekranu **Debugowanie bezprzewodowe** w telewizorze. Następnie wpisz **Port parowania** i sześciocyfrowy **Kod parowania** odczytane z okna parowania w telewizorze.

   ![Wpisz port z okna parowania na telewizorze w polu Port parowania, a sześciocyfrowy kod w polu Kod parowania.](../assets/tutorials/t107.webp)

   Wpisz port z okna parowania na telewizorze w polu Port parowania, a sześciocyfrowy kod w polu Kod parowania.

6. Naciśnij **Sparuj** na swoim telefonie i poczekaj na **Urządzenie sparowane. Możesz teraz się połączyć.**

7. Dotknij **Połącz**. Jeśli telewizor jest sparowany, ale się nie łączy, ponownie sprawdź adres IP i port połączenia na jego głównym ekranie **Debugowanie bezprzewodowe**. Jeśli telewizor zmienił sieć Wi-Fi, połącz telefon z tą samą siecią.


### Parowanie bezprzewodowe zatrzymuje się, gdy Chromecast jest podłączony przez Ethernet

Jeśli Twój Chromecast z Google TV ma system Android 14 i parowanie zatrzymuje się, gdy jest podłączony do sieci Ethernet, wypróbuj zamiast tego Wi-Fi.

1. Odłącz kabel Ethernet, a następnie połącz Chromecast i telefon z tą samą zaufaną siecią Wi-Fi.
2. Włącz ponownie **Debugowanie bezprzewodowe** i uzyskaj nowy kod parowania.


<a id="section-3"></a>

## Gdy telewizor podaje tylko adres IP i port

1. Sprawdź, czy na telewizorze włączono debugowanie przez sieć. Jeśli nie możesz znaleźć przełącznika, najpierw zapytaj producenta, czy ten model obsługuje taką funkcję.

2. Sprawdź adres IP i port w ustawieniach telewizora lub instrukcji producenta. Często jest to port 5555, ale wpisz port faktycznie używany przez telewizor.

3. W telefonie wybierz **Dodaj nowe urządzenie → Połączenie zdalne → Metoda uniwersalna** i dotknij **Kontynuuj**.

4. Wyłącz **Kod parowania**.

5. Wprowadź adres IP telewizora i port połączenia.

   ![Wpisz rzeczywisty adres IP i port telewizora.](../assets/tutorials/t20.webp)

   Wpisz rzeczywisty adres IP i port telewizora.

6. Kliknij **Połącz**.

7. Gdy telewizor wyświetli prośbę o autoryzację debugowania, potwierdź ją pilotem.


<a id="philips-tpm191e-network-adb"></a>

### Telewizor Philips nie ma opcji kodu parowania, a pierwsze połączenie zgłasza brak autoryzacji

Przy pierwszym połączeniu przez sieć przewodową te modele Philips mogą zgłaszać brak autoryzacji: 55OLED705/12, 43PUS7304/12 i 55PUS7334/12 z systemem Android TV 12 (STT2.230526.001, 4215).

1. W telewizorze włącz **Debugowanie USB** w **Opcjach programistycznych**, a następnie odczytaj adres IP z ustawień sieciowych.
2. Podłącz telefon do sieci domowej telewizora, a następnie połącz się z adresem IP telewizora i portem 5555. Gdy telewizor wyświetli pytanie **Zezwolić na debugowanie USB?**, potwierdź za pomocą pilota i spróbuj połączyć się ponownie.


<a id="tcl-home-assistant-adb-conflict"></a>

### Home Assistant może sterować telewizorem TCL, ale adb toolbox nie może się połączyć

Jeśli integracja **Android Debug Bridge** Home Assistant steruje Twoim TCL 55C61B (Google TV 12, oprogramowanie sprzętowe V8-0008T01-LF1V548.002110), wstrzymaj działanie i spróbuj ponownie.

1. Wstrzymaj integrację telewizora z **Android Debug Bridge** w Home Assistant.
2. Wróć do adb toolbox i ponownie połącz się z telewizorem.

- [Rozwiązywanie problemów z ADB w Home Assistant](https://www.home-assistant.io/integrations/androidtv/#adb-troubleshooting)

<a id="xiaomi-tv-box-usb-ethernet-debugging"></a>

### Karta sieciowa USB przystawki telewizyjnej rozłącza się po włączeniu debugowania USB

Jeśli Xiaomi TV Box S 3. generacji (MiTV-AFMU0, Google TV 14) korzysta z karty sieciowej USB i traci połączenie zaraz po włączeniu opcji **Debugowanie USB**, możesz najpierw przełączyć go na Wi-Fi.

1. Aby kontynuować debugowanie, połącz przystawkę z zaufaną siecią Wi-Fi. Następnie połącz się z nią, używając aktualnego adresu IP z jej ustawień sieciowych.
2. Po zakończeniu debugowania wyłącz **Debugowanie USB** i sprawdź, czy karta sieciowa USB znów ma połączenie.


<a id="xiaomi-mitv-astp0-adb-after-reboot"></a>

### Telewizor Xiaomi lub REDMI nie łączy się ponownie po ponownym uruchomieniu

Na Xiaomi lub REDMI MiTV-ASTP0 (mulan, Android 9) sprawdź, czy po ponownym uruchomieniu **debugowanie ADB** zostało wyłączone.

1. Wróć do opcji programisty telewizora i włącz ponownie **Debugowanie ADB**.
2. Sprawdź aktualny adres IP telewizora w ustawieniach sieciowych, a następnie podłącz ponownie w adb toolbox.


<a id="insignia-f30-screen-off-disconnect"></a>

### Insignia F30 rozłącza się po wyłączeniu ekranu

Dotyczy to telewizorów Insignia F30 z systemem Fire OS, które obsługują **polecenia głosowe, gdy ekran telewizora jest wyłączony**.

1. Wybudź telewizor za pomocą pilota i podłącz go ponownie w adb toolbox.
2. Aby utrzymać połączenie po wyłączeniu ekranu, przejdź do **Ustawienia → Wyświetlacz i dźwięki → Sterowanie zasilaniem** i włącz **Polecenia głosowe, gdy ekran telewizora jest wyłączony**.
3. Wyłącz ekran i spróbuj ponownie. To ustawienie powoduje większe zużycie energii w trybie gotowości.

- [Wskazówki Home Assistant dotyczące rozłączania Insignia F30](https://www.home-assistant.io/integrations/androidtv/#device-unavailable)
- [Przewodnik po trybie niskiego zużycia energii Amazon Fire TV](https://digprjsurvey.amazon.co.uk/csad/help/node/G7J66VJEVDY8EX9X)

<a id="tcl-google-tv-debug-port-unavailable"></a>

### Parowanie nadal działa po ponownym uruchomieniu, ale adres IP i port są niedostępne

Ten problem może wystąpić na TCL 65Q7D Pro (V8-T653T01-LF1V641) i TCL 65T8C (V8-T653T01-LF1V643) z systemem Google TV (Android 14, UTT2.250416.001 AU02).

1. Poczekaj, aż telewizor ponownie połączy się z Wi-Fi. Wyłącz i włącz **Debugowanie bezprzewodowe**.
2. Jeśli 65T8C nadal pokazuje brak adresu i portu, a telewizor nie instaluje aktualizacji, wyłącz go w zwykły sposób. Następnie odłącz zasilanie i włącz telewizor ponownie.
3. Gdy **Adres IP i port** pokaże adres i port, użyj nowych wartości w adb toolbox.


<a id="aurzen-boom-air-debugging-toggle-stale"></a>

### Projektor pokazuje, że debugowanie jest włączone, ale odrzuca połączenie sieciowe

Jeśli wcześniej wyłączono ADB poleceniem na Aurzen BOOM air (Google TV, Android 11, wersja RTMA.250416.043), ale ustawienia nadal pokazują włączone **Debugowanie USB**, spróbuj ponownie włączyć ten przełącznik.

1. W opcjach programisty projektora wyłącz i włącz **Debugowanie USB**, a następnie uruchom ponownie projektor.
2. Połącz telefon i projektor z tą samą zaufaną siecią Wi-Fi, a następnie wykonaj [kroki wpisywania adresu i portu](#section-3). W tej wersji możesz spróbować portu 5555.

- [Oficjalna pomoc dla BOOM air](https://aurzen.com/pages/aurzen-boom-air-projector-help-center)

<a id="connection-check"></a>

## Potwierdź połączenie

1. Na ekranie **Urządzenia** w adb toolbox sprawdź, czy telewizor ma status **Połączono**.
2. Kliknij koło zębate obok telewizora i wybierz **Wybierz urządzenie**. Poczekaj na **Urządzenie wybrane**.
3. Otwórz **Terminal** i w sekcji **Lista urządzeń** dotknij karty terminala z nazwą tego urządzenia. Jeśli jego terminal jest już otwarty, przejdź do jego karty. Wpisz `pwd` i wyślij polecenie. Ścieżka folderu, także samo `/`, oznacza, że terminal urządzenia odpowiada.
4. Jeśli polecenie nic nie zwróci, zobacz [co zrobić, gdy polecenia ADB nie działają](FAQ.md#faq-command-not-working).
5. Otwórz **Pilot TV** i naciśnij raz przycisk kierunkowy. Sprawdź, czy zaznaczenie w menu telewizora się przesuwa.

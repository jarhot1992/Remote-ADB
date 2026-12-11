<a id="tutorial-open-wireless-debugging"></a>

# Włącz debugowanie bezprzewodowe za pomocą komputera (Android 5.0 lub nowszy)

Za pomocą Open Wireless Debugging i kabla USB do przesyłania danych włącz stały port 5555 na telefonie z Androidem 5.0 lub nowszym, który obsługuje ADB. Następnie połącz telefon w adb toolbox.

[README](../../../README.md) · [Centrum pomocy](README.md) · [Często zadawane pytania](FAQ.md) · [Poradniki](tutorials.md) · [Languages](../README.md)

## Spis treści poradnika

- [Zanim zaczniesz](#preparation-title)
- [Pobierz i rozpakuj aplikację](#download)
- [Włącz debugowanie USB w telefonie](#prepare-phone)
- [Włącz debugowanie bezprzewodowe za pomocą komputera](#run-tool)
- [Podłącz telefon w adb toolbox](#connect-in-adb-toolbox)
  - [Podłącz własny telefon](#connect-own-phone)
  - [Podłącz inny telefon](#connect-another-phone)
- [Potwierdź połączenie](#connection-check)
- [Typowe problemy](#common-problems)
  - [Aplikacja nie otwiera się lub Twojego telefonu nie ma na liście](#computer-usb-problems)
  - [Debugowanie bezprzewodowe nie włącza się](#enable-problems)
  - [Debugowanie jest włączone, ale połączenie nie działa lub zostaje zerwane](#connection-problems)
  - [Urządzenia ze specjalnymi wymaganiami](#device-debugging-restrictions)

Najpierw połącz telefon z komputerem kablem USB do przesyłania danych, a następnie włącz port ADB `5555` za pomocą Open Wireless Debugging. Po odłączeniu kabla możesz połączyć telefon w adb toolbox. Telefon musi mieć Androida 5.0 lub nowszego, obsługiwać ADB i umożliwiać włączenie debugowania USB.

1. [Wybierz wersję dla swojego komputera](#download), a następnie pobierz i rozpakuj Open Wireless Debugging.

   [Pobierz v1.0.6 z GitHub](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [Zobacz projekt GitHub](https://github.com/jarhot1992/adb-usb-to-wifi)

2. Podłącz telefon przez USB, a następnie [włącz debugowanie USB i autoryzuj komputer](#prepare-phone).

3. W sekcji **USB devices** poczekaj na status **Ready**, wybierz telefon i kliknij **Enable wireless debugging**. Odłącz kabel, gdy aplikacja potwierdzi włączenie debugowania.

4. W adb toolbox połącz się z [własnym telefonem](#connect-own-phone) lub [innym telefonem](#connect-another-phone) na porcie `5555`.


adb toolbox wymaga Androida 7.0 lub nowszego. Aby połączyć telefon z Androidem 5 lub 6, zainstaluj adb toolbox na innym telefonie i wykonaj [kroki połączenia zdalnego](#connect-another-phone).

<a id="preparation-title"></a>

## Zanim zaczniesz

- Przygotuj komputer i kabel USB umożliwiający przesyłanie danych.
- Pozostaw telefon odblokowany i zwracaj uwagę na prośby o autoryzację debugowania USB.

<a id="download"></a>

## Pobierz i rozpakuj aplikację

1. Dla Windows wybierz x64. Na Macu wybierz wersję Apple silicon lub Intel odpowiednio do układu komputera, a na Linuksie x64 lub ARM64 odpowiednio do procesora. Po pobraniu rozpakuj wszystkie pliki z archiwum ZIP lub .tar.xz do jednego folderu.


[Pobierz v1.0.6 z GitHub](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [Zobacz projekt GitHub](https://github.com/jarhot1992/adb-usb-to-wifi)

Pobierz v1.0.6 z oficjalnej strony

- [Pobierz dla Windows x64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-windows.zip) — Dla komputerów x64 z Windows 10 lub 11. Na Windows 11 ARM64 możesz spróbować trybu zgodności x64. · 17.0 MiB

  Po rozpakowaniu otwórz `Open Wireless Debugging.exe`

- [Pobierz dla macOS (Apple silicon)](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-arm64.zip) — Dla komputerów Mac z układem Apple silicon i systemem macOS 12 lub nowszym. · 13.6 MiB

  Po rozpakowaniu otwórz `Open Wireless Debugging.app`

- [Pobierz dla macOS (Intel)](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-x64.zip) — Dla komputerów Mac z procesorem Intel i systemem macOS 12 lub nowszym. · 14.8 MiB

  Po rozpakowaniu otwórz `Open Wireless Debugging.app`

- [Pobierz dla Linux x64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-x64.tar.xz) — Wymaga środowiska graficznego Linux, GTK 3 oraz uprawnień dostępu do urządzeń USB. · 10.5 MiB

  Po rozpakowaniu otwórz `open-wireless-debugging`

- [Pobierz dla Linux ARM64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-arm64.tar.xz) — Wymaga środowiska graficznego Linux, GTK 3 oraz uprawnień dostępu do urządzeń USB. · 9.2 MiB

  Po rozpakowaniu otwórz `open-wireless-debugging`

<a id="prepare-phone"></a>

## Włącz debugowanie USB w telefonie

1. Otwórz **Ustawienia → Informacje o telefonie** i znajdź **Numer kompilacji** (Build number). Nazwa pola może się różnić między telefonami. Na Samsungu Galaxy zwykle jest pod **Informacje o telefonie → Informacje o oprogramowaniu → Numer kompilacji**. Jeśli go nie znajdziesz, wyszukaj „Numer kompilacji” w Ustawieniach.

   ![Build number (Numer kompilacji) znajduje się u dołu strony Informacje o telefonie.](../assets/tutorials/t2.webp)

   Build number (Numer kompilacji) znajduje się u dołu strony Informacje o telefonie.

2. Stuknij siedem razy **Numer kompilacji**. Jeśli pojawi się monit, wprowadź kod PIN lub hasło blokady ekranu. Gdy Android potwierdzi, że jesteś programistą, wróć do Ustawień.

3. Wróć do **Ustawień** i otwórz **Opcje programistyczne** (Developer options). Zwykle znajdują się w sekcji **System**. Możesz też wyszukać je bezpośrednio w Ustawieniach.

   ![W sekcji System otwórz Developer options (Opcje programistyczne).](../assets/tutorials/t3.webp)

   W sekcji System otwórz Developer options (Opcje programistyczne).

4. Przewiń do sekcji **Debugowanie** i włącz **Debugowanie USB** (USB debugging). Gdy pojawi się prośba o potwierdzenie, dotknij **OK**.

   ![Przełącznik USB debugging (Debugowanie USB) w Opcjach programistycznych jest włączony.](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   Przełącznik USB debugging (Debugowanie USB) w Opcjach programistycznych jest włączony.

5. Odblokuj telefon i podłącz go do komputera kablem USB do transmisji danych. Uruchom **Open Wireless Debugging** z rozpakowanego folderu.

6. Gdy telefon wyświetli pytanie **Zezwolić na debugowanie USB?** i odcisk klucza RSA komputera, sprawdź, czy chodzi o właśnie podłączony komputer, i dotknij **Zezwól**.

   Jeśli wcześniej zezwoliłeś na połączenie temu komputerowi, telefon może się połączyć bez ponownego wyświetlania monitu. Jeśli aplikacja nie może znaleźć Twojego telefonu lub nadal prosi o autoryzację, zobacz [Problemy z komputerem lub USB](#computer-usb-problems).


- Jeśli nadal czekasz na połączenie, [sprawdź autoryzację USB i status urządzenia](usb-debugging.md#connection-check).
- Jeśli brakuje debugowania USB lub jest ono wyszarzone, sprawdź [instrukcje dotyczące marki telefonu lub systemu operacyjnego](device-debugging-restrictions.md#device-brands).

<a id="run-tool"></a>

## Włącz debugowanie bezprzewodowe za pomocą komputera

1. Uruchom aplikację z rozpakowanego folderu. W systemie Windows otwórz `Open Wireless Debugging.exe`, w macOS `Open Wireless Debugging.app`, a na Linuksie uruchom `open-wireless-debugging`. Instrukcje autoryzacji na telefonie znajdziesz w sekcji [Włącz debugowanie USB i autoryzuj komputer](#prepare-phone).

   ![Aplikacja wyświetla „Plug in your Android device” (podłącz urządzenie z Androidem), dopóki nie wykryje połączenia USB.](../assets/tutorials/open-wireless-debugging/01-connect-via-usb.png)

   Aplikacja wyświetla „Plug in your Android device” (podłącz urządzenie z Androidem), dopóki nie wykryje połączenia USB.

2. Znajdź telefon na liście **USB devices** (urządzenia USB). Poczekaj na status **Ready** (gotowe), zaznacz telefon i kliknij **Enable wireless debugging** (włącz debugowanie bezprzewodowe). Jeśli podłączono kilka telefonów, zaznacz tylko ten, na którym chcesz włączyć debugowanie.

   Jeśli przy telefonie nadal nie ma statusu **Ready**, wykonaj [kroki dla telefonu niewykrywanego przez komputer](#computer-usb-problems).

   ![Zaznacz pole obok telefonu, a następnie kliknij Enable wireless debugging w prawym dolnym rogu.](../assets/tutorials/open-wireless-debugging/02-device-ready.png)

   Zaznacz pole obok telefonu, a następnie kliknij Enable wireless debugging w prawym dolnym rogu.

3. Gdy widzisz **Enabling…**, nie odłączaj kabla. Poczekaj, aż aplikacja na komputerze potwierdzi pomyślne włączenie debugowania bezprzewodowego.

   ![Enabling… oznacza, że trwa włączanie debugowania bezprzewodowego.](../assets/tutorials/open-wireless-debugging/03-enabling.png)

   Enabling… oznacza, że trwa włączanie debugowania bezprzewodowego.

4. Gdy obok telefonu pojawi się zielony komunikat **Wireless debugging is on**, odłącz kabel. Niektóre wersje wyświetlają **Wireless debugging enabled**. Oba komunikaty potwierdzają włączenie debugowania bezprzewodowego.

   Następnie użyj adb toolbox, aby [podłączyć własny telefon](#connect-own-phone) lub [podłączyć inny telefon](#connect-another-phone).

   ![Adres IP i port telefonu zostaną wyświetlone pod zielonym komunikatem.](../assets/tutorials/open-wireless-debugging/04-wireless-debugging-enabled.png)

   Adres IP i port telefonu zostaną wyświetlone pod zielonym komunikatem.


<a id="connect-in-adb-toolbox"></a>

## Podłącz telefon w adb toolbox


<a id="connect-own-phone"></a>

### Podłącz własny telefon

1. Otwórz adb toolbox na właśnie skonfigurowanym telefonie. Na ekranie **Urządzenia** dotknij **Dodaj nowe urządzenie** i wybierz **Połączenie lokalne**.

2. Wybierz opcję **Metoda uniwersalna** i dotknij **Kontynuuj**. Jeśli pojawi się **Przewodnik dla początkujących**, dotknij **Dobrze**, a następnie przewiń stronę do góry. Wyłącz **Kod parowania** (Pairing code).

3. Wprowadź `127.0.0.1` jako adres i `5555` jako port połączenia, a następnie dotknij **Połącz**. Do tego połączenia z telefonem nie jest potrzebna sieć Wi-Fi.


<a id="connect-another-phone"></a>

### Podłącz inny telefon

1. Połącz oba telefony z tą samą siecią Wi-Fi.

2. Zanotuj adres IP drugiego telefonu w aplikacji komputerowej. Jeśli go tam nie ma, sprawdź adres w ustawieniach Wi-Fi tamtego telefonu.

3. Otwórz adb toolbox na swoim telefonie. Na ekranie **Urządzenia** dotknij **Dodaj nowe urządzenie** i wybierz **Połączenie zdalne**.

4. Wybierz opcję **Metoda uniwersalna** i dotknij **Kontynuuj**. Jeśli pojawi się **Przewodnik dla początkujących**, dotknij **Dobrze**, a następnie przewiń stronę do góry. Wyłącz **Kod parowania** (Pairing code).

5. W polu **Adres IP/Nazwa domeny** (IP address or domain) wpisz zanotowany adres IP, a w polu **Port połączenia** (Connection port) wpisz `5555`. Następnie dotknij **Połącz** (Connect). Adres `192.0.2.10:5555` na ilustracji jest przykładem. Wpisz rzeczywisty adres IP telefonu, z którym chcesz się połączyć.

   ![Wprowadź adres IP drugiego telefonu i użyj 5555 jako portu połączenia.](../assets/tutorials/open-wireless-debugging/phone-remote-connection.png)

   Wprowadź adres IP drugiego telefonu i użyj 5555 jako portu połączenia.


<a id="connection-check"></a>

## Potwierdź połączenie

1. Wróć na ekran **Urządzenia** i sprawdź, czy telefon wyświetla **Połączono**.

2. Kliknij koło zębate obok telefonu i wybierz **Wybierz urządzenie**. Gdy pojawi się **Urządzenie wybrane**, otwórz Terminal.

3. Otwórz **Terminal** i w sekcji **Lista urządzeń** dotknij karty terminala z nazwą tego urządzenia. Jeśli jego terminal jest już otwarty, przejdź do jego karty. Wpisz `pwd` i wyślij polecenie. Ścieżka folderu, także samo `/`, oznacza, że terminal urządzenia odpowiada.

   Jeśli polecenie nic nie zwróci, zobacz [co zrobić, gdy polecenia ADB nie działają](FAQ.md#faq-command-not-working).


<a id="common-problems"></a>

## Typowe problemy


<a id="computer-usb-problems"></a>

### Aplikacja nie otwiera się lub Twojego telefonu nie ma na liście

#### Twój Mac nie może zweryfikować twórcy aplikacji

1. Spróbuj raz otworzyć aplikację. Następnie przejdź do **Ustawienia systemu → Prywatność i bezpieczeństwo**, kliknij **Otwórz mimo to** i potwierdź. Jeśli Twoim komputerem Mac zarządza firma lub szkoła, skontaktuj się z administratorem.

- [Przewodnik Apple dotyczący otwierania aplikacji na komputerze Mac](https://support.apple.com/102445)

#### Telefonu nie ma na liście lub nadal wymaga pozwolenia na debugowanie USB

1. Odblokuj telefon i sprawdź, czy **Debugowanie USB** jest włączone. Jeśli zobaczysz komunikat **Zezwalać na debugowanie USB?**, dotknij **Zezwól**.
2. Jeśli telefon nadal się nie pojawia, odłącz i podłącz kabel ponownie. W razie potrzeby wypróbuj inny kabel do transmisji danych lub port USB.


#### System Windows nadal nie widzi telefonu lub Linux zgłasza błąd uprawnień USB

1. W systemie Windows zainstaluj [sterownik USB od producenta telefonu](https://developer.android.com/studio/run/oem-usb). Windows na ARM potrzebuje sterownika obsługującego ARM64.
2. Jeśli Linux zgłasza brak uprawnień USB, nadaj bieżącemu kontu komputera dostęp do USB zgodnie z [instrukcjami konfiguracji debugowania USB w Androidzie](https://developer.android.com/studio/run/device#setting-up).
3. Po zainstalowaniu sterownika lub naprawieniu uprawnień podłącz ponownie kabel USB i ponownie otwórz aplikację.


#### Lista urządzeń stale się odświeża lub telefon nagle z niej znika

1. Jeśli na komputerze działają inne narzędzia do debugowania telefonów, najpierw je zamknij i otwórz ponownie Open Wireless Debugging. Jeśli telefon nadal wielokrotnie się rozłącza, sprawdź dostępność aktualizacji narzędzi do debugowania na komputerze.


<a id="samsung-older-adb-detection"></a>

#### Starsza wersja ADB nie może znaleźć telefonu Samsung

1. Jeśli narzędzie do debugowania na komputerze zawiera ADB, najpierw je zaktualizuj i spróbuj ponownie. Jeśli Google Platform-Tools zainstalowano osobno, zaktualizuj je do wersji 36.0.2 lub nowszej.

- [Informacje o wersji Google Platform-Tools](https://developer.android.com/tools/releases/platform-tools#3602_sep_2025)

<a id="enable-problems"></a>

### Debugowanie bezprzewodowe nie włącza się

#### Przycisk włączania jest niedostępny

1. Jeśli widzisz **Enabling…**, poczekaj na zakończenie. Jeśli przycisk nadal nie działa, sprawdź, czy zaznaczono telefon ze statusem **Ready**.


#### Konfiguracja nie udaje się po kliknięciu Enable wireless debugging

1. Przeczytaj komunikat o błędzie obok urządzenia. Jeśli dotyczy braku autoryzacji, dotknij **Zezwól** na telefonie. Jeśli informuje o zerwaniu połączenia, odłącz i ponownie podłącz kabel.
2. Kliknij **Retry** obok urządzenia. Jeśli konfiguracja nie powiodła się na kilku telefonach, kliknij **Retry failed devices**, aby ponowić ją na wszystkich tych urządzeniach.
3. Jeśli telefon ma Androida 11 lub nowszego i przełącznik **Debugowanie bezprzewodowe** w ustawieniach, możesz też [przeprowadzić parowanie bezpośrednio na tym telefonie](local-connection.md).


<a id="connection-problems"></a>

### Debugowanie jest włączone, ale połączenie nie działa lub zostaje zerwane

#### Komputer zgłasza sukces, ale adb toolbox nie może się połączyć

1. Przy łączeniu własnego telefonu sprawdź adres i port zgodnie z [krokami połączenia lokalnego](#connect-own-phone). Opcja **Kod parowania** musi być wyłączona.
2. Przy łączeniu innego telefonu sprawdź jego adres IP i port zgodnie z [krokami połączenia zdalnego](#connect-another-phone). Połącz oba telefony z tą samą siecią Wi-Fi. Sieć gościnna może blokować połączenia między urządzeniami.


<a id="after-restart"></a>

#### Telefon uruchomił się ponownie lub zmienił sieć Wi-Fi

1. Po ponownym uruchomieniu zwykle trzeba podłączyć telefon przez USB i [ponownie włączyć debugowanie bezprzewodowe](#run-tool) w aplikacji komputerowej.
2. Jeśli zmieniono tylko Wi-Fi, najpierw połącz oba telefony z tą samą siecią. Następnie połącz się ponownie, używając nowego adresu IP drugiego telefonu i dotychczasowego portu. Jeśli stały port nadal jest włączony, nie trzeba ponownie włączać go za pomocą komputera.


<a id="device-debugging-restrictions"></a>

### Urządzenia ze specjalnymi wymaganiami

<a id="chromebook-144-develop-android-apps-missing"></a>

#### Po aktualizacji Chromebooka brakuje opcji „Tworzenie aplikacji na Androida”.

1. Sprawdź dostępność aktualizacji w **Ustawienia → Informacje o ChromeOS**. Następnie poszukaj opcji **Tworzenie aplikacji na Androida** w ustawieniach środowiska programistycznego Linux.


<a id="managed-chromebook-adb"></a>

#### ADB jest niedostępne na zarządzanym Chromebooku

1. Jeśli Twoim Chromebookiem zarządza szkoła lub firma, zapytaj administratora, czy można włączyć debugowanie ADB.

- [Ograniczenia debugowania ADB ChromeOS](https://developers.google.com/chromeos/app-development/develop/deploying-apps#enable-adb-debug)

<a id="chromebook-usb-debugging-port"></a>

#### Inny komputer nie może znaleźć Chromebooka przez USB

1. Znajdź swój model Chromebooka na liście obsługiwanych urządzeń. Sprawdź, czy obsługuje debugowanie USB i do którego portu podłączyć kabel. Jeśli potrzebujesz połączenia sieciowego, wykonaj instrukcje debugowania sieciowego ChromeOS.

- [Lista modeli i portów debugowania USB Chromium](https://www.chromium.org/chromium-os/chrome-os-systems-supporting-adb-debugging-over-usb/)
- [Przewodnik debugowania sieci ChromeOS](https://developers.google.com/chromeos/app-development/develop/deploying-apps#connect-to-adb-over-a-network)

<a id="waydroid-default-bridge-adb"></a>

#### Komputer może połączyć się z Waydroidem, ale telefon nie

1. W domyślnej sieci Waydroid telefon nie może bezpośrednio uzyskać dostępu do wyświetlanego adresu IP. Na komputerze z Linuksem, na którym działa Waydroid, połącz się zgodnie z [oficjalnymi instrukcjami Waydroid](https://docs.waydro.id/faq/using-adb-with-waydroid).

- [Oficjalne instrukcje połączenia ADB z Waydroidem](https://docs.waydro.id/faq/using-adb-with-waydroid)

- Jeśli nie możesz znaleźć przełącznika debugowania lub połączyć się za pomocą kodu parowania, sprawdź [ograniczenia debugowania na różnych urządzeniach](device-debugging-restrictions.md) dla swojego modelu.
- Jeśli połączenie działa, ale polecenie zgłasza brak uprawnień, zobacz [co zrobić przy błędzie Permission denied](FAQ.md#faq-permission-denied).

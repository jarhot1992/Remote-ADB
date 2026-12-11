<a id="tutorial-device-debugging-restrictions"></a>

<a id="start-adb"></a>

<a id="verify-adb"></a>

# Ograniczenia debugowania na różnych urządzeniach

Znajdź kroki rozwiązywania problemów według modelu urządzenia z Androidem lub wyświetlanego komunikatu. Obejmują trudności ze znalezieniem debugowania USB lub bezprzewodowego, problemy z połączeniem po sparowaniu, rozłączenia i brak uprawnień.

[README](../../../README.md) · [Centrum pomocy](README.md) · [Często zadawane pytania](FAQ.md) · [Poradniki](tutorials.md) · [Languages](../README.md)

## Spis treści poradnika

- [Znajdź swój model](#device-brands)
  - [Wybierz markę](#choose-debugging-brand)
    - [Amazon](#debugging-brand-amazon)
    - [ASUS](#debugging-brand-asus)
    - [Bigme](#debugging-brand-bigme)
    - [BOOX](#debugging-brand-boox)
    - [Fairphone](#debugging-brand-fairphone)
    - [FCNT](#debugging-brand-fcnt)
    - [Google](#debugging-brand-google)
    - [Hisense](#debugging-brand-hisense)
    - [HONOR](#debugging-brand-honor)
    - [Huawei](#debugging-brand-huawei)
    - [Infinix](#debugging-brand-infinix)
    - [iQOO](#debugging-brand-iqoo)
    - [Kyocera](#debugging-brand-kyocera)
    - [Lenovo](#debugging-brand-lenovo)
    - [Meizu](#debugging-brand-meizu)
    - [Moaan](#debugging-brand-moaan)
    - [Motorola](#debugging-brand-motorola)
    - [OnePlus](#debugging-brand-oneplus)
    - [OPPO](#debugging-brand-oppo)
    - [POCO](#debugging-brand-poco)
    - [realme](#debugging-brand-realme)
    - [REDMAGIC](#debugging-brand-redmagic)
    - [Redmi](#debugging-brand-redmi)
    - [Samsung](#debugging-brand-samsung)
    - [Sharp](#debugging-brand-sharp)
    - [Sonim](#debugging-brand-sonim)
    - [Sony](#debugging-brand-sony)
    - [TCL](#debugging-brand-tcl)
    - [Unihertz](#debugging-brand-unihertz)
    - [vivo](#debugging-brand-vivo)
    - [Xiaomi](#debugging-brand-xiaomi)
  - [Wybierz system operacyjny](#choose-debugging-system)
    - [CalyxOS](#debugging-system-calyxos)
    - [GrapheneOS](#debugging-system-grapheneos)
- [Problemy z parowaniem bezprzewodowym](#wireless-pairing)
  - [Brakuje debugowania bezprzewodowego](#wireless-setting-missing)
  - [Ciągłe wyszukiwanie usługi parowania](#pairing-service-search)
  - [Kod parowania jest widoczny, ale nie ma powiadomienia](#pairing-notification-missing)
  - [Kod parowania wygasł lub parowanie nie udaje się zaraz po jego wpisaniu](#pairing-code-fails)
- [Przywracanie połączenia po rozłączeniu](#reconnect-adb)
  - [Urządzenie rozłącza się, gdy ekran się blokuje lub aplikacja przechodzi w tło](#adb-background-disconnect)
  - [Zmieniłeś sieć Wi-Fi lub uruchomiłeś ponownie telefon](#adb-reconnect-after-network)
  - [Urządzenie jest sparowane, ale nie można się połączyć](#adb-paired-no-connection)
- [Problemy z uprawnieniami ADB](#adb-permissions)
  - [Przełącznik debugowania jest wyszarzony lub nie daje się włączyć](#debugging-switch-blocked)
  - [Urządzenie jest połączone, ale operacja nadal zgłasza brak uprawnień](#adb-operation-denied)
  - [Niektórych plików nie można odczytać lub zrzuty ekranu są czarne](#adb-files-and-screenshots)
  - [Nie można zainstalować lub zaktualizować aplikacji z pliku APK](#adb-apk-installation)
    - [Podpisy się nie zgadzają](#apk-signature-mismatch)
    - [Niekompatybilna wersja Androida](#apk-android-version)
    - [Niekompletny pakiet instalacyjny](#apk-missing-split)
    - [Starszy plik APK nie może zastąpić zainstalowanej wersji](#apk-version-downgrade)
    - [Weryfikacja instalacji nie powiodła się](#apk-verification-failed)
    - [Instalacja została odrzucona](#apk-install-confirmation-cancelled)
- [Debugowanie USB przestaje działać](#usb-debugging)
  - [Brak komunikatu „Zezwolić na debugowanie USB?”](#usb-authorization-missing)
  - [Po zablokowaniu telefonu USB służy tylko do ładowania](#usb-locked-charge-only)
  - [Połączenie zostaje zerwane po zmianie trybu USB](#usb-mode-disconnect)

Jeśli nie możesz znaleźć przełącznika debugowania USB lub bezprzewodowego, sprawdź [instrukcje dla marki telefonu lub tabletu](#device-brands). Przy problemach z połączeniem zobacz [kroki rozwiązywania problemów z parowaniem bezprzewodowym](#wireless-pairing). Jeśli po połączeniu urządzenie [często się rozłącza](#reconnect-adb) lub [zgłasza brak uprawnień](#adb-permissions), przejdź bezpośrednio do odpowiednich kroków.

<a id="device-brands"></a>

## Znajdź swój model


<a id="choose-debugging-brand"></a>

### Wybierz markę

<a id="debugging-brand-amazon"></a>

#### Amazon

<a id="amazon-fire-tablet-usb-file-transfer"></a>

##### Komputer nie może znaleźć tabletu Fire nawet przy włączonym debugowaniu USB

Fire OS 7 z USB ustawionym na **Aparat (PTP)** lub inny tryb.

1. Rozwiń obszar powiadomień, dotknij powiadomienia USB i wybierz **Transfer plików**. Jeśli nie ma powiadomienia, przejdź do **Ustawienia → Opcje urządzenia → Opcje programistyczne → Połączenie z komputerem USB**.
2. Gdy pojawi się pytanie **Zezwolić na debugowanie USB?**, przed zezwoleniem sprawdź, czy dotyczy to Twojego komputera.

- [Przewodnik po połączeniu ADB tabletu Fire firmy Amazon](https://developer.amazon.com/docs/fire-tablets/connecting-adb-to-device)

<a id="debugging-brand-asus"></a>

#### ASUS

<a id="asus-rog-dual-usb"></a>

##### Komputer nie widzi telefonu z akcesorium podłączonym do bocznego portu

Gdy oba porty USB-C są używane, port boczny zwykle ma pierwszeństwo. Dolny port może mieć ograniczoną funkcjonalność.

1. Odłącz akcesorium od bocznego portu USB-C. Pozostaw tylko kabel do transmisji danych łączący dolny port z komputerem.
2. Sprawdź, czy telefon pojawia się teraz na liście urządzeń komputera.

- ROG Phone 7
- ROG Phone 7 Pro
- ROG Phone 7 Ultimate

- [Opis dwóch portów USB-C w urządzeniach ASUS](https://www.asus.com/global/support/faq/1050184/)

<a id="debugging-brand-bigme"></a>

#### Bigme

<a id="bigme-hibreak-pro-developer-options"></a>

##### Kliknięcie numeru kompilacji nie odblokowuje opcji programisty

Android 14, wersja systemu 2.4.8.

1. W sklepie z aplikacjami Bigme przejdź do **System → Ustawienia** i zaktualizuj aplikację Ustawienia.
2. Po aktualizacji wróć do **Informacji o telefonie**, ponownie dotknij numeru kompilacji i sprawdź, czy pojawiły się **Opcje programistyczne**.

- Bigme HiBreak Pro

- [Specyfikacje systemu HiBreak Pro](https://store.bigme.vip/pages/hibreak-pro-landing-page)

<a id="bigme-hibreak-pro-background-refresh"></a>

##### Wyszukiwanie usługi parowania zatrzymuje się zaraz po wyjściu z adb toolbox

Android 14, oprogramowanie 3.0.6; w ustawieniach jest dostępna opcja **Odświeżanie aplikacji w tle** (Background App Refresh).

1. W **Ustawienia → Odświeżanie aplikacji w tle** zezwól adb toolbox na działanie w tle. Otwórz aplikację ponownie i ponów parowanie.

- Bigme HiBreak Pro Color

- [Specyfikacje systemu HiBreak Pro Color](https://store.bigme.vip/products/bigme-hibreak-pro-color-6-e-ink-eye-friendly-smartphone-with-4g-5g-connection)

<a id="debugging-brand-boox"></a>

#### BOOX

<a id="boox-note-air3c-sleep-wifi"></a>

##### Wi-Fi rozłącza się, gdy e-czytnik przechodzi w stan uśpienia

Android 12.

1. W **Ustawienia → Zasilanie** wydłuż czas przed rozłączeniem Wi-Fi po uśpieniu. Możesz też utrzymywać ekran włączony podczas debugowania.
2. Wybudź czytnik. Sprawdź, czy jest połączony z Wi-Fi i czy **Debugowanie bezprzewodowe** jest włączone, a następnie połącz go w adb toolbox.

- Note Air3 C

- [Ustawienia zasilania i uśpienia BOOX](https://help.boox.com/653d4/bf180/f6bee)
- [Oficjalne specyfikacje BOOX](https://shop.boox.com/products/noteair3)

<a id="debugging-brand-fairphone"></a>

#### Fairphone

<a id="fairphone-5-background-app-restart"></a>

##### adb toolbox uruchamia się ponownie po powrocie z Ustawień

Android 15 w wersji starszej niż FP5.VT2P.C.089.

1. Przejdź do **Ustawienia → System → Aktualizacja systemu** i zainstaluj FP5.VT2P.C.089 lub nowszą wersję.
2. Po ponownym uruchomieniu telefonu sparuj ponownie w adb toolbox.

- Fairphone 5

- [Informacje o wydaniu Fairphone 5](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-5-6ghz-wifi"></a>

##### Nie można połączyć się z Wi-Fi 6 GHz używanym do debugowania bezprzewodowego

Fairphone 5 z fabrycznym Androidem 15 i wersją systemu starszą niż FP5.VT31.C.114. Problem naprawiono w FP5.VT31.C.114.

1. Najpierw połącz oba urządzenia z tą samą zaufaną siecią Wi-Fi 2,4 GHz lub 5 GHz, a następnie sparuj je ponownie.
2. Aby korzystać z 6 GHz, przejdź do **Ustawienia → System → Aktualizacja systemu** i zainstaluj FP5.VT31.C.114 lub nowszą wersję.

- [Poprawka Fairphone 5 dla Wi-Fi 6 GHz](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-eos-restrict-usb-debugging"></a>

##### Debugowanie USB jest włączone, ale telefon tylko się ładuje

W /e/OS 4.2 opcja **Restrict USB** (Ogranicz USB) w sekcji **Trust** jest ustawiona na stałe blokowanie połączeń USB.

1. W **Ustawienia → Bezpieczeństwo i prywatność → Więcej ustawień bezpieczeństwa i prywatności → Trust** sprawdź **Restrict USB** (Ogranicz USB).
2. Na własnym telefonie możesz tymczasowo zezwolić na USB tylko wtedy, gdy jest odblokowany. Odblokuj telefon i sprawdź, czy komputer go widzi. Gdy skończysz, przywróć oryginalne ustawienie.

- Fairphone 5

- [Obsługiwane wersje /e/OS dla Fairphone 5](https://doc.e.foundation/devices/FP5/)

<a id="fairphone-6-usb-no-data-transfer"></a>

##### Po wybraniu „Transfer plików” nie pojawia się prośba o autoryzację debugowania USB

Android 15.

1. Przejdź do **Opcje programistyczne → Domyślna konfiguracja USB** i wybierz **Brak transferu danych**.
2. Trzymaj telefon odblokowany. Jeśli wyświetli się pytanie **Zezwolić na debugowanie USB?**, przed zezwoleniem sprawdź, czy dotyczy to Twojego komputera.

- Fairphone 6 (The Fairphone Gen. 6)

- [Obsługiwane wersje Androida dla Fairphone 6](https://support.fairphone.com/hc/en-us/articles/9979180437393-How-long-will-my-Fairphone-receive-software-and-security-updates)

<a id="debugging-brand-fcnt"></a>

#### FCNT

##### Powiadomienie o parowaniu znika po wyczyszczeniu pamięci

Wersja au z systemem Android 16.

1. Otwórz ponownie adb toolbox i rozpocznij parowanie od nowa.
2. Przed wpisaniem kodu parowania nie dotykaj **メモリクリーナー** (czyszczenie pamięci).

- arrows We2

- [Instrukcja obsługi arrows We2](https://www.au.com/content/dam/au-com/support/service/mobile/guide/manual/arrows_we2/pdf/arrows_we2_torisetsu_shousai_android_16_cb1c87831b462646.pdf)

<a id="debugging-brand-google"></a>

#### Google

<a id="pixel-fastboot-mode"></a>

##### Telefon jest w trybie Fastboot i ADB go nie widzi

1. Użyj przycisków głośności, aby podświetlić **Start** i naciśnij przycisk zasilania.
2. Po uruchomieniu Androida odblokuj telefon, sprawdź przełączniki debugowania i połącz się ponownie.

- [Przewodnik po trybie Fastboot w systemie Android](https://source.android.com/docs/core/architecture/bootloader/fastbootd)

##### Po włączeniu ekstremalnego oszczędzania baterii nie pojawia się powiadomienie o parowaniu

Pixel 3 lub nowszy obsługujący Ekstremalne oszczędzanie baterii.

1. Przejdź do **Ustawienia → Bateria → Oszczędzanie baterii → Ekstremalne oszczędzanie baterii**.
2. Wybierz adb toolbox jako aplikację, która może działać, a następnie rozpocznij parowanie.

- [Ustawienia ekstremalnego oszczędzania baterii na Pixelu](https://support.google.com/pixelphone/answer/6187458)

<a id="pixel-pairing-keyboard"></a>

##### Klawiatura zamyka się natychmiast po dotknięciu powiadomienia o parowaniu

Telefon ma Androida 14 i zainstalowaną aplikację Edge Gestures.

1. Wstrzymaj Edge Gestures. Rozwiń powiadomienie parowania adb toolbox i wpisz sześciocyfrowy kod w jego polu tekstowym.

- Google Pixel 8


<a id="pixel-wifi-7-mlo-pairing"></a>

##### Parowanie nie udaje się po wpisaniu kodu przy połączeniu z Wi-Fi 7

Android 15 z Wi-Fi 7 korzystającym zarówno z pasma 5 GHz, jak i 6 GHz.

1. Połącz telefon z zaufaną siecią 2,4 GHz tego samego routera. Jeśli parujesz z innego urządzenia, połącz je również z tą siecią.
2. Otwórz w telefonie nowe okno dialogowe parowania i użyj nowego sześciocyfrowego kodu.

- Google Pixel 9 Pro Fold


<a id="pixel-android-17-qpr1-beta-adb"></a>

##### Telefon jest sparowany, ale nie można się połączyć

Android 17 QPR1 Beta 1 (CP31.260403.005.A1).

1. Sprawdź numer kompilacji w **Ustawienia → Informacje o telefonie**.
2. Jeśli to ta wersja systemu, najpierw zainstaluj dostępną aktualizację systemu, a następnie sparuj urządzenie ponownie.

- [Informacje o wersji Androida 17 QPR1 Beta 4](https://developer.android.com/about/versions/17/qpr1/release-notes#top-issues-fixed-in-beta-4-june-2026)

<a id="pixel-10a-wifi-tile-paused"></a>

##### Debugowanie rozłącza się po dotknięciu szybkiego ustawienia Wi-Fi

Android 17 (CP3A.261005.005). Telefon może już być rozłączony z dotychczasową siecią, mimo że przełącznik Wi-Fi nadal jest włączony.

1. Dotknij i przytrzymaj szybkie ustawienie Wi-Fi, aby otworzyć listę sieci.
2. Połącz się ponownie z zaufaną siecią Wi-Fi używaną wcześniej do debugowania. Gdy zobaczysz **Połączono**, wróć na ekran **Debugowanie bezprzewodowe** i sprawdź adres.

- Google Pixel 10a

- [Ustawienia połączenia Wi-Fi na telefonach Pixel](https://support.google.com/pixelphone/answer/2819519)

<a id="google-pixel-repair-mode"></a>

##### Po włączeniu trybu naprawy nie widać dotychczasowych aplikacji lub plików

Pixel obsługujący tryb naprawy, z aktualizacją Androida 14 z grudnia 2023 r. lub nowszą.

1. Po naprawie właściciel może wyjść poprzez **Ustawienia → System → Tryb naprawy** i zweryfikować swoją tożsamość, gdy zostanie o to poproszony.
2. Poczekaj na ponowne uruchomienie telefonu, a następnie otwórz adb toolbox, aby zobaczyć dotychczasowe aplikacje lub pliki.

- [Przewodnik po trybie naprawy Pixel](https://support.google.com/pixelphone/answer/16444475)

<a id="pixel-32-bit-apk"></a>

##### 32-bitowy plik APK nie zostanie zainstalowany

Te dwa modele Pixel obsługują tylko aplikacje 64-bitowe już od fabrycznego Androida 13. Próba instalacji 32-bitowego APK może zakończyć się błędem INSTALL_FAILED_NO_MATCHING_ABIS.

1. Poproś wydawcę aplikacji o wersję 64-bitową i zainstaluj tę wersję.

- Google Pixel 7
- Google Pixel 7 Pro

- [Zgodność aplikacji 64-bitowych z Androidem](https://developer.android.com/google/play/requirements/64-bit)

<a id="pixel-usb-liquid"></a>

##### Pojawia się ostrzeżenie o cieczy lub zanieczyszczeniach, a komputer nie widzi telefonu

1. Odłącz kabel USB. Jeśli port jest wilgotny, wyłącz telefon i pozostaw go do wyschnięcia w temperaturze pokojowej.
2. Podłącz ponownie komputer, gdy system Android poinformuje, że można bezpiecznie korzystać z portu USB.

- [Rozwiązywanie problemów z ostrzeżeniem portu USB w Pixelu](https://support.google.com/pixelphone/answer/9280079)

<a id="google-usb-lock"></a>

##### Nowe połączenia USB nie działają, gdy telefon jest zablokowany

Android 16 lub nowszy z włączoną funkcją **Ochrona USB** w ramach Ochrony zaawansowanej.

1. Odblokuj telefon, a następnie podłącz go ponownie do komputera.

- [Modele Pixel i daty premiery](https://support.google.com/pixelphone/answer/15738422)
- [Wersje Androida z ochroną USB](https://blog.google/security/whats-new-in-android-security-privacy-2026/)
- [Ochrona USB](https://support.google.com/android/answer/16778864)

<a id="debugging-brand-hisense"></a>

#### Hisense

<a id="hisense-a9-kernel-version"></a>

##### W „Informacjach o telefonie” nie ma numeru kompilacji, którego można dotknąć

Fabryczny Android 11 firmy Hisense.

1. Przejdź do **Ustawienia → Informacje o telefonie** i dotknij kilkakrotnie **Wersja jądra**, aż telefon włączy tryb programisty.
2. Wróć do Ustawień i otwórz **Opcje programistyczne**, aby znaleźć przełączniki debugowania.

- Hisense A9 (HLTE556N)


<a id="debugging-brand-honor"></a>

#### HONOR

<a id="honor-digital-balance-child-adb"></a>

##### Brakuje opcji programistycznych, gdy urządzenie jest skonfigurowane dla dziecka

Magic UI 4–6 lub MagicOS 7–11 z włączonym trybem dziecka w funkcji Higiena cyfrowa na telefonie lub tablecie.

1. W Ustawieniach otwórz funkcję **Higiena cyfrowa** i sprawdź, czy jest włączony tryb dziecka.
2. Poproś rodzica o sprawdzenie, czy debugowanie jest dozwolone. Jeśli ta ochrona musi pozostać włączona, użyj innego urządzenia, na którym debugowanie jest dozwolone.

- [Ograniczenia ADB w trybie dziecka na urządzeniach HONOR i objęte nimi wersje systemu](https://www.honor.com/cn/support/content/zh-cn00410040/)
- [Ograniczenia funkcji Higiena cyfrowa (Digital Balance) na urządzeniach HONOR](https://www.honor.com/global/support/content/en-us00410040/)

<a id="honor-older-magic-ui-no-wireless-option"></a>

##### W opcjach programisty brakuje debugowania bezprzewodowego

HONOR 50 na Magic UI 5.0 lub HONOR X30 na Magic UI 6.1 (Android 12).

1. Sprawdź wersję w **Ustawienia → Informacje o telefonie**. W HONOR 50 poszukaj MagicOS 7.0 lub nowszego w **System i aktualizacje → Aktualizacja oprogramowania**.
2. Jeśli po aktualizacji nadal nie ma przełącznika, [włącz debugowanie bezprzewodowe z komputera](open-wireless-debugging.md).

- HONOR 50 5G
- HONOR X30


<a id="honor-70-wireless-auth-retry"></a>

##### Urządzenie jest sparowane, ale pierwsza próba połączenia zgłasza brak autoryzacji

Android 14 w przypadku korzystania z automatycznie wykrytego adresu.

1. Sprawdź, czy ten wpis nadal jest na liście **Sparowane urządzenia**. Wróć na ekran **Debugowanie bezprzewodowe** i zanotuj aktualny adres IP oraz port połączenia.
2. Wprowadź adres i port ręcznie w adb toolbox. Jeśli pierwsze połączenie jest nieautoryzowane, spróbuj ponownie z tymi samymi danymi.
3. Jeśli nadal nie można się połączyć, [włącz debugowanie bezprzewodowe z komputera](open-wireless-debugging.md) i użyj stałego portu.

- HONOR 70 (FNE-AN00)


<a id="honor-stay-connected-while-asleep"></a>

##### Po wyłączeniu ekranu zrywa się połączenie i rozłącza Wi-Fi

Magic UI 4–6 lub MagicOS 7–11 z ustawieniem **Zachowaj połączenie w trybie uśpienia**.

1. Wyszukaj w Ustawieniach **Zachowaj połączenie w trybie uśpienia**, włącz tę opcję i ponownie połącz się w adb toolbox.

- [Ustawienia rozłączania Wi-Fi HONOR i obsługiwane wersje](https://www.honor.com/cn/support/content/zh-cn00409806/)
- [Połączenie sieciowe w trybie uśpienia na urządzeniach HONOR](https://www.honor.com/mea/support/content/en-us00409806/)

<a id="honor-app-launch-debugging"></a>

##### Android zamyka aplikację, gdy ekran zgaśnie lub aplikacja przejdzie w tło

MagicOS ma ustawienie **Uruchamianie aplikacji**, a adb toolbox nadal jest zarządzany automatycznie przez system.

1. Wyszukaj w Ustawieniach opcję **Uruchamianie aplikacji**, znajdź adb toolbox i wyłącz opcję **Zarządzaj automatycznie**.
2. Włącz **Uruchom w tle**. Otwórz ponownie adb toolbox i ponownie zablokuj ekran, aby to sprawdzić.

- [Działanie aplikacji w tle na urządzeniach HONOR](https://www.honor.com/cn/support/content/zh-cn00406916/)

<a id="honor-magic8-pro-wireless-debugging-after-restart"></a>

##### Po ponownym uruchomieniu debugowanie bezprzewodowe jest włączone, ale telefon się nie łączy

MagicOS 11 (Android 17).

1. Odblokuj telefon i ponownie dołącz do zaufanej sieci Wi-Fi, której używałeś do debugowania.
2. Otwórz **Opcje programistyczne → Debugowanie bezprzewodowe**, wyłącz tę opcję i włącz ją ponownie. Wróć do adb toolbox i połącz się ponownie, używając aktualnego adresu i portu z tego ekranu.

- HONOR Magic8 Pro (BKQ-N49)

- [Modele i aktualizacje HONOR Magic8 Pro](https://www.honor.com/de/support/phones/honor-magic8-pro/)

<a id="honor-maintenance-mode-app-data"></a>

##### Po włączeniu trybu konserwacji nie widać dotychczasowych danych

W obsługiwanych wersjach Magic UI lub MagicOS tryb konserwacji ukrywa dane osobowe właściciela podczas naprawy.

1. Po naprawie właściciel może przejść do **Mój HONOR → Usługi → Więcej → Naprawa urządzenia → Tryb konserwacji**.
2. Jeśli chcesz zachować pliki utworzone podczas naprawy, najpierw zrób ich kopię. Wyłącz tryb konserwacji, wpisz hasło lub kod blokady ekranu i ponownie połącz się w adb toolbox.

- [Wyjście z trybu konserwacji HONOR i obsługiwane wersje systemu](https://www.honor.com/cn/support/content/zh-cn00759892/)
- [Jak tryb konserwacji HONOR chroni dane osobowe](https://www.honor.com/cn/privacy/)

<a id="honor-80-gt-usb-audio-source"></a>

##### USB jest podłączone, ale nie pojawia się monit o debugowanie

MagicOS 7.0 z USB ustawionym na **Tylko ładowanie**.

1. Upewnij się, że **Debugowanie USB** jest włączone. Jeśli **Źródło dźwięku** jest dostępne w **Opcjach programistycznych → Wybierz konfigurację USB**, spróbuj wybrać je tymczasowo.
2. Gdy pojawi się monit o debugowanie, potwierdź, że dotyczy to Twojego komputera i dotknij **Zezwól**. Sprawdź listę urządzeń. Gdy skończysz, przywróć oryginalny tryb USB.

- HONOR 80 GT (AGT-AN00)


<a id="honor-magic7-usb-debugging-turns-off"></a>

##### Debugowanie USB wyłącza się po wyjściu z Opcji programistycznych lub pozostawieniu telefonu w stanie bezczynności

1. Wróć do **Opcji programistycznych** i włącz **Zezwalaj na debugowanie ADB w trybie tylko ładowania**.
2. Włącz ponownie **Debugowanie USB** i sprawdź, czy komputer odnalazł telefon.

- HONOR Magic7


<a id="debugging-brand-huawei"></a>

#### Huawei

<a id="huawei-missing-wireless-debugging"></a>

##### W opcjach programisty brakuje debugowania bezprzewodowego

Niektóre wydania EMUI 10–13, EMUI 15.0 i HarmonyOS 2–4 oraz EMUI 14.2 na Mate X3.

1. Otwórz **Ustawienia → Informacje o telefonie** i zanotuj pełny numer kompilacji. Porównaj to z poniższymi przewodnikami Huawei.
2. Jeśli ta wersja nie ma przełącznika parowania bezprzewodowego, Huawei zaleca debugowanie USB za pomocą kabla do transmisji danych i komputera.

- [Wersje Huawei bez przełącznika debugowania bezprzewodowego](https://consumer.huawei.com/cn/support/content/zh-cn15997564/)
- [Informacje o Huawei Mate X3 dla EMUI 14.2](https://consumer.huawei.com/uk/support/content/en-gb15973394/)

<a id="huawei-minor-mode"></a>

##### Opcje programistyczne lub debugowanie USB są niedostępne w trybie dziecka

Na telefonie lub tablecie Huawei włączono tryb dziecka w funkcji **Higiena cyfrowa**.

1. Poproś rodzica o potwierdzenie, czy na tym urządzeniu dozwolone jest debugowanie.

- [Rozwiązywanie problemów z przełącznikiem debugowania USB Huawei](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

##### HarmonyOS NEXT nie wyświetla kodu parowania bezprzewodowego Androida

adb toolbox nie może połączyć się przez ADB z telefonami z systemem HarmonyOS NEXT. Te urządzenia używają HDC do debugowania.

1. Sprawdź wersję systemu w **Ustawienia → Informacje o telefonie**.
2. Jeśli dotknięcie **Opcje programistyczne** w Zhuoyitong nic nie da i nie ma sześciocyfrowego kodu, użyj urządzenia z Androidem obsługującego ADB.

- [Modele i wersje systemu](https://consumer.huawei.com/cn/support/content/zh-cn16074833/)
- [Modele i wersje produktów](https://consumer.huawei.com/cn/support/content/zh-cn16092083/)
- [Obsługa ADB i HDC w zależności od systemu operacyjnego](https://developer.huawei.com/consumer/en/doc/tools-guides/prerequisites-0000001629966946/)
- [Przewodnik debugowania HDC](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/hdc/)
- [Przewodnik po zgodności aplikacji HarmonyOS firmy Huawei](https://consumer.huawei.com/cn/support/content/zh-cn16061787/)

##### Wyszukiwanie usługi parowania zatrzymuje się po przejściu do Ustawień

EMUI 9.0 lub nowszy z **Uruchamianiem aplikacji** w menedżerze systemu.

1. Otwórz **Optymalizator → Uruchamianie aplikacji** i znajdź adb toolbox.
2. Zarządzaj aplikacją ręcznie i pozwól jej działać w tle. Następnie wróć do adb toolbox i sparuj.

- [Ustawienia działania aplikacji w tle na urządzeniach Huawei](https://consumer.huawei.com/en/support/content/en-us15850065/)

<a id="huawei-wifi-plus"></a>

##### Telefon przełącza się na komórkową transmisję danych i przerywa debugowanie, gdy Wi-Fi jest słabe

Telefon ma w Ustawieniach opcję **Wi-Fi+**.

1. Otwórz więcej opcji w **Ustawienia → Wi-Fi** i znajdź **Wi-Fi+**.
2. Tymczasowo wyłącz **Wi-Fi+** i ponownie dołącz do zaufanej sieci Wi-Fi, której używałeś do debugowania. W razie potrzeby zobacz [jak ponownie połączyć się po zmianie Wi-Fi lub ponownym uruchomieniu](#adb-reconnect-after-network).

- [Przewodnik po Wi-Fi+ Huawei](https://consumer.huawei.com/en/support/content/en-us00801768/)

<a id="huawei-maintenance-mode-data-hidden"></a>

##### Opcje programistyczne nadal działają, ale brakuje aplikacji i plików

Tryb konserwacji jest aktywny na telefonie lub tablecie Huawei. Niektóre urządzenia EMUI 12–15 mają to ustawienie.

1. Po naprawie właściciel może otworzyć powiadomienie **Tryb konserwacji** i wybrać **Zamknij**. Inna ścieżka to **Mój HUAWEI → Wsparcie → Szybkie usługi → Więcej → Tryb konserwacji**.
2. Zgodnie z komunikatem wpisz hasło blokady ekranu. Po wyjściu z trybu konserwacji połącz się ponownie. Jeśli chcesz zachować pliki utworzone podczas naprawy, zrób ich kopię zapasową przed wyjściem z tego trybu.

- [Ograniczenia trybu konserwacji Huawei dotyczące aplikacji i plików](https://consumer.huawei.com/cn/support/content/zh-cn15758715/)
- [Tryb konserwacji Huawei i obsługiwane wersje EMUI](https://consumer.huawei.com/ca/support/content/en-us00781007/)

<a id="huawei-hisuite-hdb"></a>

##### HiSuite może się połączyć, ale narzędzie ADB komputera nie może znaleźć telefonu

Dotyczy to sytuacji, gdy HiSuite jest podłączony przez HDB, a telefon obsługuje także debugowanie USB.

1. HDB w HiSuite i **Debugowanie USB** w telefonie mają osobne przełączniki. Włącz **Debugowanie USB** w **Opcjach programistycznych** telefonu.
2. Gdy telefon zapyta **Zezwolić na debugowanie USB?**, sprawdź, czy dotyczy to Twojego zaufanego komputera, a następnie dotknij **Zezwól**.

- [Przewodnik po podłączeniu Huawei HiSuite HDB i ADB](https://consumer.huawei.com/en/support/content/en-us00698619/)

<a id="huawei-charge-only"></a>

##### ADB nie działa w trybie samego ładowania

Telefon ma wersję EMUI lub HarmonyOS 4.x obsługującą ADB. Najpierw poszukaj w **Opcjach programistycznych** przełącznika zezwalającego na debugowanie ADB w trybie tylko ładowania.

1. W Opcjach programistycznych włącz zezwolenie na debugowanie ADB w trybie **Tylko ładowanie**.
2. Sprawdź, czy **Debugowanie USB** jest włączone.

- [Modele i wersje systemu](https://consumer.huawei.com/cn/support/content/zh-cn16049799/)
- [Debugowanie ADB w trybie tylko ładowania](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

<a id="debugging-brand-infinix"></a>

#### Infinix

<a id="infinix-hot-60-pro-plus-install-confirmation"></a>

##### Przy pierwszej instalacji APK przez ADB telefon wyświetla komunikat „Zainstaluj przez USB”

XOS 16 (Android 16).

1. Przeczytaj komunikat na telefonie, na którym chcesz zainstalować aplikację, i upewnij się, że dotyczy właśnie rozpoczętej przez Ciebie instalacji.
2. Jeśli źródło APK jest zaufane, potwierdź instalację na telefonie. Następnie wróć do adb toolbox i sprawdź wynik.

- Infinix HOT 60 Pro+ (X6886)

- [Dostępność aktualizacji XOS 16 dla Infinix HOT 60 Pro+](https://www.infinixmobility.com/xos/)

<a id="infinix-note-30-pro-adb-install"></a>

##### ADB jest połączone, ale telefon odrzuca instalację APK

Model X678B z systemem Android 14.

1. Sprawdź, czy aplikacja jest dostępna w sklepie z aplikacjami.
2. Jeśli aplikacja jest dostępna tylko jako APK, upewnij się, że plik pochodzi od jej wydawcy. Na telefonie, na którym chcesz zainstalować aplikację, otwórz ten plik w menedżerze plików. Jeśli instalacja nadal jest blokowana, przeczytaj komunikat i zapytaj wydawcę o wersję odpowiednią dla tego urządzenia.

- Infinix NOTE 30 Pro (X678B)


<a id="debugging-brand-iqoo"></a>

#### iQOO

<a id="iqoo-background-power-control"></a>

##### Po przejściu do Ustawień aplikacja przestaje szukać usługi parowania

Jeśli wyszukiwanie zatrzymuje się po przejściu do Ustawień, sprawdź, czy w ustawieniach baterii jest opcja **Wysokie zużycie energii w tle** lub **Zarządzanie energią w tle**. Niektóre urządzenia z OriginOS 6 też mają to ustawienie.

1. Otwórz **Ustawienia → Bateria → Wysokie zużycie energii w tle** lub **Zarządzanie energią w tle**. Znajdź adb toolbox, zezwól na działanie w tle i rozpocznij parowanie ponownie.


<a id="iqoo-usb-simulated-touch"></a>

##### Dotknięcia wysyłane przez USB nie działają

Niektóre telefony z OriginOS lub Funtouch OS mają w **Opcjach programistycznych** ustawienie symulowania dotknięć przez USB.

1. Włącz **Symulowane dotknięcia USB** w **Opcjach programistycznych** i ponów próbę.
2. Gdy skończysz, przywróć oryginalne ustawienie.


<a id="debugging-brand-kyocera"></a>

#### Kyocera

<a id="kyocera-device-control-debugging"></a>

##### Na zarządzanym telefonie nie można otworzyć opcji programistycznych lub włączyć debugowania USB

Jeśli telefon jest zarządzany przez Kyocera Device Control 6.0, administrator może wyłączyć opcje programistyczne lub debugowanie USB. Taka sytuacja może też wystąpić na DuraForce EX z Androidem 13–15.

1. Jeśli w ogóle nie możesz otworzyć **Opcji programistycznych**, poproś administratora o sprawdzenie ustawienia **Wyłącz funkcje debugowania** (デバッグ機能の無効化) w Device Control.
2. Jeśli niedostępne jest tylko debugowanie USB, poproś administratora o sprawdzenie ustawienia **Wyłącz debugowanie USB** (USB デバッグの無効化) w ograniczeniach USB.

- [Urządzenia i systemy obsługiwane przez Kyocera Device Control](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/service/mdm/dcapp/)
- [Zasady debugowania Kyocera Device Control 6.0](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/DC_App_7.1.1_JP_UG_202610602.pdf#page=21)

<a id="debugging-brand-lenovo"></a>

#### Lenovo

<a id="lenovo-legion-tab-dual-usb"></a>

##### Komputer nie widzi tabletu, gdy oba porty USB-C są używane

Jeśli do obu portów USB-C są podłączone akcesoria lub kable, tablet daje pierwszeństwo portowi 10 Gb/s z boku.

1. Odłącz akcesorium od drugiego portu USB-C. Zostaw tylko podłączony kabel do komputera.
2. Jeśli komputer jest podłączony do dolnego portu, przesuń kabel do bocznego portu 10 Gb/s i ponownie sprawdź listę urządzeń.

- Lenovo Legion Tab (TB320FC)

- [Schemat portów USB-C i ich priorytety w Lenovo Legion Tab](https://psref.lenovo.com/syspool/Sys/PDF/Lenovo_Tablets/Legion_Tab/Legion_Tab_Spec.pdf#page=1)

<a id="debugging-brand-meizu"></a>

#### Meizu

<a id="meizu-adb-permissions"></a>

##### Telefon z Flyme jest połączony, ale operacja zgłasza brak uprawnień

Najpierw sprawdź, czy w **Opcjach programistycznych** jest **Ochrona płatności Flyme**.

1. Jeśli ochrona płatności Flyme blokuje akcję, zanotuj bieżące ustawienie, a następnie tymczasowo je wyłącz. Ochrona płatności jest wstrzymana, gdy jest wyłączona.
2. Połącz się ponownie i ponów zablokowaną akcję. Gdy skończysz, przywróć oryginalne ustawienie.


<a id="debugging-brand-moaan"></a>

#### Moaan

<a id="moaan-inkpalm-plus-usb-apps-management"></a>

##### Tryb programisty jest włączony, ale nie ma przełącznika debugowania USB

Android 11, wersja systemu MAS_EPD305_L81B804_T44_V09.

1. Otwórz **Ustawienia → Zarządzanie aplikacjami** na e-czytniku i włącz tam **Debugowanie USB**.
2. Sprawdź, czy komputer widzi urządzenie. Jeśli nadal go nie ma, zobacz [Debugowanie USB przestaje działać](#usb-debugging).

- Moaan InkPalm Plus


<a id="debugging-brand-motorola"></a>

#### Motorola

<a id="motorola-edge-40-neo-wireless-port-missing"></a>

##### Po użyciu debugowania USB i ponownym uruchomieniu telefonu w debugowaniu bezprzewodowym widać tylko adres IP, bez portu

Android 15; telefon został ponownie uruchomiony po użyciu debugowania USB.

1. Na telefonie, który chcesz połączyć, otwórz **Opcje programistyczne**, wyłącz **Debugowanie bezprzewodowe** i włącz je ponownie.
2. Poczekaj, aż obie wartości pojawią się w obszarze **Adres IP i port**, a następnie podłącz ponownie w adb toolbox, używając nowego portu.

- motorola edge 40 neo

- [Instrukcja Androida 15 dla motorola edge 40 neo](https://help.motorola.com/hc/7144/15/global/en-us/index.html)

<a id="motorola-moto-secure-pairing-notification"></a>

##### Aplikacja w Bezpiecznym folderze nie wyświetla powiadomienia o parowaniu

Jeśli adb toolbox jest zainstalowany w **Bezpiecznym folderze** Moto Secure na Androidzie 13, 14 lub 16, sprawdź, czy folder ukrywa powiadomienia.

1. Można sparować, korzystając z kopii adb toolbox znajdującej się poza Bezpiecznym folderem.
2. Aby sparować wewnątrz folderu, odblokuj go i otwórz **Menedżer powiadomień** z jego menu. W nowszych wersjach najpierw otwórz **Więcej ustawień**. Zezwól na powiadomienia przed ponownym sparowaniem.

- [Powiadomienia Moto Secure na Androidzie 13](https://help.motorola.com/hc/3473/13/na/en-us/CG1542955260.html)
- [Powiadomienia Moto Secure na Androidzie 14](https://help.motorola.com/hc/5514/14/na/en-us/CG1542955260.html)
- [Powiadomienia Moto Secure na Androidzie 16](https://help.motorola.com/hc/3659/16/global/en-us/CG1542955260.html)

<a id="motorola-unplugged-pairing-notification"></a>

##### Brakuje powiadomienia o parowaniu, gdy funkcja Moto Unplugged jest włączona

Na Androidzie 14 i 16 Moto Unplugged ukrywa powiadomienia w panelu powiadomień.

1. Zakończ Moto Unplugged w Szybkich ustawieniach lub widżecie na ekranie głównym.
2. Otwórz ponownie adb toolbox i sparuj ponownie. Rozwiń obszar powiadomień i poszukaj powiadomienia o parowaniu.

- [Przewodnik po Moto Unplugged dla Androida 14](https://help.motorola.com/hc/5514/14/pdf/help-motorola-razr-2024-14-na-en-gb.pdf#page=66)
- [Przewodnik po Moto Unplugged dla Androida 16](https://help.motorola.com/hc/7178/16/global/es-us/CGT1811062324.html)

<a id="motorola-maximum-battery-saver"></a>

##### Po włączeniu oszczędzania baterii ikona adb toolbox staje się szara i znika powiadomienie o parowaniu

Android 16, włączona opcja **Maksymalne oszczędzanie baterii** (Maximum battery saver).

1. Otwórz Szybkie ustawienia, a następnie dotknij i przytrzymaj **Oszczędzanie baterii**. Przejdź na **Standardowy** lub tymczasowo wyłącz Oszczędzanie baterii.
2. Poczekaj, aż ikona adb toolbox powróci do normalnego stanu, a następnie otwórz aplikację i sparuj.

- [Maksymalne oszczędzanie baterii Motorola na Androidzie 16](https://help.motorola.com/hc/3657/16/global/en-us/CGjcb703131450.html)

##### Połączenie zrywa się tylko po wyłączeniu ekranu

Android 16.

1. Przejdź do **Ustawienia → Bateria → Optymalizacja trybu gotowości aplikacji** i wybierz adb toolbox.
2. Wyłącz automatyczną optymalizację tej aplikacji. Ustaw Standby sleep optimization (Optymalizacja uśpienia w trybie czuwania) na **Nie optymalizuj**, a następnie wyłącz ekran i spróbuj ponownie.

- moto g35 5G

- [Ustawienia optymalizacji trybu gotowości Moto G35 5G](https://help.motorola.com/hc/3535/16/global/en-us/CG2007980805.html)

<a id="debugging-brand-oneplus"></a>

#### OnePlus

<a id="oneplus-screen-sharing"></a>

##### Powiadomienie o parowaniu nie otworzy się podczas udostępniania ekranu

Model CPH2451 z systemem OxygenOS 15.0.0.203.

1. Zatrzymaj udostępnianie ekranu i sparuj ponownie. Jeśli nadal nie ma powiadomienia, zobacz [Kod parowania jest widoczny, ale nie ma powiadomienia](#pairing-notification-missing).

- OnePlus 11 5G


<a id="oneplus-11-offline-on-screen-lock"></a>

##### Debugowanie na krótko rozłącza się po zablokowaniu lub odblokowaniu ekranu

Android 16, połączenie przez stały port 5555.

1. Poczekaj, aż telefon wróci do trybu online, a następnie wznów poprzednią czynność.
2. Jeśli pozostanie w trybie offline, połącz się ponownie w adb toolbox.

- OnePlus 11 5G


<a id="oneplus-adb-permissions"></a>

##### Problemy z uprawnieniami ADB

OnePlus Nord CE5 (OxygenOS 16.0.0) jest połączony, ale operacja zgłasza brak uprawnień, albo na OnePlus 15 (ColorOS 16.0.8.301(CN01B60P01)) nie ma przełącznika **Monitorowanie uprawnień**.

1. Otwórz **Opcje programistyczne** i znajdź przełącznik opisany poniżej. Przed zmianą zanotuj, czy jest włączony, czy wyłączony.
2. Jeśli przełącznik nazywa się **Monitorowanie uprawnień**, wyłącz go. Jeśli nazywa się **Wyłącz monitorowanie uprawnień** lub **Wyłącz optymalizację systemu** (Disable system optimization), tymczasowo go włącz.
3. Połącz się ponownie w adb toolbox i ponów działanie. Gdy skończysz, przywróć oryginalne ustawienie przełącznika.


<a id="oneplus-12-file-transfer-no-adb"></a>

##### Przesyłanie plików działa, ale komputer nie może znaleźć urządzenia do debugowania USB

Telefon ma OxygenOS 15 (CPH2573_15.0.0.840(EX01V80P01)), a komputer Windows 10.

1. Jeśli w Opcjach programistycznych znajduje się opcja **Wyłącz monitorowanie uprawnień**, możesz ją tymczasowo włączyć. Uruchom ponownie telefon i jako tryb USB wybierz **Transfer plików**.
2. Sprawdź listę urządzeń. Po ponownej autoryzacji telefonu przywróć **Wyłącz monitorowanie uprawnień** do pierwotnego stanu i upewnij się, że połączenie nadal działa.

- OnePlus 12


<a id="debugging-brand-oppo"></a>

#### OPPO

<a id="oppo-phone-manager"></a>

##### Po optymalizacji w Menedżerze telefonu brakuje opcji programistycznych

1. Przejdź do **Ustawienia → Informacje o urządzeniu → Wersja** i dotknij **Numer kompilacji** siedem razy.
2. Wróć do **Opcji programistycznych** i sprawdź, czy **Debugowanie bezprzewodowe** jest włączone.

- [Przewodnik po opcjach programisty OPPO](https://support.oppo.com/en/answer/?aid=neu7554)

<a id="oppo-network-access"></a>

##### adb toolbox nie może połączyć się z innym urządzeniem, mimo że telefon jest połączony z siecią Wi-Fi

ColorOS 7 lub nowszy z ustawieniami dostępu do sieci dla poszczególnych aplikacji.

1. Przejdź do **Ustawienia → Sieć komórkowa** lub **Karta SIM i dane komórkowe**, a następnie poszukaj uprawnień sieciowych aplikacji w sekcji **Wykorzystanie danych**.
2. Znajdź adb toolbox i zezwól aplikacji na korzystanie z Wi-Fi. Jeśli nadal nie znajduje urządzenia, zobacz [ciągłe wyszukiwanie usługi parowania](#pairing-service-search).

- [Uprawnienia sieciowe aplikacji OPPO](https://support.oppo.com/en/answer/?aid=neu4380)

<a id="oppo-tcpip-expired"></a>

##### TCP/IP może przestać działać po rozłączeniu lub zgaszeniu ekranu

Na niektórych telefonach OPPO port TCP/IP może przestać działać po rozłączeniu lub zgaszeniu ekranu. Jeśli nie możesz się ponownie połączyć, włącz TCP/IP jeszcze raz.

1. Podłącz telefon do komputera kablem USB i włącz ponownie TCP/IP według poradnika [Włącz debugowanie bezprzewodowe za pomocą komputera](open-wireless-debugging.md).
2. Wróć do adb toolbox i połącz się ponownie z urządzeniem.


<a id="oppo-adb-permissions"></a>

##### Problemy z uprawnieniami ADB

Jeśli operacja zgłasza brak uprawnień, najpierw poszukaj **Monitorowania uprawnień** w **Opcjach programistycznych**.

1. Zanotuj, czy przełącznik jest włączony, czy wyłączony. Jeśli nazywa się **Monitorowanie uprawnień**, wyłącz go. Jeśli nazywa się **Wyłącz monitorowanie uprawnień**, włącz go.
2. Połącz się ponownie i ponów zablokowaną akcję. Gdy skończysz, przywróć oryginalne ustawienie.


<a id="debugging-brand-poco"></a>

#### POCO

<a id="poco-phone-manager"></a>

##### Opcje programistyczne znikają po skanowaniu telefonu w aplikacji zabezpieczającej

1. Otwórz **Informacje o telefonie** i kilka razy dotknij wersji systemu operacyjnego lub MIUI.
2. Przejdź do **Dodatkowe ustawienia → Opcje programistyczne** i sprawdź **Debugowanie USB**.
3. Skanowanie lub optymalizację w aplikacji **Bezpieczeństwo** uruchom dopiero po zakończeniu debugowania.

- [Opcje programistyczne znikają po optymalizacji w aplikacji Bezpieczeństwo](https://www.mi.com/global/support/faq/details/KA-168765/)

<a id="poco-notification-style"></a>

##### Parowanie nie udaje się natychmiast po wpisaniu kodu

Sprawdź, czy ustawienia powiadomień MIUI obejmują **Styl wyświetlania powiadomień**.

1. Otwórz **Zarządzanie powiadomieniami → Styl wyświetlania powiadomień** i wybierz **Styl natywny**.
2. Otwórz ponownie okno parowania i wprowadź nowy sześciocyfrowy kod w powiadomieniu o parowaniu.
3. Gdy w obszarze **Debugowanie bezprzewodowe → Sparowane urządzenia** pojawi się nowy wpis, połącz się w adb toolbox.


<a id="poco-adb-permissions"></a>

##### Telefon jest połączony, ale operacja zgłasza brak uprawnień

Najpierw sprawdź, czy w **Opcjach programistycznych** jest **Debugowanie USB (ustawienia zabezpieczeń)**.

1. Włącz **Debugowanie USB** i **Debugowanie USB (ustawienia zabezpieczeń)** w opcjach programisty.
2. Jeśli telefon poprosi o weryfikację konta lub karty SIM, postępuj zgodnie z instrukcjami.
3. Połącz się ponownie i spróbuj ponownie wykonać akcję. Android może nadal blokować dostęp do prywatnych plików innych aplikacji.


<a id="poco-miui-debugging-account"></a>

##### Przy włączaniu debugowania telefon prosi o zalogowanie lub włożenie karty SIM

Na niektórych telefonach z MIUI lub HyperOS ten komunikat pojawia się przy włączaniu opcji **Debugowanie USB (ustawienia zabezpieczeń)** lub **Instalacja przez USB**.

1. Telefon powinien pozostać połączony z internetem. Zgodnie z instrukcjami na ekranie zaloguj się na swoje konto Xiaomi lub sprawdź, czy telefon rozpoznał Twoją kartę SIM.
2. Wróć do **Opcji programistycznych** i ponownie włącz przełącznik. Jeśli nadal pojawia się komunikat o tymczasowym ograniczeniu, skontaktuj się z pomocą Xiaomi.

- [Ograniczenia karty SIM przy instalacji przez USB na Xiaomi](https://privacy.mi.com/security-pad-global/en_US/)

##### Naciśnięcia klawiszy wysłane z adb toolbox nie działają

Android 12 z **debugowaniem USB (ustawienia zabezpieczeń)** dostępnym w Opcjach programistycznych.

1. W Opcjach programistycznych włącz **Debugowanie USB** i **Debugowanie USB (ustawienia zabezpieczeń)**.
2. Jeśli system prosi o weryfikację konta lub karty SIM, najpierw wykonaj ją zgodnie z instrukcjami na telefonie.
3. Uruchom ponownie telefon, połącz się ponownie w adb toolbox i ponów wysłanie naciśnięcia klawisza.

- POCO F3

- [Oficjalne instrukcje konfiguracji debugowania urządzeń z Androidem](https://developer.android.com/studio/run/device#device-mirroring)

<a id="debugging-brand-realme"></a>

#### realme

<a id="realme-adb-permissions"></a>

##### Połączenie przez debugowanie bezprzewodowe działa, ale operacja nadal zgłasza brak uprawnień

Android 13 (realme UI 4.0); w Opcjach programistycznych jest dostępna opcja **Wyłącz monitorowanie uprawnień**.

1. W **Opcjach programistycznych** przewiń do sekcji **Aplikacje** i na jej dole włącz **Wyłącz monitorowanie uprawnień**.
2. Wróć do adb toolbox i ponów działanie. Gdy skończysz, przywróć oryginalne ustawienie.

- realme GT 2 Pro

- [Informacje o Androidzie 13 na realme GT 2 Pro](https://www.realme.com/in/realme-ui-4)

<a id="debugging-brand-redmagic"></a>

#### REDMAGIC

<a id="redmagic-9s-pro-usb-charging-only"></a>

##### Po aktualizacji USB tylko ładuje telefon i nie pyta o tryb połączenia

REDMAGICOS10.0.6MR1_EU, debugowanie USB jest włączone, ale urządzenie tylko się ładuje.

1. Zapisz swoją pracę. Wyłącz całkowicie telefon, a następnie naciśnij przycisk zasilania, aby go włączyć.
2. Jeśli problem się powtarza, sprawdź w sekcji **Aktualizacja systemu**, czy są dostępne aktualizacje.

- REDMAGIC 9S Pro (NX769J)

- [Oficjalne informacje o wydaniu REDMAGIC 9S Pro](https://help.redmagic.gg/hc/en-us/articles/54937952274969-REDMAGIC-9S-Pro)

<a id="debugging-brand-redmi"></a>

#### Redmi

<a id="redmi-k90-screen-off"></a>

##### Po wyłączeniu ekranu urządzenia nie można znaleźć, a po wybudzeniu znów jest widoczne

HyperOS OS4.0.5 (Android 16).

1. Wybudź telefon, który chcesz podłączyć i sprawdź aktualny adres IP oraz port połączenia na głównym ekranie **Debugowanie bezprzewodowe**.
2. Jeśli urządzenie jest nadal sparowane, wprowadź ten adres i port w adb toolbox i podłącz ponownie.

- REDMI K90


<a id="redmi-scheduled-power"></a>

##### Zaplanowane wyłączenie telefonu przerywa debugowanie

Jeśli połączenie zrywa się codziennie o tej samej porze, sprawdź, czy telefon jest ustawiony na wyłączanie zgodnie z harmonogramem.

1. Przejdź do **Ustawienia → Bateria → Dodatkowe funkcje → Zaplanuj włączanie/wyłączanie** i sprawdź czas wyłączenia.
2. Przesuń zaplanowane wyłączenie telefonu na czas po debugowaniu. Jeśli telefon już się wyłączył, włącz go i odblokuj. Sprawdź **Debugowanie bezprzewodowe** i połącz się ponownie.

- REDMI Note 13 Pro 5G

- [Rozwiązywanie problemów z automatycznym włączaniem i wyłączaniem REDMI Note 13 Pro 5G](https://www.mi.com/global/support/faq/details/KA-569519/)

##### Naciśnięcia klawiszy wysłane z adb toolbox nie działają

Android 12 z **debugowaniem USB (ustawienia zabezpieczeń)** dostępnym w Opcjach programistycznych.

1. W Opcjach programistycznych włącz **Debugowanie USB** i **Debugowanie USB (ustawienia zabezpieczeń)**.
2. Jeśli system prosi o weryfikację konta lub karty SIM, najpierw wykonaj ją zgodnie z instrukcjami na telefonie.
3. Uruchom ponownie telefon, połącz się ponownie w adb toolbox i ponów wysłanie naciśnięcia klawisza.

- Redmi K40

- [Oficjalne instrukcje konfiguracji debugowania urządzeń z Androidem](https://developer.android.com/studio/run/device#device-mirroring)

<a id="redmi-miui-debugging-account"></a>

##### Przy włączaniu debugowania telefon prosi o zalogowanie lub włożenie karty SIM

Na niektórych telefonach z MIUI lub HyperOS ten komunikat pojawia się przy włączaniu opcji **Debugowanie USB (ustawienia zabezpieczeń)** lub **Instalacja przez USB**.

1. Telefon powinien pozostać połączony z internetem. Zgodnie z instrukcjami na ekranie zaloguj się na swoje konto Xiaomi lub sprawdź, czy telefon rozpoznał Twoją kartę SIM.
2. Wróć do **Opcji programistycznych** i ponownie włącz przełącznik. Jeśli nadal pojawia się komunikat o tymczasowym ograniczeniu, skontaktuj się z pomocą Xiaomi.

- [Ograniczenia karty SIM przy instalacji przez USB na Xiaomi](https://privacy.mi.com/security-pad-global/en_US/)

<a id="debugging-brand-samsung"></a>

#### Samsung

<a id="samsung-knox-debugging"></a>

##### Opcje programistyczne w ogóle się nie otwierają

Telefon Samsung zarządzany przez organizację i wyposażony w system Android 11 lub nowszy.

1. Poproś administratora o sprawdzenie, czy Knox Guard wyłączył debugowanie ADB i tryb programisty.

- [Zasady debugowania Samsung Knox Guard](https://docs.samsungknox.com/admin/knox-guard/how-to-guides/manage-devices/block-and-unblock-adb-command-and-developer-mode/)

<a id="samsung-auto-blocker"></a>

##### Po włączeniu funkcji Automatyczna blokada debugowanie nie działa

One UI 6.0 lub nowszy. Na Galaxy S23 Ultra sprawdź funkcję Automatyczna blokada, jeśli oba przełączniki debugowania są wyszarzone.

1. Otwórz **Ustawienia → Bezpieczeństwo i prywatność → Automatyczna blokada** i sprawdź, czy funkcja jest włączona.
2. Najpierw upewnij się, że to Twoje urządzenie i że otaczające je urządzenia oraz sieć są zaufane. Wtedy tymczasowo wyłącz funkcję **Automatyczna blokada**. Wróć do **Opcji programistycznych** i włącz potrzebne debugowanie. Po zakończeniu ponownie włącz ochronę.
3. Jeśli debugowanie najpierw działało, a po chwili znów zostało zablokowane, sprawdź opcję **Włącz automatycznie**. W One UI 8.5 lub nowszym funkcja Automatyczna blokada włącza się ponownie po około 30 minutach, gdy ta opcja jest włączona.
4. Jeśli urządzeniem zarządza szkoła lub firma i nie możesz zmienić tego przełącznika, poproś administratora o sprawdzenie ustawień funkcji Automatyczna blokada.

- [Modele i wersje One UI](https://www.samsung.com/us/support/answer/ANS10001639/)
- [Ogłoszenie o aktualizacji One UI i obsługiwane modele](https://news.samsung.com/us/samsungs-one-ui-8-expands-more-galaxy-devices/)
- [Automatyczna blokada i ograniczenia USB](https://www.samsung.com/us/support/answer/ANS10003636/)
- [Automatyczna blokada na urządzeniach Samsung: ponowne włączenie po 30 minutach](https://galaxystore.samsung.com/detail/com.samsung.android.rampart?langCd=ko)
- [Zasady funkcji Automatyczna blokada na urządzeniach Samsung zarządzanych przez organizację](https://docs.samsungknox.com/admin/knox-platform-for-enterprise/knox-service-plugin/release-notes/26-08/#configure-auto-blocker)

<a id="samsung-pairing-notifications"></a>

##### Telefon wyświetla kod parowania, ale powiadomienie nie ma pola do wprowadzania danych

1. Przejdź do **Ustawienia → Powiadomienia → Ustawienia zaawansowane** i włącz **Zarządzaj kategoriami powiadomień dla każdej aplikacji**.
2. Przejdź do **Ustawienia → Aplikacje → adb toolbox → Powiadomienia → Kategorie powiadomień** i włącz **Wykrywanie parowania bezprzewodowego**. Sparuj ponownie. Jeśli powiadomienia nadal nie ma, zobacz [Kod parowania jest widoczny, ale nie ma powiadomienia](#pairing-notification-missing).

- [Ustawienia kategorii powiadomień Samsung](https://www.samsung.com/us/support/answer/ANS10002521/)

<a id="samsung-secure-folder-notifications"></a>

##### adb toolbox w Bezpiecznym folderze nie wyświetla powiadomienia o parowaniu

adb toolbox jest zainstalowany w **Bezpiecznym folderze** Samsunga.

1. Przejdź do **Bezpieczny folder → Więcej opcji → Ustawienia → Powiadomienia → Powiadomienia aplikacji** i sprawdź, czy powiadomienia są dozwolone dla adb toolbox.
2. Jeśli powiadomienia znikają dopiero po zablokowaniu folderu, odblokuj go, otwórz znajdujący się w nim adb toolbox i sparuj ponownie.

- [Rozwiązywanie problemów z powiadomieniami z bezpiecznego folderu Samsung](https://www.samsung.com/us/support/troubleshoot/TSG10007275/)

<a id="samsung-dnd-notifications"></a>

##### Tryb Nie przeszkadzać ukrywa powiadomienie parowania w panelu

Opcja **Nie przeszkadzać** jest ustawiona na **Ukryj wszystko** lub ukrywa powiadomienia z panelu.

1. Dotknij i przytrzymaj **Nie przeszkadzać** w Szybkich ustawieniach, a następnie otwórz **Dozwolone w trybie Nie przeszkadzać → Powiadomienia aplikacji**.
2. Dodaj adb toolbox do aplikacji, które mogą wyświetlać powiadomienia, a następnie rozpocznij parowanie.

- [Ustawienia powiadomień w trybie Nie przeszkadzać na urządzeniach Samsung](https://www.samsung.com/us/support/answer/ANS10002889/)

<a id="samsung-deep-sleep"></a>

##### Wyszukiwanie w adb toolbox zatrzymuje się po przejściu do Ustawień

1. Przejdź do **Ustawienia → Bateria → Limity użycia w tle → Aplikacje głęboko usypiające**.
2. Jeśli adb toolbox jest na liście, usuń go z niej i otwórz aplikację, aby sparować ponownie. Jeśli nadal nie znajduje urządzenia, zobacz [ciągłe wyszukiwanie usługi parowania](#pairing-service-search).

- [Ustawienia głęboko uśpionych aplikacji na Samsungu](https://www.samsung.com/ca/support/mobile-devices/galaxy-phone-sleeping-apps/)

<a id="samsung-auto-restart"></a>

##### Telefon sam uruchamia się ponownie podczas bezczynności i przerywa debugowanie

Jeśli telefon sam się uruchamia ponownie, sprawdź w sekcji **Pielęgnacja urządzenia**, czy włączono **Uruchom ponownie w razie potrzeby** lub **Uruchom ponownie zgodnie z harmonogramem**.

1. Otwórz **Ustawienia → Pielęgnacja urządzenia → Automatyczna optymalizacja → Automatyczny restart**.
2. Tymczasowo wyłącz opcję **Uruchom ponownie w razie potrzeby** podczas debugowania lub przesuń zaplanowane ponowne uruchomienie na później.
3. Jeśli telefon został już zrestartowany, odblokuj go, sprawdź **Debugowanie bezprzewodowe** i podłącz ponownie.

- [Przewodnik po automatycznej optymalizacji i ponownym uruchomieniu Samsunga](https://www.samsung.com/us/support/answer/ANS10001374/)

<a id="galaxy-s21-fe-pin-unlock-adb-disconnects"></a>

##### Debugowanie rozłącza się po wprowadzeniu kodu PIN blokady ekranu

Android 16, połączenie przez USB lub stały port w sieci Wi-Fi.

1. Odblokuj telefon i poczekaj na ekran główny, zanim ponownie połączysz się w adb toolbox.
2. Gdy urządzenie powróci do trybu online, wznów poprzednią czynność.

- Samsung Galaxy S21 FE 5G (SM-G990B)

- [Modele Samsunga Galaxy S21 FE i instrukcja obsługi Androida 16](https://www.samsung.com/ie/support/model/SM-G990BLVDEUA/)

<a id="samsung-maintenance-mode"></a>

##### W trybie konserwacji nie widać Twoich aplikacji lub plików

One UI 5 lub nowszy.

1. Po naprawie właściciel może przejść do **Ustawienia → Pielęgnacja urządzenia → Tryb konserwacji**, wybrać wyjście i ponowne uruchomienie oraz zweryfikować swoją tożsamość.
2. Po ponownym uruchomieniu wróć na swoje konto. Następnie otwórz adb toolbox, aby zobaczyć dotychczasowe aplikacje lub pliki.

- [Przewodnik po trybie konserwacji Samsung](https://www.samsung.com/us/support/answer/ANS10003675/)

<a id="samsung-dual-messenger-downloaded-files"></a>

##### W adb toolbox brakuje plików zapisanych przez drugą kopię aplikacji do przesyłania wiadomości

W Galaxy Note10+ z systemem Android 11 pliki pobrane za pomocą **Dual Messenger** są przechowywane osobno.

1. W telefonie przejdź do **Moje pliki → Pamięć wewnętrzna → DualApp → DCIM** i otwórz folder aplikacji do przesyłania wiadomości.
2. Jeśli aplikacja **Moje pliki** pozwala je kopiować lub udostępniać, zapisz je w zwykłym folderze na koncie właściciela, na przykład **Download**. Następnie wróć do adb toolbox i sprawdź pliki.

- Samsung Galaxy Note10+

- [Funkcja Dual Messenger na Samsungu](https://www.samsung.com/us/support/answer/ANS10001650/)

<a id="samsung-knox-screen-capture"></a>

##### W kilku aplikacjach na urządzeniu Samsung zarządzanym w pracy lub szkole nie działają zrzuty ekranu

Android 8 lub nowszy; urządzenie jest zarządzane przez Knox Manage, a administrator wyłączył uprawnienie do robienia zrzutów ekranu.

1. Otwórz kilka zwykłych ekranów na telefonie lub w profilu służbowym i wypróbuj wbudowaną w telefon funkcję robienia zrzutów ekranu.
2. Jeśli telefon wyświetla komunikat, że administrator ogranicza możliwość wykonywania zrzutów ekranu, poproś administratora o sprawdzenie ustawienia przechwytywania ekranu w aplikacji Knox Manage.

- [Ustawienia przechwytywania ekranu w Samsung Knox Manage](https://docs.samsungknox.com/admin/knox-manage/new-console/references/android-policies/)

<a id="galaxy-s20-adb-restarts-on-usb"></a>

##### Debugowanie rozłącza się po podłączeniu USB lub zmianie trybu USB

W Galaxy S20 (One UI 5.1, Android 13) może się to zdarzyć podczas łączenia z komputerem. W Galaxy S23 (One UI 9, Android 17) może się to zdarzyć po przełączeniu USB na **Transfer plików**.

1. Poczekaj, aż telefon ponownie pojawi się na liście urządzeń.
2. Połącz się ponownie przed wznowieniem wykonywanych czynności.

- Samsung Galaxy S20
- Samsung Galaxy S23

- [Informacje o wersji Samsung One UI 9](https://www.samsung.com/in/support/mobile-devices/one-ui-software-update/)

<a id="samsung-dex-station"></a>

##### DeX wyłącza się po podłączeniu telefonu na stacji DeX Station do komputera w celu debugowania

Na telefonie działa DeX w stacji dokującej DeX Station.

1. Aby nadal korzystać z DeX, podłącz telefon i urządzenie, z którego debugujesz, do tej samej zaufanej sieci.
2. Jeśli telefon obsługuje debugowanie bezprzewodowe, kontynuuj przez Wi-Fi.

- [Debugowanie z użyciem Samsung DeX Station](https://developer.samsung.com/samsung-dex/testing.html)

<a id="samsung-one-ui-7-locked-usb"></a>

##### Po godzinie od zablokowania telefonu USB służy tylko do ładowania

One UI 7 z włączoną opcją **Blokuj połączenia USB po zablokowaniu**. Ustawienie ogranicza nowe połączenia USB po godzinie od zablokowania telefonu.

1. Gdy system poprosi o odblokowanie telefonu i ponowne połączenie, najpierw odblokuj telefon.
2. Podłącz ponownie komputer i sprawdź, czy debugowanie USB znów działa.

- [Ograniczenia USB Samsung One UI 7 po zablokowaniu](https://www.samsung.com/us/support/troubleshoot/TSG10005233/)

<a id="debugging-brand-sharp"></a>

#### Sharp

##### Po włączeniu oszczędzania energii nie można znaleźć usługi parowania

Włączone jest ustawienie oszczędzania energii **長エネスイッチ**.

1. Tymczasowo wyłącz **長エネスイッチ** i pozostań w tej samej sieci Wi-Fi.
2. Wróć do adb toolbox i sparuj ponownie.

- AQUOS sense8

- [Ustawienia oszczędzania energii AQUOS sense8](https://sharpmobile.zendesk.com/hc/ja/articles/24727176637081)

<a id="debugging-brand-sonim"></a>

#### Sonim

<a id="sonim-usb-power-saving"></a>

##### Telefon wyłącza się po pewnym czasie od wyjęcia ze stacji ładującej

Android 14 z ustawioną opcją **Oszczędzanie energii USB**, która wyłącza telefon po odłączeniu zasilania zewnętrznego.

1. Włącz i odblokuj telefon. W **Ustawienia → Bateria** znajdź USB Power Saving (Oszczędzanie energii USB).
2. Sprawdź ustawienie Automatic power OFF, czyli automatycznego wyłączania po odłączeniu zasilania. Jeśli ustawiono je samodzielnie, możesz wydłużyć czas oczekiwania lub je wyłączyć. Następnie połącz się ponownie w adb toolbox.

- Sonim XP Pro
- Sonim XP Pro Thermal

- [Oszczędzanie energii USB w Sonim XP Pro](https://sonimtech.com/hubfs/Sonim/phones__xp-pro/SonimXPPro_UG_ATT_v2.0_20260408_EN_FINAL.pdf#page=47)
- [Przewodnik oszczędzania energii USB w Sonim XP Pro Thermal](https://sonimtech.com/hubfs/Sonim/phones__xp-pro-thermal/SonimXPProThermal_UG_ATT_v2.02_20260701_EN_FINAL-1.pdf)

<a id="debugging-brand-sony"></a>

#### Sony

##### Gdy STAMINA jest włączona, po przejściu do Ustawień nie można znaleźć usługi parowania

Najpierw sprawdź, czy STAMINA jest włączona i czy system pozwala osobno ustawić zużycie energii w tle dla poszczególnych aplikacji.

1. Przejdź do **Ustawienia → Aplikacje → adb toolbox → Użycie baterii aplikacji**.
2. Włącz **Zezwól na użycie w tle**, wybierz **Bez ograniczeń**, a następnie wróć do adb toolbox, aby sparować.

- [Ustawienia Sony STAMINA](https://helpguide.sony.net/mobile/xperia-1m7/v1/en/contents/stamina_mode.html)
- [Ustawienia zużycia baterii aplikacji Sony](https://helpguide.sony.net/mobile/xperia-1m6/v1/en/contents/stamina_mode.html)

<a id="sony-usb-purpose"></a>

##### Po podłączeniu USB pojawia się okno wyboru trybu

1. Zachowaj bieżący tryb i zamknij okno dialogowe.
2. Jeśli pojawi się komunikat **Zezwalać na debugowanie USB?**, przed zezwoleniem sprawdź, czy dotyczy to Twojego komputera.
3. Na komputerze sprawdź, czy telefon nadal jest na liście urządzeń.

- [Instrukcja połączenia USB telefonu Xperia](https://www.sony.com/electronics/support/articles/SX187901)

<a id="debugging-brand-tcl"></a>

#### TCL

<a id="tcl-flip-go-developer-options-svn"></a>

##### Nie ma numeru kompilacji, a naciśnięcie klawisza potwierdzenia nie otwiera opcji programisty

Android 11 z **SVN** wymienionym w **Informacjach o oprogramowaniu**.

1. Przejdź do **Ustawienia → Informacje o telefonie → Informacje o oprogramowaniu** i zaznacz **SVN**.
2. Naciskaj lewy klawisz funkcyjny pod ekranem, aż pojawi się komunikat o włączeniu trybu programisty. Wróć do Ustawień i sprawdź, czy pojawiły się **Opcje programistyczne**.

- TCL FLIP Go (4058W)

- [Oficjalne modele i wsparcie TCL FLIP Go](https://support.tcl.com/repairsreplacements-flip/tcl-flip-go-eol-service-and-support)

<a id="debugging-brand-unihertz"></a>

#### Unihertz

##### Wyszukiwanie usługi parowania zatrzymuje się po wyłączeniu ekranu

Jelly 2 (Android 11) lub Jelly Star (Android 13). Jeśli zmiana optymalizacji baterii nie pomogła, sprawdź dwa poniższe ustawienia.

1. Przejdź do **Ustawienia → DuraSpeed** i pozwól adb toolbox działać w tle.
2. W **Ustawienia → Inteligentna pomoc → App blocker** sprawdź, czy adb toolbox nie jest blokowany. Następnie sparuj ponownie.

- [Działanie aplikacji w tle w Androidzie 11](https://www.unihertz.com/products/jelly-2)
- [Działanie aplikacji w tle w Androidzie 13](https://www.unihertz.com/products/jelly-star)

<a id="debugging-brand-vivo"></a>

#### vivo

<a id="vivo-background-wifi-debugging"></a>

##### Wyszukiwanie zatrzymuje się po przejściu do Ustawień lub wyłączeniu ekranu

OriginOS z ustawieniem zarządzania energią w tle w obszarze Bateria.

1. Jeśli zatrzymuje się tylko wyszukiwanie w adb toolbox, otwórz **Ustawienia → Bateria → Zarządzanie energią w tle**, wybierz adb toolbox i włącz **Zezwalaj na wysokie zużycie energii w tle**.
2. Jeśli po włączeniu opcji **Tryb uśpienia** rozłącza się również Wi-Fi, tymczasowo wyłącz tę opcję w **Ustawienia → Bateria**. Gdy telefon znów połączy się z Wi-Fi, połącz urządzenie ponownie w adb toolbox.

- [Zużycie energii w tle i dostęp do sieci na urządzeniach vivo](https://kefu.vivo.com.cn/robot/imgmsgData/4ec81ca5ab19401687347b14173c9608/index_1.html?t=1)
- [Rozwiązywanie problemów z Wi-Fi w trybie uśpienia na vivo](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-network-assistant-switching"></a>

##### Debugowanie zostaje przerwane, gdy telefon przełącza się na mobilną transmisję danych

OriginOS z włączoną funkcją **Automatyczne przełączanie sieci danych** w **Asystencie sieciowym**.

1. Przejdź do **Ustawienia → WLAN → Asystent sieci** i tymczasowo wyłącz **Automatyczne przełączanie sieci danych**. Dołącz ponownie do oryginalnej sieci Wi-Fi i połącz się ponownie w adb toolbox.

- [Rozwiązywanie problemów z automatyczną zmianą sieci na vivo](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-secure-input-screenshot"></a>

##### Zrzut strony wpisywania hasła jest czarny

OriginOS 4 (Android 14) z włączonym **Bezpiecznym wprowadzaniem** lub ochroną przed zrzutami i nagrywaniem ekranu.

1. Wpisz hasło w telefonie. Zrób zrzut ekranu po opuszczeniu ekranu hasła.

- vivo S18

- [Specyfikacje systemu vivo S18](https://www.vivo.com.cn/vivo/param/s18)

<a id="vivo-usb-simulated-touch"></a>

##### Dotknięcia wysyłane przez USB nie działają

Niektóre telefony z OriginOS lub Funtouch OS mają w **Opcjach programistycznych** ustawienie symulowania dotknięć przez USB.

1. Włącz **Symulowane dotknięcia USB** w **Opcjach programistycznych** i ponów próbę.
2. Gdy skończysz, przywróć oryginalne ustawienie.


<a id="debugging-brand-xiaomi"></a>

#### Xiaomi

<a id="xiaomi-phone-manager"></a>

##### Opcje programistyczne znikają po skanowaniu telefonu w aplikacji zabezpieczającej

1. Otwórz **Informacje o telefonie** i kilka razy dotknij wersji systemu operacyjnego lub MIUI.
2. Przejdź do **Dodatkowe ustawienia → Opcje programistyczne** i sprawdź **Debugowanie USB**.
3. Skanowanie lub optymalizację w aplikacji **Bezpieczeństwo** uruchom dopiero po zakończeniu debugowania.

- [Modele i wersje systemu](https://www.mi.com/global/product/xiaomi-14t/specs/)
- [Funkcje aplikacji Xiaomi Security](https://www.mi.com/global/support/faq/details/KA-507670/)
- [Opcje programistyczne są ukryte po optymalizacji](https://www.mi.com/global/support/faq/details/KA-168765/)
- [Znajdź Opcje programistyczne](https://www.mi.com/global/support/faq/details/KA-503361/)

<a id="xiaomi-notification-style"></a>

##### Parowanie nie udaje się natychmiast po wpisaniu kodu

Sprawdź, czy ustawienia powiadomień MIUI obejmują **Styl wyświetlania powiadomień**.

1. Otwórz **Zarządzanie powiadomieniami → Styl wyświetlania powiadomień** i wybierz **Styl natywny**.
2. Otwórz ponownie okno parowania i wprowadź nowy sześciocyfrowy kod w powiadomieniu o parowaniu.
3. Gdy w obszarze **Debugowanie bezprzewodowe → Sparowane urządzenia** pojawi się nowy wpis, połącz się w adb toolbox.


<a id="xiaomi-network-switching"></a>

##### Debugowanie rozłącza się po automatycznej zmianie sieci przez telefon

Jeśli telefon zmienił sieć w chwili rozłączenia, sprawdź, czy w ustawieniach jest **Przełączanie sieci**.

1. Otwórz **Ustawienia → Wi-Fi → Przyspieszenie sieci** i znajdź **Przełączanie sieci**.
2. Tymczasowo wyłącz **Przełączanie sieci** i ponownie połącz się z zaufanym Wi-Fi używanym do debugowania. Jeśli debugowanie nadal się nie łączy, zobacz [zmianę Wi-Fi lub ponowne uruchomienie telefonu](#adb-reconnect-after-network).

- [Przewodnik po przełączaniu sieci Xiaomi](https://www.mi.com/uk/support/faq/details/KA-639845/)

##### Naciśnięcia klawiszy wysłane z adb toolbox nie działają

Android 12 z **debugowaniem USB (ustawienia zabezpieczeń)** dostępnym w Opcjach programistycznych.

1. W Opcjach programistycznych włącz **Debugowanie USB** i **Debugowanie USB (ustawienia zabezpieczeń)**.
2. Jeśli system prosi o weryfikację konta lub karty SIM, najpierw wykonaj ją zgodnie z instrukcjami na telefonie.
3. Uruchom ponownie telefon, połącz się ponownie w adb toolbox i ponów wysłanie naciśnięcia klawisza.

- Mi 11X

- [Oficjalne instrukcje konfiguracji debugowania urządzeń z Androidem](https://developer.android.com/studio/run/device#device-mirroring)

<a id="xiaomi-adb-permissions"></a>

##### Telefon jest połączony, ale operacja zgłasza brak uprawnień

Najpierw sprawdź, czy w **Opcjach programistycznych** jest **Debugowanie USB (ustawienia zabezpieczeń)**.

1. Włącz **Debugowanie USB** i **Debugowanie USB (ustawienia zabezpieczeń)** w opcjach programisty.
2. Jeśli telefon poprosi o weryfikację konta lub karty SIM, postępuj zgodnie z instrukcjami.
3. Połącz się ponownie i spróbuj ponownie wykonać akcję. Android może nadal blokować dostęp do prywatnych plików innych aplikacji.
4. Jeśli symulowane naciśnięcia klawiszy nadal nie działają, uruchom ponownie telefon. Po ponownym połączeniu sprawdź, czy klawisze reagują.


<a id="miui-debugging-sim-account"></a>

##### Przy włączaniu debugowania telefon prosi o zalogowanie lub włożenie karty SIM

Na niektórych telefonach z MIUI lub HyperOS ten komunikat pojawia się przy włączaniu opcji **Debugowanie USB (ustawienia zabezpieczeń)** lub **Instalacja przez USB**.

1. Telefon powinien pozostać połączony z internetem. Zgodnie z instrukcjami na ekranie zaloguj się na swoje konto Xiaomi lub sprawdź, czy telefon rozpoznał Twoją kartę SIM.
2. Wróć do **Opcji programistycznych** i ponownie włącz przełącznik. Jeśli nadal pojawia się komunikat o tymczasowym ograniczeniu, skontaktuj się z pomocą Xiaomi.

- [Ograniczenia karty SIM przy instalacji przez USB na Xiaomi](https://privacy.mi.com/security-pad-global/en_US/)

<a id="xiaomi-dual-apps"></a>

##### Zamiast drugiej kopii aplikacji otwiera się oryginalna aplikacja

MIUI lub HyperOS z włączoną opcją **Podwójne aplikacje**.

1. Na ekranie głównym telefonu dotknij ikony aplikacji z plakietką Podwójne aplikacje.
2. Zanim przejdziesz dalej, sprawdź, czy jesteś zalogowany na konto, którego oczekujesz w drugiej kopii.

- [Funkcja Podwójne aplikacje na Xiaomi](https://www.mi.com/global/support/faq/details/KA-484739/)
- [Uruchamianie aplikacji dla określonego użytkownika w Androidzie](https://developer.android.com/work/managed-profiles)

<a id="xiaomi-usb-install"></a>

##### ADB jest połączone, ale instalacja APK przez USB jest blokowana

MIUI ma osobny przełącznik **Instaluj przez USB** w **Opcjach programistycznych**, a instalacja zgłasza INSTALL_FAILED_USER_RESTRICTED.

1. Upewnij się, że ufasz źródłu pliku APK. Odblokuj telefon i poszukaj monitu instalacyjnego oczekującego na potwierdzenie.
2. Jeśli opcja **Instaluj przez USB** jest wyłączona, włącz ją i spróbuj ponownie. Możesz także zainstalować aplikację z oryginalnego sklepu.
3. Jeśli włączenie opcji **Instaluj przez USB** powoduje wyświetlenie monitu o zalogowanie się lub weryfikację karty SIM, zobacz [Telefon prosi o zalogowanie się lub włożenie karty SIM](#miui-debugging-sim-account).

- [Ograniczenia instalacji przez USB na urządzeniach Xiaomi](https://privacy.mi.com/security-pad-global/en_US/)

<a id="choose-debugging-system"></a>

### Wybierz system operacyjny

<a id="debugging-system-calyxos"></a>

#### CalyxOS

<a id="calyxos-firewall-wireless-debugging"></a>

##### Zapora blokuje połączenie bezprzewodowe

Jeśli wcześniej ograniczono adb toolbox dostęp do Wi-Fi lub sieci w tle w **Zaporze sieciowej** (Firewall), sprawdź to ustawienie.

1. Otwórz zaporę sieciową CalyxOS, zezwól adb toolbox na korzystanie z bieżącej sieci i ponownie sparuj.

- [Zezwól aplikacji na dostęp do sieci w zaporze CalyxOS](https://calyxos.org/docs/guide/getting-started/#datura-firewall-guide)

<a id="calyxos-locked-usb-debugging"></a>

##### Debugowanie USB nie rozpocznie się, gdy telefon jest zablokowany

Przy domyślnych ustawieniach USB zablokowanie telefonu ogranicza dostęp nowo podłączanych urządzeń USB. Jeśli zablokowany Fairphone 5 nadal pozwala na podłączenie nowych urządzeń USB, możesz zaktualizować CalyxOS do wersji 6.4.1 lub nowszej.

1. Odblokuj telefon, a następnie podłącz go ponownie do komputera.
2. Jeśli po odblokowaniu telefon nadal tylko się ładuje, otwórz **Ustawienia → Bezpieczeństwo i prywatność → Ogranicz USB** i sprawdź, czy połączenia USB są zawsze blokowane. Jeśli są dozwolone, ale nie pojawia się monit, zobacz [Brak komunikatu „Zezwolić na debugowanie USB?”](#usb-authorization-missing).

- [Domyślne ograniczenia USB CalyxOS](https://calyxos.org/docs/guide/faq/#why-is-my-usb-device-not-working)
- [Ograniczenia połączenia USB Fairphone 5](https://calyxos.org/news/2025/02/20/usb-restriction-fp5-security/)

<a id="debugging-system-grapheneos"></a>

#### GrapheneOS

<a id="grapheneos-wireless-debugging-tile"></a>

##### Zniknęło szybkie ustawienie debugowania bezprzewodowego

Kafelek może zniknąć po aktualizacji ze starszej wersji do Androida 17.

1. Przejdź do **Ustawienia → System → Opcje programistyczne** i włącz **Debugowanie bezprzewodowe**.

- [Ustawienia debugowania bezprzewodowego systemu Android](https://developer.android.com/tools/adb#wireless)

<a id="grapheneos-network-permission"></a>

##### adb toolbox nie może znaleźć urządzenia po wyłączeniu uprawnień sieciowych

Bez pozwolenia **Sieć** adb toolbox nie może połączyć się z Twoim telefonem nawet poprzez adres lokalny.

1. W informacjach o aplikacji adb toolbox włącz uprawnienie **Sieć** i sparuj ponownie. Jeśli nadal nie można znaleźć urządzenia, zobacz [ciągłe wyszukiwanie usługi parowania](#pairing-service-search).

- [Pozwolenie sieciowe GrapheneOS](https://grapheneos.org/features#network-permission-toggle)

<a id="grapheneos-usb-charging-only"></a>

##### Po odblokowaniu telefonu USB nadal służy tylko do ładowania

Sprawdź, czy **Port USB-C** jest ustawiony na **Tylko ładowanie**.

1. Przejdź do **Ustawienia → Bezpieczeństwo → Ochrona przed exploitami → Port USB-C** i sprawdź tryb.
2. W przypadku debugowania USB wybierz ustawienie domyślne **Tylko ładowanie po zablokowaniu**. Odblokuj telefon przed podłączeniem go do własnego komputera. Jeśli nie pojawi się monit, zobacz [Brak komunikatu „Zezwolić na debugowanie USB?”](#usb-authorization-missing).

- [Ustawienia portu USB-C GrapheneOS](https://grapheneos.org/faq#file-transfer)

<a id="adyen-payment-terminal-no-adb"></a>

<a id="clover-station-sandbox-wifi-adb"></a>

<a id="epson-moverio-bo-ic400-wifi-channels"></a>

<a id="firefly-adb-over-network"></a>

<a id="pixel-watch-only-24ghz-wifi"></a>

<a id="htc-vive-focus-kiosk-usb-debugging"></a>

<a id="magic-leap-2-wireless-adb"></a>

<a id="meta-quest-2-horizon-26-wifi"></a>

<a id="meta-quest-v63-wireless-authorization-black-screen"></a>

<a id="meta-quest-adb-cloud-backup"></a>

<a id="oneplus-watch-power-saver-adb"></a>

<a id="pax-production-terminal-no-adb"></a>

<a id="philips-10bdl4551t-network-adb-disabled"></a>

<a id="prodvx-adb-over-tcp"></a>

<a id="raspberry-pi-konstakang-network-adb"></a>

<a id="realwear-fort-ari-adb-disabled"></a>

<a id="galaxy-watch-tizen-no-adb"></a>

<a id="galaxy-watch-bluetooth-debugging"></a>

<a id="sony-xperia-sailfish-os-debugging"></a>

<a id="viture-pro-neckband-wireless-prompt"></a>

<a id="wizarpos-q2-production-no-adb"></a>

<a id="zebra-et401-wireless-debugging-switches"></a>

<a id="zebra-device-guardian-lifeguard-adb-install"></a>

<a id="zebra-ehs-config-adb-file-access"></a>

<a id="wireless-pairing"></a>

## Problemy z parowaniem bezprzewodowym


<a id="android-kiosk-pairing-notifications"></a>

<a id="phone-manager-recovery"></a>

<a id="android-17-debugging-status"></a>

<a id="wireless-setting-missing"></a>

### Brakuje debugowania bezprzewodowego

1. Połączenie za pomocą kodu parowania wymaga Androida 11 lub nowszego. Sprawdź wersję w **Ustawienia → Informacje o telefonie**, a następnie znajdź **Debugowanie bezprzewodowe** w **Opcjach programistycznych**.
2. Jeśli telefon ma włączony tylko hotspot lub jest podłączony wyłącznie kablem Ethernet, najpierw połącz go z zaufaną siecią Wi-Fi. Jeśli widzisz przełącznik, ale nie możesz go użyć, zobacz [wyszarzony lub niedostępny przełącznik debugowania](#debugging-switch-blocked).
3. Jeśli Twój telefon nie ma tego przełącznika, możesz [włączyć debugowanie bezprzewodowe z komputera](open-wireless-debugging.md).

- [Przewodnik debugowania bezprzewodowego systemu Android](https://developer.android.com/tools/adb#wireless)

<a id="wifi-randomized-mac"></a>

<a id="openwrt-wpa3-wifi-join-failure"></a>

<a id="wireless-debugging-ipv4-address"></a>

<a id="wireless-discovery-multicast-filter"></a>

<a id="pairing-service-search"></a>

### Ciągłe wyszukiwanie usługi parowania

1. Na urządzeniu, z którym chcesz się połączyć, otwórz **Sparuj urządzenie za pomocą kodu parowania** i pozostaw otwarte okno dialogowe. Na telefonie z uruchomionym adb toolbox otwórz Ustawienia i zezwól aplikacji na działanie w tle. W systemie Android 17 lub nowszym dotknij **Zezwól**, jeśli system Android poprosi o dostęp do sieci lokalnej. Jeśli wcześniej odmówiłeś dostępu, włącz go w **Uprawnieniach** aplikacji w Ustawieniach.
2. Przy łączeniu innego urządzenia połącz oba z tą samą zaufaną siecią Wi-Fi. Jeśli sieć gościnna blokuje połączenia między urządzeniami, wybierz inną sieć.
3. Jeśli na telefonie jest już zapis parowania, zobacz [urządzenie sparowane, które się nie łączy](#adb-paired-no-connection).

- [Przewodnik debugowania bezprzewodowego systemu Android](https://developer.android.com/tools/adb#wireless)
- [Uprawnienia sieci lokalnej Androida](https://developer.android.com/privacy-and-security/local-network-permission)
- [Izolacja klientów w routerze](https://www.asus.com/us/support/faq/1044821/)

<a id="android-focus-mode-pairing-notification"></a>

<a id="pairing-screen-sharing"></a>

<a id="pairing-notification-missing"></a>

### Kod parowania jest widoczny, ale nie ma powiadomienia

1. Odblokuj telefon i rozwiń panel powiadomień, aby znaleźć powiadomienie o parowaniu z adb toolbox. Gdy włączona jest funkcja **Ograniczanie powiadomień** (Notification cooldown), powiadomienie może być widoczne tylko w panelu.
2. W systemie Android 13 lub nowszym przejdź do **Ustawienia → Aplikacje → adb toolbox → Powiadomienia** i zezwól na powiadomienia, a następnie sparuj ponownie.
3. Jeśli właśnie zatrzymano adb toolbox, otwórz go ponownie. Jeśli aplikacja jest zainstalowana w przestrzeni prywatnej lub profilu służbowym, najpierw odblokuj tę przestrzeń lub wznów profil, a następnie otwórz aplikację. Jeśli podczas udostępniania ekranu treść powiadomień jest ukryta, zakończ udostępnianie i sparuj ponownie.

- [Uprawnienia do powiadomień w Androidzie 13](https://developer.android.com/develop/ui/compose/notifications/notification-permission)
- [Udostępnianie ekranu Androida 15](https://developer.android.com/about/versions/15/behavior-changes-all)

<a id="wireless-pairing-no-split-screen"></a>

<a id="pairing-code-fails"></a>

### Kod parowania wygasł lub parowanie nie udaje się zaraz po jego wpisaniu

1. Wróć na ekran **Debugowanie bezprzewodowe** i ponownie otwórz okno z kodem parowania.
2. Pozostaw otwarte okno z kodem parowania. Przy parowaniu własnego telefonu przez powiadomienie wpisz w nim nowy sześciocyfrowy kod. Jeśli nie widzisz powiadomienia, zobacz [Kod parowania jest widoczny, ale nie ma powiadomienia](#pairing-notification-missing). Przy łączeniu innego urządzenia zaktualizuj kod i port parowania w formularzu adb toolbox.
3. Jeśli okno dialogowe parowania zamknie się po wyjściu z Ustawień, otwórz je ponownie i postępuj zgodnie z instrukcjami dla [twojego własnego telefonu](local-connection.md#section-2) lub [innego urządzenia](remote-connection.md#section-2).

- [Instrukcje parowania bezprzewodowego Androida](https://developer.android.com/tools/adb#wireless)

<a id="reconnect-adb"></a>

## Przywracanie połączenia po rozłączeniu


<a id="adb-background-disconnect"></a>

### Urządzenie rozłącza się, gdy ekran się blokuje lub aplikacja przechodzi w tło

1. Odblokuj telefon i sprawdź, czy jest połączony z Wi-Fi oraz czy **Debugowanie bezprzewodowe** jest włączone. Następnie połącz się ponownie.
2. Jeśli rozłączy się zaraz po opuszczeniu adb toolbox, zezwól aplikacji na działanie w tle w ustawieniach baterii.


<a id="android-find-hub-lost-network-restricted"></a>

<a id="android-advanced-protection-wifi-autoconnect"></a>

<a id="adb-reconnect-after-network"></a>

### Zmieniłeś sieć Wi-Fi lub uruchomiłeś ponownie telefon

1. Na urządzeniu korzystającym z wbudowanego debugowania bezprzewodowego systemu Android odblokuj urządzenie i podłącz je do sieci Wi-Fi. Otwórz **Debugowanie bezprzewodowe** i połącz się ponownie, korzystając z pokazanego teraz adresu IP i portu połączenia.
2. Jeśli łączysz inne urządzenie przez stały port 5555, po zmianie Wi-Fi sprawdź jego aktualny adres IP. Po ponownym uruchomieniu zwykle trzeba ponownie włączyć stały port. Jeśli włączono go przez parowanie z powiadomienia, wykonaj [kroki przywracania połączenia własnego telefonu](local-connection.md#tcpip-reconnect). Jeśli użyto komputera, wykonaj [kroki ponownego włączenia za pomocą komputera](open-wireless-debugging.md#after-restart).

- [Rozwiązywanie problemów z debugowaniem bezprzewodowym Androida](https://developer.android.com/tools/adb#wireless)

<a id="adb-paired-no-connection"></a>

### Urządzenie jest sparowane, ale nie można się połączyć

1. Jeśli zapis parowania nadal jest dostępny, użyj aktualnego adresu IP i portu połączenia z ekranu **Debugowanie bezprzewodowe**. Przy łączeniu własnego telefonu wykonaj [kroki ponownego połączenia lokalnego](local-connection.md#connection-check), a przy łączeniu innego urządzenia [kroki ponownego połączenia zdalnego](remote-connection.md#already-paired).
2. Jeśli nie możesz się połączyć tylko przy włączonym VPN, sprawdź, czy VPN pozwala na dostęp do sieci lokalnej.
3. Sparuj ponownie, jeśli pojawia się brak autoryzacji lub nie ma starego zapisu parowania. Jeśli właśnie wyczyszczono dane adb toolbox, najpierw usuń stary zapis parowania na telefonie, który chcesz połączyć, a dopiero potem sparuj ponownie.

- [Rozwiązywanie problemów z debugowaniem bezprzewodowym Androida](https://developer.android.com/tools/adb#wireless)

<a id="clover-sandbox-app-market-signature"></a>

<a id="oppo-find-x8-ultra-pm-grant-denied"></a>

<a id="milesight-ds7610-32-bit-apps"></a>

<a id="pico-media-volume-command"></a>

<a id="intune-usb-debugging-compliance"></a>

<a id="wear-os-watch-face-format"></a>

<a id="apk-missing-required-library"></a>

<a id="apk-missing-component-exported"></a>

<a id="apk-platform-shared-uid-allowlist"></a>

<a id="apk-signature-scheme-v2"></a>

<a id="apk-duplicate-permission"></a>

<a id="apk-conflicting-provider"></a>

<a id="apk-test-only"></a>

<a id="android-16kb-app-compatibility"></a>

<a id="android-logcat-old-messages"></a>

<a id="grapheneos-dmesg-permission"></a>

<a id="android-screenrecord-external-display"></a>

<a id="android-input-external-display"></a>

<a id="android-screenrecord-audio-duration"></a>

<a id="wear-os-screenrecord"></a>

<a id="pm-grant-permission-type"></a>

<a id="adb-permissions"></a>

## Problemy z uprawnieniami ADB


<a id="family-link-developer-options"></a>

<a id="debugging-switch-blocked"></a>

### Przełącznik debugowania jest wyszarzony lub nie daje się włączyć

1. Jeśli telefon działa na koncie gościa lub innego użytkownika, najpierw wróć na konto właściciela i dopiero wtedy otwórz **Opcje programistyczne**.
2. Jeśli urządzeniem zarządza rodzic, szkoła lub firma, zapytaj rodzica lub administratora, czy dozwolone jest debugowanie.

- [Zasady zarządzania urządzeniami z Androidem](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)
- [Ustawienia Family Link dla urządzeń z Androidem](https://support.google.com/families/answer/18753591)

<a id="app-requires-debugging-disabled"></a>

<a id="android-archived-app-unavailable"></a>

<a id="android-wait-for-debugger"></a>

<a id="android-work-profile-adb-restriction"></a>

<a id="adb-text-input-characters"></a>

<a id="android-protected-package-management"></a>

<a id="adb-operation-denied"></a>

### Urządzenie jest połączone, ale operacja nadal zgłasza brak uprawnień

1. Jeśli problem dotyczy tylko aplikacji z ikoną teczki, zapytaj administratora, czy profil do pracy umożliwia debugowanie.
2. Jeśli nie możesz wyłączyć lub odinstalować aplikacji systemowej, poszukaj przycisku **Wyłącz** lub **Odinstaluj** w menu **Ustawienia → Aplikacje** na telefonie. W przypadku problemów z plikami lub zrzutami ekranu zobacz [Niektórych plików nie można odczytać lub zrzuty ekranu są czarne](#adb-files-and-screenshots).
3. Jeśli liczby działają, ale chińskie znaki lub emoji nie, przełącz się z powrotem na **Tryb wprowadzania tekstu (domyślny)** w adb toolbox i wprowadź tekst ponownie.

- [Zasady debugowania profilu służbowego w Androidzie](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)

<a id="fat32-target-file-size-limit"></a>

<a id="android-protected-window-capture"></a>

<a id="adb-files-and-screenshots"></a>

### Niektórych plików nie można odczytać lub zrzuty ekranu są czarne

1. Jeśli telefon właśnie się uruchomił ponownie, odblokuj go raz przed dostępem do pamięci współdzielonej. Jeśli pliki należą do innego użytkownika lub profilu służbowego, otwórz oryginalną aplikację na koncie tego użytkownika lub w tym profilu i skorzystaj z dozwolonego przez system udostępniania lub eksportu. Zmiana użytkownika nie daje ADB automatycznie dostępu do jego plików.
2. W systemie Android 11 lub nowszym strona **Pliki lokalne** w adb toolbox nie może otworzyć folderu `Android/data` innej aplikacji. Wyeksportuj pliki z oryginalnej aplikacji, jeśli ich potrzebujesz.
3. Jeśli zrzut jest czarny, wróć do ekranu głównego telefonu i zrób kolejny zrzut. Jeśli tam działa, wróć do poprzedniej aplikacji i sprawdź, czy można udostępnić lub wyeksportować potrzebną treść.

- [Ograniczenia zrzutów ekranu Androida dla bezpiecznych okien](https://developer.android.com/reference/android/view/WindowManager.LayoutParams#FLAG_SECURE)
- [Ograniczenia dostępu do pamięci innych użytkowników w Androidzie](https://source.android.com/docs/devices/admin/multi-user-testing#device-paths)

<a id="apk-insufficient-target-storage"></a>

<a id="adb-apk-installation"></a>

### Nie można zainstalować lub zaktualizować aplikacji z pliku APK

1. Znajdź poniżej kod błędu wyświetlany przez adb toolbox. Jeśli na telefonie pojawi się prośba o potwierdzenie instalacji, najpierw sprawdź nazwę aplikacji i źródło pliku APK.

<a id="apk-signature-mismatch"></a>

#### Podpisy się nie zgadzają

- `INSTALL_FAILED_UPDATE_INCOMPATIBLE`

Plik APK ma inny podpis niż zainstalowana aplikacja. Zaktualizuj za pośrednictwem oryginalnego sklepu z aplikacjami lub poproś wydawcę o plik APK z pasującym podpisem. Jeśli musisz najpierw odinstalować, wykonaj kopię zapasową danych aplikacji, zanim to zrobisz.

<a id="apk-minimum-android-version"></a>

<a id="apk-android-version"></a>

#### Niekompatybilna wersja Androida

- `INSTALL_FAILED_OLDER_SDK`
- `INSTALL_FAILED_DEPRECATED_SDK_VERSION`

OLDER_SDK oznacza, że pakiet instalacyjny wymaga nowszego Androida. Użyj wersji aplikacji zgodnej z systemem na telefonie. DEPRECATED_SDK_VERSION oznacza, że system zablokował aplikację przeznaczoną dla starszego Androida. Pobierz nowszą wersję od wydawcy aplikacji.

<a id="apk-missing-split"></a>

#### Niekompletny pakiet instalacyjny

- `INSTALL_FAILED_MISSING_SPLIT`

Aplikacja składa się z kilku plików instalacyjnych i któregoś brakuje. Zainstaluj ją z oryginalnego sklepu albo poproś wydawcę o pełny pakiet instalacyjny.

<a id="apk-version-downgrade"></a>

#### Starszy plik APK nie może zastąpić zainstalowanej wersji

- `INSTALL_FAILED_VERSION_DOWNGRADE`

Plik APK jest starszy niż wersja na Twoim telefonie. Pobierz tę samą wersję lub nowszą.

<a id="apk-verification-failed"></a>

#### Weryfikacja instalacji nie powiodła się

- `INSTALL_FAILED_VERIFICATION_FAILURE`

Pakiet instalacyjny nie przeszedł weryfikacji systemu. Przeczytaj komunikat na telefonie, a następnie pobierz pakiet z oryginalnego sklepu z aplikacjami lub od wydawcy.

<a id="apk-install-confirmation-cancelled"></a>

#### Instalacja została odrzucona

- `INSTALL_FAILED_ABORTED: User rejected permissions`

Telefon odrzucił żądanie instalacji. Odblokuj i spróbuj ponownie. Po wyświetleniu monitu sprawdź nazwę aplikacji przed potwierdzeniem.

- [Zasady aktualizacji aplikacji na Androida](https://developer.android.com/google/play/app-updates)
- [Minimalna wersja Androida wymagana przez aplikację](https://developer.android.com/guide/topics/manifest/uses-sdk-element)
- [Ograniczenia Androida 14 dla starszych aplikacji](https://developer.android.com/about/versions/14/behavior-changes-all#minimum-target-api-level)
- [Ograniczenia instalacji dzielonych pakietów Android App Bundle](https://developer.android.com/guide/app-bundle#other_considerations)
- [Ochrona Google Play](https://support.google.com/googleplay/answer/2812853)

<a id="advantech-dlt-v73a-adb-at-boot"></a>

<a id="amazon-signage-stick-cms-debugging"></a>

<a id="cipherlab-communication-cradle-adb"></a>

<a id="clover-flex-3-usb-c-orientation"></a>

<a id="datalogic-memor-windows-driver"></a>

<a id="denso-wave-bhtsetting-usb-debugging"></a>

<a id="elo-backpack-5-dedicated-adb-port"></a>

<a id="elo-android-7-usb-device-mode"></a>

<a id="epson-moverio-controller-usb-in-use"></a>

<a id="firefly-px30-connect-to-pc"></a>

<a id="frameo-beta-program-adb-access"></a>

<a id="friendlyelec-nanopi-usb-debugging-reboot"></a>

<a id="honor-600-super-usb-adb-interface"></a>

<a id="honeywell-ct40-display-dock"></a>

<a id="htc-vive-focus-3-usb-compatibility"></a>

<a id="huawei-matebook-e-go-usb-adb-stalls"></a>

<a id="ingenico-axium-dev-mode-no-developer-options"></a>

<a id="khadas-vim4-recovery-ota"></a>

<a id="lenovo-thinkreality-vrx-developer-mode"></a>

<a id="meta-quest-developer-mode"></a>

<a id="meta-quest-vr-app-usb-detection"></a>

<a id="newland-nquire-350-otg-adb"></a>

<a id="nook-glowlight-4-plus-debug-password"></a>

<a id="orange-pi-3b-otg-device-mode"></a>

<a id="panasonic-toughbook-usb-type-c-adb"></a>

<a id="pico-legacy-headset-2d-debugging"></a>

<a id="poynt-v2-dock-usb-debugging"></a>

<a id="radxa-rock-4d-usb-otg"></a>

<a id="rokid-glasses-magnetic-debug-cable"></a>

<a id="sonim-scout-usb-debugging"></a>

<a id="sunmi-payment-usb-debugging"></a>

<a id="supernote-chauvet-sideloading"></a>

<a id="vuzix-connected-devices-allow-adb"></a>

<a id="xreal-beam-pro-glasses-usb-port"></a>

<a id="zebra-ehs-usb-debugging"></a>

<a id="zebra-ws50-ehs-privileged-settings"></a>

<a id="zebra-mx-usb-file-transfer-no-adb"></a>

<a id="zebra-et40-et45-usb-dock"></a>

<a id="zebra-tc22-tc27-charge-only-cradle"></a>

<a id="hexnode-kiosk-usb-authorization"></a>

<a id="grapheneos-android17-sideload-update"></a>

<a id="usb-debugging"></a>

## Debugowanie USB przestaje działać


<a id="usb-authorization-missing"></a>

### Brak komunikatu „Zezwolić na debugowanie USB?”

1. Odblokuj telefon i sprawdź, czy **Debugowanie USB** jest włączone w **Opcjach programistycznych**. Wcześniej autoryzowany komputer może nie wywołać ponownie komunikatu. Jeśli na liście Open Wireless Debugging na komputerze widzisz **Ready** (gotowe), możesz kontynuować.
2. Odłącz od telefonu wszystkie akcesoria USB, takie jak dysk flash lub klawiatura. Jeśli Twój telefon jest zarządzany w pracy lub szkole, a przełącznik jest wyszarzony, zapytaj administratora, czy dozwolony jest transfer danych USB.


<a id="usb-locked-charge-only"></a>

### Po zablokowaniu telefonu USB służy tylko do ładowania

1. Odblokuj telefon i sprawdź, czy komputer go widzi.


<a id="usb-mode-disconnect"></a>

### Połączenie zostaje zerwane po zmianie trybu USB

1. Odblokuj telefon i przywróć tryb USB używany przed zerwaniem połączenia.
2. Gdy pojawi się komunikat autoryzacji, sprawdź, czy dotyczy Twojego komputera, i dotknij **Zezwól**. Jeśli komunikat się nie pojawia, zobacz [Brak komunikatu „Zezwolić na debugowanie USB?”](#usb-authorization-missing).


<a id="aurzen-boom-air-debugging-toggle-stale"></a>

Zobacz [kroki rozwiązywania problemów w poradniku łączenia telewizora](android-tv.md#aurzen-boom-air-debugging-toggle-stale).

<a id="samsung-older-adb-detection"></a>

Zobacz [kroki rozwiązywania problemów w poradniku połączenia za pomocą komputera](open-wireless-debugging.md#samsung-older-adb-detection).

<a id="tcl-google-tv-debug-port-unavailable"></a>

Zobacz [kroki rozwiązywania problemów w poradniku łączenia telewizora](android-tv.md#tcl-google-tv-debug-port-unavailable).

<a id="chromebook-144-develop-android-apps-missing"></a>

Zobacz [kroki rozwiązywania problemów w poradniku połączenia za pomocą komputera](open-wireless-debugging.md#chromebook-144-develop-android-apps-missing).

<a id="managed-chromebook-adb"></a>

Zobacz [kroki rozwiązywania problemów w poradniku połączenia za pomocą komputera](open-wireless-debugging.md#managed-chromebook-adb).

<a id="waydroid-default-bridge-adb"></a>

Zobacz [kroki rozwiązywania problemów w poradniku połączenia za pomocą komputera](open-wireless-debugging.md#waydroid-default-bridge-adb).

<a id="chromebook-usb-debugging-port"></a>

Zobacz [kroki rozwiązywania problemów w poradniku połączenia za pomocą komputera](open-wireless-debugging.md#chromebook-usb-debugging-port).

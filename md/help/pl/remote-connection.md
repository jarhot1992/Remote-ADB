<a id="tutorial-remote-connection"></a>

# Podłącz inny telefon lub tablet

Połącz inny telefon lub tablet z Androidem przez Wi-Fi w adb toolbox. Przy pierwszym połączeniu odczytaj kod parowania i porty na tamtym urządzeniu. Jeśli poprzednie parowanie nadal jest ważne, możesz od razu połączyć się ponownie.

[README](../../../README.md) · [Centrum pomocy](README.md) · [Często zadawane pytania](FAQ.md) · [Poradniki](tutorials.md) · [Languages](../README.md)

## Spis treści poradnika

- [Zanim zaczniesz](#preparation-title)
- [Włącz debugowanie bezprzewodowe w systemie Android 11 lub nowszym](#section-1)
- [Wprowadź szczegóły parowania i połącz się](#section-2)
  - [Podłącz ponownie urządzenie, które zostało już sparowane](#already-paired)
- [Włącz debugowanie bezprzewodowe z komputera (Android 5.0 lub nowszy)](#section-3)
- [Potwierdź połączenie](#connection-check)

Najpierw włącz debugowanie na telefonie lub tablecie z Androidem, z którym chcesz się połączyć. Na swoim telefonie połącz się z nim przez Wi-Fi w adb toolbox. Gdy drugie urządzenie wyświetli **Połączono**, otwórz menu koła zębatego obok niego i wybierz **Wybierz urządzenie**.

Jeśli drugie urządzenie ma **Debugowanie bezprzewodowe**, [połącz się za pomocą kodu parowania](#section-1). Jeśli brakuje przełącznika lub chcesz użyć komputera, zobacz [Włącz debugowanie bezprzewodowe za pomocą komputera](open-wireless-debugging.md).

<a id="preparation-title"></a>

## Zanim zaczniesz

- Połącz oba urządzenia z tą samą siecią Wi-Fi. Sieci gościnne mogą blokować połączenia między urządzeniami.
- Na drugim urządzeniu otwórz **Ustawienia → Informacje o telefonie** lub **Informacje o tablecie**, aby sprawdzić wersję Androida. Sprawdź, czy ma **Debugowanie bezprzewodowe**.

Ustawienia mogą wyglądać inaczej w zależności od wersji Androida. Użyj adresu IP, portów i kodu parowania wyświetlonych na urządzeniu, z którym się łączysz.

<a id="section-1"></a>

## Włącz debugowanie bezprzewodowe w systemie Android 11 lub nowszym

1. Na drugim telefonie lub tablecie otwórz Ustawienia, a następnie **Informacje o telefonie** lub **Informacje o tablecie**.

   ![W telefonie, z którym chcesz się połączyć, otwórz Informacje o telefonie.](../assets/tutorials/t1.webp)

   W telefonie, z którym chcesz się połączyć, otwórz Informacje o telefonie.

2. Stuknij kilkakrotnie **Numer kompilacji**, aż Android włączy Opcje programistyczne.

   ![Kliknij kilka razy Numer kompilacji.](../assets/tutorials/t2.webp)

   Kliknij kilka razy Numer kompilacji.

3. Wróć do Ustawień i otwórz **Opcje programistyczne**. Jeśli ich nie widzisz, wyszukaj tę nazwę w Ustawieniach.

   ![Otwórz Developer options (Opcje programistyczne).](../assets/tutorials/t3.webp)

   Otwórz Developer options (Opcje programistyczne).

4. Otwórz **Debugowanie bezprzewodowe**. Włącz także **Debugowanie USB**, jeśli telefon Cię o to poprosi.

   ![Debugowanie USB i debugowanie bezprzewodowe znajdują się w opcjach programisty.](../assets/tutorials/t4.webp)

   Debugowanie USB i debugowanie bezprzewodowe znajdują się w opcjach programisty.

5. Włącz debugowanie bezprzewodowe i zanotuj adres IP oraz port połączenia z jego głównego ekranu.

   ![Pole IP address & Port pokazuje adres IP i port połączenia. Wpisz je w danych połączenia.](../assets/tutorials/t5.webp)

   Pole IP address & Port pokazuje adres IP i port połączenia. Wpisz je w danych połączenia.


<a id="section-2"></a>

## Wprowadź szczegóły parowania i połącz się


### Pierwsze parowanie lub poprzednie parowanie już nie działa

1. Na drugim telefonie lub tablecie dotknij **Sparuj urządzenie za pomocą kodu parowania**. Zanotuj port i kod parowania i pozostaw otwarte okno dialogowe.

2. Na własnym telefonie otwórz adb toolbox, przejdź na ekran **Urządzenia** i dotknij **Dodaj nowe urządzenie**.

3. Wybierz **Połączenie zdalne** i **Metoda uniwersalna**, a następnie dotknij **Kontynuuj**.

4. Włącz **Kod parowania** i wyłącz **Włącz TCP/IP 5555 (zalecane)**. Użyj portu połączenia, który właśnie zanotowałeś.

5. W adb toolbox na swoim telefonie wprowadź adres IP drugiego urządzenia i **Port połączenia** z jego ekranu **Debugowanie bezprzewodowe**. Następnie wprowadź **Port parowania** i sześciocyfrowy kod z okna dialogowego parowania. Podczas wypełniania formularza na telefonie pozostaw otwarte okno dialogowe na drugim urządzeniu.

   ![Użyj portu połączenia z głównego ekranu debugowania bezprzewodowego i portu parowania z okna dialogowego parowania.](../assets/tutorials/t9.webp)

   Użyj portu połączenia z głównego ekranu debugowania bezprzewodowego i portu parowania z okna dialogowego parowania.

6. Na swoim telefonie dotknij **Sparuj**. Gdy zobaczysz **Urządzenie sparowane. Możesz teraz się połączyć.**, dotknij **Połącz** na tej samej stronie.

   Jeśli parowanie nie powiedzie się, [otwórz ponownie okno parowania, aby uzyskać nowy kod](device-debugging-restrictions.md#pairing-code-fails).

7. Wróć na ekran **Urządzenia** i sprawdź, czy drugie urządzenie wyświetla **Połączono**. Jeśli widoczny jest tylko status sparowania, zobacz [jak ponownie podłączyć sparowane urządzenie](device-debugging-restrictions.md#adb-paired-no-connection).


<a id="already-paired"></a>

### Podłącz ponownie urządzenie, które zostało już sparowane

1. Na drugim telefonie lub tablecie otwórz główny ekran **Debugowanie bezprzewodowe** i sprawdź aktualny adres IP oraz port połączenia.

2. W adb toolbox wybierz **Dodaj nowe urządzenie → Połączenie zdalne → Metoda uniwersalna → Kontynuuj**.

3. Pozostaw włączoną opcję **Kod parowania** i wyłącz **Włącz TCP/IP 5555 (zalecane)**. Wprowadź adres IP i port połączenia. Nie musisz ponownie wpisywać kodu parowania.

4. Dotknij **Połącz**. Jeśli pojawi się brak autoryzacji, najpierw wykonaj [kroki autoryzacji ADB](FAQ.md#faq-unauthorized-device), a potem sparuj ponownie.


- Jeśli którekolwiek urządzenie zmieniło sieć Wi-Fi lub drugie urządzenie uruchomiło się ponownie, połącz się ponownie przy użyciu [bieżącego adresu i portu](device-debugging-restrictions.md#adb-reconnect-after-network).
- Jeśli urządzenie zgłasza brak autoryzacji, zobacz [co zrobić z nieautoryzowanym urządzeniem](FAQ.md#faq-unauthorized-device).

<a id="section-3"></a>

## Włącz debugowanie bezprzewodowe z komputera (Android 5.0 lub nowszy)

1. Sposób z komputerem działa także na telefonach z Androidem 11 lub nowszym, które obsługują ADB. Przygotuj kabel USB do przesyłania danych i zgodnie z [poradnikiem włączania debugowania bezprzewodowego](open-wireless-debugging.md) pobierz aplikację komputerową, zezwól na debugowanie i je włącz. Następnie wróć do adb toolbox, aby się połączyć. Nie musisz osobno instalować ADB ani wpisywać poleceń.


[Poradniki](open-wireless-debugging.md)


<a id="connection-check"></a>

## Potwierdź połączenie

1. Na ekranie **Urządzenia** znajdź właśnie podłączony telefon lub tablet.
2. Stuknij koło zębate obok jego nazwy, a następnie stuknij **Wybierz urządzenie**. Poczekaj na **Urządzenie wybrane** przed otwarciem narzędzia.
3. Otwórz **Terminal** i w sekcji **Lista urządzeń** dotknij karty terminala z nazwą tego urządzenia. Jeśli jego terminal jest już otwarty, przejdź do jego karty. Wpisz `pwd` i wyślij polecenie. Ścieżka folderu, także samo `/`, oznacza, że terminal urządzenia odpowiada.
4. Jeśli polecenie nic nie zwróci, zobacz [co zrobić, gdy polecenia ADB nie działają](FAQ.md#faq-command-not-working).
5. Aby obejrzeć film z innego urządzenia, [znajdź go w Plikach urządzenia i odtwórz w przeglądarce](FAQ.md#faq-photos-and-videos) bez wcześniejszego pobierania.

### Jeśli nie możesz się połączyć

#### Urządzenie nie łączy się po ponownym włączeniu debugowania bezprzewodowego

1. Sprawdź ponownie port połączenia na głównym ekranie **Debugowanie bezprzewodowe** — mógł się zmienić.
2. Wpisz aktualny port połączenia w adb toolbox i dotknij **Połącz**. Jeśli autoryzacja parowania nadal jest ważna, nie musisz parować ponownie.

#### Połączenie bezprzewodowe skonfigurowane przez komputer przestaje działać po ponownym uruchomieniu telefonu

1. Ponownie podłącz telefon do komputera za pomocą kabla USB do transmisji danych.
2. Na komputerze ponownie otwórz [Open Wireless Debugging](open-wireless-debugging.md#run-tool). Zezwól na debugowanie na telefonie, wybierz ten telefon w aplikacji komputerowej i kliknij **Enable wireless debugging**.

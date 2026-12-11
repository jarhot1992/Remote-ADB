<a id="tutorial-local-connection"></a>

# Podłącz własny telefon

Na telefonie z Androidem 11 lub nowszym, który obsługuje debugowanie bezprzewodowe, możesz przeprowadzić parowanie bezpośrednio na tym telefonie. Dowiedz się, jak wpisać kod w powiadomieniu, połączyć i wybrać urządzenie oraz połączyć je ponownie po rozłączeniu.

[README](../../../README.md) · [Centrum pomocy](README.md) · [Często zadawane pytania](FAQ.md) · [Poradniki](tutorials.md) · [Languages](../README.md)

## Spis treści poradnika

- [Zanim zaczniesz](#preparation-title)
- [Włącz debugowanie bezprzewodowe](#section-1)
- [Wprowadź kod parowania](#section-2)
- [Opcjonalnie: podczas parowania użyj stałego portu](#tcpip-on-pairing)
- [Opcjonalnie: ustaw stały port na połączonym urządzeniu](#tcpip-connected-device)
- [Jak przywrócić połączenie po ponownym uruchomieniu](#tcpip-reconnect)
- [Potwierdź połączenie](#connection-check)

Jeśli Twój telefon działa z systemem Android 11 lub nowszym i ma przełącznik **Debugowanie bezprzewodowe**, możesz go sparować i połączyć bezpośrednio na tym telefonie. Gdy na ekranie **Urządzenia** w adb toolbox zobaczysz przy nim **Połączono**, wybierz go, aby otworzyć narzędzie lub uruchomić polecenie.

Jeśli brakuje tego przełącznika lub chcesz użyć komputera, wykonaj kroki w poradniku [Włącz debugowanie bezprzewodowe z komputera](open-wireless-debugging.md). Jeśli chcesz zachować stały port połączenia, sprawdź poniższe ustawienia.

<a id="preparation-title"></a>

## Zanim zaczniesz

- Telefon musi mieć Androida 11 lub nowszego i funkcję **Debugowanie bezprzewodowe**.
- Połącz telefon z siecią Wi-Fi.
- Zezwól na powiadomienia z adb toolbox, aby móc wprowadzić kod parowania w obszarze powiadomień.

Ustawienia mogą wyglądać inaczej w zależności od wersji Androida. Użyj adresu IP, portów i kodu parowania wyświetlonych na urządzeniu, z którym się łączysz.

<a id="section-1"></a>

## Włącz debugowanie bezprzewodowe

1. W ustawieniach telefonu otwórz **Informacje o telefonie**.

   ![Znajdź Informacje o telefonie w Ustawieniach.](../assets/tutorials/t1.webp)

   Znajdź Informacje o telefonie w Ustawieniach.

2. Stukaj wielokrotnie w **Numer kompilacji**, aż system Android wyświetli komunikat, że opcje programistyczne są włączone.

   ![Dotykaj wielokrotnie zaznaczonego na zdjęciu pola Build number, czyli numeru kompilacji.](../assets/tutorials/t2.webp)

   Dotykaj wielokrotnie zaznaczonego na zdjęciu pola Build number, czyli numeru kompilacji.

3. Wróć do Ustawień i otwórz **System → Opcje programistyczne**. Na niektórych telefonach ta opcja jest w innym miejscu. Jeśli nie znajdziesz jej w sekcji **System**, wyszukaj w Ustawieniach „Opcje programistyczne”.

   ![Otwórz Developer options (Opcje programistyczne).](../assets/tutorials/t3.webp)

   Otwórz Developer options (Opcje programistyczne).

4. Jeśli telefon poprosi o włączenie opcji **Debugowanie USB** lub **Zezwalaj na debugowanie ADB w trybie tylko ładowania**, najpierw ją włącz. Następnie przejdź do kolejnego kroku i włącz debugowanie bezprzewodowe.

   ![Znajdź przełącznik debugowania USB w ustawieniach debugowania.](../assets/tutorials/t4.webp)

   Znajdź przełącznik debugowania USB w ustawieniach debugowania.

5. Otwórz **Debugowanie bezprzewodowe** i włącz je.

   ![Włącz Wireless debugging (Debugowanie bezprzewodowe).](../assets/tutorials/t5.webp)

   Włącz Wireless debugging (Debugowanie bezprzewodowe).


<a id="section-2"></a>

## Wprowadź kod parowania

1. W adb toolbox otwórz **Urządzenia** i dotknij **Dodaj nowe urządzenie**.

2. Wybierz **Połączenie lokalne** i **Shizuku**, a następnie dotknij **Kontynuuj**.

3. Dotknij **Połącz** na ekranie konfiguracji. Opcja **Włącz TCP/IP 5555 (zalecane)** jest domyślnie włączona. Po udanym sparowaniu i połączeniu aplikacja spróbuje ustawić stały port 5555.

4. Jeśli aplikacja poprosi o dostęp do sieci lokalnej, dotknij **Zezwól na dostęp** i zatwierdź komunikat Androida. Konfiguracja zostanie wznowiona po powrocie do adb toolbox. Nie musisz ponownie dotykać **Połącz**.

5. Jeśli adb toolbox wyświetli **Zezwól na powiadomienia**, dotknij **Dobrze**. W komunikacie Androida dotknij **Zezwól**, a następnie ponownie dotknij **Połącz** na ekranie konfiguracji.

6. W instrukcji parowania dotknij **Dobrze**, aby przejść do ustawień debugowania bezprzewodowego telefonu.

7. Kliknij **Sparuj urządzenie za pomocą kodu parowania** i pozostaw otwarte okno dialogowe.

   ![Sześciocyfrowa liczba w oknie dialogowym to kod parowania.](../assets/tutorials/t6.webp)

   Sześciocyfrowa liczba w oknie dialogowym to kod parowania.

8. Rozwiń panel powiadomień, a następnie powiadomienie **Parowanie bezprzewodowe** z adb toolbox. Dotknij **Wprowadź kod parowania**, wpisz widoczny przed chwilą sześciocyfrowy kod i dotknij ikony wysyłania.

   Jeśli nie widzisz powiadomienia, wykonaj kroki w sekcji [Kod parowania jest widoczny, ale nie ma powiadomienia](device-debugging-restrictions.md#pairing-notification-missing). Jeśli parowanie nie udaje się zaraz po wpisaniu kodu, najpierw [uzyskaj nowy kod parowania](device-debugging-restrictions.md#pairing-code-fails).

   ![Wpisz kod w powiadomieniu, a następnie dotknij ikony wysyłania.](../assets/tutorials/t7.webp)

   Wpisz kod w powiadomieniu, a następnie dotknij ikony wysyłania.

9. Gdy zobaczysz **Parowanie udane**, wróć na ekran **Urządzenia** w adb toolbox i poczekaj, aż przy tym telefonie pojawi się **Połączono**.

   Jeśli parowanie się udało, ale połączenie nie, przejdź do sekcji [Potwierdź połączenie](#connection-check) i połącz się ponownie zgodnie z trybem widocznym na stronie urządzeń.

10. Kliknij koło zębate obok telefonu i wybierz **Wybierz urządzenie**. Gdy zobaczysz **Urządzenie wybrane**, [uruchom polecenie](#connection-check), aby sprawdzić połączenie.


<a id="tcpip-on-pairing"></a>

## Opcjonalnie: podczas parowania użyj stałego portu

1. Na ekranie **Urządzenia** dotknij **Dodaj nowe urządzenie** i wybierz **Połączenie lokalne → Shizuku → Kontynuuj**.

2. Sprawdź, czy na ekranie konfiguracji jest włączona opcja **Włącz TCP/IP 5555 (zalecane)**. Domyślnie jest włączona.

3. Dotknij **Połącz** i wykonaj [kroki parowania przez powiadomienie](#section-2). Po udanym połączeniu aplikacja spróbuje przełączyć się na tryb stałego portu.


- Po ustawieniu stałego portu 5555 możesz użyć go przy następnym połączeniu. Po ponownym uruchomieniu telefonu zwykle trzeba włączyć go ponownie. Opcja jest domyślnie włączona w konfiguracji parowania przez powiadomienie.

<a id="tcpip-connected-device"></a>

## Opcjonalnie: ustaw stały port na połączonym urządzeniu

1. Na ekranie **Urządzenia** dotknij koła zębatego obok urządzenia i wybierz **Wybierz urządzenie**.

2. Otwórz ponownie menu koła zębatego i dotknij **Włącz/zresetuj port debugowania TCP/IP**.

3. Wpisz `5555` jako port i potwierdź.

4. Poczekaj, aż adb toolbox automatycznie ponownie się połączy.

5. Gdy urządzenie ma status **Połączono**, ponownie otwórz menu koła zębatego po jego prawej stronie i dotknij **Wybierz urządzenie**.


<a id="tcpip-reconnect"></a>

## Jak przywrócić połączenie po ponownym uruchomieniu

1. Jeśli wcześniej używano stałego portu 5555, po ponownym uruchomieniu telefonu zwykle trzeba włączyć go ponownie. Na telefonie obsługującym debugowanie bezprzewodowe wykonaj [kroki parowania przez powiadomienie](#section-2). Możesz też połączyć telefon z komputerem kablem USB do przesyłania danych i wykonać [kroki włączania za pomocą komputera](open-wireless-debugging.md#run-tool).

2. Jeśli przełączenie na stały port się nie powiedzie, wyłącz **Włącz TCP/IP 5555 (zalecane)** na ekranie konfiguracji parowania i wykonaj [kroki parowania przez powiadomienie](#section-2). Pozostaw włączone Wi-Fi oraz debugowanie bezprzewodowe i użyj aktualnego portu połączenia z głównego ekranu debugowania bezprzewodowego.

   ![W polu IP address & Port liczba po dwukropku to port połączenia.](../assets/tutorials/t21.webp)

   W polu IP address & Port liczba po dwukropku to port połączenia.


<a id="connection-check"></a>

## Potwierdź połączenie

1. Otwórz **Terminal** i w sekcji **Lista urządzeń** dotknij karty terminala z nazwą tego urządzenia. Jeśli jego terminal jest już otwarty, przejdź do jego karty. Wpisz `pwd` i wyślij polecenie. Ścieżka folderu, także samo `/`, oznacza, że terminal urządzenia odpowiada.
2. Jeśli polecenie nic nie zwróci, zobacz [co zrobić, gdy polecenia ADB nie działają](FAQ.md#faq-command-not-working).

### Jeśli nie możesz się połączyć

#### Gdy na stronie urządzeń widnieje „Tryb parowania”

1. Pozostaw włączone Wi-Fi oraz debugowanie bezprzewodowe. Zanotuj adres IP i port połączenia z głównego ekranu debugowania bezprzewodowego.
2. W adb toolbox wybierz **Dodaj nowe urządzenie → Połączenie lokalne → Metoda uniwersalna → Kontynuuj**.
3. Pozostaw włączoną opcję **Kod parowania** i wyłącz **Włącz TCP/IP 5555 (zalecane)**. Używasz dotychczasowej autoryzacji parowania, więc nie wpisujesz kodu ponownie.
4. Wprowadź adres IP i port połączenia, a następnie dotknij **Połącz**. Możesz pominąć **Sparuj**.
5. Jeśli pojawi się brak autoryzacji, najpierw zobacz [kroki autoryzacji ADB](FAQ.md#faq-unauthorized-device), a następnie ponownie [wpisz kod parowania](#section-2).

#### Gdy na stronie urządzeń widnieje „Tryb bezprzewodowy TCP/IP”, a port to 5555

1. Na ekranie **Urządzenia** dotknij **Dodaj nowe urządzenie** i wybierz **Połączenie lokalne → Metoda uniwersalna → Kontynuuj**.
2. Wyłącz **Kod parowania**.
3. Użyj `127.0.0.1` jako adresu IP i `5555` jako portu połączenia.
4. Kliknij **Połącz**.

#### Przełączenie na TCP/IP 5555 nie powiodło się

1. Wróć do ekranu konfiguracji Shizuku i wyłącz **Włącz TCP/IP 5555 (zalecane)**.
2. Pozostaw włączone Wi-Fi oraz debugowanie bezprzewodowe, a następnie wykonaj kroki w sekcji [Wprowadź kod parowania](#section-2), aby ponownie się połączyć.

#### Automatyczne ponowne połączenie nie działa po ustawieniu stałego portu

1. Kliknij **Dodaj nowe urządzenie**. Wybierz **Połączenie lokalne** dla własnego telefonu lub **Połączenie zdalne** dla innego urządzenia.
2. Wybierz **Metoda uniwersalna**, dotknij **Kontynuuj** i wyłącz **Kod parowania**.
3. W przypadku własnego telefonu wpisz `127.0.0.1`. W przypadku innego urządzenia wprowadź adres IP pokazany w ustawieniach Wi-Fi tego urządzenia.
4. Wpisz `5555` jako port połączenia, a następnie dotknij **Połącz**.

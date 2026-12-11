<a id="tutorial-automotive"></a>

# Podłącz system samochodowy z Androidem

Połącz system samochodowy z Androidem obsługujący debugowanie ADB przez sieć z hotspotem telefonu. Wpisz jego dane połączenia w adb toolbox, wybierz go i sprawdź połączenie w terminalu.

[README](../../../README.md) · [Centrum pomocy](README.md) · [Często zadawane pytania](FAQ.md) · [Poradniki](tutorials.md) · [Languages](../README.md)

## Spis treści poradnika

- [Zanim zaczniesz](#preparation-title)
- [Połącz system samochodowy z hotspotem telefonu](#section-1)
- [Włącz debugowanie i połącz się](#section-2)
- [Potwierdź połączenie](#connection-check)

Wykonuj te czynności dopiero po zaparkowaniu. Jeśli system samochodowy obsługuje debugowanie sieciowe, połącz go z hotspotem telefonu. Następnie połącz go i wybierz w adb toolbox. Ścieżka folderu zwrócona przez system samochodowy w **Terminalu** potwierdza działające połączenie.

<a id="preparation-title"></a>

## Zanim zaczniesz

- Najpierw sprawdź w instrukcji producenta, czy system samochodowy obsługuje debugowanie sieciowe. Jeśli ma tylko przełącznik **Debugowanie USB**, zapytaj producenta pojazdu, czy można łączyć się przez sieć.
- Po połączeniu systemu samochodowego z hotspotem trzeba jeszcze włączyć w nim debugowanie.
- Jeśli system samochodowy udostępnia kod parowania, odczytaj na nim adres, porty i kod, a następnie wpisz je na telefonie zgodnie z [krokami ręcznego parowania](remote-connection.md#section-2). Jeśli producent opisuje bezpośrednie połączenie przez adres IP i port, wykonaj poniższe kroki.

Ustawienia mogą wyglądać inaczej w zależności od wersji Androida. Użyj adresu IP, portów i kodu parowania wyświetlonych na urządzeniu, z którym się łączysz.

<a id="section-1"></a>

## Połącz system samochodowy z hotspotem telefonu

1. Włącz hotspot Wi-Fi w telefonie.

2. W ustawieniach sieciowych systemu samochodowego wybierz hotspot telefonu, wpisz hasło i połącz się.


<a id="section-2"></a>

## Włącz debugowanie i połącz się

1. Postępuj zgodnie z instrukcjami producenta, aby włączyć debugowanie sieci dla połączenia bezpośredniego.

2. Po połączeniu systemu samochodowego z hotspotem telefonu odczytaj jego adres IP w ustawieniach sieciowych. Użyj portu podanego w ustawieniach systemu lub instrukcji producenta. Często jest to 5555.

3. W adb toolbox otwórz **Urządzenia** i dotknij **Dodaj nowe urządzenie**. Wybierz **Połączenie zdalne** i **Metoda uniwersalna**, a następnie dotknij **Kontynuuj**.

4. W adb toolbox wyłącz **Kod parowania**.

5. Wpisz adres IP i port połączenia systemu samochodowego.

   ![Wpisz adres IP i port połączenia systemu samochodowego.](../assets/tutorials/t20.webp)

   Wpisz adres IP i port połączenia systemu samochodowego.

6. Kliknij **Połącz**.

7. Jeśli system samochodowy wyświetli prośbę o autoryzację debugowania, wybierz na nim opcję zezwolenia.

   Jeśli nadal nie możesz się połączyć, najpierw sprawdź, czy system samochodowy jest połączony z hotspotem telefonu. Następnie sprawdź jego aktualny adres IP i port podany przez producenta. Przy błędzie uprawnień zapytaj producenta pojazdu lub administratora, czy ten model udostępnia debugowanie.


### Opcje programistyczne w systemie samochodowym nie otwierają się mimo wielokrotnego dotykania numeru kompilacji

Niektóre systemy samochodowe z Android Automotive OS wymagają zgody producenta pojazdu, aby otworzyć **Opcje programistyczne**.

1. Sprawdź w instrukcji producenta pojazdu, czy ten model ogranicza dostęp do opcji programistycznych lub ADB.
2. Jeśli producent zezwala na debugowanie tego systemu samochodowego tylko upoważnionemu personelowi, zapytaj producenta pojazdu lub autoryzowany serwis, jak uzyskać pomoc.

- [Zgoda producenta pojazdu na debugowanie Android Automotive](https://source.android.com/docs/automotive/security/secure_dev_options)

<a id="connection-check"></a>

## Potwierdź połączenie

1. Wróć do **Urządzeń** w adb toolbox i sprawdź, czy system samochodowy ma status **Połączono**.
2. Dotknij koła zębatego obok systemu samochodowego i wybierz **Wybierz urządzenie**. Poczekaj na komunikat **Urządzenie wybrane**.
3. Otwórz **Terminal** i w sekcji **Lista urządzeń** dotknij karty terminala z nazwą tego urządzenia. Jeśli jego terminal jest już otwarty, przejdź do jego karty. Wpisz `pwd` i wyślij polecenie. Ścieżka folderu, także samo `/`, oznacza, że terminal urządzenia odpowiada.
4. Jeśli polecenie nic nie zwróci, zobacz [co zrobić, gdy polecenia ADB nie działają](FAQ.md#faq-command-not-working).

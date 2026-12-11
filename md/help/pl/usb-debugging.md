<a id="tutorial-usb-debugging"></a>

# Włącz debugowanie USB na telefonie z Androidem

Znajdź numer kompilacji i opcje programistyczne na telefonie z Androidem, włącz debugowanie USB i autoryzuj komputer. Poradnik zawiera pełne zrzuty ekranu oraz kroki dla telefonu bez autoryzacji lub niewykrywanego przez komputer.

[README](../../../README.md) · [Centrum pomocy](README.md) · [Często zadawane pytania](FAQ.md) · [Poradniki](tutorials.md) · [Languages](../README.md)

## Spis treści poradnika

- [Zanim zaczniesz](#preparation-title)
- [Włącz opcje programistyczne](#enable-developer-options)
- [Włącz debugowanie USB](#turn-on-usb-debugging)
- [Podłącz i autoryzuj komputer](#authorize-computer)
- [Sprawdź połączenie USB](#connection-check)
- [Napraw problemy z debugowaniem USB](#troubleshoot-usb-debugging)

Aby uruchamiać polecenia ADB z komputera, włącz debugowanie USB na telefonie z Androidem i zezwól temu komputerowi na połączenie.

<a id="preparation-title"></a>

## Zanim zaczniesz

- Kabel USB obsługujący transmisję danych.
- Telefon z Androidem i komputer, któremu ufasz.

<a id="enable-developer-options"></a>

## Włącz opcje programistyczne

1. Otwórz **Ustawienia → Informacje o telefonie** i znajdź **Numer kompilacji** (Build number). Nazwa pola może się różnić między telefonami. Na Samsungu Galaxy zwykle jest pod **Informacje o telefonie → Informacje o oprogramowaniu → Numer kompilacji**. Jeśli go nie znajdziesz, wyszukaj „Numer kompilacji” w Ustawieniach.

   ![Build number (Numer kompilacji) znajduje się u dołu strony Informacje o telefonie.](../assets/tutorials/t2.webp)

   Build number (Numer kompilacji) znajduje się u dołu strony Informacje o telefonie.

2. Stuknij siedem razy **Numer kompilacji**. Jeśli pojawi się monit, wprowadź kod PIN lub hasło blokady ekranu. Gdy Android potwierdzi, że jesteś programistą, wróć do Ustawień.


- [Oficjalny opis opcji programistycznych Androida](https://developer.android.com/studio/debug/dev-options) podaje położenie numeru kompilacji na większej liczbie modeli.

<a id="turn-on-usb-debugging"></a>

## Włącz debugowanie USB

1. Wróć do **Ustawień** i otwórz **Opcje programistyczne** (Developer options). Zwykle znajdują się w sekcji **System**. Możesz też wyszukać je bezpośrednio w Ustawieniach.

   ![W sekcji System otwórz Developer options (Opcje programistyczne).](../assets/tutorials/t3.webp)

   W sekcji System otwórz Developer options (Opcje programistyczne).

2. Przewiń do sekcji **Debugowanie** i włącz **Debugowanie USB** (USB debugging). Gdy pojawi się prośba o potwierdzenie, dotknij **OK**.

   ![Przełącznik USB debugging (Debugowanie USB) w Opcjach programistycznych jest włączony.](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   Przełącznik USB debugging (Debugowanie USB) w Opcjach programistycznych jest włączony.


<a id="authorize-computer"></a>

## Podłącz i autoryzuj komputer

1. Odblokuj telefon i podłącz go do komputera kablem USB do transmisji danych. Na komputerze uruchom **Open Wireless Debugging** lub uruchom `adb devices`, jeśli masz już zainstalowany ADB.

2. Gdy na telefonie pojawi się komunikat **Zezwalać na debugowanie USB?**, sprawdź, czy dotyczy to podłączonego komputera, a następnie dotknij **Zezwól**. Monit zawiera odcisk palca RSA komputera.


<a id="connection-check"></a>

## Sprawdź połączenie USB

1. W Open Wireless Debugging znajdź telefon w sekcji **USB devices** (urządzenia USB). Status **Ready** potwierdza połączenie USB. Możesz teraz [włączyć port ADB 5555 za pomocą komputera](open-wireless-debugging.md#run-tool).

2. Na komputerze z zainstalowanym Android Platform-Tools uruchom `adb devices`. Jeśli system nie znajduje polecenia, otwórz terminal w folderze Platform-Tools. W Windows PowerShell użyj `.\adb.exe devices`, a na macOS lub Linuksie `./adb devices`. Status `device` przy numerze seryjnym telefonu oznacza połączenie. [Oficjalna dokumentacja ADB](https://developer.android.com/tools/adb) wyjaśnia stany na liście urządzeń.


<a id="troubleshoot-usb-debugging"></a>

## Napraw problemy z debugowaniem USB


- **Brakuje przełącznika lub jest on wyszarzony.** Upewnij się, że opcje programistyczne są włączone, a następnie [sprawdź ustawienia marki lub systemu swojego urządzenia](device-debugging-restrictions.md#device-brands).
- **Nie pojawia się monit o autoryzację.** Odblokuj telefon, otwórz aplikację na komputerze, a następnie odłącz i ponownie podłącz kabel. Jeśli widzisz już **Ready** lub `device`, możesz kontynuować.
- **ADB pokazuje `unauthorized`.** Sprawdź prośbę o autoryzację na telefonie i dotknij **Zezwól**. Jeśli nadal brakuje autoryzacji, w Opcjach programistycznych dotknij **Unieważnij autoryzację debugowania USB**. Usunie to autoryzację wszystkich komputerów. Połącz się ponownie i ponownie dotknij **Zezwól**.
- **Komputer nie wykrywa telefonu.** Wypróbuj inny kabel USB do transmisji danych lub podłącz bezpośrednio do innego portu USB. Jeśli nadal się nie pojawia, [sprawdź sterowniki USB i uprawnienia](open-wireless-debugging.md#computer-usb-problems).

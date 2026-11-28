#MuseFlow 1.2 - asystent AI do problemów z Linuxem i Windowsem
#=============================================================

Co to jest
  Czat z AI w oknie graficznym (Qt/PySide6). Pomaga diagnozować komputer, zwiększać
  wydajność i podpowiada komendy, które uruchamiasz jednym kliknięciem (po potwierdzeniu).
  Działa z Ollamą (lokalnie, za darmo) albo z kluczem API (Claude, OpenAI i kompatybilne).
  Rozumie zdjęcia i zrzuty ekranu, zapamiętuje rozmowy, a w trybie Dual Mind jeden AI poprawia drugiego.

Zawartość
  ai_chat_qt.py            program
  dark.qss, light.qss      wygląd (CSS dla Qt; F5 w programie przeładowuje style)
  museflow.svg             ikona (Linux)
  museflow.ico             ikona (Windows: skróty, pasek zadań, instalator)
  requirements.txt         zależności Pythona (PySide6)

  Linux:
  build_linux.sh           buduje program (PyInstaller)
  install_linux.sh         instaluje: menu aplikacji, ikona, skrót na pulpicie
  make_installer_linux.sh  tworzy jeden plik MuseFlow-Setup.run
  installer_stub.sh        część instalatora .run (nie uruchamiaj ręcznie)
  deps_linux.sh            doinstalowuje brakujące pakiety systemowe
  uninstall_linux.sh       odinstalowanie (po instalacji: ~/.local/opt/MuseFlow/uninstall.sh)

  Windows:
  build_windows.bat        buduje program (PyInstaller)
  install_windows.bat      instaluje: skróty na pulpicie i w menu Start
  make_installer_windows.bat  tworzy instalator MuseFlow-Setup.exe (Inno Setup)
  museflow.iss             skrypt instalatora Windows
  uninstall_windows.bat    odinstalowanie po szybkiej instalacji (install_windows.bat)
  make_shortcuts.ps1       tworzenie skrótów (pulpit, menu Start), używany przez install_windows.bat


LINUX (Ubuntu / Debian / Mint)
  1) Rozpakuj archiwum i wejdź do folderu:
       cd MuseFlow
  2) Zbuduj program (pierwszy raz kilka minut, potrzebny internet):
       sudo apt install python3-full python3-venv binutils
       bash build_linux.sh
  3) Zainstaluj - wybierz jedną drogę:
       a) bash install_linux.sh                (od razu)
       b) bash make_installer_linux.sh         (powstaje MuseFlow-Setup.run,
          który możesz skopiować na inny komputer i uruchomić: ./MuseFlow-Setup.run)
  Instalator sam zapyta o zgodę na doinstalowanie brakujących pakietów systemowych.
  Odinstalowanie: menu aplikacji -> prawy przycisk na MuseFlow -> "Odinstaluj"
                  albo:  sh ~/.local/opt/MuseFlow/uninstall.sh


WINDOWS 10 / 11
  1) Rozpakuj archiwum.
  2) Dwuklik: build_windows.bat
       (jeśli brakuje Pythona, skrypt zainstaluje go przez winget i poprosi
        o ponowne uruchomienie skryptu)
  3) Instalacja - wybierz jedną drogę:
       a) install_windows.bat                  (od razu)
       b) make_installer_windows.bat           (powstaje installer\MuseFlow-Setup.exe,
          który możesz wysłać na inny komputer; brakujący Inno Setup zainstaluje się sam)


ZDJĘCIA (nowość w 1.1)
  Kliknij 📎 obok pola wpisywania, wklej obraz przez Ctrl+V (np. zrzut ekranu z błędem)
  albo przeciągnij plik ze zdjęciem na pole wpisywania. Do 5 zdjęć w jednej wiadomości.
  Zdjęcia są zmniejszane (dłuższy bok max 1568 px) przed wysłaniem.
  Zdjęcia rozumieją: Claude, modele OpenAI z obsługą obrazów oraz modele Ollamy z wizją
  (np. gemma3:4b, llava, llama3.2-vision, moondream; do pobrania w Ustawieniach -> Ollama).

HISTORIA CZATÓW (nowość w 1.1)
  Każda rozmowa zapisuje się sama. Lista jest w panelu bocznym: kliknij, aby ją otworzyć
  i kontynuować. Pole "Szukaj w czatach" przeszukuje tytuły i treść. "Nowy czat" zaczyna
  pustą rozmowę.
  Usuwanie historii:
    - prawy przycisk myszy na czacie: "Zmień nazwę" albo "Usuń",
    - klawisz Delete na zaznaczonym czacie,
    - Ctrl lub Shift + klik zaznacza kilka czatów naraz (potem Delete lub prawy przycisk),
    - ikona kosza nad listą: "Usuń zaznaczone", "Usuń czaty starsze niż 30 dni"
      i "Usuń wszystkie czaty".
  Każde usunięcie wymaga potwierdzenia (domyślnie "Nie") i jest nieodwracalne. Razem z czatami
  znikają ich zdjęcia z dysku. Czatu, na który program właśnie odpowiada, nie da się usunąć.
  Czaty i zdjęcia leżą obok ustawień:
    Linux:    ~/.config/museflow/chats/  i  ~/.config/museflow/images/
    Windows:  %APPDATA%\museflow\chats\  i  %APPDATA%\museflow\images\
  Pliki nie są szyfrowane. Aktualizacja programu ich nie usuwa.


DUAL MIND (nowość w 1.2): jeden AI poprawia drugiego
  Włączasz przyciskiem 🧠 przy polu wpisywania (świeci się, gdy jest włączony) albo w
  Ustawienia -> Dual Mind. Działa tak:
    1. Autor (A) pisze odpowiedź.
    2. Recenzent (B) szuka w niej błędów: merytorycznych, w komendach i kodzie, pominiętych
       ostrzeżeń. Jeśli nie ma uwag, pisze ZATWIERDZAM.
    3. Wersję końcową poprawia Autor albo Recenzent (do wyboru), z uwzględnieniem uwag.
    Powtarza się do 3 razy (ustawienie "liczba rund"), albo do zatwierdzenia.
  Autora i Recenzenta wybierasz niezależnie: dostawca i model (np. Claude jako autor,
  lokalna Ollama jako recenzent). Puste pole = bieżący dostawca i model z panelu bocznego.
  Najlepsze efekty daje dwa RÓŻNE modele: ten sam model będzie powtarzał własne błędy.
  W czacie widać etapy: Autor, Recenzent, Wersja końcowa (zielony pasek). Po zakończeniu
  dyskusja jest zwinięta, a przycisk "Dyskusja" ją pokazuje. W historii rozmowy zostaje tylko
  wersja końcowa, więc kolejne pytania nie są zaśmiecane recenzjami. Dyskusja zapisuje się
  razem z czatem. Instrukcję recenzenta można edytować w Ustawieniach.
  Uwaga: to kilka zapytań do modeli: odpowiedź trwa dłużej, a przy płatnych dostawcach
  (Claude, OpenAI) kosztuje kilka razy więcej. Zdjęcia dostaje recenzent tylko wtedy, gdy jego
  model je rozumie.


SERWER OLLAMY
  Ustawienia -> Ollama: przyciski "Zainstaluj Ollamę", "Uruchom serwer" i "Wyłącz serwer".
  Wyłączenie zwalnia pamięć (RAM i pamięć karty graficznej), ale czat z modelami lokalnymi
  nie działa, dopóki nie uruchomisz serwera ponownie. Na Linuxie, gdy Ollama działa jako
  usługa systemowa, system poprosi o hasło administratora, a po restarcie komputera usługa
  włączy się sama (na stałe: sudo systemctl disable ollama). Na Windowsie program zamyka
  ikonę Ollamy w zasobniku i serwer; przy autostarcie włączą się znowu po zalogowaniu.


PIERWSZE URUCHOMIENIE
  Ustawienia (Ctrl+,):
    - Ollama: "Zainstaluj Ollamę" -> "Pobierz" model (np. llama3.2) -> "Użyj tego modelu" -> "Zapisz"
    - albo Dostawcy AI: wklej klucz API -> "Zapisz"
  Ustawienia i klucze API zapisują się w:
    Linux:    ~/.config/museflow/config.json
    Windows:  %APPDATA%\museflow\config.json
  Nie udostępniaj tego pliku, bo zawiera klucze API.


ODINSTALOWANIE
  Linux:    menu aplikacji -> prawy przycisk na MuseFlow -> "Odinstaluj"
            albo w terminalu:  sh ~/.local/opt/MuseFlow/uninstall.sh
            Bez pytań:         MUSEFLOW_YES=1 sh ~/.local/opt/MuseFlow/uninstall.sh
            Razem z danymi:    MUSEFLOW_YES=1 MUSEFLOW_PURGE=1 sh ~/.local/opt/MuseFlow/uninstall.sh
  Windows:  Ustawienia -> Aplikacje -> MuseFlow -> Odinstaluj
            (po szybkiej instalacji: to samo albo %LOCALAPPDATA%\Programs\MuseFlow\uninstall.bat)
  Program zawsze pyta, czy usunąć także dane użytkownika (ustawienia, klucze API, czaty,
  zdjęcia). Domyślna odpowiedź to "Nie", dzięki czemu po ponownej instalacji wszystko wraca.
  Ollama i pobrane modele to osobny program: odinstalowuje się go oddzielnie.


ROZWIĄZYWANIE PROBLEMÓW
  "CERTIFICATE_VERIFY_FAILED" / "Nie można zweryfikować certyfikatu serwera"
      Program nie ufa certyfikatowi serwera. Najpierw sprawdź datę i godzinę w systemie i zrób
      Windows Update. Program próbuje kilku metod weryfikacji (w tym systemowego magazynu
      certyfikatów, jak przeglądarka), a przy instalacji Ollamy także programu curl. Weryfikacji
      nie da się i nie wolno wyłączyć, bo przez to samo połączenie idą klucze API. Jeśli błąd
      zostaje: wyłącz na próbę skanowanie HTTPS w antywirusie (Kaspersky, ESET, Avast) albo
      sprawdź, czy sieć firmowa/szkolna nie używa własnego proxy.
  "DECRYPTION_FAILED_OR_BAD_RECORD_MAC" w trakcie pobierania
      Połączenie zostało uszkodzone w trakcie dużego pobierania (niestabilne Wi-Fi, VPN albo
      antywirus). Program sam wznawia pobieranie od miejsca przerwania (do 8 nieudanych prób
      z rzędu), a pobrana część zostaje na dysku nawet po zamknięciu programu. Jeśli to nie
      pomaga: spróbuj przez kabel, wyłącz VPN albo pobierz instalator ręcznie ze strony
      https://ollama.com/download, uruchom go i kliknij "Odśwież" w Ustawienia -> Ollama.


  "Nie można zapisać skrótu ... UnauthorizedAccessException" przy instalacji na Windowsie
      Windows nie pozwolił zapisać skrótu na pulpicie. Najczęściej blokuje to "Kontrolowany
      dostęp do folderów" (Zabezpieczenia Windows -> Ochrona przed wirusami -> Ochrona przed
      ransomware) albo stary skrót utworzony z uprawnieniami administratora. Instalacja i tak
      się kończy (każdy skrót jest tworzony osobno), a program znajdziesz w menu Start albo w
      %LOCALAPPDATA%\Programs\MuseFlow\MuseFlow.exe. Skrót na pulpicie: prawy przycisk na
      MuseFlow.exe -> Wyślij do -> Pulpit (utwórz skrót).


UWAGI
  - Komendy zmieniające system zawsze wymagają twojego potwierdzenia. Najgroźniejsze
    (formatowanie dysków, rm -rf /, curl | sh itp.) są blokowane. To zabezpieczenie
    heurystyczne, nie gwarancja - czytaj komendę przed uruchomieniem.
  - Przy dostawcy chmurowym (nie Ollama) dane z diagnostyki oraz załączone zdjęcia wychodzą
    do tego dostawcy. Nie wysyłaj zdjęć z danymi, których nie chcesz udostępniać.
    Przy diagnostyce program pyta o zgodę przed wysłaniem.
  - Niepodpisany instalator może wywołać ostrzeżenie Windows SmartScreen
    ("Więcej informacji" -> "Uruchom mimo to").

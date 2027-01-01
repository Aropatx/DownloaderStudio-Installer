# Downloader Studio

Aplikacja Windows do pobierania filmów i muzyki z YouTube.

## Pobierz

**[⬇ Pobierz najnowszy instalator](https://github.com/Aropatx/DownloaderStudio-Installer/releases/latest/download/DownloaderStudio-Setup.exe)**

Windows 10 (1809+) lub Windows 11, 64-bit. Instalacja dla bieżącego użytkownika, bez uprawnień administratora. Instalator zawiera środowisko .NET 10 LTS i WPF. Licencje i informacje o wersjach znajdziesz w **Ustawienia → Aplikacja → Licencje i komponenty zewnętrzne**, w menu Start oraz w folderze `licenses` w katalogu instalacji.

## Nowości w 7.0.0

- **Start** pokazuje ostatnio dodane nagrania i skróty do głównych funkcji. Odświeżyliśmy nawigację, karty oraz przyciski w całym programie.
- W **Bibliotece** przełączaj listę i kafelki. Miniatury filmów i okładki pochodzą z Windows, jeśli są dostępne. Zaznacz wiele plików i przekaż je do konwertera.
- **Duplikaty** wyszukuje identyczne pliki na podstawie rozmiaru i SHA-256. Program niczego automatycznie nie usuwa. W **Folderach** możesz włączyć sprawdzanie wybranych folderów i podfolderów co 30 sekund, gdy aplikacja działa.
- **Zadania** łączą w jednym widoku kolejkę pobierania i konwersje. Wstrzymanie kolejki pozwala dokończyć bieżące pliki. **Zatrzymaj wszystko** anuluje aktywne pobieranie i konwersję wsadową. Po ponownym uruchomieniu sprawdź przywróconą listę i kliknij **Konwertuj**. Przerwany plik koduje się od początku.
- **Konwerter** ma pięć profili dla telefonu, wysokiej jakości, małego pliku, MP3 i FLAC. Przy łączeniu filmów z ffprobe program uzupełni brakującą ścieżkę audio ciszą, jeśli zna czas klipu.
- Nakładka **Ctrl + Shift + Y** zapamiętuje profile jakości i formatu oraz informuje o materiale w bibliotece. Możesz wybrać folder dla danego pobrania.
- **Migracja** przenosi wpisy i ulubione do SQLite. Zmiana ustawień nie wymaga przepisywania całej biblioteki. Program tworzy kopię poprzedniego pliku przy migracji i okresowo kopiuje bazę. Kopie zawierają historię i ścieżki, bez samych nagrań. Chroń pliki `library.json.pre7` i `library.json.sqlite.bak` w `%LOCALAPPDATA%\YouTubeDownloader`.

## Szybkie pobieranie w przeglądarce

Otwórz film na YouTube i naciśnij **Ctrl + Shift + Y**. W nakładce wybierz profil filmu lub dźwięku. Aplikacja może działać w tle obok zegara. Gdy przeglądarka nie udostępnia adresu, wklej link. Skrót zmienisz lub wyłączysz w **Ustawienia → Aplikacja → Nakładka YouTube**.

## Konwerter i biblioteka

Przeciągnij pliki lub folder do **Konwertera**. FFmpeg lokalnie zapisze nowe pliki MP3, M4A, Opus, FLAC, WAV, MP4, MKV lub WebM. Możesz wyciąć fragment, połączyć 2–20 nagrań, usunąć dźwięk lub zmienić jakość, rozdzielczość i liczbę klatek.

Aby dodać nagrania bez kopiowania, przeciągnij je do **Biblioteki**. Wyszukuj po nazwie pliku lub folderu, sortuj według rozmiaru i filtruj według pochodzenia. Użyj **⋯ → Dodaj do konwertera**, aby utworzyć kopię w innym formacie.

## Prywatność i eksport

W **Ustawienia → Prywatność i bezpieczeństwo** wybierzesz opcje schowka, autostartu, skrótu i pobierania narzędzi. Wykrywanie linków w schowku i autostart są wyłączone przy nowej instalacji. W bibliotece otwórz menu filmu, aby utworzyć kopię MP4 (H.264) lub zapisać ścieżkę audio jako MP3. Oryginał pozostaje na dysku.

## Narzędzia i sesja YouTube

Przy starcie aplikacja sprawdza zainstalowane narzędzia. Po kliknięciu **Pobierz brakujące narzędzia** pobiera yt-dlp i Deno z GitHuba oraz FFmpeg i ffprobe z Gyan.dev, zależnie od tego, czego brakuje, i sprawdza ich sumy SHA-256. Deno to środowisko JavaScript, którego yt-dlp potrzebuje do pełnej obsługi YouTube; brakujące Deno może zostać pobrane automatycznie, jeśli włączysz automatyczne aktualizacje narzędzi. yt-dlp i Deno mogą aktualizować się przy uruchomieniu oraz podczas pracy w tle, gdy nic się nie pobiera i od ostatniej próby minęło 20 godzin (po nieudanej próbie yt-dlp około 2 godzin). [Wydania yt-dlp](https://github.com/yt-dlp/yt-dlp/releases/latest) · [FFmpeg Release Essentials](https://www.gyan.dev/ffmpeg/builds/)

Możesz też zainstalować FFmpeg samodzielnie poleceniem `winget install --id yt-dlp.FFmpeg --exact --source winget`. Jeżeli WinGet wyświetli warunki, przeczytaj je i zdecyduj, czy chcesz kontynuować. [Pomoc WinGet](https://learn.microsoft.com/pl-pl/windows/package-manager/winget/install)

Sesja przeglądarki lub plik cookies jest używany przez yt-dlp przy wyszukiwaniu, podglądzie, odczycie playlisty i pobieraniu. Opcja **Bez logowania** wyłącza dostęp do sesji. Pobieraj materiały, gdy zezwala na to YouTube, masz wymaganą zgodę lub pozwala na to prawo. [Warunki korzystania z YouTube](https://www.youtube.com/t/terms?hl=pl)

## Aktualizacje

Aplikacja sprawdza dostępność nowych wersji i pokazuje przycisk **Zaktualizuj**. Po kliknięciu pobiera instalator, sprawdza jego sumę i ponownie uruchamia aplikację po instalacji. Jeśli zmienią się warunki licencji dołączonych składników Microsoftu, instalator poprosi o decyzję. Biblioteka, ustawienia i pobrane pliki są zachowywane. Od wersji 6.1.5 zapisywane są też niezakończone zadania. Przed aktualizacją z wcześniejszej wersji dokończ kolejkę.

## Co potrafi

- Wideo (MP4, MKV, WebM, do 4K) i dźwięk (MP3, M4A, Opus, FLAC, WAV)
- Kolejka pobrań: wiele linków naraz, kilka pobrań jednocześnie
- Playlisty: wybierasz, które filmy pobrać
- Wyszukiwanie po tytule z listą wyników do wyboru
- Odtwarzacz muzyki z tekstem piosenki przesuwanym razem z utworem
- Ulubione, zapis dźwięku z filmu jako MP3, statystyki i odznaki
- Wstrzymywanie kolejki i akcja po jej zakończeniu: folder, uśpienie lub wyłączenie komputera
- Wycinanie fragmentu, okładka i tagi, napisy w wybranych językach
- Tryb najlepszej zgodności (H.264/AAC) i wyrównanie głośności do -14 LUFS
- Teksty piosenek: zapisywane w pliku i jako .lrc, więc odtwarzacz muzyki pokaże je przy utworze
- Wycinanie reklam sponsorów z filmów (SponsorBlock, opcjonalnie)
- Wzór nazwy pliku, limit prędkości i harmonogram pobierania
- Powiadomienia Windows po zakończeniu pobierania
- Minimalistyczny wygląd z własnymi ikonami i efektem Mica; 12 motywów i wybór koloru akcentu
- Opcjonalny autostart z Windows i praca w tle obok zegara
- Polski i angielski

---

# Downloader Studio (English)

A Windows app for downloading YouTube videos and music.

## New in 7.0.0

- **Home** shows recently added media and shortcuts. Navigation, cards and controls have a new look throughout the app.
- Switch between list and tile views in **Library**. Windows provides video thumbnails and album covers when available. Select multiple files and send them to Converter.
- **Duplicates** compares size and SHA-256 without deleting files. Use **Folders** to check selected folders and subfolders every 30 seconds while the app runs.
- **Tasks** brings downloads and conversions together. Pausing lets current files finish. Stopping all jobs cancels active downloads and batch conversion. Review restored jobs and click **Convert** to continue. An interrupted file starts again from the beginning.
- **Converter** adds phone, high-quality, small file, MP3 and FLAC presets. When joining videos, missing soundtracks are filled with silence if ffprobe can determine the clip duration.
- The **Ctrl + Shift + Y** overlay remembers format and quality presets, indicates existing library items and supports a per-download destination.
- **Migration** moves library entries and favourites to SQLite. Changing settings no longer rewrites the catalog. The app backs up the old file during migration and periodically copies the database. Backups include history and paths. Protect `library.json.pre7` and `library.json.sqlite.bak` under `%LOCALAPPDATA%\YouTubeDownloader`. Keep separate backups of your media.

While Downloader Studio is running, press **Ctrl + Shift + Y** on a YouTube video and choose a video or audio preset. If the browser does not share the address, paste the link in the overlay. Change or disable the shortcut in **Settings → App → YouTube overlay**.

**[⬇ Download the latest installer](https://github.com/Aropatx/DownloaderStudio-Installer/releases/latest/download/DownloaderStudio-Setup.exe)**. Requires 64-bit Windows 10 (1809+) or Windows 11. No admin rights needed.

Drop files or a folder into **Converter**. FFmpeg creates new MP3, M4A, Opus, FLAC, WAV, MP4, MKV or WebM files locally. Trim a clip, join 2–20 recordings, remove audio or adjust quality, resolution and frame rate.

Drop recordings into **Library** to import them without copying. Search by file or folder name, sort by size and filter by source. Choose **⋯ → Add to converter** to create a copy in a different format.

In **Settings → Privacy and security**, choose how clipboard detection, startup, the overlay shortcut and tool updates work. Clipboard detection and startup with Windows are off on fresh installs. Use a video's library menu to export an MP4 (H.264) or MP3 copy without overwriting the original.

The installer includes .NET 10 LTS and WPF. License texts and component versions are available in **Settings → App → Third-party licenses and notices**, in the Start menu and in the installation folder under `licenses`.

The app checks for installed tools at startup. Select **Download missing tools** to get yt-dlp and Deno from their official GitHub Releases and FFmpeg and ffprobe from Gyan.dev as needed; each download is checked against its SHA-256 checksum. Deno is the JavaScript runtime that yt-dlp needs for full YouTube support, and the app can install it automatically when tool updates are enabled. yt-dlp and Deno can update at startup, and while the app stays open with no active download, once 20 hours have passed since the last attempt (about 2 hours after a failed yt-dlp update). To choose WinGet yourself, run `winget install --id yt-dlp.FFmpeg --exact --source winget` and review any terms before accepting or declining. [yt-dlp releases](https://github.com/yt-dlp/yt-dlp/releases/latest) · [FFmpeg Release Essentials](https://www.gyan.dev/ffmpeg/builds/) · [WinGet license agreements](https://learn.microsoft.com/en-us/windows/package-manager/winget/install#license-agreements)

yt-dlp uses a selected browser session or cookies file for search, previews, playlist loading and downloads. Select **No sign-in** to turn off session access. Download when YouTube permits it, you have the required permission, or applicable law permits it. [YouTube Terms of Service](https://www.youtube.com/t/terms?hl=en)

When a new version is available, select **Update**. The app downloads and verifies the installer before restarting. Setup asks you to review new Microsoft component terms. The library, settings and downloaded files are kept. Version 6.1.5 and later also keep queued work. Finish your queue before updating from an earlier version.

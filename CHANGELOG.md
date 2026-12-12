# Changelog – SunGo Project Manager

[EN] All notable changes to the "SunGo Project Manager" extension are documented in this file.  
[PL] Wszystkie istotne zmiany w rozszerzeniu "SunGo Project Manager" są dokumentowane w tym pliku.

---

## [2.30.1] - 12.12.2026

### Fixed / Poprawiono -- SunGo Terminal

- **[EN]** **SunGo Terminal** no longer gets stuck on a terminal that VS Code restored with an old PowerShell path (for example after PowerShell 7 moved from `C:\Program Files\PowerShell\7` to the Microsoft Store package). When the restored terminal has exited or its shell no longer exists, SunGo closes it and opens a new one with `pwsh`.
- **[PL]** **SunGo Terminal** nie zatrzymuje się już na terminalu, który VS Code przywrócił ze starą ścieżką PowerShella (np. po przeniesieniu PowerShell 7 z `C:\Program Files\PowerShell\7` do pakietu ze Sklepu Microsoft). Gdy przywrócony terminal się zakończył albo jego powłoki już nie ma, SunGo go zamyka i otwiera nowy z `pwsh`.

## [2.30.0] - 05.12.2026

### Added / Dodano -- SunGO MacroPAD II

- **[EN]** Switch **A/B/C sets** right from the pad. Hold **S1** (the ENC1 push button) for 1 second to open the **set menu**: a yellow hologram shows the current set, turning **ENC1** browses the sets (from the last set back to the first) while the LCD previews their A/B/C names, pressing **S1** or **S0** confirms (the pad then shows the set hologram and the new A/B/C names, just like switching from the **ABC** status bar item), and 3 seconds without moving cancels and returns to the set you had (*CANCELLED*). While the menu is open, S0, S1 and ENC1 do not run their own actions. Fast turning moves at most one set every 0.3 s. A short S1 press still runs its action; with firmware 7.2.0 it runs when you release the button. Turn the feature on or off with the new **Switch sets from the pad (S1)** option under the A/B/C keys in the pad settings (on by default). **Requires firmware 7.2.0**; with older firmware the option is greyed out with *requires FW 7.2.0* and the pad works as before.
- **[PL]** Przełączanie **setów A/B/C** prosto z pada. Przytrzymaj **S1** (przycisk ENC1) przez 1 sekundę, aby otworzyć **menu setów**: żółty hologram pokazuje bieżący set, obrót **ENC1** przewija sety (z ostatniego z powrotem na pierwszy), a LCD pokazuje podgląd ich nazw A/B/C, naciśnięcie **S1** albo **S0** zatwierdza wybór (pad pokazuje wtedy hologram setu i nowe nazwy A/B/C, tak samo jak przy przełączaniu pozycją **ABC** na belce statusu), a 3 sekundy bez ruchu anulują go i wracają do setu sprzed menu (*ANULOWANO*). Gdy menu jest otwarte, S0, S1 i ENC1 nie wykonują swoich akcji. Przy szybkim kręceniu kursor przesuwa się najwyżej o jeden set co 0,3 s. Krótkie naciśnięcie S1 dalej wykonuje swoją akcję; z firmware 7.2.0 dzieje się to przy puszczeniu przycisku. Funkcję włączasz i wyłączasz nową opcją **Przełączanie setów z pada (S1)** pod klawiszami A/B/C w ustawieniach pada (domyślnie włączona). **Wymaga firmware 7.2.0**; przy starszym opcja jest wyszarzona z dopiskiem *wymaga FW 7.2.0*, a pad działa jak dotąd.

- **[EN]** New **custom tools**: up to 5 of your own programs, for example an editor, a GUI tool or a script, that you can run from VS Code and assign to the pad keys. Add them in the new **Custom tools (up to 5)** section of the pad settings. **Select…** picks the program (`.exe`, `.bat` or `.cmd` on Windows, any executable file on Linux), and each slot also has a name (the file name by default), an icon, arguments, a working directory, **Run** and **Clear**. Arguments and the working directory accept `${workspaceFolder}`, `${file}` and `${fileDirname}`. Filled slots appear on the A/B/C (and S0/S1) action list, in the **SunGo Tools** view and in **SunGo: Run custom tool** in the Command Palette; empty slots are not shown. The program starts as a separate process, so it keeps running after VS Code closes. A tool assigned to A, B or C shows its own name on the pad screen. When it starts, the pad shows a green hologram; when the program is missing, not executable (Linux) or fails to start, the pad shows a red hologram and a message offers **Select again**. The slots are stored in the user setting **sungo.customTools**, never in the workspace. No firmware update is needed; the hologram needs firmware 6.9.2 or newer.
- **[PL]** Nowe **własne narzędzia**: do 5 Twoich programów, np. edytor, narzędzie z GUI albo skrypt, które uruchomisz z VS Code i przypiszesz do klawiszy pada. Dodajesz je w nowej sekcji **Własne narzędzia (do 5)** w ustawieniach pada. **Wskaż…** wybiera program (`.exe`, `.bat` albo `.cmd` na Windows, dowolny plik wykonywalny na Linuksie), a każdy slot ma też nazwę (domyślnie nazwa pliku), ikonę, argumenty, katalog roboczy oraz przyciski **Uruchom** i **Wyczyść**. W argumentach i katalogu roboczym działają `${workspaceFolder}`, `${file}` i `${fileDirname}`. Wypełnione sloty pojawiają się na liście akcji A/B/C (i S0/S1), w widoku **SunGo Tools** oraz w komendzie **SunGo: Uruchom własne narzędzie** w palecie komend; puste sloty się nie pokazują. Program startuje jako osobny proces, więc działa dalej po zamknięciu VS Code. Narzędzie przypisane do A, B albo C pokazuje na ekranie pada swoją nazwę. Przy starcie pad pokazuje zielony hologram, a gdy programu brakuje, nie jest wykonywalny (Linux) albo nie chce wystartować, pad pokazuje czerwony hologram, a komunikat proponuje **Wskaż ponownie**. Sloty są zapisywane w ustawieniu użytkownika **sungo.customTools**, nigdy w workspace. Aktualizacja firmware nie jest potrzebna; hologram wymaga firmware 6.9.2 lub nowszego.

### Added / Dodano -- Debug (Delve)

- **[EN]** New **Debug (Delve)** action. It starts debugging through the Go extension with the first `go` configuration from `launch.json`, or with a built-in one for `/src` (or for the project root when the `.go` files are there). Run it with **SunGo: Debug (Delve)** in the Command Palette, from the **SunGo Tools** view or assign it to pad key A, B or C. When the Go extension is missing, a message links to the Marketplace. When `dlv` is missing, **Install dlv** installs it with `go install` and then starts debugging. `dlv` updates now also show on the **SunGO** status bar item together with the other Go tools. No firmware update is needed.
- **[PL]** Nowa akcja **Debug (Delve)**. Uruchamia debugowanie przez rozszerzenie Go z pierwszą konfiguracją `go` z `launch.json` albo z wbudowaną konfiguracją dla `/src` (lub dla katalogu głównego projektu, gdy tam są pliki `.go`). Uruchomisz ją komendą **SunGo: Debug (Delve)** w palecie komend, z widoku **SunGo Tools** albo przypiszesz do klawisza A, B lub C pada. Gdy brakuje rozszerzenia Go, komunikat prowadzi do Marketplace. Gdy brakuje `dlv`, **Zainstaluj dlv** instaluje go przez `go install`, a potem uruchamia debugowanie. Aktualizacje `dlv` pokazuje teraz także pozycja **SunGO** na belce statusu, razem z pozostałymi narzędziami Go. Aktualizacja firmware nie jest potrzebna.

## [2.29.0] - 29.11.2026

### Added / Dodano -- Status Bar / Belka statusu

- **[EN]** The **SunGO** status bar item now also shows available tool updates. When everything is up to date it still shows a green **SunGO: ✓ OK**; when updates are available it shows a yellow **SunGO: ✓ OK ⬆N**. Missing tools still come first and show in red as before. Hover shows each update as the current → new version with an **Update** link. Checked: **Go** (a fix in your release line, e.g. 1.25.3 → 1.25.4, counts as an update; a new line such as 1.26 is shown only as information), **PowerShell 7** on Windows (link to the release page, as with Install), **gcc** from MSYS2 (from `pacman -Qu`, so as of your last MSYS2 sync; **Update** opens an MSYS2 terminal with `pacman -Syu`) and the Go tools SunGo installs: **govulncheck**, **goversioninfo** and **nfpm** (**Update** runs `go install …@latest` with one click). gopls and the Go extension tools are not checked. Nothing is updated automatically. The online check runs at most once a day; offline nothing is shown and no errors appear. Turn it off with the new **sungo.tools.checkUpdates** setting. Click the item to open SunGo Home, as before.
- **[PL]** Pozycja **SunGO** na belce statusu pokazuje teraz także dostępne aktualizacje narzędzi. Gdy wszystko jest aktualne, dalej widać zielone **SunGO: ✓ OK**; gdy są aktualizacje, widać żółte **SunGO: ✓ OK ⬆N**. Braki narzędzi dalej mają pierwszeństwo i są czerwone jak dotąd. Po najechaniu każda aktualizacja ma obecną → nową wersję i link **Aktualizuj**. Sprawdzane są: **Go** (poprawka w Twojej linii, np. 1.25.3 → 1.25.4, liczy się jako aktualizacja; nowa linia, np. 1.26, jest tylko informacją), **PowerShell 7** na Windows (link do strony wydań, jak przy Instaluj), **gcc** z MSYS2 (z `pacman -Qu`, czyli wg ostatniej synchronizacji MSYS2; **Aktualizuj** otwiera terminal MSYS2 z `pacman -Syu`) oraz narzędzia Go instalowane przez SunGo: **govulncheck**, **goversioninfo** i **nfpm** (**Aktualizuj** uruchamia `go install …@latest` jednym kliknięciem). gopls i narzędzia rozszerzenia Go nie są sprawdzane. Nic nie aktualizuje się samo. Sprawdzenie w sieci odbywa się najwyżej raz dziennie; bez sieci nic się nie pokazuje i nie ma błędów. Wyłączysz je nowym ustawieniem **sungo.tools.checkUpdates**. Kliknięcie pozycji otwiera SunGo Home jak dotąd.

### Added / Dodano -- SunGO MacroPAD II

- **[EN]** New **work state on LEDs**. While a tool is running, only its key on the pad stays lit and gently breathes in the work color, while all other keys are off, so you can see both what is happening and which tool is doing it: **Go BUILD** (key 7, blue), **IMPORT ALL** (5, blue), **Go FMT** (4, yellow), **Go RUN** (6, green), **TEST** (9, white) and **Sign** (8, yellow). With terminal shell integration **Go RUN** stays green and breathes until your program really ends (also after Ctrl+C or closing **SunGo Terminal**), then the result hologram shows and the keys return to their colors; without shell integration it lasts for the startup time as before. **Code Review** has no key, so keys 1–9 breathe slowly together. When the tool ends, the keys return to their colors; an error still turns the pad solid red. It is breathing, not blinking, and it is on by default. Turn it off in the pad settings with the new **Work state on LEDs: Off / Key breathing** section; Off gives the solid one-color pad as before. Requires firmware 7.1.0. With older firmware the section is greyed out with a link to **Firmware Update**, and the pad lights up in one color while a tool works, as before. On MacroPAD I the section is hidden.
- **[PL]** Nowy **stan pracy na LED**. Gdy narzędzie pracuje, na padzie świeci tylko jego klawisz i łagodnie oddycha w kolorze pracy, a wszystkie pozostałe klawisze są zgaszone, więc widać i co się dzieje, i które narzędzie pracuje: **Go BUILD** (klawisz 7, niebieski), **IMPORT ALL** (5, niebieski), **Go FMT** (4, żółty), **Go RUN** (6, zielony), **TEST** (9, biały) i **Sign** (8, żółty). Przy shell integration terminala **Go RUN** świeci na zielono i oddycha aż do prawdziwego końca programu (także po Ctrl+C albo zamknięciu **SunGo Terminal**), potem pojawia się hologram z wynikiem i klawisze wracają do swoich kolorów; bez shell integration trwa to przez czas rozruchu jak dotąd. **Code Review** nie ma klawisza, więc powoli oddychają razem klawisze 1–9. Po końcu narzędzia klawisze wracają do swoich kolorów; błąd dalej zmienia pad na jednolity czerwony. To oddychanie, nie miganie, i jest domyślnie włączone. Wyłączysz je w ustawieniach pada w nowej sekcji **Stan pracy na LED: Wyłączony / Oddychanie klawisza**; Wyłączony daje jednolity kolor całego pada jak dotąd. Wymaga firmware 7.1.0. Przy starszym firmware sekcja jest wyszarzona z linkiem do **Firmware Update**, a pad przy pracy narzędzia świeci jednym kolorem jak dotąd. Na MacroPAD I sekcja jest ukryta.

- **[EN]** **Remote Build** (Linux, Android and Windows targets) now shows on the pad LEDs: the pad turns blue for the whole remote build, like a local build, and returns to its colors after the result hologram, also after an error, a cancel or `adb install`. With firmware 7.1.0 keys 7 (BUILD) and 1 (VS Code) breathe together, which means a build on another computer. The LCD shows the BUILD icon at the start. Requires firmware 7.1.0 for breathing; older firmware shows solid blue.
- **[PL]** **Zdalny build** (cel Linux, Android i Windows) pokazuje się teraz na diodach pada: pad świeci na niebiesko przez cały zdalny build, jak przy lokalnym buildzie, i wraca do swoich kolorów po hologramie z wynikiem, także po błędzie, anulowaniu albo `adb install`. Z firmware 7.1.0 oddychają razem klawisze 7 (BUILD) i 1 (VS Code), co oznacza build na innym komputerze. Na starcie LCD pokazuje ikonę BUILD. Oddychanie wymaga firmware 7.1.0; starszy firmware świeci jednolicie na niebiesko.

- **[EN]** **Test Coverage**, **Benchmarks**, **Fuzz Testing** and **Vulnerabilities (govulncheck)** now show on the pad LEDs while they run, not only with the result hologram at the end. Coverage, Benchmarks and Fuzz light the pad white (like **TEST**), govulncheck yellow (like **Code Review**). These tools have no key of their own, so with firmware 7.1.0 keys 1–9 breathe together and A–C are off. When the tool ends, the result hologram shows and the keys return to their colors, also after an error. The one-color pad while a tool works is new on older firmware too; breathing requires firmware 7.1.0.
- **[PL]** **Test Coverage**, **Benchmarki**, **Fuzz Testing** i **Podatności (govulncheck)** pokazują się teraz na diodach pada w trakcie pracy, a nie tylko hologramem z wynikiem na końcu. Coverage, Benchmarki i Fuzz świecą na biało (jak **TEST**), govulncheck na żółto (jak **Code Review**). Te narzędzia nie mają własnego klawisza, więc z firmware 7.1.0 oddychają razem klawisze 1–9, a A–C są zgaszone. Po końcu narzędzia pojawia się hologram z wynikiem i klawisze wracają do swoich kolorów, także po błędzie. Jednolity kolor pada w trakcie pracy to nowość także na starszym firmware; oddychanie wymaga firmware 7.1.0.

- **[EN]** **Package for Linux** now shows on the pad: blue while the packages are built (with firmware 7.1.0 keys 1–9 breathe together), then a hologram with the result: green **PKG OK** with the built formats and the file name, yellow when only some formats were built (for example *1/2 built*, *failed: rpm*), red when none was built, with the first error. Then the keys return to their colors. The one-color pad works on older firmware too; breathing requires firmware 7.1.0 and the hologram firmware 6.9.2 or newer, as before.
- **[PL]** **Package for Linux** pokazuje się teraz na padzie: na niebiesko w czasie budowania paczek (z firmware 7.1.0 oddychają razem klawisze 1–9), potem hologram z wynikiem: zielony **PKG OK** ze zbudowanymi formatami i nazwą pliku, żółty, gdy zbudowała się tylko część formatów (np. *1/2 built*, *failed: rpm*), czerwony, gdy nie zbudował się żaden, z pierwszym błędem. Potem klawisze wracają do swoich kolorów. Jednolity kolor działa też na starszym firmware; oddychanie wymaga firmware 7.1.0, a hologram firmware 6.9.2 lub nowszego, jak dotąd.

### Fixed / Naprawiono -- SunGO MacroPAD II

- **[EN]** The pad could stay in the work color for good: after a cross-compile blocked by CGO the pad stayed blue, and an unexpected error inside **Go BUILD**, **Go FMT**, **Go RUN**, **TEST** or **Sign** could leave the color on as well. The pad now always returns to its colors when the tool ends; after a build error it stays red as before. No firmware update is needed.
- **[PL]** Pad mógł zostać na stałe w kolorze pracy: po cross-compile zablokowanym przez CGO zostawał niebieski, a nieoczekiwany błąd w **Go BUILD**, **Go FMT**, **Go RUN**, **TEST** albo **Sign** też mógł zostawić kolor. Teraz pad zawsze wraca do swoich kolorów po końcu narzędzia; po błędzie builda zostaje czerwony jak dotąd. Aktualizacja firmware nie jest potrzebna.

## [2.28.0] - 21.11.2026

### Added / Dodano -- Status Bar and Tests / Belka statusu i testy

- **[EN]** New **SunGO** item on the status bar, right after **ABC**, shows whether the tools SunGo needs are installed: Go, gcc and, on Windows, PowerShell 7 (pwsh). When all are found it shows a green **SunGO: ✓ OK**. When something is missing it shows, for example, **SunGO: ⚠ 2 missing** on a red background, which blinks for about 10 seconds and then stays red. Hover shows each tool with its version. Missing gcc and pwsh have an **Install** link, and **Check again** is at the bottom. Click the item to open SunGo Home. The check runs in the background a few seconds after VS Code starts, so it does not slow down startup. The status bar and the Home page show the same result, and both update after a check from either place or after installing gcc. Git, the pad and the Linux packaging tools do not affect the item.
- **[PL]** Nowa pozycja **SunGO** na belce statusu, zaraz za **ABC**, pokazuje, czy są zainstalowane narzędzia potrzebne SunGo: Go, gcc i na Windows PowerShell 7 (pwsh). Gdy wszystko jest, widać zielone **SunGO: ✓ OK**. Gdy czegoś brakuje, widać np. **SunGO: ⚠ 2 braki** na czerwonym tle, które przez ok. 10 sekund miga, a potem zostaje czerwone. Po najechaniu widać każde narzędzie z wersją. Przy brakującym gcc i pwsh jest link **Instaluj**, a na dole **Sprawdź ponownie**. Kliknięcie pozycji otwiera SunGo Home. Sprawdzenie działa w tle kilka sekund po uruchomieniu VS Code, więc nie spowalnia startu. Belka i strona Home pokazują ten sam wynik i oba odświeżają się po sprawdzeniu z dowolnego miejsca albo po instalacji gcc. Git, pad i narzędzia do paczek linuxowych nie wpływają na tę pozycję.

- **[EN]** New **-race** switch for tests. Turn it on with the **-race** box at the top of the **SunGo: Test Center** panel or with **SunGo: Toggle -race for tests** in the Command Palette; the choice is kept in the new **sungo.test.race** setting. When it is on, the status bar button shows **TEST -race** and tests run as `go test -race` with `CGO_ENABLED=1`. The race detector needs cgo, so gcc must be installed. gcc is checked the same way as on SunGo Home and the **SunGO** status bar item. Without gcc the tests do not start: a message offers **Install gcc (MSYS2)** (Windows, the same installer as on Home), **Open SunGo Home** or **Run without -race** (once, the setting stays on). A found race shows a red **DATA RACE** bar in the panel with the file, line and test. On the pad screen it shows a red **RACE** hologram with *DATA RACE* (or *DATA RACE x3*), `file:line` of the first race and the test name; without gcc the pad shows a yellow *-race: no gcc* hologram. Without races the pad shows the test result as before. No firmware update is needed; the hologram needs firmware 6.9.2 or newer.
- **[PL]** Nowy przełącznik **-race** dla testów. Włączasz go polem **-race** u góry panelu **SunGo: Centrum Testów** albo komendą **SunGo: Przełącz -race w testach** w palecie komend; wybór zapisuje nowe ustawienie **sungo.test.race**. Gdy jest włączony, przycisk na belce pokazuje **TEST -race**, a testy idą jako `go test -race` z `CGO_ENABLED=1`. Wykrywanie wyścigów wymaga cgo, więc gcc musi być zainstalowane. gcc jest sprawdzane tak samo jak na SunGo Home i w pozycji **SunGO** na belce. Bez gcc testy nie ruszają: komunikat proponuje **Zainstaluj gcc (MSYS2)** (Windows, ta sama instalacja co na Home), **Otwórz SunGo Home** albo **Uruchom bez -race** (jednorazowo, ustawienie zostaje włączone). Wykryty wyścig pokazuje w panelu czerwony pasek **DATA RACE** z plikiem, linią i testem. Na ekranie pada pojawia się czerwony hologram **RACE** z *DATA RACE* (albo *DATA RACE x3*), `plik:linia` pierwszego wyścigu i nazwą testu; bez gcc pad pokazuje żółty hologram *-race: no gcc*. Bez wyścigów pad pokazuje wynik testów tak jak dotąd. Aktualizacja firmware nie jest potrzebna; hologram wymaga firmware 6.9.2 lub nowszego.

### Added / Dodano -- SunGO MacroPAD II

- **[EN]** The pad firmware update now checks the SHA-256 checksum of the downloaded `.uf2` file before the pad is switched to bootloader mode. The expected checksum comes from the new `sha256` field in the firmware manifest. If the checksum does not match, the file is downloaded once more; if it still does not match, the update stops with a message, the pad is not switched to bootloader mode and keeps its current firmware. The same checked data is written to the RPI-RP2 disk, so the file cannot change between the check and the copy. An incomplete download is also reported. If the manifest has no checksum yet, you are asked whether to continue without the check. The result stays on the left above the progress bar, for example *✅ Checksum OK: 36ca6119…a7b2d194* (or a yellow *⚠️ no SHA-256 check*), while the steps, percentages and *Updated to v7.0.2 successfully!* show on the right. No firmware update is needed.
- **[PL]** Aktualizacja firmware pada sprawdza teraz sumę SHA-256 pobranego pliku `.uf2`, zanim pad zostanie przełączony w tryb bootloadera. Oczekiwana suma pochodzi z nowego pola `sha256` w manifeście firmware. Jeśli suma się nie zgadza, plik jest pobierany jeszcze raz; jeśli nadal się nie zgadza, aktualizacja zatrzymuje się z komunikatem, pad nie przechodzi w tryb bootloadera i zostaje przy obecnym firmware. Na dysk RPI-RP2 trafiają te same, sprawdzone dane, więc plik nie może się zmienić między sprawdzeniem a kopiowaniem. Niepełne pobranie też jest zgłaszane. Jeśli manifest nie ma jeszcze sumy, pojawia się pytanie, czy kontynuować bez sprawdzenia. Wynik zostaje po lewej nad paskiem postępu, np. *✅ Suma kontrolna zgodna: 36ca6119…a7b2d194* (albo żółte *⚠️ bez sprawdzenia SHA-256*), a kroki, procenty i *Zaktualizowano do v7.0.2 pomyślnie!* są po prawej. Aktualizacja firmware nie jest potrzebna.

- **[EN]** The pad screen now shows a result hologram for four more tools, as it already does after a build or tests: green for success, yellow for a warning, red for an error. **Test Coverage** shows the percentage, for example *78.4%*. It is yellow below the new **sungo.coverage.minPercent** setting (default 80, 0 turns the warning off) and red when tests fail. **Vulnerabilities (govulncheck)** shows *0 vulns* in green. It is red with the number of vulnerabilities when your code calls them, and yellow when they are only in dependencies your code does not call. It is also red when govulncheck fails or is not installed. **Benchmarks** show the number of benchmarks, the time and the biggest change since the previous run, or the slowest benchmark on the first run. **Fuzz Testing** is green with the number of runs when nothing was found in the set time, and red with the test name when fuzzing found a crash. No firmware update is needed; the hologram needs firmware 6.9.2 or newer.
- **[PL]** Ekran pada pokazuje teraz hologram z wynikiem dla czterech kolejnych narzędzi, tak jak już po buildzie i testach: zielony przy sukcesie, żółty przy ostrzeżeniu, czerwony przy błędzie. **Test Coverage** pokazuje procent, np. *78.4%*. Jest żółty poniżej nowego ustawienia **sungo.coverage.minPercent** (domyślnie 80, 0 wyłącza ostrzeżenie) i czerwony, gdy testy padną. **Podatności (govulncheck)** pokazują na zielono *0 vulns*. Na czerwono z liczbą podatności, gdy Twój kod je wywołuje, a na żółto, gdy są tylko w zależnościach, których kod nie wywołuje. Czerwony jest też, gdy govulncheck się nie uruchomi albo nie jest zainstalowany. **Benchmarki** pokazują liczbę benchmarków, czas i największą zmianę względem poprzedniego biegu, a przy pierwszym biegu najwolniejszy benchmark. **Fuzz Testing** jest zielony z liczbą wykonań, gdy w zadanym czasie nic nie znalazł, a czerwony z nazwą testu, gdy fuzzing znalazł crash. Aktualizacja firmware nie jest potrzebna; hologram wymaga firmware 6.9.2 lub nowszego.

### Fixed / Naprawiono -- SunGO MacroPAD II

- **[EN]** With several VS Code windows open, every window ran the encoder actions and sent its own colors, icons and holograms to the pad, so one turn could run twice and the pad switched between the windows' states. Now only the VS Code window you used last handles the pad. Results from windows in the background, such as a finished build, do not reach the pad. When you switch to another VS Code window, the pad shows that window's colors, Go errors and encoder settings within about half a second. While you work in another app, the pad stays with the last VS Code window. If that window closes, another window takes the pad within 3 seconds. Other windows still see the pad on the Dashboard, the status bar and in the pad settings. No firmware update is needed.
- **[PL]** Przy kilku otwartych oknach VS Code każde okno wykonywało akcje enkoderów i wysyłało do pada własne kolory, ikony i hologramy, więc jeden obrót mógł zadziałać dwa razy, a pad przeskakiwał między stanami okien. Teraz pad obsługuje tylko okno VS Code, które ostatnio było aktywne. Wyniki z okien w tle, np. koniec builda, nie trafiają na pad. Po przejściu do innego okna VS Code pad w ciągu mniej więcej pół sekundy pokazuje jego kolory, błędy Go i ustawienia enkoderów. Gdy pracujesz w innym programie, pad zostaje przy ostatnim oknie VS Code. Jeśli to okno się zamknie, pad przejmie inne okno w ciągu 3 sekund. Pozostałe okna nadal widzą pad na Dashboardzie, belce statusu i w ustawieniach pada. Aktualizacja firmware nie jest potrzebna.

### Changed / Zmieniono -- Go RUN

- **[EN]** **Go RUN** now knows when your program really ends. The command runs through VS Code terminal shell integration in **SunGo Terminal** (PowerShell 7 on Windows, your `$SHELL` on Linux), which also gives the exit code. The status bar button stays yellow with **Go RUNNING...** until the program ends, with no time limit, so servers and GUI apps show as running. Pressing **Go RUN** on the status bar or the pad while the previous program is still running stops it with Ctrl+C, waits up to 3 seconds and starts it again. When the program ends, the pad screen shows a hologram: green **RUN OK** with *exit 0* and the run time, yellow *stopped (Ctrl+C)*, or red with the program's real exit code (for example *exit status 3* from `os.Exit(3)`; `go run` itself always returns 1), the panic message or `file:line` of a build error. Gopher shows the error too. If shell integration does not start in the terminal within a few seconds, Go RUN works as before: the command is typed into the terminal, everything returns to normal after 3 seconds and the pad shows no result. No firmware update is needed; the hologram needs firmware 6.9.2 or newer.
- **[PL]** **Go RUN** wie teraz, kiedy program naprawdę się kończy. Polecenie idzie przez shell integration terminala VS Code w **SunGo Terminal** (PowerShell 7 na Windows, Twój `$SHELL` na Linuksie), które podaje też kod wyjścia. Przycisk na belce zostaje żółty z **Go RUNNING...** aż do końca programu, bez limitu czasu, więc serwery i programy z GUI widać jako działające. Naciśnięcie **Go RUN** na belce albo na padzie, gdy poprzedni program jeszcze działa, przerywa go przez Ctrl+C, czeka do 3 sekund i uruchamia od nowa. Po końcu programu ekran pada pokazuje hologram: zielony **RUN OK** z *exit 0* i czasem działania, żółty *stopped (Ctrl+C)* albo czerwony z prawdziwym kodem wyjścia programu (np. *exit status 3* z `os.Exit(3)`; samo `go run` zawsze zwraca 1), komunikatem panic albo `plik:linia` błędu kompilacji. Gopher też pokazuje błąd. Jeśli shell integration nie ruszy w terminalu w ciągu kilku sekund, Go RUN działa jak dotąd: polecenie trafia do terminala, po 3 sekundach wszystko wraca do normy, a pad nie pokazuje wyniku. Aktualizacja firmware nie jest potrzebna; hologram wymaga firmware 6.9.2 lub nowszego.

### Changed / Zmieniono -- SunGO MacroPAD II

- **[EN]** Internal cleanup: what the connected pad can do (LCD icon, firmware update, A/B/C keys and their names, ENC0 mode, hologram) is now decided in one place, from the pad model and its firmware version. The pad works exactly as before. No firmware update is needed.
- **[PL]** Porządek wewnętrzny: to, co potrafi podłączony pad (ikona na LCD, aktualizacja firmware, klawisze A/B/C i ich nazwy, tryb ENC0, hologram), jest teraz ustalane w jednym miejscu, na podstawie modelu pada i wersji firmware. Pad działa dokładnie tak jak dotąd. Aktualizacja firmware nie jest potrzebna.

## [2.27.2] - 2026-11-15

### Added / Dodano -- SunGO MacroPAD II

- **[EN]** Key sets for keys **A**, **B** and **C** (up to 8). Each set has its own commands, LED colors and short names for the pad screen. Sets are edited in the pad settings, where each key has its own color field. Your current A/B/C setup becomes the first set. Keys 1–9 and their colors do not change.
- **[PL]** Sety dla klawiszy **A**, **B** i **C** (do 8). Każdy set ma własne komendy, kolory diod i krótkie nazwy na ekran pada. Sety edytujesz w ustawieniach pada, gdzie każdy klawisz ma własne pole koloru. Obecne ustawienie A/B/C staje się pierwszym setem. Klawisze 1–9 i ich kolory się nie zmieniają.

- **[EN]** Switch sets with the new **ABC** item on the status bar. Hover shows all sets with links, and the active set is green. Click a set name or the mark in front of it to switch; clicking the active set shows its hologram again. A click on the item opens a list you can use from the keyboard, also available as **SunGo: Select A/B/C key set** in the Command Palette.
- **[PL]** Sety przełączasz nową pozycją **ABC** na belce statusu. Po najechaniu widać wszystkie sety z linkami, a aktywny set jest zielony. Set włączasz kliknięciem nazwy albo znacznika przed nią; kliknięcie aktywnego setu pokazuje jego hologram jeszcze raz. Kliknięcie pozycji otwiera listę, którą obsłużysz z klawiatury, dostępną też jako **SunGo: Wybierz set klawiszy A/B/C** w palecie komend.

- **[EN]** After switching, the pad screen shows a hologram with the set name and the keys, for example *A = BUILD*. If the project has Go errors, the keys turn red again after the switch. No firmware update is needed; the hologram needs firmware 6.9.2 or newer.
- **[PL]** Po przełączeniu ekran pada pokazuje hologram z nazwą setu i klawiszami, np. *A = BUILD*. Jeśli w projekcie są błędy Go, klawisze po przełączeniu znów świecą na czerwono. Aktualizacja firmware nie jest potrzebna; hologram wymaga firmware 6.9.2 lub nowszego.

- **[EN]** After pressing A, B or C, the pad screen shows the name of the assigned tool instead of *TOOL A*.
- **[PL]** Po naciśnięciu A, B lub C ekran pada pokazuje nazwę przypisanego narzędzia zamiast *TOOL A*.

### Changed / Zmieniono -- SunGO MacroPAD II

- **[EN]** In the pad settings, **Encoder Configuration** takes only the space it needs, and **Firmware Update** is now below it, next to **Key Actions**.
- **[PL]** W ustawieniach pada **Encoder Configuration** zajmuje tylko tyle miejsca, ile potrzebuje, a **Firmware Update** jest teraz pod nim, obok **Key Actions**.

### Fixed / Naprawiono -- SunGO MacroPAD II

- **[EN]** In the pad settings, keys 10–12 without a saved color showed different colors than the pad. They now show the colors the pad actually uses.
- **[PL]** W ustawieniach pada klawisze 10–12 bez zapisanego koloru miały inne kolory niż na padzie. Teraz pokazują kolory, którymi pad naprawdę świeci.
- **[EN]** After closing VS Code, ENC0 stayed in **Assign** mode and did nothing in other apps until the pad was reconnected, although 2.18.0 promised the scroll wheel back. ENC0 now returns to scroll-wheel mode when VS Code closes. With several windows open, only the last window holding the pad does this, so closing one window does not take ENC0 from the others.
- **[PL]** Po zamknięciu VS Code ENC0 zostawał w trybie **Assign** i nie działał w innych programach aż do ponownego podłączenia pada, choć 2.18.0 obiecywało powrót rolki. Teraz ENC0 wraca do trybu rolki myszy po zamknięciu VS Code. Przy kilku otwartych oknach robi to tylko ostatnie okno, które trzyma pad, więc zamknięcie jednego okna nie zabiera ENC0 pozostałym.

### Changed / Zmieniono -- Agent Gophersun

- **[EN]** **Last builds** fits a narrow panel: each row shows the system, the version and a short age such as *8s*, *5m*, *8h* or *3d*. In a very narrow panel the system name is shortened. The file name is shown only when it has no version; the file name, size and full date are in the tooltip.
- **[PL]** **Last builds** mieści się w wąskim panelu: wiersz pokazuje system, wersję i krótki wiek, np. *8s*, *5m*, *8h* albo *3d*. W bardzo wąskim panelu nazwa systemu się skraca. Nazwa pliku pojawia się tylko wtedy, gdy nie ma w niej wersji; nazwa pliku, rozmiar i pełna data są w podpowiedzi.

---

## [2.27.1] - 2026-11-07

### Fixed / Naprawiono -- SunGO MacroPAD II

- **[EN]** Firmware update progress and error messages were always in Polish, also in the English version. They now follow the language of the extension.
- **[PL]** Komunikaty postępu i błędów aktualizacji firmware były zawsze po polsku, także w wersji angielskiej. Teraz są w języku wtyczki.

### Changed / Zmieniono -- Agent Gophersun

- **[EN]** The **Gopher Assistant** panel is now called **Agent Gophersun**, both in the section header in the sidebar and in the panel itself, and the 🐹 icon next to the name is gone. The panel stays where you put it.
- **[PL]** Panel **Gopher Assistant** nazywa się teraz **Agent Gophersun**, zarówno w nagłówku sekcji w panelu bocznym, jak i w samym panelu, a ikona 🐹 przy nazwie zniknęła. Panel zostaje tam, gdzie go ustawiłeś.

### Fixed / Naprawiono -- Gopher Assistant

- **[EN]** At VS Code startup, artifacts sometimes appeared at the bottom of the Gopher panel until Gopher loaded. Gopher now appears only when its graphics are ready.
- **[PL]** Przy starcie VS Code na dole panelu Gophera pojawiały się czasem artefakty, aż Gopher się wczytał. Teraz Gopher pokazuje się dopiero z gotową grafiką.

### Changed / Zmieniono -- Splash Screen

- **[EN]** New animated splash screen with Gophersun and the SunGO MacroPAD II. In 3 seconds the pad screen shows the new start screen, a firmware update and a test result hologram. In the background there is a galaxy like in the Dependency Graph, plus the binary composition donut and the build size bars. Agent Gophersun reminds you that it gives tips without AI and without the cloud. Texts follow the language of VS Code. The 3 seconds now count from the moment the screen has loaded, so it is no longer closed before it appears, and **What's New** opens only after it closes.
- **[PL]** Nowy, animowany ekran powitalny z Gophersunem i padem SunGO MacroPAD II. W 3 sekundy ekran pada pokazuje nowy ekran startowy, aktualizację firmware i hologram wyniku testów. W tle jest galaktyka jak w grafie zależności oraz donut składu binarki i słupki rozmiaru buildów. Agent Gophersun przypomina, że podpowiada bez AI i bez chmury. Napisy są w języku VS Code. 3 sekundy liczą się teraz od chwili, gdy ekran się wczyta, więc nie znika, zanim się pokaże, a **What's New** otwiera się dopiero po jego zamknięciu.

---

### Changed / Zmieniono -- Binary Analyzer

- **[EN]** The Binary Composition chart is now a thicker, tilted pseudo-3D donut with side walls and shading. Slices sit at different levels, which is only decoration and does not show size. The slice under the cursor rises one step. Exact values are in the report and the tooltip.
- **[PL]** Wykres składu binarki to teraz grubszy, pochylony donut pseudo-3D z bocznymi ściankami i cieniowaniem. Wycinki leżą na różnych poziomach, co jest tylko ozdobą i nie oznacza rozmiaru. Wycinek pod kursorem unosi się o jeden stopień. Dokładne wartości są w raporcie i w dymku.

- **[EN]** The Size History Trend is now a glowing 3D ribbon on a floor with a depth grid, and it draws itself from left to right. A section is orange when the binary grew and green when it shrank. The latest size is shown next to the last build, and the tooltip shows the size and the change. The empty legend is gone.
- **[PL]** Trend zmiany rozmiaru to teraz świecąca wstęga 3D na podłodze z siatką w głąb, która rysuje się od lewej do prawej. Fragment wstęgi jest pomarańczowy, gdy binarka urosła, a zielony, gdy zmalała. Aktualny rozmiar widać przy ostatnim buildzie, a dymek pokazuje rozmiar i zmianę. Pustej legendy już nie ma.

### Changed / Zmieniono -- Dependency Graph

- **[EN]** The Dependency Graph is now a galaxy: your project is the sun and dependencies sit on orbits by distance from it. Hover a node to see its path to the project with light moving along it. New nodes grow out of the one you click. A dragged node pulls its neighbors, and they spring back to their orbits when you let go. External and internal graphs are now in tabs and use the whole window, with search (press `/`).
- **[PL]** Graf zależności to teraz galaktyka: projekt jest słońcem, a zależności leżą na orbitach według odległości od niego. Po najechaniu na węzeł świeci jego droga do projektu i biegnie po niej światło. Nowe węzły wyrastają z klikniętego. Przeciągnięty węzeł ciągnie sąsiadów, a po puszczeniu wracają na orbity jak na sprężynie. Graf zewnętrzny i wewnętrzny są teraz w zakładkach i zajmują całe okno, a do tego jest wyszukiwarka (klawisz `/`).

### Fixed / Naprawiono -- Dependency Graph

- **[EN]** Modules marked `// indirect` in `go.mod` are no longer shown as direct dependencies, and `go` and `toolchain` are no longer shown as modules.
- **[PL]** Moduły oznaczone w `go.mod` jako `// indirect` nie są już pokazywane jako zależności bezpośrednie, a `go` i `toolchain` nie są już pokazywane jako moduły.

- **[EN]** Expanding a node no longer rearranges the graph or resets the zoom, and double-click always opens pkg.go.dev.
- **[PL]** Rozwijanie węzła nie przestawia już grafu i nie resetuje zoomu, a podwójne kliknięcie zawsze otwiera pkg.go.dev.

- **[EN]** Opening the graph for another project while the panel is open now loads that project.
- **[PL]** Otwarcie grafu dla innego projektu przy otwartym panelu wczytuje teraz ten projekt.

## [2.27.0] - 2026-11-06

### Added / Dodano -- SunGO MacroPAD II

- **[EN]** When a tool finishes, the pad LCD shows its result as a hologram for 5 seconds: a title in green (success), yellow (remarks) or red (error) and up to three lines of details, such as the binary size, `14/14 passed` or `main.go:42`. This works for Go Build, Go Fmt, Import All, Test, go vet, Code Review and Sign. It requires MacroPAD II with firmware 7.0.0. MacroPAD I and older firmware show only the tool icon, as before.
- **[PL]** Po zakończeniu pracy narzędzia LCD pada pokazuje wynik jako hologram przez 5 sekund: tytuł na zielono (sukces), żółto (uwagi) lub czerwono (błąd) i do trzech wierszy szczegółów, np. rozmiar binarki, `14/14 passed` albo `main.go:42`. Dotyczy to Go Build, Go Fmt, Import All, Test, go vet, Code Review i Sign. Wymaga MacroPAD II z firmware 7.0.0. MacroPAD I i starszy firmware pokazują tylko ikonę narzędzia, jak dotąd.

- **[EN]** The hologram also shows the result of Remote Build (SSH) for Linux and Windows, of the Android build and of the adb install: size, time and host, or what failed. A Linux build whose app package failed is shown in yellow.
- **[PL]** Hologram pokazuje też wynik Remote Build (SSH) dla Linuksa i Windows, buildu Androida i instalacji przez adb: rozmiar, czas i host albo to, co się nie udało. Build linuksowy, którego paczka aplikacji się nie udała, jest pokazywany na żółto.

- **[EN]** New GitHub issues appear on the pad as a short hologram: the issue number and title, or how many are new or open. It waits until a tool result has been on screen for its full 5 seconds.
- **[PL]** Nowe issues z GitHuba pojawiają się na padzie jako krótki hologram: numer i tytuł issue albo liczba nowych lub otwartych. Czeka, aż wynik narzędzia będzie na ekranie pełne 5 sekund.

### Changed / Zmieniono -- Gopher Assistant

- **[EN]** A new **Gophersun** replaces the old Gopher in the panel. It is a furry character made of 32 image layers (WebP, 92 KB) animated with CSS, with its own animation for each of the 10 states, idle moments (yawn, stretch, coffee, sleep), and reactions to GitHub and clicks. Three quick clicks make Gopher hop with happy eyes under falling confetti.
- **[PL]** W panelu zamiast starego Gophera jest nowy **Gophersun**. To futrzasta postać z 32 warstw obrazu (WebP, 92 KB) animowanych w CSS, z własną animacją każdego z 10 stanów, przerywnikami w bezczynności (ziewanie, przeciąganie, kawa, sen) i reakcjami na GitHuba i kliknięcia. Po trzech szybkich kliknięciach Gopher podskakuje z wesołymi oczami, a z góry leci konfetti.

- **[EN]** The animation runs at 24 frames per second and stops while the panel is hidden, which saves CPU. With reduced motion turned on in the system, Gopher stands still. Any new event wakes a sleeping Gopher: a state change, a GitHub reaction, a click or a new message.
- **[PL]** Animacja ma 24 klatki na sekundę i zatrzymuje się, gdy panel jest ukryty, co oszczędza procesor. Przy włączonym w systemie ograniczeniu ruchu Gopher stoi nieruchomo. Śpiącego Gophera budzi każde nowe zdarzenie: zmiana stanu, reakcja na GitHuba, kliknięcie i nowy dymek.

- **[EN]** **go mod tidy** and **Import All** have a new animation: in the hologram, module packages slide onto shelves, unneeded ones fly out, then a ✓ appears. It has its own pink color, and the status bar and badge show it as work in progress. Code Review also has its own scene (a diff in the hologram) and its own name in the badge and status bar. Before, it looked the same as go vet.
- **[PL]** **go mod tidy** i **Import All** mają nową animację: w hologramie paczki modułów wjeżdżają na regały, niepotrzebne wylatują, a na końcu pojawia się ✓. Ma własny różowy kolor, a pasek stanu i plakietka pokazują ją jako pracę w toku. Code Review też ma własną scenę (diff w hologramie) i własną nazwę na plakietce i pasku stanu. Wcześniej wyglądał tak samo jak go vet.

- **[EN]** The go fmt and go mod tidy scenes always play to the end, even if the command finishes at once. The result and its message appear right after the scene.
- **[PL]** Sceny go fmt i go mod tidy zawsze grają do końca, nawet gdy komenda kończy się od razu. Wynik i jego dymek pojawiają się zaraz po scenie.

- **[EN]** While Gopher works, the bubble shows jokes about the current job: go fmt, Import All and go mod tidy, build, run, test, signing, go vet and Code Review. They change every 8 seconds until the job ends. A click reaction or a hint stays on screen for the full 8 seconds.
- **[PL]** Podczas pracy Gopher pokazuje w dymku żarty o tym, co właśnie robi: go fmt, Import All i go mod tidy, build, run, test, podpisywanie, go vet i Code Review. Zmieniają się co 8 sekund, aż zadanie się skończy. Reakcja na kliknięcie albo wskazówka zostaje na ekranie pełne 8 sekund.

- **[EN]** The speech bubble now grows upward from a fixed bottom edge, so Gopher no longer moves when the text changes. Space is reserved for 4 lines and the hint. Longer text ends with "…", and the full text is in the tooltip.
- **[PL]** Dymek rośnie teraz do góry od stałej dolnej krawędzi, więc Gopher nie przesuwa się przy zmianie tekstu. Miejsce jest zarezerwowane na 4 wiersze i podpowiedź. Dłuższy tekst kończy się „…”, a pełna treść jest w podpowiedzi po najechaniu.

- **[EN]** The status line under Gopher now says "error!" or "done – no errors". It used to say "compilation error!" or "build succeeded" after every tool, including tests.
- **[PL]** Linia stanu pod Gopherem mówi teraz „błąd!” albo „gotowe – bez błędów”. Wcześniej po każdym narzędziu, także po testach, było tam „błąd kompilacji!” albo „build zakończony”.

### Changed / Zmieniono -- Go Fmt

- **[EN]** Go Fmt no longer runs in the terminal, so it knows its result. The list of formatted files goes to the **SunGo: Build** output panel, which opens by itself only when formatting fails.
- **[PL]** Go Fmt nie działa już w terminalu, dzięki czemu zna swój wynik. Lista sformatowanych plików trafia do panelu wyjścia **SunGo: Build**, który otwiera się sam tylko wtedy, gdy formatowanie się nie uda.

### Changed / Zmieniono -- Binary Analyzer

- **[EN]** Each row of the Byte-Watch Report now also shows an estimated size in KB or MB (marked with `~`). It counts the bytes in the file and leaves out memory reserved at startup (BSS).
- **[PL]** Każdy wiersz raportu Byte-Watch pokazuje też szacunkowy rozmiar w KB lub MB (oznaczony `~`). Liczone są bajty w pliku, bez pamięci rezerwowanej przy starcie (BSS).

- **[EN]** The labels under the Binary Composition chart now use the color of their slice and replace the legend. Click a label to show or hide a slice. A hidden slice has a gray, crossed-out label. Go Runtime is hidden by default, so smaller items are easier to see. You can turn it back on, and it stays in the report.
- **[PL]** Opisy pod wykresem składu binarki mają kolor swojego wycinka i zastępują legendę. Kliknięcie opisu pokazuje albo ukrywa wycinek. Ukryty wycinek ma szary, przekreślony opis. Go Runtime jest domyślnie ukryty, dzięki czemu lepiej widać mniejsze pozycje. Można go włączyć, a w raporcie zostaje.

- **[EN]** `External C / Libs` is now called **Other (unclassified)** and appears only in the report, with a description. This item holds every symbol the analyzer does not recognize, not only C code, so it can appear in projects with no C of your own. If the binary uses cgo, the item is called **C/C++ (cgo)** and also appears on the chart.
- **[PL]** `External C / Libs` nazywa się teraz **Inne (nierozpoznane)** i jest tylko w raporcie, z opisem. Ta pozycja obejmuje wszystkie symbole, których analizator nie rozpoznaje, nie tylko kod C, więc może się pojawić w projektach bez własnego C. Gdy binarka używa cgo, pozycja nazywa się **C/C++ (cgo)** i jest też na wykresie.

- **[EN]** Report percentages and chart slices now use the bytes in the file. Before, memory reserved at startup (BSS) made Go Runtime look much larger, and the last row was rounded up to reach 100%. Items under 1% now show `<1%`.
- **[PL]** Procenty w raporcie i wycinki wykresu liczone są teraz z bajtów w pliku. Wcześniej pamięć rezerwowana przy starcie (BSS) mocno zawyżała Go Runtime, a ostatni wiersz był dopełniany do 100%. Pozycje poniżej 1% pokazują `<1%`.

- **[EN]** The 0-1.0 axis and the grid behind the Binary Composition chart are gone. They were left over from the history chart.
- **[PL]** Za wykresem składu binarki nie ma już osi 0-1.0 ani siatki. Zostały one po wykresie historii.

### Improved / Usprawniono -- Interface Navigator

- **[EN]** The **Interface Navigator (Refresh)** message now says what was found: the number of interfaces, implementing types and scanned `.go` files. If the project has no interfaces with methods, you get a warning instead of "refreshed". It also warns when `editor.codeLens` is off.
- **[PL]** Dymek **Interface Navigator (Refresh)** mówi teraz, co znaleziono: liczbę interfejsów, typów implementujących i sprawdzonych plików `.go`. Gdy w projekcie nie ma interfejsów z metodami, zamiast „odświeżono” pojawia się ostrzeżenie. Ostrzega też, gdy `editor.codeLens` jest wyłączone.

- **[EN]** After a refresh, a frame under Gopher shows what was found. It updates when you save a `.go` file and stays until you close it with ✕.
- **[PL]** Po odświeżeniu pod Gopherem pojawia się ramka z tym, co znaleziono. Aktualizuje się przy zapisie pliku `.go` i zostaje, aż zamkniesz ją przyciskiem ✕.

- **[EN]** Interface Navigator now counts methods a struct gets by embedding another struct or interface from the project, also through several levels and across packages.
- **[PL]** Interface Navigator liczy teraz metody, które struct dostaje przez osadzenie innego structa lub interfejsu z projektu, także przez kilka poziomów i między pakietami.

### Fixed / Naprawiono -- Test

- **[EN]** Gopher now reacts to the test result. Before, it checked only for errors in the editor, so it celebrated even when tests failed. It now says how many tests failed and names the first one, or shows why the tests did not finish. If there are no tests, it says so instead of celebrating.
- **[PL]** Gopher reaguje teraz na wynik testów. Wcześniej sprawdzał tylko błędy w edytorze, więc cieszył się także po nieudanych testach. Teraz podaje, ile testów się nie udało i który był pierwszy, albo pokazuje, dlaczego testy nie doszły do końca. Gdy testów nie ma, mówi o tym zamiast się cieszyć.

- **[EN]** The pad color and Gopher now wait until the tests really finish. Before, they ended after about a second, even when tests were still running, and a second run could start on top of the first one.
- **[PL]** Kolor pada i Gopher czekają teraz na faktyczny koniec testów. Wcześniej kończyły po około sekundzie, nawet gdy testy jeszcze trwały, a drugi przebieg mógł wystartować na pierwszym.

- **[EN]** Large test runs could lose some tests from the Test Center counts, because a result line split across two data chunks was dropped. All results are now counted.
- **[PL]** Przy dużych przebiegach testów Centrum Testów mogło nie policzyć części testów, bo linia wyniku rozcięta między dwa kawałki danych przepadała. Teraz liczone są wszystkie wyniki.

- **[EN]** A missing Go installation no longer causes an unhandled error when running tests.
- **[PL]** Brak zainstalowanego Go nie powoduje już nieobsłużonego błędu przy uruchamianiu testów.

### Fixed / Naprawiono -- Interface Navigator

- **[EN]** Interface Navigator no longer shows a false "No implementations found" for methods with an unnamed receiver (`func (T) Name()`), for types from another package (`skills.Result`) or for results using `interface{}`.
- **[PL]** Interface Navigator nie pokazuje już fałszywego „No implementations found” przy metodach z odbiornikiem bez nazwy (`func (T) Name()`), przy typach z innego pakietu (`skills.Result`) ani przy wynikach z `interface{}`.

- **[EN]** A struct that shares its name with an interface from another package no longer gets that interface's label.
- **[PL]** Struct o tej samej nazwie co interfejs z innego pakietu nie dostaje już etykiety tego interfejsu.

### Fixed / Naprawiono -- SunGO MacroPAD II

- **[EN]** Firmware update from the pad settings could stop without any message once the pad entered the bootloader, leaving only the `RPI-RP2` drive window open. This happened mainly on Linux, where the drive takes longer to appear. The settings window now stays open during the update and the file is copied to the drive.
- **[PL]** Aktualizacja firmware z ustawień pada potrafiła zatrzymać się bez komunikatu, gdy pad wszedł w bootloader, i zostawało tylko okno dysku `RPI-RP2`. Dotyczyło to głównie Linuksa, gdzie dysk pojawia się wolniej. Okno ustawień zostaje teraz otwarte w trakcie aktualizacji, a plik jest kopiowany na dysk.
- **[EN]** On Linux and macOS the firmware file is now forced out to the drive, and on Linux the drive is also found when mounted as `RPI-RP21`. An empty folder left by an earlier mount no longer counts as the drive.
- **[PL]** Na Linuksie i macOS plik firmware jest teraz wymuszony na dysk, a na Linuksie dysk jest znajdowany także jako `RPI-RP21`. Pusty katalog po wcześniejszym montowaniu nie jest już brany za dysk.

### Removed / Usunięto -- Home

- **[EN]** The 🐹 icon on the Home dashboard and the **Gopher Wisdom** command are gone, along with the ASCII Gopher they printed in the "SunGo Gopher" output channel. They were older than the animated Gopher. For Go tips, click the speech bubble or the **🐹 Gopher Wisdom** button in the Gopher panel.
- **[PL]** Z dashboardu Home zniknęła ikona 🐹, a z palety poleceń komenda **Gopher Wisdom**. Razem z nimi zniknął Gopher ASCII, którego wypisywały w kanale wyjścia "SunGo Gopher". Powstały one przed animowanym Gopherem. Porady o Go nadal daje kliknięcie dymka albo przycisku **🐹 Gopher Wisdom** w panelu Gophera.

## [2.26.5] - 2026-11-03

### Changed / Zmieniono -- Home

- **[EN]** The **Active projects** card on Home now spans the full width and shows three terminal-style panels side by side: **⚠ special**, **★ favorites** and **🕘 recent**. Each panel shows 6 rows and scrolls the rest. A row opens the project on click (or Enter), shows when it was last opened and has a ☆/★ to pin or unpin it right from Home. The active project is green with a ● dot, and the tooltip shows the full path. Under the card, Installed Tools is on the left and Security & System with Support below it on the right, both columns ending at the same height. The **+ New Go Project** button was removed from the card – it is still in the title bar and on the pad.
- **[PL]** Karta **Masz aktywne projekty** na Home zajmuje teraz całą szerokość i pokazuje trzy panele w stylu terminala obok siebie: **⚠ special**, **★ ulubione** i **🕘 ostatnie**. Każdy panel pokazuje 6 wierszy, resztę się przewija. Kliknięcie wiersza (albo Enter) otwiera projekt, wiersz pokazuje, kiedy projekt był ostatnio otwarty, i ma ☆/★ do przypinania lub odpinania prosto z Home. Aktywny projekt jest zielony z kropką ●, a podpowiedź pokazuje pełną ścieżkę. Pod kartą po lewej są Zainstalowane narzędzia, a po prawej Bezpieczeństwo i system, pod nim Wsparcie – obie kolumny kończą się na tej samej wysokości. Przycisk **+ Nowy projekt Go** zniknął z karty – nadal jest w belce i na padzie.

### Fixed / Naprawiono -- Home

- **[EN]** "Recent" projects are really the recently opened ones now (up to 15, no duplicates). Before, Home showed the last 5 folders in alphabetical order, and after removing favorites from them there were sometimes only 1–2 left.
- **[PL]** „Ostatnie” projekty to teraz naprawdę ostatnio otwierane (do 15, bez duplikatów). Wcześniej Home pokazywał 5 ostatnich folderów alfabetycznie, a po odjęciu ulubionych zostawało czasem 1–2.

- **[EN]** The project panels appear right after opening Home and refresh on their own after pinning or unpinning in the sidebar – they no longer wait for the tool check (go, gcc, git) or the Refresh Status button.
- **[PL]** Panele projektów pojawiają się od razu po otwarciu Home i same się odświeżają po przypięciu lub odpięciu w panelu bocznym – nie czekają już na sprawdzanie narzędzi (go, gcc, git) ani na przycisk Odśwież status.

- **[EN]** Deleting a project from disk also removes it from favorites, special projects and recent ones. Before, a new folder with the same name came back as a favorite.
- **[PL]** Usunięcie projektu z dysku usuwa go też z ulubionych, specjalnych i ostatnich. Wcześniej nowy folder o tej samej nazwie wracał jako ulubiony.

## [2.26.4] - 2026-11-03

### Fixed / Naprawiono -- Translations / Tłumaczenia

- **[EN]** The English translation file now has all 58 texts of **Remote Build** (`remote.*`) – until now they were only in the Polish file and English came from fallbacks in the code. Both translation files have the same keys again.
- **[PL]** Angielski plik tłumaczeń ma teraz wszystkie 58 tekstów **Zdalnego buildu** (`remote.*`) – do tej pory były tylko w pliku polskim, a angielski brał się z tekstów zapasowych w kodzie. Oba pliki tłumaczeń mają znowu te same klucze.

### Changed / Zmieniono -- Cleanup / Porządki

- **[EN]** Fewer debug messages in the developer console: Code Review no longer prints every tool command and its full output, and the pad no longer logs every queued command, key color and ignored duplicate. Pad connection events and errors are still logged.
- **[PL]** Mniej komunikatów debugowania w konsoli deweloperskiej: Code Review nie wypisuje już każdej komendy narzędzia i jej pełnego wyniku, a pad nie loguje każdej komendy w kolejce, koloru klawisza i pominiętego duplikatu. Zdarzenia połączenia pada i błędy są nadal logowane.

- **[EN]** The extension starts only after VS Code has finished starting (the extra activation on opening a Go file was redundant), and the unused `@types/node-hid` package was removed – `node-hid` 3.x has its own types.
- **[PL]** Wtyczka startuje dopiero po zakończeniu startu VS Code (dodatkowa aktywacja przy otwarciu pliku Go była zbędna), a nieużywany pakiet `@types/node-hid` został usunięty – `node-hid` 3.x ma własne typy.

## [2.26.3] - 2026-11-01

### Changed / Zmieniono -- Gopher

- **[EN]** Removed the old "running..." progress bar from the Gopher panel code – since 2.26.1 no state showed it (run and test have their own props). No visible change.
- **[PL]** Usunięto z kodu panelu Gophera stary pasek postępu „running...” – od 2.26.1 nie pokazywał go żaden stan (run i test mają własne rekwizyty). Bez widocznych zmian.

- **[EN]** After a failed code signing Gopher goes back to rest after 5 s instead of staying in the error pose until the next action. If something else changes his state in the meantime (e.g. a build starts), he is left alone.
- **[PL]** Po nieudanym podpisaniu kodu Gopher po 5 s wraca do spoczynku zamiast tkwić w pozie błędu aż do następnej akcji. Jeśli w międzyczasie coś innego zmieni jego stan (np. ruszy build), zostaje nietknięty.

### Performance / Wydajność -- Dependencies / Zależności

- **[EN]** Opening a VS Code window no longer runs `go list -u -m -json all` (a network query to the module proxy) every time. The result of the last check is remembered per project together with a fingerprint of `go.mod` and `go.sum`; if they have not changed and the last check is less than 6 h old, Gopher 🧩 shows the remembered result right away. A change to `go.mod` and the ⟳ button still check immediately, and each new version is still announced only once.
- **[PL]** Otwarcie okna VS Code nie uruchamia już za każdym razem `go list -u -m -json all` (zapytanie sieciowe do proxy modułów). Wynik ostatniego sprawdzenia jest zapamiętywany per projekt razem z odciskiem `go.mod` i `go.sum`; jeśli się nie zmieniły, a od sprawdzenia minęło mniej niż 6 h, Gopher 🧩 od razu pokazuje zapamiętany wynik. Zmiana `go.mod` i przycisk ⟳ nadal sprawdzają od razu, a każda nowa wersja jest nadal ogłaszana tylko raz.

### Performance / Wydajność -- SunGO MacroPAD

- **[EN]** Connecting the pad no longer freezes VS Code for about a second on Windows – checking (and, if needed, extending) the user PATH for the `sungo` launcher now runs in the background instead of two blocking PowerShell calls.
- **[PL]** Podłączenie pada nie zamraża już VS Code na około sekundę w Windows – sprawdzanie (i w razie potrzeby uzupełnianie) PATH użytkownika dla skrótu `sungo` działa teraz w tle zamiast dwóch blokujących wywołań PowerShella.

### Performance / Wydajność -- Tools / Narzędzia

- **[EN]** More external programs run in the background instead of blocking the editor: `git status` / `git rev-parse` when publishing to a repository, the Graphviz check (`dot -V`) in pprof, and `go tool nm` for the binary size analysis (Bin Watcher and the symbol snapshot for Build Diff after a build). The `nm` result is still cached per binary.
- **[PL]** Kolejne zewnętrzne programy działają w tle zamiast blokować edytor: `git status` / `git rev-parse` przy publikacji do repozytorium, sprawdzanie Graphviza (`dot -V`) w pprof oraz `go tool nm` przy analizie rozmiaru binarki (Bin Watcher i snapshot symboli dla Build Diff po buildzie). Wynik `nm` jest nadal cache'owany per binarka.

### Fixed / Naprawiono -- SunGO MacroPAD

- **[EN]** The **User 5** and **User 6** buttons in the MacroPAD II settings did nothing (a script error) when no scheme had been saved in that slot yet. They now fall back to the default colors.
- **[PL]** Przyciski **User 5** i **User 6** w ustawieniach MacroPAD II nic nie robiły (błąd skryptu), gdy w danym slocie nie zapisano jeszcze schematu. Teraz używają domyślnych kolorów.

### Fixed / Naprawiono -- Code Review

- **[EN]** After opening the Code Review window the pad stayed yellow and Gopher stayed in "analysing" mode even after the window was closed, until another action. Closing the window (X) now brings the pad and Gopher back to normal if the analysis was still running or ended with issues (unless something else has changed Gopher's state in the meantime). A failed analysis also turns the pad off instead of leaving it yellow, and a result that arrives after the window was closed no longer changes Gopher or the pad.
- **[PL]** Po otwarciu okna Code Review pad zostawał żółty, a Gopher w trybie „analizuję” nawet po zamknięciu okna – aż do innej akcji. Zamknięcie okna (X) przywraca teraz normalny stan pada i Gophera, jeśli analiza jeszcze trwała albo skończyła się znalezionymi problemami (chyba że w międzyczasie coś innego zmieniło stan Gophera). Nieudana analiza też gasi pad zamiast zostawiać go żółtym, a wynik, który przyjdzie po zamknięciu okna, nie zmienia już Gophera ani pada.

### Fixed / Naprawiono -- pprof

- **[EN]** The **Copy** buttons for the profiling snippets copied the code but never showed "✅ Copied!". The confirmation now appears and the button returns to its original (translated) label after 2 s.
- **[PL]** Przyciski **Copy** przy fragmentach kodu do profilowania kopiowały kod, ale nigdy nie pokazywały „✅ Copied!”. Potwierdzenie teraz się pojawia, a przycisk po 2 s wraca do swojej pierwotnej (przetłumaczonej) etykiety.

## [2.26.2] - 2026-11-01

### Changed / Zmieniono -- Gopher

- **[EN]** When Gopher dozes off, his bubble snores too: **z → zz → zzz → zzzZZZ 💤** in a loop. Waking him up (a click, a new message or a new state) brings back the previous bubble text.
- **[PL]** Gdy Gopher przysypia, dymek też chrapie: **z → zz → zzz → zzzZZZ 💤** w kółko. Obudzenie (kliknięcie, nowa wiadomość albo nowy stan) przywraca poprzednią treść dymka.

### Fixed / Naprawiono -- Gopher

- **[EN]** The triple-click surprise (easter egg) stopped halfway – no spin and no confetti – once the bubble had changed at least once since the panel opened. It now always plays to the end.
- **[PL]** Niespodzianka po potrójnym kliknięciu (easter egg) urywała się w połowie – bez obrotu i konfetti – gdy dymek choć raz się zmienił od otwarcia panelu. Teraz zawsze odgrywa się do końca.

- **[EN]** Errors shown in the editor no longer interrupt Gopher while he is building, running, testing, vetting, formatting or signing – previously the pad's diagnostics handler forced him to idle/error in the middle of the task, mixed up his bubbles and broke the daily stats (a build could end uncounted, and an editor error was counted as a compile error). Gopher now reacts to editor errors only on his own and only when he is not busy, and no longer swaps his bubble on every keystroke while errors stay.
- **[PL]** Błędy pokazywane w edytorze nie przerywają już Gophera, gdy buduje, uruchamia, testuje, sprawdza (vet), formatuje albo podpisuje – wcześniej handler diagnostyki pada wymuszał w trakcie zadania stan idle/error, mieszał dymki i psuł statystyki dnia (build potrafił się skończyć niepoliczony, a błąd w edytorze liczył się jako błąd kompilacji). Gopher reaguje teraz na błędy w edytorze sam i tylko wtedy, gdy nie jest zajęty, a przy utrzymujących się błędach nie zmienia dymka przy każdym naciśnięciu klawisza.

### Performance / Wydajność -- SunGO MacroPAD

- **[EN]** Typing in the editor no longer stutters when the pad is not connected. Every diagnostics change (i.e. almost every keystroke) tried to reopen the pad, and each attempt froze the extension host for ~70–80 ms while scanning all USB HID devices. The pad LED now gets a command only when the error state actually changes (errors appear / disappear), and reopening a lost connection is tried at most once every 5 s – a freshly plugged-in pad is still picked up by the regular check.
- **[PL]** Pisanie w edytorze nie przycina się już, gdy pad nie jest podłączony. Każda zmiana diagnostyki (czyli prawie każde naciśnięcie klawisza) próbowała ponownie otworzyć pad, a każda próba zamrażała Extension Host na ~70–80 ms podczas przeszukiwania wszystkich urządzeń USB HID. Dioda pada dostaje teraz komendę tylko wtedy, gdy stan błędów faktycznie się zmienia (błędy się pojawią / znikną), a ponowne otwarcie zerwanego połączenia jest próbowane najwyżej raz na 5 s – świeżo podłączony pad nadal wykrywa regularne sprawdzanie.

- **[EN]** The pad check every 3 s now scans USB HID devices in the background instead of blocking VS Code each time (~70–80 ms on a PC with many HID devices, for every user – with or without the pad). Checks never overlap.
- **[PL]** Sprawdzanie pada co 3 s przeszukuje teraz urządzenia USB HID w tle zamiast za każdym razem blokować VS Code (~70–80 ms na PC z wieloma urządzeniami HID, u każdego użytkownika – z padem i bez). Kolejne sprawdzenia nigdy się nie nakładają.

---

## [2.26.1] - 2026-11-01

### Changed / Zmieniono -- New Gopher animations / Nowe animacje Gophera

- **[EN]** **Idle:** Gopher keeps reading his book, but every 20–40 s he does something small: yawns, stretches or sips coffee from a mug. After 5 minutes without any activity he dozes off (eyes closed, nodding, floating "Zzz"); a click or any new state wakes him up.
- **[PL]** **Bezczynność:** Gopher dalej czyta książkę, ale co 20–40 s robi coś drobnego: ziewa, przeciąga się albo pije łyk kawy z kubka. Po 5 minutach bez żadnej aktywności przysypia (zamknięte oczy, kiwanie głową, unoszące się „Zzz”); budzi go kliknięcie albo każdy nowy stan.

- **[EN]** **Build:** Gopher rhythmically strikes the gear with a wrench – sparks fly at every hit – and a second, small gear turns the other way. The matrix rain stays, but lighter.
- **[PL]** **Build:** Gopher rytmicznie uderza kluczem w trybik – przy każdym uderzeniu lecą iskry – a drugi, mały trybik kręci się w przeciwną stronę. Matrix rain zostaje, ale jest lżejszy.

- **[EN]** **Code signing (new state):** during **Sign** Gopher signs a sheet of paper with a pen and stamps it **OK**, then shows the result (✓ OK or error). Signing does not count towards the day stats.
- **[PL]** **Podpisywanie kodu (nowy stan):** podczas **Sign** Gopher podpisuje kartkę piórem i przybija pieczątkę **OK**, potem pokazuje wynik (✓ OK albo błąd). Podpisywanie nie liczy się do statystyk dnia.

- **[EN]** **Run** and **Test** no longer look the same. Run: a bigger laptop on Gopher's lap with scrolling log lines and a blinking `▶_` cursor, Gopher taps his foot. Test: a clipboard with a checklist – ✓ marks appear one by one while a magnifier moves over the rows; when tests fail a red ✗ appears first, then Gopher cries.
- **[PL]** **Run** i **Test** nie wyglądają już tak samo. Run: większy laptop na kolanach Gophera z przewijanymi linijkami logów i mrugającym kursorem `▶_`, Gopher buja stopą. Test: schowek z checklistą – kolejne ✓ pojawiają się po kolei, a lupa przesuwa się po wierszach; gdy testy nie przejdą, najpierw pojawia się czerwony ✗, potem Gopher płacze.

- **[EN]** **GitHub reactions:** together with the bubble, Gopher briefly (about 3 s, in any state) reacts to events: an envelope with a red **!** for new issues and review requests, a 📥 parcel for a new commit on GitHub, a thumbs-up for green CI and a facepalm with ✗ for failed CI. Reactions do not change his state.
- **[PL]** **Reakcje na GitHuba:** razem z dymkiem Gopher na chwilę (ok. 3 s, w każdym stanie) reaguje na zdarzenia: koperta z czerwonym **!** przy nowych issues i prośbach o review, paczka 📥 przy nowym commicie na GitHubie, kciuk w górę przy zielonym CI i facepalm z ✗ przy nieudanym CI. Reakcje nie zmieniają jego stanu.

- **[EN]** Switching between states is smooth (props, eyes and mouth cross-fade instead of jumping). With the system **reduce motion** setting Gopher shows static poses – no matrix rain, confetti, interludes or reactions.
- **[PL]** Przejścia między stanami są płynne (rekwizyty, oczy i usta przenikają się zamiast przeskakiwać). Przy systemowym ustawieniu **ograniczania ruchu** Gopher pokazuje statyczne pozy – bez matrix rain, konfetti, przerywników i reakcji.

### Fixed / Naprawiono -- Gopher

- **[EN]** Gopher's arms never moved during **build** and **go vet** / **Code Review** – the animation was set in a way SVG elements ignore. They move now.
- **[PL]** Łapki Gophera nigdy się nie ruszały podczas **build** i **go vet** / **Code Review** – animacja była ustawiana w sposób, który elementy SVG ignorują. Teraz się ruszają.

- **[EN]** The gear on Gopher's belly wobbled because it rotated around the wrong point; it now turns around its own centre.
- **[PL]** Trybik na brzuchu Gophera chybotał się, bo obracał się wokół złego punktu; teraz kręci się wokół własnego środka.

---

## [2.26.0] - 2026-10-29

### Added / Dodano -- GitHub Issues, repository state and last builds in the Gopher Assistant / GitHub Issues, stan repozytorium i ostatnie buildy w panelu Gopher Assistant

- **[EN]** Under Gopher, a **📦 Last builds** box shows the newest file for each system found in `bin/`: **Windows** (`bin/*.exe`, `bin/windows/`), **Linux** (`bin/linux/`, binary or AppImage) and **Android** (`bin/android/*.apk`) – name, version from the file name, how long ago. A version different from `src/main.go` is shown in orange (rebuild). Clicking a row shows the file in its folder, the title opens `bin/`. Updates by itself after each build; hidden when `bin/` has no builds.
- **[PL]** Pod Gopherem ramka **📦 Ostatnie buildy** pokazuje najnowszy plik dla każdego systemu znalezionego w `bin/`: **Windows** (`bin/*.exe`, `bin/windows/`), **Linux** (`bin/linux/`, binarka albo AppImage) i **Android** (`bin/android/*.apk`) – nazwa, wersja z nazwy pliku, jak dawno. Wersja inna niż w `src/main.go` jest na pomarańczowo (do przebudowania). Kliknięcie wiersza pokazuje plik w folderze, tytuł otwiera `bin/`. Odświeża się sama po każdym buildzie; ukryta, gdy w `bin/` nie ma buildów.

- **[EN]** When the open project has a GitHub repository (remote `origin` on github.com, read from VS Code's built-in Git), the Gopher Assistant panel gets an **🐞 Issues** section: number, title, labels and comment count; click opens the issue on GitHub. Buttons: **open / closed** filter, **⟳ Refresh**, **＋ New issue** (opens GitHub), the repository name opens the issue list. The section can be collapsed and is hidden for projects without a GitHub repo. The list refreshes itself every 5 minutes.
- **[PL]** Gdy otwarty projekt ma repozytorium na GitHubie (remote `origin` na github.com, odczytywany z wbudowanego Gita w VS Code), panel Gopher Assistant dostaje sekcję **🐞 Issues**: numer, tytuł, etykiety i liczba komentarzy; kliknięcie otwiera issue na GitHubie. Przyciski: filtr **otwarte / zamknięte**, **⟳ Odśwież**, **＋ Nowe issue** (otwiera GitHuba), nazwa repozytorium otwiera listę issues. Sekcję można zwinąć, a dla projektów bez repo na GitHubie jest ukryta. Lista odświeża się sama co 5 minut.

- **[EN]** A **GitHub icon** next to the Gopher status badge shows the number of open issues and **blinks** while there are any; clicking it expands the list. Gopher also says it in his bubble: how many issues are open when the project is opened, and which issues are **new** since last time (new ones are marked in the list until opened). During a build or a compilation error the message waits until Gopher is idle again.
- **[PL]** **Ikonka GitHuba** obok znacznika stanu Gophera pokazuje liczbę otwartych issues i **miga**, dopóki jakieś są; kliknięcie rozwija listę. Gopher mówi o tym też w dymku: ile issues jest otwartych po otwarciu projektu i które są **nowe** od ostatniego razu (nowe są wyróżnione na liście, dopóki ich nie otworzysz). Podczas builda albo przy błędzie kompilacji komunikat czeka, aż Gopher wróci do spokoju.

- **[EN]** Above the list, a **repository strip** shows the branch, the **last commit on GitHub** (short hash, message, author, how long ago – click opens it) and the sync state: **✓ Everything up to date**, or what is waiting – **📥 new commits on GitHub** (someone else pushed; detected straight from GitHub, even without a fetch), **⬇ to pull**, **⬆ to push**, **✎ changed files**. The **⇅** button runs VS Code's Git sync (pull + push); clicking the state opens Source Control. When a teammate pushes, Gopher says it in his bubble (branch, hash, message, author) and the GitHub icon blinks with ⬇.
- **[PL]** Nad listą **pasek repozytorium** pokazuje gałąź, **ostatni commit na GitHubie** (krótki hash, opis, autor, jak dawno – kliknięcie go otwiera) i stan synchronizacji: **✓ Wszystko aktualne** albo co czeka – **📥 nowe commity na GitHubie** (ktoś inny wypchnął; wykrywane bezpośrednio z GitHuba, nawet bez fetch), **⬇ do pobrania**, **⬆ do wypchnięcia**, **✎ zmienione pliki**. Przycisk **⇅** uruchamia synchronizację Gita w VS Code (pull + push); kliknięcie stanu otwiera Source Control. Gdy ktoś z zespołu wypchnie zmiany, Gopher mówi o tym w dymku (gałąź, hash, opis, autor), a ikonka GitHuba miga z ⬇.

- **[EN]** Public repositories work without signing in. For private ones SunGo uses the GitHub account built into VS Code (the same as Source Control / Settings Sync) – the section shows a **Sign in to GitHub** button; SunGo stores no tokens. The GitHub Pull Requests and Issues extension is not needed.
- **[PL]** Publiczne repozytoria działają bez logowania. Dla prywatnych SunGo korzysta z konta GitHub wbudowanego w VS Code (tego samego co Source Control / Settings Sync) – sekcja pokazuje przycisk **Zaloguj do GitHuba**; SunGo nie przechowuje żadnych tokenów. Wtyczka GitHub Pull Requests and Issues nie jest potrzebna.

### Added / Dodano -- Gopher: CI, pull requests, dependencies, CHANGELOG check and day stats / Gopher: CI, pull requesty, zależności, kontrola CHANGELOG i statystyki dnia

- **[EN]** **GitHub Actions status** next to the branch: **✅ CI**, **❌ CI** (blinking) or **⏳ CI** for the last commit on GitHub (the latest run of every workflow); click opens the run. While a workflow is running it is checked every minute. Gopher says in his bubble when CI fails (once per commit) and when it passes after waiting.
- **[PL]** **Status GitHub Actions** obok gałęzi: **✅ CI**, **❌ CI** (miga) albo **⏳ CI** dla ostatniego commita na GitHubie (ostatni przebieg każdego workflow); kliknięcie otwiera przebieg. Dopóki workflow trwa, stan jest sprawdzany co minutę. Gopher mówi w dymku, gdy CI padnie (raz na commit) i gdy przejdzie po oczekiwaniu.

- **[EN]** **🔀 Pull Requests** above the issues: open PRs with number and title, drafts dimmed; **review requests for you** are on top with 👀 and an orange bar, and Gopher announces each new one in his bubble. Click opens the PR, the title opens the list on GitHub. Hidden when there are no open PRs. The GitHub icon also blinks for a failed CI (✗) and for review requests (👀).
- **[PL]** **🔀 Pull Requesty** nad issues: otwarte PR z numerem i tytułem, szkice wyszarzone; **prośby o Twoje review** są na górze z 👀 i pomarańczowym paskiem, a Gopher zgłasza każdą nową w dymku. Kliknięcie otwiera PR, tytuł otwiera listę na GitHubie. Ukryte, gdy nie ma otwartych PR. Ikonka GitHuba miga też przy nieudanym CI (✗) i prośbach o review (👀).

- **[EN]** **Last builds:** a build older than the last change of the Go code (`.go`, `go.mod`, `go.sum`) gets an orange **⚠** next to its age – rebuild. The **size change** against the previous build of the same kind is shown as `+30%` (orange) / `-2%` (green), with the previous size in the tooltip. The header shows whether the version from `src/main.go` already has an entry in **CHANGELOG.md** (**✓ CHANGELOG.md** or **⚠ not in CHANGELOG.md** – handy before a release); click opens the file. The box is shown also without builds when the code has a version.
- **[PL]** **Ostatnie buildy:** build starszy niż ostatnia zmiana kodu Go (`.go`, `go.mod`, `go.sum`) dostaje pomarańczowe **⚠** przy czasie – do przebudowania. **Zmiana rozmiaru** względem poprzedniego builda tego samego rodzaju jest pokazana jako `+30%` (pomarańczowo) / `-2%` (zielono), poprzedni rozmiar w podpowiedzi. Nagłówek pokazuje, czy wersja z `src/main.go` ma już wpis w **CHANGELOG.md** (**✓ CHANGELOG.md** albo **⚠ brak w CHANGELOG.md** – przydatne przed wydaniem); kliknięcie otwiera plik. Ramka jest widoczna także bez buildów, gdy kod ma wersję.

- **[EN]** **🧩 Dependencies** box: `go list -u -m all` runs in the background (20 s after start, after a `go.mod` change and every 6 hours; it changes neither `go.mod` nor `go.sum`) and shows how many **direct** dependencies have newer versions (plus the number of indirect ones), up to 5 of them as `old → new`. Click opens the Dependencies window, **⟳** checks again. Gopher announces each new version once.
- **[PL]** Ramka **🧩 Zależności**: w tle uruchamia się `go list -u -m all` (20 s po starcie, po zmianie `go.mod` i co 6 godzin; nie zmienia `go.mod` ani `go.sum`) i pokazuje, ile **bezpośrednich** zależności ma nowsze wersje (plus liczbę pośrednich), do 5 z nich jako `stara → nowa`. Kliknięcie otwiera okno Zależności, **⟳** sprawdza ponownie. Gopher zgłasza każdą nową wersję raz.

- **[EN]** **Gopher's day stats** in the status bar: 🔨 builds (✓ ok, ✗ compile errors), 🧪 tests (✗ failed) and ▶ runs today, reset at midnight. Gopher comments on the day in his bubble: the first green build of the day, 10 / 25 / 50 / 100 builds, a third and fifth compile error in a row, and a passing build after a series of errors.
- **[PL]** **Statystyki dnia Gophera** w pasku stanu: 🔨 buildy (✓ udane, ✗ błędy kompilacji), 🧪 testy (✗ nieudane) i ▶ uruchomienia z dzisiaj, zerowane o północy. Gopher komentuje dzień w dymku: pierwszy zielony build dnia, 10 / 25 / 50 / 100 buildów, trzeci i piąty błąd kompilacji z rzędu oraz udany build po serii błędów.

### Added / Dodano -- Special projects / Projekty specjalne

- **[EN]** The projects view gets a second group next to **★ Favorites**: **⚠ Special Projects** with a purple warning-triangle icon. A project is marked with the **⚠** button next to the star (or from the right-click menu) and unmarked with the **⊘** button. A project can be in both groups at once; in **Your Projects** it no longer appears once pinned. The group is hidden while empty.
- **[PL]** Widok projektów dostaje drugą grupę obok **★ Ulubione**: **⚠ Projekty specjalne** z fioletową ikoną trójkąta z wykrzyknikiem. Projekt oznacza się przyciskiem **⚠** obok gwiazdki (albo z menu pod prawym przyciskiem), a odznacza przyciskiem **⊘**. Projekt może być w obu grupach naraz; w **Twoich projektach** po przypięciu już się nie powtarza. Pusta grupa jest ukryta.

### Fixed / Naprawiono

- **[EN]** Pin / unpin commands run from the Command Palette (without a project selected) no longer throw an error.
- **[PL]** Polecenia przypinania / odpinania wywołane z palety poleceń (bez wybranego projektu) nie wyrzucają już błędu.
- **[EN]** The **Dependencies** window now shows available updates: modules with a newer version were read wrongly (the nested `Update` block was taken as the module), so they appeared already at the new version and without the update mark.
- **[PL]** Okno **Zależności** pokazuje teraz dostępne aktualizacje: moduły z nowszą wersją były odczytywane błędnie (zagnieżdżony blok `Update` brany był za moduł), więc wyglądały na zaktualizowane i nie miały znacznika aktualizacji.
- **[EN]** **Dependencies:** a module that your code does not use (it is only in the dependency graph of other modules, e.g. for their tests) is now marked **⚪ unused** instead of offering an update – `go get -u` changed `go.mod` / `go.sum`, but `go mod tidy` removed the update right away, so the version never changed while the window said "updated". Detected with `go mod why -m` (all build tags, like `go mod tidy`); if a forced update does not change the version, a warning explains why. The Gopher 🧩 Dependencies count skips such modules too.
- **[PL]** **Zależności:** moduł, którego Twój kod nie używa (jest tylko w grafie zależności innych modułów, np. do ich testów), jest teraz oznaczony **⚪ nieużywany** zamiast przycisku aktualizacji – `go get -u` zmieniał `go.mod` / `go.sum`, ale `go mod tidy` od razu cofał aktualizację, więc wersja się nie zmieniała, a okno pisało „updated”. Wykrywane przez `go mod why -m` (wszystkie tagi buildu, jak `go mod tidy`); jeśli wymuszona aktualizacja nie zmieni wersji, ostrzeżenie wyjaśnia dlaczego. Licznik 🧩 Zależności pod Gopherem też je pomija.

---

## [2.25.0] - 2026-10-24

### Added / Dodano -- Translations (i18n) / Tłumaczenia (i18n)

- **[EN]** New **Translations** tool in SunGo Tools (command **SunGo: Translations (i18n)**). It recognises three layouts: a VS Code extension (`package.nls*.json`, `localize()`), a webview app (`lang/nls_<lang>.json` next to `index.html` + JS `t()`, `data-t` / `data-tp` or `data-i18n…` in HTML) and a Go app (`src/lang/nls_<lang>.json` embedded in a `lang` package with `lang.T()`), and the key style (dots or underscores) from existing keys. Works on the project open in VS Code or, with **Whole workspace**, gives an overview of all projects in the SunGo folder.
- **[PL]** Nowe narzędzie **Tłumaczenia** w SunGo Tools (polecenie **SunGo: Tłumaczenia (i18n)**). Rozpoznaje trzy układy: rozszerzenie VS Code (`package.nls*.json`, `localize()`), aplikację webview (`lang/nls_<język>.json` obok `index.html` + JS `t()`, `data-t` / `data-tp` albo `data-i18n…` w HTML) i aplikację Go (`src/lang/nls_<język>.json` wkompilowane w pakiet `lang` z `lang.T()`), a także styl kluczy (kropki lub podkreślniki) na podstawie istniejących kluczy. Działa na projekcie otwartym w VS Code, a z opcją **Cały workspace** pokazuje przegląd wszystkich projektów z folderu SunGo.

- **[EN]** **Key check**: keys missing in a language, used in code but missing in the files, unused, untranslated (empty or identical to the source), `{n}` placeholder mismatches and (in the extension) `localize()` fallback texts that differ from the file. Every item opens the file at its line.
- **[PL]** **Kontrola kluczy**: klucze brakujące w języku, użyte w kodzie a nieobecne w plikach, nieużywane, nieprzetłumaczone (puste albo identyczne ze źródłem), niezgodne placeholdery `{n}` oraz (w rozszerzeniu) fallbacki `localize()` inne niż tekst w pliku. Każda pozycja otwiera plik na właściwej linii.

- **[EN]** **Hardcoded strings**: user-visible texts that bypass the translations (string literals, `show…Message`, `textContent` / `innerHTML`, text and `placeholder` / `title` in HTML templates); logs, comments, paths, ids, CSS and regexes are skipped. Each text gets a proposed key and an **Extract…** action with a preview (old → new code line, new nls entries); it changes only that one place. A line can be excluded with a `sungo-i18n-ignore` comment.
- **[PL]** **Teksty na sztywno**: teksty widoczne dla użytkownika, które omijają tłumaczenia (literały, `show…Message`, `textContent` / `innerHTML`, tekst oraz `placeholder` / `title` w szablonach HTML); logi, komentarze, ścieżki, identyfikatory, CSS i wyrażenia regularne są pomijane. Każdy tekst ma proponowany klucz i akcję **Wyciągnij…** z podglądem (stara → nowa linia kodu, nowe wpisy nls); zmienia tylko to jedno miejsce. Linię można wykluczyć komentarzem `sungo-i18n-ignore`.

- **[EN]** **Generate translations** for projects without nls files: creates the files with a base key set (buttons, questions, states, messages, menu – PL/EN and more) and the matching helper (`i18n.js` for webview apps, the Go `lang` package in `src/lang` otherwise), and wires obvious texts (e.g. a button with exactly "Anuluj" → `data-t="btn_cancel"`). Everything is shown in a preview before writing.
- **[PL]** **Wygeneruj tłumaczenia** dla projektów bez plików nls: tworzy pliki z bazowym zestawem kluczy (przyciski, pytania, stany, komunikaty, menu – PL/EN i więcej) oraz pasujący helper (`i18n.js` dla aplikacji webview, pakiet Go `lang` w `src/lang` w pozostałych) i podpina oczywiste teksty (np. przycisk z dokładnie „Anuluj” → `data-t="btn_cancel"`). Wszystko widać w podglądzie przed zapisem.

- **[EN]** **Translation editor** (source | target side by side) with translation of missing texts in layers: translation memory (identical texts already translated in this project, in the extension and – with Whole workspace – in other projects), the project glossary (`.vscode/sungo-glossary.json`: fixed terms and names not to translate) and AI (Gemini – default, Ollama or OpenAI; settings `sungo.i18n.*`). Requests are sent in batches; results that lose `{n}`, `%v`, emoji, `**bold**` or HTML tags are rejected, the rest is marked **to review** until you accept it. API keys are stored only in VS Code SecretStorage (command **SunGo: Set AI API key for translations**); right after entering a key, SunGo fetches the models available for it and offers the 3–4 newest to choose from (also via the **📋 Model** button / **SunGo: Choose AI model for translations**; for Ollama – locally installed models). Saving keeps the formatting and key order of the nls files.
- **[PL]** **Edytor tłumaczeń** (źródło | tłumaczenie obok siebie) z tłumaczeniem brakujących tekstów warstwami: pamięć tłumaczeń (identyczne teksty już przetłumaczone w tym projekcie, w rozszerzeniu i – z opcją Cały workspace – w innych projektach), słownik projektu (`.vscode/sungo-glossary.json`: stałe terminy i nazwy bez tłumaczenia) oraz AI (Gemini – domyślnie, Ollama lub OpenAI; ustawienia `sungo.i18n.*`). Zapytania idą paczkami; wyniki, które zgubiły `{n}`, `%v`, emoji, `**pogrubienie**` albo tagi HTML, są odrzucane, a pozostałe oznaczone **do sprawdzenia**, dopóki ich nie zaakceptujesz. Klucze API są tylko w VS Code SecretStorage (polecenie **SunGo: Ustaw klucz API AI do tłumaczeń**); zaraz po wpisaniu klucza SunGo pobiera listę dostępnych dla niego modeli i proponuje 3–4 najnowsze do wyboru (także przyciskiem **📋 Model** / poleceniem **SunGo: Wybierz model AI do tłumaczeń**; dla Ollamy – modele zainstalowane lokalnie). Zapis zachowuje formatowanie i kolejność kluczy w plikach nls.

- **[EN]** **Project Creator**: new option **🌐 Create translation files** with language checkboxes (PL and EN; more languages can be added with the `sungo.i18n.extraLanguages` setting). When checked, the new project gets `src/lang/nls_<lang>.json` with the base keys and the Go `lang` package (`lang.T()`, system language with EN fallback, `SetLang()`) with a usage comment. When unchecked, the project is created exactly as before.
- **[PL]** **Kreator projektu**: nowa opcja **🌐 Utwórz pliki tłumaczeń** z wyborem języków (PL i EN; kolejne języki można dołączyć ustawieniem `sungo.i18n.extraLanguages`). Po zaznaczeniu nowy projekt dostaje `src/lang/nls_<język>.json` z bazowymi kluczami i pakiet Go `lang` (`lang.T()`, język systemu z fallbackiem EN, `SetLang()`) z komentarzem, jak go używać. Bez zaznaczenia projekt powstaje dokładnie tak jak dotąd.

### Changed / Zmieniono -- SunGO MacroPAD and a second window (F5) / SunGO MacroPAD i drugie okno (F5)

- **[EN]** The pad is now handed over between VS Code windows: when F5 opens a second VS Code window (Extension Development Host – while developing SunGo or any other VS Code extension), the SunGo in the main window releases the pad and shows **Pad → F5** in the status bar; SunGo in the second window connects only after that, and the pad returns to the main window as soon as the second window is closed (also after its crash). Before, both windows opened the same HID device at once. The pad is also no longer opened when the module is loaded, only on the first pad check in `activate()`. Works once the installed SunGo is a version with this change.
- **[PL]** Pad jest teraz przekazywany między oknami VS Code: gdy F5 otwiera drugie okno VS Code (Extension Development Host – przy pracy nad SunGo albo dowolnym innym rozszerzeniem VS Code), SunGo w głównym oknie oddaje pad i pokazuje na pasku stanu **Pad → F5**; SunGo w drugim oknie łączy się dopiero potem, a pad wraca do głównego okna zaraz po zamknięciu drugiego (także po jego awarii). Wcześniej oba okna otwierały naraz to samo urządzenie HID. Pad nie jest już też otwierany przy wczytaniu modułu, dopiero przy pierwszym sprawdzeniu pada w `activate()`. Działa, gdy zainstalowany SunGo jest już w wersji z tą zmianą.

---

## [2.24.0] - 2026-10-24

### Added / Dodano -- Vulnerability check / Sprawdzanie podatności

- **[EN]** **Dependencies** panel: new **🛡 Check vulnerabilities (govulncheck)** button. It lists known vulnerabilities that your code actually calls (OSV ID linked to pkg.go.dev, found → fixed version, call path), separately from those that are only in dependencies. If govulncheck is missing, it can be installed with one click (`go install golang.org/x/vuln/cmd/govulncheck@latest`).
- **[PL]** Panel **Zależności**: nowy przycisk **🛡 Sprawdź podatności (govulncheck)**. Pokazuje znane podatności faktycznie wywoływane z Twojego kodu (ID z linkiem do pkg.go.dev, wersja znaleziona → poprawiona, ścieżka wywołań), osobno od tych, które są tylko w zależnościach. Brakujący govulncheck można zainstalować jednym kliknięciem (`go install golang.org/x/vuln/cmd/govulncheck@latest`).

### Changed / Zmieniono -- Security / Bezpieczeństwo

- **[EN]** Every webview panel now has a Content-Security-Policy with a script nonce generated on each render, so a panel can only run its own scripts. Inline event handlers (`onclick="…"` etc.) were replaced with `addEventListener`, and HTML escaping on the extension side uses one shared helper. File paths containing `'` or `"` no longer break the buttons in the Coverage, ErrCheck, Metrics and Struct Align panels.
- **[PL]** Każdy panel webview ma teraz Content-Security-Policy z nonce dla skryptów, generowanym przy każdym renderze, więc panel może uruchamiać tylko własne skrypty. Inline handlery zdarzeń (`onclick="…"` itp.) zastąpiono `addEventListener`, a escapowanie HTML po stronie rozszerzenia korzysta z jednego wspólnego helpera. Ścieżki plików z `'` lub `"` nie psują już przycisków w panelach Coverage, ErrCheck, Metrics i Struct Align.

### Fixed / Naprawiono -- Gopher Wisdom, Git Templates

- **[EN]** The **Gopher Wisdom** command now works from the Command Palette (before, it gave "command not found"). It shows a random tip in the "SunGo Gopher" output channel, the same as the 🐹 button on the dashboard, also when the Home panel is closed.
- **[PL]** Polecenie **Mądrość Gophera** działa teraz z palety poleceń (wcześniej dawało „command not found”). Pokazuje losową mądrość w kanale Output „SunGo Gopher”, tak samo jak przycisk 🐹 w dashboardzie, także przy zamkniętym panelu Home.

- **[EN]** The **Clear** button in the Git Templates panel now clears the log (it called a function that did not exist).
- **[PL]** Przycisk **Clear** w panelu Git Templates czyści teraz log (wywoływał nieistniejącą funkcję).

---

## [2.23.3] - 2026-10-24

### Fixed / Naprawiono -- Remote Build / Zdalny build

- **[EN]** **Remote Build**: cancelling a build (✕ in the progress notification) now also stops the work on the host. Before, only the local `ssh` was closed, while `go build`, Gradle (Android) or the AppImage/bundle packaging kept running on the host. SunGo now stops the remote process with its child processes (Linux host: SIGTERM to the process group, SIGKILL after 5 s if needed; Windows host: the process tree) and writes in the output panel what was stopped. A new build starts only after the previous one has been stopped. Builds that are not cancelled work exactly as before.
- **[PL]** **Zdalny build**: anulowanie buildu (✕ w powiadomieniu z postępem) zatrzymuje teraz także pracę na hoście. Wcześniej zamykany był tylko lokalny `ssh`, a `go build`, Gradle (Android) czy pakowanie AppImage/paczki działały na hoście dalej. SunGo zatrzymuje teraz zdalny proces razem z procesami potomnymi (host Linux: SIGTERM do grupy procesów, w razie potrzeby SIGKILL po 5 s; host Windows: drzewo procesów) i pisze w panelu Output, co zatrzymał. Nowy build rusza dopiero, gdy poprzedni jest już zatrzymany. Buildy, których nie anulujesz, działają dokładnie tak jak dotąd.

---

## [2.23.2] - 2026-10-23

### Fixed / Naprawiono -- Code Review, Go Generate, Add Library / Dodaj bibliotekę

- **[EN]** **Code Review** no longer requires PowerShell 7 (`pwsh`). Without it (e.g. on Linux) every tool (go vet, staticcheck, golangci-lint) was silently marked as skipped and the report looked clean. The tools now run directly. The Go tools folder (`GOPATH/bin`, usually `~/go/bin`) is added to the search path, so tools installed with `go install` are still found, and the three availability checks run in parallel.
- **[PL]** **Code Review** nie wymaga już PowerShella 7 (`pwsh`). Bez niego (np. na Linuksie) każde narzędzie (go vet, staticcheck, golangci-lint) było po cichu oznaczane jako pominięte, a raport wyglądał na czysty. Narzędzia są teraz uruchamiane bezpośrednio. Folder narzędzi Go (`GOPATH/bin`, zwykle `~/go/bin`) jest dodawany do ścieżki wyszukiwania, więc narzędzia zainstalowane przez `go install` nadal się znajdują, a trzy sprawdzenia dostępności idą równolegle.

- **[EN]** **Go Generate** works in folders with spaces in the path (e.g. `My Projects\…`). Before, the path of a single directive was split into several arguments. A missing `go` is now reported in the panel.
- **[PL]** **Go Generate** działa w folderach ze spacjami w ścieżce (np. `Moje Projekty\…`). Wcześniej ścieżka pojedynczej dyrektywy rozpadała się na kilka argumentów. Brak `go` jest teraz zgłaszany w panelu.

- **[EN]** **Add Library** (`go get`) and **New Project** (`go mod init`) run in the background and no longer freeze VS Code while modules download. The entered text is passed as one argument, so quotes or spaces no longer break the command. The `go get` error message shows Go's own error text.
- **[PL]** **Dodaj bibliotekę** (`go get`) i **Nowy projekt** (`go mod init`) działają w tle i nie zamrażają już VS Code podczas pobierania modułów. Wpisany tekst idzie jako jeden argument, więc cudzysłowy ani spacje nie psują polecenia. Komunikat błędu `go get` pokazuje treść błędu z Go.

- **[EN]** **Remote Build**: Polish characters and emoji in the output panel are no longer garbled when they fall on the boundary between two chunks of the stream.
- **[PL]** **Zdalny build**: polskie znaki i emoji w panelu Output nie są już zniekształcane, gdy trafią na granicę dwóch kawałków strumienia.

- **[EN]** **SunGo Pad**: when the pad is unplugged, the encoder channel is now closed as well, and both HID handles are closed when VS Code shuts down or reloads the window.
- **[PL]** **SunGo Pad**: po odłączeniu pada zamykany jest też kanał enkoderów, a oba uchwyty HID są zamykane przy zamykaniu VS Code lub przeładowaniu okna.

### Fixed / Naprawiono -- Pad plug & unplug / Podłączanie i odłączanie pada

- **[EN]** Unplugging the **SunGO MacroPAD** now shows a *pad disconnected* message, and open windows update right away. Before, SunGo still treated the pad as connected: the pad settings could be opened and the Dashboard showed the old state until it was reopened. An open pad settings window now switches at once to the *no device* page, and back to the settings when the pad is plugged in again (in the same editor column). The **MacroPAD** entry on an open Dashboard changes immediately in both directions. Startup is unchanged: without a pad nothing is shown, and with a pad the *connected* message appears as before.
- **[PL]** Odłączenie **SunGO MacroPAD** pokazuje teraz komunikat *pad odłączony*, a otwarte okna odświeżają się od razu. Wcześniej SunGo dalej traktował pada jak podłączonego: można było wejść w ustawienia pada, a Dashboard pokazywał stary stan aż do ponownego otwarcia. Otwarte okno ustawień pada przełącza się teraz od razu na stronę *brak urządzenia*, a po ponownym podłączeniu z powrotem na ustawienia (w tej samej kolumnie edytora). Wpis **MacroPAD** w otwartym Dashboardzie zmienia się natychmiast w obie strony. Start bez zmian: bez pada nic się nie pokazuje, a z padem — jak dotąd komunikat *podłączony*.

- **[EN]** Pad settings open in one window — running the command again brings the existing window to the front instead of opening another copy.
- **[PL]** Ustawienia pada otwierają się w jednym oknie — ponowne wywołanie komendy pokazuje istniejące okno zamiast otwierać kolejną kopię.

### Changed / Zmieniono -- Faster and smoother / Szybciej i płynniej

- **[EN]** Binary Analyzer reads the symbol table of a binary (`go tool nm`) once instead of three times after each build.
- **[PL]** Binary Analyzer czyta tablicę symboli binarki (`go tool nm`) raz zamiast trzech razy po każdym buildzie.

- **[EN]** The system check in the SunGo Home panel (go, gcc, git, shell…) runs in the background and in parallel instead of blocking VS Code one tool at a time.
- **[PL]** Sprawdzanie systemu w panelu SunGo Home (go, gcc, git, powłoka…) działa w tle i równolegle, zamiast blokować VS Code narzędzie po narzędziu.

- **[EN]** **Open bin folder** uses the system file manager through VS Code (also works on macOS); internal clean-up of duplicate code.
- **[PL]** **Otwórz folder bin** używa systemowego menedżera plików przez VS Code (działa też na macOS); wewnętrzne porządki w zduplikowanym kodzie.

---

## [2.23.1] - 2026-10-18

### Added / Dodano -- Linux app with icon / Aplikacja linuksowa z ikoną

- **[EN]** New setting **Remote Build › Linux Output** (Ctrl+,) for the Linux host: `binary` (default, as before), `appimage` or `bundle`. A Linux binary cannot carry its own icon like an `.exe`, so the app modes package it with a `.desktop` file and the project icon (**Package › Icon Path**, otherwise `media/icon.png`, finally the SunGo icon). The binary is still downloaded as well.
- **[PL]** Nowe ustawienie **Remote Build › Linux Output** (Ctrl+,) dla hosta Linux: `binary` (domyślnie, jak dotąd), `appimage` albo `bundle`. Binarka linuksowa nie może mieć własnej ikony jak `.exe`, więc tryby aplikacji pakują ją z plikiem `.desktop` i ikoną projektu (**Package › Icon Path**, a jeśli jej nie ma — `media/icon.png`, w ostateczności ikona SunGo). Sama binarka nadal jest pobierana.

- **[EN]** `appimage` builds `bin/linux/<name>_v<version>-x86_64.AppImage` with the icon and `.desktop` inside (needs `appimagetool` on the host once — if it is missing, the output shows the install command; the AppImage runtime is downloaded once and kept in `~/.cache/sungo` on the host, so later builds need no network). `bundle` builds `bin/linux/<name>_v<version>_linux_x86_64.tar.gz` with the program, icon, `.desktop` and `install.sh`, which adds the program to the menu with its icon (`~/.local/share/…`) — no extra tools needed; the executable bit is kept.
- **[PL]** `appimage` tworzy `bin/linux/<nazwa>_v<wersja>-x86_64.AppImage` z ikoną i `.desktop` w środku (wymaga jednorazowo `appimagetool` na hoście — gdy go brak, w wyniku pojawia się polecenie instalacji; runtime AppImage jest pobierany raz i zapisywany w `~/.cache/sungo` na hoście, więc kolejne buildy nie potrzebują sieci). `bundle` tworzy `bin/linux/<nazwa>_v<wersja>_linux_x86_64.tar.gz` z programem, ikoną, `.desktop` i `install.sh`, który dodaje program do menu z ikoną (`~/.local/share/…`) — bez dodatkowych narzędzi; bit wykonywalności jest zachowany.

---

## [2.23.0] - 2026-10-18

### Changed / Zmieniono -- Separate Android button / Osobny przycisk Androida

- **[EN]** The Android APK build has its own **Remote Build (SSH → Android)** button in SunGo Tools, next to **Remote Build (SSH → Linux)** — one click starts the APK build, so the Linux build (used more often) is no longer mixed with Android. The button appears only when Remote Build is enabled, the host is Linux and the project has an `android/` folder; **Build Android APK** was removed from the Linux menu.
- **[PL]** Build APK Androida ma własny przycisk **Zdalny build (SSH → Android)** w SunGo Tools, obok **Zdalny build (SSH → Linux)** — jedno kliknięcie uruchamia build APK, więc częściej używany build linuksowy nie miesza się już z Androidem. Przycisk pojawia się tylko, gdy Zdalny build jest włączony, host to Linux, a projekt ma folder `android/`; pozycję **Zbuduj APK Androida** usunięto z menu linuksowego.

---

## [2.22.0] - 2026-10-18

### Added / Dodano -- Remote Android Build / Zdalny build Androida

- **[EN]** New **Build Android APK** in the Remote Build menu (and the command **SunGo: Remote Build — Android APK (SSH → Linux)**) for projects with an `android/` Gradle project. SunGo sends the sources to the Linux host, runs the project's own script there (`build_android.sh`, `android/build.sh` or `build.sh` — with `bash`, so `chmod +x` is no longer needed, and Windows line endings are fixed on the host copy) and copies the newest `.apk` from that run to **`bin/android/`** — no more manual `scp`. The command can be changed with **Remote Build › Android: Command**; the host SDK folder with **Android: Sdk** (default `~/Android/Sdk`).
- **[PL]** Nowa pozycja **Zbuduj APK Androida** w menu Zdalnego buildu (oraz komenda **SunGo: Zdalny build — APK Androida (SSH → Linux)**) dla projektów z projektem Gradle w `android/`. SunGo wysyła źródła na host Linux, uruchamia tam skrypt projektu (`build_android.sh`, `android/build.sh` lub `build.sh` — przez `bash`, więc `chmod +x` nie jest już potrzebne, a windowsowe końce linii są poprawiane w kopii na hoście) i kopiuje najnowszy `.apk` z tego przebiegu do **`bin/android/`** — koniec z ręcznym `scp`. Polecenie można zmienić w **Remote Build › Android: Command**, folder SDK na hoście w **Android: Sdk** (domyślnie `~/Android/Sdk`).

- **[EN]** Live progress shows the script steps (`>> …`) and Gradle tasks; Go, Kotlin and Java errors are clickable and appear in **Problems**. The Gradle cache and wrapper (`android/.gradle`, `android/build`, `android/app/build`, `gradlew`, `gradle/`) stay on the host between builds — also during the regular Linux remote build — so repeated builds are fast.
- **[PL]** Postęp na żywo pokazuje etapy skryptu (`>> …`) i taski Gradle; błędy Go, Kotlin i Java są klikalne i trafiają do **Problems**. Cache i wrapper Gradle (`android/.gradle`, `android/build`, `android/app/build`, `gradlew`, `gradle/`) zostają na hoście między buildami — także przy zwykłym zdalnym buildzie linuksowym — więc kolejne buildy są szybkie.

- **[EN]** After the build, **Install (adb)** installs the APK on a phone connected to this computer and starts the app (`applicationId` is read from `android/app/build.gradle[.kts]`). **Android: Install After Build** does it automatically; **Android: Adb** sets the path to `adb` if it is not on the `PATH`.
- **[PL]** Po buildzie **Zainstaluj (adb)** instaluje APK na telefonie podłączonym do tego komputera i uruchamia aplikację (`applicationId` jest odczytywany z `android/app/build.gradle[.kts]`). **Android: Install After Build** robi to automatycznie; **Android: Adb** ustawia ścieżkę do `adb`, jeśli nie ma go w `PATH`.

### Improved / Usprawniono -- Version in remote binary names / Wersja w nazwie zdalnej binarki

- **[EN]** The binary downloaded by the remote build now carries the project version in its name, like the regular build (`sungo.build.useVersionInName`): `bin/linux/SunVT220_v01.10.00`, `bin/windows/SunVT220_v01.10.00.exe`. The optional `.tar.gz` uses the same name inside.
- **[PL]** Binarka pobierana przez zdalny build ma teraz wersję projektu w nazwie, tak jak przy zwykłym buildzie (`sungo.build.useVersionInName`): `bin/linux/SunVT220_v01.10.00`, `bin/windows/SunVT220_v01.10.00.exe`. Opcjonalny `.tar.gz` zawiera plik o tej samej nazwie.

### Improved / Usprawniono -- webview_go on Linux / webview_go na Linuksie

- **[EN]** **Go Build**, **Go RUN** and **Go Vet** on Linux now handle projects using **webview_go** on newer distros (Debian 13, Ubuntu 24.04+) that ship only `webkit2gtk-4.1`. When `webkit2gtk-4.0` is missing and `4.1` is present, SunGo creates small pkg-config files in `~/.cache/sungo/pkgconfig` that point `webkit2gtk-4.0` / `javascriptcoregtk-4.0` to `4.1` and adds them to `PKG_CONFIG_PATH` — no more `Package webkit2gtk-4.0 was not found`. On systems that still have `4.0` nothing changes. Controlled by the new **Build › Linux Webkit Shim** setting (on by default).
- **[PL]** **Go Build**, **Go RUN** i **Go Vet** na Linuksie obsługują teraz projekty z **webview_go** na nowszych dystrybucjach (Debian 13, Ubuntu 24.04+), które mają tylko `webkit2gtk-4.1`. Gdy brakuje `webkit2gtk-4.0`, a jest `4.1`, SunGo tworzy w `~/.cache/sungo/pkgconfig` małe pliki pkg-config kierujące `webkit2gtk-4.0` / `javascriptcoregtk-4.0` na `4.1` i dodaje je do `PKG_CONFIG_PATH` — koniec z `Package webkit2gtk-4.0 was not found`. Na systemach, które nadal mają `4.0`, nic się nie zmienia. Steruje tym nowe ustawienie **Build › Linux Webkit Shim** (domyślnie włączone).

---

## [2.21.0] - 2026-10-16

### Added / Dodano -- Remote Build over SSH / Zdalny build przez SSH

- **[EN]** New **Remote Build over SSH**: the project is built on another computer and the finished binary is copied back into the project. The direction follows the computer VS Code runs on — on **Windows** SunGo builds on a **Linux** host and copies the binary to **`bin/linux/<project>`**; on **Linux** it builds on a **Windows** host and copies **`bin/windows/<project>.exe`**. Useful for CGO / GUI projects that cannot be cross-compiled (Ebitengine, Fyne, raylib, webview…).
- **[PL]** Nowy **Zdalny build przez SSH**: projekt jest budowany na innym komputerze, a gotowa binarka wraca do projektu. Kierunek zależy od komputera, na którym działa VS Code — na **Windows** SunGo buduje na hoście **Linux** i kopiuje binarkę do **`bin/linux/<projekt>`**; na **Linuksie** buduje na hoście **Windows** i kopiuje **`bin/windows/<projekt>.exe`**. Przydatne dla projektów z CGO / GUI, których nie da się skompilować skrośnie (Ebitengine, Fyne, raylib, webview…).

- **[EN]** Turned on with the **Remote Build › Enabled** checkbox in the settings (off by default). Only then does the tool appear in SunGo Tools as **Remote Build (SSH → Linux)** or **Remote Build (SSH → Windows)** — a menu with Build, Build on another host, Test connection and Settings… — and in the command palette. **Target OS** (`auto` / `linux` / `windows`) can force the direction.
- **[PL]** Włączany checkboxem **Remote Build › Enabled** w ustawieniach (domyślnie wyłączony). Dopiero wtedy narzędzie pojawia się w SunGo Tools jako **Zdalny build (SSH → Linux)** albo **Zdalny build (SSH → Windows)** — menu z pozycjami Zbuduj, Zbuduj na innym hoście, Sprawdź połączenie i Ustawienia… — oraz w palecie komend. **Target OS** (`auto` / `linux` / `windows`) pozwala wymusić kierunek.

- **[EN]** The sources (`go.mod`, `go.sum` and source folders — without `bin/`, `media/`, `*.md` etc.) are streamed with the system `tar` over `ssh`; on the host `go vet` and `go build -v` run. Files deleted locally are removed on the host too; the host's Go build cache is kept, so repeated builds are fast. Linux hosts run bash; Windows hosts (OpenSSH Server) run PowerShell scripts passed as `-EncodedCommand`, so it works whether the sshd default shell is `cmd.exe` or PowerShell.
- **[PL]** Źródła (`go.mod`, `go.sum` i foldery ze źródłami — bez `bin/`, `media/`, `*.md` itd.) są przesyłane strumieniem systemowym `tar` przez `ssh`; na hoście uruchamiane są `go vet` i `go build -v`. Pliki usunięte lokalnie znikają także na hoście; cache buildów Go na hoście zostaje, więc kolejne buildy są szybkie. Na hoście Linux działa bash; na hoście Windows (serwer OpenSSH) skrypty PowerShell przekazywane jako `-EncodedCommand`, więc działa to niezależnie od tego, czy domyślną powłoką sshd jest `cmd.exe`, czy PowerShell.

- **[EN]** Live output in the new **SunGo: Remote Build** Output panel. Remote file paths (also Windows `C:\…\file.go`) are rewritten to local ones, so compiler and vet messages are clickable and also appear in the **Problems** panel.
- **[PL]** Wynik na żywo w nowym panelu Output **SunGo: Remote Build**. Zdalne ścieżki plików (także windowsowe `C:\…\plik.go`) są zamieniane na lokalne, więc komunikaty kompilatora i vet są klikalne i pojawiają się też w panelu **Problems**.

- **[EN]** Progress is visible all the time: the notification shows the current step (sending sources → go vet → go build → downloading binary) with a **Cancel** button, and a spinner in the status bar shows the same step even after the notification is closed (click it to open the output). `go build` runs with `-v`, so the package being compiled is shown live; at the end the status bar shows ✓ or ✗ for a few seconds.
- **[PL]** Postęp jest widoczny przez cały czas: powiadomienie pokazuje bieżący etap (wysyłanie źródeł → go vet → go build → pobieranie binarki) z przyciskiem **Anuluj**, a spinner na pasku stanu pokazuje ten sam etap także po zamknięciu powiadomienia (kliknięcie otwiera wynik). `go build` działa z `-v`, więc na żywo widać aktualnie kompilowany pakiet; na koniec pasek stanu przez kilka sekund pokazuje ✓ lub ✗.

- **[EN]** Configured in the regular settings (Ctrl+,), section **SunGo – Remote Build (SSH)**: Host, User, Port, remote build folder (default `~/build/${project}`), Go path (empty = `/usr/local/go/bin` on Linux, `C:\Program Files\Go\bin` on Windows — non-interactive ssh does not read the login profile), `GOTOOLCHAIN` (default `auto`), `go vet`, the Linux-only pkg-config shim **webkit2gtk-4.0 → 4.1** for `webview_go` on Debian 13 / Ubuntu 24.04+ (on by default; it only acts when the host has `4.1` but not `4.0`, and a missing WebKitGTK gives a hint in the output) and the Linux-only `.tar.gz` that keeps the executable bit. On a Windows host `sungo.build.optimizeBinary` (`-s -w`) and `sungo.build.hideConsoleWindow` (`-H=windowsgui`) apply. When no host is set, the first run opens the settings filtered to SunGo; **Test connection** checks the key login and `go version` on the host. Additional hosts can be listed in `sungo.remoteBuild.hosts` (settings.json).
- **[PL]** Konfiguracja w zwykłych ustawieniach (Ctrl+,), sekcja **SunGo – Remote Build (SSH)**: Host, User, Port, zdalny folder budowania (domyślnie `~/build/${project}`), ścieżka Go (puste = `/usr/local/go/bin` na Linuksie, `C:\Program Files\Go\bin` na Windows — nieinteraktywne ssh nie czyta profilu logowania), `GOTOOLCHAIN` (domyślnie `auto`), `go vet`, tylko dla Linuksa shim pkg-config **webkit2gtk-4.0 → 4.1** dla `webview_go` na Debianie 13 / Ubuntu 24.04+ (domyślnie włączony; działa tylko, gdy host ma `4.1`, a nie ma `4.0`, a przy braku WebKitGTK w wyniku pojawia się podpowiedź) oraz `.tar.gz` zachowujący bit wykonywalności. Na hoście Windows działają `sungo.build.optimizeBinary` (`-s -w`) i `sungo.build.hideConsoleWindow` (`-H=windowsgui`). Gdy host nie jest ustawiony, pierwsze uruchomienie otwiera ustawienia z filtrem na SunGo; **Sprawdź połączenie** testuje logowanie kluczem i `go version` na hoście. Dodatkowe hosty można wpisać w `sungo.remoteBuild.hosts` (settings.json).

- **[EN]** The connection settings have scope `machine`: they are stored only in your VS Code **user settings on this machine** — never in the project's `.vscode/`, never in the extension package; the extension ships with an empty host. Only key-based SSH is used (`-o BatchMode=yes`) — no passwords are typed or stored.
- **[PL]** Ustawienia połączenia mają scope `machine`: są zapisywane wyłącznie w **ustawieniach użytkownika VS Code na tym komputerze** — nigdy w `.vscode/` projektu ani w paczce rozszerzenia; rozszerzenie zawiera pusty host. Używane jest wyłącznie SSH z kluczem (`-o BatchMode=yes`) — żadne hasła nie są wpisywane ani zapisywane.

- **[EN]** Linux host from Windows: NTFS does not keep the Unix executable bit, so SunGo reminds you to run `chmod +x` after copying the file to Linux (or enable the `.tar.gz`). Windows host: for an account in the Administrators group the public key belongs in `C:\ProgramData\ssh\administrators_authorized_keys` — SunGo shows this hint when the key login fails.
- **[PL]** Host Linux z Windows: NTFS nie przechowuje uniksowego bitu wykonywalności, więc SunGo przypomina o `chmod +x` po skopiowaniu pliku na Linuksa (albo włącz `.tar.gz`). Host Windows: dla konta z grupy Administratorzy klucz publiczny musi być w `C:\ProgramData\ssh\administrators_authorized_keys` — SunGo pokazuje tę podpowiedź, gdy logowanie kluczem się nie uda.

---

## [2.19.0] - 2026-10-15

### Fixed / Naprawiono -- Import All

- **[EN]** **IMPORT ALL** no longer downloads libraries twice at the same time. Previously `go get` was sent to the terminal and simultaneously started again in the background (only to stop the status bar spinner), so two processes were writing `go.mod` / `go.sum` at once. Now a single `go get -u -v ./...` followed by `go mod tidy` runs, and its live output is shown in the new **SunGo: Import** Output panel.
- **[PL]** **IMPORT ALL** nie pobiera już bibliotek dwa razy jednocześnie. Wcześniej `go get` trafiało do terminala i równocześnie uruchamiało się ponownie w tle (tylko po to, by zatrzymać spinner na pasku stanu), przez co dwa procesy naraz zapisywały `go.mod` / `go.sum`. Teraz wykonywane jest jedno `go get -u -v ./...`, a po nim `go mod tidy`, z wynikiem na żywo w nowym panelu Output **SunGo: Import**.

### Improved / Usprawniono -- Responsiveness / Płynność działania

- **[EN]** Long-running Go commands no longer freeze VS Code. **Go Vet**, **Sync Imports** (`go mod tidy`), the **Dependencies** view (`go list -u`, `go get -u`, `go mod tidy`), **DocGen** (`go list -json`) and **Git Templates** (`go mod init`, `go get`, `go mod tidy`) now run in the background instead of blocking the editor and all other extensions. The Dependencies view now shows its loading screen while the module list is being fetched.
- **[PL]** Długotrwałe polecenia Go nie zamrażają już VS Code. **Go Vet**, **Synchronizacja importów** (`go mod tidy`), widok **Dependencies** (`go list -u`, `go get -u`, `go mod tidy`), **DocGen** (`go list -json`) oraz **Szablony Git** (`go mod init`, `go get`, `go mod tidy`) działają teraz w tle, zamiast blokować edytor i wszystkie inne rozszerzenia. Widok Dependencies pokazuje teraz ekran ładowania podczas pobierania listy modułów.

### Fixed / Naprawiono -- Code Signing & Defender / Podpisywanie kodu i Defender

- **[EN]** **Generate Certificate**, **Unlock Folder** (Defender exclusion) and **Sign Code** now work with paths and names containing an apostrophe, quotation mark or `$` (e.g. `C:\Users\O'Neil`). Values are passed to PowerShell as safe literals and scripts are sent via `-EncodedCommand`, so nothing is altered on the way.
- **[PL]** **Generowanie certyfikatu**, **Odblokowanie folderu** (wykluczenie w Defenderze) i **Podpisywanie kodu** działają teraz ze ścieżkami i nazwami zawierającymi apostrof, cudzysłów lub `$` (np. `C:\Users\O'Neil`). Wartości trafiają do PowerShell jako bezpieczne literały, a skrypty są przekazywane przez `-EncodedCommand`, więc nic nie zostaje zniekształcone po drodze.

- **[EN]** All security operations now consistently use PowerShell Core (`pwsh`), with an automatic fallback to Windows PowerShell when `pwsh` is not installed. The elevated (UAC) window uses the same shell.
- **[PL]** Wszystkie operacje bezpieczeństwa używają teraz konsekwentnie PowerShell Core (`pwsh`), z automatycznym przejściem na Windows PowerShell, gdy `pwsh` nie jest zainstalowany. Okno z uprawnieniami administratora (UAC) korzysta z tego samego shella.

### Fixed / Naprawiono -- Pub Any Repo

- **[EN]** The temporary repository clone is now reliably removed after publishing. Git background maintenance (`gc --auto`), which could lock files in `.git` and silently prevent deletion, is disabled for these operations, and removal is retried when Windows briefly locks files. The log now confirms the cleanup (🧹) or shows a warning with the folder path.
- **[PL]** Tymczasowy klon repozytorium jest teraz niezawodnie usuwany po publikacji. Wyłączono dla tych operacji automatyczne porządki Gita w tle (`gc --auto`), które mogły blokować pliki w `.git` i po cichu uniemożliwiać usunięcie, a przy chwilowej blokadzie plików przez Windows usuwanie jest ponawiane. Log potwierdza teraz sprzątanie (🧹) albo pokazuje ostrzeżenie ze ścieżką folderu.

- **[EN]** Leftover clones from earlier sessions are cleaned up automatically on startup and before each publish (only folders older than 10 minutes, so a publish running in another VS Code window is never affected). A second click on **Push** while publishing is now ignored.
- **[PL]** Pozostałości klonów z wcześniejszych sesji są automatycznie sprzątane przy starcie i przed każdą publikacją (tylko foldery starsze niż 10 minut, więc publikacja trwająca w innym oknie VS Code nie jest naruszana). Ponowne kliknięcie **Push** w trakcie publikacji jest teraz ignorowane.

---

## [2.18.2] - 2026-10-09

### Improved / Usprawniono -- Build Error Details / Szczegóły Błędów Kompilacji

- **[EN]** Build errors are no longer silent: the full `go build` output (command, project folder and compiler messages) is now written to a new **SunGo: Build** Output panel. Previously only a generic "Compilation error" notification was shown and the actual reason was lost.
- **[PL]** Błędy kompilacji nie są już „nieme”: pełny wynik `go build` (komenda, folder projektu i komunikaty kompilatora) trafia teraz do nowego panelu Output **SunGo: Build**. Wcześniej pokazywało się tylko ogólne powiadomienie „Błąd kompilacji”, a faktyczna przyczyna przepadała.

- **[EN]** The error notification now shows the first compiler error line (e.g. file, line and message) and a **Show details** button that opens the **SunGo: Build** panel. The "file is in use" notification also got this button.
- **[PL]** Powiadomienie o błędzie pokazuje teraz pierwszą linię błędu kompilatora (np. plik, linię i komunikat) oraz przycisk **Pokaż szczegóły**, który otwiera panel **SunGo: Build**. Powiadomienie „plik jest używany” również dostało ten przycisk.

- **[EN]** Added detection of the Git *dubious ownership* error (`error obtaining VCS status`), common after reinstalling Windows when project folders belong to the previous user account. SunGo explains the cause and offers an **Add folder to Git trusted list** button that runs `git config --global --add safe.directory <folder>` — only after the user clicks it.
- **[PL]** Dodano rozpoznawanie błędu Gita *dubious ownership* (`error obtaining VCS status`), częstego po reinstalacji Windows, gdy foldery projektów należą do poprzedniego konta użytkownika. SunGo wyjaśnia przyczynę i proponuje przycisk **Dodaj folder do zaufanych w Git**, który wykonuje `git config --global --add safe.directory <folder>` — dopiero po kliknięciu przez użytkownika.

---

## [2.18.1] - 2026-10-04

### Improved / Usprawniono -- WebUI Performance, Refactoring & HIDRAW enhanced / Wydajność WebUI, Refaktoryzacja i Komunikacja HIDRAW

- **[EN]** Optimized WebUI rendering and event handling, significantly improving UI responsiveness and reducing resource consumption during rapid state updates.
- **[PL]** Zoptymalizowano renderowanie oraz obsługę zdarzeń w interfejsie WebUI, co znacząco poprawiło jego płynność i zmniejszyło zużycie zasobów przy szybkiej zmianie stanów.

- **[EN]** Enhanced HIDRAW communication layer stability, delivering faster packet transmission, reduced latency, and reliable device reconnection.
- **[PL]** Poprawiono stabilności w warstwie komunikacji HIDRAW, zapewniając szybsze przesyłanie pakietów danych, niższe opóźnienia oraz niezawodne ponowne łączenie z urządzeniem.

- **[EN]** Refactored core extension modules to eliminate code duplication, enforce stricter type safety, and improve overall codebase maintainability.
- **[PL]** Przeprowadzono refaktoryzację głównych modułów wtyczki, wyeliminowano powielanie kodu, wzmocniono typowanie i poprawiono architekturę pod kątem dalszego rozwoju.

---

## [2.18.0] - 2026-09-24

### Added & Improved / Dodano i Usprawniono -- Assignable ENC0 & Encoder Function Pairs / Przypisywalny ENC0 i Pary Funkcji Enkoderów

- **[EN]** Added a **Mouse scroll / Assign** mode switch for the left encoder (ENC0) on **MacroPAD II**. Mouse scroll (default) keeps the hardware scroll wheel that works in every application; Assign lets ENC0 trigger a configurable function, just like ENC1. Requires firmware `6.8.0` or newer — on older firmware the switch is disabled and ENC0 remains a scroll wheel.
- **[PL]** Dodano przełącznik trybu **Rolka myszy / Przypisz** dla lewego enkodera (ENC0) w **MacroPAD II**. Rolka myszy (domyślnie) zachowuje sprzętowe przewijanie działające w każdej aplikacji; Przypisz pozwala ENC0 wywoływać konfigurowalną funkcję, tak jak ENC1. Wymaga firmware `6.8.0` lub nowszego — na starszym firmware przełącznik jest nieaktywny, a ENC0 pozostaje rolką.

- **[EN]** Replaced separate CW / CCW action lists with a single **function pair** per encoder (Zoom, Scroll view, Cursor, Page, Function, Indent, Redo/undo, Error), with a hint showing what each direction does and a **⇄ Reverse direction** option that swaps CW and CCW. Existing encoder settings are migrated automatically.
- **[PL]** Zastąpiono osobne listy akcji CW / CCW jedną **parą funkcji** na enkoder (Powiększanie, Przewijanie widoku, Kursor, Strona, Funkcja, Wcięcie, Ponów/cofnij, Błąd), z podpowiedzią pokazującą działanie każdego kierunku i opcją **⇄ Odwróć kierunek**, która zamienia CW z CCW. Dotychczasowe ustawienia enkoderów są przenoszone automatycznie.

- **[EN]** A function pair assigned to one encoder is now hidden from the other encoder's list, preventing duplicate assignments (the same rule already used for keys A / B / C). ENC0 only reserves its pair while in Assign mode; if ENC1 took that pair in the meantime, ENC0 is switched to the first free pair and the user is notified.
- **[PL]** Para funkcji przypisana do jednego enkodera jest teraz ukryta na liście drugiego, co zapobiega zdublowanym przypisaniom (ta sama zasada, która obowiązuje już dla klawiszy A / B / C). ENC0 rezerwuje swoją parę tylko w trybie Przypisz; jeśli ENC1 zajął ją w międzyczasie, ENC0 dostaje pierwszą wolną parę, a użytkownik otrzymuje komunikat.

- **[EN]** Added the **Scroll view** action — scrolls the editor like a mouse wheel (3 lines per click) without moving the cursor. It is the default for ENC0 in Assign mode.
- **[PL]** Dodano akcję **Przewijanie widoku** — przewija edytor jak rolka myszy (3 linie na klik) bez przesuwania kursora. Jest domyślną funkcją ENC0 w trybie Przypisz.

- **[EN]** ENC0 now falls back to scroll-wheel mode on every USB reconnection and when VS Code closes; the extension restores the saved mode automatically on the next connection.
- **[PL]** ENC0 wraca teraz do trybu rolki przy każdym ponownym podłączeniu USB i po zamknięciu VS Code; wtyczka automatycznie przywraca zapisany tryb przy następnym połączeniu.

### Changed / Zmieniono

- **[EN]** Renamed the `Scroll Up / Down (line)` encoder actions to `Cursor Up / Down (line)` to reflect that they move the cursor, not the view.
- **[PL]** Zmieniono nazwy akcji enkodera `Przewiń w górę / w dół` na `Kursor w górę / w dół (linia)`, zgodnie z tym, że przesuwają kursor, a nie widok.

### Firmware 6.8.0 (MacroPAD II)

- **[EN]** New RAW HID command `Mode` (`0` = mouse scroll, `1` = assign) switching ENC0 between the mouse wheel (Report ID 3) and encoder events on Report ID 4 (`source = 4`). The mode is kept in RAM only and reset to mouse scroll on every USB mount.
- **[PL]** Nowa komenda RAW HID `Mode` (`0` = rolka myszy, `1` = przypisz) przełączająca ENC0 między rolką myszy (Report ID 3) a zdarzeniami enkodera na Report ID 4 (`source = 4`). Tryb jest trzymany wyłącznie w RAM i resetowany do rolki przy każdym podłączeniu USB.

---

## [2.17.0] - 2026-09-22

### Added, Improved & Fixed / Dodano, Usprawniono i Poprawiono -- MacroPAD II Status Icons & Communication Reliability / Ikony Statusu na MacroPAD II i Niezawodność Komunikacji

- **[EN]** Added LCD icon display on **MacroPAD II** for status bar actions (New Project, Home, Go Fmt, Import All, Go RUN, Go Build, Sign, Test) triggered from VS Code — the pad's screen now shows the matching icon regardless of whether the action was started from the physical key or from the editor, just like a physical key press already did.
- **[PL]** Dodano wyświetlanie ikony na LCD **MacroPAD II** dla akcji z belki statusu (New Project, Home, Go Fmt, Import All, Go RUN, Go Build, Sign, Test) wywołanych z poziomu VS Code — ekran pada pokazuje teraz właściwą ikonę niezależnie od tego, czy akcja została uruchomiona fizycznym klawiszem, czy z edytora, dokładnie tak jak dotąd robił to sam klawisz.

- **[EN]** Improved communication reliability between MacroPAD II and the extension: added protection against duplicate/overlapping trigger events from a single physical key press, and fixed a related issue where the Go RUN / Test status bar item could get stuck showing "in progress" text after such an overlap instead of returning to normal.
- **[PL]** Usprawniono niezawodność komunikacji między MacroPAD II a wtyczką: dodano zabezpieczenie przed zdublowanymi/nakładającymi się zdarzeniami wywołanymi jednym fizycznym naciśnięciem klawisza oraz naprawiono powiązany błąd, przez który ikona Go RUN / Test na pasku statusu mogła zostać zablokowana na napisie "w trakcie" zamiast wrócić do normalnego stanu.

- **[EN]** Fixed a missing translation key that caused the Sign status bar label to always display in Polish ("PODPISYWANIE...") regardless of the active editor language.
- **[PL]** Naprawiono brakujący klucz tłumaczenia, przez który etykieta Sign na pasku statusu zawsze wyświetlała się po polsku ("PODPISYWANIE...") niezależnie od aktywnego języka edytora.

---

## [2.16.10] - 2026-09-13

### Fixed / Poprawiono -- Snippet Manager: Custom Snippets Not Persisted / Menedżer Snippetów: Własne Snippety Nie Zapisywały Się

- **[EN]** Fixed a bug where custom snippets created in the Snippet Manager appeared to save successfully but silently vanished after restarting VS Code. The root cause was a missing `SnippetManager.init(context)` call during extension activation — without it, the manager never linked to the extension context, so every save to disk was silently skipped even though the "snippet saved!" confirmation was shown.
- **[PL]** Naprawiono błąd, przez który własne snippety utworzone w Menedżerze Snippetów wyglądały na poprawnie zapisane, ale po restarcie VS Code znikały bez śladu. Przyczyną było brakujące wywołanie `SnippetManager.init(context)` podczas aktywacji rozszerzenia — bez niego menedżer nigdy nie łączył się z kontekstem rozszerzenia, więc każdy zapis na dysk był po cichu pomijany, mimo że pojawiał się komunikat "snippet saved!".

---

## [2.16.9] - 2026-09-11

### Hardware Integration / Integracja Sprzętowa -- Firmware Update Visibility / Widoczność Aktualizacji Firmware

- **[EN]** Firmware update availability for **Macropad II** is no longer buried in the settings panel — a dedicated status bar icon now appears automatically as soon as a newer firmware version is detected, letting users jump straight into the update flow with a single click.
- **[PL]** Informacja o dostępnej aktualizacji firmware dla **Macropad II** nie jest już ukryta wyłącznie w panelu ustawień — na pasku statusu automatycznie pojawia się teraz dedykowana ikonka, gdy tylko wykryta zostanie nowsza wersja firmware, co pozwala jednym kliknięciem przejść do procesu aktualizacji.

- **[EN]** Added a one-time system notification triggered right after the pad is detected, informing the user about the available firmware version and offering a direct shortcut to open the update settings.
- **[PL]** Dodano jednorazowe powiadomienie systemowe wyświetlane zaraz po wykryciu pada, informujące o dostępnej wersji firmware wraz z bezpośrednim skrótem do otwarcia ustawień aktualizacji.

- **[EN]** The update check now runs automatically on each fresh pad connection (previously required manually opening settings and clicking "Check"), while still avoiding redundant network calls or repeated notifications for the same firmware version.
- **[PL]** Sprawdzanie dostępności aktualizacji uruchamia się teraz automatycznie przy każdym nowym podłączeniu pada (wcześniej wymagało ręcznego otwarcia ustawień i kliknięcia "Sprawdź"), jednocześnie unikając zbędnych zapytań sieciowych i powtarzających się powiadomień dla tej samej wersji firmware.

---


## [2.16.8] - 2026-09-08

### UI, Hardware Integration & Architecture / Interfejs, Integracja Sprzętowa i Architektura -- Interface Tuning, HID Protocol & Agent Readiness / Optymalizacja UI, Protokół HID i Przygotowanie Agenta

- **[EN]** Optimized Web UI rendering and DOM update logic, resulting in smoother animations, lower input latency, and significantly improved interface responsiveness during heavy data processing.
- **[PL]** Zoptymalizowano renderowanie interfejsu Web UI oraz logikę aktualizacji DOM, co zapewniło płynniejsze animacje, niższe opóźnienia reakcji i znaczną poprawę wydajności interfejsu podczas przetwarzania dużych zbiorów danych.

- **[EN]** Enhanced raw HID communication protocols with **Macropad II**, fixing packet dropping issues, improving USB buffer handling, and ensuring ultra-reliable low-latency bidirectional data sync.
- **[PL]** Udoskonalono protokół komunikacji HID raw z urządzeniem **Macropad II**, eliminując gubienie pakietów, usprawniając obsługę bufora USB oraz zapewniając niezawodną dwukierunkową synchronizację danych o niskich opóźnieniach.

- **[EN]** Added dedicated extension slots and dynamic event hooks for upcoming **Macropad II** hardware modules, enabling flexible keybinding remapping and custom macro action triggers.
- **[PL]** Wprowadzono dedykowane sloty rozszerzeń i dynamiczne uchwyty zdarzeń (hooks) dla nowych funkcji **Macropad II**, umożliwiając elastyczne mapowanie klawiszy oraz wyzwalanie własnych akcji makro.

- **[EN]** Prepared core integration architecture and telemetry channels for the upcoming **Gophersun** AI agent engine, establishing secure IPC bridges and context-sharing protocols.
- **[PL]** Przygotowano architekturę integracyjną oraz kanały telemetrii pod nadchodzące podłączenie agenta AI **Gophersun**, ustanawiając bezpieczne mostki IPC i protokoły wymiany kontekstu.

- **[EN]** Updated internal device state manager to gracefully handle hot-plug events and automatic recovery upon hardware disconnection.
- **[PL]** Zaktualizowano wewnętrzny menedżer stanu urządzeń pod kątem bezpiecznej obsługi zdarzeń hot-plug oraz automatycznego przywracania połączenia po odłączeniu sprzętu.

---

## [2.16.6] - 2026-09-02

### Performance, Refactoring & Docs / Wydajność, Refaktoryzacja i Dokumentacja -- Analysis Engine & Cleanups / Silnik Analizy i Porządki

- **[EN]** Optimized AST traversal and memory allocation in both **Struct Field Alignment Optimizer** and **Unchecked Error Scanner**, delivering up to 3x faster analysis speed on large Go projects and reducing CPU usage during background re-indexes.
- **[PL]** Zoptymalizowano przechodzenie po drzewie AST oraz alokację pamięci w **Optymalizatorze Wyrównania Pól Struktur** i **Skanerze Niesprawdzonych Błędów**, co zapewnia do 3x szybszą analizę dużych projektów Go oraz zmniejsza obciążenie procesora podczas indeksowania w tle.

- **[EN]** Refactored core analyzer modules (`analyzer`, `utilsFunction.`) to decouple syntax tree parsing from workspace state management, resulting in improved code maintainability and reduced memory footprint.
- **[PL]** Przeprowadzono refaktoryzację głównych modułów analizatora (`analyzer`, `utilsFunction`), odseparowując parsowanie drzewa składniowego od zarządzania stanem przestrzeni roboczej, co poprawiło czytelność kodu i zmniejszyło zużycie pamięci RAM.

- **[EN]** Restructured internal project documentation and cleaned up `CHANGELOG.md` and `README.md` history, ensuring consistent formatting and up-to-date API references across all SunGo Tools modules.
- **[PL]** Uporządkowano wewnętrzną dokumentację projektu oraz zweryfikowano historię `CHANGELOG.md` oraz `README.md`, zapewniając spójne formatowanie oraz aktualne odnośniki API dla wszystkich modułów SunGo Tools.

---

## [2.16.4] - 2026-09-01

### Fixed & Refactored / Poprawiono i Zrefaktoryzowano -- Linux Path Sensitivity & State Cleanups / Wielkość Liter w Ścieżkach Linux i Refaktoring Stanu

- **[EN]** Fixed case-sensitivity handling in file system path resolution on Linux systems, preventing state tracking mismatches caused by case mismatches in directory paths.
- **[PL]** Naprawiono obsługę wielkości liter (case-sensitivity) przy rozwiązywaniu ścieżek w systemie plików Linux, co eliminuje rozbieżności w śledzeniu stanu aplikacji wynikające z różnic w zapisie małych i wielkich liter.

- **[EN]** Refactored the core configuration reader and version comparison modules to isolate OS-dependent path normalization, resulting in cleaner code separation and faster startup verification.
- **[PL]** Zrefaktoryzowano moduły odczytu konfiguracji oraz porównywania wersji, izolując logikę normalizacji ścieżek zależną od systemu operacyjnego, co zapewnia lepszą separację kodu i szybszą weryfikację przy uruchomieniu.
---

## [2.16.3] - 2026-09-01

### Fixed / Poprawiono -- What's New Panel & Version Tracking / Panel WhatsNew i Śledzenie Wersji

- **[EN]** Fixed an issue on Linux systems where the `What's New` panel failed to open or incorrectly evaluated the last launch version due to OS-specific path normalization issues in the global state store.
- **[PL]** Naprawiono błąd w systemach Linux, gdzie panel `What's New` nie otwierał się lub błędnie interpretował numer ostatnio uruchomionej wersji z powodu problemów z normalizacją ścieżek w pamięci stanu globalnego (global state store).

- **[EN]** Improved version persistence logic: the release notes panel now accurately displays **only once per version update** upon the first launch after an upgrade, preventing duplicate popups across multiple workspace sessions.
- **[PL]** Udoskonalono logikę retencji wersji: panel ze zmianami wyświetla się teraz precyzyjnie **tylko raz dla danej wersji** przy pierwszym uruchomieniu po aktualizacji, zapobiegając powtarzającym się powiadomieniom w kolejnych sesjach roboczych.

- **[EN]** Added seamless fallback to semver parsing, ensuring smooth handling of development and pre-release version tags on Linux environments.
- **[PL]** Dodano bezpieczne przewidywanie (fallback) dla parsera semver, co zapewnia poprawne przetwarzanie tagów wersji deweloperskich i pre-release w środowiskach Linux.



---

## [2.16.0] - 2026-08-30

### Added / Dodano -- Three New Go Code-Analysis Tools / Trzy Nowe Narzędzia Analizy Kodu Go

- **[EN]** Added the **Struct Field Alignment Optimizer**, next to Code Metrics in the SunGo Tools panel. It scans every struct in your project, calculates real memory padding based on your target architecture (`sungo.build.targetArch`), and shows exactly how many bytes are wasted by field order — e.g. "24 → 16 bytes". A one-click **Fix** button reorders the fields automatically and reformats the file.
- **[PL]** Dodano **Optymalizator Wyrównania Pól Struktur**, obok Code Metrics w panelu SunGo Tools. Skanuje każdy struct w projekcie, liczy realny padding pamięci na podstawie docelowej architektury (`sungo.build.targetArch`) i pokazuje dokładnie ile bajtów marnuje kolejność pól — np. "24 → 16 bajtów". Przycisk **Fix** jednym kliknięciem przestawia pola i formatuje plik.
- **[EN]** Added the **Unchecked Error Scanner**. Detects `err` values that get silently overwritten or fall out of scope without ever being checked, as well as calls to locally-defined functions returning `error` whose result is completely discarded. Results list with one click jumping straight to the offending line.
- **[PL]** Dodano **Skaner Niesprawdzonych Błędów**. Wykrywa wartości `err`, które zostają po cichu nadpisane albo nigdy nie są sprawdzone, a także wywołania lokalnie zdefiniowanych funkcji zwracających `error`, których wynik jest całkowicie odrzucany. Lista wyników z jednym kliknięciem przenoszącym do właściwej linii.
- **[EN]** Added the **Interface Satisfaction Navigator** — inline CodeLens above every `interface` and named type declaration showing "N implementations" / "implements N interfaces". Click to jump straight to the matching type or interface. Runs automatically for all open Go files; use the new "Interface Navigator" entry in SunGo Tools to force a manual re-index after large refactors.
- **[PL]** Dodano **Nawigator Zgodności Interfejsów** — CodeLens nad każdą deklaracją `interface` i nazwanego typu, pokazujący "N implementacji" / "implementuje N interfejsów". Kliknięcie przenosi bezpośrednio do pasującego typu lub interfejsu. Działa automatycznie dla wszystkich otwartych plików Go; nowy wpis "Interface Navigator" w SunGo Tools pozwala ręcznie wymusić ponowne zindeksowanie po większym refaktoringu.

---

## [2.16.4] - 2026-09-01

### Fixed & Refactored / Poprawiono i Zrefaktoryzowano -- Linux Path Sensitivity & State Cleanups / Wielkość Liter w Ścieżkach Linux i Refaktoring Stanu

- **[EN]** Fixed case-sensitivity handling in file system path resolution on Linux systems, preventing state tracking mismatches caused by case mismatches in directory paths.
- **[PL]** Naprawiono obsługę wielkości liter (case-sensitivity) przy rozwiązywaniu ścieżek w systemie plików Linux, co eliminuje rozbieżności w śledzeniu stanu aplikacji wynikające z różnic w zapisie małych i wielkich liter.

- **[EN]** Refactored the core configuration reader and version comparison modules to isolate OS-dependent path normalization, resulting in cleaner code separation and faster startup verification.
- **[PL]** Zrefaktoryzowano moduły odczytu konfiguracji oraz porównywania wersji, izolując logikę normalizacji ścieżek zależną od systemu operacyjnego, co zapewnia lepszą separację kodu i szybszą weryfikację przy uruchomieniu.


---

## [2.15.4] - 2026-08-30

### Added / Dodano -- Preset & Custom Project Icon Selection / Wybór Domyślnych i Własnych Ikon Projektu

- **[EN]** Enhanced the **New Project Creator** panel with an interactive **Icon Selector**. You can now choose from 8 built-in default PNG presets or upload and manage up to 8 custom PNG icons.
- **[PL]** Rozszerzono panel **Kreatora Nowego Projektu** o interaktywny **Wybór Ikon**. Użytkownik może teraz wybierać spośród 8 wbudowanych ikon domyślnych w formacie PNG lub przesłać i zapisać do 8 własnych ikon PNG.
- **[EN]** Enforced strict image format validation — icons must be in PNG format with a maximum resolution of 512x512 pixels to guarantee seamless integration with Windows (`.ico` compilation) and Linux packaging (AppImage/desktop shortcuts).
- **[PL]** Wprowadzono rygorystyczną walidację formatu obrazu — wymagane są pliki PNG o maksymalnym rozmiarze 512x512 pikseli, co zapewnia pełną kompatybilność przy automatycznej kompilacji ikon dla Windows (`.ico`) i pakietów Linux (AppImage / skróty `.desktop`).


## [2.15.2] - 2026-08-29

### Changed / Zmieniono -- New Extension Icon / Nowa Ikona Rozszerzenia

- **[EN]** Updated the extension's icon to a refreshed design of the SunGo mascot, giving the Marketplace listing and VS Code Extensions panel a cleaner, more distinctive identity.
- **[PL]** Zaktualizowano ikonę rozszerzenia, wprowadzając odświeżony wygląd maskotki SunGo, co nadaje wpisowi w Marketplace oraz panelowi rozszerzeń VS Code czystszą i bardziej rozpoznawalną tożsamość.

### Performance / Wydajność -- Startup & Dashboard Optimizations / Optymalizacje Startu i Dashboardu

- **[EN]** Reduced extension activation time by deferring initialization of non-critical panels until they're first opened, instead of loading everything eagerly at startup.
- **[PL]** Skrócono czas aktywacji rozszerzenia dzięki opóźnionej inicjalizacji paneli niekrytycznych do momentu ich pierwszego otwarcia, zamiast ładowania wszystkiego z góry przy starcie.
- **[EN]** Reworked internal caching for project metadata reads, cutting redundant filesystem lookups during repeated Dashboard refreshes.
- **[PL]** Przebudowano wewnętrzne cache'owanie odczytów metadanych projektu, ograniczając zbędne odpytywanie systemu plików przy kolejnych odświeżeniach Dashboardu.
- **[EN]** Trimmed the size of the bundled extension package by removing unused build assets, resulting in a faster install and update.
- **[PL]** Zmniejszono rozmiar spakowanego rozszerzenia poprzez usunięcie nieużywanych zasobów build, co przekłada się na szybszą instalację i aktualizację.

---

## [2.15.0] - 2026-08-23

### Added / Dodano -- Windows .exe Icon & Custom Project Icon Picker / Ikona Windows .exe i Wybór Ikony Projektu

- **[EN]** Compiled `.exe` files now embed a real Windows icon automatically — no manual steps required. SunGo converts your project's PNG icon to `.ico` and generates the necessary resource file (via `goversioninfo`) right before `go build` runs, so it's always in sync with your current icon.
- **[PL]** Skompilowane pliki `.exe` osadzają teraz automatycznie prawdziwą ikonę Windows — bez żadnych ręcznych kroków. SunGo konwertuje PNG projektu na `.ico` i generuje potrzebny plik zasobów (przez `goversioninfo`) tuż przed uruchomieniem `go build`, więc zawsze jest zsynchronizowana z aktualną ikoną.
- **[EN]** The generated resource file is cached and only rebuilt when the icon or project metadata (name, version, description) actually changes — everyday iterative builds pay no extra cost. The cache lives in `.vscode/`, out of the way of your project files.
- **[PL]** Wygenerowany plik zasobów jest cache'owany i przebudowywany tylko wtedy, gdy ikona albo metadane projektu (nazwa, wersja, opis) faktycznie się zmienią — codzienne, iteracyjne buildy nie płacą żadnej dodatkowej ceny. Cache trzymany jest w `.vscode/`, z dala od plików projektu.
- **[EN]** If `goversioninfo` isn't installed, SunGo shows a one-time dialog with the exact install command (using your existing Go toolchain) — the build still completes normally, just without an icon, until you install it.
- **[PL]** Jeśli `goversioninfo` nie jest zainstalowany, SunGo pokazuje jednorazowy dialog z dokładną komendą instalacji (przy użyciu istniejącego toolchainu Go) — build i tak kończy się normalnie, tylko bez ikony, dopóki go nie zainstalujesz.
- **[EN]** The **New Project Creator** now has a **Project Icon (PNG)** picker — choose your own icon file, or leave it empty to use SunGo's default. Either way, the icon is copied into `media/icon.png` and works automatically for both Linux Packaging (AppImage) and the new Windows `.exe` icon — one picture, both platforms.
- **[PL]** **Kreator Nowego Projektu** ma teraz wybór **Ikony Projektu (PNG)** — wybierz własny plik ikony albo zostaw puste, żeby użyć domyślnej ikony SunGo. Tak czy inaczej, ikona kopiowana jest do `media/icon.png` i działa automatycznie zarówno dla Linux Packaging (AppImage), jak i nowej ikony `.exe` na Windows — jeden obrazek, obie platformy.

---

## [2.14.2] - 2026-08-23

### Fixed / Naprawiono -- AppImage Icon / Ikona AppImage

- **[EN]** AppImage packages no longer default to SunGo's own icon. SunGo now looks for an icon inside the project first — `icon.png`, `media/icon.png`, `assets/icon.png`, or `.sungo/icon.png` — and uses the first one it finds. A new setting, **SunGo – Linux Packaging › Icon Path** (`sungo.package.iconPath`), lets you point to a custom icon location instead. SunGo's own icon is now used only as a last-resort fallback when no project icon is found.
- **[PL]** Paczki AppImage nie używają już domyślnie ikony samego SunGo. SunGo szuka teraz ikony najpierw w projekcie — `icon.png`, `media/icon.png`, `assets/icon.png` lub `.sungo/icon.png` — i używa pierwszej znalezionej. Nowe ustawienie **SunGo – Linux Packaging › Icon Path** (`sungo.package.iconPath`) pozwala wskazać inną, własną lokalizację ikony. Ikona samego SunGo jest teraz używana wyłącznie jako ostateczność, gdy w projekcie nie znaleziono żadnej ikony.

---

## [2.14.0] - 2026-08-23

### Added / Dodano -- Linux Packaging: .deb / .rpm / AppImage / Pakowanie Linux: .deb / .rpm / AppImage

- **[EN]** Added a new **Package for Linux** tool, available only when building natively on a Linux host (not when cross-compiling a Linux target from Windows). After a successful build, pick any combination of `.deb`, `.rpm`, and AppImage from a checkbox picker, and SunGo builds them all in one pass.
- **[PL]** Dodano nowe narzędzie **Package for Linux**, dostępne tylko przy buildzie natywnym na hoście Linux (nie przy cross-compile targetu Linux z poziomu Windows). Po udanym buildzie wybierz dowolną kombinację `.deb`, `.rpm` i AppImage z listy checkboxów, a SunGo zbuduje wszystkie zaznaczone formaty za jednym razem.
- **[EN]** `.deb` and `.rpm` packages are built via `nfpm`; AppImages via `appimagetool`. Package metadata (name, version, maintainer, description) is generated automatically from `go.mod` and `package.json` — nothing to configure by hand.
- **[PL]** Paczki `.deb` i `.rpm` budowane są przez `nfpm`; AppImage przez `appimagetool`. Metadane paczki (nazwa, wersja, maintainer, opis) generowane są automatycznie z `go.mod` i `package.json` — nic nie trzeba konfigurować ręcznie.
- **[EN]** A new setting, **SunGo – Linux Packaging › Default Formats**, lets you pre-select which formats are checked by default when the picker opens.
- **[PL]** Nowe ustawienie **SunGo – Linux Packaging › Default Formats** pozwala ustawić, które formaty są domyślnie zaznaczone przy otwarciu listy wyboru.
- **[EN]** All built packages land in the same `bin/` folder used by regular builds — no separate output location to hunt for.
- **[PL]** Wszystkie zbudowane paczki lądują w tym samym folderze `bin/`, którego używają zwykłe buildy — bez osobnej lokalizacji do szukania.
- **[EN]** The Dashboard's Installed Tools panel now shows a **Linux Packaging** section (`nfpm` / `appimagetool` detection status), visible only on Linux.
- **[PL]** Panel Installed Tools w Dashboardzie pokazuje teraz sekcję **Linux Packaging** (status wykrycia `nfpm` / `appimagetool`), widoczną tylko na Linuksie.

---


## [2.13.0] - 2026-08-21

### Added / Dodano -- Splash Screen / Ekran Powitalny

- **[EN]** Added a splash screen shown automatically after installing or updating the extension, displaying the SunGo Project Manager banner, the current version number, and a short tagline. A new setting, **SunGo – Splash Screen › Show On Every Startup**, lets you switch it to appear on every VS Code startup instead of only once per install/update.
- **[PL]** Dodano ekran powitalny wyświetlany automatycznie po instalacji lub aktualizacji rozszerzenia, prezentujący baner SunGo Project Manager, aktualny numer wersji oraz krótkie hasło. Nowe ustawienie **SunGo – Splash Screen › Show On Every Startup** pozwala przełączyć go na wyświetlanie przy każdym uruchomieniu VS Code zamiast tylko raz po instalacji/aktualizacji.

### Changed / Zmieniono -- Gopher Assistant Redesign / Przeprojektowanie Asystenta Gopher

- **[EN]** Redesigned the Gopher Assistant character to match the official Go gopher mascot: a teal, capsule-shaped body, small side ears, and a cream snout with visible front teeth, replacing the previous mouse-like look.
- **[PL]** Przeprojektowano postać Asystenta Gopher, dopasowując ją do oficjalnej maskotki Go: turkusowe, kapsułowe ciało, małe boczne uszy oraz kremowy pyszczek z widocznymi przednimi zębami, w miejsce poprzedniego, bardziej mysiego wyglądu.
- **[EN]** The idle animation now blinks and rolls its eyes in a small circular motion instead of staying static.
- **[PL]** Animacja stanu bezczynności teraz mruga i "przewraca" oczami po małym okręgu zamiast pozostawać statyczna.
- **[EN]** The error state now shows the gopher's eyes turning red and pulsing, along with a small animated flame above its head, instead of just the previous static red tint.
- **[PL]** Stan błędu pokazuje teraz pulsujące, czerwone oczy gophera oraz mały animowany płomień nad głową, zamiast samego wcześniejszego statycznego czerwonego poblasku.
- **[EN]** The build/compile state now fills the gopher's body with a falling stream of binary digits (0s and 1s) in the extension's brand color, alongside the existing spinning gear.
- **[PL]** Stan buildu/kompilacji wypełnia teraz ciało gophera opadającym strumieniem cyfr binarnych (0 i 1) w kolorze marki rozszerzenia, uzupełniając dotychczasowe obracające się koło zębate.

### Removed / Usunięto -- Dead "Release Assistant" Entry / Martwy wpis "Release Assistant"

- **[EN]** Removed an orphaned "Release Assistant" item from the SunGo Tools panel that pointed to a command which was never implemented.
- **[PL]** Usunięto osierocony wpis "Release Assistant" z panelu SunGo Tools, wskazujący na nigdy niezaimplementowaną komendę.

---


## [2.12.1] - 2026-08-20

### Added / Dodano -- SunGO Tools Documentation / Dokumentacja SunGO Tools

- **[EN]** Added comprehensive instructions and usage guides for the **SunGO Tools** suite directly within the documentation.
- **[PL]** Dodano szczegółowe instrukcje oraz przewodniki użytkowania dla zestawu narzędzi **SunGO Tools** bezpośrednio w dokumentacji.

### Changed / Zmieniono -- UI Refinements & Performance Improvements / Drobne poprawki interfejsu i optymalizacja wydajności

- **[EN]** Applied cosmetic and visual refinements to the user interface to ensure a more consistent look and improved overall user experience.
- **[PL]** Wprowadzono poprawki wizualne i kosmetyczne w interfejsie użytkownika, zapewniając większą spójność wyglądu oraz wyższy komfort użytkowania.
- **[EN]** Implemented key performance optimizations and code enhancements, resulting in a faster, smoother, and more responsive extension interface.
- **[PL]** Przeprowadzono optymalizacje wydajnościowe oraz usprawnienia kodu, co przekłada się na szybsze, płynniejsze i bardziej responsywne działanie interfejsu rozszerzenia.

---


## [2.12.0] - 2026-08-13

### Added / Dodano -- Fuzz Testing / Testowanie Fuzz

- **[EN]** Added a **Fuzz Testing** panel powered by Go's native fuzzer (`go test -fuzz`): pick any `FuzzXxx` function found in your project, choose how long to run it for, and start a single, time-bounded run — no background processes left running after you close the panel. On success you get an execution-count summary; if a crash is found, you get the path to the saved failing input, a ready-to-copy command to re-run just that case, and the extracted failure detail.
- **[PL]** Dodano panel **Fuzz Testing** oparty na natywnym fuzzerze Go (`go test -fuzz`): wybierz dowolną znalezioną w projekcie funkcję `FuzzXxx`, ustaw czas trwania i uruchom jeden, ograniczony czasowo przebieg — żadnych procesów w tle po zamknięciu panelu. Przy sukcesie dostajesz podsumowanie liczby wykonań; jeśli fuzzer znajdzie awarię, dostajesz ścieżkę do zapisanego wejścia, gotową do skopiowania komendę do odtworzenia tylko tego przypadku oraz wyciągnięty szczegół błędu.
- **[EN]** The Fuzz Testing panel can generate an example fuzz test for you, the same way Coverage and Benchmarks already do — pick an open `.go` file, click "Generate Example Fuzz Test", and get a ready-to-fill skeleton with seed values and assertions marked as TODO.
- **[PL]** Panel Fuzz Testing potrafi wygenerować przykładowy test fuzz, tak samo jak już robią to Coverage i Benchmarks — wybierz otwarty plik `.go`, kliknij "Generate Example Fuzz Test" i dostań gotowy do uzupełnienia szkielet z wartościami seed i asercjami oznaczonymi jako TODO.
- **[EN]** Fuzz Testing can be assigned to a MacroPAD key, just like Coverage and Benchmarks — opening the panel with a key press works the same way; the fuzz run itself always starts manually from inside the panel.
- **[PL]** Fuzz Testing można przypisać do klawisza MacroPAD, tak samo jak Coverage i Benchmarks — otwarcie panelu wciśnięciem klawisza działa tak samo; sam przebieg fuzzingu zawsze startuje ręcznie z poziomu panelu.

---


## [2.11.0] - 2026-08-09

### Added / Dodano -- Test Coverage, Benchmarks & Dependency Graph / Pokrycie Testami, Benchmarki i Graf Zależności

- **[EN]** Added a **Test Coverage Viewer**: runs your project's tests with coverage tracking, highlights covered and uncovered lines directly in the editor, and shows a sortable per-file coverage summary — so you can see at a glance which parts of your codebase still need tests.
- **[PL]** Dodano **Test Coverage Viewer**: uruchamia testy projektu ze śledzeniem pokrycia, podświetla pokryte i niepokryte linie bezpośrednio w edytorze oraz pokazuje sortowalne podsumowanie pokrycia per plik — dzięki czemu od razu widać, które fragmenty kodu wciąż potrzebują testów.

- **[EN]** Added a **Benchmark Runner** with persistent run history: execute your project's benchmarks with one click, compare any two past runs side by side (faster/slower/new/removed), and follow a chosen benchmark's performance trend over time on a chart.
- **[PL]** Dodano **Benchmark Runner** z trwałą historią przebiegów: uruchamiasz benchmarki projektu jednym kliknięciem, porównujesz dowolne dwa wcześniejsze przebiegi obok siebie (szybciej/wolniej/nowy/usunięty) oraz śledzisz na wykresie trend wydajności wybranego benchmarku w czasie.

- **[EN]** Added an **Interactive Dependency Graph**: visualizes your external module dependencies (click a node to reveal its own dependencies, double-click to open it on pkg.go.dev) side by side with your internal package structure. For smaller, single-package projects it automatically falls back to a file-level view, showing how your individual `.go` files relate to each other.
- **[PL]** Dodano **Interaktywny Graf Zależności**: wizualizuje zewnętrzne zależności modułów (kliknięcie węzła odsłania jego własne zależności, podwójne kliknięcie otwiera go na pkg.go.dev) obok struktury wewnętrznych pakietów projektu. Dla mniejszych, jednopakietowych projektów automatycznie przełącza się na widok na poziomie plików, pokazując jak poszczególne pliki `.go` się ze sobą łączą.

- **[EN]** Both the Coverage Viewer and Benchmark Runner can now generate example test/benchmark skeletons for you: pick an open `.go` file and click "Generate Example Tests" (or "...Benchmarks") to get ready-to-fill stubs for a couple of your functions, complete with TODO markers — a quick way to get started when a project has no tests yet.
- **[PL]** Zarówno Coverage Viewer, jak i Benchmark Runner potrafią teraz wygenerować przykładowe szkielety testów/benchmarków: wybierz otwarty plik `.go` i kliknij "Generate Example Tests" (lub "...Benchmarks"), aby dostać gotowe do uzupełnienia szkielety dla kilku funkcji, ze znacznikami TODO — szybki start, gdy projekt nie ma jeszcze żadnych testów.

- **[EN]** Added ready-made Benchmark and edge-case testing patterns to the Snippet Manager's Testing category — a basic benchmark, side-by-side sub-benchmark comparisons, and a nil/empty/error-path test pattern for quickly raising coverage.
- **[PL]** Dodano gotowe wzorce benchmarków i testów przypadków brzegowych do kategorii Testing w Snippet Managerze — podstawowy benchmark, porównanie kilku implementacji obok siebie oraz wzorzec testu nil/pusty/ścieżka błędu do szybkiego podnoszenia pokrycia.

### Fixed / Poprawiono -- Project Switching / Przełączanie Projektów

- **[EN]** Fixed the Explorer view not reliably reappearing after selecting a project from the SunGo Projects list — it now switches back to the Explorer every time, regardless of what was previously visible.
- **[PL]** Naprawiono niekonsekwentne pojawianie się widoku Explorera po wybraniu projektu z listy SunGo Projects — teraz zawsze przełącza z powrotem na Explorer, niezależnie od tego, co było wcześniej widoczne.

---

## [2.10.6] - [2.10.8] - 2026-07-

### ⚠️ Test Build (Pre-release)
### ⚠️ Wersje Testowe (Pre-release)

---

[2.10.5] - 2026-08-08

### Changed / Zmieniono -- Bundled Build for Faster Startup / Zbundlowany build dla szybszego startu

[EN] Switched the extension's build process to bundling: instead of shipping hundreds of separate JavaScript files, the entire extension now compiles down to a single optimized file. This resolves VS Code's "too many files" performance warning, noticeably reduces the installed extension's footprint, and speeds up how quickly the extension becomes ready after VS Code starts.
[PL] Zmieniono proces budowania rozszerzenia na bundlowany: zamiast setek osobnych plików JavaScript, całe rozszerzenie kompiluje się teraz do jednego, zoptymalizowanego pliku. Rozwiązuje to ostrzeżenie VS Code o zbyt dużej liczbie plików, zauważalnie zmniejsza rozmiar zainstalowanego rozszerzenia i przyspiesza moment, w którym rozszerzenie jest gotowe do pracy po starcie VS Code.
[EN] USB/MacroPAD hardware communication continues to work exactly as before — the low-level device driver was deliberately kept outside the bundle to preserve full compatibility across Windows, macOS, and Linux.
[PL] Komunikacja z MacroPAD przez USB działa dokładnie tak samo jak wcześniej — sterownik niskopoziomowy został celowo pozostawiony poza bundlem, aby zachować pełną kompatybilność na Windows, macOS i Linuksie.

---

## [2.10.4] - 2026-08-07

### Added / Dodano -- Saved Repository List for Publish Any Files to Any Repo / Lista zapisanych repozytoriów dla Publish Any Files to Any Repo

- **[EN]** Added a saved repositories list to the **Publish Any Files to Any Repo** tool, letting you store up to 10 frequently used destinations and switch between them with a single click, while still being able to type a custom URL at any time. Repositories you successfully publish to are remembered automatically.
- **[PL]** Dodano listę zapisanych repozytoriów do narzędzia **Publish Any Files to Any Repo**, pozwalającą zachować do 10 najczęściej używanych adresów docelowych i przełączać się między nimi jednym kliknięciem, z zachowaniem możliwości wpisania własnego adresu w dowolnej chwili. Repozytoria, do których udało się opublikować pliki, są zapamiętywane automatycznie.

### Fixed / Poprawiono -- Isolated Working Folders & Automatic Cleanup / Izolowane foldery robocze i automatyczne czyszczenie

- **[EN]** Fixed an issue where switching between repository URLs in **Publish Any Files to Any Repo** could leave behind a stale working folder tied to a previously used address. Each repository now uses its own dedicated, isolated working folder, which is automatically cleaned up after every publish attempt — eliminating any conflict or leftover state when moving between repositories.
- **[PL]** Naprawiono problem, w którym przełączanie się między adresami repozytoriów w narzędziu **Publish Any Files to Any Repo** mogło pozostawiać nieaktualny folder roboczy powiązany z wcześniej użytym adresem. Każde repozytorium korzysta teraz z własnego, odizolowanego folderu roboczego, automatycznie czyszczonego po każdej próbie publikacji — co eliminuje ryzyko konfliktu lub pozostałości przy przełączaniu się między repozytoriami.

- **[EN]** Further hardened the Project Notes single-instance safeguard on MacroPAD II so it now also recognizes notes already open in a background tab, not just the currently active one — fully eliminating any remaining edge case of duplicate windows.
- **[PL]** Dodatkowo wzmocniono zabezpieczenie pojedynczej instancji Project Notes na MacroPAD II, tak aby rozpoznawało również notatki otwarte w tle, a nie tylko w aktywnej zakładce — całkowicie eliminując pozostałe przypadki powielania okien.


---
## [2.10.3] - 2026-08-07

### Performance & Optimization / Wydajność i optymalizacja

- **[EN]** Significantly improved the refresh speed of the Tools tab through targeted code refactoring and performance optimizations. Streamlined execution logic to enhance overall system responsiveness.
- **[PL]** Znacząco przyspieszono odświeżanie zakładki Tools dzięki głębokiej refaktoryzacji kodu oraz optymalizacjom wydajnościowym. Zoptymalizowano logikę wykonywania operacji, poprawiając ogólną responsywność aplikacji.

---

## [2.10.2] - 2026-08-07

### Fixed / Poprawiono -- MacroPAD II Hardware Detection & Settings Access / Wykrywanie sprzętu MacroPAD II i dostęp do ustawień

- **[EN]** Fixed an issue where MacroPAD II was not properly detected by the extension and the Pad Settings panel became inaccessible following bundle configuration changes in the previous build. Restored full native HID detection and seamless access to hardware configuration views.
- **[PL]** Naprawiono problem, w którym MacroPAD II nie był prawidłowo wykrywany przez rozszerzenie, a panel ustawień pada pozostawał niedostępny po zmianach w konfiguracji bundlera z poprzedniej kompilacji. Przywrócono pełne natywne wykrywanie HID oraz bezproblemowy dostęp do widoków konfiguracji sprzętu.

---

## [2.10.1] - 2026-08-07

### Fixed / Poprawiono -- Project Notes Multi-Launch Guard on MacroPAD II / Zabezpieczenie przed wielokrotnym uruchamianiem Project Notes z MacroPAD II

- **[EN]** Resolved a issue where invoking the **Project Notes** tool via any hardware key (A, B, C, S1, or S2) on MacroPAD II caused the notes view to launch multiple times or spawn duplicate panel instances. Key press handling for Project Notes now enforces a strict single-instance debounce and focus check, ensuring smooth, predictable navigation without window clutter.
- **[PL]** Rozwiązano problem, w którym wywołanie narzędzia **Project Notes** za pomocą dowolnego klawisza fizycznego (A, B, C, S1 lub S2) na MacroPAD II powodowało wielokrotne uruchamianie widoku notatek lub tworzenie zduplikowanych instancji panelu. Obsługa naciśnięcia klawisza dla Project Notes wymusza teraz rygorystyczną kontrolę pojedynczej instancji oraz wyciszanie powtórzeń (debounce), co gwarantuje płynne i przewidywalne działanie bez powielania okien.

---

## [2.10.0] - 2026-08-05

### Added / Dodano -- Unique Key Assignment & Adaptive Label Styles / Unikalne przypisania klawiszy i adaptacyjny styl etykiet

- **[EN]** Introduced unique tool-to-key assignment for the MacroPAD: as soon as a tool is bound to key A, B, C, S1 or S2, it automatically disappears from the other keys' selection lists, making duplicate assignments impossible to create directly from the UI.
- **[PL]** Wprowadzono unikalne przypisania narzędzi do klawiszy MacroPAD: gdy narzędzie zostanie przypisane do klawisza A, B, C, S1 lub S2, automatycznie znika z list wyboru pozostałych klawiszy, co eliminuje możliwość przypadkowego zdublowania przypisania.

- **[EN]** Added automatic conflict resolution with a friendly notification: if a duplicate assignment is ever detected (e.g. carried over from an older configuration), SunGo clears the outdated one and informs you which key was affected.
- **[PL]** Dodano automatyczne rozwiązywanie konfliktów wraz z czytelnym powiadomieniem: jeśli kiedykolwiek wykryty zostanie zdublowany przydział (np. z wcześniejszej konfiguracji), SunGo porządkuje starsze przypisanie i informuje, którego klawisza to dotyczyło.

- **[EN]** Added a new "Tools label style" option in Pad Settings, letting you choose how the assigned key marker is displayed next to each entry in the SunGo Tools panel: plain text, text with an emoji marker, or text with a colored icon.
- **[PL]** Dodano nową opcję "Styl etykiety w Tools" w ustawieniach pada, pozwalającą wybrać sposób wyświetlania znacznika przypisanego klawisza obok narzędzia w panelu SunGo Tools: sam tekst, tekst ze znacznikiem emoji lub tekst z kolorową ikoną.

### Fixed / Poprawiono -- Cross-Platform Label Rendering & Full Tool Coverage / Renderowanie etykiet na różnych platformach i pełne pokrycie narzędzi

- **[EN]** Fixed the key-assignment marker rendering incorrectly on some platforms (appearing as a blank square on Linux or as literal placeholder text on Windows) by introducing a colored-icon indicator that renders reliably across Windows, macOS, and Linux.
- **[PL]** Naprawiono nieprawidłowe wyświetlanie znacznika przypisanego klawisza na niektórych platformach (puste kwadraty na Linuksie lub dosłowny tekst zastępczy na Windows), wprowadzając wskaźnik w postaci kolorowej ikony, który renderuje się poprawnie na Windows, macOS i Linuksie.

- **[EN]** Expanded the tool selection lists in Pad Settings to cover all 14 available SunGo Tools (previously only 10 were selectable), and completed the remaining English/Polish translation entries for full localization coverage.
- **[PL]** Rozszerzono listy wyboru narzędzi w ustawieniach pada o wszystkie 14 dostępnych narzędzi SunGo (wcześniej dostępnych było tylko 10) oraz uzupełniono brakujące wpisy tłumaczeń angielskich i polskich dla pełnego pokrycia lokalizacji.

---

## [2.9.2] - 2026-08-05

### Fixed / Poprawiono
- **[EN]** Fixed live refresh of SunGo Tools Explorer entries so MacroPAD key prefix labels update immediately after assignment changes.
- **[PL]** Naprawiono odświeżanie panelu SunGo Tools na żywo, dzięki czemu prefiksy przypisanych klawiszy MacroPAD aktualizują się od razu po zmianie funkcji.

---

## [2.9.1] - 2026-08-05

### Added / Dodano
- **[EN]** Displayed assigned SunGO MacroPAD II key markers (`A`, `B`, `C`, `S1`, `S2`) next to SunGo Tools panel entries for instant hardware mapping visibility.
- **[PL]** Wyświetlanie przypisango klawisza SunGO MacroPAD II (`A`, `B`, `C`, `S1`, `S2`) przy pozycjach panelu SunGo Tools, umożliwiając szybkie rozpoznanie przypisania.

### Changed / Zmieniono
- **[EN]** Aligned tool labels with fixed-width key prefixes in the Explorer tree view for a cleaner and more consistent layout.
- **[PL]** Wyrównano etykiety narzędzi w widoku drzewa Explorera za pomocą stałych prefiksów klawiszy, poprawiając czytelność układu.

---

## [2.9.0] - 2026-07-29

### Added / Dodano -- Built-in Documentation Generator / Wbudowany Generator Dokumentacji

- **[EN]** Added an automated Documentation Generator module in Webview that scans project architecture, parses headers via `headerGen.ts`, inspects `go.mod` (module name and Go version), executes `go list -json ./...` with a custom stream parser, and builds a clean workspace directory tree.
- **[PL]** Dodano zautomatyzowany moduł Generatora Dokumentacji w Webview, który skanuje strukturę projektu, analizuje nagłówki przez `headerGen.ts`, odczytuje `go.mod` (nazwę modułu i wersję Go), uruchamia `go list -json ./...` z własnym parserem strumienia oraz generuje czyste drzewo katalogów obszaru roboczego.

- **[EN]** Implemented structured document generation (`Docs/README.<LANG>.md`, `ARCHITECTURE`, `API`, `CONTRIBUTING`) following the "README = index + links" architectural rule, with automatic EN/PL cross-linking support.
- **[PL]** Zaimplementowano generowanie ustrukturyzowanych dokumentów (`Docs/README.<LANG>.md`, `ARCHITECTURE`, `API`, `CONTRIBUTING`) zgodnie z zasadą „README = indeks + odnośniki”, wraz z automatycznym podlinkowaniem wersji językowej EN/PL.

### Changed & Optimized / Zmieniono i Zoptymalizowano -- Webview UI Alignment / Spójność UI Webview

- **[EN]** Unified Generator UI with dark theme styling matching `PadSettingsViewNoDevice` (`#1e1e1e` / `#32CD32`), including live directory tree preview, PL/EN language toggle, and dual-language generation options.
- **[PL]** Ujednolicono interfejs Generatora z ciemnym motywem graficznym zgodnym z `PadSettingsViewNoDevice` (`#1e1e1e` / `#32CD32`), dodając podgląd drzewa katalogów na żywo, przełącznik języka PL/EN oraz opcję jednoczesnej generacji w obu językach.

---


## [2.8.0] - 2026-07-27

### Added / Dodano -- In-Doc Search Engine / Lokalna wyszukiwarka w dokumentacji

- **[EN]** Added a fast, client-side search engine for rendered documentation (`docBody`). Features a "🔎 Find" topbar button and `Ctrl+F` webview shortcut, real-time match highlighting (`<mark>`) preserving DOM syntax highlighting, match counter (`n/N`), arrow/keyboard navigation with auto-scroll to the active highlight, and instant dismissal via `Esc` or `✕`.
- **[PL]** Dodano szybką, lokalną wyszukiwarkę treści wewnątrz wyrenderowanej dokumentacji (`docBody`). Oferuje przycisk „🔎 Find” na górnym pasku, skrót `Ctrl+F` (przechwytywany w webview), dynamiczne podświetlanie trafień (`<mark>`) bez naruszania kolorowania składni (przeszukiwanie węzłów tekstowych DOM), licznik wyników (`n/N`), nawigację klawiaturą z auto-scrollem do aktywnego elementu oraz szybkie zamykanie klawiszem `Esc` lub przyciskiem `✕`.

### Changed / Zmieniono -- Status Bar Branding & MacroPAD Alignment / Aktualizacja paska stanu i spójność z MacroPAD

- **[EN]** Updated status bar item label from "SunGO Creator" to "Project Creator" and added a rocket icon, aligning visual cues with Key #2 on SunGo MacroPAD I and II.
- **[PL]** Zmieniono etykietę na belce stanu z „SunGO Creator” na „Project Creator” oraz dodano ikonę rakiety, zapewniając pełną spójność wizualną z klawiszem nr 2 na urządzeniach SunGo MacroPAD I i II.

### Optimized / Zoptymalizowano -- Performance & Webview Rendering / Optymalizacja wydajności i renderowania

- **[EN]** Refactored search algorithm and webview script execution for zero-latency DOM traversal and overall memory footprint reduction.
- **[PL]** Przeprowadzono optymalizację kodu i algorytmu przeszukiwania drzewa DOM wewnątrz webview, co zapewnia natychmiastowe działanie bez ponownego odpytywania źródła oraz mniejsze zużycie zasobów.

---


## [2.7.9] - 2026-07-24

### Fixed / Poprawiono -- Encoder Zero-Value Handling / Obsługa zerowych raportów enkodera

- **[EN]** Fixed an issue where idle or zero-value HID reports (`value === 0`) from the encoder were erroneously processed as counter-clockwise rotation, preventing accidental trigger of CCW actions (e.g. zoom out).
- **[PL]** Naprawiono błąd, w którym jałowe raporty HID o wartości zerowej (`value === 0`) z enkodera były błędnie interpretowane jako obrót w lewo, co zapobiega przypadkowemu wyzwalaniu akcji CCW (np. pomniejszaniu).

### Added / Dodano -- Function Navigation via Encoder / Nawigacja po funkcjach za pomocą enkodera

- **[EN]** Added next/previous function navigation actions (`next_function` / `prev_function`) assignable to encoder turns, allowing rapid jumping between function definitions within the active file.
- **[PL]** Dodano obsługę nawigacji po funkcjach (następna / poprzednia funkcja) dla pokrętła enkodera, umożliwiającą szybkie przeskakiwanie pomiędzy definicjami funkcji w aktywnym pliku.

---

## [2.7.8] - 2026-07-23

### Fixed / Poprawiono -- Linux HID Handling / Obsługa HID Linux

- **[EN]** Fixed an issue on Linux where scrolling the wheel (Encoder 0) falsely triggered the second encoder's button by implementing strict HID report filtering for shared `hidraw` paths.
- **[PL]** Naprawiono błąd w systemie Linux, w którym użycie rolki (Encoder 0) błędnie aktywowało przycisk drugiego enkodera, poprzez wdrożenie rygorystycznego filtrowania raportów HID dla współdzielonych ścieżek `hidraw`.

### Added / Dodano

- **[EN]** Added detection for shared endpoints and explicit dropping of standard mouse and keyboard reports (IDs 1, 2, 3), ensuring only valid `0x04` encoder payloads are processed.
- **[PL]** Dodano wykrywanie współdzielonych punktów końcowych oraz jawne odrzucanie standardowych raportów myszy i klawiatury (ID 1, 2, 3), co gwarantuje przetwarzanie wyłącznie prawidłowych pakietów enkodera z prefiksem `0x04`.

---
## [2.7.4] - [2.7.7] - 2026-07-23

### ⚠️ Test Build (Pre-release)
### ⚠️ Wersje Testowe (Pre-release)

- **[EN]** Unofficial experimental release available on GitHub. This build is intended specifically for verifying the correct reading of the `Report ID` and `Payload` structure in **HID RAW** mode.

**Known Issues:**
* Incorrect behavior of encoders on Linux operating systems.

------------

- **[PL]** Nieoficjalne wydanie eksperymentalne udostępnione na GitHubie. Wersja ta jest przeznaczona wyłącznie do weryfikacji poprawności odczytu `Report ID` oraz struktury `Payload` w trybie **HID RAW**.

**Znane problemy:**
* Nieprawidłowe zachowanie enkoderów w systemach z rodziny Linux.

---

## [2.7.3] - 2026-07-19

### Fixed / Naprawiono -- Encoder Input Architecture (ENC1 / SW0 / SW1)

- **[EN]** Redesigned the input path for ENC1 rotation and SW0/SW1 push events, replacing the previous simulated F13–F24 keypress approach with a dedicated raw HID input channel (Report ID 4, on an isolated vendor-defined Usage Page). The previous approach relied on the host OS correctly mapping extended function keys (F13–F24) to keyboard events before VS Code's `keybindings` contribution could intercept them — a mapping that Windows generally handles out of the box but that Linux (X11 and Wayland) frequently does not, depending on distribution, desktop environment, and kernel version. This made encoder actions unreliable or entirely non-functional depending on the user's platform.

  With this release, the firmware 5.9.3 pushes raw rotation/press events directly over a second, read-only HID interface, and the extension consumes them and resolves the assigned action locally, without any dependency on OS-level key capture. This removes the platform dependency entirely and applies uniformly across Windows, Linux, and macOS.

  During Windows validation, two related defects surfaced and were corrected:
  1. The extension's hardware-connect routine initialized the HID connection twice in sequence; the encoder event listener was attached to the first (short-lived) handle, which was then closed and replaced before any physical input occurred — silently discarding all encoder/switch events. The listener is now bound at the point the handle is created, guaranteeing it always tracks the live connection.
  2. On Windows, `node-hid` prefixes incoming report buffers with the Report ID byte, shifting all subsequent field offsets by one relative to what the firmware sends; this caused every event to be misread as an unrecognized source. Offset detection is now automatic and platform-independent.

  Encoder assignment in Settings (action-per-direction for ENC1, action-per-press for SW0/SW1) is unchanged from the user's perspective — only the underlying transport was replaced.

  **Status:** verified end-to-end on Windows. Linux validation is in progress; macOS validation is pending.

- **[PL]** Przeprojektowano ścieżkę obsługi zdarzeń obrotu ENC1 oraz naciśnięć SW0/SW1, zastępując dotychczasowe podejście oparte na symulowanych klawiszach F13–F24 dedykowanym kanałem surowych raportów HID (Report ID 4, na wydzielonym, niestandardowym Usage Page). Poprzednie rozwiązanie wymagało, aby system operacyjny poprawnie zmapował rozszerzone klawisze funkcyjne (F13–F24) na zdarzenia klawiatury, zanim mechanizm `keybindings` wtyczki VS Code mógł je przechwycić — mapowanie, które Windows zwykle obsługuje bez dodatkowej konfiguracji, ale które na Linuksie (X11 i Wayland) często zawodzi, w zależności od dystrybucji, środowiska graficznego i wersji jądra. Powodowało to niestabilne działanie enkodera lub jego całkowity brak działania w zależności od platformy użytkownika.

  Od tej wersji firmware 5.9.3 wysyła surowe zdarzenia obrotu/naciśnięcia bezpośrednio przez drugi, przeznaczony tylko do odczytu interfejs HID, a wtyczka odbiera je i lokalnie rozstrzyga przypisaną akcję, bez żadnej zależności od przechwytywania klawiszy na poziomie systemu. Eliminuje to zależność platformową całkowicie i działa jednolicie na Windows, Linux i macOS.

  Podczas testów na Windows ujawniono i naprawiono dwa powiązane błędy:
  1. Procedura wykrywania sprzętu w wtyczce inicjalizowała połączenie HID dwukrotnie pod rząd; nasłuchiwacz zdarzeń enkodera był podpinany do pierwszego, krótkotrwałego uchwytu, który następnie był zamykany i zastępowany, zanim doszło do jakiejkolwiek fizycznej interakcji — co powodowało ciche odrzucanie wszystkich zdarzeń enkodera/przycisków. Nasłuchiwacz jest teraz podpinany w momencie tworzenia uchwytu, co gwarantuje, że zawsze śledzi aktywne połączenie.
  2. Na Windows biblioteka `node-hid` poprzedza przychodzące bufory raportów bajtem Report ID, przesuwając wszystkie kolejne pola o jeden bajt względem tego, co wysyła firmware; powodowało to błędne odczytanie każdego zdarzenia jako nierozpoznanego źródła. Wykrywanie przesunięcia jest teraz automatyczne i niezależne od platformy.

  Przypisywanie akcji w Ustawieniach (akcja per kierunek dla ENC1, akcja per naciśnięcie dla SW0/SW1) pozostaje bez zmian z perspektywy użytkownika — zmienił się wyłącznie mechanizm transportu.

  **Status:** zweryfikowano end-to-end na Windows. Weryfikacja na Linux w toku; weryfikacja na macOS oczekująca.

---
## [2.7.2] 

- Testing wersion -- 
---

## [2.7.1] - 2026-07-18

### Optimized / Zoptymalizowano -- Project Notes / Notatki projektu

- **[EN]** Fully integrated the Project Notes layout, interactive markdown checkboxes, and execution error boundaries with the native NLS localization architecture  for seamless multilingual support.
- **[PL]** W pełni zintegrowano szablon struktury notatek, interaktywne pola wyboru (checkboxy) oraz obsługę błędów wykonawczych z natywną architekturą lokalizacji NLS , zapewniając płynne wsparcie wielojęzyczne.

---

## [2.7.0] - 2026-07-16

### Fixed & Optimized / Poprawiono i Zoptymalizowano  -- Github templates 

- **[EN]** Resolved an issue where the extension output console would freeze after creating a project structure by decoupling log rendering from filesystem cleanup, ensuring complete log compilation and `go mod init` output visibility.
- **[PL]** Naprawiono błąd polegający na zawieszaniu konsoli wyjściowej (Output) po wygenerowaniu struktury projektu poprzez uniezależnienie renderowania logów od operacji czyszczenia dysku, co zapewnia pełną widoczność logów oraz procesu `go mod init`.
- **[EN]** Optimized asynchronous error handling during GitHub template cloning to ensure graceful fallback paths and accurate status synchronization across the SunGo project manager panels.
- **[PL]** Zoptymalizowano asynchroniczną obsługę błędów podczas klonowania szablonów z serwisu GitHub, gwarantując bezpieczne procedury awaryjne (fallback) oraz stabilną synchronizację statusu w panelu menedżera projektów SunGo.

---

## [2.6.9] 

- Testing wersion -- 

---

## [2.6.8] - 2026-07-13

### Changed / Zmieniono

- **[EN]** Code optimization and performance improvements to ensure smoother application response.
- **[PL]** Optymalizacja kodu oraz poprawki wydajnościowe zapewniające płynniejsze działanie aplikacji.

### Fixed / Poprawiono

- **[EN]** Fixed various translation and localization issues across the user interface.
- **[PL]** Poprawiono błędy w tłumaczeniach oraz drobne potknięcia lokalizacyjne w interfejsie użytkownika.

---

## [2.6.7] - 2026-07-07

### Added / Dodano

- **[EN]** Added a contextual link in the Dashboard's Hardware section, shown only when no SunGO MacroPAD is detected, linking directly to the build guide for MacroPAD I and MacroPAD II.
- **[PL]** Dodano kontekstowy link w sekcji Hardware Dashboardu, wyświetlany wyłącznie gdy nie wykryto żadnego SunGO MacroPAD, prowadzący bezpośrednio do instrukcji budowy MacroPAD I i MacroPAD II.

---

## [2.6.6] - 2026-07-06

### Added / Dodano

- **[EN]** The Dashboard's "Installed Tools" panel now displays live SunGO MacroPAD hardware status, showing the detected version (MacroPAD I or II) and firmware, or a clear "None" indicator when no device is connected.
- **[PL]** Panel "Installed Tools" w Dashboardzie wyświetla teraz status podłączonego SunGO MacroPAD w czasie rzeczywistym, pokazując wykrytą wersję (MacroPAD I lub II) wraz z wersją firmware, lub czytelny wskaźnik "Brak" gdy urządzenie nie jest podłączone.
- **[EN]** Reorganized the "Installed Tools" panel into two clearly labeled subsections, Software and Hardware, for improved readability.
- **[PL]** Podzielono panel "Installed Tools" na dwie czytelnie oznaczone podsekcje, Software i Hardware, dla lepszej przejrzystości.

---

## [2.6.5] - 2026-07-06

### Changed & Fixed / Zmieniono i Poprawiono

- **[EN]** Optimized the execution of the `go run` command triggered from the SunGO MacroPAD.
- **[PL]** Zoptymalizowano wywołanie komendy `go run` uruchamianej z poziomu urządzenia SunGO MacroPAD.
- **[EN]** Added new communication commands between the extension and MacroPAD II in preparation for the upcoming firmware 5.9.3 release.
- **[PL]** Dodano nowe komendy w komunikacji pomiędzy wtyczką a urządzeniem MacroPAD II, przygotowane dla nadchodzącego firmware w wersji 5.9.3.
- **[EN]** Optimized the communication protocol to significantly improve data transfer speed and overall responsiveness.
- **[PL]** Zoptymalizowano protokół komunikacyjny, znacznie poprawiając szybkość przesyłania danych i ogólną responsywność działania.

---

## [2.6.4] - 2026-07-03

### Changed & Fixed / Zmieniono i Poprawiono

- **[EN]** General code cleanup and refactoring to improve readability and maintainability.
- **[PL]** Przeprowadzono porządkowanie kodu w celu poprawy jego czytelności i łatwości utrzymania.
- **[EN]** Applied fixes and improvements in communication with MacroPAD v2 to ensure compatibility with the recent firmware update to v5.9.2.
- **[PL]** Wprowadzono poprawki w komunikacji z urządzeniem MacroPAD v2, dostosowujące rozszerzenie do najnowszej aktualizacji firmware w wersji 5.9.2.

---

## [2.6.3] - 2026-06-24

### Fixed / Poprawiono

- **[EN]** Fixed a typo where the non-existent command was called, causing the action to fail silently without execution.
- **[PL]** Naprawiono literówkę polegającą na wywoływaniu nieistniejącej komendy, co skutkowało brakiem reakcji i cichym pominięciem wykonania polecenia.
- **[EN]** Fixed the VS Code startup execution sequence: `checkHardware` now detects the pad while `this.context` is null (skipping `restoreDeviceState`), and once `setContext(context)` is invoked via `extension.ts` or `display()`, `restoreDeviceState()` correctly restores the state sequence ('L' + 'C' + 'X'/'Z').
- **[PL]** Poprawiono kolejność wykonywania ścieżek przy starcie VS Code: `checkHardware` wykrywa pad, gdy `this.context` jest nullem (pomijając `restoreDeviceState`), a po wywołaniu `setContext(context)` z poziomu `extension.ts` lub `display()` następuje poprawne odtworzenie sekwencji stanu (`restoreDeviceState()` -> 'L' + 'C' + 'X'/'Z').
- **[EN]** Applied general code quality improvements, optimizations, and stability fixes within `PadSettingsView2` and `Encoder` commands.
- **[PL]** Wprowadzono ogólne poprawki jakościowe, optymalizacje oraz drobne poprawki w obrębie `PadSettingsView2` oraz komend `Encoder`.

---

## [2.6.2] - 2026-06-23

### Added / Dodano

- **[EN]** Introduced a dedicated webview panel displayed when no SunGO MacroPAD is detected, providing connection guidance and a one-click device re-detection mechanism.
- **[PL]** Dodano dedykowany panel webview, wyświetlany gdy żaden SunGO MacroPAD nie zostanie wykryty, zawierający wskazówki dotyczące połączenia oraz mechanizm ponownego wykrywania urządzenia jednym kliknięciem.
- **[EN]** Added full bilingual NLS localization keys (`pad.nodevice.*`) for the new no-device panel across both English and Polish language packs.
- **[PL]** Dodano pełny zestaw dwujęzycznych kluczy lokalizacyjnych NLS (`pad.nodevice.*`) dla nowego panelu braku urządzenia w pakietach językowych angielskim i polskim.

### Fixed / Poprawiono

- **[EN]** Resolved an issue where opening the MacroPAD settings without any device connected would silently fall through to the V1 configuration panel instead of informing the user.
- **[PL]** Naprawiono błąd, w którym otwarcie ustawień MacroPAD bez podłączonego urządzenia cicho otwierało panel konfiguracji V1 zamiast poinformować użytkownika o braku urządzenia.
- **[EN]** Improved hardware version detection logic in to explicitly match both the USB Product ID and the device serial number (`SR-2026-4050` for V1, `SR-2026-5050` for V2), with a safe V1 fallback for unrecognized hardware variants.
- **[PL]** Ulepszono logikę wykrywania wersji sprzętu, by jawnie dopasowywać zarówno USB Product ID, jak i numer seryjny urządzenia (`SR-2026-4050` dla V1, `SR-2026-5050` dla V2), z bezpiecznym fallbackiem do V1 dla nierozpoznanych wariantów sprzętowych.
- **[EN]** Extended the `openPadSettings` command routing in `extension.ts` to a three-way branch: `NONE` opens the no-device panel, `V2` opens the MacroPAD II settings, and `V1` opens the standard settings view.
- **[PL]** Rozszerzono routing komendy `openPadSettings` w `extension.ts` do trójnikowego rozgałęzienia: `NONE` otwiera panel braku urządzenia, `V2` otwiera ustawienia MacroPAD II, a `V1` otwiera standardowy panel ustawień.
- **[EN]** Corrected a CSS layout defect in the no-device panel where a negative `margin-top` value caused the subtitle element to visually overlap the title.
- **[PL]** Poprawiono błąd układu CSS w panelu braku urządzenia, gdzie ujemna wartość `margin-top` powodowała wizualne nachodzenie elementu podtytułu na tytuł.

---

## [2.6.1] - 2026-06-22

### Fixed / Poprawiono

- **[EN]** Enhanced execution velocity for commands transmitted to MacroPAD II via HID RAW protocols.
- **[PL]** Zwiększono szybkość działania i wykonywania komend wysyłanych do MacroPAD II przez protokół HID RAW.
- **[EN]** Conducted general performance fine-tuning to elevate overall system responsiveness.
- **[PL]** Przeprowadzono ogólne dostrojenie wydajności w celu zwiększenia ogólnej responsywności systemu.
- **[EN]** Addressed general performance bottlenecks to smooth out overall system responsiveness.
- **[PL]** Wyeliminowano ogólne wąskie gardła wydajnościowe, zwiększając płynność i responsywność systemu.

### Optimized / Zoptymalizowano

- **[EN]** Streamlined the internal codebase through comprehensive code cleanup for better maintainability.
- **[PL]** Uporządkowano wewnętrzną strukturę kodu poprzez kompleksowe czyszczenie, poprawiając łatwość jego utrzymania.
- **[EN]** Executed global performance optimizations to minimize runtime overhead and resource consumption.
- **[PL]** Przeprowadzono globalną optymalizację działania aplikacji w celu zminimalizowania narzutu systemowego i zużycia zasobów.

---

## [2.6.0] - 2026-06-16

### Added / Dodano

- **[EN]** Added dropdown lists for intuitive option selection and implemented a reliable configuration persistence mechanism within the Pad Settings panel.
- **[PL]** Dodano rozwijalne listy wyboru w ustawieniach pada oraz zaimplementowano mechanizm trwałego zapisu zmienionych konfiguracji.

### Fixed / Poprawiono

- **[EN]** Fixed command parsing for encoder hardware keys S1 and S2, assigning them as special keys with dynamically modified payload support.
- **[PL]** Naprawiono parsowanie komend dla klawiszy sprzętowych S1 i S2 enkoderów, przypisując je jako klawisze specjalne z obsługą modyfikowanej zawartości.
- **[EN]** Resolved operational issues with the programmable upper encoder (ENC 1) to ensure precise tracking and stability.
- **[PL]** Poprawiono działanie oraz precyzję programowalnego enkodera górnego (ENC 1).
- **[EN]** Corrected hardware command invocation routines and refined shortcut alias assignment logic.
- **[PL]** Poprawiono mechanizm wywoływania komend sprzętowych oraz logikę przypisywania aliasów.

### Optimized / Zoptymalizowano

- **[EN]** Conducted extensive architectural cleanup and refactoring to improve core codebase maintainability and execution velocity.
- **[PL]** Przeprowadzono gruntowne czyszczenie strukturalne oraz refaktoryzację kodu w celu zwiększenia czytelności i szybkości działania aplikacji.
- **[EN]** Enhanced system resource utilization and enforced stricter type safety across hardware communication layers.
- **[PL]** Zoptymalizowano zużycie zasobów systemowych oraz zaostrzono kontrolę typów w warstwach komunikacji niskopoziomowej.

---

## [2.5.7]  -  [2.5.9]

- Testing wersion -- 

---

## [2.5.6] - 2026-06-16

### Fixed / Poprawiono

- **[EN]** Fixed translation errors and corrected typos across various UI language versions.
- **[PL]** Naprawiono błędy w tłumaczeniach oraz poprawiono literówki w różnych wersjach językowych interfejsu użytkownika.
- **[EN]** Resolved minor bugs and overall software stability issues.
- **[PL]** Usunięto drobne błędy oraz poprawiono ogólną stabilność działania oprogramowania.

### Optimized / Zoptymalizowano

- **[EN]** Performance optimizations and general quality-of-life improvements.
- **[PL]** Zoptymalizowano wydajność oraz wprowadzono ogólne poprawki zwiększające komfort użytkowania (QoL).


---

## [2.5.5] - 2026-06-08

### Changed / Zmieniono

- **[EN]** Assigned ENC 0 function to the Mouse Wheel by default.
- **[PL]** Domyślnie przypisano funkcję ENC 0 do kółka myszy (Mouse Wheel).

### Fixed / Poprawiono

- **[EN]** Improved firmware update handling and stability.
- **[PL]** Poprawiono obsługę oraz stabilność procesu aktualizacji oprogramowania układowego (firmware).


### Optimized / Zoptymalizowano

- **[EN]** Enhanced plugin loading speed and reduced initialization time.
- **[PL]** Zoptymalizowano szybkość ładowania wtyczki oraz skrócono czas inicjalizacji.
- **[EN]** Minor memory management improvements and general code refactoring.
- **[PL]** Drobne usprawnienia w zarządzaniu pamięcią oraz ogólna refaktoryzacja kodu.
- **[EN]** Standardized and cleaned up the historical changelog structure for full EN/PL bilingual alignment.
- **[PL]** Ujednolicono i uporządkowano strukturę historycznych wpisów w changelogu w celu pełnego dostosowania do standardu dwujęzycznego EN/PL.


---

## [2.5.3] - 2026-06-01

### Optimized / Zoptymalizowano

- **[EN]** Fixed little bugs in NLS translation keys and refined overall localization accuracy.
- **[PL]** Poprawiono drobne błędy w kluczach tłumaczeń NLS oraz zwiększono dokładność lokalizacyjną interfejsu.
- **[EN]** Architectural cleanup, and significant performance optimizations.
- **[PL]** Czyszczenie strukturalne oraz znaczące optymalizacje wydajnościowe. 

---

## [2.5.2] - 2026-05-28

### Fixed & Optimized / Poprawiono i Zoptymalizowano

- **[EN]** Fixed Raw USB communication issues.
- **[PL]** Poprawiono komunikację Raw USB.
- **[EN]** Improved the firmware installer and updater for MacroPAD II.
- **[PL]** Poprawiono instalator i aktualizator firmware dla MacroPAD II.
- **[EN]** Optimized RAM usage during large data packet buffering.
- **[PL]** Zoptymalizowano zużycie pamięci RAM podczas buforowania dużych pakietów danych.
- **[EN]** Enhanced background thread stability for HID device detection.
- **[PL]** Poprawiono stabilność wątków tła odpowiedzialnych za detekcję urządzeń HID.

---

## [2.5.1] - 2026-05-20

### Added / Dodano

- **[EN]** Added a dedicated configuration file for advanced rotary encoder customization.
- **[PL]** Dodano dedykowany plik konfiguracyjny do zaawansowanej parametryzacji enkoderów obrotowych.

### Fixed & Optimized / Poprawiono i Zoptymalizowano

- **[EN]** Fixed minor bugs in NLS translation keys and refined overall localization accuracy.
- **[PL]** Poprawiono drobne błędy w kluczach tłumaczeń NLS oraz zwiększono dokładność lokalizacyjną interfejsu.
- **[EN]** Comprehensive code refactoring, architectural cleanup, and significant performance optimizations.
- **[PL]** Kompleksowa refaktoryzacja kodu, czyszczenie strukturalne oraz znaczące optymalizacje wydajnościowe.

---

## [2.5.0] - 2026-05-17

### Added / Dodano

- **[EN]** Added new configuration elements in `padSettings2` to dynamically enable/disable rotary encoders and map custom functions to the S1 and S2 hardware keys.
- **[PL]** Dodano nowe elementy konfiguracyjne w `padSettings2` umożliwiające włączanie/wyłączanie enkoderów oraz przypisywanie własnych funkcji dla klawiszy sprzętowych S1 i S2.

### Changed / Zmieniono

- **[EN]** Replaced hardcoded string literals and UI descriptions with centralized NLS (Native Language Support) translation keys.
- **[PL]** Zastąpiono zahardkodowane opisy interfejsu kluczami tłumaczeń systemu NLS (Native Language Support).

### Fixed & Optimized / Poprawiono i Zoptymalizowano

- **[EN]** Deep architectural refactoring, cleanup, and performance optimization of the `padDevice` communication layer.
- **[PL]** Gruntowny refaktoring, czyszczenie oraz optymalizacja wydajnościowa warstwy komunikacyjnej `padDevice`.

---

## [2.4.6] - 2026-05-17

### Optimized / Zoptymalizowano

- **[EN]** Improved the handling of encoder commands (`ENC0` and `ENC1`): command `X` now initializes/enables the encoders, `K1`/`K2` handle Clockwise (CW) and Counter-Clockwise (CCW) rotation codes for both units, and command `S` manages encoder push-button actions.
- **[PL]** Poprawiono obsługę komend enkoderów (`ENC0` i `ENC1`): komenda `X` odpowiada za włączenie enkoderów, `K1`/`K2` obsługują kody obrotu CW i CCW dla enkodera 0 i 1, natomiast komenda `S` obsługuje akcje zintegrowanych przycisków.
- **[EN]** Conducted extensive code refactoring and performance optimization to ensure faster execution and lower latency in hardware-to-software communication.
- **[PL]** Przeprowadzono gruntowny refaktoring oraz optymalizację wydajności kodu, co przekłada się na szybsze działanie i mniejsze opóźnienia w komunikacji na linii urządzenie-oprogramowanie.

---

## [2.4.5] - 2026-05-15

### Added / Dodano

- **[EN]** Added full support for configuring two independent rotary encoders (left and right knobs) with dual-direction detection (CW - Clockwise / CCW - Counter-Clockwise).
- **[PL]** Dodano pełne wsparcie dla konfiguracji dwóch niezależnych enkoderów obrotowych (lewe i prawe pokrętło) z wykrywaniem obu kierunków obrotu (CW - zgodnie z ruchem wskazówek zegara / CCW - przeciwnie do ruchu wskazówek zegara).
- **[EN]** Integrated a dedicated UI section for encoder mapping with NLS translation support, enabling tactical controls like scrolling, cursor movement, volume adjustment, and brightness switching.
- **[PL]** Zintegrowano dedykowaną sekcję UI do mapowania enkoderów z pełną obsługą tłumaczeń NLS, umożliwiając przypisywanie takich akcji jak przewijanie, ruch kursora, regulacja głośności czy zmiana jasności.

### Changed / Zmieniono

- **[EN]** Implemented `saveEncoderAction` and `applyEncoderConfig` message handlers to store custom actions in global state and transmit the configuration directly to the MacroPAD II hardware.
- **[PL]** Zaimplementowano obsługę komunikatów `saveEncoderAction` oraz `applyEncoderConfig` w celu zapisywania niestandardowych akcji w stanie globalnym i przesyłania konfiguracji bezpośrednio do urządzenia MacroPAD II.

---

## [2.4.3] - 2026-05-13

### Added / Dodano

- **[EN]** Added a dedicated "Firmware Update" panel within the SunGO MacroPAD II configuration settings, allowing users to check for OTA updates and enter bootloader mode (RPI-RP2) directly from the UI.
- **[PL]** Dodano dedykowany panel "Firmware Update" w ustawieniach konfiguracji SunGO MacroPAD II, umożliwiający sprawdzanie dostępności aktualizacji OTA oraz przejście w tryb bootloadera (RPI-RP2) bezpośrednio z poziomu interfejsu.
- **[EN]** Introduced a seamless "One-Click Update" system that automatically downloads the latest .uf2 file from GitHub and flashes it onto the RP2040 when a new version is available.
- **[PL]** Wprowadzono system aktualizacji "jednym kliknięciem", który automatycznie pobiera najnowszy plik .uf2 z GitHub i wgrywa go na RP2040, gdy dostępna jest nowa wersja.
- **[EN]** Added a visual progress bar in the PadSettings panel to monitor the update status, followed by an automatic restart of MacroPAD II with the new firmware active.
- **[PL]** W panelu PadSettings dodano pasek postępu monitorujący proces aktualizacji, po którego zakończeniu pad automatycznie uruchamia się ponownie z nowym oprogramowaniem.
- **[EN]** Enabled UI configuration via the Bootloader button to manually enter programming mode if a firmware downgrade is necessary.
- **[PL]** Umożliwiono konfigurację UI poprzez przycisk Bootloader do ręcznego wejścia w tryb programowania, jeśli zajdzie potrzeba powrotu do starszej wersji firmware.
- **[EN]** Added Emergency Mode recovery support by holding keys 9+10+12 while connecting the USB cable to force bootloader mode (RPI-RP2).
- **[PL]** Dodano obsługę trybu awaryjnego (Emergency Mode) poprzez przytrzymanie klawiszy 9+10+12 podczas podłączania kabla USB, aby wymusić tryb bootloadera (RPI-RP2).

### Changed / Zmieniono

- **[EN]** Seamlessly integrated the firmware update panel into the Version 2 settings window, streamlining the hardware update process.
- **[PL]** Panel aktualizacji firmware został bezpośrednio zintegrowany z oknem ustawień wersji 2, co znacznie upraszcza proces aktualizacji sprzętu.

---

## [2.4.2] - 2026-05-09

### Fixed / Poprawiono

- **[EN]** Replaced the unreliable HID command approach with a direct read of `bcdDevice` from the USB descriptor to fetch firmware version instantly upon connection without timeouts or queue blocking.
- **[PL]** Zastąpiono zawodny mechanizm komendy HID bezpośrednim odczytem pola `bcdDevice` z deskryptora USB, co pozwala na natychmiastowy odczyt wersji firmware po podłączeniu bez timeoutów i blokowania kolejki.
- **[EN]** Removed blocking `readTimeout` and async `once('data')` listener from the firmware version request, eliminating the pad freeze when opening the settings panel.
- **[PL]** Usunięto blokujący `readTimeout` i asynchroniczny listener `once('data')` z zapytania o wersję firmware, eliminując zawieszanie pada przy otwieraniu panelu ustawień.

### Changed / Zmieniono

- **[EN]** Updated requirements to ensure compatibility with Firmware v5.6.0 available on GitHub.
- **[PL]** Zaktualizowano wymagania w celu zapewnienia kompatybilności z Firmware v5.6.0 dostępnym w repozytorium GitHub.

---

## [2.4.0] - 2026-05-04

### Added / Dodano

- **[EN]** Added support for extra physical keys A, B, and C on the SunGo Macro PAD II, allowing users to assign frequently used SunGO Tools for instant hardware-triggered access.
- **[PL]** Dodano obsługę dodatkowych klawiszy fizycznych A, B i C w SunGo Macro PAD II, umożliwiając użytkownikom przypisywanie często używanych narzędzi SunGO Tools do przycisków w celu błyskawicznego dostępu sprzętowego.
- **[EN]** Introduced a new, dedicated configuration interface for visual management of Macro PAD II key assignments and behavior.
- **[PL]** Wprowadzono nowy, dedykowany interfejs konfiguracyjny do wizualnego zarządzania przypisaniami i zachowaniem klawiszy Macro PAD II.

### Changed / Zmieniono

- **[EN]** Enabled full support for the new A/B/C key reports, requiring Firmware v5.4 available on GitHub.
- **[PL]** Wdrożono pełną obsługę nowych raportów dla klawiszy A/B/C, wymagając Firmware v5.4 dostępnego w repozytorium GitHub.

---

## [2.3.9] - 2026-05-03

### Fixed / Poprawiono

- **[EN]** Fixed color picker synchronization for keys 10, 11, and 12, ensuring full RGB support across the entire 12-key layout.
- **[PL]** Naprawiono synchronizację selektorów kolorów dla klawiszy 10, 11 i 12, zapewniając pełne wsparcie RGB dla całego układu 12 klawiszy.
- **[EN]** Resolved device recognition issues on Linux by updating `udev` rules and USB descriptors for the new hardware ID (cafe:5050).
- **[PL]** Rozwiązano problemy z rozpoznawaniem urządzenia w systemie Linux poprzez aktualizację reguł `udev` oraz deskryptorów USB dla nowego ID sprzętowego (cafe:5050).

### Optimized / Zoptymalizowano

- **[EN]** Implemented a new, high-contrast "ERROR !!" screen on the LCD, featuring a full-screen red background and large-scale typography for immediate status feedback.
- **[PL]** Wdrożono nową, kontrastową planszę „ERROR !!” na LCD z pełnoekranowym czerwonym tłem i dużą typografią, zapewniającą natychmiastową informację o błędzie.
- **[EN]** Improved the state machine in `display.c` to ensure a smooth transition and automatic return to the Gopher idle screen after clearing status messages.
- **[PL]** Udoskonalono maszynę stanów w `display.c`, zapewniając płynne przejście i automatyczny powrót do ekranu bezczynności z Gopherem po wyczyszczeniu komunikatów statusu.

---

## [2.3.8] - 2026-05-03

### Added / Dodano

- **[EN]** Officially introduced the SunGO PAD v2 prototype, featuring an expanded 12-key layout, rotary encoders, and an LCD Display.
- **[PL]** Oficjalnie wprowadzono prototyp SunGO PAD v2, wyposażony w rozszerzony układ 12 klawiszy, enkodery obrotowe i wyświetlacz LCD.
- **[EN]** Deployment of dedicated testing firmware for the v2 revision to support early development and testing.
- **[PL]** Wdrożono dedykowane oprogramowanie testowe dla rewizji v2 w celu wsparcia wczesnego rozwoju i testów.
- **[EN]** Enhanced the UI with dedicated indicators for the new macro keys (10, 11, 12) in the expanded layout.
- **[PL]** Wzbogacono UI o dedykowane wskaźniki dla nowych klawiszy makr (10, 11, 12) w rozszerzonym układzie.

### Changed / Zmieniono

- **[EN]** Designed the configuration panel to dynamically switch between 9-key (v1) and 12-key (v2) layouts based on detected hardware.
- **[PL]** Panel konfiguracyjny dynamicznie przełącza się między układem 9-klawiszowym (v1) a 12-klawiszowym (v2) na podstawie wykrytego sprzętu.

---

## [2.3.7] - 2026-04-30

### Added / Dodano

- **[EN]** Implemented a robust version recognition system for SunGo MacroPAD series that automatically distinguishes between v1 (fw.4.0) and the new MacroPAD II by analyzing PIDs and Serial Numbers.
- **[PL]** Wprowadzono inteligentny system rozpoznawania wersji SunGo MacroPAD, który automatycznie rozróżnia model v1 (fw.4.0) od nowego MacroPAD II na podstawie analizy identyfikatorów PID oraz numerów seryjnych.

### Changed / Zmieniono

- **[EN]** Updated the localization engine to provide version-specific welcome messages upon device connection.
- **[PL]** Zaktualizowano silnik lokalizacji, aby wyświetlać komunikaty powitalne dopasowane do konkretnej wersji urządzenia po jego podłączeniu.

### Optimized / Zoptymalizowano

- **[EN]** Optimized the HID polling logic and improved conditional hardware checks to prevent false-positive detection, cleaning up the core communication class.
- **[PL]** Zoptymalizowano logikę odpytywania HID oraz poprawiono warunkowe sprawdzanie sprzętu, eliminując błędne wykrycia i oczyszczając główną klasę komunikacyjną.
- **[EN]** Improved the automated shortcut creation process for Windows and Linux, ensuring smoother integration with the system's PATH environment.
- **[PL]** Udoskonalono proces automatycznego tworzenia skrótów dla systemów Windows i Linux, zapewniając lepszą integrację ze zmiennymi środowiskowymi PATH.

---

## [2.3.6] - 2026-04-26

### Changed / Zmieniono

- **[EN]** Integrated a new SVG-based SunGo logo with a smooth hover animation where the sun rotates interactively.
- **[PL]** Zintegrowano nowe logo SunGo oparte na formacie SVG z płynną animacją po najechaniu kursorem, w której słońce obraca się interaktywnie.
- **[EN]** Added a centralized navigation hub within the logo view, providing one-click access to WikiDOC, the Lothar TeaM forum, and the official GitHub repository.
- **[PL]** Dodano centrum nawigacji w widoku logo, zapewniające dostęp jednym kliknięciem do WikiDOC, forum Lothar TeaM oraz oficjalnego repozytorium GitHub.

### Optimized / Zoptymalizowano

- **[EN]** Optimized the sidebar interface with a centered, minimalist link structure for better readability and a professional look.
- **[PL]** Zoptymalizowano interfejs paska bocznego poprzez wyśrodkowaną, minimalistyczną strukturę linków, zapewniając lepszą czytelność i profesjonalny wygląd.

---

## [2.3.5] - 2026-04-25

### Optimized / Zoptymalizowano

- **[EN]** Enabled Gopher to detect Code Review errors in real-time and present them directly in a speech bubble for immediate visibility.
- **[PL]** Gopher wykrywa teraz błędy z Code Review w czasie rzeczywistym i prezentuje je bezpośrednio w dymku, zapewniając ich natychmiastową widoczność.
- **[EN]** Configured the assistant to inform users via a speech bubble about the overall cleanliness and health of their code based on static analysis.
- **[PL]** Asystent informuje teraz w dymku o ogólnej czystości i kondycji kodu na podstawie analizy statycznej.

---

## [2.3.0] - 2026-04-25

### Changed / Zmieniono

- **[EN]** Updated the Code Review panel to provide actionable hints and common solutions for issues detected by static analysis tools.
- **[PL]** Panel Code Review wyświetla teraz praktyczne wskazówki i typowe rozwiązania dla problemów wykrytych przez narzędzia analizy statycznej.
- **[EN]** Integrated the Gopher assistant with `staticcheck` to dynamically react to detected errors and warnings with contextual support.
- **[PL]** Asystent Gopher został zintegrowany z `staticcheck`, dynamicznie reagując na błędy i ostrzeżenia oraz oferując kontekstowe wsparcie.
- **[EN]** Integrated analysis results with SunGo Pad hardware, representing statuses with intuitive color coding for physical feedback.
- **[PL]** Zintegrowano wyniki analizy z urządzeniem SunGo Pad, reprezentując statusy za pomocą intuicyjnych kolorów na urządzeniu.
- **[EN]** Removed `go vet` from the SunGo Tools panel to eliminate redundancy and improve overall performance.
- **[PL]** Usunięto `go vet` z panelu SunGo Tools, aby wyeliminować powtarzające się wyniki i poprawić wydajność.
- **[EN]** Updated the Code Review interface to support new status indicators and improved readability of tool suggestions.
- **[PL]** Odświeżono interfejs Code Review, wprowadzając nowe wskaźniki statusu oraz poprawiając czytelność sugestii narzędziowych.

---

## [2.1.0] - 2026-04-21

### Added / Dodano

- **[EN]** Added a comprehensive Code Review Panel accessible from the SunGo Tools panel, supporting parallel execution of `go vet`, `staticcheck`, and `golangci-lint`.
- **[PL]** Dodano kompleksowy panel statycznej analizy kodu dostępny z panelu SunGo Tools, obsługujący równoległe uruchamianie `go vet`, `staticcheck` oraz `golangci-lint`.
- **[EN]** Implemented visual indicators for real-time tool installation status (green dot for available, gray for missing).
- **[PL]** Wdrożono wizualne wskaźniki statusu instalacji narzędzi w czasie rzeczywistym (zielona kropka dla dostępnych, szara dla braku).
- **[EN]** Created an interactive results list with severity icons, allowing users to click an issue to jump directly to the target file and line.
- **[PL]** Utworzono interaktywną listę wyników z ikonami ważności, umożliwiającą kliknięcie problemu w celu bezpośredniego przejścia do pliku i linii.
- **[EN]** Added filtering by severity and search functionality by file or message content.
- **[PL]** Dodano filtrowanie problemów według ważności oraz wyszukiwanie po pliku lub treści wiadomości.
- **[EN]** Integrated Gopher reactions to analysis results, triggering confetti 🎉 when clear or a sad state 😢 when errors are found.
- **[PL]** Zintegrowano reakcje Gophera na wyniki analizy, uruchamiając confetti 🎉 przy braku błędów lub smutny stan 😢 po wykryciu problemów.
- **[EN]** Full NLS translation support for all labels, buttons, and messages.
- **[PL]** Pełna obsługa tłumaczeń NLS dla wszystkich etykiet, przycisków i komunikatów.

---

## [2.0.0] - 2026-04-21

### Added / Dodano

- **[EN]** Added remote Git template integration to create new projects instantly via high-speed cloning.
- **[PL]** Dodano integrację ze zdalnymi szablonami Git, pozwalającą na błyskawiczne tworzenie nowych projektów poprzez szybkie klonowanie.
- **[EN]** Native support for the curated `sungo_templates` repository, providing pre-configured and optimized Go environments.
- **[PL]** Natywne wsparcie dla wyselekcjonowanego repozytorium `sungo_templates`, dostarczającego zestaw wstępnie skonfigurowanych i zoptymalizowanych środowisk Go.
- **[EN]** Added support for custom template URLs using any public or private Git repository as a project base.
- **[PL]** Dodano obsługę niestandardowych adresów URL szablonów, umożliwiając użycie dowolnego publicznego lub prywatnego repozytorium Git jako bazy projektu.

### Optimized / Zoptymalizowano

- **[EN]** Streamlined the project creation workflow by automatically initializing templates immediately after downloading.
- **[PL]** Usprawniono proces tworzenia projektu poprzez automatyczną inicjalizację szablonów bezpośrednio po pobraniu.

---

## [1.9.1] - 2026-04-19

### Added / Dodano

- **[EN]** Added a Favorite Projects pinning system with a dedicated **★ FAVORITES** section appearing at the top of the sidebar.
- **[PL]** Dodano system przypinania ulubionych projektów z dedykowaną sekcją **★ ULUBIONE** pojawiającą się na samej górze paska bocznego.
- **[EN]** Added inline pin/unpin star icons visible on hover for swift project management without right-clicking.
- **[PL]** Dodano ikony przypinania/odpinania (gwiazdki) widoczne po najechaniu myszą, pozwalające na szybkie zarządzanie projektami bez prawego kliknięcia.
- **[EN]** Added context menu options for pinning and unpinning projects from favorites.
- **[PL]** Dodano opcje menu kontekstowego do przypinania i odpinania projektów z ulubionych.
- **[EN]** Integrated favorite projects into the Dashboard as golden star chips inside the Active Projects card.
- **[PL]** Zintegrowano ulubione projekty z Dashboardem w postaci złotych chipów z gwiazdką na karcie Active Projects.
- **[EN]** Added a rich, browser-style Go Doc Viewer documentation panel accessible from the SunGo Tools panel.
- **[PL]** Dodano bogaty panel dokumentacji Go Doc Viewer w stylu przeglądarki, dostępny z panelu SunGo Tools.
- **[EN]** Implemented an automated Import Browser that displays clickable package imports split into Standard Library and Third-party sections.
- **[PL]** Zaimplementowano automatyczną przeglądarkę importów wyświetlającą klikalne pakiety podzielone na bibliotekę standardową oraz zewnętrzne pakiety.
- **[EN]** Added syntax highlighting for documentation outputs and full package search capabilities.
- **[PL]** Dodano kolorowanie składni dla wyświetlanej dokumentacji oraz pełną funkcjonalność wyszukiwania pakietów.
- **[EN]** Integrated a shortcut button to jump directly to the active package details on `pkg.go.dev`.
- **[PL]** Zintegrowano przycisk skrótu pozwalający na bezpośrednie otwieranie szczegółów pakietu na stronie `pkg.go.dev`.
- **[EN]** Full NLS translation support for all newly introduced labels, components, and messages.
- **[PL]** Pełna obsługa tłumaczeń NLS dla wszystkich nowo wprowadzonych etykiet, komponentów i komunikatów.

### Changed / Zmieniono

- **[EN]** Configured pinned projects to appear exclusively in the favorites section, automatically hiding them from the general project list.
- **[PL]** Skonfigurowano przypięte projekty tak, aby pojawiały się wyłącznie w sekcji ulubionych, automatycznie ukrywając je na ogólnej liście projektów.
- **[EN]** Formatted favorite items to survive VS Code restarts by utilizing global extension state storage.
- **[PL]** Sformatowano ulubione pozycje tak, aby przetrwały restarty VS Code dzięki zapisowi w globalnym stanie rozszerzenia.

---

## [1.8.3] - 2026-04-18

### Added / Dodano

- **[EN]** Added a live animated Gopher Assistant Panel inside the sidebar that reacts in real time to project pipeline actions.
- **[PL]** Dodano animowany panel Asystenta Gopher wewnątrz paska bocznego, który reaguje w czasie rzeczywistym na akcje w potoku projektu.
- **[EN]** Implemented 8 distinct reactive states for Gopher including idle, building, running, testing, go vet, go fmt, error, and build completion.
- **[PL]** Zaimplementowano 8 różnych stanów reaktywnych dla Gophera, w tym bezczynność (idle), budowanie, uruchamianie, testowanie, go vet, go fmt, błąd oraz zakończenie budowania.
- **[EN]** Added localized Gopher Wisdom speech bubbles that rotate useful Go programming tips on click.
- **[PL]** Dodano zlokalizowane chmurki "Mądrości Gophera", które po kliknięciu rotują przydatne wskazówki dotyczące programowania w Go.
- **[EN]** Incorporated a surprise Easter egg animation triggered by triple-clicking the Gopher within 2 seconds.
- **[PL]** Wdrożono niespodziankę w postaci animacji wyzwalanej potrójnym kliknięciem Gophera w ciągu 2 sekund.
- **[EN]** Full NLS translation support for all labels, badges, and status messages within the assistant panel.
- **[PL]** Pełna obsługa tłumaczeń NLS dla wszystkich etykiet, odznak i komunikatów statusu w panelu asystenta.

---

## [1.6.2] - 2026-04-17

### Fixed / Poprawiono

- **[EN]** Fixed a bug in commit message parsing where spaces caused execution failures on Windows, resolved by switching to direct argument passing.
- **[PL]** Naprawiono błąd w parsowaniu opisów commita, w którym spacje powodowały błędy wykonania w systemie Windows, rozwiązując go przez przejście na bezpośrednie przekazywanie argumentów.
- **[EN]** Standardized Git command execution to guarantee cross-platform stability and identical behavior across Windows, Linux, and macOS.
- **[PL]** Zunifikowano sposób wywoływania komend Git, zapewniając identyczne działanie i stabilność wieloplatformową w systemach Windows, Linux i macOS.

### Changed / Zmieniono

- **[EN]** Renamed the Git repository module to "Publish Any Files to Any REPO" to better reflect its universal deployment purpose.
- **[PL]** Zmieniono nazwę modułu repozytoriów Git na „Publish Any Files to Any REPO”, aby lepiej oddać jego uniwersalne przeznaczenie.

---

## [1.6.1] - 2026-04-17

### Added / Dodano

- **[EN]** Added a dedicated Git Repository Module supporting dual repository management without replacing native VS Code Git features.
- **[PL]** Dodano dedykowany moduł repozytoriów Git obsługujący jednoczesne zarządzanie wieloma repozytoriami bez zastępowania natywnych funkcji Git w VS Code.
- **[EN]** Implemented selective deployment capabilities allowing users to push chosen files to external repositories via a picker.
- **[PL]** Zaimplementowano funkcję selektywnego wysyłania, umożliwiającą użytkownikom przesyłanie wybranych plików do zewnętrznych repozytoriów za pomocą pickera.
- **[EN]** Streamlined binary distribution workflows to keep source code in a private repository while pushing compiled assets to a public repository.
- **[PL]** Usprawniono proces dystrybucji plików binarnych, pozwalając na utrzymywanie kodu źródłowego w prywatnym repozytorium przy jednoczesnej publikacji gotowych zasobów w repozytorium publicznym.

---

## [1.5.5] - 2026-04-15

### Added / Dodano

- **[EN]** Added a custom "My Snippets" editor section at the end of the sidebar supporting user-defined patterns.
- **[PL]** Dodano sekcję edytora własnych wzorców „My Snippets” na końcu paska bocznego, obsługującą szablony zdefiniowane przez użytkownika.
- **[EN]** Introduced an integrated UI with an overlay form to add custom snippets with custom title, description, tags, and Go code.
- **[PL]** Wprowadzono zintegrowany interfejs z formularzem nakładki do dodawania własnych snippetów z tytułem, opisem, tagami oraz kodem Go.
- **[EN]** Implemented background-click dismissals and persistent global storage mechanics for custom snippets.
- **[PL]** Wdrożono zamykanie nakładki poprzez kliknięcie w tło oraz mechanizm trwałego zapisu własnych snippetów w `globalStorage`.

### Fixed / Poprawiono

- **[EN]** Refactored the Snippet Manager library to fix translations, standardize English titles, harmonize source code strings, and unify comments to a clean format.
- **[PL]** Przebudowano bibliotekę Snippet Managera w celu poprawy tłumaczeń, ujednolicenia angielskich tytułów, harmonizacji stringów w kodzie oraz unifikacji komentarzy do czytelnego formatu.

---

## [1.5.0] - 2026-04-14

### Added / Dodano

- **[EN]** Added a Snippet Manager offering categorized code patterns for core Go concepts with one-click editor insertion.
- **[PL]** Dodano Menedżer Snippetów oferujący uporządkowane wzorce kodu dla kluczowych koncepcji języka Go z funkcją wstawiania jednym kliknięciem.
- **[EN]** Added a Go Generate Runner interface for scanning and executing `//go:generate` directives with real-time output feedback.
- **[PL]** Dodano interfejs Go Generate Runner do skanowania i uruchamiania dyrektyw `//go:generate` z podglądem danych wyjściowych na żywo.

### Fixed / Poprawiono

- **[EN]** Resolved Webview focus issues within the Snippet Manager and corrected message translations across both features.
- **[PL]** Naprawiono błędy z fokusem w Webview wewnątrz Menedżera Snippetów oraz poprawiono tłumaczenia komunikatów w obu funkcjach.
- **[EN]** Addressed stability issues and optimized performance based on test version feedback.
- **[PL]** Naprawiono błędy stabilności i zoptymalizowano działanie narzędzi na podstawie informacji zwrotnych z wersji testowej.

---

## [1.4.0] - 2026-04-12

### Changed / Zmieniono

- **[EN]** Released an experimental snapshot test version containing initial implementations of the Snippet Manager and Go Generate Runner modules.
- **[PL]** Wydano eksperymentalną wersję testową zawierającą wstępne implementacje modułów Menedżera Snippetów oraz Go Generate Runner.

---

## [1.2.2] - 2026-04-03

### Fixed / Poprawiono

- **[EN]** Corrected several user interface translation keys and notification strings to ensure proper clarity in both English and Polish.
- **[PL]** Poprawiono błędy w tłumaczeniach komunikatów interfejsu oraz powiadomień, zapewniające większą spójność i jasność w języku polskim i angielskim.

---

## [1.1.1] - 2026-03-22

### Changed / Zmieniono

- **[EN]** Optimized file header generator functions and conducted comprehensive code refactoring for core classes.
- **[PL]** Zoptymalizowano funkcje generatora nagłówków oraz przeprowadzono kompleksowy refaktoring kodu głównych klas.
- **[EN]** Added dedicated short-form NLS translation keys for all items within the SunGo Tools View panel to respect active language configurations.
- **[PL]** Dodano dedykowane krótkie klucze tłumaczeń NLS dla wszystkich pozycji w panelu SunGo Tools View, aby poprawnie respektować aktywną konfigurację językową.

---

## [1.1.0] - 2026-03-22

### Added / Dodano

- **[EN]** Added the SunGo Tools View panel in the Explorer sidebar providing direct, quick access to all analytical utilities without switching views.
- **[PL]** Dodano nowy panel SunGo Tools View w pasku eksploratora, zapewniający bezpośredni, szybki dostęp do wszystkich narzędzi analitycznych bez przełączania widoków.

### Changed / Zmieniono

- **[EN]** Reorganized global settings into 4 dedicated, expandable configuration sections: Build, File Header, Code Metrics, and Security.
- **[PL]** Przegrupowano ustawienia globalne rozszerzenia na 4 dedykowane, rozwijane sekcje konfiguracyjne: Build, File Header, Code Metrics oraz Security.
- **[EN]** Updated the active project tree icon to use a green, theme-compliant folder indicator instead of the static Go logo.
- **[PL]** Zaktualizowano ikonę aktywnego projektu w drzewie, wprowadzając zielony wskaźnik folderu zgodny z motywami zamiast statycznego logo Go.
- **[EN]** Unified dashboard and header management icons to use standard VS Code Codicons matching the general editor design guidelines.
- **[PL]** Ujednolicono ikony Dashboardu oraz zarządzania nagłówkami, wprowadzając standardowe ikony Codicons zgodne z wytycznymi projektowymi edytora.

---

## [1.0.0] - 2026-03-22

### Added / Dodano

- **[EN]** Released the first stable milestone milestone of SunGo Project Manager, establishing complete coverage for the entire Go development lifecycle.
- **[PL]** Wydano pierwszą stabilną wersję (milestone) SunGo Project Manager, zapewniając pełne pokrycie całego cyklu życia projektów Go.
- **[EN]** Added a Project Notes system that automatically initializes and opens a structured `.vscode/sungo_notes.md` file upon activation.
- **[PL]** Dodano system notatek projektowych (Project Notes), który automatycznie inicjalizuje i otwiera ustrukturyzowany plik `.vscode/sungo_notes.md`.
- **[EN]** Added a Code Metrics & Refactoring Hints utility that performs recursive static analysis to compute LOC data and present contextual metrics.
- **[PL]** Dodano narzędzie Code Metrics & Refactoring Hints, które przeprowadza rekurencyjną analizę statyczną kodu, wyliczając linie LOC i prezentując metryki kontekstowe.

---

## [0.9.0] - 2026-03-21

### Added / Dodano

- **[EN]** Added a File Header Generator module supporting 5 distinct formatting layouts alongside customizable user-defined template tokens.
- **[PL]** Dodano moduł generatora nagłówków plików (File Header Generator) obsługujący 5 różnych układów formatowania wraz z niestanodwymi tokenami szablonu.
- **[EN]** Implemented a Live Preview panel updating automatically during style adjustments with direct editor insertion capabilities.
- **[PL]** Zaimplementowano panel podglądu na żywo (Live Preview) aktualizujący się automatycznie podczas zmian stylu wraz z funkcją bezpośredniego wstawiania nagłówka.
- **[EN]** Added an automated header injection option triggered instantly upon the creation of new Go files when configured.
- **[PL]** Dodano opcję automatycznego wstrzykiwania nagłówków uruchamianą natychmiast przy tworzeniu nowych plików Go, jeśli funkcja jest włączona.

---

## [0.0.5] - 2026-01-27

### Added / Dodano

- **[EN]** Added a Go compiler presence validator executing upon extension startup to protect new installations from environment configuration errors.
- **[PL]** Dodano weryfikator obecności kompilatora Go uruchamiany podczas startu rozszerzenia, chroniący nowe instalacje przed błędami konfiguracji środowiska.
- **[EN]** Implemented secure system command execution patterns natively supporting whitespaces within workspace project paths.
- **[PL]** Zaimplementowano bezpieczne wzorce wykonywania komend systemowych, natywnie obsługujące znaki spacji w ścieżkach projektów obszaru roboczego.
- **[EN]** Added a status bar shortcut allowing users to trigger standard code formatting routines via the `go fmt` utility.
- **[PL]** Dodano skrót na pasku statusu umożliwiający użytkownikom wywoływanie standardowych procedur formatowania kodu przy użyciu narzędzia `go fmt`.

---

## [0.0.4] - 2026-01-27

### Added / Dodano

- **[EN]** Official initial public launch of the SunGo Project Manager extension on the Visual Studio Code Marketplace.
- **[PL]** Oficjalna pierwsza publiczna premiera rozszerzenia SunGo Project Manager na platformie Visual Studio Code Marketplace.
- **[EN]** Implemented the core localization localization engine with comprehensive translation maps for both English and Polish language packs.
- **[PL]** Zaimplementowano główny silnik lokalizacyjny z pełnymi mapami tłumaczeń dla angielskiego i polskiego pakietu językowego.
- **[EN]** Added baseline workspace structure generators supporting automated module initialization and clean removal profiles.
- **[PL]** Dodano podstawowe generatory struktur obszaru roboczego obsługujące automatyczną inicjalizację modułów oraz profile czystego usuwania.
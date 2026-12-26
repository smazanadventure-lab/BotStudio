# BotStudio

Gotowa aplikacja **BotStudio** na Androida – do sterowania i programowania robotów Parrot Jumping Race (Max, Tuk-Tuk, Jett).

## [⬇ Pobierz BotStudio 3.38](https://github.com/smazanadventure-lab/BotStudio/raw/main/BotStudio.apk)

Krótki adres, zawsze najnowsza wersja: **https://is.gd/botstudio**

1. Otwórz tę stronę **na telefonie albo tablecie** i stuknij link powyżej.
2. Otwórz pobrany plik. Android zapyta o zgodę na instalowanie z przeglądarki – potwierdź.
3. Starszej wersji nie odinstalowuj: nowa zainstaluje się na niej, a ustawienia i programy zostaną.

Od wersji 3.22 aplikacja sama sprawdza raz dziennie, czy jest tu nowsza (⚙ → Aktualizacje). Działa od Androida 4.2; programowanie bloczkami od Androida 5.

## Co nowego w 3.38

- Sieć domowa zawsze pierwsza: po włączeniu, obudzeniu przyciskiem, odłączeniu kabla i resecie Wi‑Fi po kopnięciu dron sprawdza, czy widzi zapisaną sieć domową, i do niej wraca.
- We własnej sieci dron sprawdza co 40 sekund, czy pojawiła się domowa. Gdy ktoś jest z nim połączony, nie przeszkadza.
- Krótsze przerwy: łączenie z siecią domową zaczyna się wcześniej i nie szuka sieci, które już zna. Gdy się nie uda, dron odtwarza własną sieć bez restartu.
- Każdy dron ma swoje ustawienie „🔁 Po włączeniu: sieć domowa”. Dotąd aplikacja pamiętała jedno dla wszystkich.
- Strażnik Wi‑Fi nie budzi uśpionego drona (w 3.37 mógł go uruchomić ponownie).
- 📜 Dziennik przełączania zaczyna się od resetów Wi‑Fi i naciśnięć przycisku zapisanych przez drona i mierzy czas każdego kroku.

---
Projekt hobbystyczny, niezwiązany z firmą Parrot SA. Parrot i Jumping Race są jej znakami towarowymi.
Aplikacja zawiera: [scratch-blocks](https://github.com/scratchfoundation/scratch-blocks) i Blockly (Apache License 2.0),
[ZXing](https://github.com/zxing/zxing) (Apache License 2.0), [wpa_supplicant](https://w1.fi/wpa_supplicant/) (licencja BSD,
tekst w pliku aplikacji: `assets/robot/`), ikony z zestawów Lucide (ISC), Feather, Tabler i UIX Icons (MIT, `assets/LICENCJE_IKON.txt`).

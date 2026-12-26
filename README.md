# BotStudio

Gotowa aplikacja **BotStudio** na Androida – do sterowania i programowania robotów Parrot Jumping Race (Max, Tuk-Tuk, Jett).

## [⬇ Pobierz BotStudio 3.37](https://github.com/smazanadventure-lab/BotStudio/raw/main/BotStudio.apk)

Krótki adres, zawsze najnowsza wersja: **https://is.gd/botstudio**

1. Otwórz tę stronę **na telefonie albo tablecie** i stuknij link powyżej.
2. Otwórz pobrany plik. Android zapyta o zgodę na instalowanie z przeglądarki – potwierdź.
3. Starszej wersji nie odinstalowuj: nowa zainstaluje się na niej, a ustawienia i programy zostaną.

Od wersji 3.22 aplikacja sama sprawdza raz dziennie, czy jest tu nowsza (⚙ → Aktualizacje). Działa od Androida 4.2; programowanie bloczkami od Androida 5.

## Co nowego w 3.37

- 🛟 Strażnik Wi‑Fi w dronie (⚙ → „🛟 Strażnik Wi‑Fi w dronie…”): gdy dron w sieci domowej przez kilkanaście sekund nie ma łączności, sam łączy się ponownie. Gdy dwie próby się nie udadzą, uruchamia się od nowa.
- Strażnika włączasz osobno w każdym dronie i tak samo wyłączasz. Plików Parrota nie zmienia.
- 📜 Dziennik przełączania pokazuje na początku, co strażnik widział w chwili zerwania.
- 📦 Kopia skryptów drona (⚙ → Zaawansowane): zbiera skrypty i główny program drona do jednego pliku w Pobranych. Tylko czyta. Pomija zdjęcia, nagrania, zapisane sieci i hasła.
- Podpowiedź po zniknięciu drona po skoku jest poprawiona: radzi krótko nacisnąć przycisk, a nie wyjmować baterię.
- Aplikacja czeka dłużej na powrót drona do sieci domowej (4 minuty zamiast 2,5), żeby nie przeszkadzać mu w powrocie.

---
Projekt hobbystyczny, niezwiązany z firmą Parrot SA. Parrot i Jumping Race są jej znakami towarowymi.
Aplikacja zawiera: [scratch-blocks](https://github.com/scratchfoundation/scratch-blocks) i Blockly (Apache License 2.0),
[ZXing](https://github.com/zxing/zxing) (Apache License 2.0), [wpa_supplicant](https://w1.fi/wpa_supplicant/) (licencja BSD,
tekst w pliku aplikacji: `assets/robot/`), ikony z zestawów Lucide (ISC), Feather, Tabler i UIX Icons (MIT, `assets/LICENCJE_IKON.txt`).

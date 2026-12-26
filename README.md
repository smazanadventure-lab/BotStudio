# BotStudio

Gotowa aplikacja **BotStudio** na Androida – do sterowania i programowania robotów Parrot Jumping Race (Max, Tuk-Tuk, Jett).

## [⬇ Pobierz BotStudio 3.40](https://github.com/smazanadventure-lab/BotStudio/raw/main/BotStudio.apk)

Krótki adres, zawsze najnowsza wersja: **https://is.gd/botstudio**

1. Otwórz tę stronę **na telefonie albo tablecie** i stuknij link powyżej.
2. Otwórz pobrany plik. Android zapyta o zgodę na instalowanie z przeglądarki – potwierdź.
3. Starszej wersji nie odinstalowuj: nowa zainstaluje się na niej, a ustawienia i programy zostaną.

Od wersji 3.22 aplikacja sama sprawdza raz dziennie, czy jest tu nowsza (⚙ → Aktualizacje). Działa od Androida 4.2; programowanie bloczkami od Androida 5.

## Co nowego w 3.40

- Pewniejszy start w sieci domowej. Gdy program drona przerwie łączenie, dron od razu zaczyna je od nowa. Po nieudanej próbie następna jest po 10 sekundach, potem po minucie, dalsze co 6 minut. Nie przeszkadza, gdy telefon jest połączony z siecią drona.
- Dron nie zostaje bez sieci. Gdy zgubi sieć domową zaraz po starcie i nie może do niej wrócić, stawia własną.
- 📜 Dziennik przełączania pokazuje powód ostatniej nieudanej próby, także gdy następna się udała. Zapisuje też Twoje wybory, na przykład zmianę drona.
- 🎞 Płynniejszy obraz mówi, czy ustawienie już działa, i przypomina o świetle.
- Wybór innego drona zamyka starą prośbę do Androida o sieć poprzedniego.

---
Projekt hobbystyczny, niezwiązany z firmą Parrot SA. Parrot i Jumping Race są jej znakami towarowymi.
Aplikacja zawiera: [scratch-blocks](https://github.com/scratchfoundation/scratch-blocks) i Blockly (Apache License 2.0),
[ZXing](https://github.com/zxing/zxing) (Apache License 2.0), [wpa_supplicant](https://w1.fi/wpa_supplicant/) (licencja BSD,
tekst w pliku aplikacji: `assets/robot/`), ikony z zestawów Lucide (ISC), Feather, Tabler i UIX Icons (MIT, `assets/LICENCJE_IKON.txt`).

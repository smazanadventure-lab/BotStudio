# BotStudio

Gotowa aplikacja **BotStudio** na Androida – do sterowania i programowania robotów Parrot Jumping Race (Max, Tuk-Tuk, Jett).

## [⬇ Pobierz BotStudio 3.34](https://github.com/smazanadventure-lab/BotStudio/raw/main/BotStudio.apk)

Krótki adres, zawsze najnowsza wersja: **https://is.gd/botstudio**

1. Otwórz tę stronę **na telefonie albo tablecie** i stuknij link powyżej.
2. Otwórz pobrany plik. Android zapyta o zgodę na instalowanie z przeglądarki – potwierdź.
3. Starszej wersji nie odinstalowuj: nowa zainstaluje się na niej, a ustawienia i programy zostaną.

Od wersji 3.22 aplikacja sama sprawdza raz dziennie, czy jest tu nowsza (⚙ → Aktualizacje). Działa od Androida 4.2; programowanie bloczkami od Androida 5.

## Co nowego w 3.34

- Postawa bez menu: stuknięcie przełącza normalna ↔ kopacz, a przytrzymanie (ok. pół sekundy) włącza balansowanie.
- Koniec balansowania: stuknij przycisk jeszcze raz, dron wróci do normalnej postawy.
- Napis na przycisku pokazuje, co jest teraz: „Postawa” (normalna), „Kopacz” albo „Balans”. W czasie zmiany i balansowania przycisk jest zakolorowany.
- Przełączanie na sieć domową: aplikacja czeka teraz na potwierdzenie z drona. Wcześniej polecenie mogło się zgubić, a aplikacja i tak pisała „przełącza się”.
- Wybór sieci z listy zapisanej w dronie: gdy nie wpiszesz hasła, aplikacja pyta, z którą zapisaną siecią dron ma się połączyć. Może też sam wybrać najsilniejszą.
- Kilka dronów: okna i przycisk „Połącz z robotem” podają nazwę drona. Po przełączeniu aplikacja szuka tego, którego przełączasz, także gdy telefon jest przypisany do innego.
- Powód, gdy się nie uda: po powrocie drona do własnej sieci aplikacja napisze dlaczego, np. złe hasło albo nie widzi sieci. Poda też sieci, które dron widział.

---
Projekt hobbystyczny, niezwiązany z firmą Parrot SA. Parrot i Jumping Race są jej znakami towarowymi.
Aplikacja zawiera: [scratch-blocks](https://github.com/scratchfoundation/scratch-blocks) i Blockly (Apache License 2.0),
[ZXing](https://github.com/zxing/zxing) (Apache License 2.0), [wpa_supplicant](https://w1.fi/wpa_supplicant/) (licencja BSD,
tekst w pliku aplikacji: `assets/robot/`), ikony z zestawów Lucide (ISC), Feather, Tabler i UIX Icons (MIT, `assets/LICENCJE_IKON.txt`).

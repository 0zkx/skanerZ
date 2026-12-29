# Skaner Z

Skaner cheatów dla serwerów Minecraft Java. Administrator uruchamia go na komputerze gracza podczas sprawdzania, za zgodą gracza, i dostaje listę rzeczy, którym warto się przyjrzeć.

[English](README.md) | **Polski**

- Jeden plik `.exe`, bez instalacji
- Program po polsku i po angielsku
- Każdy wynik można rozwinąć i zobaczyć, co znaleziono i gdzie

> **Wynik to nie wyrok.** Czerwony oznacza znaleziony znany ślad, żółty oznacza „sprawdź ręcznie”. Czysty skan też nie dowodzi, że gracz jest czysty. Zanim podejmiesz decyzję, porozmawiaj z graczem.

## Co sprawdza

| Obszar | Na co patrzy skaner |
| --- | --- |
| Gra | Argumenty uruchomienia, agenci Javy, wątki, biblioteki i klasy w działającej grze, połączenia sieciowe |
| Pamięć | Sygnatury znanych klientów cheatowych |
| Wstrzykiwanie | Biblioteki bez podpisu i kod, który nie należy do żadnej wczytanej biblioteki |
| Mody | Każdy plik `.jar` jest porównywany z Modrinth, więc widać cheata, który udaje zwykłego moda |
| Usunięte pliki | Kosz, dziennik NTFS i skasowane mody, których zawartość nadal leży na dysku |
| Historia | Uruchamiane programy (BAM, UserAssist, Prefetch), historia PowerShella, logi gry |
| Windows | Usługi, które zapisują ślady, Defender, plik `hosts` |
| Kernel | Ustawienia ochrony i sterowniki znane z loaderów cheatów |
| USB | Podłączone i niedawno odłączone urządzenia, płytki udające mysz lub klawiaturę |
| Makra | AutoHotkey, autoclickery, programy do myszy i klawiatur |
| Nagrywanie | OBS, Medal, NVIDIA i inne programy oraz to, czy coś jest teraz nagrywane |

Na końcu dostajesz oś czasu z ostatnimi zdarzeniami i raport, który można skopiować albo zapisać. Są też trzy osobne okna: **Odzyskaj** (znajduje pliki skasowane na stałe), **Journal** (co na dysku utworzono, zmieniono i skasowano) oraz **Procesy**.

## Jak używać

1. Pobierz `SkanerZ.exe` z zakładki [Releases](../../releases).
2. Włącz Minecrafta i wejdź na serwer.
3. Uruchom skaner **jako administrator**. Bez tego część rzeczy zostanie pominięta, a program napisze to w wynikach.
4. Kliknij **Skanuj** i rozwiń karty, żeby zobaczyć szczegóły.

Wymagania: 64-bitowy Windows 10 lub 11.

Antywirus może ostrzec przed programem, bo czyta on pamięć innego procesu, żeby sprawdzić działającą grę. Nic nie jest nigdzie wysyłane poza zapytaniami do Modrinth opisanymi niżej.

## Prywatność

- Skaner łączy się tylko z [Modrinth](https://modrinth.com). Wysyła tam odciski SHA1 plików i identyfikatory modów, nigdy same pliki.
- Raport zapisuje się dopiero po kliknięciu **Zapisz do pliku**. Są w nim nick z gry i nazwa użytkownika Windows, więc nie wrzucaj go publicznie.
- Skan nie usuwa ani nie zmienia plików gracza. Pliki powstają tylko wtedy, gdy klikniesz Przywróć, Odzyskaj albo Zapisz.

## Licencja

Skaner Z jest **darmowy, ale z zamkniętym kodem**. Możesz go pobrać i uruchamiać za darmo; nie możesz go odsprzedawać, wrzucać ponownie, zmieniać ani próbować odtworzyć jego kodu źródłowego. Pełne warunki są w pliku [LICENSE](LICENSE) (po polsku i angielsku).

Dołączone części na własnych licencjach: czcionki (SIL Open Font License 1.1), Eclipse Temurin JDK (GPLv2 z wyjątkiem Classpath) oraz grafiki stylów Voidly, Anime i Wyścig, które należą do swoich właścicieli (logo Voidly użyte za zgodą).

Program nie jest powiązany z Mojang, Microsoft ani Modrinth.

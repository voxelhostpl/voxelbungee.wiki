Zanim zaczniemy konfigurację - upewnij się że:
<br>

## ⚒ Masz serwery backendowe
Oczywiście można BungeeCorda podłączyć pod jeden serwer, ale to trochę bez sensu, nie?

Ale nawet jeśli na razie masz tylko jeden serwer - upewnij się, że masz do niego pełen dostęp. Musisz mieć możliwość edycji plików, restartowania serwera - no generalnie po prostu pełen dostęp do zarządzania serwerem.

No i chyba najważniejsze - upewnij się, że masz przynajmniej jeden serwer hostowany w voxelhost. Jeśli nie masz żadnego - VoxelBungee jest dla ciebie kompletnie niepotrzebne.
<br><br>

## 📲 Masz BungeeCorda
Voxelhost nie oferuje w sprzedaży BungeeCorda - musisz go zakupić gdzieś indziej. Klienci voxelhost używali już wielu różnych dostawców - nie polecamy żadnego konkretnego, ale może któryś akurat będzie dobry dla ciebie:
* [game-host](https://game-host.pl/)
* [maxcraft](https://maxcraft.pl/)
* [titanaxe](https://titanaxe.com/)
<br>

Jeśli chcesz większej elastyczności - mały serwer VPS też byłby dobry pod BungeeCorda. Pamiętaj jednak, że obsługa takiego serwera wymaga podstawowej wiedzy z zakresu obsługi systemów operacyjnych z rodziny Linux. Mamy kilku dostawców, których możemy polecić pod tego typu potrzeby:
* [ovh](https://www.ovh.com/)
* [hetzner](https://hetzner.com/)
* [contabo](https://contabo.com/)
<br>

Niezależnie od tego gdzie masz swojego BungeeCorda - konfiguracja przebiega tak samo.
<br><br>

## ⚡️ Używasz przynajmniej Javy 11
Niestety ponieważ musimy podmienić sposób porównywania serwerów w samym Bungee - potrzebujemy skorzystać z biblioteki, która pozwala nam na podmianę kodu już zbudowanych jarów. Ta biblioteka do wygodnego działania na serwerze minecraftowym - niestety wymaga Javy wyższej niż 8, a więc najlepiej 11 lub 17.

Na szczęście najnowsze buildy Bungee wspierają wersje od 1.8 po najnowsze i jednocześnie działają bezproblemowo z najnowszą Javą. Upewnij się więc, że twój hosting pozwala na zmianę wersji Javy lub dostarcza ją w wersji 11 lub 17.
<br><br>

## 🎉 Wszystko mam
No dobra, to możemy przejść do [konfiguracji proxy](https://github.com/voxelhostpl/voxelbungee/wiki/Konfiguracja-proxy).
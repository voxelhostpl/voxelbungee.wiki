>UWAGA: jeśli w plikach serwera nie masz nic (bo np. właśnie zrobiłeś formatowanie) - uruchom serwer przynajmniej raz, będziemy potrzebować kilku rzeczy

Większość roboty mamy już za sobą, musimy jednak przestawić jeszcze nasz serwer w tryb BungeeCord i skonfigurować nasze zabezpieczenia. Zanim będziesz konfigurować swój serwer - najlepiej go wyłącz, odpalimy go jak już wszystko będzie ustawione.
<br><br>

## ⚙️ Ustawienie serwera w trybie BungeeCord 
Najpierw wejdziemy w plik `spigot.yml`. Zwykle blisko samej góry pliku, na początku sekcji `settings` znajduje się sekcja `bungeecord` - musimy tu ustawić wartość `true`, inaczej nie wejdziemy na serwer z naszego proxy:

![obraz](https://user-images.githubusercontent.com/10383567/183308019-f702d00f-6197-4f73-8b46-d5968017c1b6.png)
<br><br>

Dodatkowo musimy jeszcze zmienić plik `server.properties` - BungeeCord wymaga od nas wyłączenia `online-mode`. Jeśli chcemy, aby na nasz serwer mogli wchodzić tylko gracze premium - ustawiamy całe proxy na taki tryb, ale serwery backendowe muszą być non-premium. A więc znajdujemy w `server.properties` linijkę `online-mode` (może mieć ona zupełnie inny numer niż u mnie - linijki w tym pliku nie zawsze mają taką samą kolejność u każdego) i zmieniamy jej wartość na `false`:

![obraz](https://user-images.githubusercontent.com/10383567/183308137-d6eaa82d-45d3-4514-b918-4baac228573a.png)
<br><br>

## 🔒 Konfiguracja BungeeGuard
Najpierw musimy mieć co konfigurować - pobierz najnowszą wersję [BungeeGuard](https://www.spigotmc.org/resources/bungeeguard.79601/) i wrzuć do folderu `plugins`. Poza tym - musimy się jeszcze upewnić że może on prawidłowo działać. Jak to zrobić?
* Jeśli używasz silnika Paper na wersji MC minimum 1.9.4 - nie musisz nic robić, wszystko zadziała samo
* Jeśli używasz innego silnika lub starszej wersji MC (np. 1.8.8) - musisz jeszcze pobrać plugin [ProtocolLib](https://www.spigotmc.org/resources/protocollib.1997/) i wrzucić do folderu `plugins`

Gdy już mamy zainstalowane wszystko co trzeba - możemy włączyć serwer. Gdy już wszystko się uruchomi - w folderze `plugins` powinien znajdować się folder `BungeeGuard`, a w nim plik `config.yml`. W pliku tym musimy znaleźć sekcję o nazwie `allowed-tokens` - umieścimy w niej nasz token, który wcześniej skopiowaliśmy z pliku `token.yml`. Po wpisaniu tokenu sekcja powinna wyglądać mniej więcej tak:

![obraz](https://user-images.githubusercontent.com/10383567/183308891-c5d9897a-8f3d-4b39-81e2-ddb7de186212.png)

Na koniec wystarczy z konsoli wpisać komendę `bungeeguard reload`, aby zaczytać zmiany z configu BungeeGuard.
<br><br>

## 🎉 Można grać
I to wszystko! Twój serwer jest już gotowy do gry i odpowiednio zabezpieczony.

Jeśli nie możesz wejść na serwer lub nie możesz przenieść się na jakiś serwer za pomocą komendy `/server` - upewnij się, czy masz ustawione wszystkie potrzebne opcje i pluginy.

Jeśli wydaje ci się, że wszystko jest ok i nie masz już żadnych pomysłów - napisz do nas na [Discordzie](https://discord.gg/GXqxqy6swA), na pewno pomożemy!

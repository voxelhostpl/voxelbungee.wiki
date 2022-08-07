>UWAGA: uruchom BungeeCorda przynajmniej raz, aby wszystkie potrzebne pliki zostały wygenerowane

Najpierw ustawimy sobie nasze proxy. Nie będziemy się teraz zajmować ogólną konfiguracją BungeeCorda - ustawimy jedynie potrzebne rzeczy, a resztę można ustawić polegając na [poradnikach, których w internecie pełno](https://www.spigotmc.org/wiki/bungeecord-configuration-guide/).
<br><br>

## ⚙️ Podstawowe ustawienia proxy
W folderze naszego Bungee wejdziemy do pliku `config.yml`. Najpierw w sekcji `servers` ustaw jakie serwery mają być podłączone pod twoje proxy. Gdy będę się później odnosił do nich - będę mówił o `nazwie` i `adresie` ustawionego serwera:

![obraz](https://user-images.githubusercontent.com/10383567/183309428-8192d86b-9132-4e64-9669-8aeba19ab5d2.png)
<br><br>

W naszym `config.yml` musimy jeszcze spojrzeć na dwa inne ustawienia. Pierwszym z nich jest `ip_forward` - chcemy, aby było ono ustawione na `true`, dzięki temu będziemy na swoim serwerze widzieć prawdziwe IP graczy:

![obraz](https://user-images.githubusercontent.com/10383567/183309528-1c528110-9944-413a-8887-4c48044db831.png)
<br><br>

Dodatkowo możemy też spojrzeć na ustawienie `online_mode` - jeśli chcemy, aby nasza sieć była non-premium to w tym miejscu musimy ustawić `false`, a aby była tylko dla graczy premium - ustawimy `true`:

![obraz](https://user-images.githubusercontent.com/10383567/183309581-a4fb044b-a819-4e09-9e4d-a28e8e80a78f.png)
<br><br>

## 📲 Konfiguracja VoxelBungee

Żeby dało się wejść na nasze serwery z voxelhost - musimy dodać sobie plugin VoxelBungee. Zacznijmy od pobrania najnowszej wersji pluginu [stąd](https://github.com/voxelhostpl/voxelbungee/releases/latest) - musisz pobrać plik `.jar` znajdujący się w sekcji `Assets`. Następnie wrzucamy pobrany plik do folderu `plugins` i włączamy nasze proxy. Po pierwszym uruchomieniu nic jeszcze nie będzie działać - musimy plugin dopiero skonfigurować. A więc wyłączamy proxy i zaglądamy do folderu `VoxelBungee`, który znajduje się w folderze `plugins`. Następnie otwieramy plik `config.yml`.

Pierwszą rzeczą jaką ustawiamy jest sekcja `defaultHost`. Najlepiej wpisać tu adres, z jakiego korzystać będą gracze łącząc się do naszego proxy. A więc jeśli np. gracze wchodzą na naszą sieć przez adres `bungee.voxl.pl` - taką wartość podajemy w tej sekcji.

No i chyba najważniejsza część całego pluginu - sekcja `hosts`. Z uwagi na działanie BungeeCorda musimy tak naprawdę przepisać informacje z configu Bungee. Pamiętasz sekcję `servers`, w której ustawiane były nazwy i adresy serwerów? Właśnie to musimy podać w sekcji `hosts`. A więc dla ustawień, które przykładowo pokazałem wyżej - ustawiam takie wartości:

![obraz](https://user-images.githubusercontent.com/10383567/183309966-33f74d0a-f384-4a8b-86c4-b0049a91321f.png)
<br><br>

I tyle, nic więcej nie trzeba ustawiać. Jeśli masz jakieś serwery w sieci, które nie są hostowane przez voxelhost - nie musisz wpisywać ich w sekcji `hosts`, plugin automatycznie wyśle do nich dane z sekcji `defaultHost` (czyli takie, jakie wysłałby sam BungeeCord). Jednak nie włączaj jeszcze serwera - musimy jeszcze go zabezpieczyć.
<br><br>

## 🔒 Konfiguracja BungeeGuard
Jak już wiesz z wcześniejszych opisów - BungeeCord w zasadzie nie ma zabezpieczeń. Ale nie chcemy, żeby ktokolwiek mógł sobie wchodzić na nasz serwer skąd tylko chce. Tak więc użyjemy pluginu [BungeeGuard](https://www.spigotmc.org/resources/bungeeguard.79601/) - pobierz sobie jego najnowszą wersję i wrzuć do folderu `plugins`.

Teraz już możemy nasze proxy włączyć. Po uruchomieniu w folderze `BungeeGuard`, który jest w folderze `plugins` - utworzy nam się plik `token.yml`. Będzie tam podany ciąg znaków, który przyda nam się w konfiguracji serwerów backendowych - skopiuj go sobie, albo po prostu miej gdzieś pod ręką plik `token.yml`:

![obraz](https://user-images.githubusercontent.com/10383567/183310176-85913959-8d8c-40c3-94dd-5c18c9cbeaaa.png)
<br><br>

## 🎉 Proxy gotowe
I tyle, proxy masz ogarnięte. Możesz spokojnie przejść do [konfiguracji serwerów backendowych](https://github.com/voxelhostpl/voxelbungee/wiki/Konfiguracja-serwera-backendowego).

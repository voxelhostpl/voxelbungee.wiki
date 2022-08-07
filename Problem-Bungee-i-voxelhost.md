No to jeśli wszystko tak działa - dlaczego BungeeCord nie chce tak po prostu działać z voxelhost?
<br><br>

## 💬 Co Bungee wysyła w handshake?
Okazuje się, że 'winny' jest tu sposób, w jaki Bungee wysyła handshake do serwerów backendowych. Oczywiście jest to jak najbardziej logiczne rozwiązanie, które jednak psuje działanie z voxelhost.

Gdy gracz łączy się normalnie do pojedynczego serwera - wysyła w handshake użyty do połączenia adres. W przypadku Bungee jest dokładnie tak samo, tylko na skalę wielu serwerów - gdy gracz łączy się do proxy, Bungee zapisuje sobie wysłany pakiet handshake. Następnie gdy przekazuje połączenie do innych serwerów backendowych - wysyła ten zapamiętany handshake. A więc jeśli mamy proxy pod adresem `bungee.voxl.pl` - to właśnie ten adres zostanie wysłany do wszystkich serwerów backendowych, gdy Bungee będzie łączyć do nich graczy
<br><br>

## ⁉️ A co na to voxelhost?
A no voxelhost nie zna takiego adresu - oczekuje, że w handshake podany będzie znany adres, który można będzie skojarzyć z hostowanym serwerem i przekierować gracza na odpowiedni port.

Czyli musimy w jakiś sposób poinformować serwery voxelhost gdzie dokładnie gracz chce się połączyć.
<br><br>

## 🪄 VoxelBungee
Rozwiązaniem jest więc VoxelBungee - prosty plugin, który podmienia w adres w pakiecie handshake, który proxy wysyła do serwera. Dzięki temu serwery voxelhost mogą wiedzieć gdzie przekierować gracza!

Dodatkowo plugin ten robi jeszcze jedną zmianę - normalnie BungeeCord porównuje sobie serwery patrząc na ich IP i port. Ale jako że dla niego serwery voxelhost są na tym samym IP i porcie (25565) - nie pozwala się tak po prostu przełączyć między serwerami.

VoxelBungee podmienia sposób porównywania serwerów - zamiast patrzeć na IP, BungeeCord zaczyna porównywać nazwy podane w configu. Nic się nie psuje, Bungee nadal jest w stanie sprawdzać gdzie gracz jest podłączony, ale serwery voxelhost zaczynają działać z nim poprawnie.
<br><br>

## 🎉 Wszystko już wiem
No, to teraz możesz jeszcze spojrzeć, czy [masz wszystko co potrzebne do ustawienia BungeeCorda](https://github.com/voxelhostpl/voxelbungee/wiki/Zanim-zaczniesz-konfiguracj%C4%99).
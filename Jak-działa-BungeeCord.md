Zanim zastanowimy się skąd w ogóle problemy i jak sobie z nimi poradzić... Czym w ogóle jest ten BungeeCord?
<br><br>

## 📲 Serwer proxy
BungeeCord to taki zmyślny twór, który zwany jest `proxy 7 warstwy OSI`. Brzmi bardzo informatycznie, ale w dużym skrócie - jest to dodatkowy serwer, który pośredniczy w połączeniach do innych serwerów. Za jego pomocą możemy połączyć kilka serwerów w swojego rodzaju sieć i bez problemu łączyć się między nimi - bez ręcznego wychodzenia z serwera i przeklikiwania się przez menu Minecrafta.

Normalnie gdy gracz wysyła dane do serwera, albo gdy serwer wysyła dane do gracza - dzieje się dokładnie to, tak Minecraft wymienia dane z serwerem. Ale gdy używamy BungeeCorda - nasze dane najpierw trafiają do proxy, a potem dopiero do konkretnego serwera. Dzięki temu możemy tak naprawdę wybrać gdzie nasze dane trafią - możemy wysyłać je do jednego serwera, a za chwilę do drugiego. Dla naszego klienta Minecraft jesteśmy połączeni tylko z jednym serwerem (naszym proxy), ale tak naprawdę możemy wysyłać dane do setek innych serwerów.

Z tego typu rozwiązań korzysta praktycznie każdy większy serwer - w końcu czy kiedyś zmieniając minigierki na Hypixelu musiałeś wychodzić do menu głównego? Chyba nie.
<br><br>

## 🛠 Serwer backendowy
Nazywamy tak pojedynczy serwer podłączony pod proxy BungeeCord. Zwykle w sieci takie serwery mamy przynajmniej dwa - w końcu jaki jest sens robienia sieci dla jednego serwera.

Serwerów backendowych teoretycznie może być nieskończenie wiele i najczęściej tak naprawdę nie wiedzą one nawzajem o swoim istnieniu. Są to tak naprawdę zupełnie oddzielne serwery - z ich perspektywy użycie BungeeCorda nic praktycznie nie zmienia. To tylko Bungee wie do jakich dokładnie serwerów może przełączać graczy.
<br><br>

## 🔓 Zabezpiecznia
A właściwie to ich brak. Jest to jedna z największych bolączek BungeeCorda - jako, że serwery nie wiedzą że są częścią sieci, to przyjmują połączenia normalnie od każdego. Niezależnie od tego czy ktoś wchodzi przez sieć czy nie.

Jako, że zwykle każdy ma system logowania tylko na lobby, bo i tak każdy musi tam wejść - teoretycznie można zupełnie to obejść i tak po prostu wejść sobie na docelowy serwer, wystarczy znać jego IP i port.

Zwykle rozwiązuje się to pozwalając jedynie na połączenia z tej samej maszyny, po czym stawia się Bungee i serwery backendowe na jednej maszynie. No oczywiście na takie coś to może sobie pozwolić właściciel dedyka - a nie ktoś, kto ma 2 serwery na voxelhost i Bungee zupełnie gdzie indziej. Ale spokojnie - jest na ten problem w miarę proste rozwiązanie, którym zajmiemy się później.
<br><br>

## ❓ To co dalej?
A no teraz musisz się jeszcze dowiedzieć [jak działa voxelhost](https://github.com/voxelhostpl/voxelbungee/wiki/Jak-dzia%C5%82a-voxelhost).
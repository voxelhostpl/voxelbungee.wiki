Jak to się dzieje, że nikt nie musi podawać portu wchodząc na serwer, a i tak trafia tam gdzie trzeba?
<br><br>

## ❔ Jak to robią różne hostingi?
Rozwiązań takiego problemu jest wiele. Zasadniczo wszystko sprowadza się do tego, że trzeba przekierować gracza na dobry port tak, aby tego nie zauważył.

Częstym rozwiązaniem jest po prostu wykorzystanie rekordów DNS (czyli po prostu systemu domen internetowych). Jest to o tyle dobre rozwiązanie, że zawsze działa - rekordy DNS to standard wypracowany latami prac wielu mądrych ludzi. No ale jest haczyk - jeśli ktoś chce sobie zmienić domenę, to potencjalnie musiałby czekać nawet kilkanaście godzin zanim zacznie działać. No nie bardzo.

Innym rozwiązaniem jest postawienie własnego serwera DNS - wtedy można od razu zwracać nowe rekordy, nie trzeba czekać na aktualizację. No ale znowu jest problem - trzeba to postawić i utrzymywać. Jeśli akurat się serwerowi padnie - wszystkie serwery MC leżą i nie da się na nie wejść. Może i przypadek rzadki, ale lepiej żeby w ogóle takiej możliwości nie było.
<br><br>

## 💻 Co robi voxelhost?
A no voxelhost wymyślił zupełnie inne rozwiązanie, oparte na samym protokole Minecrafta.

Gdy gracz podłącza się do serwera - wysyła tzw. pakiet handshake. W pakiecie tym zawarta jest m.in. informacja o adresie, jakiego gracz użył do połączenia się z serwerem. I właśnie to wykorzystuje voxelhost - patrzymy gdzie gracz chciał się podłączyć, sprawdzamy w swojej bazie na jakim porcie stoi ten serwer i kierujemy tam gracza. Sposób szybki, przyjemny, bezawaryjny - no normalnie żyć nie umierać!
<br><br>

## ⁉️ No to czemu Bungee nie działa?
A no właśnie Bungee okazało się działać w sposób, który nie do końca się polubił z naszym sprytnym rozwiązaniem. Czas [opisać dlaczego](https://github.com/voxelhostpl/voxelbungee/wiki/Problem-Bungee-i-voxelhost).
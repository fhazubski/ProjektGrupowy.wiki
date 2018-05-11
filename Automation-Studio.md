### Łączenie się z symulacją poprzez VNC lokalnie, na jednym komputerze

1. W Configuration View ustawiamy odpowiednią konfigurację jako aktywną.
1. Klikamy u góry "Online" -> "Settings..."
2. Klikamy prawym przyciskiem "ARsim_TCPIP" -> "Connect". Destination IP address powinien mieć wartość "127.0.0.1"
3. Jeżeli nazwa połączenia jest pogrubiona to połączenie jest aktywne.
4. Klikamy przycisk "Transfer" na pasku i czekamy.
5. Uruchamiamy VNC oraz łączymy się z adresem 127.0.0.1:5900 lub 127.0.0.1:5901

### Łączenie się z symulacją poprzez VNC w sieci lokalnej

Jeżeli dobrze zgaduję należy wgrać program do PLC a przez VNC spróbować połączyć się poprzez adres VNC, czyli "Destination IP address" widoczny przy naszym PLC.

### Wgrywanie programu do PLC

1. W Configuration View ustawiamy odpowiednią konfigurację jako aktywną.
1. Klikamy u góry "Online" -> "Settings..."
2. Klikamy prawym przyciskiem odpowiedni moduł -> "Connect".
3. Jeżeli nazwa połączenia jest pogrubiona to połączenie jest aktywne.
4. Klikamy przycisk "Transfer" na pasku i czekamy.


### Aktualna wartość zmiennych programu (Brak okienka "Watch")

* W zakładce "Physical View" dwa razy klikamy pierwszy element i upewniamy się, że w "Cyclic #1 - [100 ms]" jest nasz program. Jeśli nie to klikamy prawym -> "Add Object..."
* Zapisujemy (CTRL + S)
* Klikamy ikonkę "Transfer" i wgrywamy program
* Otwieramy plik z kodem
* Klikamy ikonkę "Monitor"
* W okienku po prawej stronie klikamy prawym -> "Insert Variable" i wybieramy interesujące nas zmienne
* W tym oknie możemy także modyfikować zmienne w programie - o ile oczywiście program ich zaraz nie nadpisze. Czyli np. wyjść w ten sposób raczej nie ustawimy, ale ustawimy zmienne od których zależy wartość wyjść

### Ręczna modyfikacja wyjść

1. Ustawiamy konfigurację na PLC
1. W zakładce "Physical View" wybieramy odpowiedni moduł. Powinien to być "X20DC4395"
1. Wpisujemy wartości interesujących nas wyjść
1. Zmienne programu możemy modyfikować w okienku "Watch"

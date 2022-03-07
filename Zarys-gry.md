**Ogólne Informacje**
Język: C#
Osoby biorące udział w projekcie: Karol Fryś, Juliusz Wiaderek, Bartosz Mączyński


**Zarys gry**
- 
- Gra odbywać będzie się na planszy dwuwymiarowej podzielonej na kwadraty. 
- Gracz będzie posiadać pewną ilość kwadratów, które będą jego terytorium.
- Każdy z kwadratów w terytorium będzie generował określoną ilość punktów, które będą trafiać do puli gracza/przeciwnika.
- Punkty te używane będą do zajmowania/przejmowania terytorium. 
- Docelowo każdy kwadrat należący do terytorium gracza będzie można "ulepszać", tzn. budować fortyfikacje poprzez wydawanie punktów.


**Przechowywanie danych**
- Dane dotyczące każdego kwadratu będą przechowywane w strukturze danych.
- Struktura "typu" kwadratu będzie przypisywana dynamicznie w celu osiągnięcia losowości generowanej mapy.
- Struktura będzie przechowywać takie dane jak pozycja kwadratu na siatce, ilość punktów jakie generuje, oraz docelowo modyfikatory jak             np. górzystość terenu
- Struktura będzie posiadać możliwość zmiany wartości pól przechowujących wartości dyktujące ilość generowanych punktów (ulepszenie kwadratu), czy ilości punktów potrzebnych do przejęcia jej (ulepszenie fortyfikacji).
- Gra posiadać będzie możliwość zapisu poprzez przechowywanie informacji o wszystkich kwadratach i posiadanych punktach (efektywnie bieżący stan gry) w pliku, oraz ponowny jego odczyt poprzez załadowanie ów wartości ze schematu. 







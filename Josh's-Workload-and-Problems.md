# Sound

Für uns war von Anfang an klar, dass ein Spiel ohne Sounds unfertig wirkt.
Da kam es sehr gelegen, dass es eine gleichnamig Library für Processing existiert.
Um Urheberrechtsproblemen aus dem Weg zu gehen sind alle Sound-Effekte und der Soundtrack von (mir?) Joshua erstellt worden. (mit Ableton Live Lite)
Die größte Schwierigkeit beim Erstellen der Sounds war (für mich) das Mixing und Mastering, da (ich) er damit noch nicht 
so viel Erfahrung hat.
Beim implementieren der Sounds lief es meist sehr reibungslos, es galt lediglich eine geeignete Stelle im Code zu finden und gelegentlich eine Abfrage vor zu schieben. (soundXY.isPlaying() etc.)
Vor allem die Sounds vom Laser und Collision haben am meisten Probleme gemacht, da diese sehr oft hintereinander abgespielt werden müssen.
Aufgrund dessen haben wir diese auch später mit einer separaten Library namens Minim implementiert und einen Cooldown als Spielmechanik eingebaut.

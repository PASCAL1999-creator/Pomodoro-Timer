# Pomodoro Timer 🍅

Een productiviteit timer gebaseerd op de Pomodoro techniek - 25 minuten gefocust werken, 5 minuten pauze!

## Features

✅ **25 minuten work timer** - Aftellende klok voor focus tijd  
✅ **5 minuten break timer** - Automatisch pauze na werk sessie  
✅ **Start/Pause/Reset buttons** - Volledige controle over de timer  
✅ **Pomodoro counter** - Houdt bij hoeveel sessies je hebt voltooid  
✅ **Status display** - Duidelijke indicator voor "Work tijd!" of "Break tijd!"  
✅ **Automatische wisseling** - Schakelt automatisch tussen werk en pauze  
✅ **Visuele feedback** - Kleurcodering (rood = werk, groen = pauze)  
✅ **Geluid notificatie** - Speelt een geluid af wanneer timer afloopt  

## Hoe te gebruiken

1. Open `pomodoro-timer.html` in je browser
2. Klik op **Start** om de 25 minuten werk timer te starten
3. Focus op je taak tot de timer afloopt
4. Geniet van je verdiende 5 minuten pauze
5. Herhaal en zie je pomodoro counter omhoog gaan!

## Knoppen

- **Start** - Start de countdown (wordt "Resume" na pause)
- **Pause** - Pauzeer de timer op elk moment
- **Reset** - Zet de huidige timer terug naar het begin

## De Pomodoro Techniek

De Pomodoro techniek is een tijdmanagement methode:

1. 🍅 Werk 25 minuten gefocust aan één taak
2. ☕ Neem 5 minuten pauze
3. 🔄 Herhaal
4. 🎯 Na 4 pomodoro's: neem een langere pauze (15-30 min)

## Technologie

- Pure HTML, CSS en JavaScript
- Geen externe dependencies
- Werkt offline
- Responsive design

## Tips voor productiviteit

- 📵 Zet je telefoon op stil tijdens een pomodoro
- 🎯 Kies één taak per pomodoro sessie
- ✍️ Schrijf op wat je wilt bereiken voor je start
- 📊 Gebruik de counter om je voortgang bij te houden
- 🎉 Beloon jezelf na elke voltooide pomodoro

## Aanpassen

Wil je de tijden aanpassen? Pas deze waardes aan in de code:

```javascript
// Voor work tijd (regel ~179)
timeLeft = 25 * 60; // Verander 25 naar gewenste minuten

// Voor break tijd (regel ~181)  
timeLeft = 5 * 60; // Verander 5 naar gewenste minuten
```

## Testen

Voor snellere testen kun je tijdelijk korte tijden instellen:
```javascript
timeLeft = 5; // 5 seconden in plaats van 5 minuten
```

## Browser compatibiliteit

Werkt in alle moderne browsers:
- ✅ Chrome
- ✅ Firefox
- ✅ Safari
- ✅ Edge

## Credits

Gebouwd met VIBE CODING principes - klein beginnen, testen, en opbouwen! 💪

---

**Veel focus & productiviteit! 🚀**

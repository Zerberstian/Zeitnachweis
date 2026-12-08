## Überlegungsschema/Struktur

geplante struktur:

```
arbeitszeit-rechner/
├── src/
│   ├── main                 # Programmstart
│   ├── berechnung           # Arbeitszeit und Summen berechnen
│   ├── modelle              # Datenmodell für einen Arbeitstag
│   ├── eingabe              # Konsolen- oder GUI-Eingabe
│   ├── ausgabe              # Ergebnisse anzeigen
│   ├── speicherung          # Einträge speichern und laden
│   └── export               # Druck-/PDF-Ausgabe
├── tests/
│   ├── test_berechnung
│   └── test_speicherung
└── README

```


## für venv in Code Terminal 

```
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass 
```

## activate Venv

```
.\.venv\Scripts\Activate.ps1 
```

## pip install flet

```
python -m pip install flet      
```

## für run

```
.\.venv\Scripts\python.exe .\src\flet_gui.py  
```

#############################################################################

## aktuelle sachen zum dran arbeiten

- User File als vorläufiger DB ersatz 
- tatsächliche Passwort verifizierung
- 

#############################################################################

## req falls aus Server gehostet

- Bei anmeldung API request zur User DB via Python Flask API
- Hash vergleich mit Salz
- 

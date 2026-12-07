# Changelog

## Unveröffentlicht

- Startbildschirm mit Logo, Titel, Fortschrittsbalken und Verbindungsstatus; per Antippen überspringbar
- Neue optionale Einstellungen `splash_duration`, `splash_title` und `splash_image`

## v1.0.0 – erste öffentliche Version

- Vier Seiten: Energie (mit Außen- und Innentemperatur), Grauwasser, Wasserwaage mit Keilplan, Kamera-Livebild
- Konfiguration als ESPHome-Paket: alle Entitäten und Zugangsdaten in der eigenen Gerätedatei
- Wasserwaage per Push über die native API (kein Polling), Libelle mit einstellbaren Toleranzringen
- Keilplan: Keilhöhe je Rad aus Spurbreite und Radstand
- Optionaler Live-Schalter für Neigungssensoren, die zum Stromsparen nur auf Anforderung senden
- Nicht verfügbare Werte werden als „--“ angezeigt
- OTA-Updates verschlüsselt mit dem API-Schlüssel
- Schaltbefehle domänenunabhängig (switch, light, input_boolean …)

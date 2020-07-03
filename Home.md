Willkommen zu Dokumentation des TTN Dekoders für den Klax.

# Schnellstart
Der TTN Klax Dekoder gibt pro Empfangener Nachricht mit Zählerständen ein JSON-Objekt aus. Wenn nur Zählerstände erfasst werden sollen ist das Verarbeiten dieser Objekte ausreichend.

Diese Objekte haben folgende (vereinfachte) Form:
```js
{
  "header": {
    "batteryPerc": 100, // Ladezustand der Batterie im Klax in Prozent, integer
    "configured": true, // Konfigurationszustand des Klax, boolean
    "deviceType": "SML Klax", // Typ der Klax, entweder "SML Klax", oder "MODBUS Klax", string
    "meterType": "SML", // Typ der Smart Meter Schnittstelle
    "version": 1 // Version des Klax-Protokolls
  },
  "payloads": [ // Array von Payloads aus dem empfangenen Paket
    {
      "register": { // Daten des ersten Registers, standardmäßig das einzige konfigurierte Register
        "unit": "Wh", // Einheit des Registerwerts, string
        "values": [ // Array der letzten vier Zählerstände
          {
            "valid": true, // Gültigkeit des viertletzten Messwerts, boolean
            "value": 34000 // viertletzter Messwert, float
          },
          {
            "valid": true, // Gültigkeit des drittletzten Messwerts, boolean
            "value": 34000 // drittletzter Messwert, float
          },
          {
            "valid": true, // Gültigkeit des vorletzten Messwerts, boolean
            "value": 34000 // vorletzter Messwert, float
          },
          {
            "valid": true, // Gültigkeit des letzten (aktuellen) Messwerts, boolean
            "value": 34000 // letzter (aktueller) Messwert, float
          }
        ]
      },
      "type": "filter" // Typ der Payload, "filter" für Messwerte
    }
  ],
  "type": "app" // Typ der Paketdaten, "app" für Applikationsdaten
}
```
**Hinweis**: Auch wenn in obiger Ansicht der erste Eintrag im payload Array die Messdaten enthält kann sich hierauf keinesfalls verlassen werden. Es muss immer das gesamte Array nach den Messdaten durchsucht werden, da diese an beliebiger Stelle stehen können. Die Identifikation der Messwerte kann zuverlässig durch Vergleich des `type` Feldes auf den String `"filter"` durchgeführt werden.

Obige Ansicht ist eine starke Vereinfachung der tatsächlich ausgegebenen Daten und dient lediglich als Orientierungspunkt zur besonders schnellen Entwicklung von Prototypen. Genauere Informationen zum Format finden sich in der nächsten Sektion.

# Detaillierte Formatbeschreibung
Eine Detaillierte Beschreibung des Datenformats dieses Parsers ist unter [Datenformat](Datenformat) zu finden. Die detaillierte Dokumentation ist derzeit noch in Arbeit.
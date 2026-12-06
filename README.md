# FRT-Prototyp: digitaler Functional-Reach-Test

*Projektarbeit · 2026 · Embedded Systems / Medizintechnik*

> **Hinweis:** Dieses Repository stellt das Projekt vor. Der Quellcode liegt in einem privaten Repository. Einblick gebe ich gerne auf Anfrage.

<!-- Optional: Foto des Prototyps einfügen, z. B. ![FRT-Prototyp](bilder/frt-prototyp.jpg) -->

---

## Worum geht es?

Der **Functional-Reach-Test (FRT)** misst, wie weit sich eine stehende Person nach vorne strecken kann, ohne das Gleichgewicht zu verlieren. Die erreichte Distanz ist ein anerkannter Indikator für das Sturzrisiko, besonders bei älteren Menschen.

Bisher wird der Test mechanisch durchgeführt und von Hand abgelesen. Das ist ungenau und schlecht vergleichbar. Dieser Prototyp digitalisiert den Test.

Ein Messergebnis ist nur gültig, wenn zwei Dinge gleichzeitig stimmen: Die Reichweite wird exakt erfasst, **und** die Person bleibt dabei mit beiden Fersen am Boden. Diese beiden Aufgaben teilen sich zwei Geräte.

## Aufbau

```mermaid
flowchart LR
    subgraph M["Messsystem (ESP32)"]
        S[Drehgeber] --> L[Live-Distanz auf TFT-Display]
        L --> A[3 Durchgänge und Mittelwert]
        A --> E[CSV-Export über WLAN]
    end
    subgraph P["Patientenplattform (Arduino)"]
        F[2 Drucksensoren unter den Fersen] --> W{Ferse abgehoben?}
        W -- ja --> T[Warnton]
    end
```

**Messsystem:** erfasst die Armauslenkung über einen Sensor, zeigt die Distanz live auf einem Display an und speichert drei Messdurchgänge. Daraus berechnet es automatisch den Mittelwert nach dem standardisierten FRT-Protokoll. Ergebnisse werden mit einer kleinen Patientenhistorie gespeichert und lassen sich über einen eigenen WLAN-Hotspot als CSV-Datei herunterladen.

**Patientenplattform:** überwacht parallel den Fersenkontakt. Hebt die Person während der Messung eine Ferse an, gibt das Gerät sofort einen Warnton aus. Das nimmt dem Physiotherapeuten die manuelle Beobachtung ab.

## Was ich umgesetzt habe

- Firmware in C++, modular aufgebaut und über eine **Zustandsmaschine** gesteuert (Messen, Anzeigen, Patientenhistorie)
- Sensorauswertung per **Interrupt** und automatisches Messende bei Stillstand oder Richtungswechsel
- Bedienung mit zwei Tasten, inklusive Entprellung und Kurz-/Langdruck-Erkennung
- komplette **Bedienoberfläche** auf dem Display (Anleitung, Messtabelle, Dialoge, Historie)
- **Webserver auf dem ESP32** für den CSV-Export der Messdaten
- Warnlogik der Patientenplattform als Zustandsmaschine, die Fehlauslösungen verhindert

## Technologien

C++ · ESP32 · Arduino · PlatformIO · TFT_eSPI · WLAN-Accesspoint und Webserver

## Hintergrund

Das System baut auf einem mechanischen Vorgänger aus dem **MoSi-Projekt (Mobilität und Sicherheit im Alter)** auf und bildet die Grundlage für spätere Validierungsstudien im Physiotherapie-Studiengang.

---

© 2026 Simon Weisser. Alle Rechte vorbehalten.

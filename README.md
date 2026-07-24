![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg) ![](../../workflows/test/badge.svg) ![](../../workflows/fpga/badge.svg)

# Traffic Light FSM

Digitaler Ampelsteuerungs-Controller für eine Straßenkreuzung, realisiert
als endlicher Zustandsautomat in Verilog.

## Über das Projekt

Der Controller steuert eine Kreuzung aus einer Hauptstraße, einer
Nebenstraße und einem Fußgängerüberweg. Die Ampelphasen werden zyklisch
und zeitgesteuert durchlaufen; die Haltezeit jeder Phase ist frei
konfigurierbar.

Fußgänger können ihre Querung per Taster anfordern. Die Anforderung wird
gespeichert, sodass sie auch bei einem sehr kurzen Tastendruck nicht
verloren geht, und zum nächsten passenden Zeitpunkt im Ablauf bedient.
Liegt keine Anforderung vor, wird die Fußgängerphase übersprungen.

Der Entwurf ist so ausgelegt, dass zu keinem Zeitpunkt konfliktäre
Freigaben gleichzeitig anliegen können und jeder Rotphase eine Gelbphase
vorausgeht.

## Kontext

Das Projekt entstand im Rahmen des Labors *Chip Design – Teil 2: Digital
Design* an der FH Westküste und wurde für die Fertigung im Tiny-Tapeout-
Shuttle **GF-26b** (GlobalFoundries GF180MCU) eingereicht.

## Dokumentation

| Dokument | Inhalt |
|---|---|
| [Spezifikation](docs/specification.md) | Anforderungen an den Entwurf |
| [Validierung](docs/validation.md) | Prüfvorschrift je Anforderung |
| [Verifikationsbericht](docs/verification-report.md) | Nachweise und Gesamtstatus |
| [Silicon Testing](docs/silicon-testing-procedure.md) | Testablauf für den gefertigten Chip |
| [FPGA-Testbericht](docs/fpga-test-report.md) | Ergebnisse der Erprobung auf dem iCEBreaker |
| [Testausführung](test/runtest.md) | Aufruf und Auswertung der Tests |
| [Datenblatt](docs/info.md) | Tiny-Tapeout-Projektbeschreibung |

## Lizenz

Apache License 2.0, siehe [LICENSE](LICENSE).

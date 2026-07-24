# Testausführung

Dieses Dokument beschreibt, wie sämtliche Tests des Projekts aufgerufen werden,
wo die Ergebnisse abgelegt sind, wie sie eingesehen werden können und woran ein
erfolgreicher Testlauf zu erkennen ist.

Alle Kommandos werden innerhalb des IIC-OSIC-TOOLS-Docker-Containers ausgeführt.

---

## Voraussetzungen

Die Python-Abhängigkeiten der cocotb-Testbench werden einmalig installiert:

```bash
cd test
pip install -r requirements.txt
```

Verwendete Werkzeuge: Icarus Verilog (Simulator), cocotb (Testbench-Framework),
SymbiYosys mit dem `smtbmc`-Engine (formale Verifikation) sowie
Yosys / nextpnr-ice40 / icestorm für den FPGA-Build.

---

## Überblick

| Nr. | Test | Werkzeug | Abgedeckte Validierungspunkte |
|-----|------|----------|-------------------------------|
| 1 | Formale Verifikation `timer` | SymbiYosys | Unit-Level: Reset, Load, Overflow, `done` |
| 2 | Formale Verifikation `Traffic_Light` | SymbiYosys | VAL-01, VAL-04, VAL-05, VAL-06 |
| 3 | cocotb-Testbench (RTL) | Icarus Verilog + cocotb | VAL-02, VAL-03, VAL-07, VAL-08, VAL-09 |
| 4 | cocotb-Testbench (Gate-Level) | Icarus Verilog + cocotb | VAL-02 (reduziert), Netzlisten-Sanity-Check |
| 5 | FPGA-Test | iCEbreaker (manuell) | Test 1–4 laut `docs/silicon-testing-procedure.md` |

---

## 1. Formale Verifikation: Timer

Der Timer ist das unterste Modul der Hierarchie und wird ausschließlich formal
verifiziert. Die `assert`- und `cover`-Statements stehen im `` `ifdef FORMAL ``-Block
in `src/Timer.v`.

```bash
cd test
sby -f timer.sby
```

Die Konfiguration `timer.sby` definiert zwei Tasks:

- `prove_bmc` — Bounded Model Checking über 20 Schritte (prüft die `assert`-Statements)
- `prove_cover` — Cover-Modus über 20 Schritte (prüft die Erreichbarkeit der `cover`-Statements)

**Ergebnisse:** `test/timer_taskbmc/` und `test/timer_taskcover/`

Relevante Artefakte in diesen Verzeichnissen:

- `status` — Endstatus des Laufs (`PASS`, `FAIL` oder `UNKNOWN`)
- `logfile.txt` — vollständiges Protokoll des Laufs
- `engine_0/trace*.vcd` — Gegenbeispiel bzw. Cover-Trace, falls erzeugt

**Erfolgreich, wenn** beide Tasks mit `DONE (PASS, rc=0)` enden und im BMC-Lauf
kein Trace erzeugt wurde (`engine_0 did not produce any traces`). Im Cover-Lauf
muss für jedes `cover`-Statement eine Meldung `reached cover statement ... at step N`
erscheinen.

---

## 2. Formale Verifikation: Traffic_Light

Die Sicherheitseigenschaften der FSM (gegenseitiger Ausschluss der
Lichtkombinationen, Gelbphase vor Rot, Reset-Zustand) werden ebenfalls formal
geprüft. Die Statements stehen im `` `ifdef FORMAL ``-Block in `src/Traffic_Light.v`.

```bash
cd test
sby -f Traffic_Light.sby
```

Beide Tasks laufen hier über eine Tiefe von 30 Schritten.

**Ergebnisse:** `test/Traffic_Light_taskbmc/` und `test/Traffic_Light_taskcover/`

**Erfolgreich, wenn** wie oben beide Tasks mit `DONE (PASS, rc=0)` enden und der
BMC-Lauf kein Gegenbeispiel liefert.

Ein Gegenbeispiel lässt sich bei Bedarf im Waveform-Viewer betrachten:

```bash
gtkwave test/Traffic_Light_taskbmc/engine_0/trace.vcd
```

---

## 3. cocotb-Testbench (RTL-Simulation)

Zeitabhängige Eigenschaften, die sich formal nur schlecht prüfen lassen
(Zustandssequenzen, Phasendauern, Timer-Reset, Latch-Verhalten), werden mit
einer cocotb-Testbench gegen den Verilog-Quellcode simuliert.

```bash
cd test
make
```

Der Aufruf synthetisiert nichts, sondern kompiliert `tb.v` zusammen mit den in
`PROJECT_SOURCES` gelisteten Quellen und führt die Tests aus `test.py` aus. Die
Phasendauern werden über das Makro `SIM` auf simulationsfreundliche Werte
(5 / 3 / 4 / 3 / 4 Takte) umgeschaltet, damit die Simulation nicht über Millionen
von Takten laufen muss.

**Ergebnisse:**

- `test/results.xml` — maschinenlesbares Testergebnis (JUnit-Format)
- `test/tb.fst` — Waveform aller Signale
- `test/sim_build/rtl/` — Build-Artefakte des Simulators

Die Waveform kann mit der mitgelieferten Signalauswahl geöffnet werden:

```bash
gtkwave test/tb.fst test/tb.gtkw
```

**Erfolgreich, wenn** die von cocotb ausgegebene Ergebnistabelle für alle fünf
Tests `PASS` meldet und die Zusammenfassung am Ende `TESTS=5 PASS=5 FAIL=0`
ausgibt. Jeder Test protokolliert zusätzlich eine eigene Erfolgsmeldung, z. B.:

```
VAL-02 PASS: ['S0', 'S1', 'S2', 'S3', 'S0', 'S1', 'S2', 'S3', 'S0']
```

Da `make` bei einem fehlgeschlagenen Test einen Rückgabewert ungleich 0 liefert,
eignet sich der Aufruf unverändert als Regressionstest in einer Pipeline.

---

## 4. cocotb-Testbench (Gate-Level-Simulation)

Dieselbe Testbench wird zusätzlich gegen die gehärtete Netzliste ausgeführt:

```bash
cd test
make -B GATES=yes
```

Voraussetzung ist, dass `test/gate_level_netlist.v` vorliegt. Die Datei wird vom
`gds`-Workflow der GitHub Actions erzeugt und in das Testverzeichnis kopiert;
lokal kann sie aus dem LibreLane-Lauf übernommen werden. Zusätzlich müssen die
GF180MCU-Zellbibliotheken über `$PDK_ROOT` erreichbar sein.

**Ergebnisse:** `test/sim_build/gl/`, ansonsten wie bei der RTL-Simulation.

**Erfolgreich, wenn** ebenfalls alle fünf Tests `PASS` melden. Zu beachten ist,
dass mehrere Prüfungen im Gate-Level-Lauf bewusst reduziert oder übersprungen
werden — die Testbench protokolliert das jeweils explizit, zum Beispiel:

```
GL mode: skipped — timer constants hardened in netlist
VAL-07 PASS (GL): skipped, verified in RTL simulation
```

Gründe hierfür: interne Hierarchiesignale wie `u_timer.count` sind nach der
Synthese nicht mehr zugreifbar, und die Phasendauern sind als Konstanten in die
Netzliste eingebrannt, sodass ein vollständiger Sequenzdurchlauf mehrere
Millionen Simulationstakte erfordern würde.

---

## 5. FPGA-Test

Der FPGA-Build erzeugt einen Bitstream für den iCEbreaker (Lattice iCE40UP5K,
Package sg48) aus `test/fpga/fpga_top.v` und den Pin-Constraints in
`test/fpga/icebreaker.pcf`:

```bash
cd test/fpga
yosys -p "synth_ice40 -top fpga_top -json traffic_light.json" \
      fpga_top.v ../../src/Top.v ../../src/Traffic_Light.v ../../src/Timer.v
nextpnr-ice40 --up5k --package sg48 --pcf icebreaker.pcf \
              --json traffic_light.json --asc traffic_light.asc
icepack traffic_light.asc traffic_light.bin
iceprog traffic_light.bin
```

Hier greifen die realen Phasendauern (10 s / 2 s / 5 s / 2 s / 3 s bei 12 MHz),
da das Makro `SIM` nicht gesetzt ist.

**Ergebnisse:** Die Durchführung erfolgt manuell nach den vier Testfällen aus
`docs/silicon-testing-procedure.md`. Die Beobachtungen sind in
`docs/fpga-test-report.md` dokumentiert.

**Erfolgreich, wenn** alle vier Testfälle mit `PASS` abschließen. Der aktuelle
FSM-Zustand ist während des Tests direkt auf der 7-Segment-Anzeige als Ziffer
0–4 ablesbar; erscheint dort ein **E**, liegt eine unzulässige
Signalkombination und damit ein Fehler vor.

---

## Generierte Dateien

Sämtliche in diesem Dokument genannten Ergebnisverzeichnisse und -dateien werden
bei jedem Testlauf neu erzeugt und sind über `.gitignore` von der
Versionsverwaltung ausgeschlossen. Sie müssen nicht committet werden.

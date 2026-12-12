# Freigabevermerk: Phish Detective, 12. Dezember 2026

Dieser Vermerk dient als einmaliges, eng begrenztes Auslösesignal für die
Veröffentlichung des geprüften Trainingsprototyps. Er ist keine Aufforderung,
beliebige künftige Merge-Vorgänge automatisch zu veröffentlichen.

- Änderung: PR #6, `codex/phish-detective-reliability-2026-11-24`.
- Vorgeprüfter Quellcode: `9cd31b0bbe48832e5b8000b6d5bb6663d3b11cf5`.
- Ausgangsbasis: `main` auf `e00d9896303b96991e9948ae42b099d4d3ece728`.
- Vorab-Prüflauf: [GitHub Actions 45409186990](https://github.com/Hhhhhhhhhhhh12/Phish-Detective/actions/runs/45409186990), 78 Unit-Tests, 46 Browserläufe, alle erfolgreich.
- Release-Bedingung: Der Pages-Workflow muss auf `main` den Quellcode
  erneut installieren, typprüfen, auf schwerwiegende bekannte Paketwarnungen
  scannen, Unit-Tests, Build, Artefakt- und Browserprüfungen erfolgreich
  abschliessen. Danach müssen die ausgelieferten HTML-, JS- und CSS-Dateien
  unter der GitHub-Pages-Adresse erreichbar sein.
- Bekannte Grenzen: Dies ist keine echte Safari-/iPhone-Geräteabnahme.
  Gleichzeitig ausgeführte lokale Speicheränderungen sind nicht atomar;
  Barrierefreiheit, vollständige Übersetzung und die Bundle-Grösse bleiben
  als Verbesserungsarbeit dokumentiert.
- Nachweis: Der tatsächlich veröffentlichte Commit und Workflow-Lauf werden
  nach der Ausführung im PR verlinkt; bei Problemen erfolgt kein unbestätigter
  Erfolgsvermerk.
- Sicherung: Die vorherige erfolgreiche Pages-Ausführung ist
  [40782608771](https://github.com/Hhhhhhhhhhhh12/Phish-Detective/actions/runs/40782608771)
  für `53d6129569a921921261c66103d1204deb7d0aca`.

Der einmalige Push-Trigger ist nach der Ausführung zu entfernen.

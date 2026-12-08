# Urheberschaftsnachweis: grok-cursor-bruecke

**Urheber:** Alexander (GitHub: Cahja90)
**Datum:** 2026-12-08

Dieser Nachweis hält den Stand des Projekts **grok-cursor-bruecke** zum Datum 2026-12-08 fest. Die komplette bisherige Git-Historie mit den ursprünglichen Daten bleibt unverändert; es wurde nichts umgeschrieben.

## Fingerabdrücke des Stands (Basis-Commit vor diesem Nachweis)

| Wert | Hash |
|---|---|
| Commit | `052ed2c0bb1fe7fcfa45d2ac7260c7cfbd406f14` |
| Tree | `f493e4364550e842966707f947935d6d06406209` |
| SHA-256 von `git archive --format=tar HEAD` (Git 2.54.0.windows.1) | `a28ebdbe1ef9a50c27e7564d5375f4631c562d3ba911f7e10736cde934adee57` |

Die Datei `URHEBERSCHAFT.sha256` enthält genau diese Archiv-Hash-Zeile (ohne Zeilenumbruch). `URHEBERSCHAFT.sha256.ots` ist der dazugehörige OpenTimestamps-Beweis.

## Prüfen

1. **Signatur:** Der Nachweis-Commit und der Tag `urheberschaft-2026-12-08` sind mit Alexanders SSH-Signierschlüssel signiert (Fingerabdruck `SHA256:76MRS1r860afs6rzugSA8JI7ywRnBASE4WFziEiBDcA`). Öffentlicher Schlüssel: https://api.github.com/users/Cahja90/ssh_signing_keys . Lokal: `git verify-tag urheberschaft-2026-12-08` und `git verify-commit urheberschaft-2026-12-08^{commit}` (mit passender `gpg.ssh.allowedSignersFile`). Auf GitHub erscheint der Commit als *Verified*.
2. **Stand:** `git archive --format=tar 052ed2c0bb1fe7fcfa45d2ac7260c7cfbd406f14 | sha256sum` ergibt den oben genannten SHA-256. Der Tree-Hash `f493e4364550e842966707f947935d6d06406209` ist unabhängig von Git-Version und Tar-Format und damit der robustere Vergleichswert.
3. **Zeitstempel:** Die Datei unverändert aus dem Repo holen (`git show urheberschaft-2026-12-08:URHEBERSCHAFT.sha256 > URHEBERSCHAFT.sha256`, damit keine Zeilenenden umgewandelt werden) und `ots verify URHEBERSCHAFT.sha256.ots` ausführen. Der Zeitstempel ist zunächst nur bei den OpenTimestamps-Kalendern hinterlegt; sobald Bitcoin ihn bestätigt hat (meist einige Stunden), mit `ots upgrade URHEBERSCHAFT.sha256.ots` vervollständigen.

## Hinweis

Ein Hash allein beweist nur, dass ein Stand zu einem Zeitpunkt existierte. Zusammen mit der Signatur (Schlüssel gehört zum GitHub-Konto Cahja90) ergibt sich ein belastbarer Nachweis. Frühere Commits sind nicht nachträglich signiert.
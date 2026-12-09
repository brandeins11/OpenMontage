# CI nur lokal — 09.12.2026, Auftrag vv

Register A-20261209-tung-02, Teilauftrag. Modell: OpenAI/GPT-6 (Infrastruktur).
Werkbank: eigener Worktree auf Mac Studio; nur neutrale CI-Metadaten.
Auftrag 09:50 MEZ: «Ab jetzt alle auf lokalen Runnern. Auch auf der Insel.»

Runner-Zuweisungen auf vorhandene CI_RUNNER-Variable umgestellt, soweit feste
Ubuntu-Jobs vorhanden. Selektoren treffen Studio und Insel. Keine Inhalte geändert.
CI_RUNNER auf ["self-hosted","studio"] gesetzt und zurückgelesen; Registrierung noch offen, Jobs warten.

Belege, kontoweite Workflow-/Job-Inventur, Billing und Prüfungen:
[heinetzwerk Session vv](https://github.com/brandeins11/heinetzwerk/blob/codex/studio-20261209-094801-codex-heinetzwerk-b981b71-99772-5ca8698a4813/docs/sessions/session_20261209_ci_nur_lokal_vv.md).
Keine neue Runner-Registrierung ohne geklärtes VM-sudo; kein Login, kein Deploy,
keine laufenden CI-Jobs abgebrochen. Rückweg: CI-Commit revertieren, CI_RUNNER lokal lassen.
Remote-CI und Übernahme sind getrennte, noch offene Vollzugsbelege.

# Rejestr rozstrzygnięć

data | decyzja | uzasadnienie | jak cofnąć
--- | --- | --- | ---
2026-12-29 | Grafika 3.0 powstała na bazie `main` (v2.2), nie gałęzi `claude/slider-2d-game-0j3thj` | gałąź była starsza i publikacja z niej skasowałaby garaż, misje i PWA | revert commita 3.0
2026-12-29 | Kształt i rozmiar motocykla bez zmian, doszły światła, ruch kierowcy i rozpad na części | rysunek kół musi zgadzać się z fizyką | revert commita 3.0
2026-12-29 | Krok fizyki 1/60 s z interpolacją | przy takim kroku stałe fizyki były strojone | zmienić `STEP`
2026-12-29 | Usunięte rozmycie tła pod panelami (`backdrop-filter`) | kosztowne nad animowaną sceną | przywrócić linię w CSS `.screen`

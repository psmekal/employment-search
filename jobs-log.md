## 2026-07-01

Dnes nenájdené žiadne silné zhody.

Poznámka: Žiadny z 8 portálov (startupjobs.cz, jobs.cz, prace.cz, nofluffjobs.com/cz, profesia.cz, manpower.cz, join.titans.eu/cs, contractors.cz) sa nepodarilo prehľadať kvôli technickému obmedzeniu prístupu — odchádzajúci HTTPS prístup (WebFetch aj priame curl CONNECT požiadavky) bol na úrovni prostredia (proxy/egress policy) blokovaný s chybou 403 pre všetky tieto domény, a rovnaký blok postihol aj netriedené kontrolné domény (napr. google.com, wikipedia.org). Nástroj WebSearch čiastočne fungoval a vrátil niekoľko odkazov/snippetov, no bez možnosti otvoriť konkrétne inzeráty nebolo možné overiť lokalitu, pracovný režim, aktuálnosť (posledných 24-48h) ani presný obsah požiadaviek, preto neboli tieto neoverené nálezy zaradené medzi silné zhody (v súlade s pravidlom "never fabrikuj ponuky"). Odporúčanie: skontrolovať/rozšíriť egress allowlist prostredia pre tieto domény pred ďalším behom.

---


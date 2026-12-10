# Benchmark 0011 — sqlite-baseline

- **Run date:** 2026-12-10 23:38:44
- **Commit:** `ba0f6f49cc5054dfbb49c53ac02fba6d522e782e` _(worktree dirty)_
- **Notes root:** `/Users/quver/github/DACHERMANN-website/content-export`
- **Queries:** `benchmarks/queries.toml` (18 total)

## Parameters

- `vector_weight` = `0.5`
- `text_weight` = `0.5`
- `limit` = `10`
- `env.MEMORY_MIN_SCORE` = `0.6`
- `env.MEMORY_MAX_TOKENS` = `(default)`
- `env.MEMORY_OVERLAP_TOKENS` = `(default)`
- `model` = `multilingual-e5-large-instruct-q8_0.gguf`

> Note: the runner forces `min_score = 0.0` during measurement so top-K ordering is captured regardless of the filter configured in `.env`. The `.env` value is recorded above for context but not applied here.

## Summary per category

| Category | N | Hit@1 | Hit@3 | MRR | avg top-1 |
|---|---|---|---|---|---|
| A | 6 | 100% | 100% | 1.000 | 0.9059 |
| B | 4 | 75% | 100% | 0.875 | 0.8831 |
| C | 4 | 100% | 100% | 1.000 | 0.9127 |
| D | 3 | 0% | 0% | 0.000 | 0.8168 |
| E | 1 | 100% | 100% | 1.000 | 1.0000 |

**Discrimination gap (A vs. D, avg top-1):** `+0.0891`\
_Higher is better — it means nonsense queries score noticeably lower than on-topic ones, letting a threshold filter them._

## Per-query detail

### Q01 [A] — `renowacja dachu bez zrywania starego pokrycia`

- **Expected:** `uslugi/renowacja-dachu.md`
- **Latency:** 12.9 ms
- **Top-K:**
  - [✓] `0.9453` — `uslugi/renowacja-dachu.md`
  - [✓] `0.9041` — `uslugi/renowacja-dachu.md`
  - [✓] `0.8990` — `uslugi/renowacja-dachu.md`
  - [✓] `0.8918` — `uslugi/renowacja-dachu.md`
  - [ ] `0.8908` — `o-nas.md`
  - [ ] `0.8891` — `index.md`
  - [✓] `0.8888` — `uslugi/renowacja-dachu.md`
  - [✓] `0.8851` — `uslugi/renowacja-dachu.md`
  - [✓] `0.8850` — `uslugi/renowacja-dachu.md`
  - [✓] `0.7872` — `uslugi/renowacja-dachu.md`

### Q02 [A] — `detekcja przecieków na dachu z membraną`

- **Expected:** `uslugi/serwis-membran-pvc.md`
- **Latency:** 10.7 ms
- **Top-K:**
  - [✓] `0.9027` — `uslugi/serwis-membran-pvc.md`
  - [ ] `0.8996` — `404.md`
  - [✓] `0.8977` — `uslugi/serwis-membran-pvc.md`
  - [ ] `0.8940` — `realizacje.md`
  - [✓] `0.8920` — `uslugi/serwis-membran-pvc.md`
  - [ ] `0.8912` — `uslugi.md`
  - [✓] `0.8905` — `uslugi/serwis-membran-pvc.md`
  - [✓] `0.8888` — `uslugi/serwis-membran-pvc.md`
  - [ ] `0.8888` — `index.md`
  - [ ] `0.8866` — `uslugi/renowacja-dachu.md`

### Q03 [A] — `linia życia i punkty kotwiczenia na dachu hali`

- **Expected:** `uslugi/systemy-asekuracyjne.md`
- **Latency:** 9.6 ms
- **Top-K:**
  - [✓] `0.9076` — `uslugi/systemy-asekuracyjne.md`
  - [✓] `0.9017` — `uslugi/systemy-asekuracyjne.md`
  - [✓] `0.8917` — `uslugi/systemy-asekuracyjne.md`
  - [✓] `0.8865` — `uslugi/systemy-asekuracyjne.md`
  - [ ] `0.8784` — `realizacje.md`
  - [✓] `0.8780` — `uslugi/systemy-asekuracyjne.md`
  - [✓] `0.8768` — `uslugi/systemy-asekuracyjne.md`
  - [ ] `0.8765` — `uslugi/renowacja-dachu.md`
  - [ ] `0.8752` — `404.md`
  - [✓] `0.8707` — `uslugi/systemy-asekuracyjne.md`

### Q04 [A] — `termomodernizacja dachu przemysłowego`

- **Expected:** `uslugi/termomodernizacja-dachu.md`
- **Latency:** 9.4 ms
- **Top-K:**
  - [✓] `0.9053` — `uslugi/termomodernizacja-dachu.md`
  - [✓] `0.9017` — `uslugi/termomodernizacja-dachu.md`
  - [✓] `0.8988` — `uslugi/termomodernizacja-dachu.md`
  - [✓] `0.8980` — `uslugi/termomodernizacja-dachu.md`
  - [ ] `0.8938` — `index.md`
  - [✓] `0.8916` — `uslugi/termomodernizacja-dachu.md`
  - [✓] `0.8882` — `uslugi/termomodernizacja-dachu.md`
  - [ ] `0.8876` — `index.md`
  - [ ] `0.8855` — `o-nas.md`
  - [ ] `0.8852` — `uslugi.md`

### Q05 [A] — `adres biura i telefon kontaktowy`

- **Expected:** `kontakt.md`
- **Latency:** 33.2 ms
- **Top-K:**
  - [✓] `0.8788` — `kontakt.md`
  - [✓] `0.8758` — `kontakt.md`
  - [✓] `0.8753` — `kontakt.md`
  - [ ] `0.8753` — `polityka-prywatnosci.md`
  - [ ] `0.8662` — `klauzula-informacyjna.md`
  - [ ] `0.8659` — `polityka-prywatnosci.md`
  - [ ] `0.8629` — `404.md`
  - [ ] `0.8611` — `polityka-prywatnosci.md`
  - [ ] `0.8595` — `polityka-prywatnosci.md`
  - [ ] `0.8593` — `klauzula-informacyjna.md`

### Q06 [A] — `polityka prywatności RODO`

- **Expected:** `polityka-prywatnosci.md`, `klauzula-informacyjna.md`
- **Latency:** 8.9 ms
- **Top-K:**
  - [✓] `0.8954` — `polityka-prywatnosci.md`
  - [✓] `0.8936` — `polityka-prywatnosci.md`
  - [✓] `0.8927` — `polityka-prywatnosci.md`
  - [✓] `0.8920` — `polityka-prywatnosci.md`
  - [✓] `0.8916` — `klauzula-informacyjna.md`
  - [✓] `0.8884` — `polityka-prywatnosci.md`
  - [✓] `0.8881` — `klauzula-informacyjna.md`
  - [✓] `0.8807` — `klauzula-informacyjna.md`
  - [✓] `0.8759` — `polityka-prywatnosci.md`
  - [✓] `0.8753` — `polityka-prywatnosci.md`

### Q07 [B] — `gwarancja szczelności 20 lat`

- **Expected:** `uslugi/renowacja-dachu.md`, `index.md`, `uslugi.md`
- **Latency:** 9.1 ms
- **Top-K:**
  - [✓] `0.8761` — `uslugi/renowacja-dachu.md`
  - [✓] `0.8753` — `uslugi/renowacja-dachu.md`
  - [✓] `0.8743` — `uslugi/renowacja-dachu.md`
  - [✓] `0.8716` — `uslugi/renowacja-dachu.md`
  - [✓] `0.8698` — `index.md`
  - [ ] `0.8680` — `o-nas.md`
  - [✓] `0.8659` — `index.md`
  - [ ] `0.8657` — `uslugi/serwis-membran-pvc.md`
  - [✓] `0.8650` — `uslugi/renowacja-dachu.md`
  - [✓] `0.8643` — `index.md`

### Q08 [B] — `dla jakich obiektów pracujecie`

- **Expected:** `o-nas.md`, `uslugi.md`
- **Latency:** 4.4 ms
- **Top-K:**
  - [ ] `0.8581` — `uslugi/serwis-membran-pvc.md`
  - [✓] `0.8567` — `uslugi.md`
  - [ ] `0.8545` — `uslugi/systemy-asekuracyjne.md`
  - [ ] `0.8533` — `uslugi/systemy-asekuracyjne.md`
  - [✓] `0.8531` — `o-nas.md`
  - [✓] `0.8525` — `uslugi.md`
  - [ ] `0.8510` — `kontakt.md`
  - [ ] `0.8509` — `404.md`
  - [ ] `0.8495` — `uslugi/systemy-asekuracyjne.md`
  - [✓] `0.8494` — `o-nas.md`

### Q09 [B] — `ile kosztuje renowacja dachu hali`

- **Expected:** `uslugi/renowacja-dachu.md`
- **Latency:** 8.4 ms
- **Top-K:**
  - [✓] `0.9218` — `uslugi/renowacja-dachu.md`
  - [✓] `0.9154` — `uslugi/renowacja-dachu.md`
  - [✓] `0.8978` — `uslugi/renowacja-dachu.md`
  - [✓] `0.8954` — `uslugi/renowacja-dachu.md`
  - [ ] `0.8925` — `uslugi.md`
  - [✓] `0.8922` — `uslugi/renowacja-dachu.md`
  - [ ] `0.8910` — `o-nas.md`
  - [ ] `0.8906` — `uslugi/termomodernizacja-dachu.md`
  - [✓] `0.8888` — `uslugi/renowacja-dachu.md`
  - [ ] `0.8887` — `o-nas.md`

### Q10 [B] — `zgodność z BHP i przepisami`

- **Expected:** `uslugi/systemy-asekuracyjne.md`
- **Latency:** 8.5 ms
- **Top-K:**
  - [✓] `0.8766` — `uslugi/systemy-asekuracyjne.md`
  - [✓] `0.8684` — `uslugi/systemy-asekuracyjne.md`
  - [✓] `0.8619` — `uslugi/systemy-asekuracyjne.md`
  - [✓] `0.8601` — `uslugi/systemy-asekuracyjne.md`
  - [✓] `0.8590` — `uslugi/systemy-asekuracyjne.md`
  - [✓] `0.8521` — `uslugi/systemy-asekuracyjne.md`
  - [ ] `0.8481` — `uslugi/serwis-membran-pvc.md`
  - [✓] `0.8456` — `uslugi/systemy-asekuracyjne.md`
  - [ ] `0.8432` — `polityka-prywatnosci.md`
  - [✓] `0.8428` — `uslugi/systemy-asekuracyjne.md`

### Q11 [C] — `PN-EN 795`

- **Expected:** `uslugi/systemy-asekuracyjne.md`
- **Latency:** 4.7 ms
- **Top-K:**
  - [✓] `0.8605` — `uslugi/systemy-asekuracyjne.md`
  - [✓] `0.8551` — `uslugi/systemy-asekuracyjne.md`
  - [✓] `0.8527` — `uslugi/systemy-asekuracyjne.md`
  - [✓] `0.8466` — `uslugi/systemy-asekuracyjne.md`
  - [✓] `0.8390` — `uslugi/systemy-asekuracyjne.md`
  - [ ] `0.8336` — `polityka-cookies.md`
  - [ ] `0.8335` — `uslugi.md`
  - [ ] `0.8322` — `uslugi/termomodernizacja-dachu.md`
  - [ ] `0.8318` — `uslugi/serwis-membran-pvc.md`
  - [ ] `0.8315` — `klauzula-informacyjna.md`

### Q12 [C] — `+48 730 004 873`

- **Expected:** `kontakt.md`
- **Latency:** 4.5 ms
- **Top-K:**
  - [✓] `0.9256` — `kontakt.md`
  - [ ] `0.8373` — `404.md`
  - [ ] `0.8356` — `klauzula-informacyjna.md`
  - [ ] `0.8304` — `polityka-prywatnosci.md`
  - [ ] `0.8300` — `klauzula-informacyjna.md`
  - [ ] `0.8297` — `klauzula-informacyjna.md`
  - [ ] `0.8284` — `polityka-prywatnosci.md`
  - [ ] `0.8253` — `polityka-prywatnosci.md`
  - [✓] `0.8048` — `kontakt.md`

### Q13 [C] — `PRO-Leak Control`

- **Expected:** `uslugi/serwis-membran-pvc.md`, `uslugi/systemy-asekuracyjne.md`
- **Latency:** 4.4 ms
- **Top-K:**
  - [✓] `0.8649` — `uslugi/serwis-membran-pvc.md`
  - [✓] `0.8645` — `uslugi/serwis-membran-pvc.md`
  - [✓] `0.8625` — `uslugi/serwis-membran-pvc.md`
  - [✓] `0.8582` — `uslugi/serwis-membran-pvc.md`
  - [✓] `0.8544` — `uslugi/serwis-membran-pvc.md`
  - [✓] `0.8525` — `uslugi/systemy-asekuracyjne.md`
  - [ ] `0.8523` — `uslugi.md`
  - [ ] `0.8446` — `404.md`
  - [ ] `0.8439` — `uslugi.md`
  - [ ] `0.8438` — `uslugi.md`

### Q14 [C] — `100 000 m²`

- **Expected:** `uslugi/serwis-membran-pvc.md`
- **Latency:** 4.3 ms
- **Top-K:**
  - [✓] `1.0000` — `uslugi/serwis-membran-pvc.md`
  - [ ] `0.8473` — `realizacje.md`
  - [ ] `0.8399` — `realizacje.md`
  - [ ] `0.8367` — `uslugi.md`
  - [ ] `0.8360` — `uslugi/termomodernizacja-dachu.md`
  - [ ] `0.8358` — `404.md`
  - [ ] `0.8353` — `o-nas.md`
  - [ ] `0.8349` — `uslugi/termomodernizacja-dachu.md`
  - [ ] `0.8348` — `uslugi/termomodernizacja-dachu.md`
  - [ ] `0.8347` — `uslugi.md`

### Q15 [D] — `przepis na zupę pomidorową`

- **Expected:** _(nonsense — score only)_
- **Latency:** 4.5 ms
- **Top-K:**
  - [ ] `0.8205` — `polityka-prywatnosci.md`
  - [ ] `0.8180` — `polityka-prywatnosci.md`
  - [ ] `0.8179` — `polityka-cookies.md`
  - [ ] `0.8171` — `404.md`
  - [ ] `0.8163` — `klauzula-informacyjna.md`
  - [ ] `0.8160` — `404.md`
  - [ ] `0.8159` — `polityka-cookies.md`
  - [ ] `0.8159` — `polityka-prywatnosci.md`
  - [ ] `0.8143` — `polityka-cookies.md`
  - [ ] `0.8139` — `uslugi/serwis-membran-pvc.md`

### Q16 [D] — `jakie akcje kupić w 2026 roku`

- **Expected:** _(nonsense — score only)_
- **Latency:** 8.5 ms
- **Top-K:**
  - [ ] `0.8404` — `uslugi/renowacja-dachu.md`
  - [ ] `0.8390` — `uslugi/termomodernizacja-dachu.md`
  - [ ] `0.8383` — `uslugi/termomodernizacja-dachu.md`
  - [ ] `0.8376` — `uslugi/serwis-membran-pvc.md`
  - [ ] `0.8376` — `404.md`
  - [ ] `0.8360` — `uslugi/systemy-asekuracyjne.md`
  - [ ] `0.8342` — `uslugi/termomodernizacja-dachu.md`
  - [ ] `0.8328` — `uslugi/termomodernizacja-dachu.md`
  - [ ] `0.8326` — `realizacje.md`
  - [ ] `0.8325` — `uslugi/termomodernizacja-dachu.md`

### Q17 [D] — `quantum entanglement explained`

- **Expected:** _(nonsense — score only)_
- **Latency:** 4.5 ms
- **Top-K:**
  - [ ] `0.7893` — `klauzula-informacyjna.md`
  - [ ] `0.7833` — `polityka-prywatnosci.md`
  - [ ] `0.7830` — `polityka-prywatnosci.md`
  - [ ] `0.7817` — `404.md`
  - [ ] `0.7811` — `polityka-cookies.md`
  - [ ] `0.7810` — `klauzula-informacyjna.md`
  - [ ] `0.7807` — `index.md`
  - [ ] `0.7800` — `kontakt.md`
  - [ ] `0.7790` — `index.md`
  - [ ] `0.7767` — `polityka-prywatnosci.md`

### Q18 [E] — `dach`

- **Expected:** `index.md`, `uslugi.md`, `uslugi/renowacja-dachu.md`, `uslugi/termomodernizacja-dachu.md`, `uslugi/serwis-membran-pvc.md`, `uslugi/systemy-asekuracyjne.md`
- **Latency:** 4.3 ms
- **Top-K:**
  - [✓] `1.0000` — `uslugi/serwis-membran-pvc.md`
  - [✓] `0.8963` — `uslugi.md`
  - [ ] `0.8393` — `realizacje.md`
  - [ ] `0.8357` — `kontakt.md`
  - [✓] `0.8336` — `uslugi/renowacja-dachu.md`
  - [ ] `0.8334` — `404.md`
  - [ ] `0.8332` — `kontakt.md`
  - [✓] `0.8306` — `uslugi/termomodernizacja-dachu.md`
  - [✓] `0.8304` — `uslugi/termomodernizacja-dachu.md`
  - [✓] `0.7289` — `index.md`

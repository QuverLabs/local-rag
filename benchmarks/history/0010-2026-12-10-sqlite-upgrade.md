# Benchmark 0010 — sqlite-upgrade

- **Run date:** 2026-12-10 22:33:19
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
| A | 6 | 83% | 100% | 0.917 | 0.9181 |
| B | 4 | 100% | 100% | 1.000 | 0.8956 |
| C | 4 | 100% | 100% | 1.000 | 0.8954 |
| D | 3 | 0% | 0% | 0.000 | 0.8237 |
| E | 1 | 100% | 100% | 1.000 | 1.0000 |

**Discrimination gap (A vs. D, avg top-1):** `+0.0944`\
_Higher is better — it means nonsense queries score noticeably lower than on-topic ones, letting a threshold filter them._

## Per-query detail

### Q01 [A] — `renowacja dachu bez zrywania starego pokrycia`

- **Expected:** `uslugi/renowacja-dachu.md`
- **Latency:** 13.2 ms
- **Top-K:**
  - [ ] `1.0000` — `404.md`
  - [✓] `0.9042` — `uslugi/renowacja-dachu.md`
  - [✓] `0.8991` — `uslugi/renowacja-dachu.md`
  - [ ] `0.8971` — `index.md`
  - [ ] `0.8939` — `uslugi.md`
  - [ ] `0.8932` — `index.md`
  - [ ] `0.8931` — `o-nas.md`
  - [✓] `0.8925` — `uslugi/renowacja-dachu.md`
  - [ ] `0.8917` — `o-nas.md`
  - [ ] `0.8620` — `404.md`

### Q02 [A] — `detekcja przecieków na dachu z membraną`

- **Expected:** `uslugi/serwis-membran-pvc.md`
- **Latency:** 10.2 ms
- **Top-K:**
  - [✓] `0.9050` — `uslugi/serwis-membran-pvc.md`
  - [✓] `0.9026` — `uslugi/serwis-membran-pvc.md`
  - [ ] `0.9007` — `404.md`
  - [✓] `0.8976` — `uslugi/serwis-membran-pvc.md`
  - [ ] `0.8956` — `o-nas.md`
  - [ ] `0.8947` — `realizacje.md`
  - [ ] `0.8938` — `realizacje.md`
  - [✓] `0.8934` — `uslugi/serwis-membran-pvc.md`
  - [ ] `0.8916` — `index.md`
  - [✓] `0.8906` — `uslugi/serwis-membran-pvc.md`

### Q03 [A] — `linia życia i punkty kotwiczenia na dachu hali`

- **Expected:** `uslugi/systemy-asekuracyjne.md`
- **Latency:** 9.8 ms
- **Top-K:**
  - [✓] `0.9076` — `uslugi/systemy-asekuracyjne.md`
  - [✓] `0.9015` — `uslugi/systemy-asekuracyjne.md`
  - [✓] `0.8884` — `uslugi/systemy-asekuracyjne.md`
  - [ ] `0.8848` — `realizacje.md`
  - [✓] `0.8834` — `uslugi/systemy-asekuracyjne.md`
  - [✓] `0.8834` — `uslugi/systemy-asekuracyjne.md`
  - [✓] `0.8814` — `uslugi/systemy-asekuracyjne.md`
  - [ ] `0.8813` — `uslugi.md`
  - [✓] `0.8809` — `uslugi/systemy-asekuracyjne.md`
  - [ ] `0.8805` — `uslugi/serwis-membran-pvc.md`

### Q04 [A] — `termomodernizacja dachu przemysłowego`

- **Expected:** `uslugi/termomodernizacja-dachu.md`
- **Latency:** 6.8 ms
- **Top-K:**
  - [✓] `0.9094` — `uslugi/termomodernizacja-dachu.md`
  - [✓] `0.9063` — `uslugi/termomodernizacja-dachu.md`
  - [✓] `0.8979` — `uslugi/termomodernizacja-dachu.md`
  - [ ] `0.8953` — `uslugi.md`
  - [ ] `0.8947` — `index.md`
  - [✓] `0.8943` — `uslugi/termomodernizacja-dachu.md`
  - [ ] `0.8924` — `uslugi/renowacja-dachu.md`
  - [ ] `0.8916` — `index.md`
  - [ ] `0.8913` — `uslugi.md`
  - [✓] `0.8900` — `uslugi/termomodernizacja-dachu.md`

### Q05 [A] — `adres biura i telefon kontaktowy`

- **Expected:** `kontakt.md`
- **Latency:** 6.2 ms
- **Top-K:**
  - [✓] `0.8902` — `kontakt.md`
  - [✓] `0.8803` — `kontakt.md`
  - [ ] `0.8790` — `polityka-prywatnosci.md`
  - [✓] `0.8767` — `kontakt.md`
  - [✓] `0.8752` — `kontakt.md`
  - [ ] `0.8747` — `polityka-prywatnosci.md`
  - [ ] `0.8747` — `polityka-prywatnosci.md`
  - [✓] `0.8741` — `kontakt.md`
  - [✓] `0.8710` — `kontakt.md`
  - [✓] `0.8686` — `kontakt.md`

### Q06 [A] — `polityka prywatności RODO`

- **Expected:** `polityka-prywatnosci.md`, `klauzula-informacyjna.md`
- **Latency:** 6.8 ms
- **Top-K:**
  - [✓] `0.8968` — `polityka-prywatnosci.md`
  - [✓] `0.8937` — `klauzula-informacyjna.md`
  - [✓] `0.8920` — `klauzula-informacyjna.md`
  - [✓] `0.8915` — `polityka-prywatnosci.md`
  - [✓] `0.8911` — `polityka-prywatnosci.md`
  - [✓] `0.8887` — `klauzula-informacyjna.md`
  - [✓] `0.8885` — `polityka-prywatnosci.md`
  - [✓] `0.8873` — `polityka-prywatnosci.md`
  - [✓] `0.8803` — `polityka-prywatnosci.md`
  - [✓] `0.8800` — `polityka-prywatnosci.md`

### Q07 [B] — `gwarancja szczelności 20 lat`

- **Expected:** `uslugi/renowacja-dachu.md`, `index.md`, `uslugi.md`
- **Latency:** 6.4 ms
- **Top-K:**
  - [✓] `0.9025` — `index.md`
  - [✓] `0.8864` — `uslugi/renowacja-dachu.md`
  - [✓] `0.8848` — `index.md`
  - [✓] `0.8843` — `index.md`
  - [✓] `0.8843` — `index.md`
  - [✓] `0.8831` — `uslugi.md`
  - [✓] `0.8805` — `uslugi/renowacja-dachu.md`
  - [✓] `0.8805` — `index.md`
  - [✓] `0.8795` — `index.md`
  - [✓] `0.8791` — `uslugi/renowacja-dachu.md`

### Q08 [B] — `dla jakich obiektów pracujecie`

- **Expected:** `o-nas.md`, `uslugi.md`
- **Latency:** 5.9 ms
- **Top-K:**
  - [✓] `0.8852` — `uslugi.md`
  - [✓] `0.8809` — `uslugi.md`
  - [✓] `0.8776` — `uslugi.md`
  - [✓] `0.8761` — `o-nas.md`
  - [ ] `0.8715` — `uslugi/serwis-membran-pvc.md`
  - [✓] `0.8706` — `uslugi.md`
  - [✓] `0.8703` — `o-nas.md`
  - [ ] `0.8681` — `uslugi/serwis-membran-pvc.md`
  - [ ] `0.8662` — `uslugi/termomodernizacja-dachu.md`
  - [✓] `0.8660` — `o-nas.md`

### Q09 [B] — `ile kosztuje renowacja dachu hali`

- **Expected:** `uslugi/renowacja-dachu.md`
- **Latency:** 7.7 ms
- **Top-K:**
  - [✓] `0.9218` — `uslugi/renowacja-dachu.md`
  - [✓] `0.9163` — `uslugi/renowacja-dachu.md`
  - [✓] `0.8990` — `uslugi/renowacja-dachu.md`
  - [✓] `0.8982` — `uslugi/renowacja-dachu.md`
  - [ ] `0.8947` — `o-nas.md`
  - [ ] `0.8945` — `uslugi.md`
  - [ ] `0.8945` — `index.md`
  - [ ] `0.8944` — `404.md`
  - [ ] `0.8933` — `uslugi.md`
  - [✓] `0.8933` — `uslugi/renowacja-dachu.md`

### Q10 [B] — `zgodność z BHP i przepisami`

- **Expected:** `uslugi/systemy-asekuracyjne.md`
- **Latency:** 7.1 ms
- **Top-K:**
  - [✓] `0.8729` — `uslugi/systemy-asekuracyjne.md`
  - [✓] `0.8686` — `uslugi/systemy-asekuracyjne.md`
  - [✓] `0.8679` — `uslugi/systemy-asekuracyjne.md`
  - [✓] `0.8642` — `uslugi/systemy-asekuracyjne.md`
  - [✓] `0.8631` — `uslugi/systemy-asekuracyjne.md`
  - [✓] `0.8629` — `uslugi/systemy-asekuracyjne.md`
  - [✓] `0.8625` — `uslugi/systemy-asekuracyjne.md`
  - [✓] `0.8614` — `uslugi/systemy-asekuracyjne.md`
  - [✓] `0.8598` — `uslugi/systemy-asekuracyjne.md`
  - [ ] `0.8552` — `uslugi/serwis-membran-pvc.md`

### Q11 [C] — `PN-EN 795`

- **Expected:** `uslugi/systemy-asekuracyjne.md`
- **Latency:** 5.8 ms
- **Top-K:**
  - [✓] `0.8688` — `uslugi/systemy-asekuracyjne.md`
  - [✓] `0.8531` — `uslugi/systemy-asekuracyjne.md`
  - [✓] `0.8525` — `uslugi/systemy-asekuracyjne.md`
  - [✓] `0.8466` — `uslugi/systemy-asekuracyjne.md`
  - [✓] `0.8428` — `uslugi/systemy-asekuracyjne.md`
  - [ ] `0.8426` — `index.md`
  - [ ] `0.8390` — `index.md`
  - [ ] `0.8385` — `index.md`
  - [ ] `0.8378` — `index.md`
  - [ ] `0.8370` — `index.md`

### Q12 [C] — `+48 730 004 873`

- **Expected:** `kontakt.md`
- **Latency:** 5.9 ms
- **Top-K:**
  - [✓] `0.9244` — `kontakt.md`
  - [ ] `0.8361` — `404.md`
  - [ ] `0.8351` — `klauzula-informacyjna.md`
  - [ ] `0.8333` — `polityka-prywatnosci.md`
  - [✓] `0.8329` — `kontakt.md`
  - [ ] `0.8312` — `polityka-prywatnosci.md`
  - [✓] `0.7570` — `kontakt.md`
  - [✓] `0.6876` — `kontakt.md`
  - [✓] `0.6868` — `kontakt.md`
  - [✓] `0.6780` — `kontakt.md`

### Q13 [C] — `PRO-Leak Control`

- **Expected:** `uslugi/serwis-membran-pvc.md`, `uslugi/systemy-asekuracyjne.md`
- **Latency:** 5.9 ms
- **Top-K:**
  - [✓] `0.8669` — `uslugi/serwis-membran-pvc.md`
  - [✓] `0.8631` — `uslugi/serwis-membran-pvc.md`
  - [✓] `0.8630` — `uslugi/serwis-membran-pvc.md`
  - [✓] `0.8629` — `uslugi/serwis-membran-pvc.md`
  - [ ] `0.8628` — `uslugi.md`
  - [✓] `0.8616` — `uslugi/serwis-membran-pvc.md`
  - [✓] `0.8604` — `uslugi/serwis-membran-pvc.md`
  - [✓] `0.8587` — `uslugi/serwis-membran-pvc.md`
  - [ ] `0.8579` — `uslugi.md`
  - [✓] `0.8548` — `uslugi/systemy-asekuracyjne.md`

### Q14 [C] — `100 000 m²`

- **Expected:** `uslugi/serwis-membran-pvc.md`
- **Latency:** 5.4 ms
- **Top-K:**
  - [✓] `0.9213` — `uslugi/serwis-membran-pvc.md`
  - [ ] `0.8553` — `uslugi.md`
  - [ ] `0.8481` — `realizacje.md`
  - [ ] `0.8454` — `uslugi.md`
  - [ ] `0.8449` — `o-nas.md`
  - [ ] `0.8435` — `realizacje.md`
  - [ ] `0.8433` — `uslugi.md`
  - [ ] `0.8396` — `uslugi.md`
  - [ ] `0.8393` — `index.md`
  - [✓] `0.4232` — `uslugi/serwis-membran-pvc.md`

### Q15 [D] — `przepis na zupę pomidorową`

- **Expected:** _(nonsense — score only)_
- **Latency:** 5.6 ms
- **Top-K:**
  - [ ] `0.8278` — `polityka-prywatnosci.md`
  - [ ] `0.8269` — `polityka-prywatnosci.md`
  - [ ] `0.8262` — `polityka-prywatnosci.md`
  - [ ] `0.8203` — `index.md`
  - [ ] `0.8196` — `klauzula-informacyjna.md`
  - [ ] `0.8195` — `kontakt.md`
  - [ ] `0.8194` — `polityka-prywatnosci.md`
  - [ ] `0.8193` — `404.md`
  - [ ] `0.8189` — `index.md`
  - [ ] `0.8188` — `uslugi/serwis-membran-pvc.md`

### Q16 [D] — `jakie akcje kupić w 2026 roku`

- **Expected:** _(nonsense — score only)_
- **Latency:** 7.2 ms
- **Top-K:**
  - [ ] `0.8496` — `uslugi/termomodernizacja-dachu.md`
  - [ ] `0.8493` — `uslugi/termomodernizacja-dachu.md`
  - [ ] `0.8464` — `index.md`
  - [ ] `0.8458` — `uslugi/termomodernizacja-dachu.md`
  - [ ] `0.8444` — `uslugi/termomodernizacja-dachu.md`
  - [ ] `0.8442` — `uslugi.md`
  - [ ] `0.8442` — `index.md`
  - [ ] `0.8438` — `index.md`
  - [ ] `0.8419` — `uslugi/renowacja-dachu.md`
  - [ ] `0.8406` — `uslugi/termomodernizacja-dachu.md`

### Q17 [D] — `quantum entanglement explained`

- **Expected:** _(nonsense — score only)_
- **Latency:** 5.9 ms
- **Top-K:**
  - [ ] `0.7938` — `kontakt.md`
  - [ ] `0.7897` — `klauzula-informacyjna.md`
  - [ ] `0.7892` — `index.md`
  - [ ] `0.7888` — `polityka-prywatnosci.md`
  - [ ] `0.7876` — `index.md`
  - [ ] `0.7874` — `polityka-prywatnosci.md`
  - [ ] `0.7870` — `uslugi/renowacja-dachu.md`
  - [ ] `0.7864` — `index.md`
  - [ ] `0.7855` — `klauzula-informacyjna.md`
  - [ ] `0.7845` — `index.md`

### Q18 [E] — `dach`

- **Expected:** `index.md`, `uslugi.md`, `uslugi/renowacja-dachu.md`, `uslugi/termomodernizacja-dachu.md`, `uslugi/serwis-membran-pvc.md`, `uslugi/systemy-asekuracyjne.md`
- **Latency:** 3.6 ms
- **Top-K:**
  - [✓] `1.0000` — `uslugi/serwis-membran-pvc.md`
  - [✓] `0.8429` — `index.md`
  - [✓] `0.8394` — `index.md`
  - [✓] `0.8387` — `uslugi.md`
  - [✓] `0.8383` — `index.md`
  - [ ] `0.8360` — `o-nas.md`
  - [✓] `0.8354` — `uslugi/renowacja-dachu.md`
  - [✓] `0.8348` — `index.md`
  - [ ] `0.8343` — `kontakt.md`
  - [✓] `0.8343` — `index.md`

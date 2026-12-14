---
km_attuale: 12000
km_attuale_data: 2026-12-14
km_gomme_t32: 6700
stato_rodaggio: completato
mappatura_attiva: Rain
ultimo_cambio_olio_km: 5407
ultimo_cambio_olio_data: 2026-06-05
---

# KTM 890 Duke 2021 — Dashboard

> Ritirata: 2026-05-29 · Colorazione: Nera · Da: Amico (Biella)

---

## Stato Attuale

| Parametro | Valore |
|-----------|--------|
| Chilometraggio moto | **~12.000 km** (aggiornato 2026-12-14, valore indicativo — confermare da odometro) |
| Gomme montate | Bridgestone T32 (dal 29/05/2026) |
| Km sulle T32 | **~6.700 km** — controllare usura (vedi sotto) |
| Rodaggio T32 | ✅ Completato |
| Mappatura attiva | Rain |
| Ultimo cambio olio+filtro | 2026-06-05 (DIY) @ 5.407 km |
| Prossimo cambio olio | ⚠️ **SUPERATO** — era previsto a ~10.400 km (piano personale ogni 5.000 km). Intervallo ufficiale KTM: 15.000 km / 12 mesi |
| ⚠️ Open issue | Vite filtro spezzata dentro — da estrarre |
| ⚠️ Open issue | Spia ASSISTENZA attiva — **reset dal cruscotto** (Settings evidenziato + ▲▼ 5 s) |
| Pressione ant. | 2,5 bar (verificare!) |
| Pressione post. | 2,9 bar (verificare!) |

---

## Checklist Immediata

- [ ] Fotografare libretto di manutenzione dell'amico
- [ ] Verificare pressione gomme (fredde, mattina — ant 2,5 / post 2,9 bar)
- [ ] Acquistare vite DB killer per scarico Arrow
- [ ] Installare KTM MY RIDE sul telefono
- [ ] Montare scarico Arrow (quando arriva la vite) — [[05 - Accessori/Montaggio Scarico Arrow]]
- [ ] **Acquistare estrattore viti spezzate** per vite filtro olio rotta
- [ ] **Resettare spia ASSISTENZA dal cruscotto** (gratis, senza cavo) — Opzione 0 in [[04 - Diagnostica/Reset Spia Assistenza KTM 890]]
- [ ] Monitorare zona filtro olio per eventuali trasudazioni nelle prossime uscite
- [ ] **Cambio olio + filtro** — piano personale superato (~12.000 km vs ~10.400 previsti)
- [ ] **Controllare profondità battistrada T32** (~6.700 km; TWI 1,6 mm) — soprattutto la posteriore
- [ ] **Controllare catena** (gioco 20-25 mm, lubrificazione) e pastiglie freno

---

## Rodaggio Bridgestone T32

```
[━━━━━━━━━━━━━━━━━━━━] 200/200 km (100%) — completato
```

| Soglia | Stato | Azione |
|--------|-------|--------|
| 0-100 km | ✅ Completato | — |
| 100-200 km | ✅ Completato | — |
| 200+ km | ✅ A regime | Gomme a regime, Sport mode libero |

---

## Uscite Recenti

```dataview
TABLE date as "Data", km as "Km", route as "Percorso", mappatura as "Mappatura", rating as "Voto"
FROM "03 - Uscite"
WHERE file.name != "Template Uscita"
SORT date DESC
LIMIT 10
```

---

## Prossima Manutenzione

```dataview
TABLE tipo as "Intervento", km_previsti as "Km previsti", data_prevista as "Data stimata"
FROM "02 - Manutenzione"
WHERE prossimo_intervento = true
SORT km_previsti ASC
```

---

## Statistiche Gomme Attuali (T32)

| Parametro | Valore |
|-----------|--------|
| Marca/Modello | Bridgestone Battlax T32 |
| Data montaggio | 29/05/2026 |
| Km al montaggio | ~5.300 (stima: odometro 5.407 il 2026-06-05) |
| Km percorsi | **~6.700** (al 2026-12-14) |
| Usura stimata | ~65% (su durata media 10.000 km) — verificare il battistrada |
| Durata stimata | 8.000-12.000 km |
| Sostituzione prevista | ~13.500-17.500 km |

---

## Link Rapidi

| Sezione | Link |
|---------|------|
| 🎯 Vision & Roadmap | [[00 - Vision e Roadmap]] |
| Scheda tecnica | [[01 - Moto/Scheda Tecnica]] |
| Mappature | [[01 - Moto/Mappature e Riding Modes]] |
| Gomme | [[02 - Manutenzione/Gomme]] |
| Tagliandi | [[02 - Manutenzione/Storico Tagliandi]] |
| Accessori | [[05 - Accessori/Accessori]] |
| OBD2 / Diagnostica | [[04 - Diagnostica/OBD2 Setup KTM]] |
| 🚀 Cockpit (FASE 0 attiva) | [[04 - Diagnostica/Roadmap Zero-Cost]] |
| 🔍 Fase A: UDS + A2 detection | [[04 - Diagnostica/Fase A - UDS Read-Only]] |
| 🧬 Reverse engineering ECU (errori, assistenza, mappa) | [[04 - Diagnostica/Reverse Engineering ECU]] |
| Acquisti hardware | [[04 - Diagnostica/Lista Acquisti Diagnostica]] |
| Tracking GPS | [[06 - App & Integrazioni/Tracking GPS]] |
| Nuova uscita | [[Templates/Uscita Template]] |

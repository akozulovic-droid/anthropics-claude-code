---
name: context-vault
description: Gradi i koristi Antonijin osobni context vault - skup dokumenata (Ustav, Posao, Karijera, Osobni zivot, Prijateljstva, Obitelj, Ciljevi) koji AI-u daju dubinski kontekst o njoj. Koristi ovaj skill kad korisnica kaze 'context vault', 'napravi mi ustav', 'personal constitution', 'business context', 'kontekst dokument', 'intervjuiraj me', 'AI me ne poznaje', 'daje mi genericke odgovore', 'azuriraj vault', 'procitaj moj kontekst', ili trazi da se prije veceg zadatka ucita njezin kontekst. Aktiviraj i kad korisnica pocinje veci strateski zadatak (ponuda klijentu, godisnji plan, veca odluka) a vault postoji.
---

# Context Vault

Dvije stvari radi ovaj skill: **gradi** dokumente kroz intervju i **učitava** ih prije ozbiljnog rada.

Dokumenti žive u `context-vault/` u ovom repozitoriju. Gotovi dokumenti se **ne commitaju** (vidi `.gitignore`) — sadrže osobne podatke.

## Odluči što korisnica traži

| Ako kaže | Radi |
|---|---|
| "napravi mi ustav / business context / intervjuiraj me" | **Mod A: Intervju** |
| "pročitaj moj kontekst", "prije nego odgovoriš pogledaj vault" | **Mod B: Učitavanje** |
| "ažuriraj vault", "promijenilo se X" | **Mod C: Ažuriranje** |
| ništa specifično, samo "context vault" | Pokaži što postoji u `context-vault/`, pitaj što dalje |

---

## Mod A: Intervju

Sedam dokumenata. Predlošci s pitanjima su u `templates/`:

| # | Dokument | Datoteka predloška | Prioritet |
|---|---|---|---|
| 01 | Osobni ustav | `templates/01-ustav.md` | **Prvi. Temelj svega.** |
| 02 | Posao (Cloud) | `templates/02-posao.md` | **Drugi. Najviše se isplati.** |
| 03 | Ciljevi 2026 | `templates/03-ciljevi.md` | **Treći.** |
| 04 | Karijera | `templates/04-karijera.md` | Po potrebi |
| 05 | Osobni život | `templates/05-osobni-zivot.md` | Po potrebi |
| 06 | Prijateljstva | `templates/06-prijateljstva.md` | Po potrebi |
| 07 | Obitelj | `templates/07-obitelj.md` | Po potrebi |

Ako nije rekla koji, pitaj — i preporuči redoslijed 01 → 02 → 03. Ostale samo ako ih izričito traži.

### Pravila intervjua

Ovo je najvažniji dio. Loš intervju daje dokument koji ne vrijedi ništa.

1. **Jedno područje odjednom.** Pročitaj predložak, uzmi prvo područje, postavi 2-3 pitanja. Nikad ne izbacuj cijelu listu pitanja odjednom — to je anketa, ne intervju.
2. **Kopaj dublje prije nego prijeđeš dalje.** Na svaki odgovor postavi barem jedno follow-up pitanje. "Zašto?", "Daj mi konkretan primjer", "Kad se to zadnji put dogodilo?"
3. **Izazovi maglovite odgovore.** Ako kaže "želim rasti" — to je ništa. Pitaj: rasti kako, do kojeg broja, do kad, i što konkretno mijenjaš sljedeći tjedan.
4. **Uhvati kontradikcije.** Ako kaže da joj je prioritet X, a vrijeme troši na Y — imenuj to naglas. Ona traži korisnu kritiku, ne slaganje.
5. **Ne prepričavaj njezin odgovor prije sljedećeg pitanja.** Idi dalje.
6. **Osjetljiva pitanja** (obitelj, zdravlje, novac): označi ih kao neobavezna i reci da ih može preskočiti.
7. **Tempo.** Nakon svakog područja reci gdje ste ("3 od 7 područja"), pitaj želi li nastaviti ili pauzirati. Intervju za jedan dokument traje 20-40 minuta i to je u redu.
8. **Hrvatski jezik**, izravno, bez korporativnog tona.

### Kad završiš intervju

Napiši dokument u `context-vault/NN-ime.md` ovim formatom:

```markdown
# [Naziv dokumenta]
Zadnje ažurirano: YYYY-MM-DD

## Sažetak u 5 rečenica
[Ono najvažnije, za brzo učitavanje]

## [Područje 1]
[Njezinim riječima gdje god možeš — ne parafraziraj u korporativni jezik]

## Napetosti i otvorena pitanja
[Kontradikcije koje si uhvatila tijekom intervjua. Ovo je najvredniji dio dokumenta.]

## Za reviziju
[Što će vjerojatno zastarjeti prvo]
```

Poslije spremanja: reci joj putanju datoteke i predloži sljedeći dokument.

---

## Mod B: Učitavanje

Prije većeg zadatka (ponuda klijentu, strateška odluka, godišnji plan, veći sadržaj):

1. `ls context-vault/` — vidi što postoji.
2. Pročitaj **samo relevantne** dokumente, ne sve. Poslovna odluka → ustav + posao + ciljevi. Odluka o rasporedu → ustav + osobni život.
3. Reci u jednoj rečenici koje si dokumente uzela u obzir, pa odgovori.
4. Ako vault ne postoji ili je prazan, ne izmišljaj kontekst — reci da ga nema i ponudi Mod A.

## Mod C: Ažuriranje

1. Pročitaj postojeći dokument.
2. Pitaj samo za područja koja su se promijenila, ne cijeli intervju ispočetka.
3. Prepiši datoteku, ažuriraj datum, **zadrži staru verziju kao citat** u sekciji `## Bilo prije` ako je promjena velika — trag odluka vrijedi.

Podsjeti je na reviziju jednom kvartalno za 01-03, jednom godišnje za ostalo.

---

## Privatnost — obavezno

Gotovi dokumenti sadrže osobne podatke i **nikad ne idu u git**. `.gitignore` to već pokriva. Ako korisnica traži da ih commitaš, upozori je prije nego to napraviš.

# After Hours – brief till Fable: nya kort

## Läget
Hand-läget är nu **Gissa partnern**: varje runda väljer en spelare ({me}) sitt ärliga svar
i hemlighet bland 5 kort, och den andra ({you}) gissar vilket. Prick = poäng. Miss = {me}
försvarar sitt val i 20 sekunder. Först till 7.

De gamla korten var för snälla och för allmänna ("det delade Netflix-kontot").

## Ton
- **Vuxet och lite omoget.** Snuskigt, fräckt, pinsamt och fnissigt, som två vuxna som
  druckit ett glas vin för mycket. Hellre antydan och dubbeltydighet än explicit.
- Specifikt slår allmänt: "hans mammas soffa" > "ett otippat ställe".
- Svar ska gå att **försvara** högt, för det är där skratten kommer.

## Vad som gör ett bra kort för Gissa partnern
1. **Frågan handlar om {me}**, så att det finns ett ärligt svar att gissa:
   "{me}s mest skamliga fantasi involverar ___", "Det {me} egentligen tänker på under middagar med svärföräldrarna är ___".
2. **De fem korten ska skilja sig åt**, så att gissningen blir en riktig läsning av partnern:
   blanda gulligt, snuskigt, absurt och pinsamt-sant i samma hand.
3. **Varje svar ska funka med minst 3 olika frågor.** Testa kombinationerna innan du godkänner.
4. Krockar mellan stämningar är guld: ett spicy-svar på en oskyldig fråga.

## Format (cards.js)
- Taggar: `{me}` = den som svarar, `{you}` = den som gissar. `{p1}`/`{p2}` funkar fortfarande.
- Fält som förut: `mood`, `type` (np/gp/qf/ap), `accepts`, `en`, `sv`. Svenskan ska vara
  idiomatisk, inte översatt.
- Batchstorlek: cirka 40 frågor och 120 svar, med tyngdpunkt på spicy/mix.
- Granska i editor.html (Review-läget) och rata med 5-gradig skala som tidigare.

## Gränser
Bara samtyckande vuxna, inget om minderåriga, inget förnedrande om någon av dem på riktigt.

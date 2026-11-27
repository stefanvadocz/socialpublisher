# Zdroje a ich váha

Ranná úloha hodnotí každú tému podľa váhy zdroja.

**Hlavný zoznam je na stránke, v sekcii Zdroje.** Tam sa zdroje pridávajú, menia sa im váha a trh,
dajú sa vypnúť alebo zmazať, a ranná úloha si zoznam načíta každé ráno. Tento súbor je záložný zoznam
(použije sa, ak by sa zoznam zo stránky nedal načítať) a počiatočný stav, ktorý bol na stránku nahraný 27. 11. 2026.
Subdoména môže mať inú váhu ako hlavná doména: platí najdlhšia zhoda (`strategie.hnonline.sk` B, `hnonline.sk` A).

## Váha A (1,0): popredné médiá

- **SK:** sme.sk, dennikn.sk, aktuality.sk, hnonline.sk, trend.sk (vrátane medialne.trend.sk), tasr.sk, pravda.sk
- **CZ:** seznamzpravy.cz, hn.cz, irozhlas.cz, ct24.ceskatelevize.cz, denikn.cz, novinky.cz
- **Svet:** prweek.com, provokemedia.com, reuters.com, ft.com, bloomberg.com, theguardian.com, wsj.com

## Váha B (0,7): odborné a marketingové médiá

- **SK:** strategie.hnonline.sk, forbes.sk, startitup.sk, touchit.sk (redakčné články)
- **CZ:** mediaguru.cz, mam.cz, mediar.cz, e15.cz, forbes.cz
- **Svet:** prdaily.com (Ragan), prnews.com, prmoment.com, adweek.com, thedrum.com, campaignlive.com, marketingweek.com, holmesreport.com

## Váha C (0,4): ostatné

Tlačové servisy (brandit.touchit.sk, prnewswire.com, businesswire.com), blogy agentúr, firemné weby.
Téma z takého zdroja sa môže dostať do výberu, ak je mimoriadne relevantná, no prehráva s rovnakou témou z A/B zdroja.

## Vzorec skóre (0–100)

```
skóre = 50 × váha zdroja (A 1,0 · B 0,7 · C 0,4)
      + 25 × relevancia pre NEOPUBLIC (0–1: PR, krízová komunikácia, reputácia, médiá, kampane)
      + 15 × čerstvosť (dnes 1,0; každý deň dozadu −0,1; staršie ako 7 dní sa nevyberajú)
      + 10 × blízkosť trhu (SK 1,0 · CZ 0,8 · svet 0,4)
```

## Čo nevyberať

- Témy, ktoré sú primárne straníckou politikou alebo tragédiou bez komunikačného ponaučenia.
- Kauzy, v ktorých by sa NEOPUBLIC mohla javiť ako strana sporu.
- Tlačové správy konkurenčných agentúr bez širšieho ponaučenia.
- Témy, ktoré už boli navrhnuté za posledných 14 dní.

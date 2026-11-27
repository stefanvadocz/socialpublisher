# Ranné návrhy NEOPUBLIC

Každé ráno 5 návrhov PR príspevkov pre Facebook stránku a Instagram NEOPUBLIC.
Témy pochádzajú zo slovenských, českých a svetových médií a sú zoradené podľa váhy zdroja.
Texty sú po slovensky, v písacom štýle Stefana Vadocza. Návrhy sa upravujú, schvaľujú a kopírujú
na schvaľovacej stránke; nič sa neinštaluje.

**Schvaľovacia stránka:** https://claude.ai/artifact/4DH1n2Gpohfs5LiSrB8mzU
(súkromná; kolegom ju treba zdieľať cez menu Share, na schvaľovanie s úrovňou Contributor alebo vyššou)

## Ako to funguje

1. **Ranná úloha** (naplánovaná úloha v Claude, denne o 6:43 Europe/Bratislava) načíta zoznam zdrojov
   zo stránky, prehľadá web za posledných 7 dní, ohodnotí témy a zapíše 5 návrhov na stránku.
   Zadanie úlohy: [`routine/ranne-navrhy.md`](routine/ranne-navrhy.md).
2. **Stránka, sekcia Návrhy:** pri každom návrhu je téma, zdroj, skóre, váha zdroja a trh, text príspevku
   (upraviteľný), hashtagy a návrh obrázka s odkazmi na hľadanie fotky na Unsplash a Pexels.
   Tlačidlá: *Schváliť*, *Zamietnuť*, *Prepísať s AI* (s vlastným pokynom), *Kopírovať text*,
   *Označiť ako publikované*. Úpravy sa ukladajú automaticky.
3. **Stránka, sekcia Zdroje:** pridanie zdroja (doména, názov, váha A/B/C, trh SK/CZ/svet), zmena váhy
   a trhu, vypnutie a zmazanie. Ranná úloha si zoznam načíta každé ráno.
4. **Tlačidlo „Pripraviť dnešné návrhy"** sa zobrazí, keď dnešné návrhy ešte nie sú (napríklad ak ranná úloha
   nezbehla). Stránka vtedy urobí rovnaký postup sama, s Claude a konektorom Exa toho, kto ju otvoril:
   prehľadá aktívne zdroje, témy ohodnotí vzorcom nižšie a uloží 5 návrhov. Trvá to 1 až 3 minúty.
5. **Publikovanie** je zatiaľ ručné: schválený text sa skopíruje tlačidlom a vloží na Facebook a Instagram.

## Skóre

```
skóre = 50 × váha zdroja (A 1,0 · B 0,7 · C 0,4)
      + 25 × relevancia pre NEOPUBLIC (0–1)
      + 15 × čerstvosť (dnes 1,0; −0,1 za každý deň)
      + 10 × trh (SK 1,0 · CZ 0,8 · svet 0,4)
```

Aspoň 2 z 5 tém musia byť zo Slovenska alebo Česka. Počiatočný zoznam zdrojov a pravidlá výberu:
[`config/zdroje.md`](config/zdroje.md).

## Obsah repa

| Cesta | Čo obsahuje |
|---|---|
| `review/index.html` | zdrojový kód schvaľovacej stránky (Artifact s databázou, identitou, AI a konektorom Exa) |
| `routine/ranne-navrhy.md` | presné zadanie rannej úlohy |
| `config/zdroje.md` | počiatočný a záložný zoznam zdrojov s váhami, vzorec skóre |

Pôvodná Python aplikácia (FastAPI) je v histórii gitu, commit `e530d38`.

## Údaje na stránke

- `navrhy/<RRRR-MM-DD>-<1..5>`: návrh (téma, zdroj, skóre, text, `upravenyText`, hashtagy, obrázok, stav
  `navrh` / `schvalene` / `zamietnute` / `publikovane`)
- `zdroje/<doména>`: zdroj (názov, váha, trh, aktívny)
- `behy/posledny`: čas a výsledok posledného ranného behu

## Ďalšie kroky (v2)

- Automatické publikovanie na Facebook stránku a Instagram cez Meta Graph API (vyžaduje Meta aplikáciu
  so schválenými oprávneniami `pages_manage_posts` a `instagram_content_publish`).
- Obrázky priamo na stránke (vygenerované alebo vybrané fotky uložené v úložisku stránky).
- Ranný e-mail alebo Slack správa s odkazom na nové návrhy.

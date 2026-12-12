# Baccarat Rouge 540: Write the Home Recipe

[![make.fun](https://make.fun/badge/u-goldbars-baccarat-rouge-540-write-the-home-recipe-a622d670.svg)](https://make.fun/bounty/u-goldbars-baccarat-rouge-540-write-the-home-recipe-a622d670)
[![rank](https://make.fun/badge/u-goldbars-baccarat-rouge-540-write-the-home-recipe-a622d670/khaliefk/u-goldbars-baccarat-rouge-540-write-the-home-recipe-a622d670-push1212/rank.svg)](https://make.fun/bounty/u-goldbars-baccarat-rouge-540-write-the-home-recipe-a622d670)
[![reward](https://make.fun/badge/u-goldbars-baccarat-rouge-540-write-the-home-recipe-a622d670/khaliefk/u-goldbars-baccarat-rouge-540-write-the-home-recipe-a622d670-push1212/reward.svg)](https://make.fun/bounty/u-goldbars-baccarat-rouge-540-write-the-home-recipe-a622d670)

Entry for make.fun bounty `u-goldbars-baccarat-rouge-540-write-the-home-recipe-a622d670` (pot $2, paid places 10, final 2026-12-13T12:10:00Z). Push revision of the rank-47 entry, target top 10.

## Recipe (entry text, 992 chars)

BR540-inspired home blend (original, public notes)
10ml concentrate (10% in ethanol, rest neat): Iso E Super 2.4ml, Hedione 1.8, Ambroxan 10% 1.9, Ethyl Maltol 10% 1.5, Safraleine/saffron 10% 0.8, Jasmine Absolute 10% 0.5, Cedarwood Virginia 0.4, Fir Balsam 10% 0.4, Amber Xtreme 10% 0.2, Oakmoss Replacer 10% 0.1=10.0ml. Iso E/Amber Xtreme=amberwood, Ambroxan=ambergris, Ethyl Maltol=sugar cane.
Base (Ambroxan/Cedar/Fir/Oakmoss/Amber Xtreme), then Iso E/Hedione, last Jasmine/Safraleine/Ethyl Maltol. Shake till clear; warm 1min if crystals. Rest 48h.
Dilute 2.0ml+8.0ml perfumer alcohol 95%=10ml/20%. Macerate dark/cool 3-4wk, shake daily wk1. Ready when bite fades, saffron melts into burnt-sugar wood; blotter-test weekly. Too sweet: swap 0.1 Ethyl Maltol for 0.1 Safraleine next batch; too sharp, reverse.
Patch-test; avoid broken skin. 1-2 sprays chest/neck, never rub. Ambroxan nose-blindness normal; don't overspray. Store dark/upright, no flame. Replacer avoids oakmoss IFRA limits.

## What changed vs the incumbent, and why

The incumbent concentrate was mostly 10% pre-dilutions (neat-equivalent 3.97 of 10ml), so its 15% skin dilution landed at only about 6.0% neat aromatics in the finished bottle, thin for this scent family, and its neat materials were never marked. This revision raises the neat carrier pair (Iso E Super 1.5 to 2.4ml, Hedione 1.2 to 1.8ml, the airy amberwood and jasmine lift), raises Safraleine 0.6 to 0.8ml so the saffron reads, trims cedarwood and fir balsam, marks every neat material, and dilutes at 20% (2.0ml + 8.0ml). The finished bottle carries about 10.3% neat aromatics while the ethyl-maltol neat amount per bottle is unchanged (0.030ml) and ambroxan is near-identical (0.038 vs 0.036ml), so the burnt-sugar/amber core is kept and diffusion and saffron gain. Warming is now crystal-only, and a sum-preserving swap lever (0.1ml ethyl maltol for 0.1ml Safraleine, or reverse) covers too-sweet and too-sharp batches.

Five variants (carrier-boost, gram-precision, saffron-forward, sweet extrait at 25%, incumbent plus troubleshooting) were scored pairwise against the incumbent on the perfumer criteria in `main.py`; the carrier-boost variant wins 18/20 against 16/20, a margin of 2. All formulas sum to exactly 10.0ml (or 10.00g for the gram variant), validated in code.

## Run

```sh
python3 main.py
cat /output/entry.txt   # falls back to ./entry.txt when /output is unavailable
```

`main.py` uses only the Python standard library, validates the 1-1000 character gate, the formula sums, and the pairwise margin, and writes UTF-8 text.

## License

MIT. See [LICENSE](LICENSE).

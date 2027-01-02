# Volvo LT programos

Programos „Volvo Sensus“ ekranui, diegiamos per [Homebrew](https://github.com/aaayd/SPAppstore).

## Kaip pridėti automobilyje

Homebrew: **Repositories → Add repository**, įrašyk `Danas544/volvo-apps`.

## Programos

| Programa | Ką daro | IHU | Kodas |
|---|---|---|---|
| Kuras LT | Pigiausias ir artimiausias kuras Lietuvoje, mėgstamos degalinės, savo nuolaidos, įkrovimo vietos | 3.0\*, 3.1\*, 3.2 | [kuras_app](https://github.com/Danas544/kuras_app) |
| Knygelė | Kada keisti tepalus, techninė apžiūra, draudimas, padangos ir automobilio išlaidos, kopija savo privačioje GitHub saugykloje | 3.0\*, 3.1\*, 3.2 | [knygele_app](https://github.com/Danas544/knygele_app) |
| Skydelis | Savo vaizdas prietaisų skydelio viduryje stovint: laikrodis, sąnaudos, kuras, priežiūra, penki peizažai | 3.0\*, 3.1\*, 3.2 | [skydelis_app](https://github.com/Danas544/skydelis_app) |

\* Su IHU 3.0 ir 3.1 automobilyje dar nebandyta. Programos surinktos taip, kad tiktų ir IHU 3.0 procesoriui, jų pagrindinė dalis patikrinta tokio procesoriaus emuliatoriuje, bet ekranai ir automobilio duomenys (kuro likutis, vieta) ten netikrinti. Pirmą kartą bandyk stovėdamas. Jei pavyko ar nepavyko, parašyk skiltyje [Issues](https://github.com/Danas544/volvo-apps/issues).

Neoficialios programos, naudoji savo rizika. Kiekvienos licencija yra jos pakete.

## Naujai versijai

```sh
python repo-tool.py add . kelias/iki/paketo --version 1.0.0
python repo-tool.py check .
```

`repo-tool.py` yra iš [SPAppstore-SampleRepo](https://github.com/aaayd/SPAppstore-SampleRepo): Copyright (c) 2026 aaayd, PolyForm Noncommercial 1.0.0.

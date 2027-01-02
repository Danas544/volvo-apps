# Volvo LT programos

Programos „Volvo Sensus“ ekranui, diegiamos per [Homebrew](https://github.com/aaayd/SPAppstore).

## Programos

| Programa | Ką daro | IHU | Kodas |
|---|---|---|---|
| Kuras LT | Pigiausias ir artimiausias kuras Lietuvoje, mėgstamos degalinės, savo nuolaidos, įkrovimo vietos | 3.0\*, 3.1\*, 3.2 | [kuras_app](https://github.com/Danas544/kuras_app) |
| Knygelė | Kada keisti tepalus, techninė apžiūra, draudimas, padangos ir automobilio išlaidos, kopija savo privačioje GitHub saugykloje | 3.0\*, 3.1\*, 3.2 | [knygele_app](https://github.com/Danas544/knygele_app) |
| Skydelis | Savo vaizdas prietaisų skydelio viduryje stovint (12,3 colio skydeliui): laikrodis, sąnaudos, kuras, priežiūra, penki peizažai | 3.0\*, 3.1\*, 3.2 | [skydelis_app](https://github.com/Danas544/skydelis_app) |

\* Su IHU 3.0 ir 3.1 automobilyje dar nebandyta. Programos surinktos taip, kad tiktų ir IHU 3.0 procesoriui, jų pagrindinė dalis patikrinta tokio procesoriaus emuliatoriuje, bet ekranai ir automobilio duomenys (kuro likutis, vieta) ten netikrinti. Pirmą kartą bandyk stovėdamas. Jei pavyko ar nepavyko, parašyk skiltyje [Issues](https://github.com/Danas544/volvo-apps/issues).

Neoficialios programos, naudoji savo rizika. Kiekvienos licencija yra jos pakete.

## Kaip įsidiegti

Tinka Volvo su „Sensus“ ekranu (IHU 3.0, 3.1, 3.2).

### A. Jei Homebrew dar neturi (apie 20 min.)

1. Atsisiųsk `Homebrew_v1.8.0.vbf` (be žodžio „update“) iš [Homebrew puslapio](https://github.com/aaayd/SPAppstore/releases/latest). Jei yra naujesnė versija, imk ją.
2. USB raktą suformatuok **FAT32** (viskas jame išsitrins). Failą įkelk tiesiai į raktą, ne į aplanką. Kitų `.vbf` failų neturi būti.
3. Pastatyk automobilį lauke, įjunk jį ir įkišk USB. Pasiūlius **„Gracenote“** atnaujinimą, sutik: tai ir yra Homebrew.
4. Patrauk ekraną žemyn ir palauk, kol niekas nebesidiegia, net jei pranešimas viršuje dingo.
5. USB palik, užrakink automobilį ir palauk 10 min.
6. Prijunk automobilį prie interneto (telefono hotspot) ir atidaryk Homebrew. Kai atsidarys, USB gali ištraukti.

Jei nepavyko, žiūrėk [Homebrew instrukciją](https://github.com/aaayd/SPAppstore#install).

### B. Jei Homebrew jau yra

1. **Homebrew → Repositories → Add repository**
2. Įrašyk `Danas544/volvo-apps`
3. Programų sąraše pasirink, ko nori, ir spausk **Install**.

**Atnaujinti:** Homebrew → **Refresh → Update**

**Klausimai ir klaidos:** [Issues](https://github.com/Danas544/volvo-apps/issues)

## Naujai versijai

```sh
python repo-tool.py add . kelias/iki/paketo --version 1.0.0
python repo-tool.py check .
```

`repo-tool.py` yra iš [SPAppstore-SampleRepo](https://github.com/aaayd/SPAppstore-SampleRepo): Copyright (c) 2026 aaayd, PolyForm Noncommercial 1.0.0.

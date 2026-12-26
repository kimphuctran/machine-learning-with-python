[English](README.md) · [Français](GUIDE.fr.md) · **Nederlands** · [Tiếng Việt](GUIDE.vi.md)

# Machine Learning with Python

**Kim Phuc Tran** · MADIS · Université de Lille · ENSAIT · GEMTEX

**[Cursusnotities · PDF · 167 p.](lecture-notes.pdf)**  ·  [Dia’s · 298](slides.pdf)  ·  [Openen in Colab](https://colab.research.google.com/github/kimphuctran/machine-learning-with-python/blob/master/notebooks/inspection.ipynb)

## Welke rollen moeten we controleren?

Een model schat de kans op een defect in een rol stof op 18%. Laat je de rol controleren? Vergelijk eerst de kosten van een gemist defect met die van een onnodige controle.

[Welke rollen moeten we controleren?](notebooks/inspection.ipynb)  ·  [Openen in Colab](https://colab.research.google.com/github/kimphuctran/machine-learning-with-python/blob/master/notebooks/inspection.ipynb)

## Leeswijzer

| PDF-pagina’s | Onderzoeksvragen |
| --- | --- |
| 14–28 | Hoe vermijd je dat testgegevens de modelkeuze beïnvloeden? |
| 30–47 | Welke referentie kies je en wanneer moet een verandering in een tijdreeks een alarm geven? |
| 49–71 | Hoe stellen neurale netwerken en taalmodellen hun invoer voor? |
| 73–98 | Is de geschatte kans betrouwbaar genoeg om te handelen? Wie kan ingrijpen? |
| 100–167 | Controleer de afleidingen, vergelijk maatstaven en leg een beslissing vast. |

## Practica

Leid de kostendrempel af en vergelijk zes regels op gesimuleerde productiebatches. Kies de regel voordat je de testbatches bekijkt.

[Doctoraatspracticum](notebooks/doctoral-lab.ipynb)  ·  [Openen in Colab](https://colab.research.google.com/github/kimphuctran/machine-learning-with-python/blob/master/notebooks/doctoral-lab.ipynb)

Het hoofdnotebook bevat 129 verplichte numerieke controles. Het optionele CNN-voorbeeld vereist TensorFlow.

## Lokaal uitvoeren

Activeer een nieuwe Python 3.12-omgeving in de projectmap. Voer de cellen van boven naar beneden uit. De pdf’s en notebooks zijn in het Engels.

```bash
python -m pip install -r requirements.txt
python -m jupyterlab
```

[Academische website](https://sites.google.com/view/kim-phuc-tran)  ·  [Python for Research](https://github.com/kimphuctran/python-for-research)

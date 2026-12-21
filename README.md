# EXO-X: Discovering Exoplanets Through AI

**Eman Kumail · AI Cadmey Connect ’26 · Workshop 02**

Could a planet orbit in the gap between two known worlds? EXO-X tests the idea by hiding a confirmed planet and estimating its orbital period from its neighbours. It then applies the same method to other systems to identify orbits worth investigating.

![Illustrative blue and white cloud bands on EXOX-H001 in the Kepler-26 planet view](docs/images/planet-render.png)

*Kepler-26 · EXOX-H001 is an unverified hypothesis. The simulator illustrates a possible shape and uses a fictional cloud layer.*

[Open the notebook](notebooks/exo-x-3d-colab.ipynb) · [Get the dataset](data/exo-x-merged-planet-dataset.csv) · [Read the slides](docs/exo-x-workshop-02-slides.pdf) · [Watch the 10-second flyby](media/exo-x-flyby.mp4)

## A test with a known answer

Two planets around AU Mic complete their orbits in **8.463** and **18.859 days**. What period would you predict for a planet between them?

The workshop hides AU Mic d from the input pair. The model estimates **12.570 days**. Its observed period is **12.736 days**, a difference of about four hours. Section 6 of the notebook shows how this example compares with the rest of the test set.

## From catalogue to simulation

The workshop dataset combines NASA Exoplanet Archive records with other catalogue data. Its **12,922 records** include 6,477 confirmed planets and 6,445 candidate records from Kepler and TESS, including 489 flagged as ambiguous. The 59 columns cover identifiers, stellar properties, orbital measurements, uncertainties and provenance. The fields `source_catalogues` and `crossmatch_evidence` document where individual records came from.

1. **Hide a known planet.** Order confirmed planets around each eligible star by orbital period. For each consecutive triple, hide the middle planet. Use neighbouring pairs as comparison gaps, which may themselves contain undetected planets.
2. **Rank gaps and estimate periods.** One random forest scores how closely a gap resembles the masked examples. Another estimates the period of the hidden planet. Five-fold evaluation keeps all examples from each host star together, so the model is tested on systems it did not see during training.
3. **Check proposed orbits.** Search the candidate catalogue for overlaps, estimate mass and radius, then check the separation from neighbouring orbits using mutual Hill radii.
4. **Simulate the system.** Vary the proposed planet’s mass and starting position in a short Newtonian simulation. Explore the resulting trajectories, a model of the planet’s shape and a map of host stars in the WebGL 2 viewer.

![Simulated Kepler-26 system showing the proposed teal orbit between Kepler-26 d and Kepler-26 b](docs/images/orbital-simulation.png)

*System view · The teal track marks the proposed orbit. Body sizes are enlarged for clarity.*

![Three-dimensional map of host stars with screened systems in teal and Kepler-26 highlighted in orange](docs/images/star-map.png)

*Star map · Each point locates a host star relative to the Sun. Distances are in parsecs.*

## How well did the model perform?

The notebook’s saved evaluation uses 464 masked triples and 1,430 adjacent comparison gaps. Each task has its own baseline.

| Evaluation on held-out systems | Random forest | Baseline |
| --- | ---: | ---: |
| Gap ranking, ROC AUC | **0.8084** | 0.7241 using gap width |
| Hidden periods within 25% of the observed value | **71.77%** | 68.75% using the geometric midpoint |

The period model improved on the geometric midpoint by **3.02 percentage points**. These results measure how well the method recovers deliberately hidden observations. A gap score cannot tell us the probability that a new planet exists.

## Reproduce the workshop in Google Colab

1. Download the [notebook](notebooks/exo-x-3d-colab.ipynb) and [CSV](data/exo-x-merged-planet-dataset.csv) using GitHub’s raw file download.
2. Rename a local copy of the CSV to `EXOX_Final_Merged_Planet_Dataset.csv`. Keep the contents unchanged. Opening and resaving the file in a spreadsheet can alter the checksum.
3. In [Google Colab](https://colab.research.google.com/), select **File → Upload notebook** and open `exo-x-3d-colab.ipynb`.
4. Upload the renamed CSV through the **Files** panel. Confirm that its path is `/content/EXOX_Final_Merged_Planet_Dataset.csv`, then select **Runtime → Run all**. The setup cell verifies the file hash and table dimensions.
5. Download the generated `EXOX_3D.html` and open it in a WebGL 2-capable browser. The notebook also exports ranked hypotheses, a table of all scored gaps, simulation results and 3D meshes.

<details>
<summary>Recorded environment and dataset checksum</summary>

The saved run used Python 3.12.16 and scikit-learn 1.8.0 with seed 42. It also uses NumPy, pandas, SciPy, Matplotlib and IPython. Library versions in a new runtime may differ.

CSV SHA-256

```text
62bb904a08b2a0f4aa5f2817e773b1c330e5a2e8553215eb23844d6428072046
```

</details>

## What would count as evidence?

Survey selection effects can make some gaps look promising. Uncertain mass and radius estimates affect the predicted shape, and a short simulation cannot establish long-term stability. Testing a proposed orbit requires independent observations, such as a repeating transit or a radial-velocity signal, followed by checks for alternative explanations.

## Credits and sources

**Eman Kumail** presented this project at **AI Cadmey Connect ’26, Workshop 02**. The planet, orbital and star-map views come from the original EXO-X Simulation Pack. The screenshots and flyby illustrate the workshop models.

- [NASA Exoplanet Archive](https://exoplanetarchive.ipac.caltech.edu/) and [Planetary Systems field definitions](https://exoplanetarchive.ipac.caltech.edu/docs/API_PS_columns.html)
- [Dietrich & Apai (2020), *Hidden Worlds*](https://arxiv.org/abs/2007.06745)
- [Gladman (1993), *Dynamics of Systems of Two Close Planets*](https://doi.org/10.1006/icar.1993.1169)

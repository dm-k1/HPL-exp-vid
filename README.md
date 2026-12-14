# HPL-exp-vid

Selection of a video compilation of about one minute from 46 clips of news footage about migration, for use as stimulus material in an experiment. The aim is a compilation that shows every kind of content in the set at least once, chosen by a documented and repeatable procedure.

## Contents

| Path | What it is |
|---|---|
| `stimulus_selection.ipynb` | The full pipeline, with an explanation above every step |
| `robustness_checks.ipynb` | Checks whether the chosen compilations depend on the conventions of the ranking and the stability threshold (changes no files) |
| `src/` | The functions the notebook uses, one file per part of the pipeline |
| `environment.yml` | The conda environment |

## The procedure

1. **Normalize** the clips to one picture format and one loudness.
2. **Detect the shots** in every clip.
3. **Describe** every shot with Gemini, from the picture only.
4. **Content space**: embed the descriptions and keep the dimensions that are stronger than noise.
5. **Dimensions**: rotate them, keep the ones that are stable under resampling, and check them against the frames with an image model.
6. **Content types**: a table of what occurs in each clip, yes or no, in which every tag has survived resampling.
7. **Candidates**: evaluate every possible combination of clips, rank those that show (nearly) all content types, and check the best ones: is their content mix representative, does the ranking survive a different weighting of shots, and what does a shorter compilation cost.
8. **Render** the chosen compilations: join their clips into one video each.

## Running it

```bash
conda env create -f environment.yml
conda activate migration-stimuli
jupyter lab stimulus_selection.ipynb
```

`ffmpeg` is installed with the environment. Then run all cells (Kernel → Restart Kernel and Run All Cells). Normalizing the clips (step 1), describing them with Gemini (step 3) and rendering the compilations (step 8) are switched off, because their results are final; switching step 3 back on needs a Gemini API key. `robustness_checks.ipynb` runs the main notebook itself first and then the checks; it changes no files.

## Data

This public repository holds the code and the methods only. The clips, the rendered compilations, the list of clips and every generated table are not included, and the saved notebook outputs are cleared; clip names in the notebooks are replaced by placeholders (`clip_01`, ...). To run the pipeline, put the clips in `videos/` with a matching `videos.csv`.

## Author

D.M. Kloppenburg, University of Amsterdam.

To cite this repository, use the "Cite this repository" button on GitHub or the details in `CITATION.cff`.

## License

The code is released under the MIT License (see `LICENSE`). The footage is not covered by it.

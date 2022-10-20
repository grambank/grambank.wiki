## Grambank-CLDF
Grambank is released as  CLDF-dataset. This means that the published released version follows the [CLDF-structure and ontology](https://cldf.clld.org/) and can be accessed either as a set of files with any program or via [pycldf](https://github.com/cldf/pycldf). We use [cldfbench](https://github.com/cldf/cldfbench) to render the CLDF-dataset from the raw Grambank data. We do not curate the data directly in CLDF from the start. The raw data is organised with one coding sheet per language, the CLDF-dataset has the structure of a value table, a language table, a parameter table etc.

Not all data in the full raw Grambank dataset is in the released CLDF-version. For example, we exclude a) non-active features (i.e. [old inherited features](https://github.com/grambank/grambank/wiki/Background-of-the-Grambank-questionnaire#questionnaire-history) that aren't in the 195-feature set) and b) invalid datapoints (incorrect feature values like "1?" or with incorrect sources). 

The CLDF-dataset is found [here](https://github.com/grambank/grambank). - *NOTE: NOT RELEASED YET [2022-10-20]*

## Raw Grambank
The full raw Grambank dataset is what we work with on a daily basis, adding new data points, revising data points etc. It is not public. Coders and collaborators can access it [here](https://github.com/glottobank/Grambank). This is the direct basis for the grambank-cldf dataset.

## Release paper code (Grambank-analysed)
For the release paper, we run analysis in R and the code for that is found [here](https://github.com/grambank/grambank-analysed).
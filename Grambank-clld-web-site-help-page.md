Grambank is a database that is available in a web browser interface (grambank.clld.org) and also as a CLDF-dataset archived with [Zenodo](https://zenodo.org/record/7844558) and released on [GitHub](https://github.com/grambank/grambank/releases). 

# Functionalities of the web browser-interface
The web browser interface is built on the CLLD framework. 

## Menus
![Screenshot 2023-10-06 at 12 59 39](https://github.com/grambank/grambank/assets/5327845/460287a2-09b2-43b6-b339-0ccf44181dac)

There are two horizontal menu bars. The top one contains tabs for information about the dataset. The bottom one is a sub-menu to the tab "home" on the first menu.

## Visualizing feature values on a map
Click the tab "Features" in the top menu. Select a feature. Scroll down to the heading "map".

## Combining features 
Click the tab "Features" in the top menu. Select a feature. Scroll down to a section with the sentence _You may combine this variable with a different variable by selecting on in the list below and clicking "Submit"._

Once you click "Submit", you will be taken to a new webpage with a map and table illustrating the combination of the features you selected. The URL will contain the Feature ID numbers, for example [https://grambank.clld.org/combinations/GB020_GB023](https://grambank.clld.org/combinations/GB020_GB023). If you add further Feature ID numbers to this URL, they will also be included, for example [https://grambank.clld.org/combinations/GB020_GB023_GB058](https://grambank.clld.org/combinations/GB020_GB023_GB058). 

## Visualizing feature values on a language family tree
Go to the tab "Languages and dialects" in the top menu. Click on the language family in the column "Family". At the top of the page, there is a section where you can select a feature. Once you click "Submit", you will be taken to a page showing that feature for that language family in a map and if you scroll down also on a tree, see example [here](https://grambank.clld.org/familys/aust1307?feature=GB020#tree-container). The URL will specify the language family glottocode and Grambank feature ID, you can share this URL to send others to the page.

## Language family trees and locations
Grambank uses language codes from the catalog Glottolog to identify languages uniquely (glottocodes). By extension, we also make it possible to use language family trees and coordinates from Glottolog in our web browser interface visualizations and CLDF-data release. 

Grambank is not involved in defining language family trees or coordinates, this is all handled by Glottolog editors. See their definitions for language families [here](https://glottolog.org/glottolog/glottologinformation#classification) and geographic coordinates [here](https://glottolog.org/glottolog/glottologinformation#coordinates). Any suggestions for changes regarding language names, trees or locations should be [directed to glottolog](https://glottolog.org/meta/contact). Changes made in Glottolog will ripple out to Grambank and other CLDF-datasets like Lexibank, Dictionaria etc.

Naturally, all users are free to map Grambank data to other language family trees and geographic locations. The CLDF-release also comes with ISO 639-3 language codes (what SIL International uses in Ethnologue) and names to facilitate cross-dataset research.

## Further functionalities, such as comparing languages, other kinds of plotting, combining datasets, etc

The web browser interface for Grambank is just providing basic access to the dataset. For further visualizations and analysis, we suggest you [download](https://grambank.clld.org/download) the dataset and access it through python/R/spreadsheet programs etc. For advice on using R with Grambank, go [here](https://github.com/grambank/grambank/wiki/Fetching-and-analysing-Grambank-data-with-R).

# General info
## Versions and citing
The dataset is released in versions, with additions and revisions each time. If you use the dataset, please note clearly what version is used. Please see our instructions [here](https://github.com/grambank/grambank/wiki/Citing-grambank) for citing Grambank.

## Suggesting changes/additions
Please go [here](https://github.com/grambank/grambank/wiki/Contribute) for instructions on suggesting changes or additions.

## Practical information for users (including R-scripts, SQL etc)
Please see the wiki articles [here](https://github.com/grambank/grambank/wiki#2-practical-information-for-users-and-collaborators).
We are doing a lot of analysis with the Grambank data. 

To streamline the workflow and prevent mishaps, the DLCE programmers, Russell and Simon have decided on the following recommendations for DLCE-colleagues. They can also be used by outsiders.

## Assumptions

* you work on analysis project-wise in dedicated private GitHub reposes, preferably under [Glottobank](https://github.com/glottobank)
* preferably: make the main branch "[protected](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)" to avoid major disruptions


## Fetching published data for R-users

1) Fetch the grambank CLDF data from zenodo. Examples include: 

      a)  ```curl -o grambank-v1.0.3.zip https://zenodo.org/record/7844558/files/grambank/grambank-v1.0.3.zip?download=1``` 

      and unzip or use the python package cldfzenodo

2) Document clearly what version you are using - for example in a Makefile, README or other document easily available to a reader/user

3) Either 
* read in the CLDF-table files by just assuming that "languages.csv" is the LanguageTable
* use some approach to go through the json file to find which CLDF-table has which filename ([example](https://github.com/HedvigS/personal-cookbook/blob/main/R/get_cldf_tables_heti_hacky_script.R))
* use SQL (see below)


### Optional: SQL

4) run ```cldf createdb grambank-grambank-7ae000c/cldf grambank.sqlite``` from [pycldf](https://github.com/cldf/pycldf) on the unzipped directory, to create a (94MB) SQLlite file "grambank.sqlite". 

5) Commit the resulting sqllite file to your GitHub repos (possibly after zipping if it's above GitHub's 100MB file size limit for later versions of Grambank). You can keep scripts for steps 1-3 in your project, but you and other users can from this point use this sqllite file as the starting point for further analysis. By committing it to the repos and including the file in supplementary code etc, the rest of the code you write for the analysis, plotting etc will be executable for any other users as long as it's stored in the same place as the sqllite file.

6) Read in the sqllite into R with the package RSQLite (see [example](https://github.com/cldf/cookbook/tree/master/recipes/cldf_r#working-with-cldf-via-sqlite))

There are several reasons for using an SQL interface to the data, one of them is the relationship between the files in a CLDF-dataset and the CLDF-ontology, i.e. is the "LanguageTable" found in the file called "language.csv"? By making a SQLlite file, you can point to files reliably using the ontology-terms and not rely on stable file names. Accessing the data via SQLite will also help unifying the interface for functions in a Grambank R package - see below. Since manipulating (e.g. joining or filtering) data using SQL is very efficient, this will also make it possible to run analyses without the need write/read intermediate data representations to/from files.

## Doing common actions

In different projects, we often have to do the same tasks. For example:

* reducing dialects
* binarise mutlistate features correctly
* prune EDGE-tree or other phylogenies appropriately
* render theoretical metrics (fusion, informativity etc)

So far we have used ad-hoc solutions, mainly by either copy-pasting scripts from grambank-analysed or using grambank-analysed as a submodule. We want to streamline this by creating an R-package instead. Simon is coordinating this.

Next time you need to do a task like this, file an issue at ! link to be inserted by Simon/Robert ! to create a function in the package. The functions need to be things we are doing repeatedly in different projects.
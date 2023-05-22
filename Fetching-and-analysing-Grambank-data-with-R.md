We are doing a lot of analysis with the Grambank data. 

To streamline the workflow and prevent mishaps, the DLCE programmers, Russell and Simon have decided on the following recommendations for DLCE-colleagues. They can also be used by outsiders.

## Assumptions

* you work on analysis project-wise in dedicated private GitHub reposes, preferably under [Glottobank](https://github.com/glottobank). Later, this repos is made public upon publication of the relevant paper and contains the relevant analysis scripts for your science
* preferably: make the main branch "[protected](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)" to avoid major disruptions
* we want to make reproducible science. you want to make sure that future people can re-create all the steps of your work from fetching data, doing analysis, making summaries etc. This means that all necessary input data (including what version) should be possible to easily get for another researcher either straight from the codebase (scripts to fetch data, git submodules etc) or by careful documentation and/or is just published straight in the codebase (for example through a zipped SQLlite file, see below). Other users should be able to run all the code on the specified data easily and without errors and disruptions. Ideally, we should qualify for [the OSF-badges "Open Data" and "Open Analytical Code"](https://osf.io/tvyxz/wiki/1.%20View%20the%20Badges/).

## Fetching published data for R-users

1) Fetch the grambank CLDF data from zenodo e.g. running
   ```shell
   curl -o grambank-v1.0.3.zip https://zenodo.org/record/7844558/files/grambank/grambank-v1.0.3.zip?download=1
   unzip grambank-v1.0.3.zip
   ```
   You can also use the python package cldfzenodo, download directly from inside R ([example here](https://github.com/HedvigS/personal-cookbook/blob/main/R/download_from_zenodo.R)) or just click download on the zipped file on the webpage for the resource.

   Each release of Grambank has a separate Zenodo entry with a different version number and DOI. The code above fetches version 1.0.3.
 
CLDF-data is published continuously as versions on GitHub ([see here how to view releases on GitHub](https://docs.github.com/en/repositories/releasing-projects-on-github/viewing-your-repositorys-releases-and-tags)) and Zenodo ([see here for DOI versioning on Zenodo](https://blog.zenodo.org/2017/05/30/doi-versioning-launched/)). Each version has a unique URL and ID.

If you grab the data via GitHub, make sure to grab a specific version and not just the latest version. For example, [https://github.com/grambank/grambank/tree/master/cldf](https://github.com/grambank/grambank/tree/master/cldf) will update to the most recent state of the remote head of the main branch whereas [https://github.com/grambank/grambank/archive/refs/tags/v1.0.3.zip](https://github.com/grambank/grambank/archive/refs/tags/v1.0.3.zip) points specifically to zipped file of the contents of version 1.0.3. Generally, we recommend fetching published data from Zenodo rather than GitHub.

2) Document clearly what version you are using - for example in a Makefile, README or other document easily available to a reader/user

3) Read the CLDF data from the CSV tables in `grambank-grambank-7ae000c/cldf` or load the data into a SQLite database and access it from there (see below).  `7ae000c` refers to the most recent commit of the relevant version, this will change with each release.


#### Optional: SQLite

4) run the `createdb` subcommand from [pycldf](https://github.com/cldf/pycldf)
   ```shell
   cldf createdb grambank-grambank-7ae000c/cldf grambank.sqlite
   ```
   on the unzipped directory, to create a (~94MB) SQLite file "grambank.sqlite". 

5) Commit the resulting SQLite file to your GitHub repos (possibly after zipping if it's above GitHub's 100MB file size limit for later versions of Grambank). You can keep scripts for steps 1-4 in your project, but you and other users can from this point use this SQLite file as the starting point for further analysis. By committing it to the repos and including the file in supplementary code etc, the rest of the code you write for the analysis, plotting etc will be executable for any other users as long as it's stored in the same place as the SQLite file.

6) Read in the SQLite into R with the package RSQLite (see [example](https://github.com/cldf/cookbook/tree/master/recipes/cldf_r#working-with-cldf-via-sqlite))

There are several reasons for using an SQL interface to the data, one of them is the relationship between the files in a CLDF-dataset and the CLDF-ontology, i.e. is the "LanguageTable" found in the file called "languages.csv"? By making a SQLite file, you can point to files reliably using the ontology-terms and not rely on stable file names. Accessing the data via SQLite will also help unifying the interface for functions in a Grambank R package - see below. Since manipulating (e.g. joining or filtering) data using SQL is very efficient, this will also make it possible to run analyses without the need write/read intermediate data representations to/from files.

## Example Makefile

```make

GRAMBANK_VERSION=grambank-v1.0.3.zip

$(shell mkdir -p data)

all: data/grambank.sqlite

### get data
data/$(GRAMBANK_VERSION):
	curl -o $@ "https://zenodo.org/record/7844558/files/grambank/$(GRAMBANK_VERSION)?download=1"

data/grambank/cldf/StructureDataset-metadata.json: data/$(GRAMBANK_VERSION)
	$(shell mkdir -p data/grambank)
	bsdtar -C data/grambank --strip-components=1 -xvf $<

data/grambank.sqlite: data/grambank/cldf/StructureDataset-metadata.json env
	./env/bin/cldf createdb $< $@
	

### bootstrap python
env:
	python -m venv $@
	./$@/bin/python -m pip install --upgrade pip
	./$@/bin/python -m pip install pycldf

### clean: removes auto-generated files
.PHONY: clean
clean:
	rm -rf data env

```


## Doing common actions

In different projects, we often have to do the same tasks. For example:

* reducing dialects
* binarise mutlistate features correctly
* prune EDGE-tree or other phylogenies appropriately
* render theoretical metrics (fusion, informativity etc)

So far we have used ad-hoc solutions, mainly by either copy-pasting scripts from [grambank-analysed](https://github.com/grambank/grambank-analysed) or using grambank-analysed as [a git submodule inside other projects](https://github.blog/2016-02-01-working-with-submodules/). We want to streamline this by creating an R-package instead. Simon is coordinating this.

Next time you need to do a common task with Grambank data, file an issue at [rgrambank](https://github.com/grambank/rgrambank) to create a function in the package. The functions need to be things we are doing repeatedly in different projects.
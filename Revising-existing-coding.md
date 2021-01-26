We sometimes need to revise existing data. Revisions are intended to correct errors from older coding, some of which are automatically detected and some of which are detected by coders, patrons or experts. Data for some languages is imported from other datasets which do not cover every domain of grammar that Grambank covers. In those cases, we complete the questionnaire after the data has been imported. We call this process 'up-coding'. In this article, we explain how to correct errors and how to add coding to incomplete sheets.

When updating existing datapoints or adding new data it is necessary to work with the most recent version of the file and to add your coder initials to the "Contributed_Datapoints" column. This applies to all kinds of changes, including improving the way the source is referenced. In cases where the feature value is changed, it is also necessary to update the comment field. This is particularly important when correcting imported datapoints.

## Working with the most recent sheet
It is essentially that when you make changes to the coding you work with the most recent version of the coding sheet in the master branch. Otherwise the file can get out of sync and errors can creep back in.

You can use the web browser interface, the desktop client or the command line for this. In the remainder of this article we go through the necessary steps for using the web browser and desktop client.

### Web browser
When using the web browser, you will find the most recent version of the file by constructing a URL, or you can click your way to the file in the interface (or search by using "Go to file"). The URL path has these elements:

* https://github.com/glottobank/Grambank/blob/ (GitHub website, organisation (glottobank) and repos (Grambank))
* master (master branch)
* /original_sheets/ (folder)
* [name of sheet] (file)

For example, this URL leads to the most up to date version of RSC_samo1303: [https://github.com/glottobank/Grambank/blob/master/original_sheets/RSC_samo1303.tsv](https://github.com/glottobank/Grambank/blob/master/original_sheets/RSC_samo1303.tsv)

Once there, you can either edit directly by choosing the little pencil symbol, or download the file in its raw format to your machine, open in LibreOffice, make the necessary changes and upload again. Editing directly in the web browser is fine for very small edits, but for larger edits you do want to open in a separate spreadsheet program.

In order to download the sheet, press "Raw" and then within your web browser File > Save as.. and save the file as Page Source. Your web browser may want to add ".txt" to the file, please delete this. Now you have the most up to date version of the file on your machine, you can edit to your hearts content and use [the existing steps to upload this sheet to the repos using the web browser interface.](https://github.com/grambank/grambank/wiki/Submitting-coding-sheets-via-Pull-Requests-(PR)#using-the-github-web-browser-interface) Note that it'll seem like you are "adding" a file, but you are in fact "replacing" and Git will notice and track the changes between the old and new file appropriately.

### Desktop client
Using the desktop client for revision is very similar to [using it for adding files](https://github.com/grambank/grambank/wiki/Submitting-coding-sheets-via-Pull-Requests-(PR)#using-the-github-desktop-app). The key steps are that you make sure you have synced recently before starting editing (pull Origin) and that you make changes to the relevant file on your machine. The rest of the process of creating branch, committing etc is [the same as for adding files]((https://github.com/grambank/grambank/wiki/Submitting-coding-sheets-via-Pull-Requests-(PR)#using-the-github-desktop-app) 
).

## Correcting errors
These are the types of errors that we automatically detect:

* A datapoint is filled in without a cited source.
* A comment is provided but there is no coding in the 'value' column of the sheet.
* A column has a missing header.
* An illegal answer is given, i.e. an answer other than 0, 1, ? and sometimes 3 or 4, is given.
* A datapoint is duplicated.

We keep track of these automatically detectable errors in our [to do lists](https://docs.google.com/spreadsheets/d/1cCz3JmiMdLzuINffxjdkPeGy0RjUCOI1inwfwlo23Dk/edit#gid=850227498). Coders can reserve languages by adding their name in the column "Reserved by (person)".

## Coding up: completing incomplete sheets
We have inherited datapoints from other projects. In many instances, several questions in the Grambank questionnaire are left unanswered either because the questions did not exist in the other project or because the question in the other database [could not be translated](https://github.com/grambank/grambank/wiki/Logical-dependencies-between-features) into a Grambank question. The languages for which we have incomplete data have to be coded up, that is, completed. The procedure for this is very similar to that of error correction, with the difference that this also involves new coding.

If you revisit a datapoint, in addition to adding a datapoint, you wish to re-evaluate the existing coding, you should indicate this in the comment section by typing '[PROJECT] import, checked by GB coder manually and value confirmed/changed to X because Y'. Insert the project name in the [PROJECT] field, e.g. HG for the Hunter-Gatherer project. This way we can clearly tell apart which data points have been confirmed by a GB coder and which have not been revisited since the original import.
 
## Practical matters

We recommend that you make changes to sheets with [LibreOffice Calc](https://www.libreoffice.org/discover/calc/). 

We do **_not_** recommend changing the file directly in the GitHub web browser interface. It is easy to make a mistake with the alignment of tabs when viewing the file in the GitHub web browser interface. Download the file, make changes and upload it instead. Always ensure that you work on the most recent version of the file from the database, i.e. the most recent version in the master file. Pull down from origin as often as possible.

When you make changes to a sheet, you should indicate your [initials](https://github.com/glottobank/Grambank/blob/master/CONTRIBUTORS.md) in the column "Contributed_Datapoints". If there is no such column in the sheet, create one.

Once you made changes to the sheet, you can submit an improved version of the coding sheet through the GitHub web browser interface or with the GitHub desktop app. To do this, you follow the same procedure as when you submit a new coding sheet, explained [here](https://github.com/grambank/grambank/wiki/Submitting-coding-sheets-via-Pull-Requests-(PR)). 

There are a few differences: (1) you do not make a new sheet, but instead edit a sheet that already exists in the [original sheets](https://github.com/glottobank/Grambank/tree/master/original_sheets) folder, (2) **do not change the filename**; (3) **do not reorder rows** and (4) if it does not already exist, you will add a new column "Contributed_Datapoints".

If there is more than one tsv-file in the 'original_sheets' folder with the relevant glottocode, only concern yourself with the one that is indicated in the sheet-column in the to-do spreadsheet. The other files are either the result of double coding or imported from another database. When there is more than one sheet per language, we pick the one with the least missing values for the final dataset.

Thank you for making our database better!
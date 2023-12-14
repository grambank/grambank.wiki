Sometimes, we need to revise existing data. Revisions come in two forms. Some revisions correct errors detected by coders, patrons, experts or automatic checks. Other revisions involve what we call 'up-coding', that is, adding data to incomplete sheets. These incomplete sheets could contain data that is imported from other datasets which do not cover every domain of grammar that Grambank covers, or they could be based on a previous version of the questionnaire. In this article, we explain how to correct errors and how to add coding to incomplete sheets.

These two things are very important:
* work on the most recent version of the file
* respond in the PR conversation as soon as possible. Don't leave us hanging if we have follow-up questions.

## What to revise

### Types of errors
These are the types of errors that we automatically detect:

* A datapoint is filled in without a cited source.
* A comment is provided but there is no coding in the 'value' column of the sheet.
* A column has a missing header.
* An illegal answer is given, i.e. an answer other than 0, 1, ? and sometimes 3 or 4, is given.
* A datapoint is duplicated.

We keep track of these automatically detectable errors in our to do lists. Coders can reserve languages by adding their name in the column "Reserved by (person)".

### Coding up: completing incomplete sheets
We inherited datapoints from other projects. Usually, in these sheets, several questions in the Grambank questionnaire were left unanswered, either because the questions did not exist in the other project or because the question in the other database [could not be translated](https://github.com/grambank/grambank/wiki/Logical-dependencies-between-features) into a Grambank question. The languages for which we have incomplete data have to be coded up. The procedure for this is very similar to that of error correction, with the difference that this also involves new coding.

## How to submit revisions

### Basics

Make sure that you **work with the latest version of the sheet** found in the ["original_sheets" folder](https://github.com/glottobank/Grambank/tree/master/original_sheets) in the main branch of the Grambank repository. If you work with GitHub Desktop, make sure you regularly Fetch and Pull the changes from the origin/master branch.

If there is more than one tsv-file with the relevant glottocode in the "original_sheets" folder, only concern yourself with the one that is indicated in the sheet-column in the to-do spreadsheet. The other files are either the result of double coding or imported from another database. When there is more than one sheet per language, we pick the one with the least missing values for the final dataset.

We recommend that you **make changes to sheets with [LibreOffice Calc](https://www.libreoffice.org/discover/calc/)**. 

Do not edit the file name of the sheet. Instead, for every row you edit, you should **add your [coder initials](https://github.com/glottobank/Grambank/blob/master/CONTRIBUTORS.md) to the "Contributed_Datapoints" column**. This applies to all kinds of changes, including improving the way a source is referenced and correcting typos in the comment-field. In cases where a feature value is changed, it is also necessary to update the comment field. This is particularly important when correcting imported datapoints. If someone else's initials are already there, just tack your abbreviation on after a space: "MM" -> "MM HS".

Before revision:

Feature_ID	|Value|	Comment|	Source	|Contributed_Datapoint	|
| ---- |  ---- |----------- |  ----------- |  ----------- |  
GB020	|0| The articles aren't obligatory|Gerard (1929:91)|
GB023	|0||Gerard (1929:99)|
GB021	|0||Gerard (1929:3)|

After revision (note that for GB023 only the source was changed not the value)

Feature_ID	|Value|	Comment|	Source	|Contributed_Datapoint	|
| ---- |  ---- |----------- |  ----------- |  ----------- |  
GB020	|1| The articles are obligatory|Gerard (1929:91)| HS|
GB023	|0||Gerard (1929:89)|HS|
GB021	|0||Gerard (1929:3)|

Do **NOT** create new columns for Value,  Comment and Source for your new revision. You should overwrite what is already there if you want to make a change. Because we use Git for version-control, we can *always* access older versions of the file and retrieve old data.

Do **NOT** edit the filename. Do not add your coder initials to the filename.

Do **NOT** reorder the rows of the spreadsheet. If you re-order the rows, that is interpreted by the Git version history as a series of deletions and a series of insertions. This is very difficult to untangle later. Do not change the order of rows or columns.

If you re-evaluate existing coding, **indicate this in the comment section** by typing a comment relating to the specific situation (for example, "no mention of gender" or "pronouns do not mark masc/fem"). If there is an "autotranslated" comment and you have investigated the issue on your own, **remove the "autotranslated" part** and replace it with a new comment. 

You can **use the web browser interface, the desktop client or the command line to update existing sheets**. In the remainder of this article, we go through the necessary steps for the web browser and desktop client.

### Using the GitHub web browser

When using the web browser, you will **find the most recent version of the file** by **constructing a URL**, or you can click your way to the file in the [**interface**](https://github.com/glottobank/Grambank/tree/master/original_sheets) (or search by using "Go to file"). The URL path has the following elements:

* https://github.com/glottobank/Grambank/blob/ (GitHub website, organisation (glottobank) and repos (Grambank))
* master (master branch)
* /original_sheets/ (folder)
* [name of sheet] (file)

For example, this URL leads to the most up to date version of RSC_samo1303: [https://github.com/glottobank/Grambank/blob/master/original_sheets/RSC_samo1303.tsv](https://github.com/glottobank/Grambank/blob/master/original_sheets/RSC_samo1303.tsv)

You can edit the file directly in the web browser interface by clicking the pencil symbol. We do _not_ recommend this (except for very small edits which you know **precisely** where they are). It is easy to make a mistake with the alignment of tabs when viewing the file in the interface. If you do use the web browser interface, only use it for very small edits. In all other cases, download the file, make changes and commit it. These are the steps:

1) **download the file** by pressing "Raw" and then, in your web browser, navigating to "File > Save as..". 
2) **Save the file** as a tsv file. Make sure you are saving "Page source" and remove ".txt" if it has been appended to the file name.
3) **Make changes** to the file in LibreOffice.
4) **Upload** the file to the "original_sheets" folder. 

When uploading the file, it may seem like you are adding a file. In fact, you are simply updating an existing file. Git will notice the changes and store the differences between the old and new file to maintain version control.

[This page](https://github.com/grambank/grambank/wiki/Submitting-coding-sheets-via-Pull-Requests-(PR)#using-the-github-web-browser-interface) provides more information on submitting sheets using the web browser interface.

### Desktop client
Using the desktop client for revision is **very similar to [using it to add new files](https://github.com/grambank/grambank/wiki/Submitting-coding-sheets-via-Pull-Requests-(PR)#using-the-github-desktop-app)**. Make sure you **regularly Fetch and Pull the changes** from the origin/master branch. Make changes to the relevant file on your machine with LibreOffice. The rest of the process - creating a new branch, committing changes, etc. - is the same as for [adding files](https://github.com/grambank/grambank/wiki/Submitting-coding-sheets-via-Pull-Requests-(PR)#using-the-github-desktop-app).


# After-math
Once you have submitted the revised coding, there may be follow up questions. Be sure to check in with the PR conversation after you submit the coding to answer any questions that may arise.

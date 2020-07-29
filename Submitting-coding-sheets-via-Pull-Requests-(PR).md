Coders submit sheets to Grambank via Git pull requests (PR). The coding sheet will be checked automatically to make sure it doesn't contain any obvious errors. If there are any errors, you can change the file in the PR and once the changes are approved, the coding will be incorporated into the dataset (see section **Revision needed**). The automatic checks are listed below under the heading **checks**.

If you have any questions, you can email `grambank@shh.mpg.de`. Robert, Hedvig and/or Simon will then attend to your query. 

GitHub is a platform for collaborative software development. It has a lot of functionalities in regards to versioning and collaborative editing of files and codes. One of the central functions of GitHub is Pull Requests. GitHub is organised into repositories and as a user you can create a different version of a repos by branching it. You can edit this branch, and when you feel ready ask for your edits to be incorporated into the master-branch. This is what Pull Requests are about, you create a branch with your changes and then request that it be pulled into the master.

In the case of submitting coding sheets, this entails creating a branch of this GitHub repos (`glottobank/Grambank`), committing changes to that branch and filing a Pull Request (PR) for that branch to be incorporated into the master branch. It is not as complicated as it sounds, and this guide will lay out the steps. It is possible that your node leader will submit sheets on behalf of the coders within your node. In that case, make sure that your files are correctly formatted and named and passed them onto your node leader (see step 1).

One you have submitted the Pull Request, you will be alerted if any further action from you is needed. If everything is alright, reviewers will approve, merge and delete your branch all in one go.

You can access and submit PRs to GitHub in 3 different ways:

* through a web browser
* through the GitHub desktop app
* via command line

This page outlines all of these methods, select the one that is the most convenient to you. Common to all workflows is that you first make sure that the files you are submitting are correctly named and formatted (see step 1). Using the GitHub web browser interface is probably the easiest approach for most coders.

***

**Checks**

A coding sheet needs to pass these checks to be incorporated into the dataset:

* file is correctly named (see step 1)
* file is tsv or csv (not xlsx)
* for every row where there is something in the "Value" column, there is something in the "Source" column (and vice versa)
* for every row where there is something in the "Comment" column, there is something in the "Value" column
* there are no columns that have missing headers
* depending on the feature, the allowable characters in the Value column are either "0", "1" or "?" or "?", "1", "2", "3" or "4". Fields in the Value column that contain "1?" are **_not_** allowed.
* citations are in line with [this format](https://github.com/glottobank/Grambank/wiki/Referencing-source-in-Grambank).

***

**Step 1) File naming, formatting and references** (same for all interfaces)

The filename should be as follows: first is the acronym for the primary coder, and then the glottocode. For example, Alena Witzlack-Makarevich has coded Amkoe and the filename for that sheet would be

"AWM_hoaa1235.tsv"

You can find your acronym [here](https://github.com/glottobank/Grambank/blob/master/CONTRIBUTORS.md).

Note that there is **an underscore** between your name and the glottocode (not a hyphen or a space). If there is more than one main coder of a language, separate the acronyms with dashes. I.e. "CB-PE_acha1250.tsv" is coded by CB and PE. If you are revising coding, please see [this page](https://github.com/glottobank/Grambank/wiki/Correcting-erroneous-coding).

All files need to be **tsv** or **csv** file formats (not xlsx). If you're using Excel, here is [a guide](http://en.excel-excel-excel.com/1112/) on how to save as tsv or csv-files. You can use any spreadsheet editing software program that you would like (Numbers, Excel, Google Spreadsheets, OpenOffice, etc). We recommend using the Open Source program [Libreoffice](http://www.libreoffice.org), it is similar in layout to Excel (Autofilter works the same for example), but it is lighter and more explicit when it comes to saving and reading in files. 

If the file is csv, it will be reformatted into tsv before merging.

If you are using a source that is not indexed by glottolog, please provide as full information as possible in the PR. Read more [here](https://github.com/glottobank/a/wiki/Referencing-source-in-Grambank/_edit).


***

**Using the GitHub web browser interface**

2) In a web browser, log into GitHub and navigate to our reposes folder called [original_sheets](https://github.com/glottobank/Grambank/tree/master/original_sheets)

3) at the top right, click "upload file"

4) drag and drop the coding sheets you are submitting into the web browser window

5) Under the files, select the option "Create a new branch for this commit and start a pull request"

6) leave the branch name as is

7) click "propose changes". 

8) select Select @xrotwang and @HedvigS and @SimonGreenhill as reviewers.

9) Reviewers will merge and delete branch as appropriate. If everything is alright, the PR will be reviewed and merged without request for revisions. If there is comment, please answer back in the thread. 

***

**Using the separate app GitHub desktop**

2) download [the app GitHub desktop](https://desktop.github.com) and log in with your account

3) under the menu "file", find "clone repository" and find the repos called "glottobank/grambank" under the GitHub.com tab. Make sure the local path is somewhere that makes sense to you on your computer. You will now have a folder on your computer called "grambank" that will have all the content of this repos, like what you see under [the "code" tab](https://github.com/glottobank/Grambank) in the web browser interface.

4) In the top menu in the GitHub desktop app, find the menu called "branch" and select "new branch". Make sure that the interface lists your new branch under "current branch".

5) place the coding sheets you are submitting into the folder "original_sheets" inside the folder called "grambank" on your computer, i.e. via your regular operative system interface (finder or explorer).

5) go back to GitHub desktop. Check that the changes that are listed for the Grambank repos are indeed those new sheets that you want to submit. Untick anything else that isn't the relevant coding sheets.

6) click "publish branch" in the top right

7) click "create pull request" to the right

8) write a short message stating something about the coding sheets committed ("5 languages from Nilotic from SOAS"). Select @xrotwang and @HedvigS and @SimonGreenhill as reviewers.

9) Reviewers will merge and delete branch as appropriate. If everything is alright, the PR will be reviewed and merged without request for revisions. If there is comment, please answer back in the thread. 

***


**Using git via command line**

2) Using Terminal or Command prompt, use Bash to navigate to your local clone of the glottobank/Grambank repository on your computer.

3) Create a new branch, maybe using the Glottocode of the new sheet as BRANCH_NAME:
```bash
git checkout -b BRANCH_NAME
```
4) Copy your sheet to the `original_sheets` directory.
5) Add your sheet to the repository:
```bash
git add original_sheets/YOUR_SHEET
```
6) Commit the changes:
```bash
git commit -a -m"added sheet for GLOTTOCODE"
```
7) Push your changes to GitHub:
```bash
git push origin BRANCH_NAME
```
GitHub will accept the push sending back some info, including how to create a PR now, similar to
```
remote: Create a pull request for 'BRANCH_NAME' on GitHub by visiting:
remote:      https://github.com/glottobank/Grambank/pull/new/BRANCH_NAME
```
8) Do create the PR, selecting @xrotwang and @HedvigS and @SimonGreenhill as reviewers.

9) Reviewers will merge and delete branch as appropriate. If everything is alright, the PR will be reviewed and merged without request for revisions. If there is comment, please answer back in the thread. 

***

**Revision needed**

Once you have filed the PR, in any of these three ways, a conversation will be started. [Here is an example.](https://github.com/glottobank/Grambank/pull/291) If the sheets submitted fail any of the checks, we will alert you there. You can then make changes in your branch through either of the 3 above listed methods. 
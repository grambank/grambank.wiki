As with all large projects, we sometimes need to revise existing data. We have some errors in the dataset from older coding that we can automatically detect and sometimes experts or coders notice miscoding manually. We also engage in revision when we "code-up", i.e. complete coding sheets for languages where only some datapoints have been imported from elsewhere.

## Error correction
These are the types of errors that we can automatically detect:

* for every row where there is something in the "Value" column, there isn't something in the "Source" column (and vice versa)
* for every row where there is something in the "Comment" column, there isn't something in the "Value" column
* there are columns that have missing headers
* depending on the feature, the allowable characters in the Value column are either "0", "1" or "?" or "?", "1", "2", "3" or "4". Fields in the Value column that contain "1?" are **_not_** allowed. 
* duplicate values for the same feature and language in the same sheet

[We keep track of these automatically detectable errors in our to do lists. If there are errors in previous coding that you are confident that you can correct adequately, you can reserve that language by adding your name in the column "Reserved by (person)". 


## "Coding up"
We have inherited datapoints from other projects, and in many instances there are several datapoints left unanswered because there wasn't a precise match. These are coding sheets where we want to "code up", or complete the coding. This procedure for this is very similar to that of error correction, with the difference that this also involves new coding.

If you find yourself revisiting a datapoint and re-evaluating the actual existing coding, as opposed to only adding new coding or making smaller corrections to the reference format, it is important that you indicate this in the comment section by typing "HG import, checked by GB coder manually and value confirmed/changed to X because Y". This way we can clearly tell apart which datapoints have been confirmed by you as a certified GB coder.

## Practicalities
Once you have identified what you seek to amend or complete, you can submit an improved version of the coding sheet through the GitHub web browser interface or GitHub desktop app. The way you edit changes is the same as the way you submit new coding sheets via Pull Requests [guide here](https://github.com/grambank/Grambank/wiki/Submitting-coding-sheets-via-pull-requests) through the GitHub Desktop app. There are only three differences: no changes to the filename, no re-ordering of rows and a new column.

We do **_not_** recommend changing the file directly in the GitHub web browser interface. It is easy to make a mistake with the alignment of tabs when viewing the file in the GitHub web browser interface. Please download the file, make changes and upload it instead.

***
If there is more than one tsv-file in the original_sheets-folder with the relevant glottocode, only concern yourself with the one that is indicated in the sheet-column in the spreadsheet. The other files are either the result of double coding or code import from another database. When there is more than one sheet per language, we pick the one with the least missing values for the final dataset. When we create the spreadsheet we only concern ourselves with the one that is picked. Please disregard the others in the rest of this process.

***

**Uploading edited files using the GitHub web browser interface**

1) find the tsv-file in the [original_sheets folder](https://github.com/grambank/Grambank/tree/master/original_sheets), click it and then click "raw". In your web browser, "save as.." page source. You now have a tsv-file in your downloads folder of the coding sheet that you can edit. Open it in a spreadsheet program. 

2) make the edits necessary to the sheet in the spreadsheet program. 

3) add a new column to the sheet. Make the heading "contributed_datapoints". For every row where you made a change, add your acronym in that column. [You can find your acronym here.](https://github.com/grambank/Grambank/blob/master/CONTRIBUTORS.md) If you are editing your own sheet, you do not need to do this.

4) Make sure it is saved as a **_tsv_**-file and with the exact same file name as before.

5) In a web browser, log into GitHub and navigate to [original_sheets](https://github.com/grambank/Grambank/tree/master/original_sheets)

6) Click "Upload Files". Drag and drop the coding sheets you are submitting into the web browser window.

7) Under the files, select the option "Create a new branch for this commit and start a pull request"

8) leave the branch name as is

9) click "propose changes" and select Simon (@SimonGreenhill), Hedvig (@HedvigS) and Robert (@xrotwang) as reviewers.

10) once the changes have been processed, delete the branch.

***

**Using the app GitHub desktop**

1) download [the app GitHub desktop](https://desktop.github.com) and log in with your account

2) under the menu "file", find "clone repository" and find the repos called "glottobank/grambank" under the GitHub.com tab. Make sure the local path is somewhere that makes sense to you on your computer. You will now have a folder on your computer called "grambank" that will have all the content of this repos, like what you see under [the "code" tab](https://github.com/glottobank/Grambank) in the web browser interface.

3) In the top menu in the GitHub desktop app, find the menu called "branch" and select "new branch". Make sure that the interface lists your new branch under "current branch".

4) find the coding sheet you are editing in the folder "original_sheets" inside the folder called "grambank" on your computer, i.e. via your regular operative system interface (finder or explorer).

5) make the necessary edits to fix the problem

6) add a new column to the sheet. Call it "contributed_datapoints". For every row where you made a change, add your acronym in that column. [You can find your acronym here.](https://github.com/grambank/Grambank/blob/master/CONTRIBUTORS.md) If you are editing your own sheet, you do not need to do this.

7) Make sure it is saved as a _**tsv**_-file and with the exact same file name as before. 

8) go back to GitHub desktop. Check that the changes that are listed for the Grambank repos are indeed those new sheets that you want to submit. Untick anything else that isn't the relevant coding sheets.

9) click "publish branch" in the top right

10) click "create pull request" to the right

11) write a short message stating something about the coding sheets committed ("5 languages from Nilotic from SOAS") and select Simon (@SimonGreenhill), Hedvig (@HedvigS) and Robert (@xrotwang) as reviewers.

12) once the changes have been processed, delete the branch.

***

Thank you very much for making our database better!

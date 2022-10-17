Based on Grambank, here are some principles for the construction of typological databases that we recommend other projects consider

* consider the specific research questions you want to address *first* before designing features
* write a short and a medium length descriptions for each feature that is practically oriented. Review our Grambank feature wiki  articles as a suggestion for format
* when you can, opt for aggregating data later. For example, have a set of several binary features instead of one asking for what the "major" strategy is
* avoid features or feature values that capture "other" options
* assign each feature a unique ID
* specify valid values for each feature clearly
* nominate a patron for each feature who has final say on definitions and applications 
* code languages/dialects/doculects in separate sheets with at least these columns: Feature_ID, Value, Comment, Source
* keep track of who did what by assigning everyone an abbreviation and use this explicitly directly in sheets rows or filenames to indicate who did what
* supply a bibliography file for additional sources consulted that aren’t in hh.bib or gb.bib
* for each datapoint, specify the source used (including page). avoid using personal correspondence-referencing when possible
* do basic sanity checks at every submission of new coding
   - does every source referenced exist in either a bib-file of yours or hh.bib?
   - does that reference describe that language?
   - [more guidelines on referencing here](https://github.com/grambank/grambank/wiki/Referencing-sources-in-Grambank)
   - all are values valid
   - see [this list](https://github.com/grambank/grambank/wiki/Submitting-coding-sheets-via-Pull-Requests-(PR)#before-submitting-a-sheet-basic-checks) and [pygrambank](https://github.com/grambank/pygrambank) for further basic sanity checks
* outline a clear workflow for who does what in terms of coding, quality control and curation - including potentially setting an end-point for when the dataset isn’t curated anymore
* have regular meetings for everyone involved in data collection where people can discuss difficulties in coding
   - don't discuss problems immediately when they occur in person or over email, make dedicated time for it in everyone's schedule
   - have a document with an agenda that everyone can edit where people add issues they have
   - in the description of the coding issue, be very explicit and clear what exactly the problem is and what information you already have
   - keep meeting notes as well as an agenda
   - make the person keeping the notes and the person chairing the meeting two different people
   - for meetings, focus on problem solving and stick to concrete issues (not hypotheticals)

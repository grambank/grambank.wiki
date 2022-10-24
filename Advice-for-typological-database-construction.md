Based on Grambank, here are some principles for the construction of typological databases that we recommend other projects consider:

* consider the specific research questions you want to address *first* before designing features
* do a pilot of the questionnaire before taking on the full sample you want to cover. make a smaller language sample, go through all of the features for that set and revisit anywhere you need to change definitions, tighten up documentation etc.
* write a short and a medium length descriptions for each feature that is practically oriented and continuously updated. Review our [Grambank feature wiki  articles](https://github.com/grambank/grambank/wiki/List-of-all-features) as a suggestion for format
* when you can, opt for aggregating data later. For example, have a set of several binary features instead of one asking for what the "major" strategy is
* consider incorporating coding of form as well as pattern, i.e. when you ask "is there a past tense suffix?" also have a space to type in what the actual suffix looks like
* consider if you can incorporate confidence in coding or proportion of variation as an extra variable for each data point (see APiCS section on relative importance [here](https://apics-online.info/about))
* avoid features or feature values that capture "other" options
* assign each feature a unique ID. It does not need to meaningful or follow in a neat sequential order with other features. It needs to be unique and stable
* Order of features and datapoints is irrelevant. No description or data point comment should contain "as above". Users may reorder or subset data.
* specify valid values for each feature clearly
* release your data as CLDF (possible in addition to other formats). [You don't need to curate your CLDF as data from the start.](https://github.com/grambank/grambank/wiki/CLDF-and-Git-reposes)
* be consistent. Features should be coded the exact same way in every language regardless of family or region.
* nominate an expert for each feature who has the final say on definitions and applications 
* code languages/dialects/doculects in separate sheets with at least these columns: Feature_ID, Value, Comment, Source
* keep track of who did what by assigning everyone an abbreviation and use this explicitly directly in sheets rows or filenames to indicate who did what
* have a bibTeX-file with all references cited. You can use hh.bib and/or gb.bib in addition if that is useful
* for each datapoint, specify the source used (including page). avoid using personal correspondence-referencing when possible
* do basic sanity checks at every submission of new coding ([see our automatic checks here](https://github.com/grambank/grambank/wiki/Automatic-quality-checks))
   - can every source be mapped to a reference in a bibliography? [more guidelines on referencing here](https://github.com/grambank/grambank/wiki/Referencing-sources-in-Grambank)
   - all are values valid?
   - does every value have a source?
* outline a clear workflow for who does what in terms of coding, quality control, project mangement and curation - including potentially setting an end-point for when the dataset isn’t curated anymore
* have regular meetings for everyone involved in data collection where people can discuss difficulties in coding
   - don't discuss problems immediately when they occur in person or over email, make dedicated time for it in everyone's schedule
   - have one document with an agenda that everyone can edit where people add issues they have
   - in the description of the coding issue, be very explicit and clear what exactly the problem is and what information you already have
   - keep meeting notes as well as an agenda
   - make the person keeping the notes and the person chairing the meeting two different people
   - for meetings, focus on problem solving and stick to concrete issues (not hypotheticals)
   - see more on our problem solving workflow [here](https://github.com/grambank/grambank/wiki/Encountering-coding-problems-and-solving-them)

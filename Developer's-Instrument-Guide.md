> This guide reflects a typical workflow and best practices used by Loris developers at the MNI.  Some specifics such as git workflow steps may not apply to all projects and implementations. 

##Should this instrument be coded?
1. An instrument should likely be coded manually in PHP if it involves:
  * dependencies between fields (rules)
  * special data formats or restricted types
  * special scoring
  * look-up tables (t-scores etc)
  * age-dependencies in administering the instrument
2. Has it been coded before? [link to instruments list] 

##Developer Workflow
1. Before getting started...
  1. Get the entire PDF/paper copy, including any “lookup” tables used for scoring/normalization.
  1. Clarify requirements: which sections of the questionnaire to include/omit. Typically, administrative details included on the original form can be ignored, but instructions that will be helpful for the examiner might be included. 
  1. How will all your fields map to the element types allowed by Loris form (beta!) (also see here for a list of allowed elements) 
  1. Does your instrument require certification? Are there certified examiners?  Can/should users be certified as examiners for this instrument using the [[Training module]]?
2. Create a new git branch based off the up-to-date branch for your [project-specific repo](https://github.com/aces/Loris/wiki/Code-Customization#the-project-directory).
3. [Create an instrument](https://github.com/aces/Loris/wiki/How-to-Code-an-Instrument) in the project/instruments/ directory
4. [Insert the Instrument](https://github.com/aces/Loris/wiki/Instrument-Insertion)
  1. Add database records for your new instrument
  1. Create and source the instrument sql file into your database. 
5. [Front end testing](https://github.com/aces/Loris/wiki/instrument-Testing-and-Troubleshooting)
  1. Populate a record for a dummy candidate using assign_missing_instruments
  1. Test in your virtual machine to see if it works.
6. Push branch and create pull request to your project-specific repo, how → link. Assign relevant tags and tester.
7. Update any management documents, add a category to your bug tracker utility.

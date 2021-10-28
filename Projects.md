Welcome to the project page of Brainhack Western 2021! Please post a short description of your projects below.

### Table of contents
The projects are ordered based on when participants added them. Here's an alphabetical list if you're here browsing. Make sure to add your own when you update this wiki page.

* [BIDS - Creating the events.tsv file](#bidsevents)
* [confounder: A BIDS/fMRIPrep app to help users decide which confounds should they include in their task-based GLM model](#confounder)


***

### Projects

**BIDS - Creating the events.tsv file** <a name=bidsevents></a> \
Suzanne Witt (switt4)

While most of the steps to create a valid BIDS (Brain Imaging Data Structure) directory can be automated, the events.tsv file containing all of the experimental task information still needs to be largely dealt with manually.  Making this process a bit more difficult is that for tasks that cannot be easily parameterized using just reaction time and correct responses, the current documentation is limited.  For this project, I would like to gather anyone who is at the point of needing to create events.tsv file(s) for their own study and work on creating more user-friendly documentation for creating the events.tsv file with more real-world examples.  And, if we decide it is needed, we will develop the framework for an app that will help researchers take their existing experimental output files and create a valid events.tsv file. 

**[Placeholder]

[Placeholder text]

**confounder: A BIDS/fMRIPrep app to help users decide which confounds should they include in their task-based GLM model** <a name=confounder></a> \
Suzanne Witt (switt4)

I have built a BIDS/fMRIPrep app, confounder, that helps users make informed decisions about which confounds they should include in a first-level, task-based fMRI GLM to optimize model-fit.  Experimental confounds are included in first-level GLMs in an effort to control for noise.  The confounder app calculates regional R^2 model fit for task-based fMRI data, comparing different models including different sets of experimental confounds.  The functionality of the app is in place, however, one of the key aspects of a useful BIDS app is a clear output report, typically formatted as an html file.  My project is to take the graphs and numeric information exported by the confounder app and turn these files into a single, understandable html file.

**Anatomical Fiducial (AFID) Web App** <a name=afid></a> \
Patrick J. Park, Tristan Kuehn, Jonathan C. Lau and anyone else interested!

We will be working on further developing a web app for validating the placement of fiducials on anatomical landmarks. While an initial proof-of-concept web page has been deployed, we will be working on improving the following features (also up for new suggestions):
current link available at http://fidvalidator.pythonanywhere.com/

* database construction
* visualization
* migration to heroku
* Tools used: Flask, Postgres, JavaScript etc. 

**Generating Seed-Based Heritability Maps of the Cortex** <a name=seed-cortex></a> \
Nadia Blostein

**Is deeper better?** <a name=deepnet></a> \
Marieke Mur, Ehsan Tousi
Congratulations, you're creating dataset for use in the classroom! But how do you do it? These instructions will give you a starting place.

CURRENT REQUIREMENTS

* You must have the MEME development environment installed
* Use Visual Studio Code (VSC)

**I recommend using Visual Studio Code and its built-in terminal.**

* Run Visual Studio Code
* FILE->OPEN WORKSPACE `meme-boilerplate.code-workspace` in the repo
* type `CTRL ~` (tilde) to open the terminal, which will have a working path in the root level of the repo

## 1. Creating a Blank Database in the Dev Environment

Add a new dataset after backing-up the old one by:

* Find the `src/system/datasets` directory (tip: use VSC's file explorer). You'll see three dataset directories.
* The electron run-time database is called 'meme'. Rename it (tip: select in VSC and right-click for rename option)
* Duplicate the `_blank` dataset directory (tip: select the dir, then CMD-C CMD-V to create `_blank copy`)
* Rename `_blank copy` to `meme`

## 2. Developing your Resources in the Dev Environment

* Using VSC, edit the various `.db.js` files in the `src/system/datasets/meme` directory.
* Make sure that `runtime/meme.loki` doesn't exist by executing `npm run clean` in the VSC terminal window (`CTRL ~`)
* Use `npm run electron` in the VSC terminal window to load the MEME dataset
* Everytime you change a dataset file, you must run `npm run clean` before `npm run electron` to reset the database if you want to see the changes. **That will erase any saved models you may have.**

You also 

## 3. Packaging the Datasets for the Electron App

* Once you have your `.db.js` files set correctly in the `datasets/meme` directory, you can package them into an electron app using `npm run package`. This creates the standalone app bundle in `dist/meme-darwin-x64/meme.app`
* DO NOT MOVE THE APP BUNDLE, as the following instructions depend on it being where it is.
* To test that the model is correct, use `npm run app` or double-click the app in the Finder to launch the server. The Electron window will appear, and you can point browsers to it.

## 4. Managing the Meme.App Bundle Data

Currently there is no automatic ways to handle resetting the app's internal database through a button. However, you can **edit the app bundle directly.**

* make sure meme.app isn't running
* in VSC, use the file explorer to browse to `dist/meme-darwin-x64/meme.app/Contents/Resources/runtime`
* delete the `meme.loki` file
* use `npm run app` or double-click the meme.app again to test

This will force the meme database to be rebuilt from the dataset files that are included in the app bundle. 

While you can also edit those files in `meme.app/Contents/Resources/app/system/datasets`, I recommend against it because of the possibility of losing those edits. Go back to step 2.

## 5. Deploying the Finished Package

Each app is its own self-contained world, with its own datasets to initialize from and its own meme.loki database.

* When everything looks good in your Meme.App, copy it to another directory so it is not erased by the `npm run clean` command. 
* Rename it appropriately

## Technical Reference

See [Dataset Management](https://gitlab.com/inq-seeds/boilerplate/-/wiki_pages/Dataset-Management)

## Alterate Way of Editing App Bundle Files

CTRL-CLICK the app icon and choose SHOW PACKAGE CONTENTS

![meme-app-open-contents](uploads/d20114e92a38864ea4f1929f74aebb95/meme-app-open-contents.png)

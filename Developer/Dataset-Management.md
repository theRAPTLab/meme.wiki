*Excerpted from [merge 46](https://gitlab.com/inq-seeds/boilerplate/merge_requests/46) and [merge 58](https://gitlab.com/inq-seeds/boilerplate/merge_requests/58) with additional notes*

## Overview

Dataset management is a little complicated for historical reasons as we had different needs:
* In early development, there was no UI for creating and editing the different database tables being used, so we would dynamically populate a Loki database from `*.db.json` files.
* Later in development, we needed a way to reliably spin up specific database states for testing, so with each `npm run dev`, the database was re-initialized.
* For production and piloting with students we needed a database that would save student values and persist between runs.  Yet we also needed  a fallback to create a new DB if one didn't already exist, so for production scripts, if `meme.loki` did not exist, the app would automatically generate one from the `*.db.json` files in `system/datasets/meme/*`.

These different approaches are reflected in the different startup methods.

| for | command | built from  | database file |
| --- | ---     | ---         | ---           |
| Development | `npm run dev` | `system/datasets/test/*.db.json` | `runtime/test.loki`* |
| Electron Debug from Command Line -- *does not rebuild* | `npm run electron` | `meme.loki` or if not exist, `system/datasets/meme/*.db.json` | `runtime/meme.loki`* |
| Production from Command Line | `npm run app` |  `meme.loki` or if not exist, `system/datasets/meme/*.db.json`  | `runtime/meme.loki`* |
| Production from Electron App | Double-click `meme.app` |  `meme.loki` or if not exist, `system/datasets/meme/*.db.json`  | `runtime/meme.loki`* |

* NOTE historically the `runtime` directory was in `repo_directory/runtime`.  With the Electron code signing release (as of April 2023), the runtime directory for the built Electron app is in `~/Documents/MEME/db`.


## Running MEME

For development, we often want to **reinitialize** the database for each run so we can reliably reproduce errors. The following commands are run from the Terminal at the root of the repository:

1. **npm run dev** - uses the `system/datasets/test` dataset, **reinitializing** the `runtime/test.loki` database file on each run. 
2. **npm run electron** - uses the `system/datasets/meme` dataset, initializing `runtime/meme.loki` *ONCE* only if `meme.loki` is not present. After that, the `meme.loki` file is retained. 

For student trials, we want to **retain** data between runs.

3. **npm run app** - uses the **virtual filesystem** inside the `meme.app` bundle, located in `meme.app/Contents/Resources/runtime/meme.loki`. As with (2), the .loki file is created if one doesn't exist, using the dataset from `meme.app/Contents/Resources/app/system/datasets/meme`. The meme "app bundle" is created in `repo_directory/dist/meme-darwin-x64/ when you use **npm run package**.
4. "double-click electron app" - Same as (3), but without debug console information. You can find the directory of the app by opening a Terminal window and dragging the app icon onto it.


## Locating Data

The **INITIAL DATASETS** are located in different places depending on which run mode you are using:

* If you are using **run dev** or **run electron**, the `datasets` directories is in `repo_directory/system/datasets`. 
* If you are running the **packaged app** through **run app** or double-clicking, the  `datasets` directory is located in `meme.app/Contents/Resources/system/datasets`. 

The **RUNTIME DATABASE** and **LOG FILES** are located as follows:

* If you are using **run dev** or **run electron**, the `runtime` directory is in `repo_directory/runtime`. You'll find the appropriate `.loki` files here (test.loki or meme.loki) and `logs` folder here. 
* If you are running the **packaged app**, the `runtime` directory is in `meme.app/Contents/Resources/runtime`

Note: 'meme.app' is the application file, which MacOS treats as a folder inside a virtual filesystem. You can use the terminal to `cd` into it to access the datafiles and copy them out for backup. Editing the files may work as well, but we haven't tested this.

## Backing-up Data

You can make copies of the `datasets/meme` directory and `runtime/meme.loki` file to back-up a given dataset if you are using the **npm run electron** method of running MEME.

If you are running the packaged app using **npm run app** or double-clicking the Meme.app icon, the app itself able to make **copies** of the app, and it will retain its data. You can have a different app instance for each classroom, for example.



---
# APPENDICES

## Which Datasets are Active When?

For **run dev**, the `test` dataset is used from `system/datasets/test`. For all other current run modes, the `meme` dataset is used.

## Overriding the Default Dataset

It is now possible to **reset the database** using **different named datasets**. 

The default datasets are:

* `system/datasets/test` used in the **dev** run mode to reset the database to a known state every time the server is run. 
* `system/datasets/meme` is used in all other cases to create the database if the `runtime/meme.loki` doesn't exist. After that, the database is loaded as-is on every server run. 

**For typical use**, to enable the persistent database you will use ANY RUNMODE except for 'npm run dev' which always erases the database with the contents of the `test` dataset. 

* If you prefer the convenience of runtime files in the repo, use `npm run electron`
* If you are using the packaged MEME app, then you'll either use `npm run app` or double-click the meme.app application icon in Finder. To extract the data, you have to dig into the virtual filesystem (see 

*NOTE* You do NOT need to use `npm run package` to use `npm run electron`. This does not run the packaged app, but instead uses a precompiled generic electron binary for debugging. 

The datasets are used ONLY for initialization of the LokiJS database files located in the `runtime/` directory. They are named based by dataset (e.g. 'runtime/test.loki' is initialized with the contents from 'system/datasets/test).

Additionally, you can **override the dataset** by specifying the `DATASET` environment variable on the command line. For example, to load the 'meme' dataset in developer mode you would type the following on the command line.
```
$ DATASET='meme' npm run dev
```

When you **clean the system** using `npm run clean`, this removes the contents of the `runtime` directory. 
* In developer mode: The database will be loaded with the contents in the `test` dataset directory, as it normally does, every time the server is started.
* In electron debug mode: After `npm run clean`, MEME will detect the missing database collections and initialize them from the `meme` dataset directory one time. After that, the database will retain information normally in the `runtime/meme.loki` file
* You can **make duplicates of the dataset directories** using the Finder if you want to have several versions for testing.
* You can also **rename the `meme` dataset directory** to something else so you can swap-in another one. 

IMPORTANT!

> The **runtime** directory stores the *live database and logs*, while the **datasets** directory is only used to pre-populate the database when needed (testing). 

> **Don't run `npm run clean` if you have data you want to keep! It will ERASE it all with no way to get it back!**

## Technically how does this work?

The `server-database.js` module initializes the appropriate LokiJS file for the run mode. This file is autoupdated 3 seconds after every database change, and is stored in the appropriate `runtime` directory. 

The files in a typical dataset directory have the extension `.db.js` and export their content as a CommonJS module using `module.exports`. Currently each file corresponds to one of the ADMDATA or PMCDATA properties as follows:
```
dataset/
  meme/
    classroomResources.db.js
    classrooms.db.js
    criteria.db.js
    groups.db.js
    models.db.js
    ratingsDefinitions.db.js
    resources.db.js
    sentenceStarters.db.js
    teachers.db.js
```

After the database instance is loaded by LokiJS, we determine whether to (1) reset the database from the corresponding `dataset` *OR* (2) use the database as-is.



*Excerpted from [merge 46](https://gitlab.com/inq-seeds/boilerplate/merge_requests/46) and [merge 58](https://gitlab.com/inq-seeds/boilerplate/merge_requests/58) with additional notes*

For development, we often want to **reinitialize** the database for each run so we can reliably reproduce errors. For student trials, we want to **retain** data between runs. The way the database is initialized or reset depends on the **run mode** you are using:

1. npm run dev - DEV MODE - uses the `system/datasets/test` dataset, reinitializing the `runtime/test.loki` database file every time the command is run.
2. npm run electron - DEV MODE - uses the `system/datasets/meme` dataset, initializing `runtime/meme.loki` *ONCE* only if `meme.loki` is not present.
3. npm run app - STUDENT TRIAL DEBUG MODE - uses the *virtual filesystem* inside the `meme.app` bundle, located in `meme.app/Contents/
4. "double-click electron app" - STUDENT TRIAL STANDALONE MODE - 

For student trials, you will probably be using either RUN MODE 2 or RUN MODE 4. 

## WHERE DATA IS KEPT

The active database is a `.loki` file located in the `runtime` directory of dev mode and in the app bundle in 

The `server-database.js` module initializes the default LokiJS file stored in the `runtime` directly. Currently, this is hardcoded to 'meme' but in the future will be settable by teacher, classroom, or location depending on the needs of the researchers for data segmentation. In the current build, however, the file is `runtime/meme.loki`. 

After the database instance is loaded by LokiJS, we determine whether to (1) reset the database from the corresponding `dataset` *OR* (2) use the database as-is:



## DATASET INITIALIZATION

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

## HOW IT WORKS

The `server-database.js` module initializes the default LokiJS file stored in the `runtime` directly. Currently, this is hardcoded to 'meme' but in the future will be settable by teacher, classroom, or location depending on the needs of the researchers for data segmentation. In the current build, however, the file is `runtime/meme.loki`. 

After the database instance is loaded by LokiJS, we determine whether to (1) reset the database from the corresponding `dataset` *OR* (2) use the database as-is:


### Loading different datasets

It is now possible to **reset the database** using **different named datasets**. Currently there are three datasets provided:

* `system/datasets/test` is used to reset the database every time the server is run in **developer mode** using `npm run dev`
* `system/datasets/meme` is used to initialize the database *ONCE* when running in **Electron debug mode** `npm run electron`
* `system/datasets/_blank` is an empty model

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
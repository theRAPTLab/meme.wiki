References: [merge 46](https://gitlab.com/inq-seeds/boilerplate/merge_requests/46) and [merge 58](https://gitlab.com/inq-seeds/boilerplate/merge_requests/58)

This is the current information, excerpted from merge 58:

## FEATURE: DATASET MANAGEMENT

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
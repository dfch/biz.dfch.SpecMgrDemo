# docs

The specmgr documents of the project, one folder for each type: `dec` (decisions), `gol` (goals), `prb` (problem statements), `qa` (questions and answers), `req` (requirements), `rsk` (risks), `sop` (procedures), `sysrs` (system requirements specifications), `txt` (free text), `uc` (use cases) and `vcr` (verification case records). The Engineering Handbook in `txt/` is the index.

The path of a document is `<type>/<language>/<shard>/<file>.md` (specmgr 0.39.0 and later). The language is `en` for the source document. The shard is the first two characters of the identifier, for example `req/en/1c/req-1ca335d7-...md`. A variant in another language (`de`, `fr`) is in its own language folder with the same shard and file name. `specmgr lint` (`just validate`) stops a document at another place and prints the command to move it.

Change a document with the specmgr tools, and do not change the front matter by hand.

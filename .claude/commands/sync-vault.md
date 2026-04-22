Sync the bookmark vault: pull any new X bookmarks via `fieldtheory sync`, then export them as individual markdown source notes via `fieldtheory md`.

Steps:

1. Run `fieldtheory sync` and capture the output. Report the new-bookmark count.
2. Run `fieldtheory md` (no flags — default is incremental, only exports new bookmarks).
3. Report where new source notes landed (path: `~/.ft-bookmarks/md/`) and the count of new files created.
4. If nothing new, just say "already in sync" and the current bookmark total.

Don't do anything else. This command is strictly the sync + export step — MOC building is a separate command.

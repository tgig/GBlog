# GBlog

The source for [travis.giggy.com](https://travis.giggy.com), a site that visualizes my odd method of taking notes and connecting thoughts.

It is a Rails 7.1 app (Ruby 3.2.2, SQLite). It serves a snapshot of my notes as linked pages, with a D3 graph of how they connect.

## How content gets here

Publishing is manual. Nothing syncs automatically, and there is no GitHub Action.

```
~/Documents/GNotes/miki      Notes, written in Obsidian (not a git repo)
        |  rsync
lib/assets/nodes             Copy of the notes, committed to this repo
        |  rails pages:load
db/production.sqlite3        Built database, committed to this repo
        |  git push, then git pull on the server
travis.giggy.com             Reads only the database
```

`rails pages:load` deletes every page and link, then rebuilds them from the Markdown files:

- The filename becomes the title, and the top-level folder becomes the category.
- `source:` and `relevant:` at the top of a note, plus any `[[wiki links]]` in its body, become links between pages.
- Pages are ranked by their incoming links.

A `[[link]]` must exactly match another note's filename (without `.md`). If it doesn't, its text is dropped from the page. The task prints "link not found" for each one.

The task also reads `lib/assets/posts`, but posts are not currently published.

## Development

```
bundle install
rails pages:load
rails s
```

## Publish

**This repo is public.** Copy only the `miki` folder, never all of `GNotes`, which also holds private notes.

1. Preview the copy. `--delete` removes notes here that no longer exist in `miki`, so check the list first. Keep the trailing slashes.

   ```
   rsync -avhn --delete --exclude .DS_Store ~/Documents/GNotes/miki/ lib/assets/nodes/
   ```

2. Run it again without the `n` to copy the files.

   ```
   rsync -avh --delete --exclude .DS_Store ~/Documents/GNotes/miki/ lib/assets/nodes/
   ```

3. Rebuild the production database.

   ```
   RAILS_ENV=production rails pages:load
   ```

4. Review, commit and push.

   ```
   git status
   git add lib/assets/nodes db
   git commit -m "Update content"
   git push
   ```

5. Update the server.

   ```
   ssh redatavpn
   screen -r gblog              # Attach to the running site
   # Ctrl-C to stop the server
   git pull
   RAILS_ENV=production rails s
   # Ctrl-A, then D to detach
   ```

6. Reload the site and check that the new content is there.

## Related repos

- [tgig/gigablog](https://github.com/tgig/gigablog): the previous version of this site (Python, hosted on S3). No longer used.
- [tgig/Miki](https://github.com/tgig/Miki): used to feed notes to the old site automatically. Its content dates from July 2023, and it does not feed this site.

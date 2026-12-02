# Job board starter

A small job board for an insiderOne work sample. It is made up: the jobs and
companies are not real.

## Run it

You need Node 20 or newer. There are no packages to install.

```
npm start      # then open http://localhost:3000
npm test       # runs the tests in test/
```

## What is here

- `server.js`: the web server. `GET /api/jobs?q=` lists jobs, `GET /` serves the page.
- `lib/jobs.js`: reading and searching the jobs. Pure functions.
- `jobs.json`: the jobs.
- `public/`: the page and its script.
- `test/`: tests, using Node's built-in test runner.

## Saved jobs

### What I built

Students can save jobs and come back to them.

- Each job in the list has a **Save** button. It turns into a disabled **Saved** once the job is saved.
- A **Saved jobs** list at the top of the page shows saved jobs, each with a **Remove** button.
- The API behind it:
  - `POST /api/saved` with `{ "jobId": "j2" }` saves a job. It returns 201 with the job, or 200 if it was already saved, so there is never a second copy.
  - `GET /api/saved` lists the saved jobs, oldest save first.
  - `DELETE /api/saved/:jobId` removes one (204).
  - Errors are JSON like `{ "error": "No job with id \"nope\"" }`: 404 for an unknown job id or removing a job that is not saved, 400 for a body that is not JSON, 413 for a body over 10 KB.
- Saved jobs are kept in `data/saved.json` (created on first save, ignored by git), so they stay after a reload or a restart.

New code: `lib/saved.js` (the store), routes in `server.js`, the page in `public/`.

### Run it and test it

```
npm start      # then open http://localhost:3000
npm test       # 16 tests: the starter's 3 plus the new ones in test/
```

The tests write to a temporary folder, never to `data/saved.json`. Set `SAVED_FILE=/some/path.json` to keep the file somewhere else.

### One decision, and why

The file stores only job ids, not copies of the jobs. The job details are always read from `jobs.json`, so a saved job can never show an old stipend or title if `jobs.json` changes, and the file stays tiny. The cost is that an id that disappears from `jobs.json` quietly drops out of the saved list. For a list of internships I think that is the right behaviour.

Two smaller choices: changes to the file run one at a time (so two quick clicks cannot overwrite each other) and the file is replaced whole with write-then-rename (so a crash cannot leave half a file). Both have tests or are covered by one.

### What I would do next

- Saved jobs are shared by everyone using the server. The first real step is a student sign-in, with one saved list per student, which would mean moving from a JSON file to a small database.
- Test the page itself in a browser (for example with Playwright). Right now the API is tested but the button clicks are checked only by hand.
- Show a short "Saving..." state, and keep the Save button working if the network drops.

### AI use

An AI assistant (Claude) wrote the first version of `lib/saved.js`, the new routes in `server.js`, the page changes and the tests, and drafted this section. The starter files were kept as they were except where the feature needed changes. I have not edited the generated code by hand yet; replace this line with what you changed.

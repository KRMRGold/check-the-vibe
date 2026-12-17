# Development guide

## Requirements

- Node.js 22.17.0 or newer
- npm
- Git

SQLite is embedded through better-sqlite3; no separate SQLite server is needed.

## First-time setup

Run these commands from the repository root:

```bash
npm ci
npm run test:unit
npm run test:e2e
npm run package:smoke
```

The repository includes package-lock.json; use npm ci for reproducible installs.

## Run the app

```bash
npm start
```

## M0 checks

- Unit tests: npm run test:unit
- Electron/Playwright smoke test: npm run test:e2e
- Unpacked Electron Forge package: npm run package:smoke
- All tests together: npm test

The test suite runs in fixture mode and does not make live provider requests.

## Provider mode

CTV_PROVIDER_MODE defaults to fixture. Set it to live only when a later milestone explicitly requires live provider access.

## Implementation and verification

See [Maintenance](MAINTENANCE.md) and [Test record](TEST_RECORD.md) for milestone status and verification evidence.

## M2: Local FMA metadata comparison

This optional research utility compares the fixed 10-track sample against the Free Music Archive metadata. The dataset stays on your machine and is not committed to Git.

1. Download the official FMA metadata archive from the source linked in [Test record](TEST_RECORD.md).
2. Put the ZIP at `data/cache/fma_metadata.zip` (this directory is git-ignored).
3. Extract it so `tracks.csv` and `genres.csv` are directly inside `data/cache/fma_metadata/`. If the archive creates an extra nested folder, pass the folder that actually contains those two CSV files.
4. Run:

   ```powershell
   npm run compare:fma -- --data-dir .\data\cache\fma_metadata
   ```

5. Inspect `results/fma-comparison.json`. The generated results are also git-ignored; share that small file separately if you want the results reviewed.

The utility reads only `tracks.csv` and `genres.csv`. It does not read `echonest.csv`, `features.csv`, audio files, or make network requests. Matching is normalized exact title + artist. A title-only match is reported as a candidate and is never accepted automatically. User-provided titles that are uncertain remain unchanged in the sample file at `data/samples/fma-sample-10.json`.

Run utility tests with:

```powershell
node --test test/unit/fma-metadata.test.js
```


## Steps

### Overview

1. Build CSS on `main`.
1. Build CSS on relevant branch to test. 
1. Confirm that built files have expected difference (if any is expected).

### Unabridged

1. Checkout `main`:
    - `git checkout main`
1. Install dependencies: `npm ci`.
1. Build CSS: `npm run build`.
1. __Confirm there is *no* error output.__
1. Copy built CSS to temporary directory for comparison:*
    - `cp -r dist dist.test`
1. Add/stage the new `build.test` directory (so you can compare them when it changes):
    - `git add dist.test`
1. Checkout the branch to test.
1. Install dependencies: `npm ci`.
1. Build CSS: `npm run build`.
1. __Confirm there is *no* error output.__
1. Overwrite previously copied built CSS with copy of newly built CSS:\*†
    - `rsync -a --delete dist/ dist.test/`
1. Review diff of `build.test/`'s files in working directory to staging/index.
    - `git diff`
1. Ensure only _expected differences_‡ appear.

---

<details><summary>Footnotes</summary>

\* This is done so you can later compare the changes between built files on two branches using `git diff` (n.b. you copy the `build` directory so it can be tracked with Git _because the `build` directory is ignored by Git_).

† [Use `rsync` to avoid OSX `cp` issues.](https://stackoverflow.com/a/53349667/11817077)

‡ Refer to the PR or issue which linked you to this guide.

</details>
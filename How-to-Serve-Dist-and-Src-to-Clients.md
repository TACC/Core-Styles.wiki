## Summary

How to serve built stylesheets and source code to different clients?

Clients Using `/dist` Folder:
- https://github.com/TACC/tup-ui
- [TACC/Core-Portal](https://github.com/TACC/Core-Portal)

Clients Using `/src` Folder:
- https://github.com/TACC/Core-CMS

## Options

### A. ❌ Separate Repo

_high maintenance, thus high barrier to entry_

1. npm install the source repo
    - ⓧ extra steps to test on client using just dist
1. fork the source repo
    - ⓧ extra steps to test on client using just dist
    - ☞ minimal diff
    - ☞ un-`.gitignore` the dist

### B. ❌ Separate Package

_high maintenance, premature overhead_

1. separate repo
    - ⓧ see above
1. protected branches
    - ⓧ unintuitive maintenance
    - ☞ minimal diff
    - ☞ un-`.gitignore` the dist
1. monorepo
    - ⓧ nx, npm workspaces, lerna, etc.

### C. ✅ Separate Directory

_low barrier to entry_

1. commit both `/src` and /dist`
    - ⓧ must suffer noisy diffs
    - ✓ easy to do and understand
    - ✓ easy to replace with future solution

# Stop `ffmpeg_test` from losing its browser on a cache hit (#117)

Two versions of `puppeteer` are installed: one in the root `node_modules`, used by `mulmocast`, and an older one inside `packages/mulmocast-vision`. Each downloads its own Chrome in its postinstall script.

The job cached only the root `node_modules`. After a cache hit, Yarn does not run the root postinstall again, so the Chrome that `mulmocast` needs is missing. `npx puppeteer browsers install chrome` does not help: the root `.bin/puppeteer` link points to the older copy.

Linux passes because its browser folder is cached as well. The macOS and Windows cache steps name folders that `puppeteer` does not use.

Fix: do not cache `node_modules` or the browsers in this job. The Yarn download cache from `setup-node` stays, and every run installs the browsers that match the lockfile.

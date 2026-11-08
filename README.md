# Gravel, patched builds

Signed builds of [Gravel](https://github.com/david-cant-code/pebble-app-degoogled) with the patches
from [consnop/pebble-app-degoogled](https://github.com/consnop/pebble-app-degoogled) (`pipeline` branch).
Follow this repo's releases with [Obtainium](https://github.com/ImranR98/Obtainium).

These builds are signed with their own key, so they can't update the F-Droid build of Gravel: switching
means uninstalling it first (back up the Notebook) and pairing the watch again.

`.github/workflows/sign.yml` picks up each new unsigned build from the fork and signs it only if
its patch id (the part after `-consnop-`) is listed in `approved-patches.txt`, so new upstream
versions flow through on their own while changed patches wait for a commit here. It downloads the
APK only and runs none of its code.

I now use VSCode profiles for storing settings which get backed up to the cloud.
Therefore we don't need VSCode settings files stored here for usage and they were
removed in commit `28eb8a1`.

However, there are cases where I can't login to my VSCode profile, like on a work
computer, but I still want access to my shortcuts and settings.

The way I'm handling this now is to periodically dump my settings and keyboard shortcut
files to this dotfiles repo which I can pull down from machines where I can't
use my profile.

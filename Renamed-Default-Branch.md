## History (of renaming default branch to 'main')

The MapServer Project Steering Committee (PSC) has [voted](https://lists.osgeo.org/pipermail/mapserver-dev/2021-January/016334.html) in January 2021 to rename the default 'master' repository to the less-insensitive name of 'main', for all of the projects under the Github "[MapServer organization](https://github.com/MapServer)" umbrella.  All repositories were switched to 'main' as the default branch, on 2021-01-15.

Github recently made this renaming more straightforward (https://github.com/github/renaming).

## Updating your fork on Github

If you have forked one of the MapServer project's repositories, you may receive a notice on your Github project page such as:

<kbd><img src="http://download.osgeo.org/mapserver/docs/github-images/renamed-parent-repository-notice.png" align="right"/></kbd>

Execute the following steps to rename your fork's default branch to 'main':

**Step 1: Click on the "Settings" link (top / right of your forked repository page)**

<kbd><img src="http://download.osgeo.org/mapserver/docs/github-images/project-settings-updated.png" /></kbd>

**Step 2:  Click on "Branches" in the left panel**

<kbd><img src="http://download.osgeo.org/mapserver/docs/github-images/settings-branches.png" /></kbd>

**Step 3:  In the "Default Branch" section, click on the edit tool (right-side)**

<kbd><img src="http://download.osgeo.org/mapserver/docs/github-images/default-branch-edit.png" /></kbd>

**Step 4:  Type 'main' and click 'Rename branch' button**

<kbd><img src="http://download.osgeo.org/mapserver/docs/github-images/rename-branch-updated.png" /></kbd>

## Updating your local clone or local fork

Locally, execute the following 4 git commands to make sure that your clone's origin will be the new 'main' branch:

```
  git branch -m master main
  git fetch origin
  git branch -u origin/main main
  git remote set-head origin -a
```

<kbd><img src="http://download.osgeo.org/mapserver/docs/github-images/default-branch-renamed-steps-updated2.png" /></kbd>


# Test-Zenodo

This is just a test on whether a version number on Zenodo can be changed, i.e. the number itself, the link to github (and version number there) and the name of the zip file.

## Steps

On Zenodo:

[the three steps can be done in one "edit"]

1) To change version name:
- edit button (orange)
- "Version" v1.0 -> v0.1
- click "Publish" (click on "ok" in warning)

2) To change zip-file name (note, this only works within 30 days of publication)
- edit button (again)
- "Edit files" "Edit published files"
- "I want to update the files with a new version" : "no"
- [on GitHub go to release and download zip file. Rename it Test-Zenodo-v0.1.zip]
- upload this file in zenodo
- "publish" (again click ok at warning)

3) Change the link in the sidebar
- edit button (again)
- "Related works" -> "Indentifier" : update url
- "publish" : click through warnings



On GitHub:

1) change tag of release
- Releases -> click release
- click "pencil"
- create new tag v0.1
- click "update relase" 

2) delete Tag
- https://github.com/mauro3/Test-Zenodo/tags
- click "..." and delelet, click through the warning
  - Note:
    - on cloned copies this will keep tag v1.0
      To remove run `git fetch --prune --prune-tags origin`
    - this does not count as "rewriting history", thus everyone can just pull fine

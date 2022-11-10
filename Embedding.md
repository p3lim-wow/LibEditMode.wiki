Here are some ways of including the library in your addon.

### Automatic

Using an automated packager is the preferred method of embedding the library, as it takes out the overhead of maintaining the latest library version with the addon. By either using [CurseForge's](https://support.curseforge.com/en/support/solutions/articles/9000197281-automatic-packaging) or [BigWigs'](https://github.com/BigWigsMods/packager), you could use some simple metadata markup for retrieving dependencies.

Simply plop the this in to your `.pkgmeta` file and you're off to the races!

```yaml
externals:
  libs/LibStub: # required dependency
    url: https://repos.curseforge.com/wow/libstub/trunk
    tag: 1.0
  libs/LibDropDown:
    url: https://github.com/p3lim-wow/LibDropDown
    tag: latest
  libs/LibEditMode:
    url: https://github.com/p3lim-wow/LibEditMode
    tag: latest
```

See [this article](https://support.curseforge.com/en/support/solutions/articles/9000197281-automatic-packaging) for more information.

### Manual

Either by using [gitmodules](https://www.git-scm.com/docs/gitmodules), [subtrees](https://git-scm.com/book/en/v1/Git-Tools-Subtree-Merging) or manually [cloning](https://www.git-scm.com/docs/git-clone) or [downloading the archive](https://blog.github.com/2008-03-03-tarball-downloads/) and extracting, the library can be handled manually if you prefer that.

### TOC

In order for the library to load, it must be loaded from the addon.  
Here's an example TOC file:

```
## Interface: 100000
## Title: MyAddOn

libs\LibStub\LibStub.lua
libs\LibDropDown\embed.xml
libs\LibEditMode\embed.xml

...
```
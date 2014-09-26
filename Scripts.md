# This article is outdated, a python script is doing the job now. 

The Sprite Builder repository comes with several script to help build and code sign the app.

[__BuildDistribution.sh__](https://github.com/spritebuilder/SpriteBuilder/blob/develop/scripts/BuildDistribution.sh)

Will do a clean Release build of Sprite Builder and put it in *build/`. Generates all files first. App is not sandboxed. 

__Note:__ Requires a version parameter, like 1.1.

---

[__CodeSign.sh__](https://github.com/spritebuilder/SpriteBuilder/blob/develop/scripts/CodeSign.sh)

Will code sign the app and archives it. [More details](../CodeSigning).

---

[__CopyBuiltProduct.sh__](https://github.com/spritebuilder/SpriteBuilder/blob/develop/scripts/CopyBuiltProduct.sh)

tbd

---

[__CreateAllGeneratedFiles.sh__](https://github.com/spritebuilder/SpriteBuilder/blob/develop/scripts/CreateAllGeneratedFiles.sh)

Creates the `Generated/` folder with the two(Cocos2D and SpriteKit) template projects used by Sprite Builder. Generated version files.

__Note:__ Helpful to run after pulling a new revision from the repository without building the whole app again when developing and building yourself with XCode. 

__Note:__ Requires a version parameter, like 1.1.

---

[__GenerateTemplateProject.sh__](https://github.com/spritebuilder/SpriteBuilder/blob/develop/scripts/GenerateTemplateProject.sh)

Zips a template project found in the [`Support/`](https://github.com/spritebuilder/SpriteBuilder/tree/develop/Support) and copies it to `Generated/`. Will create a standard [`.gitignore`](https://github.com/spritebuilder/SpriteBuilder/blob/develop/Support/default_projects.gitignore) file bundled with the template project.

Used as a step to build Sprite Builder with `BuildDistribution.sh`

__Note:__ Requires a project name parameter, like SPRITEKITPROJECTNAME.





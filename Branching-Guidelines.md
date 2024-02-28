**main**: official release history (branch for production releases)<br>
**develop**: integration branch for features (branch for “next release” development)<br>
Supporting branch prefixes:<br>
**release/**<br>
**feature/**<br>
**hotfix/**<br>
**fix/**

When we work on a new feature, we will create it’s own branch. Instead of branching off main, we will branch off develop. When the feature is complete, it’s merged back into develop - never interacting directly with main.
When develop has enough features for our next release, we will fork a release branch off of develop. This kicks off our next release cycle, no new features are added - only bug fixes, documentation, release-oriented tasks. When we ship it, release is merged into main and tagged. Then, it must be merged back into develop because it may have progress since the release was initiated.
hotfix branches are for patching Production releases. It is the only branch that forks directly off main. When the fix is completed, it should be merged into both main and develop.

Summary:
1. A `develop` branch is created from `main`
2. A `release` branch is created from `develop`
3. `Feature` branches are created from `develop`
4. When a `feature` is complete it is merged into the `develop` branch
5. When the `release` branch is done it is merged into `develop` and `main`
6. If an issue in `main` is detected a `hotfix` branch is created from `main`
7. Once the `hotfix` is complete it is merged to both `develop` and `main`
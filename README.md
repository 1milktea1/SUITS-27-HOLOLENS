# SUITS-27-HOLOLENS

Team Unity project for NASA SUITS FY27 (HoloLens 2). MRTK3 hand input is already set up, so you can open the project and test with simulated hands right away.

Team Leads: Erica Zou and Andrew Bonilla

## Branches

- `main` is the shared, working version. Never commit to it directly. Changes go in through pull requests.
- Each subteam has one branch: `ui`, `navigation`, `procedures`, `geology`, `aia`. You work on your subteam's branch.

To see all branches: `git branch -a`. To switch: `git checkout <branch>`.

If you create your own branch to test things, name it `<yourname>-<subteam>`. Make it from your subteam branch:
```
git checkout <subteam>
git pull
git checkout -b <yourname>-<subteam>
git push -u origin <yourname>-<subteam>
```

## Project structure

```
Assets/
  Scenes/        starter scene (MRTK XR Rig + MRTKInputSimulator)
  <Subteam>/     your subteam's own scenes, scripts, prefabs
Packages/
  MixedReality/  MRTK3 core + input (.tgz), don't edit
  manifest.json  package list, ask before changing
ProjectSettings/
```

Keep your work inside your subteam's folder (for example `Assets/Navigation/`). Don't edit another subteam's files or the starter scene without asking.

## One-time setup

1. Install **Unity Hub** and **Unity 2022.3.62f2** exactly. Any other version will cause problems.
2. Install git (`xcode-select --install` on Mac) and **Git LFS** (https://git-lfs.com), then run `git lfs install`.
3. Clone the repo:
   ```
   git clone https://github.com/1milktea1/SUITS-27-HOLOLENS.git
   cd SUITS-27-HOLOLENS
   ```
4. Switch to your subteam branch. If it doesn't exist yet, one lead creates it from `main`:
   ```
   git checkout main
   git pull
   git checkout -b <subteam>
   git push -u origin <subteam>
   ```
   Everyone else then runs `git checkout <subteam>`.
5. In Unity Hub, click **Add > Add project from disk** and pick the cloned folder. The first open takes a while.

## Every time you start working

**Close Unity first**, then pull your branch and bring in the latest `main`:
```
git checkout <subteam>
git pull
git pull origin main
```
Fix any conflicts, then open Unity.

## Saving and pushing your work

Save in Unity (Cmd/Ctrl+S), then:
```
git status
git add .
git commit -m "Short description of what you changed"
git push
```
Commit small and often. Check `git status` before committing. You should never see `Library/`, `Temp/`, `Logs/` or `UserSettings/` (the .gitignore handles this).

## Getting your work into main (pull request)

1. Pull `main` into your branch and make sure the project opens and runs with no errors.
2. On GitHub, click **Pull requests > New pull request**. Set **base: `main`** and **compare: `<subteam>`**.
3. Describe what you changed and ask your subteam leads to review.
4. After it's approved and merged, everyone pulls `main` again.

## Unity rules

- **Always commit `.meta` files.** Every asset has one. Missing `.meta` files break references for everyone.
- **Rename, move and delete assets inside Unity**, never in Finder or File Explorer, so the `.meta` files stay with them.
- **Don't work in the same scene as another person.** Scenes merge badly. Use your own scene and turn shared pieces into prefabs.
- **Close Unity before pulling, switching branches or merging.**
- **Don't upgrade Unity or packages.** If Unity offers to upgrade the project, click no and tell the team.
- **Big files** (images, models, audio, video) go through Git LFS automatically. Keep them small.
- **Merge conflicts in scenes or prefabs:** set up Unity Smart Merge once (Mac path shown, Windows is `C:\Program Files\Unity\Hub\Editor\2022.3.62f2\Editor\Data\Tools\UnityYAMLMerge.exe`):
  ```
  git config --global merge.unityyamlmerge.name "Unity SmartMerge"
  git config --global merge.unityyamlmerge.driver "'/Applications/Unity/Hub/Editor/2022.3.62f2/Unity.app/Contents/Tools/UnityYAMLMerge' merge -h -p --force %O %B %A %A"
  git config --global merge.unityyamlmerge.recursive binary
  ```

## Testing without the HoloLens

Open the starter scene and press **Play**. WASD moves and holding the right mouse button looks around. Hold **Left Shift** (left hand) or **Space** (right hand) and left-click to pinch. Building to the HoloLens 2 needs a Windows PC with the UWP module.

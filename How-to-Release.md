1. Create a branch: `git checkout -b version-bump` (This is needed to update all files that contain a version number because the master branch is protected)
2. Run `npm version (patch|minor|major) -m "Upgrade to %s"` This will automatically bump all versions (including root), create a tag, and commit everything.
3. Submit a PR on `version-bump` branch, merge and delete `version-bump` branch
4. Push the tag: `git push origin <tagname>`
5. Wait until binaries are uploaded to the automatically created (by Travis and Appveyor) draft, the draft will have the tagname as the title. This, by default, will never be automatically published.
6. Draft the release with extra info, put https://github.com/headsetapp/headset-electron/compare/OLD_TAG...NEW_TAG in the description
7. Publish 🎉

1. Run `npm version (patch|minor|major) -m "Upgrade to %s"` This will automatically bump all versions (including root), create a tag, and commit everything.
2. Push the tag `git push origin <tagname>`
3. Push the branch with `git push origin master`
4. Wait until binaries are uploaded to the automatically created (by Travis and Appveyor) draft, the draft will have the tagname as the title. This, by default, will never be automatically published. 
5. Draft the release with extra info, put `https://github.com/headsetapp/headset-electron/compare/OLD_TAG...NEW_TAG` in the escription
6. Publish 🎉
1. Run `npm version (patch|minor|major) -m "Upgrade to %s"` This will automatically bump all versions (including root), create a tag, and commit everything.
2. Push the tag with `git push origin <tagname>`
3. Wait until binaries are uploaded to the automatically created (by Travis and Appveyor) draft, the draft will have the tagname as the title. This, by default, will never be automatically published. 
4. Draft the release with extra info, put `https://github.com/headsetapp/headset-electron/compare/OLD_TAG...NEW_TAG` in the description
5. Publish 🎉
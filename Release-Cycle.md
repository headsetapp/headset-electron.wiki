1. Run npm version patch -m "Upgrade to %s" or minor or major instead of patch, depending on the type of version that's being released. This will automatically bump all versions (including root), create a tag, and commit everything.
2. Push the tag with git push origin <tagname> 
3. Wait until binaries are uploaded to the automatically created (by Travis and Appveyor) draft, the draft will have the tagname as the title. This, by default, will never be automatically published.
4. Draft the release with extra info, put v1.6.2...v1.6.3 in the description
5. Publish 🎉
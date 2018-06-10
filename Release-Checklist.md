* Create release draft
* Update license date range
* Set version in nuspec
* Set link to release notes
* Commit changes
* Run `nuget pack BuildPackage.nuspec`
* Run `git tag v0.0.0`
* Run `git push --tags`
* Attach nupkg to release notes
* Make release visible
* **Ensure nupkg looks good**
* Run `nuget push`
* Keep the `version` attribute in `master`s `a2modsource.json` as it is at first
* Gather your news info ...


* The update checker in the a2 ui always looks in to the **`a2modsource.json`** of a given `update_url`
* in the case of **GitHub** the URL is bent to the raw-repository from
  * `https://github.com/owner/reponame` to
  * `https://raw.githubusercontent.com/owner/reponame/master`<br>
  so it can also directly load the contents into json. Just as if you had the `update_url` pointing directly to the location of to `a2modsource.json`

That means that the `version` attribute in the `master` branches `a2modsource.json` directly points to a release considered as "latest".<br>This has the advantage that we could make it point to **any** release which does not have to be the "latest" one but it can also go wrong in different ways:
* You run the dev-version of the module, update the `version` attribute locally and press <kbd>Check for Updates</kbd>: It would backup your version and install the old version
* You check-in the updated `a2modsource.json` but did not yet create a release: <kbd>Check for Updates</kbd> would tell you there is news but there is nothing yet!
* You create a release and did not update the `a2modsource.json`: GitHub would pack the outdated `a2modsource.json` into the tagged zip for this release and it would **always** be outdated. And this is super bad! Needs to be avoided!

So in this scheme we cannot avoid the 2nd scenario, we just need to keep the time frame as small as possible.
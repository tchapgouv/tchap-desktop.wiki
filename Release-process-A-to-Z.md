A tchap-desktop release is always link to a tchap-web release.  Both versions need to stay aligned

1. Create a web version following those instructions https://github.com/tchapgouv/tchap-web-v4/wiki#release-process
2. Follow those steps describe here https://github.com/tchapgouv/tchap-web-v4/wiki#release-process
```
export TCHAP_VERSION=4.21.0
git checkout bump-$TCHAP_VERSION
# 1. Create a branch named "bump-to-4.21.0" 

git checkout -b bump-to-$TCHAP_VERSION master


./scripts/update-version.sh $TCHAP_VERSION

# Check that the release version date in package.json for the values tchap-web_archive_name in each environnement are correct
# Be sure that the values for each env in package.json are set as wished, they will be used by the build process
git add .
git commit -m "Bump to $TCHAP_VERSION"
git push origin bump-to-$TCHAP_VERSION

# Wait that the CI to run, it should generate a DEV version that can be used to test (can be found in the action summary artifact)

```
2. Create a PR
3. If everything is good, merge the PR
4. Go back to main branch and create tag
```
git checkout master
git pull
git tag tchap-$TCHAP_VERSION
git push origin tchap-$TCHAP_VERSION


```
5. This should trigger the CI to create the releases 
6. In the artifacts, you should find : 
- 3 files latest.json (latest_dev.json, latest_preprod.json, latest_prod.json) . They are used by the tauri autoupdater plugin
- *.sig, the sig files are also used for the autoupdater 
- A *_no_updater.msi version for windows in each environement

7. Create a web release in tchap-infra. It is in this process that the latest.json will be updated on our servers and trigger the autoupdate. You can find an exemple of PR in tchap-infra 


Note : there is a flag in tchap-infra to deploy tchap-web without deploying tchap desktop. 

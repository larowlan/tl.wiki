## Rebuilding a phar

Commit some changes.
Tag a release
```bash
git tag 0.0.9
```
Build the phar
```bash
box compile
```
Commit it
```bash
git add tl.phar
git commit -m "New binaries"
git push origin master
```
Push binary for version to gh-pages branch
```bash
git co gh-pages
git merge master
cp tl.phar downloads/tl-0.0.9.phar
# generate a sha1 hash
openssl sha1 tl.phar
```
edit manifest.json to add new entry
Commit and push
```bash
git add manifest.json
git ci "New binaries"
git push origin gh-pages
```
Visit the release page in Github and upload the binary with the tag suffix to the release

Wait a couple of minutes for build
```bash
tl self-update
```

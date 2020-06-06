## From upstream
https://github.com/vogtech/cicdenv is the upstream private repo.

publish.sh:
```bash
#!/bin/bash

set -eu -o pipefail
set -x

if [[ -d "cicdenv.git" ]]; then
    rm -rf "cicdenv.git"
fi
git clone --single-branch --bare git@github.com:vogtech/cicdenv.git
pushd cicdenv.git; git push --mirror git@github.com:cicdenv/cicdenv.git
popd; rm -rf "cicdenv.git"
```

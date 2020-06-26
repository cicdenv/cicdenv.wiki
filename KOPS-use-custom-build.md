Branch: `release-1.18`

## Build Setup
```bash
# aws scli
pyenv local 3.8.3
virtualenv .venv
. .venv/bin/activate
pip install awscli

# checkout
git clone --single-branch --branch "release-1.18" "https://github.com/kubernetes/kops.git"
cd kops
kops$

# golang tooling
kops$ gvm install "$(grep 'GOVERSION=' Makefile | cut -d= -f2)"

# bazel
curl https://bazel.build/bazel-release.pub.gpg | sudo apt-key add -
echo "deb [arch=amd64] https://storage.googleapis.com/bazel-apt stable jdk1.8" \
    | sudo tee /etc/apt/sources.list.d/bazel.list
kops$ sudo apt install "bazel-$(cat .bazelversion)" 
```

## Build
```bash
kops$ make

export S3_BUCKET_NAME="kops.cicdenv.com"
kops$ AWS_PROFILE=admin-main make dev-upload "S3_BUCKET=s3://${S3_BUCKET_NAME}/"
```

## Run
```bash
export AWS_REGION="us-west-2"
export S3_BUCKET_NAME="kops.cicdenv.com"

# 1.18.0-beta.1
export KOPS_VERSION=$(bazel run //cmd/kops version -- --short)
export KOPS_BASE_URL=https://s3-${AWS_REGION}.amazonaws.com/${S3_BUCKET_NAME}/kops/${KOPS_VERSION}/
kops create cluster <clustername> --zones us-east-1b
```

## Links
* https://github.com/kubernetes/kops/blob/master/docs/development/building.md
* https://kubernetes-kops.netlify.app/development/adding_a_feature/

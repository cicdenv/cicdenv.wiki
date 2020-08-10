## Purpose
The most recent Lambda runtime(s) have switched to Amazon Linux 2 and have far fewer binary packages installed.

Lambda layers can be used to supply binaries in `/opt/{bin,lib}`.

## yumda supported
* https://github.com/lambci/yumda

Example: `wireguard-tools` (Makefile):
```make
build:
	mkdir -p "$(CURDIR)/layer/bin"
	docker run --rm -v "$(CURDIR)/layer:/output" "lambci/yumda:2" \
	    bash -c '\
	yum install -y wireguard-tools; \
	cp /lambda/opt/bin/wg /output/bin; \
	'

test:
	docker run --rm -it -v "$(CURDIR)/layer:/opt" --entrypoint wg "lambci/lambda:python3.8" genkey
```

## From source
* https://github.com/lambci/docker-lambda

Example: `wireguard-tools` (Makefile):
```make
WG_TOOLS_VERSION = 1.0.20200513
build:
	mkdir -p "$(CURDIR)/layer/bin"
	docker run --rm -v "$(CURDIR)/layer:/output" "lambci/lambda-base-2:build" \
	    bash -c '\
	cat /etc/os-release; \
	yum install -y xz gcc make; \
	export PATH="${PATH}:/opt/bin"; \
	export LIBRARY_PATH="/opt/lib/gcc/x86_64-redhat-linux/7:/opt/lib:/usr/lib64:/usr/lib"; \
	export LD_LIBRARY_PATH="/opt/lib:/usr/lib64:/usr/lib"; \
	export LDFLAGS="-L/opt/lib"; \
	echo "/opt/lib" > /etc/ld.so.conf.d/opt.conf; ldconfig; \
	curl -Ls -o /tmp/wireguard-tools-$(WG_TOOLS_VERSION).tar.xz \
	    https://git.zx2c4.com/wireguard-tools/snapshot/wireguard-tools-$(WG_TOOLS_VERSION).tar.xz; \
	(cd /tmp; tar -xJf /tmp/wireguard-tools-$(WG_TOOLS_VERSION).tar.xz); \
	(cd /tmp/wireguard-tools-$(WG_TOOLS_VERSION)/src; make); \
	cp /tmp/wireguard-tools-$(WG_TOOLS_VERSION)/src/wg /output/bin; \
	'

test:
	docker run --rm -it -v "$(CURDIR)/layer:/opt" --entrypoint wg "lambci/lambda:python3.8" genkey
```

## Links
* https://github.com/lambci/docker-lambda
  * https://github.com/lambci/docker-lambda/issues/255
  * https://github.com/lambci/docker-lambda/blob/master/base/base-2/packages.txt
    * https://github.com/lambci/yumda
* https://cloudbriefly.com/post/exploring-the-aws-lambda-execution-environment/
* https://docs.aws.amazon.com/lambda/latest/dg/lambda-python.html
* https://docs.aws.amazon.com/lambda/latest/dg/API_PublishLayerVersion.html#SSS-PublishLayerVersion-request-CompatibleRuntimes
* https://docs.aws.amazon.com/lambda/latest/dg/API_PublishLayerVersion.html#SSS-PublishLayerVersion-request-LicenseInfo

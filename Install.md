# 🦇 Bats Installation Guides

[<img alt="Bats logo" align="right" src="https://cdn.jsdelivr.net/gh/bats-core/bats-core/docs/source/assets/light_mode_cube.svg">][bats]

> 📑: links to another wiki page

- [[Install Bats Using a Package]] 📑
  - incl 🚀 [npm], [basher] and [homebrew] 📑
- [[Install Bats Using GNU Stow]] 📑
- Install Bats from [GitHub Release](#install-bats-from-github-release)
- Install Bats from [GitHub branch archive](#install-bats-from-github-branch-archive)
- Adding Bats dependency to [Travis CI](#travis-ci---adding-bats-dependency)
- Adding Bats from [GitHub release to your own Dockerfile](#install-bats-from-github-release-to-your-own-dockerfile)
- [More Examples]  📑

## Install Bats from GitHub Release

Download and install a tagged release.

```bash
tag=1.1.0
batstmp="$(mktemp -d bats-core-"${tag}".XXXXX)"
pushd "${batstmp}" &> /dev/null || return 11
curl -sSLO https://github.com/bats-core/bats-core/archive/refs/tags/v"${tag}".tar.gz
tar -zxvf v"${tag}".tar.gz
sudo bash "${batstmp}"/bats-core-"${tag}"/install.sh /usr/local
popd &> /dev/null || return 12
command -v bats && rm -rf "${batstmp}"
```

## Install Bats from GitHub branch archive

Download and install from the `master` branch `zip` archive

```bash
branch=master
batstmp="$(mktemp -d bats-core-"${branch}".XXXXX)"
pushd "${batstmp}" &> /dev/null || return 11
curl -sSLO https://github.com/bats-core/bats-core/archive/refs/heads/"${branch}".zip
unzip -qo "${branch}".zip
sudo bash "${batstmp}"/bats-core-"${branch}"/install.sh /usr/local
popd &> /dev/null || return 12
command -v bats && rm -rf "${batstmp}"
```

## Travis CI - adding Bats dependency

If you use Bats for testing builds in 🔁[Travis CI][travisci], start with this configuration.

> ℹ️ Note\
> [`language: bash`][travis-bash] is a Travis CI alias for `language: minimal`

This installs the GitHub `master` branch from source and adds `/usr/local/bin` to the `PATH`.

<details><summary>Sample .travis.yml file</summary>

```yaml
language: bash
dist: xenial
#addons:
#  apt:
#    update: true
#    packages:
#    - xz-utils
#    - pv

env:
  global:
  - export PATH="/usr/local/bin:$PATH"

before_install:
- |
  if [ "$TRAVIS_OS_NAME" = "linux" ]; then
    branch=master
    batstmp="$(mktemp -d bats-core-"${branch}".XXXXX)"
    pushd "${batstmp}" &> /dev/null || return 11
    curl -sSLO https://github.com/bats-core/bats-core/archive/refs/heads/"${branch}".zip
    unzip -qo "${branch}".zip
    sudo bash "${batstmp}"/bats-core-"${branch}"/install.sh /usr/local
    popd &> /dev/null || return 12
  fi

script:
  - bats test/test.bats

```

</details>

Uncomment the [`addons: apt`][travis-apt] section if you need to install other packages, not included in the [default `xenial` environment][travis-xenial].

## Install Bats from Github Release to your own Dockerfile

If you have your own Docker based development environment in which you want Bats to be available, then the following works.

> ℹ️ Note\
> Some "slim/thin/minimal" Docker images may need `curl` installing first.
> The below extract was tested with `debian:bullseye-slim` which did need `curl` installing via `apt-get install`

<details><summary>Sample Dockerfile extract</summary>

```yaml
...
# Set tagged release version of Bats to use. This could be also set in docker-compose.
ARG BATS_VERSION="1.7.0"

# Install bats
RUN batstmp="$(mktemp -d bats-core-${BATS_VERSION}.XXXX)" \
    && echo ${batstmp} \
    && cd ${batstmp} \
    && curl -SLO https://github.com/bats-core/bats-core/archive/refs/tags/v${BATS_VERSION}.tar.gz \
    && tar -zxvf v${BATS_VERSION}.tar.gz \
    && bash bats-core-${BATS_VERSION}/install.sh /usr/local \
    && rm -rf "${batstmp}"

```

</details>

[bats]: </bats-core/bats-core>
[travisci]: <https://travis-ci.org>
[travis-bash]: <https://docs.travis-ci.com/user/languages/minimal-and-generic/#aliases>
[travis-xenial]: <https://docs.travis-ci.com/user/reference/xenial/>
[travis-apt]: <https://docs.travis-ci.com/user/installing-dependencies/#installing-packages-with-the-apt-addon>
[basher]: </bats-core/bats-core/wiki/Install-Bats-Using-a-Package#installation-with-basher>
[npm]: </bats-core/bats-core/wiki/Install-Bats-Using-a-Package#installation-with-npm>
[homebrew]: </bats-core/bats-core/wiki/Install-Bats-Using-a-Package#-mac-osx>
[More Examples]: <https://bats-core.readthedocs.io/en/stable/installation.html>
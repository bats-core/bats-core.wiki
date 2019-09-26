# 🦇 Bats Installation Guides

[<img alt="Bats logo" align="right" src="https://cdn.jsdelivr.net/gh/jetmartin/bats/icon.png">][bats]

> 📑: links to another wiki page

- [[Install Bats Using a Package]] 📑
  - incl 🚀 [npm], [basher] and [homebrew] 📑
- [[Install Bats Using GNU Stow]] 📑
- Install Bats from [GitHub Release](#install-bats-from-github-release)
- Install Bats from [GitHub branch archive](#install-bats-from-github-branch-archive)
- Adding Bats dependency to [Travis CI](#travis-ci---adding-bats-dependency)
- [More examples](#more-examples)

## Install Bats from GitHub Release

Download and install a tagged release.

```bash
tag=1.1.0
batstmp="$(mktemp -d bats-core-"${tag}".XXXXX)"
pushd "${batstmp}" &> /dev/null || return 11
curl -sSLO https://github.com/bats-core/bats-core/archive/v"${tag}".tar.gz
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
curl -sSLO https://github.com/bats-core/bats-core/archive/"${branch}".zip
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
    curl -sSLO https://github.com/bats-core/bats-core/archive/"${branch}".zip
    unzip -qo "${branch}".zip
    sudo bash "${batstmp}"/bats-core-"${branch}"/install.sh /usr/local
    popd &> /dev/null || return 12
  fi

script:
  - bats test/test.bats

```

</details>

Uncomment the [`addons: apt`][travis-apt] section if you need to install other packages, not included in the [default `xenial` environment][travis-xenial].

## More examples

More examples in the bats-core [README](/bats-core/bats-core#installation) 📑


[bats]: </bats-core/bats-core>
[travisci]: <https://travis-ci.org>
[travis-bash]: <https://docs.travis-ci.com/user/languages/minimal-and-generic/#aliases>
[travis-xenial]: <https://docs.travis-ci.com/user/reference/xenial/>
[travis-apt]: <https://docs.travis-ci.com/user/installing-dependencies/#installing-packages-with-the-apt-addon>
[basher]: </bats-core/bats-core/wiki/Install-Bats-Using-a-Package#installation-with-basher>
[npm]: </bats-core/bats-core/wiki/Install-Bats-Using-a-Package#installation-with-npm>
[homebrew]: </bats-core/bats-core/wiki/Install-Bats-Using-a-Package#-mac-osx>

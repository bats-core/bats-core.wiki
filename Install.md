## Bats Installation Guides

- [[Install Bats Using a Package]]
- [[Install Bats Using GNU Stow]]
- [x] ~~TODO:~~ [Install Bats Using Basher](Install-Bats-Using-a-Package#basher)
- [Adding Bats dependency to Travis CI](#travis-ci---adding-bats-dependency)

More examples in the bats-core [README](/bats-core/bats-core#installation)

### Travis CI - adding Bats dependency

If you use Bats for testing builds in [Travis CI][travisci], start with this configuration.

> [`language: bash`][travis-bash] is a Travis CI alias for `language: minimal`

<details><summary>.travis.yml</summary>

```yaml
language: bash
dist: xenial
#addons:
#  apt:
#    update: true
#    packages:
#    - bc

env:
  global:
  - export PATH="/usr/local/bin:$PATH"

before_install:
- |
  if [ "$TRAVIS_OS_NAME" = "linux" ]; then
    batstmp="$( mktemp -d -p /tmp bats-core.XXXXX)"
    pushd "${batstmp}"
    curl -sSLO https://github.com/bats-core/bats-core/archive/master.zip
    unzip -qo master.zip
    sudo bash "${batstmp}"/bats-core-master/install.sh /usr/local
    popd
  fi

script:
  - bats test/test.bats

```

</details>

Uncomment the [`addons: apt`][travis-apt] section if you need to install other packages, beyond the default [`xenial`][travis-xenial] environment.

[travisci]: <https://travis-ci.org>
[travis-bash]: <https://docs.travis-ci.com/user/languages/minimal-and-generic/#aliases>
[travis-xenial]: <https://docs.travis-ci.com/user/reference/xenial/>
[travis-apt]: <https://docs.travis-ci.com/user/installing-dependencies/#installing-packages-with-the-apt-addon>
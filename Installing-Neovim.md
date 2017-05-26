- 새 버전으로 업그레이드하기 전에 ** [다음 HEAD] (다음 - HEAD)를 항상 확인하십시오. **
- Neovim을 시작하려면`nevim`이 아니라`nvim`을 실행하십시오.
- config (`vimrc`)를 넣을 곳이 궁금하다면 [here] (https://github.com/neovim/neovim/wiki/FAQ#where-should-i-put-my-config-vimrc)를 참조하십시오. .
---

# 패키지에서 설치

패키지는 다음과 같습니다. ([소스에서 Neovim을 빌드 할 수도 있습니다] (# install-from-source).)

## Windows

Windows 용 Neovim 패키지에는 Neovim-Qt GUI가 포함되어 있습니다.

1. 패키지를 선택하십시오 :
    - ** 출시 (v0.2) : ** [nvim-win32.zip] (https://github.com/neovim/neovim/releases/download/v0.2.0/nvim-win32.zip) 또는 [nvim-win64 .zip] (https://github.com/neovim/neovim/releases/download/v0.2.0/nvim-win64.zip)
    -** 개발 (시험판) : ** [win32 빌드] (https://ci.appveyor.com/api/projects/neovim/neovim/artifacts/build/Neovim.zip branch = master & job = Configuration % 3A % 20MINGW_32 ) 또는 [win64 빌드] (https://ci.appveyor.com/api/projects/neovim/neovim/artifacts/build/Neovim.zip branch = master & job = Configuration % 3A % 20MINGW_64)
2. 패키지의 압축을 풉니다. 
   어느 위치에서도 문제가 없으며 관리자 권한이 필요하지 않습니다.
    -`$ VIMRUNTIME`은 자동적으로 해당 위치로 설정됩니다.
3. `nvim-qt.exe`를 더블 클릭하십시오.

** 선택 ** 단계 :

- bin 폴더 (예 :`C : \ Program Files \ nvim \ bin`)를 PATH에 추가하십시오.
    - 이렇게하면 어디에서나`nvim`과`nvim-qt`를 쉽게 실행할 수 있습니다.
- `VCRUNTIME140.dll` 파일이 없으면 [Visual Studio 2015 C ++ redistributable]
 (https://support.microsoft.com/en-us/kb/2977003) (choose x86_64 or x86 depending on your system)을 설치하십시오.
- `: set spell`이 작동하지 않으면` C : / Users / foo / AppData / Local / nvim / site / spell` 폴더를 만듭니다.
  그런 다음 맞춤법 파일을 복사 할 수 있습니다 (영어의 경우,
  [여기] (https://github.com/vim/vim/blob/master/runtime/spell/en.utf-8.spl) 및
  [여기] (https://github.com/vim/vim/blob/master/runtime/spell/en.utf-8.sug));
- Python 2/3 플러그인의 경우, `neovim` Python 모듈이 필요합니다.
 "가상 환경"이 권장됩니다. 가상 환경을 활성화 한 후, `pip install neovim` (* both *)을 입력하십시오.
 `init.vim`을 편집하여 env의 파이썬 실행 파일에 대한 경로를 포함시킵니다 :

    ```vim
    let g:python3_host_prog='C:/Users/foo/Envs/neovim3/Scripts/python.exe'
    let g:python_host_prog='C:/Users/foo/Envs/neovim/Scripts/python.exe'
    ```
    - Run `:CheckHealth` and read `:help provider-python`.
- **init.vim ("vimrc"):** If you already have Vim installed you can copy `%userprofile%\_vimrc` to `%userprofile%\AppData\Local\nvim\init.vim` to use your Vim config with Neovim.


## macOS / OS X

### 사전 제작 된 자료실

[Releases] (https://github.com/neovim/neovim/releases) 페이지는 macOS 10.8 이상의 사전빌드 된 2진법을 제공합니다.

    curl -LO https://github.com/neovim/neovim/releases/download/nightly/nvim-macos.tar.gz
    tar xzf nvim-macos.tar.gz
    ./nvim-osx64/bin/nvim

### [Homebrew](http://brew.sh) (macOS) / [Linuxbrew](http://linuxbrew.sh/) (Linux)

    brew install neovim/neovim/neovim

완전한 참고 자료는 [homebrew-neovim README] (https://github.com/neovim/homebrew-neovim#installation)를 참조하십시오.

### [Macports](https://www.macports.org/)

    sudo port selfupdate
    sudo port install neovim

## Linux

### Arch Linux

Neovim은 커뮤니티 저장소에서 설치할 수 있습니다.

    sudo pacman -S neovim

또는 Neovim은 [AUR] (https : //wiki.archlinux.org / index.php / Arch_User_Repository)에서 
사용할 수 있는 PKGBUILD [`neovim-git`] (https://aur.archlinux.org/packages/neovim-git)를 사용하여 설치할 수도 있습니다. 

파이썬 모듈은 커뮤니티 저장소에서 사용할 수 있습니다.

    sudo pacman -S python2-neovim python-neovim

루비 모듈 (현재 `neovim-git'에서만 지원됨)은 AUR에서 
[`ruby-neovim`] (https://aur.archlinux.org/packages/ruby-neovim)으로 구할 수 있습니다.

### CentOS 7 / RHEL 7
 
http://copr.fedoraproject.org/coprs/dperson/neovim/

    yum -y install epel-release
    curl -o /etc/yum.repos.d/dperson-neovim-epel-7.repo https://copr.fedorainfracloud.org/coprs/dperson/neovim/repo/epel-7/dperson-neovim-epel-7.repo 
    yum -y install neovim

그것은 지원되지 않는 [Copr] (https://copr.fedoraproject.org/) 자동 빌드 시스템을 사용하여 빌드 되었습니다. 
패키지를 사용할 수 있는 기간을 보장하지 않습니다.

### CRUX

CRUX 포트는 Neovim의 다른 의존성을 위한 포트와 함께
[`6c37 / neovim`] (https://github.com/6c37/crux-ports)에서 사용할 수 있습니다.


파이썬 모듈을 설치하는 방법은 [`: help provider-python`]을 참조하십시오.


### Debian

Neovim은 [Debian] (https://packages.debian.org/search?keywords=neovim)에 있습니다.

    sudo apt-get install neovim

파이썬 (`: python`) 지원은 Debian 패키지 관리자를 통해서도 설치할 수 있습니다.

    sudo apt-get install python-neovim
    sudo apt-get install python3-neovim

### Exherbo Linux

scm과 최근 버전의 Exhereses는 현재`:: medvid` 저장소에서 사용 가능합니다. 
Python 클라이언트 (GTK + GUI 포함) 및 Qt5 GUI는 또한 제안으로 사용할 수 있습니다.

    cave resolve app-editors/neovim --take dev-python/neovim-python --take app-editors/neovim-qt

### Fedora

Neovim은 Fedora 25부터 시작하는 [Fedora] (https://admin.fedoraproject.org/pkgdb/package/rpms/neovim/)에 있습니다.

    dnf -y install neovim
    dnf -y install python2-neovim python3-neovim

*Fedora 24 and older*

    dnf -y copr enable dperson/neovim
    dnf -y install neovim
    dnf -y install python3-neovim python3-neovim-gui

### Gentoo Linux

ebuild는 Gentoo 공식 포털 저장소에서 구할 수 있습니다 :

    emerge -a app-editors/neovim

### Nix / NixOS

Neovim은 다음과 같이 설치할 수 있습니다.

    nix-env -iA nixpkgs.neovim


파이썬 모듈을 설치하려면 :

    nix-env -iA nixpkgs.python35Packages.neovim

python35를 파이썬 2 패키지로 대체하십시오.

### OpenSUSE

Neovim은 다음과 같이 설치할 수 있습니다.

    sudo zypper in Neovim

파이썬 모듈을 설치하려면 :
    
    sudo zypper in python3-neovim
    sudo zypper in python-neovim

### PLD Linux

Neovim은 [PLD Linux] (https://github.com/pld-linux/neovim)에 있습니다.

    poldek -u neovim
    poldek -u python-neovim python3-neovim
    poldek -u python-neovim-gui python3-neovim-gui

### Slackware

[SlackBuilds에 대한 네빌] (http://slackbuilds.org/apps/neovim/)을 참조하십시오.

파이썬 모듈을 설치하는 방법은 [`: help provider-python`]을 참조하십시오.

### Source Mage

Neovim은 Sorcery 패키지 관리자를 사용하여 설치할 수 있습니다.

    cast neovim

### Solus

Neovim은 Solus (eopkg)의 기본 패키지 관리자를 사용하여 설치할 수 있습니다.

    sudo eopkg install neovim

### Ubuntu

Neovim은 "Personal Package Archive"(PPA)에 추가되었습니다. 
이렇게하면 Ubuntu [12.04 and later] (https://wiki.ubuntu.com/Releases)에서 `apt-get`과 함께 설치할 수 있습니다. 
** stable ** 또는 ** unstable **을 선택하십시오.

- [https://launchpad.net/~neovim-ppa/+archive/ubuntu/**stable**](https://launchpad.net/~neovim-ppa/+archive/ubuntu/stable)
- [https://launchpad.net/~neovim-ppa/+archive/ubuntu/**unstable**](https://launchpad.net/~neovim-ppa/+archive/ubuntu/unstable)

** 참고 : ** 현재 Xenial (16.04) 용 패키지는 ** stable **에서만 사용할 수 있습니다. 
다른 버전의 Ubuntu를 사용하는 경우 ** unstable ** PPA를 사용하십시오. 
자세한 내용은 [# 5811] (https://github.com/neovim/neovim/issues/5811#issuecomment-278999317)을 참조하십시오.

** add-apt-repository **를 사용하려면 software-properties-common을 설치해야합니다.

    sudo apt-get install software-properties-common

이전 버전의 Ubuntu를 사용하는 경우 다음을 사용해야합니다.

    sudo apt-get install python-software-properties

다음 명령을 실행하십시오 :

    sudo add-apt-repository ppa:neovim-ppa/stable
    sudo apt-get update
    sudo apt-get install neovim

파이썬 모듈의 전제 조건 :

    sudo apt-get install python-dev python-pip python3-dev python3-pip

이전 버전의 Ubuntu를 사용하는 경우 다음을 사용해야 합니다.

    sudo apt-get install python-dev python-pip python3-dev
    sudo apt-get install python3-setuptools
    sudo easy_install3 pip

파이썬 모듈을 설치하는 방법은 [`: help provider-python`]를 참조하십시오.

Neovim을 편집기 대안 중 일부 또는 전부 사용하려면 다음 명령을 사용하십시오.

    sudo update-alternatives --install /usr/bin/vi vi /usr/bin/nvim 60
    sudo update-alternatives --config vi
    sudo update-alternatives --install /usr/bin/vim vim /usr/bin/nvim 60
    sudo update-alternatives --config vim
    sudo update-alternatives --install /usr/bin/editor editor /usr/bin/nvim 60
    sudo update-alternatives --config editor

그러나 `nvim -R`을위한 `view`와 같은 특별한 인터페이스는 지원되지 않습니다. 
([# 1646] (https://github.com/neovim/neovim/issues/1646) 및
 [# 2008] (https://github.com/neovim/neovim/pull/2008)을 참조하십시오.

### Void-Linux

Neovim은 xps 패키지 관리자를 사용하여 설치할 수 있습니다.

    sudo xbps-install -S neovim

## BSD

### FreeBSD

Neovim은 [`pkg (8)`] (https://www.freebsd.org/cgi/man.cgi?query=pkg&sektion=8
&apropos=0&manpath=FreeBSD+10.2-RELEASE)를 사용하여 설치할 수 있습니다 :

    pkg install neovim

or [from the ports tree](https://www.freshports.org/editors/neovim/):

    cd /usr/ports/editors/neovim/ && make install clean


## Android

[Google Play 스토어의 Termux] (https://play.google.com/store/apps/details?id=com.termux)는 Neovim 패키지를 제공합니다.

## 소스에서 설치

해당 플랫폼에 패키지가 제공되지 않은 경우 [Building-Neovim](https://github.com/neovim/neovim/wiki/Building-Neovim)을 참조하십시오. Neovim을 빌드했으면 다음 명령을 사용하여 설치하십시오.

    make
    sudo make install

유닉스 계열 시스템의 경우 이것은 Neovim을 `/ usr / local`에 설치하고 Windows 는`C : \ Program Files`에 설치합니다. 
그러나 이렇게하면 제거가 복잡해질 수 있습니다. 
다음 예제는`$ HOME / neovim`에서 설치를 분리함으로써 이것을 방지합니다 :

    rm -r build/
    make CMAKE_EXTRA_FLAGS="-DCMAKE_INSTALL_PREFIX=$HOME/neovim"
    make install
    export PATH="$HOME/neovim/bin:$PATH"

앞의`rm -r build /`단계는 Neovim을 이전에 빌드 한 경우 필요합니다. 
설치 위치는 CMake 캐시가 정보를 빌드 한 이후 이전과 동일하기 때문입니다.

### 제거

`make install`으로 설치 한 Neovim을 제거하려면 :

```sh
rm /usr/local/bin/nvim
rm -r /usr/local/share/nvim/
```

또는 설치시`CMAKE_INSTALL_PREFIX`를 지정했다면, 해당 디렉토리를 삭제하십시오.

---

- 더 많은 옵션을 보려면 [Building Neovim] (Building-Neovim)을 참조하십시오.
- 일반적인 문제는 [FAQ] (FAQ)를 참조하십시오.

[`:help provider-python`]: https://neovim.io/doc/user/provider.html#provider-python
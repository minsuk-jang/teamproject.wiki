##### 이 목록에 기여 : 
* [Ideas page Manual](http://write.flossmanuals.net/gsoc-mentoring/making-your-ideas-page/)
* [Example](https://github.com/nim-lang/Nim/wiki/GSoC-2016-Ideas)

# 소개
다음은 [GSoC 2018](https://developers.google.com/open-source/gsoc/)에 대한 프로젝트 아이디어 목록입니다.
 이 프로젝트들은 C, Makefiles, Python, Lua 또는 vimscript에 익숙해야 할 수도 있습니다.

[Neovim](https://neovim.io/)은 Vim을 확장 한 것입니다.
Neovim의 [vision](https://neovim.io/charter/)은 Projects 목표와 Non-goals에 포함됩니다.
목표 중 하나는 "해킹"과 협업을 조장하는 프로젝트를 구축하는 것입니다.
기여자의 장벽을 제거하고 문서를 개선하려는 노력이 필요합니다.
위키에는 Neovim 작업을 시작하는 데 도움이 되는 개발 및 공헌에 관한 부분이 있습니다.

Neovim 소스는 1987 년으로 거슬러 올라갑니다. 
즉, 그 당시에는 [libuv](https://github.com/libuv/libuv)와 같은 라이브러리가 없었습니다.
이러한 라이브러리를 사용하면 코드 기반을 유지하고 이해하기가 더 쉬워집니다.
내부적으로 많이 사용하는 프로젝트 아이디어는 일반적으로 새로운 기능을 단순히 추가하는 프로젝트 아이디어보다 어려울 것입니다.
 그러나 코드 기반의 더 오래되고 복잡한 부분을 다루는 것은 더 간단하고 유지 보수가 쉬운 코드를 작성하는 데 중요한 학습 피드백을 제공 할 수 있습니다.
 배울 수 있고 팀과 협력하여 가장 많은 도움을 받을 수있는 프로젝트를 찾을 수있는 광범위한 기술이 있습니다.

#neovim IRC 또는 [gitter channel](https://gitter.im/neovim/neovim)에 가입하여 이 프로젝트를 지역 사회 및 멘토와 논의 할 것을 권장합니다.
 통신은 오픈 소스 개발의 중요한 부분이므로 응용 프로그램을 만들기 전에 연락을 해야 하기 때문입니다.

다음 프로젝트 목록은 몇 가지 아이디어 일 뿐입니다. 우리는 귀하가 가질 수 있는 제안을 기쁜 마음으로 듣습니다.


## 팁

- Vim 개념 (예 : "textlock")이 언급 된 곳이면 neovim (`: help textlock`) 내에서 ": help" 명령을 사용하여 의미를 알 수 있습니다.
- 질문을하고 부분 업무를 자주 게시하십시오 (가능한 한 매일 또는 2 번). 일이 지저분해도 괜찮습니다. 
  그냥 "[WIP]"를 pull 요청 (PR) 제목에 넣으십시오.
- 풀 요청에 대해 자동으로 실행되는 CI(Continuous Integration) 시스템을 활용하십시오.
  PR에 작업을 보내면 계속해서 로컬에서 작업하는 동안 전체 테스트 스위트가 PR에서 실행됩니다.
- [wiki] (https://github.com/neovim/neovim/wiki)에는 빌드, 디버깅 및 개발 팁에 대한 최신 문서가 포함되어 있습니다.
- Neovim을 개발하려면 텍스트 편집기, cmake 및 컴파일러만 필요합니다. [ctags](https://github.com/universal-ctags/ctags)도 매우 유용합니다.
- [contributing guidelines](https://github.com/neovim/neovim/blob/master/CONTRIBUTING.md)도 도움이 됩니다.

# Projects

## 목차
  * [Refactoring](#refactoring)
      * [External UI API](#improve-external-ui-api) 

  * [New Features](#new-features)
      * ["multiprocessing" feature](#"multiprocessing"-feature)
      * [Vim perl plugin compatibility](#if_perl-compatibility-layer)
      * [Haxe client](#haxe-client)
      * [LSP support](#lsp-support)

  * [Tools &amp; Infrastructure](#tools--infrastructure)
      * [Continuous Integration](#improve-continuous-integration)
      * [Plugin Tools](#plugin-tools)
      * [Benchmarking](#benchmarking)

## Refactoring
___
#### 외부 UI API 개선

**바람직한 기술 : **
C 언어

**기술 : **
Neovim은 [msgpack rpc api](https://neovim.io/doc/user/msgpack_rpc.html)를 통해 포함 될 수 있습니다.
 이미 많은 언어에서이 작업을 수행하고있는 [project](https://github.com/neovim/neovim/wiki/Related-projects)가 있습니다. 클라이언트는 API 다음에 업데이트 하는 사용자 인터페이스의 내부 표현을 보유합니다.
 고급 언어의 클라이언트는 현재 성능을 향상시키기 위해 최적화를 적용 할 수 있습니다.
 이러한 언어의 주요 성능 bottle neck은 [boxed values](http://stackoverflow.com/questions/13055/what-is-boxing-and-unboxing-and-html)에 의해 방해받는 초당 많은 값 조회가 필요한 스크롤링이며 [boxed values](http://stackoverflow.com/questions/13055/what-is-boxing-and-unboxing-and-what-are-the-trade-offs)에 의해 방해받을 수 있습니다.

API를 개선 할 수있는 다양한 방법이 있습니다.
  * `screen.c`에서 화면 그리기 명령을 최적화하십시오.
  * frontend gui's 개발을 위한 SDK
  * Api가 미래의 [improvements](https://github.com/neovim/neovim/pull/5686)을 고려

**예상 결과 : **
외부 API로 구현 된 인터페이스는 더 빠르고 구현하기 쉽습니다.

**어려움 : ** ...
Medium to Hard

** 멘토 : ** Justin M Keyes ([@justinmk](http://github.com/justinmk))

## 새로운 기능
___
#### "멀티 프로세싱" 기능

**바람직한 기술 : **
동시성 유형 문제 및 네트워킹 경험

**기술 : **

여러 nvim 장치간의 데이터 공유를 위한 p2p 기술.
파이썬의 "멀티 프로세싱" 모듈과 비슷하게, 아이디어는 Nvim 계산 (VimL 및 / 또는 Lua)을 하위 Nvim 프로세스로 offload하는 것입니다.

**어려움 : ** 
Medium to Hard

** 멘토 : ** Justin M Keyes ([@justinmk](http://github.com/justinmk))
___
#### if_perl 호환성 layer

**바람직한 기술 : **
any(lua, perl, python)

**기술 : **
Vim의 legacy perl API를 구현하십시오. 예를 들어 [ruby layer](https://github.com/alexgenco/neovim-ruby)를 참조하십시오.
Vim은 python / lua / ruby ​​/ perl 플러그인을 지원하도록 컴파일 할 수 있습니다.
Neovim은 어떤 언어로도 플러그인을 작성할 수있는 rpc 플러그인 기술을 가지고 있습니다.
perl API 클라이언트가 이미 존재하지만, 빠진 유일한 부분은 vim perl 지원과 같은 방식으로 작동하는 neovim 플러그인입니다.

**어려움 : ** 
Medium to Hard

**예상 결과 : ** 
Vim perl 플러그인은 neovim에서 실행될 수 있습니다.

** 멘토 : ** Justin M Keyes ([@justinmk](http://github.com/justinmk))

___
#### Haxe 클라이언트

**바람직한 기술 : **
Haxe 또는 객체 지향 Java / C # / Python / JS

**기술 : **
haxe로 작성된 [api 클라이언트](#https://neovim.io/doc/user/msgpack_rpc.html#rpc-api-client)는 더 많은 언어가 유지 관리된 클라이언트를 가질 수있게합니다.
 
**예상 결과 : **
현재 [python-client](https://github.com/neovim/python-client)의 대부분의 테스트는 haxe python 클라이언트가 테스트 할 수 있습니다.

**어려움 : **
medium

** 멘토 : ** Justin M Keyes ([@justinmk](http://github.com/justinmk))
___
#### LSP 지원

**바람직한 기술 : **
Lua와 Vim에 대한 지식 (또는 문서화 능력)

**기술 : **
[initial discussion](https://github.com/neovim/neovim/issues/4982)
continued [here](https://github.com/neovim/neovim/issues/5522)

이 아이디어는 [Microsoft LSP](https://github.com/Microsoft/language-server-protocol)에 대한 지원을 제공하는 것입니다. 
이것은 두 배의 프로젝트입니다.

- 첫 번째는 올바른 형식의 올바른 시간에 올바른 메시지를 효과적으로 언어 서버에 보낼 수 있는 기능을 만드는 것입니다.
  - 예를 들어, 사용자가 완료를 요청하고 메시지가 작성되어 전송됩니다.
- 두 번째는 neovim 편집기 내의 메시지에 올바르게 응답하고 있습니다.
  - 예를 들어 완료 결과가 있는 메시지는 완료 메뉴를 채우고 이를 사용자에게 표시해야 합니다.

**예상 결과 : **
neovim과 함께 제공 될 수 있는 기능적 LSP Client.

**어려움 : **
Medium

** 멘토 : ** Justin M Keyes ([@justinmk](http://github.com/justinmk))


질문은 TJ DeVries ([@ tjdevries](http://github.com/tjdevries))로 보낼 수도 있습니다.

## 도구 및 인프라

___
#### 지속적인 통합 향상

**바람직한 기술 : **
command line에서의 익숙함

**기술 : **
빌드 및 기타 작업을 자동화하면 참여자의 장애를 줄일 수 있습니다.
 작업에는 자동으로 빌드 artifacts를 github releases, html 문서 생성, 일부 awk 스크립트를 파이썬으로 다시 작성, 깔끔한 빌드 등으로 push하는 작업이 포함됩니다.
 [Neovim / bot-ci repo](https://github.com/neovim/bot-ci)를 참조하십시오.

**어려움 : **
Easy

** 멘토 : ** Justin M Keyes ([@justinmk](http://github.com/justinmk))
___
#### Plugin tools

**Desirable Skills:**
A good prototyping language.

**Description:**
Neovim plugin tools can be developed for multiple user types. For regular users the
`:CheckHealth` command could be improved to detect clashes or missing requirements
of plugins.
Users looking to embed neovim into application could make use of an sdk to 
build an Intellij like Plugin Manager.

**Difficulty:**
easy to Hard

**Mentor:** Justin M Keyes ([@justinmk](http://github.com/justinmk))

___
#### Benchmarking

**Desirable Skills:**
Experience with benchmarking, ability to create modern websites.

**Description:**
With an ever changing code base it can be easy to miss regressions
in performance. A tool for easily creating benchmarks
for time, memory usage, utilization of each CPU core or compilation times can be
interesting metrics to have.

**Difficulty:**
easy to medium

**Mentor:** Justin M Keyes ([@justinmk](http://github.com/justinmk))


Please add your project ideas in the following format.

# Project spec

## Sub-project
___
#### Title

**Desirable Skills:**

**Description:**

**Expected Result:**

**Difficulty:** 

**Mentor:** Mentor name ([@MentorName](http://github.com/MentorName))
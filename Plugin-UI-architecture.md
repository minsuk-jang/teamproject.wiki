구형 Vim의 거대한 코드베이스에 기여하는 요소는 GUI 인터페이스를 위한 수십 개의 widget toolkit을 분명하게 지원한다는 것입니다. 
Neovim은 외부 클라이언트에 GUI 구현을 위임함으로써 이를 방지합니다.
 클라이언트는 Neovim`nvim '을 제어합니다.
프로세스는 msgpack-rpc API를 통해 다음과 같이 할 수 있습니다.

- Vim 명령 실행
- Vimscript 표현식 평가
- 버퍼, 윈도우 및 탭 조작
- 편집기 이벤트 수신 / 처리

게다가 원격 API는 쉽게 확장 할 수 있도록 설계 되었으므로 항상 새로운 가능성이 존재합니다.

**Neovim [* remote plugin *] (`https://github.com/neovim/neovim/blob/master/runtime/doc/remote_plugin.txt#L7) (`rplugin`)은 `nvim`과 대화하는 프로그램입니다.
원격 API ** (임의의 전송 메커니즘을 통해 도달 할 수 있습니다 : TCP 주소, 명명 된 파이프, stdin / stdout ...).

파이썬 REPL과 [클라이언트 라이브러리] (https://github.com/neovim/python-client)]를 사용하여 
대화식으로 현재 API를 테스트 할 수는 있지만 편집기를 확장하는 데는 그리 유용하지 않습니다. 
일반적인 Neovim 플러그인은 다음의 의사 코드를 실행합니다 :

```
while true
    handle(next_vim_event())
```

생각해 보면 legacy Vim 플러그인이 현재 어떻게 작동하는는 꽤 많이 있습니다. 
흥미있는 일이 발생할 때마다 자동 명령을 등록하여 실행합니다. 
차이점은 Neovim이 이벤트를 다른 프로세스로 전파하고 비동기 적으로 명령을 수신 할 수 있다는 점입니다. 
그러면 플러그인에 대한 흥미로운 가능성이 열립니다.

- They can be written in any programming language.
    - Modern GUIs written in high-level languages that integrate better
      with the operating system (e.g., C#/WPF on Windows or Ruby/Cocoa on OS X).
- They are sandboxed so there's less chance of the editor (server) crashing due to bugs.
- They can perform background work without blocking the editor
- They can emit **custom events** that may be handled directly by
  GUIs (enables implementation of advanced features such as Sublime's minimap).
- Multiple remote GUIs can attach/detach to share editing sessions.
- Simplified headless testing.
- Embedding the editor into other programs. In fact, a GUI can be seen as a
  program that embeds neovim.

#### UI programs

UIs are plugins that work as a bridge between the user and the editor. 
Here's pseudo-code of a UI program:

```
while true
    handle(next_vim_or_user_event())
```

It's almost the same as a non-UI plugin, except they must also listen
for user events (keypresses, mouse clicks, etc) and translate these to the
connected Neovim instance, which then emits *redraw* events back to the user.

Here's a sample process tree:

```
Neovim ------> GUI 1 (attach/detach to running instance)
  |  |
  |   `------> GUI 2 (communicating on a different socket or transport 
  |                   mechanism, but sharing the same session with GUI 1)
   `--> Plugin 1
  |
   `--> Plugin 2
  |
   `--> Plugin 3
```

Here's an outline of the `nvim` startup process:

1. start listening on a socket or TCP address (random unless overridden)
    - UI may be specified as a command-line argument to `nvim` 
2. read `~/.config/nvim/init.vim`
    - discover plugins (which may include UI)
3. start the UI program, passing the listen address.
4. open two-way communication channels with all plugins

Here's a hypothetical GUI session:

```js
gui -> vim: {"id": 1, "method": "initClient", 
             "params": {"size": {"rows": 20, "columns": 25}}}
vim -> gui: {"id": 1, "result": {"clientId": 1}}
vim -> gui: {"method": "redraw", 
             "params": {"clientId": 1, "lines": {"5": "Welcome to neovim!"}}}
gui -> vim: {"id": 2, "method": "keyPress", 
             "params": {"keys": ["H", "e", "l", "l", "o"]}}
vim -> gui: {"method": "redraw", 
             "params": {"clientId": 1, "lines": {"1": "Hello", "5": ""}}}
```
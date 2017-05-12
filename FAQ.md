**Note:** `:CheckHealth` detects and resolves many of the problems in this FAQ. Try it!
/주의: :'CheckHealth' 는 FAQ에서 많은 문제를 발견하고 해결합니다. 시도 해 보세요 !
---

### Something broke after upgrading Neovim? //Neovim을 업그레이드 한 후 무언가가 고장났습니까?

See [Following-HEAD](https://github.com/neovim/neovim/wiki/Following-HEAD), which documents breaking changes.
//Following-HEAD에서 변경 사항을 참조하세요
### Where should I put my config (`vimrc`)? //Config('vimrc')는 어디에 넣어야 하나요?

The default config file location is: //기본적인 config 파일 위치는 : 

    ~/.config/nvim/init.vim

You can copy your existing vimrc there, or symlink to it. [`:help nvim-from-vim`](http://neovim.io/doc/user/nvim.html#nvim-from-vim)
/기존 vimrc를 거기에서 복사 및 심볼릭 링크를 복사 할 수 있습니다.
### Can I use Ruby-based Vim plugins (e.g. [LustyExplorer](https://github.com/sjbach/lusty))?
//Ruby 기반 Vim 플러그인을 사용 할 수 있습니까?
Yes, starting with Neovim 0.1.5 [PR #4980](https://github.com/neovim/neovim/pull/4980) the legacy Vim `if_ruby` interface is supported.
/사용 가능 합니다, Neovim 0.1.5부터 ---- 레거시 Vim 'if_ruby' 인터페이스가 지원됩니다.
### Can I use Lua-based Vim plugins (e.g. [neocomplete](https://github.com/Shougo/neocomplete.vim))?
//Lua 기반 Vim 플러그인을 사용 할 수 있습니까?
Yes, starting with Neovim 0.2 [PR #4411](https://github.com/neovim/neovim/pull/4411) Lua is **built-in**.
/사용 가능 합니다, Neovim 0.2부터 지원 됩니다. 
### How can I use true colors in the terminal? //터미널에 트루 색상을 어떻게 사용 하나요?

Add this to your `init.vim`: //당신의 'init.vim' 에 추가하세요

```vim
set termguicolors
```

See [this gist](https://gist.github.com/XVilka/8346728) for more information about true colors, such as what terminals support it.
//트루 색상(예: 터미널이 지원하는 색상) 에 대한 자세한 내용은 ----를 참조하세요 
### How can I change the cursor shape in the terminal? /터미널의 커서 모양은 어떻게 바꾸나요?

- For Nvim 0.1.7 or older: see the note about `NVIM_TUI_ENABLE_CURSOR_SHAPE` in `man nvim`.
//Nvim 0.1.7 or 구 버전 : `NVIM_TUI_ENABLE_CURSOR_SHAPE` in `man nvim`을 참조
- For Nvim 0.2 or newer: cursor styling is controlled by the `guicursor` option.
//Nvim 0.2 or 신 버전 : 
  - To _disable_ cursor styling, see `:help 'guicursor'`.
//커서 스타일을 불가능하게 하려면 , help 'guicursor' 를 보세요.
  - If you want a non-blinking cursor, use `blinkon0`. See `:help 'guicursor'`.
//깜빡이지 않는 커서를 원한다면 `blinkon0`. See `:help 'guicursor'`를 사용하세요.
  - `guicursor` is enabled by _default_ only if Nvim is certain it won't cause problems. If you know that cursor shaping works on your terminal, set `guicursor` in your init.vim.
//`guicursor`는 Nvim이 문제를 일으키지 않을 것이라고 확신하는 경우에만 _default_에 의해 활성화 됩니다. 커서 모양이 터미널에서 작동하고 있다면, init.vim에 `guicursor`를 설정하세요
    ```
    :set guicursor=n-v-c:block-Cursor/lCursor-blinkon0,i-ci:ver25-Cursor/lCursor,r-cr:hor20-Cursor/lCursor
    ```
- The Vim terminal options `t_SI` and `t_EI` are ignored, like all other `t_XX` options. 
//Vim 터미널 옵션 `t_SI` 와 `t_EI`는 다른 모든 't_XX' 옵션과 마찬가지로 무시됩니다. 
- Old versions of libvte (gnome-terminal, roxterm, terminator, ...) do not support cursor style control codes. [#2537](https://github.com/neovim/neovim/issues/2537)
//이전 버전의 libvte는 커서 스타일 제어 코드를 지원하지 않습니다.
- **Note:** some plugins like "ctrlp" override `guicursor` even when it is empty. To totally disable cursor updates, you can set `VTE_VERSION="100"`. 
//참조: "ctrlp"와 같은 일부 플러그인은 비어 있는 경우에도 'guicursor'를 덮어 씁니다. 커서 업데이트를 완전히 비활성화하려면 'VTE_VERSION="100"을 설정 할 수 있습니다.
    - But it would be better to fix the plugin: it should not modify `guicursor` if it is empty.
//그러나 플러그인을 수정하는 것이 더 좋습니다: `guicursor`이 공백이라면 수정해서는 안됩니다.
### Cursor style isn't restored after exiting Nvim /Nvim을 종료 한 후에 커서 스타일이 복원되지 않습니다.

Terminals do not provide a way to query the cursor style. Use a `VimLeave` autocommand to set the cursor style when Nvim exits:
//터미널은 커서 스타일을 쿼리하는 방법을 제공하지 않습니다. Nvim이 종료 할 때 'VimLeave' 자동 명령을 사용하여 커서 스타일을 설정하세요: 

    au VimLeave * set guicursor=a:block-blinkon0

### Cursor shape doesn't change in tmux //tmux에서 커서 모양이 변하지 않습니다.

Add this to your `.tmux.config`: //당신의 `.tmux.config` 에 추가하세요

    set -g -a terminal-overrides ',*:Ss=\E[%p1%d q:Se=\E[2 q'

See [#3165](https://github.com/neovim/neovim/pull/3165) for discussion.

### Is Windows supported? //윈도우에서 지원되나요?

Yes, starting with the [`0.2` release](https://github.com/neovim/neovim/milestones/0.2).
//가능합니다 . -----부터 지원됩니다.
See the [Install](https://github.com/neovim/neovim/wiki/Installing-Neovim#windows) page. 
//---- 페이지를 확인하세요
### How to use the Windows clipboard from WSL? //WsL부터 윈도우 클립보드를 어떻게 사용하나요?

    sudo ln -s /mnt/d/Neovim/bin/win32yank.exe /usr/bin/win32yank

See [#6227](https://github.com/neovim/neovim/issues/6227).
//---- 확인하세요
### What happened to --remote and friends? // -remote 와 관련된 것들에 무슨 일이 일어났습니까?

The code for that family of command-line arguments was removed. It may eventually be reimplemented using the Neovim API, but until then [`neovim-remote`](https://github.com/mhinz/neovim-remote) can be used instead.
//해당 명령 행 인수 단위 코드가 제거 되었습니다. NeovimAPI를 사용하여 다시 구현 될 수 있지만, 그때까지 ----를 대신 사용 할 수 있습니다.
See [#1750](https://github.com/neovim/neovim/issues/1750) for more information.
//더 많은 정보는 -----를 확인하세요 
# Runtime issues //런타임 문제들

### `clipboard: provider is not available` //클립보드: 공급자를 사용 할 수 없습니다.

Make sure that [Neovim can find its runtime](#neovim-cant-find-its-runtime).
// ----- 에서 확인하세요.
### Copying to X11 primary selection with the mouse doesn't work //마우스로 X11 기본 선택을 복사 할 수 없습니다.

`clipboard=autoselect` is not implemented yet. As a workaround, use the mapping
// `clipboard=autoselect` 은 아직 구현되지 않았습니다. 이 문제를 해결하려면, 매핑을 사용하세요.
    vnoremap <LeftRelease> "*ygv


### My CTRL-H mapping doesn't work //CTRL-H 매핑이 작동하지 않습니다.

This was fixed in Neovim **0.2**.// Neovim **0.2**에서 수정되었습니다.
If you are running Neovim **0.1.7 or older**, adjust your terminal's "kbs" (key_backspace) terminfo entry:
//만약 당신이 Neovim **0.1.7 or 구 버전** 을 사용하고 있다면, 터미널의 "kbs" terminfo 항목:
```
infocmp $TERM | sed 's/kbs=^[hH]/kbs=\\177/' > $TERM.ti
tic $TERM.ti
```

(Feel free to delete the temporary `*.ti` file created after running the above commands).
//위의 명령을 실행 한 후, 생성된 `*.ti` 임시 파일을 자유롭게 삭제 하세요.
### `<Home>` or some other "special" key doesn't work //홈 또는 다른 특정한 키들이 작동하지않습니다.

Make sure `$TERM` is set correctly. // ----- 이 올바르게 설정되었는지 확인 하세요.

- For screen or tmux, `TERM` should be `screen-256color`  (_Not_ `xterm-256color`)
//화면 또는 tmux, ---- 은 ----- 이여야 합니다.
- In other cases if "256" does not appear in the string it's probably wrong. Try `TERM=xterm-256color`.
//또 다른 경우, 문자열에 "256"이 표시되지 않으면 아마 틀린 것입니다. ---- 시도하세요.
### :`!` and `system()` do weird things with interactive processes 
//-- 와 ----- 가 상호작용하는 프로세스에서 오작동을 합니다.

Interactive commands are supported by `:terminal` in Neovim. But `:!` and `system()` do not support interactive commands, primarily because Neovim UIs use stdio for msgpack communication, but also for performance, reliability, and consistency across platforms (see [`:help gui-pty`](http://vimhelp.appspot.com/gui_x11.txt.html#gui-pty)). 
//상호작용 명령은 Neovim의 터미널에 의해 지원됩니다. 그러나 --와 ---- 같은 상호작용 명령은 지원하지 않습니다. 주로 Neovim UI가 msgpack 통신을 위해 stdio를 사용 하기 때문이며 플랫폼 전반의 성능, 안정성 및 일관성 때문에 사용됩니다 
-----와 -----를 확인하세요.
See also [#1496](https://github.com/neovim/neovim/issues/1496)

### Python support isn't working //Python 지원이 작동하지 않습니다.

Run `:CheckHealth` (available in 0.1.5) inside Neovim for automatic diagnosis.
/자동진단을 위한 Neovim에 있는 -------을 실행해보세요
Additional hints: //추가적인 힌트

- If you are using pyenv or virtualenv for the [`neovim` python module](https://pypi.python.org/pypi/neovim/), you must 
/당신이 --를 위해 pyenv 또는 virtualenv를 사용하고 있다면, 당신은 반드시 ------를 설정 해야 합니다
set `g:python_host_prog` and/or `g:python3_host_prog` to the virtualenv's interpreter path.
- Read [`:help provider-python`](https://neovim.io/doc/user/provider.html#provider-python).
//---- 읽어보세요 
- Be sure you have the **latest version** of the `neovim` Python module.
/Neovim Python모듈의 최신 버전을 가지고 있는지 확인하세요
```sh
pip  install --upgrade neovim
pip2 install --upgrade neovim
pip3 install --upgrade neovim
```

- Try with `nvim -u NORC` to make sure your `init.vim` isn't causing a problem. If you get `E117: Unknown function`, that means [Neovim can't find its runtime](#neovim-cant-find-its-runtime).

### Neovim can't find its runtime

This is the case if `:help nvim` shows `E149: Sorry, no help for nvim`.

Make sure that `$VIM` and `$VIMRUNTIME` point to Neovim's (as opposed to Vim's) runtime by checking `:echo $VIM` and `:echo $VIMRUNTIME`. This should give something like `/usr/share/nvim` resp. `/usr/share/nvim/runtime`.

Also make sure that you don't accidentally overwrite your runtimepath (`:set runtimepath?`), which includes the above `$VIMRUNTIME` by default (see `:help 'runtimepath'`).

### `E518: Unknown option: [option]`

Some very old/unnecessary options have been removed from Neovim. See [`:help nvim-features-removed`](http://neovim.io/doc/user/vim_diff.html#nvim-features-removed) for the complete list.

### Neovim is slow

Make sure you're running an optimized build of `nvim`. `:CheckHealth nvim` should report
one of these "build types":

```
Build type: RelWithDebInfo
Build type: MinSizeRel
Build type: Release
```

If it reports `Build type: Debug` and you're building Neovim from source, see [Building Neovim#optimized-builds](Building-Neovim#optimized-builds).<br/>
If you're using a third-party package, please inform the maintainer.

### Colors aren't displayed correctly

From a shell, run `TERM=xterm-256color nvim`. If colors are displayed correctly, then export that value of `TERM` in your user profile (usually `~/.profile`):

```
export TERM=xterm-256color
```

If you're using `tmux`, instead add this to your `tmux.conf`:

```tmux
set -g default-terminal "screen-256color"
```

Some `tmux` users may need to instead use:

```tmux
set -g default-terminal "screen-256color-bce"
```

For GNU `screen`, [configure your `.screenrc`](https://wiki.archlinux.org/index.php/GNU_Screen#Use_256_colors):

    term screen-256color

**Note:** Neovim ignores `t_Co` and other terminal codes.

### Neovim can't read UTF-8 characters

Run the following from the command line:
```
locale | grep -E '(LANG|LC_CTYPE|LC_ALL)=(.*\.)?(UTF|utf)-?8'
```
If there's no results, then you might not be using a UTF-8 locale. See the following issues: [#1601](https://github.com/neovim/neovim/issues/1601) [#1858](https://github.com/neovim/neovim/issues/1858) [#2386](https://github.com/neovim/neovim/issues/2386)

### `ESC` in tmux or GNU Screen is delayed

This is a [common problem](https://www.google.com/?q=tmux%20vim%20escape%20delay) 
in `tmux` / `screen` (see also [tmux/#131](https://github.com/tmux/tmux/issues/131#issuecomment-145853211)). The corresponding timeout needs to be tweaked to a low value (10-20ms).

`.tmux.conf`:

    set -g escape-time 10

`.screenrc`:

    maptimeout 10

#### "Why doesn't this happen in Vim?"

It *does* happen (try `vim -N -u NONE`), but *if you hit a key quickly after ESC* then Vim interprets the ESC as ESC instead of ALT (META). You won't notice the delay unless you closely observe the cursor. The tradeoff is that Vim won't understand ALT (META) key-chords, so for example `nnoremap <M-a>` won't work. ALT (META) key-chords always work in Nvim. See also `:help xterm-cursor-keys` in Vim.

# Installation issues

### Generating helptags failed

If re-installation fails with `Generating helptags failed`, try removing the previously installed runtime directory (if `CMAKE_INSTALL_PREFIX` is not set during building, the default is `/usr/local/share/nvim`):

```
# rm -r /usr/local/share/nvim
```

# Build issues

### General build issues

Run `make distclean && make` to rule out a stale build environment causing the failure.

### Proxy issues [#2482](https://github.com/neovim/neovim/issues/2482)

If your machine is behind a network proxy and you see this error:

    Error: Failed installing dependency: https://rocks.moonscript.org/penlight-1.3.2-2.rockspec 
    Error fetching file: Failed downloading http://stevedonovan.github.io/files/penlight-1.3.2-core.zip 

this can be fixed by setting the [`https_proxy` environment variable (for cURL)](http://curl.haxx.se/docs/manpage.html).

### Settings in `local.mk` don't take effect

CMake caches build settings, so you might need to run `rm -r build && make` after modifying `local.mk`.

### CMake errors

`configure_file Problem configuring file`

This is probably a permissions issue, which can happen if you run `make` as the root user, then later run an unprivileged `make`. To fix this, run `rm -rf build` and try again.

`A suitable Lua interpreter was not found.`

This can be caused by a local LuaRocks installation. Try unsetting the `LUA_PATH` and `LUA_CPATH` environment variables (via `unset`) before building.

### Lua packages

The Lua packages required by the build process should be automatically installed by [LuaRocks](http://luarocks.org/) (invoked by CMake automatically), but sometimes this will fail. Generally, this means either:

- The LuaRocks servers are down.
- The program `unzip` isn't found. If this is the case, LuaRocks will report something like this: `Warning: Failed searching manifest: Failed loading manifest: Failed extracting manifest file`.
- The `CDPATH` environment variable is interfering with the build, so it should be unset prior to running `make`.

To avoid the first error, a LuaRocks mirror can be used by creating the file `.deps/usr/etc/luarocks/config-5.1.lua` with the following contents:

```
rocks_servers={ 
 "http://luarocks.giga.puc-rio.br/" 
}
```

After that, run `make cmake`.

Failing the above, you can always try installing the following packages manually:

- [LPeg](http://www.inf.puc-rio.br/~roberto/lpeg/)
- [lua-MessagePack](http://fperrad.github.io/lua-MessagePack/)
- [busted](http://olivinelabs.com/busted/) (required for running tests, e.g., `make test`)

Keep in mind that some of those packages have their own dependencies which also have to be installed, and the version you install hasn't necessarily been tested to work with Neovim.

# Design

### Why not use JSON for RPC?

- JSON cannot easily/efficiently handle binary data
- JSON specification is ambiguous: http://seriot.ch/parsing_json.php

### Why was Lua chosen for writing tests and implementing VimL?

Lua is a very small language, but it provides everything we need to implement a language like VimL, which was created to configure and script the editor. The biggest advantage that languages like Python or Ruby have over Lua are their huge library collections, but that isn't a factor for our main use case which is to remove thousands of lines of C by using Lua as a VimL runtime.

See also these articles about Lua:

- [Why Lua](https://web.archive.org/web/20150219224654/http://blog.datamules.com/blog/2012/01/30/why-lua/)
- [Redis and scripting](http://oldblog.antirez.com/post/redis-and-scripting.html)

### Lua and VimL are distinct languages with different semantics, how can Lua be used as a runtime for VimL?

The idea is to make Neovim completely scriptable using Lua. Unlike the Lua interface to Vim, this new implementation needs to have the same power as VimL, with APIs for defining syntax rules, etc. Then a VimL-to-Lua translator will be implemented, with the generated code targeting the new Lua API.

### Won't it be slower to translate VimL to Lua, instead of executing VimL directly?

We'll use [LuaJIT](http://luajit.org/), the fastest scripting runtime out there. Parsing an additional language will create some overhead, but that will be insignificant compared to the runtime performance improvements, because Vimscript is so slow. Plugins may even run faster.

**Update (2016):** [PR #243](https://github.com/neovim/neovim/pull/243) implements the VimL-to-Lua translator. But it is blocked indefinitely by [technical concerns](https://github.com/neovim/neovim/pull/243#issuecomment-153318119). Much of the work in that PR will be re-used/re-purposed (viz. [`typval_T`/`vim_to_object` refactor](https://github.com/neovim/neovim/pull/4607) and [`eval.c` refactor](https://github.com/neovim/neovim/pull/5119)).

### Are plugin authors encouraged to port their plugins from Vimscript to Lua? Do you plan on supporting Vimscript indefinitely? ([#1152](https://github.com/neovim/neovim/issues/1152))

We don't anticipate any reason to deprecate Vimscript, which is a valuable [DSL](https://en.wikipedia.org/wiki/Domain-specific_language) for text-editing tasks. Maintaining Vimscript compatibility is less costly than a mass migration of existing Vim plugins.

Porting from Vimscript to Lua just for the heck of it gains nothing. Neovim is emphatically a *fork of Vim* in order to leverage the work already spent on thousands of Vim plugins, while enabling *new* types of plugins and integrations.
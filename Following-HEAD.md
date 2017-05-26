이 페이지는 사용자가 구성, 플러그인 또는 기대를 업데이트 해야 하는 변경 사항을 문서화 합니다.
** ** 변경 사항 ** 만 여기에 언급되어 있습니다. 
** ** 새로운 기능에 대한 참조가 아닙니다 ** ([`: help nvim`] (http://neovim.io/doc/user/nvim.html) 참조) ).

Neovim이 없다면 [Building Neovim] (Building-Neovim) 또는 (Neovim 설치 중) (Installing-Neovim)을 참조하십시오.


** 참고 : ** 일반적인 문제를 감지하고 수정하려면`: CheckHealth`를 사용하십시오.

------------

### 2017/05/15

`highlight` 옵션은 이제 ([# 6737] (https://github.com/neovim/neovim/pull/6737)) 읽기 전용으로 되어 , 
내장 된 하이라이트 그룹 (및 그 행동)이 예측 가능하고 `winhighlight`와 같은 기능의 키로 사용할 수 있습니다.

### 2017/05/08

Lua 지원 ([# 4411] [4411])이 병합 되었습니다. 
즉, Lua는 항상 스크립팅에 사용할 수 있지만 nvim은 런타임에 Lua 또는 LuaJIT를 필요로 합니다.  
LuaJIT가 기본값이지만 대신 cmake에`-DPREFER_LUA = ON`을 전달하여 Lua에 대해 빌드 할 수 있습니다.

### 2017/04/03

기본 '마우스' 설정이 `mouse = a` 에서 `mouse =`(empty)로 변경 되었습니다. 
이것은 `mouse = a`가 개선되어 80 %의 사용자를 행복하게 만든 이후에 다시 바뀔 것입니다. 
마우스를 계속 사용하려면 init.vim에 다음을 추가하십시오 :

    set mouse=a

### 2017/04/02

`$ NVIM_TUI_ENABLE_CURSOR_SHAPE`에 대한 지원이 삭제 되었습니다. 
커서 스타일링을 제어하려면`guicursor` 옵션을 사용하십시오.
[FAQ] (https://github.com/neovim/neovim/wiki/FAQ#how-can-i-change-the-cursor-shape-in-the-terminal)를 참조하십시오.

- ** 커서 스타일 변경을 비활성화 하려면 `guicursor`를 비워 두십시오 :
  ```
  :set guicursor=
  ```
- **주의 : **`guicursor`는 Nvim이 터미널에 문제를 일으키지 않을 것이라는 확신이 있는 경우에만 _default_에 의해 활성화됩니다. 
커서 모양이 터미널에서 작동한다는 것을 안다면 init.vim에서 `guicursor`를 설정하십시오 :
  ```
  :set guicursor=n-v-c:block-Cursor/lCursor-blinkon0,i-ci:ver25-Cursor/lCursor,r-cr:hor20-Cursor/lCursor
  ```

### 2016/12/12

[5529] [5529] Vim의 "부분 함수" 지원이 병합되어 Nvim은 암시적인 'self'변수를 사용할 수 있는 시기를 더욱 엄격하게 만듭니다. 
`self`를 참조하는 함수(job callbacks)는 `dict` 함수로 선언 되어야 합니다 :

```vim
function! s:on_stdout(id, data, event) dict abort
```

또는 job options dictionary의 일부로 :

```vim
let s:opts = { ... }
function! s:opts.on_stdout(id, data, event) abort
```

Job callbacks에는 적어도 3 개의 매개 변수가 있어야 합니다. 
https://github.com/neovim/neovim/issues/5763#issuecomment-266722407을 참조하십시오.


### 2016/11/05

[` 'encoding '`] [encoding]은 초기화 중에도 "utf-8" 이외의 값 으로 변경할 수 없습니다. [# 2905] (https://github.com/neovim/neovim/pull/2905)

(배경 : [# 2929] [2929] 초기화 중에 만 'encoding'을 수정할 수 있도록 제한했습니다. 
1 년 후, UTF-8을 내부 인코딩으로 사용하는 데 문제가 없었으며 이를 필수로 설정하고 있습니다. 
Nvim의 내부에만 영향을 주며, 파일 인코딩이나 플러그인에는 영향을 미치지 않습니다.)

### 2016/08/11

`: oldfiles!`는 Vim의 `: browse oldfiles` 동작을 복원하기 위해 제거되었습니다. [# 5214] (https://github.com/neovim/neovim/pull/5214)

### 2016/08/05

`: Man` 명령은 기본적으로 활성화 되어 있습니다 (PR [# 4449] (https://github.com/neovim/neovim/pull/4449)).

```vim
runtime! ftplugin/man.vim
``` 

in your `vimrc`.

### 2016/05/11

"True color" 지원은 이제 init.vim에 `set termguicolors`가 필요합니다. 
`NVIM_TUI_ENABLE_TRUE_COLOR`는 무시됩니다. [# 4690] (https://github.com/neovim/neovim/pull/4690)

### 2016/02/14

`: filetype plugin indent on` , `: syntax on`은 이제 기본적으로 실행됩니다.
 [vimrc (https://github.com/neovim/neovim/blob/4bfac00aa389487c4f11d34e7a3e96e4a1116800/runtime/doc/starting.txt#L431-L444 ).

* vimrc가 `: filetype`을 호출하면, Neovim은 선호도를 변경하지 않습니다.
* 만약 당신의 vimrc가 `: filetype off` 또는 `: syntax off`를 호출한다면, 그것은 존중 될 것입니다.
* vimrc에 `filetype plugin indent on` 및 / 또는 `syntax on`가 있으면 그 라인을 삭제할 수 있습니다.

완전한 세부 사항은`: help startup`을 보십시오.

### 2016/02/10

The [`DECSCUSR`](http://vt100.net/docs/vt510-rm/DECSCUSR) sequence is now sent "unwrapped" to the terminal; this affects tmux users in that cursor style changes are now localized to a tmux pane instead of being global to the parent terminal.

Depending on your terminal this may make break cursor style changes; if that happens then see `NVIM_TUI_ENABLE_CURSOR_SHAPE` in the nvim manual (`man 1 nvim`).

See [#3165](https://github.com/neovim/neovim/pull/3165) for more information.

### 2016/02/04

The `NVIM_TUI_ENABLE_TRUE_COLOR` environment variable no longer sets `has('gui_running')`. This means some (broken) colorschemes might look weird until they're fixed, but more importantly it _also_ means that various plugins that make decisions based on the result of `has('gui_running')` will not be misled into thinking the user is running outside of a terminal.

**Note:** [jellybeans](https://github.com/nanotech/jellybeans.vim) and [this molokai fork](https://github.com/justinmk/molokai) are known to work with true color even after the change . Colorschemes that _don't_ work after this change should be fixed (they should set `ctermfg`/`ctermbg` _and_ `guifg`/`guibg`, _without_ checking `has('gui_running')`)

See [#4155](https://github.com/neovim/neovim/pull/4155) for more information.

### 2016/01/14

The `'swapsync'` option has been removed. Swap files are now always `fsync(2)`'d after writing them.

See [#4009](https://github.com/neovim/neovim/pull/4009) for more information.

### 2016/01/08

You might notice that `:version` reports `v0.1.2-...` instead of `v0.1.1-...`. This does not mean `v0.1.2` was released, but that the version now better conforms to http://semver.org/.

See [#3839](https://github.com/neovim/neovim/pull/3839) for more information.

### 2015/12/12

The Getscript plugin has been removed, so the commands `GLVS`, `GetLatestVimScripts`, and `GetScripts` are no longer supported. Getscript users should consider migrating to a 3rd party plugin manager, such as [vim-plug][].

See [#2231][2231] and [#3826][3826] for more information.

[vim-plug]: https://github.com/junegunn/vim-plug
[2231]: https://github.com/neovim/neovim/issues/2231
[3826]: https://github.com/neovim/neovim/pull/3826

### 2015/11/11

The `-X` command-line flag, which was a no-op, has been removed.

See [#3641][3641] for more information.

[3641]: https://github.com/neovim/neovim/pull/3641

### 2015/11/07

The `open` command has been removed. It works the same as `visual`, so use that instead.

See [#3569][3569] for more information.

[3569]: https://github.com/neovim/neovim/pull/3569

### 2015/10/26

Neovim now supports XDG configuration. The **default config paths changed**, so `~/.nvimrc` and `~/.nvim/` will _not_ be found by default. See [`:help nvim-from-vim`](https://github.com/neovim/neovim/blob/42047acb4f07c689936b051864c6b4448b1b6aa1/runtime/doc/nvim_from_vim.txt#L12-L18) for quick migration steps.

tl;dr:

- Default user config directory is now `~/.config/nvim/` 
- Default "vimrc" location is now `~/.config/nvim/init.vim` 

### 2015/10/17

The [`'viminfo'`][viminfo] option is now an alias for [`'shada'`][shada]. [`'viminfo'`][viminfo] can no longer include `n` and it can no longer be shared with Vim.

See [#3469][3469] for more information.

[3469]: https://github.com/neovim/neovim/issues/3469
[viminfo]: http://neovim.io/doc/user/options.html#%27viminfo%27
[shada]: http://neovim.io/doc/user/options.html#%27shada%27

### 2015/09/09

The [`'encoding'`][encoding] option can no longer be changed after [initialization][].

See [#2929][2929] for more information.

[2929]: https://github.com/neovim/neovim/pull/2929
[encoding]: http://neovim.io/doc/user/options.html#%27encoding%27
[initialization]: http://neovim.io/doc/user/starting.html#initialization

### 2015/07/26

The behavior of the [`mkdir()`][mkdir] function has changed:

1. Assuming /tmp/foo does not exist and /tmp can be written to,
   `mkdir('/tmp/foo/bar', 'p', 0700)` will create both /tmp/foo and /tmp/foo/bar
   with the octal permissions 0700.
   Vim's mkdir() will create /tmp/foo with 0755.
2. If you try to create an existing directory with `'p'`, such as with `mkdir('/', 'p'))`, mkdir() will silently fail. In Vim this was an error.
3. Upon failure, mkdir() related error messages now include strerror() text.

See [#3041][3041] for more information.

[mkdir]: http://neovim.io/doc/user/eval.html#mkdir%28%29
[3041]: https://github.com/neovim/neovim/pull/3041

### 2015/07/20

The `Print` command has been removed. It works the same as `print`, so use that instead.

See [#3049][3049] for more information.

[3049]: https://github.com/neovim/neovim/pull/3049

### 2015/07/20

The default value for the `'history'` option has changed from `50` to `10000`.
To emulate the old behavior, add the following to your `nvimrc`:

```vim
set history=50
```

See [#2868][2868] and [#2676][2676] for more information.

[2868]: https://github.com/neovim/neovim/pull/2868
[2676]: https://github.com/neovim/neovim/issues/2676

### 2015/07/19

The POSIX `'cpoptions'` flags have been removed. The `VIM_POSIX` environment variable now has no effect.

Attempting to add any of the following flags to `'cpoptions'` will trigger an error: `\` `.` `/` `&` `|` `{` `#`

See [#2943][2943] for more information.

[2943]: https://github.com/neovim/neovim/pull/2943

### 2015/07/15

The [`tearoff`][tearoff] command has been removed. It was never actually implemented, so the only functional difference should be that

```vim
exists(':tearoff')
```
now returns `0` instead of `2`.

See [#3003][3003] and [#3007][3007] for more information.

[tearoff]: http://vimdoc.sourceforge.net/htmldoc/gui_w32.html#:tearoff
[E319]: http://neovim.io/doc/user/message.html#E319

[3003]: https://github.com/neovim/neovim/issues/3003
[3007]: https://github.com/neovim/neovim/pull/3007
[5529]: https://github.com/neovim/neovim/pull/5529
[4411]: https://github.com/neovim/neovim/pull/4411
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

[`DECSCUSR`] (http://vt100.net/docs/vt510-rm/DECSCUSR) sequence가 ​​터미널에 "unwrapped" 되어 전송 됩니다. 
이것은 tmux 사용자에게 영향을 미치며, 커서 스타일 변경 사항은 상위 터미널에 대해 tmux 분할 창으로 현지화 됩니다.


귀하의 터미널에 따라 이것은 break 커서 스타일을 변경할 수 있습니다;
 그런 일이 발생하면 nvim 매뉴얼에서 `NVIM_TUI_ENABLE_CURSOR_SHAPE` (`man 1 nvim`)을 보십시오.

자세한 내용은 [# 3165] (https://github.com/neovim/neovim/pull/3165)를 참조하십시오.

### 2016/02/04

`NVIM_TUI_ENABLE_TRUE_COLOR` 환경 변수는 더 이상 `has ( 'gui_running')`을 설정하지 않습니다.
 이것은 고정 될 때까지 (깨진) 색상 표가 이상하게 보일 수 있다는 것을 의미하지만 더 중요한 것은 `has ( 'gui_running')의 결과에 따라 결정을 내리는 다양한 플러그인이 사용자를 오해하지 않도록 한다는 뜻입니다. 
터미널 외부에서 실행 중입니다.

** 참고 : ** [jellybeans] (https://github.com/nanotech/jellybeans.vim) 및 [이 molokai 포크] (https://github.com/justinmk/molokai)는 실제 색상으로도 작동하는 것으로 알려져 있습니다 
 이 변경 후에 작동하지 않는 색상 표는 수정해야 합니다.
 ( 'ctermfg` /`ctermbg`과`guifg` /`guibg`, _without_ checking` has ('gui_running ')`)을 설정해야 합니다.

자세한 내용은 [# 4155] (https://github.com/neovim/neovim/pull/4155)를 참조하십시오.

### 2016/01/14

``swapsync '` 옵션이 삭제 되었습니다. 스왑 파일은 쓰여진 후에 항상 `fsync (2)`d가 됩니다.

자세한 내용은 [# 4009] (https://github.com/neovim/neovim/pull/4009)를 참조하십시오.

### 2016/01/08

`: version`은 `v0.1.1 -... '대신 `v0.1.2 -...`를 보고합니다. 
이것은`v0.1.2`가 발표 된 것이 아니라 http://semver.org/에 잘 부합 함을 의미합니다.

자세한 내용은 [# 3839] (https://github.com/neovim/neovim/pull/3839)를 참조하십시오.

### 2015/12/12

Getscript 플러그인이 제거되어 `GLVS`,`GetLatestVimScripts` 및 `GetScripts` 명령이 더 이상 지원되지 않습니다.
Getscript 사용자는 [vim-plug] []와 같은 타사 플러그인 관리자로 이동하는 것을 고려해야 합니다.
 
자세한 내용은 [# 2231] [2231] 및 [# 3826] [3826]을 참조하십시오.

[vim-plug]: https://github.com/junegunn/vim-plug
[2231]: https://github.com/neovim/neovim/issues/2231
[3826]: https://github.com/neovim/neovim/pull/3826

### 2015/11/11

`-X` 명령 행 플래그는 아무 작업도 아니며 제거되었습니다.

자세한 내용은 [# 3641] [3641]을 참조하십시오.

[3641]: https://github.com/neovim/neovim/pull/3641

### 2015/11/07

`open` 명령이 제거되었습니다. 그것은 `visual`과 동일하게 동작하므로 대신 사용하십시오.

자세한 내용은 [# 3569] [3569]을 참조하십시오.

[3569]: https://github.com/neovim/neovim/pull/3569

### 2015/10/26

Neovim은 이제 XDG 구성을 지원 합니다. 
** 기본 설정 경로는 ** 변경되었으므로 `~ / .nvimrc`와`~ / .nvim /`은 기본적으로 발견되지 않습니다. 
빠른 이동 단계는 [`: help nvim-from-vim`
(https://github.com/neovim/neovim/blob/42047acb4f07c689936b051864c6b4448b1b6aa1/runtime/doc/nvim_from_vim.txt#L12-L18)을 참조하십시오.

tl;dr:

- 기본 사용자 설정 디렉토리는 이제`~ / .config / nvim /`입니다.
- 기본 "vimrc"위치는 이제`~ / .config / nvim / init.vim`입니다.

### 2015/10/17

[``viminfo '] [viminfo] 옵션은 이제 [``shada '`] [shada]의 별명입니다. 
[``viminfo '`] [viminfo]는 더 이상`n`을 포함 할 수 없으며 더 이상 Vim과 공유 될 수 없습니다.

자세한 내용은 [# 3469] [3469]을 (를) 참조하십시오.

[3469]: https://github.com/neovim/neovim/issues/3469
[viminfo]: http://neovim.io/doc/user/options.html#%27viminfo%27
[shada]: http://neovim.io/doc/user/options.html#%27shada%27

### 2015/09/09

[``encoding '`] [encoding] 옵션은 [initialization] [] 후에 더 이상 변경할 수 없습니다.

자세한 내용은 [# 2929] [2929]를 참조하십시오.

[2929]: https://github.com/neovim/neovim/pull/2929
[encoding]: http://neovim.io/doc/user/options.html#%27encoding%27
[initialization]: http://neovim.io/doc/user/starting.html#initialization

### 2015/07/26

[`mkdir ()`] [mkdir] 함수의 동작이 변경 되었습니다 :

1. / tmp / foo가 존재하지 않고 / tmp에 기록 될 수 있다고 가정하면,
   mkdir ( '/ tmp / foo / bar', 'p', 0700)`은 / tmp / foo와 / tmp / foo / bar를 8 진 권한 0700으로 생성합니다.
   Vim의 mkdir ()은 / tmp / foo를 0755로 생성합니다.
2. mkdir ( '/', 'p'))`와 같이 ``p ''로 기존 디렉토리를 만들려고하면 mkdir ()이 자동으로 실패합니다. Vim에서 이것은 오류였습니다.
3. 오류가 발생하면 mkdir () 관련 오류 메시지에 strerror () 텍스트가 포함됩니다.

자세한 내용은 [# 3041] [3041]을 참조하십시오.

[mkdir]: http://neovim.io/doc/user/eval.html#mkdir%28%29
[3041]: https://github.com/neovim/neovim/pull/3041

### 2015/07/20

`Print` 명령이 제거되었습니다. 그것은`print`와 똑같이 작동하기 때문에 대신 그것을 사용하십시오.

자세한 내용은 [# 3049] [3049]을 참조하십시오.

[3049]: https://github.com/neovim/neovim/pull/3049

### 2015/07/20

``history '' 옵션의 기본값은 `50`에서 `10000`으로 변경 되었습니다.
이전 동작을 모방하려면 다음을 `nvimrc`에 추가하십시오 :

```vim
set history=50
```

자세한 내용은 [# 2868] [2868] 및 [# 2676] [2676]을 참조하십시오.

[2868]: https://github.com/neovim/neovim/pull/2868
[2676]: https://github.com/neovim/neovim/issues/2676

### 2015/07/19

POSIX의 'cpoptions'플래그가 제거되었습니다. `VIM_POSIX` 환경 변수는 이제 효과가 없습니다.

``cpoptions ''에 다음 플래그 중 하나를 추가하려고 시도하면 에러가 발생합니다 :

`\``.``/``&````{``#`

자세한 내용은 [# 2943] [2943]을 참조하십시오.

[2943]: https://github.com/neovim/neovim/pull/2943

### 2015/07/15

[tearoff] [tearoff] 명령이 제거되었습니다. 실제로 구현 된 적이 없기 때문에 유일한 기능상의 차이점은 없습니다.

```vim
exists(':tearoff')
```
이제 '2'대신 '0'을 반환합니다.

자세한 내용은 [# 3003] [3003] 및 [3007] [3007]을 참조하십시오.

[tearoff]: http://vimdoc.sourceforge.net/htmldoc/gui_w32.html#:tearoff
[E319]: http://neovim.io/doc/user/message.html#E319

[3003]: https://github.com/neovim/neovim/issues/3003
[3007]: https://github.com/neovim/neovim/pull/3007
[5529]: https://github.com/neovim/neovim/pull/5529
[4411]: https://github.com/neovim/neovim/pull/4411
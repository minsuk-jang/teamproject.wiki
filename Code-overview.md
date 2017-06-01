다음은 소스 코드를 둘러 볼 수 있는 몇 가지 힌트입니다.  
이것은 그다지 복잡하지는 않지만, 여러분들을 시작하게 만들것입니다.

## Jumping around

`ctags -R`을 사용하여 `: tag` 명령에 대한 태그 파일을 생성하십시오. 
(대부분의 배포판에서 제공하는 기본 'ctags'대신 [universal-ctags](https://github.com/universal-ctags/ctags)를 권장합니다. [Development-tips](https://github.com/neovim/neovim/wiki/Development-tips#navigating-the-code)도 참조하십시오.

함수 또는 변수 정의로 이동하려면 커서를 이름으로 이동하고 `CTRL-]`명령을 사용하십시오. 
뒤로 이동하려면 `CTRL-T` 또는 `CTRL-O`를 사용하십시오.

파일로 건너 뛰려면 이름에 커서를 놓고 `gf` 명령을 사용하십시오.

대부분의 코드는 명백한 이름 (불완전한 목록)이 있는 파일에서 찾을 수 있습니다.
*   [buffer.c](../blob/master/src/nvim/buffer.c)	   버퍼 조작 (로드 된 파일)
*   [diff.c](../blob/master/src/nvim/diff.c)	   diff 모드 (vimdiff)
*   [eval.c](../blob/master/src/nvim/eval.c)	   표현 평가
*   [fileio.c](../blob/master/src/nvim/fileio.c)	  파일 읽기 및 쓰기
*   [fold.c](../blob/master/src/nvim/fold.c)	   folding
*   [getchar.c](../blob/master/src/nvim/getchar.c)  문자 및 키 mapping 가져 오기
*   [mark.c](../blob/master/src/nvim/mark.c)	   부호
*   [mbyte.c](../blob/master/src/nvim/mbyte.c)	   multi-byte 문자처리
*   [memfile.c](../blob/master/src/nvim/memfile.c)  swapfile에 버퍼용 lines 저장하기
*   [memline.c](../blob/master/src/nvim/memline.c)  memory에 버퍼용 lines 저장하기
*   [menu.c](../blob/master/src/nvim/menu.c)	   메뉴
*   [message.c](../blob/master/src/nvim/message.c)  (오류) 메세지
*   [ops.c](../blob/master/src/nvim/ops.c)          연산자 취급 (`d`,`y`,`p`)
*   [option.c](../blob/master/src/nvim/option.c)	   옵션
*   [quickfix.c](../blob/master/src/nvim/quickfix.c)  quickfix 명령 (`: make`,`: cn`)
*   [regexp.c](../blob/master/src/nvim/regexp.c)	   pattern 대조
*   [screen.c](../blob/master/src/nvim/screen.c)	   윈도우 업데이트
*   [search.c](../blob/master/src/nvim/search.c)	   pattern 검색
*   [spell.c](../blob/master/src/nvim/spell.c)	   맞춤법 검사
*   [syntax.c](../blob/master/src/nvim/syntax.c)	   구문 및 기타 강조 표시
*   [tag.c](../blob/master/src/nvim/tag.c)	   태그
*   [terminal.c](../blob/master/src/nvim/terminal.c)	   통합 터미널 emulator
*   [undo.c](../blob/master/src/nvim/undo.c)	   실행 취소 및 다시 실행
*   [window.c](../blob/master/src/nvim/window.c)	   분할 윈도우 처리
	

## 주요 변수

현재 모드는 `State`에 저장됩니다.
그것이 가질 수 있는 값은 `NORMAL`,`INSERT`,`CMDLINE` 등입니다.

현재 창은 `curwin`입니다. 현재 버퍼는 `curbuf`입니다.
이것은 창에서 커서 위치, 옵션 값, 파일 이름 등을 갖는 구조를 가리킵니다.

모든 전역 변수는 [globals.h](../blob/master/src/nvim/globalals.h)에 선언되어 있습니다.


## 메인 루프

이것은 편리하게`main_loop ()`라고 불립니다.
몇 가지를 업데이트 한 다음 명령을 처리하기 위해 `normal_cmd ()`를 호출합니다. 
명령이 완료되면 리턴됩니다.

기본적인 생각은 Vim이 사용자가 문자를 입력 할 때까지 기다렸다가 다른 문자가 필요할 때까지 처리한다는 것입니다.
따라서 Vim이 문자 입력을 기다리는 곳이 몇 군데 있습니다.
이를 위해 `vgetc ()`함수가 사용됩니다.
또한 mapping을 처리합니다.

화면 업데이트는 대부분 명령이나 일련의 명령이 끝날 때까지 연기됩니다.
이 작업은 `update_screen ()`에 의해 수행됩니다.
`win_update ()`는 모든 윈도우에 대해 `win_line ()`을 호출합니다.
자세한 설명은 [screen.c](../blob/master/src/nvim/screen.c)의 시작 부분을 참조하십시오.


## 명령 줄 모드

`:`를 타이프 ​​할 때, `normal_cmd ()`는 `getcmdline ()`을 호출하여 Ex 명령으로 라인을 얻습니다.  
`getcmdline ()`은 각 입력 된 문자를 처리 할 루프를 포함합니다.
`<CR>`, `<Esc>' 또는 명령 행 모드를 끝내는 다른 문자를 치면 되돌아옵니다.

## Ex 명령

Ex 명령은 `do_cmdline ()`함수에 의해 처리됩니다.  
`:` 명령 행의 일반 구문 분석을 수행하고 각각의 별도 명령에 대해 `do_one_cmd ()`를 호출합니다. 
while 루프도 처리합니다.

`do_one_cmd ()`는 범위와 일반 인자를 파싱하여 exarg_t에 넣고 명령을 처리하는 함수에 넘깁니다.

`:` 명령은 [ex_cmds_defs.h](../blob/master/src/nvim/ex_cmds_defs.h)에 나열되어 있습니다.
각 항목의 세 번째 항목은 명령을 처리하는 함수의 이름입니다.
마지막 항목은 명령에 사용되는 flag입니다.

## 일반 모드 명령

표준 모드 명령은 `normal_cmd ()`함수에 의해 처리됩니다.
또한 선택적 명령 수와 일부 명령에 대한 추가 문자를 처리합니다. 
이것들은 명령을 처리하는 함수에 `cmdarg_t`로 전달됩니다.

[normal.c](../blob/master/src/nvim/normal.c)에 `nv_cmds` 테이블이 있습니다.
이 테이블은 모든 명령의 첫 번째 문자를 나열합니다.
각 항목의 두 번째 항목은 명령을 처리하는 함수의 이름입니다.


## 모드 명령 삽입

`i` 또는 `a` 명령을 수행 할 때, `normal_cmd ()`는 `edit ()`함수를 호출합니다.
다음 문자를 기다리고 루프를 처리합니다. 
삽입 모드를 종료하면 되돌아갑니다.

## 옵션

[options.c](../blob/master/src/nvim/options.c)에는 options []과 같은 모든 옵션 이름 목록이 있습니다.

# 코드 개요 (시각화)

![facebook / pfff로 생성 된 코드 시각화](http://i.imgur.com/GApvG0J.png)

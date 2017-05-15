테스트는 크게 *unit 테스트* ([test/unit](https://github.com/neovim/neovim/tree/master/test/unit) directory) 와 *functional 테스트* ([test/functional](https://github.com/neovim/neovim/tree/master/test/functional) directory)로 나뉩니다. 기존 테스트 중 하나를 템플릿으로 사용하여 새 테스트를 작성합니다.

- _Unit_ 테스트는 LuaJit [FFI] (http://luajit.org/ext_ffi.html)에 의해 로드되고 호출되는 공유 라이브러리로 테스트를 컴파일하여 수행됩니다.
- _Functional_테스트는 RPC에 의해 주도되므로 LuaJit (Lua와 반대)을 필요로하지 않습니다.

Lua의 주요개념을[key concepts of Lua in 15 minutes](http://learnxinyminutes.com/docs/lua/)에서 배울 수 있습니다.

## Running Tests

[Building Neovim](https://github.com/neovim/neovim/wiki/Building-Neovim#running-tests)을 참조하시오.

## Guidelines for writing tests

- 테스트의 구성 및 가독성을 위해 [BDD] (http://en.wikipedia.org/wiki/Behavior-driven_development) 지침을 고려하십시오. 
테스트중인 내용(해당되는 경우 환경)을 기술하고 동작을 나타내는 spec을 작성하십시오.
- 모듈 전역 변수에서만 볼 수 있는 부작용이있는 정적함수를 테스트하려면 수정 된 변수에 대한 접근자를 만듭니다
예를들어, 정적 변수를 수정하는 misc1.c의 함수를 테스트하고,`test / c-helpers / misc1.c` 파일을 만들고, 함수 호출 후에 값을 검색하는 함수를 추가한다고 가정 해 보겠습니다. `test / c-helpers` 파일은 테스트 공유 라이브러리를 빌드 할 때만 컴파일됩니다.
- Luajit은 함수 프로토 타입에 사용되는 유형 및 상수 선언에 대해 알아야합니다. [helpers.lua] (https://github.com/neovim/neovim/blob/master/test/unit/helpers.lua) 파일은 자동으로`types.h '를 파싱하므로 테스트 된 함수에서 사용 된 유형은 반드시 이동되어야 하며 테스트 파일의 선언을 다시 작성하지 않아도됩니다.
- 매크로 상수는 열거 형으로 작성해야 자동으로 테스트에서 참조할 수 있습니다.
- Busted는 다양한 "output providers"를 지원합니다. The **[gtest](https://github.com/Olivine-Labs/busted/pull/394) output provider**는 테스트를 진단하는 데 유용 할 수있는 자세한 정보를 보여줍니다. Makefile을 수정하거나`make CMAKE_EXTRA_FLAGS = -DBUSTED_OUTPUT_TYPE = gtest`를 사용하여 컴파일하면 활성화됩니다.
- **Use busted's `pending()` feature** to skip tests ([example](https://github.com/neovim/neovim/commit/5c1dc0fbe7388528875aff9d7b5055ad718014de#diff-bf80b24c724b0004e8418102f68b0679R18)). `if-else`로 테스트를 건너 뛰지 마십시오. 기능 테스트가 외부요인에(e.g. the existence of `md5sum` on `$PATH`) 의존하는 경우, 외부 요소가 없다면`pending ()`을 통해 테스트를 건너 뜁니다. 이렇게하면 * total * 테스트 횟수 (성공 + 실패 + 오류 + 보류 중)가 모든 환경에서 동일하게 유지됩니다.
    - *Note:* `pending()` is ignored if it is missing an argument _unless_ it is [contained in an `it()` block](https://github.com/neovim/neovim/blob/d21690a66e7eb5ebef18046c7a79ef898966d786/test/functional/ex_cmds/grep_spec.lua#L11). Provide empty function argument if the `pending()` call is outside of `it()` ([example](https://github.com/neovim/neovim/commit/5c1dc0fbe7388528875aff9d7b5055ad718014de#diff-bf80b24c724b0004e8418102f68b0679R18)).
- Use `make testlint` for using the shipped luacheck program ([supported by syntastic](https://github.com/scrooloose/syntastic/blob/d6b96c079be137c83009827b543a83aa113cc011/doc/syntastic-checkers.txt#L3546)) to lint all tests.

### Where tests go

- _Unit tests_ ([test/unit](https://github.com/neovim/neovim/tree/master/test/unit))  should match 1-to-1 with the structure of `src/nvim/`, because they are testing functions directly. E.g. unit-tests for `src/nvim/undo.c` should live in `test/unit/undo_spec.lua`.
- _Functional tests_ ([test/functional](https://github.com/neovim/neovim/tree/master/test/functional)) are higher-level (plugins and user input) than unit tests; they are organized by concept. 
    - Try to find an existing `test/functional/*/*_spec.lua` group that makes sense, before creating a new one.

## Checklist for migrating legacy tests

**Note:** Only "old style" (`src/testdir/*.in`) legacy tests should be converted. Please _do not_ convert "new style" Vim tests (`src/testdir/*.vim`). The "new style" Vim tests are faster than the old ones, and converting them takes time and effort better spent elsewhere.

- Remove the test from the Makefile (`src/nvim/testdir/Makefile`).
- Remove the associated `test.in`, `test.out`, and `test.ok` files from `src/nvim/testdir/`.
- Make sure the lua test ends in `_spec.lua`.
- Make sure the test count increases accordingly in the build log.
- Make sure the new test contains the same control characters (`^]`, ...) as the old test.
  - Instead of the actual control characters, use an equivalent textual representation (e.g. `<esc>` instead of `^]`). The `scripts/legacy2luatest.pl` script does some of these conversions automatically.

## Tips

- Really long `source([=[...]=])` blocks may break syntax highlighting. Try `:syntax sync fromstart` to fix it.
## Pull 요청

"Cleanup" PR에는 변경 될 기능을 포함하는 단위 테스트가 포함되어야 합니다. 
그러면 회귀, 향후 변경 및 Vim-patch 병합에 대해 더 확신 할 수 있습니다.

예를 들어, [coveralls] (https://coveralls.io/builds/3555525/source?filename=src%2Fnvim%2Fbuffer.c)가 `build_stl_str_hl`이 우리의 테스트에서 다루지 않는 것을 보여 준다면 ` build_stl_str_hl`은 단위 테스트 범위를 포함해야합니다.

## Frozen legacy 모듈

Vim을 구조적으로나 미적으로 리펙토링하는 것은 Neovim의 중요한 목표입니다.
그러나 Bram에 의해서만 유지 관리되기 때문에 크게 변경해서는 안되는 모듈이 있습니다.
누군가가 이러한 모듈의 "소유권"을 갖기 전까지는 이러한 모듈에 중요한 변경 (코드를 재배치하는 스타일이나 구조적인 변경 포함)의 비용이 그 이익보다 중요합니다. 모듈은 다음과 같습니다.
- `regexp.c`
- `regexp_nfa.c`
- `syntax.c`
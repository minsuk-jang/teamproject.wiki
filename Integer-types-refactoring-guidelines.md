### 소개
많은 다른 작업에서 정수 유형을 refactoring 하는 것이 필요합니다 : 
- 부호가 있거나 부호없는 유형과 암시적 변환이 혼합되어 오류가 발생하지 않도록 하십시오.
- 적절한 경우 크기 의미를 강조합니다.
- 형변환 할 필요없이 `size_t '값을 반환하는 시스템 함수를 준수합니다.
- 우리가 조작 할 수 있는 것들의 크기에 불필요한 제한이 부과되지 않도록 하십시오.
- 명시적 형변환으로 인해 데이터가 잘릴 수 있습니다.
- 기타.

이러한 종류의 refactoring을 어떻게 수행해야 하는지에 동의하는 것이 중요합니다.
하나 :

- 완전히 옳다는 하는 것은 어려운 일입니다.
  모든 가능한 상황에 대해 굳건한 규칙 집합은 어울리지 않습니다.
- **이 지침은 새로운 사람들이 이러한 문제에 직면 할 수 있도록 돕고 더 많은 경험이있는 사람들이 코드가 동질화되도록 합의를 도출하기위한 원칙을 수립하는 기본 틀이 될 것입니다.**
- 더 이상 생각하지 않고 적용하는 것과 같은 일련의 기계적인 규칙이 될 의도는 없습니다.
- 모든 특정 사례는 조치를 취하기 전에 신중하게 분석해야 합니다.

즉, 조언은 다음과 같습니다.

### long 유형
- `size_t`의 의미를 지닌 `long_u`
- `uint64_t`의 의미가 없는 `long_u`
- `long`의 의미:
    * 간편한 전환을 쉽게 할 수 있습니다. --> `size_t` <br/>
       (일반적인 문제가 발생하지 않는 문제를 확인하십시오.)
    * 부호가 있는 변환이 어렵다. --> `ssize`  <br/>
       (예를 들어, 빼기가 포함 된 복잡한 코드) <br/>
      참고 :`ssize`는 `src / nvim / types.h`에 정의된 프로젝트 차원의 typedef입니다.
- 크기 의미없는 `long` --> `int64_t`

### Int 유형
- 크기 의미를 갖는 `int`:
     * 간편한 전환을 쉽게 할 수 있습니다. --> `size_t` <br/>
       (일반적인 문제가 발생하지 않는 문제를 확인하십시오.)
    * 부호가 있는 변환이 어렵다. --> `ssize`  <br/>
       (예를 들어, 빼기가 포함 된 복잡한 코드) <br/>
- 크기 의미없는 `int` --> `int`

### 특별한 케이스

위의 일반적인 조언에도 불구하고 더 엄격한 타이핑을 선호하는 경우가 있습니다.

#### 구조체 필드
가능한 경우 구조체를 작게 유지해야합니다. 마지막까지:
- 가능한 경우 고정 너비 유형 (`int32_t`,`uint32_t` 등)을 사용하십시오. 이것은:
- 지정된 너비가 항상 충분하다는 것을 확신 할 수 있는 경우에만 수행하십시오. 그래서:
- 필드에 임의 / 불필요한 제한을 두지 마십시오.
- 예 : 필드가 명확한 크기 의미를 가지고 있고 특별한 이유가 없으면 `size_t` /`ssize`를 사용하십시오. 
  필드에 임의 / 불필요한 제한을 두지 마십시오.

#### 외부 인터페이스
- 전송 / 직렬화 메커니즘을 통해 다른 프로세스를 연결하는 함수의 경우 고정 폭 유형이 선호됩니다. 
  예를 들어`msgpack_rpc.h`에서 :

  ```c
bool msgpack_rpc_integer_result(uint32_t result,
                                msgpack_object *req,
                                msgpack_packer *res);
```

- For functions part of a public API, native types are preferred. For example, in a hypothetical `libneovim.h`:

  ```c
int neovim_get_current_buffer(void);
```

### Type cascading
Once you have some input variable you have to deal with (be it a struct field, a function parameter, or even a global), the issue arises whether to cascade that type in code dealing with it, or using a wider type if considered better for some reason. Typical example is, once you have a fixed-width struct field, code dealing with it (function variables/parameters) should also use fixed-width types, or could types we widened to some other enclosing type? In principle, we say:
- If access to input variable is read-only, then it's safe to use wider types if some other reason makes them preferable, as you will be only upcasting the value.
- If access to input variable can be read/write, then intermediate variables/params should try to maintain input variable's type as much as possible. If not, you will end up with a downcast somewhere that will require an assert/some other kind of guard/error handling.

### Loops
We find [this](http://gustedt.wordpress.com/2013/07/15/a-praise-of-size_t-and-other-unsigned-types/) pretty convincing, taking great care not to incurr in errors described [here](http://www.eschertech.com/articles/items/art100407.html). From that, we conclude:

In loops, we have a *counter* variable and a *limit* expression (*condition* being a comparison between *counter* and *limit*). Issues can arise mainly because of implicit conversions in *limit* expression, as well as mixing different-signedness types in *condition* (i.e., when *counter* and *limit* have types of different signedness). To avoid/reduce implicit conversion and type-signedness-mixing problems:

- If possible, try to avoid different-signedness types in variables within *limit* expression (many errors are because implicit conversion from signed type to unsigned one).
- In principle, *limit* expression's type determines *counter*'s type. If *limit* expression is `size_t`, so is counter. If *limit* expression is `ssize`, so is counter. And so on.
- If resulting type of *counter* and *limit* is unsigned:
    * Check *limit* expression  for frontier values (e.g., when size is zero).
    * Avoid *condition* using substractions (unless guarded so that it can be proved for result to always be positive). Prefer equivalent condition using additions on the other side.
- As an optimization, you could use plain `int` instead of `ssize`, or `unsigned int` instead of `size_t`, but only if you are sure that those types will be enough always. Please try not to impose arbitrary/unneeded limits.
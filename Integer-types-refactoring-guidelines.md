### Introduction
In many different tasks, the need arises to refactor integer types, mainly to:
- avoid errors because of mixing of signed/unsigned types and implicit conversions.
- emphasize size semantics where appropriate.
- conform with system functions returning `size_t` values without the need of casting. 
- ensure no unneeded limits are imposed on sizes of things we can operate on.
- avoid possible data truncation because of explicit casting.
- etc.

It's important to agree on how this kind of refactoring should be done.
However: 

- This is a difficult thing to get completely right. No hard-and-fast set of rules will match every possible situation.
- **This set of guidelines intends to be a framework establishing principles** to help new people to confront these problems, and for more experienced people to have a consensus so that code is homogeneous. 
- **It does not intend to be a set of mechanical rules to be applied without further thinking, or to be dogmatic about**.
- Every particular case should be carefully analyzed before taking actions on it.

That said, here goes the advice:

### Long types
- `long_u` with size semantics (all, or mostly all) --> `size_t`
- `long_u` without size semantics (rare, if ever) --> `uint64_t`
- `long` with size semantics:
    * signedness conversion easy --> `size_t` <br/>
       (check for signedness conversion usual problems).
    * signedness conversion difficult --> `ssize`  <br/>
       (for example, complicated code involving subtractions) <br/>
       Note: `ssize` is a project-wide typedef defined in `src/nvim/types.h`.
- `long` without size semantics --> `int64_t`

### Int types
- `int` with size semantics:
    * signedness conversion easy --> `size_t` <br/>
       (check for signedness conversion usual problems).
    * signedness conversion difficult --> `ssize` <br/>
       (for example, complicated code involving subtractions) 
- `int` without size semantics --> `int`

### Special cases
In spite of the general advice above, there are some cases where we prefer more tight typing.

#### Struct fields
We should try to keep structs small, if possible. To that end:
- Use fixed width types (`int32_t`, `uint32_t`, etc.), if possible. This is:
- Do that only if you can be sure that the specified width will always be enough. So:
- Please don't impose arbitrary/unneeded limits on fields. 
- For example: If a field has clear size semantics and there's no particular reason to impose a restriction on it, use `size_t`/`ssize`.

#### External interfaces
- For functions interfacing other processes over a transport/serialization mechanism, fixed-width types are preferred. For example, in `msgpack_rpc.h`:

  ```c
bool msgpack_rpc_integer_result(uint32_t res
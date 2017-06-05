다음은 Vim이 모드간에 입력 및 전환을 읽는 방법에 대한 아이디어입니다. 
실제 코드는 훨씬 더 복잡하지만 다음과 같은 기본 흐름을 따릅니다.


```c
while (1) {
  normal_mode_process_byte(getc());
}

void normal_mode_process_byte(char c) {
  if (c == 'i') // enter insert mode
    while (1) {
	  insert_mode_process_byte(getc());
	}
}
```
   
수행해야 할 일은 입력을 버퍼링하고, 모드 특정 입력 처리 함수에 위임하거나, 필요한 경우 변환 편집기 상태를 전달하는 함수 (예 :`process_byte (char c)`)로 모든 읽기 루프를 제거하고 대체하는 것입니다. 
내용은 다음과 같습니다 : 


```c
void process_byte(char c) {
  if (mode == NORMAL)
    normal_mode_process_byte(c);
  else if (mode == INSERT)
    insert_mode_process_byte(c);
  ...
}

void normal_mode_process_byte(char c) {
  if (c == 'i') {
    mode = INSERT;
    return;
  }
  ...
}
```
   
편집기를 상태 기계라고 생각하십시오. 입력을 읽고 기계에 입력하면 활성 버퍼, 전환 모드 등이 변경 될 수 있습니다. 
요점은 : 기계가 IO 기능을 직접 호출해서는 안된다는 것입니다.


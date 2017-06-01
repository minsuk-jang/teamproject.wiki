[doxygen](http://www.stack.nl/~dimitri/doxygen/)을 사용하여 상호 참조가 있는 주석이 달린 소스 코드뿐만 아니라 
neovim에 있는 모든 함수의 call 그래프를 작성할 수 있습니다. (현재 neovim은 doxygen 주석을 사용하지 않습니다)

그렇게 하기 위해서는 neovim 루트 디렉토리에 있는 적절한 설정 파일을 가지고 doxygen 명령을 실행해야 합니다.

```doxygen configfile```

`-g` 플래그를 사용하여 doxygen으로 기본 설정 파일을 생성 할 수 있습니다.

```doxygen -g configfilename```

call 그래프를 생성하려면 doxygen 구성 파일에 다음 옵션을 설정해야 합니다.

```
# This first one is optional
PROJECT_NAME           = "Neovim"
OPTIMIZE_OUTPUT_FOR_C  = YES
EXTRACT_ALL            = YES
EXTRACT_STATIC         = YES
# Set only the dirs you want
INPUT                  = src/ test/
RECURSIVE              = YES
SOURCE_BROWSER         = YES
HAVE_DOT               = YES
# Set according to your system
DOT_NUM_THREADS        = 3
CALL_GRAPH             = YES
CALLER_GRAPH           = YES
```

(위의 변경 사항이 적용된 기본 설정 파일은 [here](http://sillymon.ch/data/graphconfig)에서 찾을 수 있습니다.)

doxygen을 시작할 때 설치되는 ```dot``` 프로그램 ([graphviz](http://www.graphviz.org/) 도구 모음)이 필요합니다. 
Doxygen은 이것을 호출하여 그래프를 생성합니다.

**주의 : ** 위의 구성으로 인해 doxygen이 약 30분 동안 실행되고 약 2.1GB 상당의 문서가 생성됩니다.
 
callgraphs의 최신 버전을 위해서는  [here](http://sillymon.ch/neovim/html/index.html)에 액세스 할 수 있어야 합니다.
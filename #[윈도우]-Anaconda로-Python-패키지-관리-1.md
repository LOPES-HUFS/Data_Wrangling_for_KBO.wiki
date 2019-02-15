2019-02-15

안녕하세요. LOPES 팀의 김태우 입니다. 윈도우에서 아나콘다를 사용해 패키지 관리하는 방법을 정리하여 공유하고자 합니다. 기존 맥과 우분투에서는 간단한 코드 몇 줄로 정리되는 반면에 윈도우에서는 설치·실행 과정이 다소 복잡해 쉽게 사용할 수 있도록 정리해보았습니다.

## 아나콘다Anaconda 설치와 환경설정

아나콘다로 파이썬 패키지를 관리할 때의 장점은 크게 다음과 같습니다.
첫째, 프로젝트별로 패키지를 관리할 수 있습니다.
둘째, 프로젝트를 공유할 경우 해당 패키지들을 일괄 설치할 수 있습니다.
셋째, 패키지 간의 불필요한 충돌을 예방할 수 있습니다.


준비작업: 아나콘다Anaconda 설치

[Anaconda 홈페이지](https://www.anaconda.com/distribution/#download-section
)에서 Anaconda 프로그램을 다운로드 합니다. `Python 3.7 version`을 받으시면 좋습니다.


다운로드가 완료되면, `Anaconda3-2018.12-Windows-x86_64.exe` 파일을 클릭하여 Python을 설치합니다. 참고로 수시로 프로그램이 업그레이드하기 때문에 파일명은 바뀔 수 있습니다.


conda 실행하기

다시 설치했으면 시작 프로그램에서 `Anaconda Prompt`을 찾아서 실행합니다. 이후 작업은 모두 여기서 실행합니다.

`conda --version` 명령어는 설치한 conda 버전을 보여줍니다. 에러 메시지가 발생할 경우 `conda update conda` 명령어로 conda를 최신 버전으로 업데이트 합니다. 만약 설치 가능한 최신 버전이 있다면 `Proceed ([y]/n)?`라고 설치 여부를 묻습니다. `y`를 입력하여 업데이트 합니다. 항상 최신 버전으로 업데이트할 것을 추천드립니다.


conda 파일들을 관리하기 위한 새로운 폴더 생성

먼저 conda를 실행하고 관리할 새로운 폴더를 만듭니다. 이와 같이 디렉토리를 생성하고 지정하면 그 장소에 일괄 저장됩니다. 편의를 위해 폴더명을 `Conda`로 만들겠습니다.  앞에서 실행한 `Anaconda Prompt`에서 다음과 같이 입력하면 폴더가 생성되고 디렉토리가 `Conda`로 변경됩니다.

```bash
mkdir Conda
cd Conda
```


conda 환경 관리

conda의 강점은 앞서 언급한 바와 같이 개별 환경을 만들어 관리할 수 있는 점입니다. 프로젝트별로 환경을 설정하면 상호 호환되지 않는 패키지나 파일, 기타 종속변수의 리스크를 줄일 수 있습니다. 새로운 conda 환경을 생성하고 활성화해봅시다.

이 글은 Python 3.7.2 버전을 기준으로 작성되었습니다. `python --versino` 명령어로 본인의 Python 버전을 확인하고 적용합니다.

```bash
conda create --name myenv python=3.7.2
activate myenv
```

`C:\Users\username\conda` 디렉토리 앞에의 `(base)`가 `(myenv)`로 변경었습니다. 디렉토리 앞의 괄호는 conda 환경을 의미합니다. `conda info --envs`를 입력하면 생성되어있는 conda 환경목록을 확인할 수 있습니다. 활성된 환경에 별표 `*`가 표시됩니다. `deactivate` 명령어로 현재 conda 환경을 비활성화 할 수 있습니다. 비활성화 되면 기본값인 `base` 환경으로 변경됩니다.


conda 패키지 관리

정석적인 패키지 관리 순서는 다음과 같습니다.

```bash
conda search pkgname
conda install pkgname

conda list
```

우선 `conda search` 명령어로 설치가능한 모든 패키지를 확인할 수 있습니다. 설치할 패키지명을 알고 있다면 `conda search pkgname`을 검색합니다. 서버에서 검색하는 기능이기 때문에 인터넷이 연결된 환경에서 실행 가능합니다. `conda install pkgname` 명령어를 통해 패키지를 설치합니다. `Proceed ([y]/n)?` 설치할 것인지 물으면 `y`를 입력합니다. 설치가 완료되면 `conda list`로 패키지가 정상적으로 설치되었는지 확인합니다.



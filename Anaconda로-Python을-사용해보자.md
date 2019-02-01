1. Anaconda 설치
  아나콘다 사이트에서 프로그램 다운로드 
  (링크 https://www.anaconda.com/distribution/)


2. Anaconda 시작 
  (참고 https://conda.io/projects/conda/en/latest/user-guide/getting-started.html)
  2-1. [conda --version] : conda가 설치되어 실행 중인지 확인 

  2-2. [conda update conda] : 현재 버전으로 conda를 업데이트
	최신 버전의 conda를 사용할 수 있는 경우 다음을 입력 y하여 업데이트 ( Proceed ([y]/n)? y )


3. Conda 환경 관리
 3-1. [conda create --name ㅇㅇㅇㅇ biopython]  : ㅇㅇㅇㅇ= 설정할 새 환경 이름 

 3-2. [activate ㅇㅇㅇㅇ] : 새 환경을 활성화(사용)

 3-3. [conda info --envs] : Conda 환경목록 확인. 활성 환경은 별표 (*)가있는 환경이다.

 3-4. [deactivate] : 현재 환경을 기본값 ("base")으로 다시 변경(비활성화)한다. 
	

4. Conda 패키지 관리
 4-1. [activate ㅇㅇㅇㅇ] : conda 환경 활성화
      [conda info --envs] : 활성화 되어 있는지 확인 (변경되면 해당 환경에 (*)표가 생긴다)

 4-2. [conda search ㅁㅁㅁ] : 패키지명(ㅁㅁㅁ)을 검색해보자. (물론 인터넷이 연결되어야 한다)
  
 4-3. [conda install ㅁㅁㅁ]  : 패키지를 현재 환경에 설치한다. 진행할 것인지 물으면 y를 입력하면 

 4-4. [conda list] : 설치된 프로그램이 환경에 있는지 확인한다.



5. 가상환경 관리
  5-1. 가상환경 설치

  5-2. 가상환경 실행
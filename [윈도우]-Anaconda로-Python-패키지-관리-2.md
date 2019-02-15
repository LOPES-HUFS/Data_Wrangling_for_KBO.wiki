안녕하세요. LOPES 팀의 김태우 입니다. 이번에는 Anaconda로 웹드라이버를 사용하는 실전편을 준비해보았습니다.

## 아나콘다Anaconda로 웹드라이버Webdriver 활용 

Conda로 셀레니움Selenium 설치

Selenium은 오픈소스 웹드라이버 소프트웨어입니다. Selenium은 C#, Java, Python 등 많은 프로그래밍 언어로 간편하게 도메인 특정 언어(DSL) 기능 테스트를 할 수 있게 해줍니다. 쉽게 말해, 웹페이지를 프로그래밍 언어로 테스트할 수 있습니다. conda 환경에 selenium을 설치하고 `conda list`를 입력해 설치를 확인해봅시다.

```bash
conda config --add channels conda-forge
conda install -n myenv selenium

conda list
```


가상환경 관리
이제 가상환경 설치하고 실행해봅시다. 다음 명령어들을 통해 새 프로젝트를 시작할 폴더를 만들고 그 위치로 이동합니다.

```bash
pip install pipenv
mkdir my_project
cd my_project
```


가상환경에 셀레니움Selenium과 크롬드라이버Chromedriver 설치

생성된 가상환경는 백지상태이기에 selenium을 한번 더 설치해줍니다. [Chromedriver 홈페이지](http://chromedriver.chromium.org/downloads)에서 Chromedriver를 다운받습니다. 압축을 풀고 크롬드라이버 실행파일 `chromedriver.exe`을 가상환경 `my_project` 폴더로 이동시킵니다.

```bash
pipenv install selenium
pipenv shell
python
```

마지막 명령어 `python`을 입력하면 Python이 실행되어 다음과 같은 화면이 나옵니다. 이후 명령은 여기에 입력합니다.

```python
Python 3.7.1 (default, Dec 10 2018, 22:54:23) [MSC v.1915 64 bit (AMD64)] :: Anaconda, Inc. on win32
Type "help", "copyright", "credits" or "license" for more information.
>>>
```


가상환경에서 웹드라이버(Selenium) 실행

가상환경에서 Python을 통해 Selenium 웹드라이버를 실행할 수 있습니다. 연습을 위해 Selenium으로 네이버에 접속하여 접속한 메인화면을 캡쳐해봅시다.

```python
from selenium import webdriver

options = webdriver.ChromeOptions()
options.add_argument("headless")
driver = webdriver.Chrome('chromedriver', chrome_options=options)

driver.get('http://naver.com')
driver.implicitly_wait(3)
driver.get_screenshot_as_file('naver_main.png')
driver.quit()
```

지정된 폴더에 네이버 메인화면 캡쳐 파일 `naver_main.png`이 있는지 확인합니다. 마지막으로 `exit()` 명령어를 입력하여 Python에서 나갑니다. 가상환경을 종료하려면 다시 한번 `exit`를 입력하면 됩니다.

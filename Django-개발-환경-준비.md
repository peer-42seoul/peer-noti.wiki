> Django 개발을 위해 가상환경 설치하기

- 파이썬 3.3 이상 설치 필요
- 가상환경 Django version 4.0.3
- mac OS 기준

## 파이썬 가상환경 설치

- 의존성 충돌 없이 개발을 하기 위해 가상환경을 이용
- 가상환경은 각자 구축하고 git에는 올리지 않음
- 코드 실행 또는 패키지 설치 시 가상환경 실행 후 진행하기
- 가상환경 실행 후 clone 한 폴더로 이동해 Django 코드 실행
- 파이썬 3.3부터 [venv](https://docs.python.org/3/library/venv.html) 모듈이 기본적으로 포함되어 있기 때문에 이를 사용

```bash
>>> cd ~
>>> mkdir venvs
>>> cd venvs
>>> python3 -m venv peer-noti # 파이선 모듈 venv를 사용
```

- `peer-noti`는 생성할 가상 환경의 이름
    - 관용적으로는 `.venv`를 사용
- 가상 환경 실행
    
    ```bash
    >>> cd peer-noti/bin
    >>> source activate # 가상환경 진입
    >>> deactivate # 가상환경 벗어나기
    ```
    
    - 쉽게 진입하기 위해 alias 추가 예시
        
        ```bash
        alias notivenv='source /Users/leejeongmin/venvs/peer-noti/bin/activate’
        ```

- 가상환경에서 내가 설치한 패키지들을 작성해 놓을 파일을 만들어 협업 시 같은 환경으로 패키지 설치하기
    - 내가 설치한 패키지 저장하기
        - `pip freeze > requirements.txt`
            
            ```bash
            asgiref==3.6.0
            Django==4.0.3
            slack-sdk==3.21.3
            sqlparse==0.4.4
            ```
            
    - 상대방이 내가 설치한 패키지를 따라 설치하기
        - `pip install -r requirements.txt`

## Django 설치 확인
- 가상환경 실행 후 확인
```bash
>>> python -m django --version
```
- 장고가 설치되어있지 않다면 가상환경 실행 후 아래 명령어 실행
    
    ```bash
    >>> pip install django==4.0.3
    ```

## Django 개발 서버(로컬 서버) 구동
(보안) `peer-noti/config/my_settings.py` 파일 추가 후
아래 코드를 터미널에서 실행 후 url 접속

```bash
>>> python3 manage.py runserver
```


출처 
> [파이썬의 venv 모듈로 가상 환경 사용하기](https://www.daleseo.com/python-venv/) <br>
> [협업을 위한 가상환경 설정](https://velog.io/@jake0403/%ED%98%91%EC%97%85%EC%9D%84-%EC%9C%84%ED%95%9C-%EA%B0%80%EC%83%81%ED%99%98%EA%B2%BD-%EC%84%A4%EC%A0%95) <br>
> [[점프 투 장고]1-03 장고 개발 환경 준비하기](https://www.notion.so/Django-4a9f71dcb6f14ac4830c745558d2769e?pvs=4#7e60087aa3064140bedea6d380533a42)
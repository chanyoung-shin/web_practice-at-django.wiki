# django
장고는 파이썬 기반 웹프레임워크이다.

## django 시작

먼저 터미널에 django-admin이라고 치면 여러 명령어들이 나온다.

![image](https://github.com/chanyoung-shin/web_practice-at-django/assets/165111440/287412a2-402f-4f5b-b7f5-1b67a0caeefa)

장고의 프로젝트를 시작할려면 django-admin startproject (프로젝트 이름)을 터미널에 입력하면 된다.

위의 setting.py파일에는 프로젝트를 운영하는데 필요한 여러가지 설정들이 들어있다.

urls.py에는  사용자가 접속하는 path에따라 그 요청을 어떻게 처리할지 정해주는 파일이다.

manage.py는 프로젝트를 진행하는데 있어 여러가지 유틸리티가 들어있는 파일이라 생각하면된다.

## django의 원리

![image](https://github.com/chanyoung-shin/web_practice-at-django/assets/165111440/2f228277-c23a-4c4a-88fb-f9d97211bbc5)

장고의 프로젝트의 urls.py에 사용자가 접근하면 urls.py는 적절한 app의 urls.py로 보낸다 이 urls.py는 또다지 적절한 app내의 view의 def로 보내게 되고 def는 model을 통해 DataBase로 접근하게된다. 그리고 DataBase의 정보를 사용자에게 반환한다.

## app 만들기

app을 만들려면 터미널에다 django-admin startapp (앱이름)을 하면된다.


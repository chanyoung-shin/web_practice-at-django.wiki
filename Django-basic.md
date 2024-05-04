# 알림
본 글을 유튜브 생활코딩님의 웹프레임워크 강의를 참고하여 제작되었음을 알립니다. 또한 개인 공부용으로 만들어졌기 때문에 설명이 불친절할 수 있습니다.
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

![image](https://github.com/chanyoung-shin/web_practice-at-django/assets/165111440/c31c4a4a-143c-49aa-9654-93e164e0a68d)

이제  맨 위에서 두 번쨰 사진대로 project의 urls에서 app의 urls로 보내줘야한다. 이것을 할라면 django의 include를 사용해서 위사진처럼 urlpatterns에 지정해주면된다. 이후 app에서도 똑같이 urls.py를 만들어야한다.

코드를 더 자세히 설명하자면 사용자가 admin이 아닌 다른 주소로 접속을 하면 myapp의 url로 위임하는 것이다.

![image](https://github.com/chanyoung-shin/web_practice-at-django/assets/165111440/65506e51-209f-4740-b02b-968d00dd870b)

app의 url부분이다. 만약 사용자가 저런 url에 접근한다면 view의 index함수의 반환값을 사용자에게 보낸다는 의미이다. 참고로 <>는 저기에 어떤것이 와도 그대로 받겠다는 의미이다.

![image](https://github.com/chanyoung-shin/web_practice-at-django/assets/165111440/af91cf5e-b768-4e43-a4d3-b8c15e83686d)

view의 코드이다 함수가 실행되면 저 단어들을 반환한다. reda를 보면 id가 있는데 이 id는 urls에서 <>로 받은 id를 의미한다.

## web server
 웹에서 사용하는 서버 방식은 크게 두 가지가 있는데 하나는 Web Server와 다른하나는 Wep Aplication Server가 있다. Django는 Wep Aplication Server이다. 이 서버의 장점은 Web Server와 다르게 <id>같은 변할 수 있는 url을 입력받아 그에 맞게 변형해주어서 따로 따로 html을 만들 필요가 없다는 것이다. 이것을 이용하여 랜덤한 숫자를 출력해주는 사이트를 만들어 보자

![image](https://github.com/chanyoung-shin/web_practice-at-django/assets/165111440/f9805765-bf8d-4bef-abef-59d36d28cb81)

이렇게 random 모듈을 이용하여 간단히 만들 수 있다.

### 응용
![image](https://github.com/chanyoung-shin/web_practice-at-django/assets/165111440/78edacd1-e8c2-4ae1-9e89-3b63f5299677)

위의 코드는 장고를 이용해 웹페이지를 자동화한 코드이다. return하는 html을 따로 작성하지 않고 장고를 이용하여 자동화 시켰다.

![image](https://github.com/chanyoung-shin/web_practice-at-django/assets/165111440/2d3c7198-0d67-474a-86ba-509a55b4bc4d)

따로 html함수를 만들어 활용하는 것도 가능하다.

![image](https://github.com/chanyoung-shin/web_practice-at-django/assets/165111440/248d92e9-5cc3-49d7-af22-816bad008d12)

hellow ,welcome

이 부분을 index함수에서 만든 후 html 함수로 전달하였다. 최종적으로 이런 화면이 나타난다.

![image](https://github.com/chanyoung-shin/web_practice-at-django/assets/165111440/515e8e69-4e4f-48c7-af30-e7ba593ec37f)

![image](https://github.com/chanyoung-shin/web_practice-at-django/assets/165111440/7a2424c4-bef1-40ba-aa88-6035f07ca47b)

htmlTemplate함수의 코드는 이전 사진과 동일하다. 

이 코드에 대해 설명을 하자면 기본 페이지 에 나타난 두 링크 중 하나를 누르면 id에 맞게 html이 변하는 코드이다. 이러한 과정으로 통해 html 하나를 가지고 html이 여러개 있는 효과를 누릴 수 있다.

## django에서 데이터 입력 받기

![image](https://github.com/chanyoung-shin/web_practice-at-django/assets/165111440/81eecf7e-b56f-477e-af56-b796c45d61aa)

 사용자가 작성한 글을 입력 받으려면 form 태그를 이용해 위 사진 처럼 작성해야한다. 또한 GET 방식으로 받을지 POST방식으로 받을 지 결정해줘야한다. GET의 경우 사용자가 입력한 정보가 url에 표시되기에 사용잟부터 무언가를 입력받을 때는 POST방식을 많이 쓰는 편이다. 그냥 POST방식으로 받으면 사용자가 입력할 때 장고의 보안 시스템이 오류를 일으킨다 따라서 폼을 입력하는 함수 위에다가 @csrf_exempt를 작성해 주어야한다.(from django.views.decorators.csrf import csrf_exempt을 통해 불러올 수 있다.)

![image](https://github.com/chanyoung-shin/web_practice-at-django/assets/165111440/44d80a4d-ad25-4bab-a41e-3b6d8fdb3997)

 이 코드는 사용자로부터 받은 값을 활용한 것이다. form으로 받은 데이터들은 다 request에 있다. form은 POST방식으로 받았으니 request.POST로 받은 값에 접근할 수 있다. 위의 코드를 요약하자면 사용자로부터 title과 body에 대한 정보를 받고 기존 topics에 추가한 것이다.

![image](https://github.com/chanyoung-shin/web_practice-at-django/assets/165111440/ce3f2d7e-21bb-401a-8da1-ec17823f6c54)

위의 코드는 redirct을 이용해 사용자로부터 입력받은 정보가 있는 페이지로 이동하는 코드이다.

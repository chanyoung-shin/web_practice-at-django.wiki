

HTML 텍스트 편집기에 아무 텍스트를 적으면 웹에 그대로 적힌다.

** 강조 태그 **

강조할때는 

```html
<strong>text</strong>
```

밑줄을 쳐서 강조를 하고 싶다면


```html
<u>text</u>
```

** h 태그 **

h테그는 제목 테그이다. h1부터 h6까지 있으며 뒤에 있는 숫자가 커질수록 글자의 크기가 작아진다.
또한 별도의 줄바꿈 없이 줄이 바뀐다.

```html
<h1>text</h1>
```

** br 태그 **

br태그는 줄바꿈 태그이다 다음과 같이 작성하면 줄바꿈이 일어난다.

```html
text<br/>
```

** p 태그 **

p태그는 문단을 나누는 태그이다. 줄바꿈이 2번 일어난다.

```html
<p>text</p>
```

** div 태그 **

영역을 나누는 태그이다. 태그에 하나씩 줄바꿈이 1번 일어난다.

```html
text<div>text</div>text
```

** span 태그 **

span 태그는 줄바꿈을 하지 않은채 영역을 나누는 태그이다.

```html
text<span>text</span>text
```

** link 태그 **

link tag는 현재 파일이 다른 파일과 연결되어 있는 관계 정보를 표현할 떄 사용한다. 보통 이미지 파일이나 CSS와 함께 사용한다.

```html
<link rel="relation" href= "file path">

<link rel="stylesheet" href= "style.css">
```

** a 태그 **

a태그는 link 태그와 비슷한 태그로 다른 웹사이트로 이동하기 위해 많이 사용된다.

```html
<a href="internet link">visit website</a>

```

img는 HTML 문서에 이미지를 삽입하는 태그이다.

```html
<img src="path" alt="explanation" width="폭" height="높이">
```

** form 태그 **

form 태그는 사용자의 입력 양식을 만들때 사용된다.

```html
<form action="form.html">
  <label for="name">your ID</label>
  <input type="text" id="fname">
  <label for="pwd">Password</label>
  <input type="password" id="pwd name="pwd>
  <input type="submit">
</form>
```

** button 태그 **

클릭할 버튼을 만드는 태그이다 속성으로는 button, submit, reset이 있다.
```html
<button type="속성">explanation</button>
```

** 리스트 태그 **

리스트 처럼 나열해주는 태그이다.

```html
<ol>
  <li>text1</li>
.
.
.
.
  <li>text n</li>
</ol>
```

```html
<ul>
  <li>text1</li>
.
.
.
.
  <li>text n</li>
</ul>
```

ol은 리스트 앞에 1,2,3,4등 숫자가 붙고 ul은 .같은 점이 붙는다.
✓ 배운 내용
-------------------
### 01. HTML 기본 태그

<br>

#### \<!DOCTYPE html\>
* 웹브라우저에게 HTML 버전을 알려주는 역할 (자동으로 html5버전 사용)
* HTML 파일 쓸 때 가장 먼저 선언 해야 함
* 다른 버전 사용 시 \<!DOCTYPE\>을 복잡하게 써야 함 

<br>

#### \<title\>
* 페이지 제목을 정할 때 쓰는 태그
* 브라우저의 탭이나 방문 기록에 나와 있는 바로 그 제목
* 닫는 태그 필수
* \<title\>페이지 제목\</title\>

<br>

#### \<h1\> ~ \<h6\>
* 머리말(heading)을 정의하는 데 사용
* 숫자가 작을 수록 더 중요한 제목을 규정함
* 닫는 태그 필수
* \<h1\>머리말\</h1\>

<br>

#### \<p\>
* 문단을(paragraph)을 정의할 때 사용
* \<p\> 태그 위,아래에 기본적으로 여백이 있음
* 여백은 CSS margin 속성으로 조정 가능
* 닫는 태그 필수
* \<p\>문단\</p\>

<br>

#### \<b\>
* 'bold'의 약자로, 텍스트를 굵게 쓰고 싶을 때 사용
* CSS의 font-weight 속성을 사용해도 같은 결과를 얻을 수 있음
* \<b\>는 텍스트 자체에 주의를 끌기 위해 사용되지만, \<strong\>은 콘텐츠 자체의 중요성을 강조할 때 사용
* 닫는 태그 필수
* \<b\>텍스트\</b\>

<br>

#### \<i\>
* 'italics'의 약자로, 텍스트를 날려 쓰고 싶을 때 사용
* 닫는 태그 필수
* \<i\>텍스트\</i\>

<br>

#### \<strong\>
* Phrase Tag(시각적인 특징뿐만 아니라 의미도 담고 있는 태그)
* 스크린리더(컴퓨터의 화면 낭독 sw : 시각 장애인, 학습/인지 장애인, 노인, 다문화 가정의 웹 접근성을 지원해주는 목적)가 글을 읽을 때 강조해서 읽어줌
* 닫는 태그 필수
* \<strong\>텍스트\</strong\>

<br>

#### \<em\>
* Phrase Tag(시각적인 특징뿐만 아니라 의미도 담고 있는 태그)
* 'emphasized'의 약자로 강조하는 것이 목적
* 닫는 태그 필수
* \<em\>텍스트\</em\>

<br>

#### \<meta\>
* 메타데이터<metadata)를 정의할 때 사용
* \<base\>, \<link\>, \<script\>, \<style\>, \<title\> 요소와 같은 다른 메타데이터 관련 요소들이 나타낼 수 없는 다양한 종류의 메타데이터를 제공할 때 사용
* \<meta charset="utf-8"\> : 한글 깨지지 않게 해줌
* 닫는 태그 없음

<br>

#### 옵셔널 태그
* \<html\>, \<head\>, \<body\>가 이에 해당
* 필수는 아닌 태그
* [구글 HTML/CSS 스타일 가이드](https://google.github.io/styleguide/htmlcssguide.html#Optional_Tags)에서는 옵셔널 태그 생략하라고 함

<br>

#### \<a\>
* 'Anchor'의 약자로, 다른 페이지를 연결할 때 사용하는 하이퍼링크를 정의할 때 사용
* \<a href="가고 싶은 주소" target="_blank">내용\</a\> : 가고싶은 주소로 이동할 때, 새 탭으로 여는 코드
* 사이트 내부에서 이동 시 "가고 싶은 주소" 대신 경로를 적어주면 됨
* 닫는 태그 필수

<br>

#### \<img\>
* 이미지를 넣을 때 사용하는 태그
* \<img src="이미지 주소" width="가로길이" height="세로길이"\>
* 닫는 태그 없음
-------------------
### 02. 기본 CSS 속성 

<br>

#### 스타일 적용  
* 사이트에 CSS 스타일을 입혀주기 위해서 <style> 태그를 사용할 수 있음

```
<style>
/* 여기에 CSS 코드 작성 */
</style>
```

<br>

#### 폰트 크기  
* CSS에서 폰트 크기를 표현할 수 있는 단위 중 픽셀(px)을 가장 많이 사용 

```
<!--스타일 적용으로 h1보다 h2가 더 커짐-->
<h1> heading 1 </h1>
<h2> heading 2 </h2>

<style>
h2 {
  font-size : 72px;
}
</style>
```

<br>

#### 텍스트 정렬  
* 왼쪽, 가운데, 오른쪽으로 정렬 가능

```
<h1> heading 1 </h1>
<h2> heading 2 </h2>
<h3> heading 3 </h3>

<style>
h1 {
  text-align : left;
}
h2 {
  text-align : right;
}
h2 {
  text-align : center;
}
</style>
```

<br>

#### 텍스트 색  
* 글에 색을 표현하는 방법은 여러가지 (지금은 color 속성 사용)

```
<h1> heading 1 </h1>
<h2> heading 2 </h2>
<h3> heading 3 </h3>

<style>
h1 {
  color : lime;
}
h2 {
  color : hot-ink;
}
h2 {
  color : blue;
}
</style>
```

<br>

#### 여백  
* margin 속성을 사용하면 여백 설정 가능

```
<h1> heading 1 </h1>
<h2> heading 2 </h2>
<h3> heading 3 </h3>

<style>
h1 {
  margin-bottom : 80px;
}

h2 {
  margin-left : 50px;
}

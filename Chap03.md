✓ 배운 내용
-------------------
### 01. 텍스트 색 정리

<br>

#### color 속성 사용
* [CSS에서 정해준 색 이름](https://www.w3schools.com/cssref/css_colors.asp) 중 하나를 쓰면 됨
```
<style>
h1 {
  color: blue;
}
</style>

<h1>Hello World!</h1>
```

<br>

#### RGB 값 사용
* RGB(빨강,초록,파랑의 조합으로 색 표현)형식으로 표현 가능
* [참고사이트](https://htmlcolorcodes.com/color-picker/)
```
<style>
h1 {
  color: rgb(83, 237, 65);
}
</style>

<h1>Hello World!</h1>
```

<br>

#### HEX 값 사용
* RGB 값을 16진법으로 표현한 방식
```
<style>
h1 {
  color: #53ED41;
}
</style>

<h1>Hello World!</h1>
```
-------------------
### 02. 몇가지 텍스트 스타일링

<br>

#### fint-weight  
* 폰트 굵기 설정을 위해 사용
* 100~900까지 100씩 커짐(110은 없음), 100이 가장 얇고 900이 가장 굶음
* 폰트나 브라우저에 따라 지원하는 폰트 굵기 값이 다름(어떤 폰트는 100,400,700만 지원 가능 될 수도 있음)
* 'font-weight: normal;'은 'font-weight: 400;'과 같고, 'font-weight: bold;'은 'font-weight: 700;'과 같음 

```
<style>
#p1 {
  font-weight: 400;
}

#p2 {
  font-weight: 700;
}

#p3 {
  font-weight: normal;
}

#p4 {
  font-weight: bold;
}
</style>

<p id="p1">Hello World!</p>
<p id="p2">Hello World!</p>
<p id="p3">Hello World!</p>
<p id="p4">Hello World!</p>
```

<br>

#### text-decoration
* 선으로 텍스트를 꾸밀 수 있게 해주는 속성
* 속성 값을 여러개 사영하여 여러 선을 만들 수 있음
* none : 선을 만들지 않음 (기본값)
* line-through : 글자 중간에 선을 만듬
* overline : 글자 위에 선을 만듬
* underline : 글자 아래에 선을 만듬
* initial : 기본값으로 설정
* inherit : 부모 요소의 속성값을 상속받음.

```
<style>
#p1 {
 text-decoration: underline; 
}

#p2 {
 text-decoration: overline; 
}

#p3 {
 text-decoration: overline underline; 
}

a {
 text-decoration: none; 
}
</style>

<p id="p1">Hello World!</p>
<p id="p2">Hello World!</p>
<p id="p3">Hello World!</p>
<a href="http://google.com">구글로 가는 링크</a>
```

<br>

#### text-align 
* 텍스트 정렬할 때 사용
* left : 왼쪽 정렬
* right : 오른쪽 정렬
* center : 가운데 정렬
* \<a\>같이 text가 아닌 것은 \<div\> 태그로 정렬 가능

```
<style>
#p1 {
  color: red;
  text-align: left;
}

#p2 {
  color: green;
  text-align: right;
}

#p3 {
  color: blue;
  text-align: center;
}

.navigation {
  text-align: center;
}
</style>

<p id="p1">Hello World!</p>
<p id="p2">Hello World!</p>
<p id="p3">Hello World!</p>
<div class="navigation">
  <a href="#">Menu 1</a>
</div>
```

<br>

#### font-size 
* 텍스트의 크기를 지정해줄 때 사용
* 절대적인 방법 : px, pt
* 상대적인 방법 : em, %

```
<style>
body {
  font-size: 16px;
}
.Rdiv1{
  font-size: 100%;
}

.Rdiv2{
  font-size: 200%
}

.Rdiv3{
  font-size: 300%
}
</style>

<body>
 <div class="div1">
   div1
   <div class="div2">
     div2
     <div class="div3">
       div3
     </div>
   </div>
 </div>
</body>
```

<br>

#### line-height 
* 줄간격을 조절할 때 사용
* 실제 내용이 들어가 있는 'content area'(콘텐츠 영역)에 영향을 주지 않음

```
<style>
p {
  font-size: 40px;
  color: white;
}

.p1 {
  background-color: red;
  line-height: normal;
}

.p2 {
  background-color: green;
  line-height: 80px;
}

.p3 {
  background-color: blue;
  line-height: 30px;
}
</style>

<p class="p1">gallantly</p>
<p class="p2">gallantly</p>
<p class="p3">gallantly</p>
<p class="p1">gallantly gallantly gallantly gallantly gallantly gallantly gallantly gallantly gallantly gallantly gallantly gallantly</p>
<p class="p2">gallantly gallantly gallantly gallantly gallantly gallantly gallantly gallantly gallantly gallantly gallantly gallantly</p>
<p class="p3">gallantly gallantly gallantly gallantly gallantly gallantly gallantly gallantly gallantly gallantly gallantly gallantly</p>
```

<br>

#### font-family 
* 폰트를 설정할 때 사용
* 종류 : Serif, Sans-Serif, Monospace, Cursive, Fantasy 
* 참고할만한 폰트 사이트 : [구글폰트 사이트](https://fonts.google.com)

```
<style>
p {
  font-family: "Times New Roman", Times, Serif;
}
</style>

<p class="p1">폰트 설정</p>
```

<br>

#### \<span\>
* 인라인 요소(inline-element)들을 하나로 묶을 때 사용
* 종류 : Serif, Sans-Serif, Monospace, Cursive, Fantasy 
* 참고할만한 폰트 사이트 : [구글폰트 사이트](https://fonts.google.com)

```
<style>
.red {
  color: red;
}
</style>

<p>부분적으로 <span class="red">빨간색</span>으로 바꾸어줌</p>
```
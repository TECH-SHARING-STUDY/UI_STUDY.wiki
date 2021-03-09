# Accessibility
## 접근성이란?
- 웹 사이트의 접근성이 고려한다는 것은 장애가 있는 사용자들도 장애가 없는 사용자들처럼 컨텐츠를 사용할 수 있게 생각하는 것이다.
- 장애란 영구적인 것뿐만 아니라 **일시적**인 불편함도 포함한다.

### 고려해야할 장애
1. 시각
    - 저시력과 시각 장애를 고려한다.
    - 저시력 사용자들에겐 확대와 고대비 테마, 텍스트 음성 변환 기능을 제공
    - 스크린 리더기와 점자 화면을 사용하는 환경에서도 고려해야 한다.

2. 운동 장애
    - 마우스, 터치나 기기의 어느 요소를 사용하는데 불편함을 가진 사용자를 고려한다.
    - 키보드나 헤드 드래킹, 아이 트래킹 소프트웨어 사용, 음성 제어를 사용한다.

3. 청각 장애
    - 자막, 대체 스크립트 제공

4. 인지 장애
    - ADHD, 난독증, 자폐증이 이에 해당된다.
    - 확대/축소 기능을 사용해 글을 읽어 집중력을 강화시킨다.
    - 산만한 요소와 인지 부하를 최소화하기 위해 최소한의 디자인이 가장 좋다.

### POUR의 법칙
WCAG(웹 콘텐츠 접근성 가이드라인)의 네가지 원칙 POUR
1. Perceivable(인지 가능)
    - 사용자가 인지할 수 있는 수단을 여러가지를 준비하라
    - 한가지의 수단으로 인지된다고 모든 사용자가 인지할 수 있는 것이 아니다.
    - 시각으로 인지 가능한 컨텐츠라도 청각이나 다른 수단으로 이해할 수 있는 웹을 만들어야 한다.
2. Operable(작동 가능)
    - 모든 사용자가 UI 구성 요소를 사용해서 서비스를 원활히 작동시킬 수 있는가?
    - 마우스 오버 기능은 키보드 사용자가 사용할 수 없다.
3. Understandable(이해 가능)
    - 모든 사용자가 컨텐츠를 이해할 수 있을 만큼 일관적인가?
    - UX의 문제일 수도 있지만 Tab Order 같은 문제가 될 수 있다.
4. Robust(안정적)
    - 다양한 브라우저로 컨텐츠를 사용할 수 있는가?

![](https://i.imgur.com/FUPdcZM.png)
![](https://i.imgur.com/P78cL87.png)

## 키보드 접근성
- 시각 장애인보다는 운동 장애인을 위해 키보드로 인터렉션하기 위해 고려된다.
- tab은 다음 초점으로 이동, shift + tab은 이전 초점으로 이동
- input, button, select 들은 암묵적으로 포커스가 가능한 요소이다.
- p, div 요소 등은 사용자와 인터렉션할 필요가 대체로 없기 때문에 암묵적으로 포커싱되지 않는다.

### Tab Order를 논리적으로 만들기 위한 조건
1. 돔 요소의 순서를 논리적인 순서로 배치한다.
    - 페이지에 tabbing 을 해보면서 순서가 이상해보이는 것들의 요소 순서를 재정리해야 한다.
2. 포커스될 요소들을 올바르게 설정한다

반응형 웹에서 모바일일 때 햄버거 버튼 눌러야 뜨는 네비게이션의 경우 햄버거 버튼을 누르지 않는 이상 초점이 잡히지 않는다.

현재 페이지에서 초점이 잡히는 곳을 모르겠는 경우 `document.activeElement` 로 초점 잡힌 요소를 찾을 수 있다.

```html
<button style="float:right">3번</button>
<button>1번</button>
<button>2번</button>
<!-- 보이는 순서 1 2 3 -->
<!-- Tab Order 3 1 2 -->
```
접근성을 고려하면 마크업이 달라진다.

<img src="https://i.imgur.com/vzgt0CC.png" width="40%">
<img src="https://i.imgur.com/3u4GVOK.png" width="40%">

### tabindex로 초점 제어하기
- 속성 용도: 초점 컨트롤
    - `tabindex = -1`: button 처럼 기본적으로 초점이 잡히는 요소에 초점을 없애는 속성
    - `tabindex = 0`: div 처럼 기본적으로 초점이 잡히지 않는 요소에 초점잡히는게 만드는 속성
    - `tabindex > 0`: 페이지를 전체적으로 따졌을 때 우선 순위가 높은 것들을 우선으로 초점이 잡힌다.
        - 값이 낮을 수록 우선 순위가 크다.
        - 하지만 이것은 안티패턴이므로 되도록 사용를 삼가한다. DOM 요소의 순서로 조정하는 것이 좋다.
- Roving tabindex
    - select 처럼 여러 요소 중 선택된 것만을 가리키는 기법
    - 또한 Radio 처럼 화살표로 초점을 이동시키는 기법
    - 리스트의 요소들이 형제 관계로 있는데, 모두 tabindex=-1 로 설정을 하고 active된 것에 `tabindex=0` 을 설정
    - 예제) https://codesandbox.io/s/roving-tabindex-xh8xp
- KeyBoard Trap
    - 초점을 고립시켜 반복 순환시키는 기법
    - 예제) https://codesandbox.io/s/modal-keyboard-trap-yzdbz?file=/main.js

### 쉬운 키보드 사용을 위한 시멘틱 HTML
- 올바르게 시멘틱 HTML 요소를 사용하면 tabindex를 사용할 필요가 줄어든다.
- input, textarea같은 요소가 아니여도 contenteditable 속성을 사용하면 텍스트 입력이 가능하게 되고 초점에 잡힌다.

#### div 가 없는 button 기능
1. 키보드로 포커스가 가능하다.
    - div 는 tabindex 속성을 넣어야 한다.
        - tabindex=0 은 초점을 잡게 만들어 준다.
        - tabindex=(양수) 는 초점을 잡게 만들어 주며 인접한 것들에 대해 우선 순위 높은 것 먼저 초점이 잡히게 한다.(값이 낮을 수록 우선 순위가 크다)
            
        - tabindex=-1 은 기본적으로 초점이 잡히는 요소의 초점을 없앤다.
2. diabled 설정을 할 수 있다.
3. Enter와 Space 로 액션을 취할 수 있다.
    - div로 작성한 요소는 따로 keydown 이벤트로 액션을 설정해야 한다.
    - button은 자동으로 onClick 이벤트를 실행한다.
        - div는 onClick말고도 onKeyDown 으로 Enter와 Space keycode 조건을 걸어 핸들러를 실행하는 로직이 필요하다.
    
4. 스크린 리더가 어떤 역할을 하는지 알려줄 수 있다.

### Focus Ring Styling
- Focus Ring 이란 초점 잡힌 요소를 indicator로 나타낸 모양이다.
- 현재 선택된 초점을 볼 수 있다. 하지만 웹 페이지의 스타일과 브라우저의 indicator 스타일이 비슷하면 초점을 찾기 힘들어 재조정해줘야 한다.
- tabindex를 설정한 div 같은 요소에도 적용이 된다.
- 하지만 브라우저와 기기의 OS 에 따라 커스텀 focus 스타일 적용 유무가 달라진다.
    - ex) MacOS의 크롬에선 커스텀 초점 스타일이 적용되지만 MacOS의 사파리와 파이어폭스에선 커스텀 초점 스타일이 동작하지 않는다.
- 스타일을 주기 위한 수도 클래스
    1. `:focus`
        - 마우스의 초점과 키보드의 초점 모두 동작한다.
        - a 태그 처럼 초점 스타일은 적용하고 싶지만 클릭과 터치시 스타일이 변경되는 것이 싫을 수 있다.
        -> `outline: none` 의 실수를 범할 수 있다.
    2. `:focus-visible`
        - 키보드 초점에만 스타일이 변경되게 한다.
        - 하지만 이 수도 클래스를 지원하는 브라우저가 많이 없다.
        <img src="https://i.imgur.com/xRcZZHc.png" width="70%">
    3. `:focus-within`
        - 선택자의 자식 요소에 초점이 잡힐 때도 동작하는 수도 클래스이다.
        - IE를 제외하면 사용하기 좋다.
        - ex) https://glitch.com/~focus-within-style

### 키보드 접근성 정리
1. `outline: none` 을 주는 것은 되도록 삼가자
-> 클릭 시의 초점 스타일을 제거하고 싶으면 .focus-visible 이나 그 polyfill 을 사용하자
2. 정보 전달의 순서와 DOM 순서와 일치 시키자.
-> 키보드 사용자들을 위해 flex와 grid의 order 속성이나 float 같이 마크업과 시각적인 순서가 달라지는 것은 조심히 사용하자.
-> 모바일 퍼스트 웹의 구조를 만들면 요소의 정렬 순서를 명확히 하는데 도움이 된다.
3. tabindex를 적절하게 사용하자.
-> 일반적으로 tabindex를 양수로 사용하는 것은 안티 패턴이지만, roving tabindex, keyboard trap 등 접근성을 높일 것이라 판단될 때 사용하면 좋다.


## 시멘틱과 스크린 리더
### 시멘틱 UI
- 시멘틱 UI는 스타일적인 요소 없이 구조만 봐도 사용자의 action 을 유도할 수 있는 구조로 이루어진 UI 이다.
- 가장 쉽게 시멘틱을 제공하는 방법은 HTML 태그를 잘 사용하는 것이다.
    - p vs strong
    - strong vs em
    - a, button vs div, span

### 시멘틱 속성
모든 HTML 요소들은 다음과 같은 시멘틱 속성들이 있다.
1. role(type)
    - div나 span 같이 의미없는 것에 역할을 지정
    - anchor의 role을 button 으로 만드는 등 의미있는 태그의 role 도 바꿀 수 있지만 시멘틱 마크업에 위반되기 때문에 지양한다.
    - ex) button, input, group
2. name
    - role 에 해당하는 이 요소가 무엇을 하는지 혹은 나타내는지 명시한다.
    - 스크린 리더는 보통 요소의 role 을 기반으로 알려주는데, 그 알고리즘은 요소 내부의 텍스트 컨텐츠 혹은 title, placeholder 혹은 실제로 `<label>` 와 연결된 경우 연결된 label 태그 정보를 혹은 aria 속성(aria-label, aria-labelledby)를 기반으로 한다.
    - title, placeholder, `<label>`, arial-label, aria-labelledby
    - 지정된 role 이 어떤 것에 대한 role 인지 알려준다.
3. value(optional)
    - 타이핑할 때마다 값을 저장하는 `<input type="text">` 같은 태그에 해당됨
4. state(optional)
    - select 태그에서 펼쳐졌는지에 대한 expanded 가 혹은 모바일 햄버거 네비게이션에서 opened 혹은 closed 인지에 대해 해당

#### Name을 주는 방법
1. 문서와 frame
    - HTML 문서 내의 title 태그로 명시한다.
    - iframe는 태그 내에 title 속성을 줄 수 있다.
2. image
    - alt 속성 사용
    - 배경화면 등 내용 없이 장식용으로 사용되면 `alt=""` 로 name을 제공하지 않는다.
    - a 태그 내부에 있는 이미지의 경우 이동될 페이지의 정보를 입력한다.
3. object
    - 태그 안에 텍스트로 입력한다.
    ```html
    <object>동영상</object>
    ```
4. button
    - 요소 내부의 텍스트 컨텐츠를 사용한다.
    - form 의 요소가 아닌 버튼은 클릭 시의 액션에 대한 명쾌한 설명으로 입력한다.
    - 아이콘 버튼의 경우 aria-label을 사용해 액션을 명시할 수 있지만 .blind 가 크로스 브라우징이나 지양해야하는 aria의 비사용면에서 효과적이다.
5. link
    - a 태그도 button 처럼 내부의 텍스트 컨텐츠를 사용한다.
6. form element
    - label과 연결된다.
    ```html
    <label>
      <input type="checkbox" value="subscribe"></input>
      Subscribe to the newsletter?
    </label>
    ```
    ```html
    <input id="promo" type="checkbox"></input>
    <label for="promo">Receive promotional offers?</label>
    ```
    <img src="https://i.imgur.com/GyjmnqC.png" width="50%">

#### 접근성 트리란?
- DOM에 기반하여 스크린 리더기 같은 보조 기술에 제공하기 위한 자료 구조
- 접근성에 필요 없는 것들은 다 쳐내고 파싱해 사용한다.
    - div, span 같이 필요없는 태그는 다 쳐낸다.
    - button 내부에 div가 5번 중첩이 되어있으면 중첩된 div 들을 다 없앤다.
- 구글 개발자 도구 Element 탭에서 검사할 요소를 클릭한 뒤 Accessibility 보조탭을 보면 된다.


### Headings and landmarks
- 스크린 리더 사용자들은 heading 을 기반으로 컨텐츠를 뛰어넘을 수 있다.
    - Heading 구조를 잘 짜는 것이 스크린 리더 사용자들의 사용성을 높인다.
- heading level은 꼭 순서대로 사용해야한다.(브라우저 폰트 스타일에 의존하지말고 폰트 사이즈는 css를 사용해서 조정한다.)
    - h1은 서비스를 대표하는 영역이나 로고로 정한다.
    - h2는 현재 접하고 있는 메인 영역(ex. 페이지)으로 정한다.
    - h3은 페이지 내부에 소 컨텐츠들의 제목으로 정한다.
- HTML5의 main, nav, aside 같은 요소들은 landmarks 로써 스크린 리더기로 영역별로 초점을 넘길 수 있게 사용된다.
    - div 대신 영역을 구분하는 시멘틱 태그로써 사용하면 좋은 이유다.
- skip 네비게이션을 사용하자
    - skip 네비게이션은 DOM의 요소에 나타내며 페이지 밖에 위치하고 focus 될 때 볼 수 있게 설정한다.
    - 보통 tabindex가 양수인 요소들 다음으로 초점이 잡히게 가장 DOM 구조의 바로 윗 부분에 배치한다.

### 대체 텍스트 제공
- 의미 있는 요소들엔 적절한 라벨과 대체 텍스트를 제공해줘야한다.
- 이 라벨과 대체 텍스트는 보통 시멘티 요소 중 name에 해당하며 role과 어울려 요소가 무엇을 나타내는지 설명해준다.
- 예를 들어 button, checkbox, image 란 설명(role)이 있어도 이게 어떤 버튼, 체크 박스인지 설명이 없으면 문맥을 파악하기 어렵다.
- 요소의 name은 개발자 도구의 Element > Accessibility 에서 확인할 수 있다.
    <img src="https://i.imgur.com/Jn2iNMM.png" width="60%">
    - (role: button, name: Sign UP) 등의 표현으로 로그인 버튼임을 명시하는 것이 좋다.
- `.blind` 대체 텍스트 제공

## ETC
### 버튼의 크기를 고려하자.
- 버튼이나 링크같이 인터렉션이 있는 요소는 한 손가락으로 클릭할 수 있는 크기로 제작한다.(특히 모바일 터치시 고려)
- 신체 장애인 뿐만 아니라 일반 사용자들도 오클릭을 유발되지 않게 클릭 대상의 크기를 적당히 크게 만들 뿐더러 버튼 간의 여백도 고려하자.
- media query로 클릭하는 수단을 분기해 css를 작성할 수 있다.
`media (pointer: coarse)`: 터치스크린
`media (pointer: fine)`: 마우스나 트랙패드, 핸드폰을 사용하더라도 블루투스 마우스를 사용하면 이 스타일이 적용됨
<img src="https://i.imgur.com/5Rzux60.png" width="60%">

### 색 대비를 고려하자.
- 저시력자와 색맹 고려
- 텍스트의 색 대비 4.5:1(AA) 를 권고한다.
    - 4.5:1 대비는 80세의 평균 시력인 0.5를 가진 사람이 최소의 민감도를 지닌 색 대비이다.
- 기본 텍스트 크기보다 120~150%인 텍스트들은 별개로 3:1 까지 허용한다.
<img src="https://i.imgur.com/ZsLPoXI.png" width="60%">

- Lighthouse(Audit)의 에서 색 대비 진단을 받을 수 있다
- 또한 크롬 도구를 통해 색 대비를 확인할 수 있다.
<img src="https://i.imgur.com/8cTt48j.png" width="60%">

- APCA 색 대비 진단 방법은 AA/AAA 보다 문맥에 더 의존적이다.
    1. font weight, size
    2. text color(글자와 배경색의 차이)
    3. 주위의 색상(anbient light, surrounding, 텍스트의 목적)
- 색맹을 위해 색상 차이 뿐만 아니라 숫자같은 데이터 시각적인 표현이 필요
    - 색상만으로 링크를 구분하는 것은 좋지 않기 때문에 기본 브라우저 스타일로 언더스코어를 주는 것 같다
- 절대적인 것으로 무언가를 가리키지 마라.


### 반응형 디자인을 하라.
1. viewport meta 태그를 사용해라
    ```html
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    ```
    - `width=device-width`: 스크린의 너비를 기기의 독립적인 픽셀로 맞춘다.
    - `initial-scale=1.0`: css 픽셀과 기기의 독립적인 픽셀을 1:1로 매칭한다.
2. 사용자가 줌을 사용하게 하라.
    - `maximum-scale=1`이나 `user-scaleable=no` 은 사용자의 줌 사용을 막는데, 저시력자들을 위해서 막지마라

3. 반응형 레이아웃을 구축해 여백을 줄여라.

4. em, rem을 사용하라

5. flex와 grid를 사용할 때 요소 노출 순서를 바꾸는 것을 신중하게 하라.


# Project view

패턴의 전체적인 모양을 `pattern`, 패턴 요소의 모양을 `shape` 가로 혹은 세로줄의 개수를 `number`로 정의하였습니다.

예)
`pattern: triangle, number: 5, shape:👿`

![변수 정의](https://github.com/bohyeon-n/youngint-lesson/wiki/images/variable.png)

## 프로젝트 구조

![Mainpage/form](https://github.com/bohyeon-n/youngint-lesson/wiki/images/lesson-component.png)
![MainPage/pattern component](https://github.com/bohyeon-n/youngint-lesson/wiki/images/pattern.png)

- MainPage
  - List
  - FormContainer
    - Form
    - Message
  - Pattern

## 컴포넌트 사용법

### List

patternNames라는 배열을 prop으로 받아 패턴 리스트를 렌더합니다.

| Props        |   Type   |
| ------------ | :------: |
| PatternNames | string[] |

### Form

| Props        |   Type   |
| ------------ | :------: |
| onChange     | Function |
| value        |  string  |
| focus        | boolean  |
| labelName    |  string  |
| onSubmit     | Function |
| name[option] |  string  |
| min[option]  |  string  |
| max[option]  |  string  |
| type[option] |  string  |

### Message

| Props   |  Type  |
| ------- | :----: |
| message | string |

### Pattern

| Props            |      Type      |
| ---------------- | :------------: |
| patterns         | PatternModel[] |
| patternDirection |     string     |

Pattern 컴포넌트의 prop인 patterns는 `PatternModel`타입의 요소가 들어있는 배열입니다.

- patterns 예)

  `[PatternModel, PatternModel, PatternModel...]`

`PatternModel`은 pattern 속성을 가지고 있는 인스턴스입니다. (PatternModel 클래스는 /PatternModel/PatternViewModel을 참고해주세요.)

- `PatternModel`예)

  `[PatternModel{pattern:Array(n)},{pattern: Array(n)}]`

pattern은 한 섹션에 들어가는 pattern의 문자열입니다.

- `pattern` 예)

  `["*","**","***"]`

다음 예시는 patterns 값에 따른 출력 결과입니다.

patterns Prop: `[PatternModel{pattern: ["* ", "** ", "***"]}]`

출력 결과:

```
*
**
***
```

patterns Prop: `[PatternModel{pattern:["* "]}, PatternModel{pattern:["* ", "** "]},PatternModel{pattern:["* ", "** ", "***"]}]`

출력 결과:

```
*  *   *
   **  **
       ***
```

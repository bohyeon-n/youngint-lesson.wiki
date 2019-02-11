Welcome to the youngint-lesson wiki!

youngint-lesson은 패턴, 모양 숫자를 입력하여 원하는 패턴을 출력할 수 있는 프로그램입니다.

패턴의 전체적인 모양을 `pattern`, 패턴 요소의 모양을 `shape` 가로 혹은 세로줄의 개수를 `number`로 정의하였습니다.

예)
`pattern: triangle, number: 5, shape:👿`

![변수 정의](https://github.com/bohyeon-n/youngint-lesson/wiki/images/variable.png)

## 프로젝트 View구조

![Mainpage/form](https://github.com/bohyeon-n/youngint-lesson/wiki/images/lesson-component.png)
![MainPage/pattern component](https://github.com/bohyeon-n/youngint-lesson/wiki/images/pattern.png)

- MainPage
  - List
  - FormContainer
    - Form
    - Message
  - Pattern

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

## Pattern Class

패턴은 각각 클래스로 모듈화하였습니다.

### 패턴 클래스 사용하기

- generatePattern 함수 사용하기

`generatePattern`은 `number`, `shape`, `pattern` 인자를 받아 {patterns, patternDirection} 객체를 반환하는 함수입니다.

patternDirection은 PatternModel들의 배치 방향을 설정하는 프로퍼티입니다. 각각의 패턴 클래스에 `horizontal` 혹은 `vertical`로 값이 설정되어 있습니다.

```ts
import { generatePattern } from "/src/utils/generatePattern.ts";
import Patterns from "/src/utils/Patterns.ts";

const { patterns, patternDirection } = generatePattern(
  5,
  "*",
  Patterns.Traingle
);
```

`pattern` 인자는 생성할 패턴명입니다. 모든 패턴명은 `/src/utils/Patterns.ts`에 정의되어 있습니다.

```ts
enum Patterns {
  Triangle = "triangle",
  ReverseTriangle = "reverseTriangle",
  Diamond = "diamond",
  Pattern4 = "pattern4",
  Pattern5 = "pattern5",
  Pattern6 = "pattern6",
  Pattern7 = "pattern7",
  Pattern6Random = "pattern6Random",
  Pattern7Random = "pattern7Random"
}

export default Patterns;
```

- 직접 인스턴스화하기

패턴 인스턴스를 직접 생성할 수도 있습니다.
인스턴스 메서드 `draw()`는 `patternModel`의 집합인 `PatternSetModel`을 반환합니다.

```ts
import { TriangleShapePattern } from "/src/modules/TriangleShapePattern";

const patternObj = new TriangleShapePattern(number, shape);

const patterns = patternObj.draw();
const patternDirection = patternObj.direction;
```

## PatternStore

프로젝트에서 유동적으로 변하는 모든 상태는 [Mobx](https://github.com/mobxjs/mobx) 라이브러리를 사용하여 관리합니다. observable 값이 바뀔 때 마다 forceUpdate를 실행하여 변화가 자동으로 화면에 적용됩니다.

### Mobx 사용하기

간단하게 PatternStore에 정의된 상태를 구독하고 업데이트할 수 있습니다.

예)

```tsx
import { observer, inject } from "mobx-react";

@inject("patternStore")
@observer
class MainPage extends React.Component {
  render() {
    const { patternStore }: any = this.props;
    return (
      <div onClick={e => (patternStore.gameState = "during")}>
        {patternStore.gameState}
      </div>
    );
  }
}
```

setState없이, observable 값에 새로운 값을 대입해주면, 자동으로 변경된 상태를 반영합니다.

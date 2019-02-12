패턴은 각각 클래스로 모듈화하였습니다.

## 패턴 클래스 사용하기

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
인스턴스 메서드 `draw()`는 `patternModel`의 집합인 `PatternSetModel` 인스턴스의 `patterns`속성을 반환합니다.

```ts
import { TriangleShapePattern } from "/src/modules/TriangleShapePattern";

const patternObj = new TriangleShapePattern(number, shape);

const patterns = patternObj.draw();
const patternDirection = patternObj.direction;
```

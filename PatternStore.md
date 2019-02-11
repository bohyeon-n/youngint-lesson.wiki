프로젝트에서 유동적으로 변하는 모든 상태는 [Mobx](https://github.com/mobxjs/mobx) 라이브러리를 사용하여 관리합니다. observable 값이 바뀔 때 마다 forceUpdate를 실행하여 변화가 자동으로 화면에 적용됩니다.

## Store 사용법

간단하게 PatternStore에 정의된 상태를 구독하고 업데이트할 수 있습니다.

예)

```tsx
import { observable } from "mobx";

class PatternStore {
  @observable gameState: string = "before";
}

export default PatternStore;
```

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
`@action`을 사용하여 observable을 변경할 수도 있습니다.

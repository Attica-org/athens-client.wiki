## 🛠️  기본 가이드라인
Airbnb의 <a href="https://airbnb.io/javascript/react/">Javascript style guide</a>를 기반으로 합니다. <br/>

하지만, 다음과 같은 몇 가지 사항들을 수정하여 적용하고 있습니다.

* 수정 사항:
  - no-unused-vars: 사용하지 않는 변수 사용 가능 <br />
    -> 배열로 구문 구조 할당 적용시 반복되는 에러로 인해 수정

<br />

## ⚙️ Formatter & Linter
husky를 사용하여 코딩 컨벤션을 검사하고 커밋 가능시 자동으로 적용되도록 했습니다.
- **Formatter**: `Prettier`
- **Linter**:  `ESLint`
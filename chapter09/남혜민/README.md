# Chapter 09. 행위 디자인 패턴

## 전략 패턴 (Strategy Pattern)

- 개념:
- 목적:
- 특징:
- 구현:
- 사용 사례:

```javascript
class StrategyA {
  execute() {
    console.log("Executing Strategy A");
  }
}

class StrategyB {
  execute() {
    console.log("Executing Strategy B");
  }
}

// 인증 (Passport.js)
class AuthContext {
  constructor(strategy) {
    this.strategy = strategy;
  }
  setStrategy(strategy) {
    this.strategy = strategy;
  }
  authenticate() {
    this.strategy.execute();
  }
}

// 사용 예시
const authContext = new AuthContext(new StrategyA());
authContext.authenticate(); // Executing Strategy A
authContext.setStrategy(new StrategyB());
authContext.authenticate(); // Executing Strategy B
```

---

## 상태 (State)

---

## 템플릿 (Template Method)

---

## 반복자 (Iterator)

---

## 미들웨어 (Middleware)

---

## 명령 (Command)

---

## 고민 거리

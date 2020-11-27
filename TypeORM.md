# TypeORM

TypeORM은 Active Record 패턴과 Data Mapper 패턴 모두 사용 가능하다.

##  Active Record 패턴

이 패턴을 따르는 객체의 인터페이스에는 삽입, 갱신, 삭제와 같은 함수와 테이블의 열에 해당하는 프로퍼티가 있다. 이해하기 어렵다면 아래의 관계를 통해 이해해보자.

- 데이터베이스의 테이블(또는 뷰)가 클래스에 해당한다.
- 테이블의 행은 클래스의 인스턴스에 해당한다.

### 예시 (TypeORM)

```js
// example how to save AR entity
const user = new User();
user.firstName = "Timber";
user.lastName = "Saw";
user.isActive = true;
await user.save();

// example how to remove AR entity
await user.remove();

// example how to load AR entities
const users = await User.find({ skip: 2, take: 5 });
const newUsers = await User.find({ isActive: true });
const timber = await User.findOne({ firstName: "Timber", lastName: "Saw" });
```

(`User` 클래스에 static 메서드를 추가하여 커스텀 find 메서드를 만들 수도 있다.)

## Data Mapper 패턴

이 패턴은 리포지터리라고 불리는 별개의 클래스에 쿼리 메소드를 정의하는 패턴이다. 모델 안에서 데이터베이스에 접근하는 것이 아니라 리포지터리 안에서 접근하는 것이다.

### 예시 (TypeORM)

```js
const userRepository = connection.getRepository(User);

// example how to save DM entity
const user = new User();
user.firstName = "Timber";
user.lastName = "Saw";
user.isActive = true;
await userRepository.save(user);

// example how to remove DM entity
await userRepository.remove(user);

// example how to load DM entities
const users = await userRepository.find({ skip: 2, take: 5 });
const newUsers = await userRepository.find({ isActive: true });
const timber = await userRepository.findOne({ firstName: "Timber", lastName: "Saw" });
```

## AR vs. DM

AR: 간단한 애플리케이션에 적절(간단함)

DM: 엔터프라이즈 급 애플리케이션에 적절(확장성)

## Reference

1. https://typeorm.io/#/active-record-data-mapper
2. https://en.wikipedia.org/wiki/Active_record_pattern
3. https://en.wikipedia.org/wiki/Data_mapper_pattern
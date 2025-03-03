데이터베이스와 상호 작용하는 통합 테스트를 작성할 때, Test fixture 구성 방법은 매번 고민되는 부 <br>
분입니다. 아래와 같이 Car라는 클래스가 있을 때, 크게 두 가지 방법으로 Test fixture를 구성할 수 있 <br>
습니다.

<br>

```java
Car car = new Car(engine, wheel, seat, door, transmission);
```

<br>
<br>

### Test fixture 구성 방법

**1) sql 파일로 등록**

필요한 Test fixture를 sql 파일을 사용해 테스트 실행 시점에 데이터베이스에 등록합니다. 이를 통해 <br>
테스트 코드 작성 시, 매번 Test fixture를 생성하지 않아도 되며, 필요에 따라 Test fixture를 재사용할 <br>
수 있습니다.

<br>

```java
INSERT INTO engine (id, status1, status2, status3) VALUES (1, 'ACTIVE', 'RUNNING', 'READY');
INSERT INTO wheel (id, status1, status2, status3) VALUES (1, 'NEW', 'BALANCED', 'INSTALLED');
INSERT INTO seat (id, status1, status2, status3) VALUES (1, 'CLEAN', 'ADJUSTED', 'INSTALLED');
INSERT INTO door (id, status1, status2, status3) VALUES (1, 'LOCKED', 'SEALED', 'INSTALLED');
INSERT INTO transmission (id, status1, status2, status3) VALUES (1, 'GEARED', 'SMOOTH', 'INSTALLED');
INSERT INTO car (id, engine_id, wheel_id, seat_id, door_id, transmission_id) VALUES (1, 1, 1, 1, 1, 1);
```

<br>

**2) 테스트 내부에서 생성**

필요한 Test fixture를 각각의 테스트 내부에서 직접 생성합니다. 서로 다른 테스트 간의 Test fixture가 <br>
독립적으로 관리되기 때문에 변경 사항이 발생해도 유연하게 대응할 수 있습니다.

<br>

```java
void test() {
    // given
    Engine engine = createEngine();
    Wheel wheel = createWheel();
    Seat seat = createSeat();
    Door door = createDoor();
    Transmission transmission = createTransmission();

    Car car = new Car(engine, wheel, seat, door, transmission);

    // when & then
		...
}
```

<br>

각 테스트의 독립성이 중요하다 생각했기 때문에 다수의 프로젝트에서 이 방법을 사용해서 Test <br>
fixture를 구성해 왔습니다. 하지만 아래와 같은 문제를 마주했습니다.

<br>

### 테스트 내부에서 Test fixture를 직접 생성할 때 문제점

**1) 반복 및 중복되는 코드의 증가**

각각의 테스트 내부에서 Test fixture를 생성해야 하기 때문에 유사하거나 혹은 중복되는 코드가 많이 <br>
발생합니다.

<br>

**2) 테스트 가시성 저하**

Test fixture와 연관되는 객체가 많을수록 실제 테스트를 수행하는 부분보다 Test fixture를 생성하는 <br>
부분이 더 많은 비중을 차지하게 됩니다. 이 때문에 실제 테스트를 진행하는 부분을 한 눈에 파악하기 <br>
어려울 때도 있었습니다.

<br>

```java
Engine engine;
Wheel wheel;
Seat seat;
Door door;
Transmission transmission;

@BeforeEach
void setUp() {
    engine = Engine.builder()
        .status1()
	.status2()
	.status3()
	.build();

    wheel = Wheel.builder()
        .status1()
	.status2()
	.status3()
	.build();
		  
    seat = Seat.builder()
        .status1()
	.status2()
	.status3()
	.build();
		  
    door = Door.builder()
        .status1()
	.status2()
	.status3()
	.build();
		  
    transmission = Transmission.builder()
        .status1()
	.status2()
	.status3()
	.build();
}

void test() {
    Car car = new Car(engine, wheel, seat, door, transmission);

    // 실제 테스트 수행부
    sut.something(car);
    assert(car);
}
```

<br>

**3) 테스트 대상의 독립성 저하**

Test fixture를 등록하려면, 등록 메서드를 호출해야 합니다. 테스트 대상이 아닌 메서드를 호출하는 <br>
것이기 때문에 테스트 대상의 독립성이 저하된다고 생각했습니다.

<br>

```java
// given
Car car = new Car(engine, wheel, seat, door, transmission);
carRepository.save(car); // 테스트 대상이 아닌 메서드

// when
sut.process(); // 테스트 대상 메서드
```

<br>

 이러한 단점이 너무 불편했기 때문에 이번 프로젝트에서는 sql 파일을 사용해서 Test fixture를 구성 <br>
했습니다. 그리고 두 가지 방법 중 더 나은 방법이 무엇인지 고민해 보았습니다.

<br>
<br>

### sql 파일로 Test fixture를 등록

초기에 필요한 데이터를 선정하는 데 약간의 시간이 들었고, 이후 sql 파일로 등록한 Test fixture를 사 <br>
용해서 편리하게 테스트를 작성할 수 있었습니다. 매번 Test fixture를 생성하지 않아도 되어서 테스트 <br>
작성 시간이 줄어들었고, 중복되는 코드가 없어 테스트 코드를 깔끔하게 유지할 수 있었습니다.

<br>

하지만 장점은 잠시뿐이었고, 아래 네 가지 단점이 모여 유지 보수의 난이도를 극대화 시켰습니다.

<br>

**1) Test fixture 구성의 복잡성 증가**

테스트 코드를 작성할수록 Test fixture의 수가 증가했고, 어떤 테스트에서 어떤 Test fixture를 사용하 <br>
는지 파악하기 어려운 구조가 되어버렸습니다.

<br>

**2) 변경에 취약한 테스트 코드**

객체의 필드가 변경될 때마다 SQL 파일을 수정해야 합니다. 게다가 서로 다른 테스트가 Test fixture <br>
를 공유하기 때문에 변경의 영향을 받을 수 있습니다.

<br>

**3) 비효율적인 학습 비용**

새로운 테스트를 작성하거나 기존 테스트를 수정하려면, Test fixture의 구성을 완벽하게 이해하고 있 <br>
어야 합니다. 때문에 변경 사항 발생 시, 모든 팀원이 관련 내용을 학습해야 하는 부담도 생겼습니다.

<br>

**4) 반복적인 Test fixture 복구 작업**

쓰기 작업이 포함된 테스트를 수행하면, 초기 구성과 달라져 다른 테스트에 영향을 미치게 됩니다. 때 <br>
문에 쓰기 작업을 포함하는 테스트는 반드시 복구 작업이 동반되어야 합니다.

<br>
<br>

### 최선의 방법은?

정말 간단한 프로젝트가 아니라면, SQL 파일로 Test fixture를 구성하는 방법은 유지 보수 측면에서 장 <br>
점보다 단점이 더 크게 작용한다는 결론을 내렸습니다. 물론 매번 Test fixture를 생성하는 방법도 불 <br>
편함은 많지만, **단점을 감수하더라도 변경 사항에 유연하게 대응할 수 있다는 장점이 장기적인 관점 <br>
에서 더 큰 가치를 제공**한다고 생각합니다. 이에 따라 SQL 파일을 모두 제거하고, 개별 테스트 내부에 <br>
서 Test fixture를 생성하도록 수정할 계획입니다.
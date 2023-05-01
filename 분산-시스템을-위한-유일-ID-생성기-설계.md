

분산 환경에서는 auto_increment 접근 법은 통하지 않기 때문에 다른 방법을 고려해야 한다.

### 1단계 문제 이해 및 설계 범위 확정

시스템 설계 면접을 푸는 첫 단계는 적절한 질문을 통해 모호함을 없애고 설계 방향을 정하는 것이다.

 - ID는 유일해야 한다.
 - ID는 숫자로만 구성되어야 한다.
 - ID는 64비트로 표현될 수 있는 값이어야 한다.
 - ID는 발급 날짜에 따라 정렬 가능해야 한다.
 - 초당 10,000 개의 ID를 만들 수 있어야 한다.

### 2단계 개략적 설계안 제시 및 동의 구하기

분산 시스템에서 유일성이 보장되는 ID를 만드는 방법은 여러 가지다. 다음과 같은 선택지가 있다.

- 다중 마스터 복제 (multi-master replication)
- UUID(Universally Unique Identifier)
- 티켓 서버(ticket server)
- 트위터 스노플레이크(twitter snowflake) 접근법

각 장단점을 살펴보자


#### 다중 마스터 복제 (multi-master replication)

다중 마스터 복제 방식은 auto_increment 기능을 사용하는데, ID 값을 가져올 때, 1 만큼 증가시키는 게 아니라 서버의 대수만큼 증가시키는 방법이다.
즉 서버가 두 대이면 한 대는 1, 3, 5 ... 씩 번호를 할당받고, 남은 한 대는 2, 4, 6 이렇게 할당받는다.

이 방법은 간단하지만, 다음과 같은 문제가 있다.

- 여러 데이터 센터에 걸쳐 규모를 늘리기 어렵다.
- ID의 유일성은 보장되지만 그 값이 시간 흐름에 맞춰 커지도록 보장할 수 없다.
- 서버를 추가하거나 삭제할 때도 잘 동작하도록 만들기 어렵다.

#### UUID(Universally Unique Identifier)

UUID는 컴퓨터 시스템에 저장되는 정보를 유일하게 식별하기 위한 128 비트짜리 수다. UUID 값은 출돌 가능성이 지극히 낮고 서버 간 조율 없이 독립적으로 생성 가능하다.

UUID를 통한 ID 생성의 장단점은 다음과 같다.

장점
- UUID 만드는 방법이 간단하다.
- 동기화 이슈가 없다.
- 규모 확장이 쉽다.
단점
- ID가 128 비트로 길다. 64 비트인 요구사항과는 적합하지 않다.
- ID를 시간순으로 정렬할 수 없다.
- ID에 숫자(numeric) 아닌 값이 포함될 수 있다.

#### 티켓 서버(ticket server)
티켓 서버 아이디어의 핵심은 auto_increment 기능을 갖춘 데이터베이스 서버, 즉 티켓 서버를 중앙 집중형으로 하나만 사용하는 것이다.

> 플리커(Flicker)는 분산 기본 키(distributed primary key)를 만들기 위해 이 기술을 이용한다.

장점
- 유일성이 보장되는 오직 숫자로만 구성된 ID를 쉽게 만들 수 있다.
- 구현하기 쉽고, 중소 규모 애플리케이션에 적합하다.
단점
- 티켓 서버가 SPOF가 된다.
- SPOF를 방지하기 위해 여러 대를 가용하면 동기화 이슈가 발생한다.

#### 트위터 스노플레이크(twitter snowflake) 접근법

각개 격파 전략(divide and conquer)를 사용해 문제를 해결할 수 있다. 생성해야 하는 ID의 구조를 여러 절(section)으로 분할하는 것이다.

- 사인 비트
	- 1 비트를 할당한다.
	- 특별한 쓰임새는 없다.
	- 음수와 양수를 구별할 수 있다.
- 타임스탬프
	- 41 비트를 할당한다. 기원 시각(epoch) 이후 몇 밀리초가 경과했는지 나타내는 값이다.
- 데이터센터 ID
	- 5 비트를 할당한다.
	- 32 개의 데이터 센터를 지원할 수 있다.
- 서버 ID
	- 5 비트를 할당한다.
	- 데이터 센터당 32 개의 서버를 사용할 수 있다.
- 일련번호
	- 12 비트를 할당한다.
	- 각 서버는 ID를 생성할 때마다 일련 번호를 1 씩 증가시킨다.
	- 이 값을 1 밀리초가 경과할 때마다 0으로 초기화(reset)된다.

### 3단계 상세 설계

다양한 선택지가 있는데, 그 중 분산 환경에서 규모 확장이 가능한 스노플레이크 접근법을 사용할 수 있다.

#### 타임 스탬프

1. 십진수로 변환한다.
2. 트위터 기원 시간(epoch)을 더한다.
3. 결과로 얻어진 밀리초 값을 UTC 시각으로 변환한다.

41 비트로 표현할 수 있는 값은 대략 69년에 해당한다. 이 ID 생성기는 69년 동안만 정상 동작하는데, 기원 시간을 현재에 가깝게 맞춰 오버플로(overflow)가 발생하는 시점을 늦춘 것이다. 

> 69년이 지나면 기원 시각을 바꾸거나 ID 체계를 다른 것으로 이전(migration)해야 한다.

### 일련번호

일련번호는 12비트이므로 대략 4000 개의 값을 가질 수 있다. 어떤 서버가 긑은 밀리초 동안 하나 이상의 ID를 만든 경우에만 0 보다 큰 값을 갖게 된다.

### 4단계 마무리

스노플레이크 방식을 설계하고 시간이 조금 남았다면 면접관과 추가로 논의할 수 있는 것은 다음과 같다.

- 시계 동기화
	- ID 생성 서버들은 전부 같은 시계를 사용한다고 가정하는데, 이게 완벽하게 가능한 건 아니다. NTP(Network Time Protocol)은 이 문제를 해결하는 가장 보편적인 수단이다.
- 각 절의 길이 최적화
	- 동시성이 낮고 수명이 긴 애플리케이션이라면 일련번호 길이를 줄이고 타임스탬프 길이를 늘리는 것이 효과적일 수 있다.
- 고가용성
	- ID 생성기는 필수 불가결(mission critical) 컴포넌트이므로 아주 높은 가용성을 제공해야 한다.

> **NTP** ( Network **Time Protocol** )는 패킷 전환 , 가변 대기 시간 데이터 네트워크를 통해 컴퓨터 시스템 간의 시간 동기화를 위한 네트워킹 프로토콜이다. 가변 [네트워크 대기 시간](https://en.wikipedia.org/wiki/Network_latency "네트워크 대기 시간") 의 영향을 완화하도록 설계되었다.  구현은 `포트 번호 123`에서 사용자 데이터그램 프로토콜 (UDP) 을 사용하여 타임스탬프를 송수신한다.
> <img width="1406" alt="스크린샷 2023-05-01 오후 8 56 55" src="https://user-images.githubusercontent.com/92219795/235448558-5fa00f45-cafb-41fe-8733-d0ed96934041.png">


### 참고자료

- [Universally unique identifier](https://en.wikipedia.org/wiki/Universally_unique_identifier)
- [Ticket Servers: Distributed Unique Primary Keys on the Cheap](https://code.flickr.net/2010/02/08/ticket-servers-distributed-unique-primary-keys-on-the-cheap/)
- [Announcing Snowflake](https://blog.twitter.com/engineering/en_us/a/2010/announcing-snowflake)
- [Network Time Protocol](https://en.wikipedia.org/wiki/Network_Time_Protocol)




# Common DBCP 이해하기

## JDK 버전과 Commons DBCP 버전

- JDK 버전에 따라서 JDBC의 인터페이스가 다르므로 사용하는 JDK의 버전에 맞게 Commons DBCP를 사용해야 한다.

| Commons DBCP 버전  | JDK 버전      | JDBC 버전  |
| ---------------- | ----------- | -------- |
| Commons DBCP 2   | JDK 7       | JDBC 4.1 |
| Commons DBCP 1.4 | JDK 6       | JDBC 4   |
| Commons DBCP 1.3 | JDK 1.4~1.5 | JDBC 3   |

## Common DBCP 속성 설정

- 세터 메소드로 설정이 가능하다.
- 스프링 프레임워크를 사용하는 경우 Bean을 설정할 때 지정해줄 수 있다.

```xml
<bean id="dataSource" class="org.apache.commons.dbcp.BasicDataSource"  
    destroy-method="close"
    p:driverClassName="${db.driverClassName }"
    p:url="${db.url}"
    p:username="${db.username}"
    p:password="${db.password}"
    p:maxActive="${db.maxActive}"
    p:maxIdle="${db.maxIdle}"
    p:maxWait="${db.maxWait}"
/>
```

- 단 Common DBCP 2는 Common DBCP 1.x와 하위 호환성을 보장하지 않으므로 주의해야 한다.

| Commons DBCP 1.x | Commons DBCP 2.x                         |
| ---------------- | ---------------------------------------- |
| maxActive        | maxTotal                                 |
| maxWait          | maxWaitMills                             |
| removeAbandoned  | removeAbandonedOnBorrow, removeAbandonedOnMaintenance 두개로 세분화 되었다. |

## 커넥션 풀의 저장 구조

![](http://d2.naver.com/content/images/2015/10/helloworld-201508-CommonsDBCP-------1.png)

- Commons DBCP 에서 커넥션을 생성하고 생성한 커넥션에 ConnectionEventListener를 등록한다.
- 생성한 커넥션은 커넥션 풀에 추가되고, ObjcetTimestampPair 이라는 자료 구조를 생성해 LIFO 형태의 CursorableLinkedList로 관리한다.

| 속성 이름       | 설명                                       |
| ----------- | ---------------------------------------- |
| initialSize | BasicDataSource 클래스 생성 후 최초로 getConnection() 메서드를 호출할 때 커넥션 풀에 채워 넣을 커넥션 개수 |
| maxActive   | 동시에 사용할 수 있는 최대 커넥션 개수(기본값: 8)           |
| maxIdle     | 커넥션 풀에 반납할 때 최대로 유지될 수 있는 커넥션 개수(기본값: 8) |
| minIdle     | 최소한으로 유지할 커넥션 개수(기본값: 0)                 |

![](http://d2.naver.com/content/images/2015/10/helloworld-201508-CommonsDBCP-------2.png)

- 속성들은 다음 조건을 만족시켜야 한다.
  - maxActive >= initialSize 
  - maxIdle >= minIdle 
  - maxActive = maxIdle 
    - maxActive 값과 maxIdle 값이 같은 것이 바람직하다. `maxActive = 10`이고 `maxIdle = 5`라고 가정해 보자. 항상 커넥션을 동시에 5개는 사용하고 있는 상황에서 1개의 커넥션이 추가로 요청된다면 `maxActive = 10`이므로 1개의 추가 커넥션을 데이터베이스에 연결한 후 풀은 비즈니스 로직으로 커넥션을 전달한다. 이후 비즈니스 로직이 커넥션을 사용 후 풀에 반납할 경우, `maxIdle=5`에 영향을 받아 커넥션을 실제로 닫아버리므로, 일부 커넥션을 매번 생성했다 닫는 비용이 발생할 수 있다.



## TPS

![](http://d2.naver.com/content/images/2015/10/helloworld-201508-CommonsDBCP-------4.png)

- maxActive = 5, maxIdle = 5, minIlde = 5 인 경우에 하나에 50ms 의 시간이 걸리는 쿼리 10개를 실행하는 요청이 있다고 가정한다.
- 이럴 경우에 하나의 요청을 실행하는데 10개의 쿼리를 실행하므로 500ms가 걸리고, 5개의 커넥션이 있으므로 1초당 10개의 요청을 처리할 수 있어 10TPS라고 볼 수 있다.

![](http://d2.naver.com/content/images/2015/10/helloworld-201508-CommonsDBCP-------5.png)

- 커넥션이 5개로 고정되어 있으므로, 이 DBCP는 10TPS 이상의 성능을 낼 수 없다.
- 커넥션 개수를 늘리면 TPS 성능을 올릴 수 있지만, DBMS의 리소스를 다른 서비스와 공유해서 사용하는 경우가 많으므로 무작정 커넥션 개수를 늘리기는 힘들다.
- 대기시간이 무한대인 경우, 이미 사용자가 철회한 요청까지 순차적으로 대기하다가 처리되므로 대기시간을 적절하게 설정하는것이 중요하다.

![](http://d2.naver.com/content/images/2015/10/helloworld-201508-CommonsDBCP-------7.png)

- 톰캣의 스레드풀의 스레드가 커넥션풀에 요청을 넣고, 응답을 받을때 까지 그 스레드는 block 상태에 놓이게 된다.
- 따라서 대기시간을 너무 길게 설정하는 경우 톰캣의 스레드가 고갈되는 사태가 발생한다.
- 대기시간을 너무 짧게 설정하면 사용자가 너무 자주 오류메시지를 보는 문제가 발생한다.
- 따라서 모든 상황을 고려해서 최적의 대기시간을 찾아 설정해야 한다.

## 유효성 검사 쿼리 설정

- 현재 만들어진 커넥션이 유효한지 validationQuery 옵션에 설정된 쿼리를 실행해 검사하는 방법이다.
- Commons DBCP 1.x에서는 다음과 같은 세가지 테스트 옵션으로 유효성을 검사한다.
  - testOnBorrow: 커넥션 풀에서 커넥션을 얻어올 때 테스트 실행(기본값: true)
  - testOnReturn: 커넥션 풀로 커넥션을 반환할 때 테스트 실행(기본값: false)
  - testWhileIdle: Evictor 스레드가 실행될 때 (timeBetweenEvictionRunMillis > 0) 커넥션 풀 안에 있는 유휴 상태의 커넥션을 대상으로 테스트 실행(기본값: false)
- Commons DBCP 2에서는 Connection.isVaild() 메서드를 호출해 유효성을 검사한다.
- validationQuery 옵션에 설정하는 쿼리는 DBMS에 따라서 최대한 가벼운 쿼리를 사용해야 한다. 실제 데이터를 조회하는 쿼리를 사용하면 장애로 이어질 수 있다. (My SQL : SELECT 1)
- 검증에 지나치게 많은 자원을 소모하지 않도록 testWhileIdle 옵션만 true로 설정하는것을 추천한다고 한다.



## Evictor 스레드와 관련된 속성

- Commons DBCP 내부에서 커넥션 자원을 정리하는 구성요소로 별도의 스레드로 관리된다.
  - timeBetweenEvictionRunsMillis: Evictor 스레드가 동작하는 간격. 기본값은 -1이며 Evictor 스레드의 실행이 비활성화돼 있다.
  - numTestsPerEvictionRun: Evictor 스레드 동작 시 한 번에 검사할 커넥션의 개수
  - minEvictableIdleTimeMillis: Evictor 스레드 동작 시 커넥션의 유휴 시간을 확인해 설정 값 이상일 경우 커넥션을 제거한다(기본값: 30분)
- 커넥션 풀 내의 유휴 상태의 커넥션 중에서 오랫동안 사용되지 않은 커넥션을 추출해 제거한다.
- 커넥션에 대해서 추가로 유효성 검사를 수행해 문제가 있을 경우 해당 커넥션을 제거한다.
- 앞의 두 작업이후 남아있는 커넥션의 개수가 minIdle 속성값보다 작으면 minIdle 속성값 만큼 커넥션을 생성해 유지한다.
- 동작시에 커넥션풀을 잠그고 작업을 수행하므로 너무 자주 수행되면 서비스실행에 부담을 줄 수 있다.
- IDC가 서버간 소켓 연결 후 일정 시간동안 패킷을 주고 받지 않으면 연결을 자동으로 끊는 정책을 사용하는 경우에 Evictor 스레드를 사용하면 연결이 끊어지는것을 막을 수 있다.



## statement pooling 관련 옵션

- 자주 사용하는 쿼리를 일일히 컴파일 하지 않고, 미리 저장해뒀다가 같은 쿼리가 들어올 경우 바로 실행하는 기능이다.
- maxOpenPreparedStatements 옵션을 너무 크게 잡으면 메모리 부족 오류등이 발생할 수 있으므로 hit ratio를 관찰하여 적절한 크기로 조정해야 한다.
- 이 개수는 하나의 커넥션 마다 저장되는 개수로 10개의 커넥션에 maxopenPreparedStatements를 50으로 설정했다면 500개의 PreparedStatement가 캐시에 저장된다.



## removeAbandoned 옵션

- 오랫동안 열려만 있고 Connection.close() 메소드가 호출되지 않는 커넥션을 임의로 닫는 기능을 설정하는 옵션
- 대부분의 어플리케이션이 Mybatis와 같은 프레임워크를 기반으로 만들어 지므로, close 메소드를 누락하는 경우는 근래에서는 거의 없다.
- 이 기능을 설정하면 수행시간이 긴 쿼리가 수행중일 때 연결이 닫히는 부작용이 발생할 수 있다.



## defaultAutoCommit 속성

- 자동으로 커밋을 해주는 옵션으로 이 기능을 비활성화 하면 애플리케이션에서 트랜잭션 처리를 제대로 하지 않으면 INSERT와 같은 쿼리가 제대로 반영이 되지 않는 문제점이 있다.
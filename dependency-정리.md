## lombok
 
### 설치
```xml
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>
```
>#### Lombok의 작동 방식
> Lombok 은 java source를 컴파일 할 때, annotation processor로 등록된 lombok processor 가 annotation을 확인 후, 그에 맞는 메소드를 자동으로 생성해 바이트 > 코드로 변환하는 방식을 사용합니다.
즉, Lombok은 컴파일 시간에만 작동하기 때문에, pom 파일에 런타임 종속성으로 두는 것은 의미가 없습니다. 따라서 검증, 운영 배포 할 때는 배제해야 합니다.
### 도큐먼트

### 정리 블로그

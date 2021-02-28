## lombok
 
### 설치
```xml
<dependency>
     <groupId>org.projectlombok</groupId>
         <artifactId>lombok</artifactId>
         <optional>true</optional>
</dependency>
```
> #### `Lombok`의 작동 방식
> ` Lombok` 은 `java source`를 컴파일 할 때, `annotation processor`로 등록된  `lombok processor` 가 `annotation`을 확인 후, 그에 맞는 메소드를 자동으로 생성해 바이트 코드로 변환하는 방식을 사용합니다.

 * 즉, `Lombok`은 컴파일 시간에만 작동하기 때문에,  pom 파일에 런타임 종속성으로 두는 것은 의미가 없습니다. 따라서  검증, 운영 배포 할 때는 배제해야 합니다.
     ```xml
     <build>
             <plugins>
                 <plugin>
                     <groupId>org.springframework.boot</groupId>
                     <artifactId>spring-boot-maven-plugin</artifactId>
                     <configuration>
                         <excludes>
                             <exclude>
                                 <groupId>org.projectlombok</groupId>
                                 <artifactId>lombok</artifactId>
                             </exclude>
                         </excludes>
                     </configuration>
                 </plugin>
             </plugins>
    </build>
     ```
* 또한, `optional` 태그의 경우, 이 프로젝트가 다른 프로젝트에 의존성을 가진 경우, 사용할지 여부를 선택해줍니다.
예를 들어, A라는 프로젝트에서 B아는 프로젝트를 참조해 사용할 때, B 의 `dependency element` 에 `optional`을 `true`로 주는 경우, A프로젝트에서는 해당 라이브러리를 참조하지 않게 됩니다.<br>
즉, 의존성 정보를 다른 프로젝트에 전달하고 싶지 않을 때 사용하는 속성입니다.
### 도큐먼트

### 정리 블로그

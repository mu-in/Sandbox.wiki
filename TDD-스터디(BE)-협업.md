- AssertJ 사용하기
  > 사용 이유 : https://www.youtube.com/watch?v=zLx_fI24UXM  

  의존성
  ```xml
  <dependency>
    <groupId>org.assertj</groupId>
    <artifactId>assertj-core</artifactId>
    <!-- use 2.6.0 for Java 7 projects -->
    <version>3.6.2</version>
    <scope>test</scope>
  </dependency>
  ```
  ```.build
  testCompile 'org.assertj:assertj-core:3.6.2'
  ```
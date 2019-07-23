
스프링 IoC컨테이너와 빈

#### IoC (Inversion of Control) 

"제어의 역전"

객체의 생성, 생명주기(Life Cycle)까지 모든 객체에 대한 제어권이 바뀜

의존 객체를 직접 생성하는 것이 아니라, 장치(생성자)를 사용해서 의존성 주입(DI)을 받음

(IoC 컨테이너에 의해 만들어진 Bean을 의존성 주입)

```
@Service

public class BookService {

/** 객체를 직접 만들어서 내부에서 주입받는 방식  **/

/**
 private BookRepository bookRepository = new BookRepository();

 private BookeService bookService = new BookService(bookRepository);
 
 **/
 
 
 /** IoC 컨테이너에 의해 만들어진 Bean을 의존성 주입 **/
private BookRepository bookRepository;

pubic BookService(BookRepository bookRepository) {

        This.bookRepository = bookRepository;

}

(생략)

}

```

#### IoC 컨테이너
: 스프링 애플리케이션에서 객체 생성, 의존 관계 설정, 사용, 제거를 대신하는 독립된 존재
  애플리케이션 컴포넌트의 중앙 저장소
(보충하기!!)
- BeanFacoty: 스프링 IoC 컨테이너의 최상위 컨테이너, Bean을 담고 잇는 Container으로 Bean 설정이나 구성 제공
- ApplicationContext: BeanFactory를 상속받음, 기능이 많음(메시지 소스 처리 기능, 이벤트 발행 기능, 리소스 로딩 기능 등)

cf) Bean: 스프링 IoC 컨테이너가 관리하는 객체
1. Xml로 Bean 설정
2. JAVA로 Bean 설정
3. Annotation으로 Bean 설정

#### DI(Dependency Injection)

"의존성 주입"
각 클래스 간의 의존관계를 빈설정하여 컨테이너가 자동 연결

#### @Component
Spring Boot는 @SpringBootApplication 안에 속한 @ComponentScan에서 @SpringBootApplication(scanBasePackages = ".testname.class")을 안써도 됨
 basePackageClasses()또는 basePackages()(또는 별칭 value()) 스캔 특정 패키지를 정의하기 위해 지정

특정 패키지 이하의 클래스 중(@Component 속한 클래스)에 하위 패키지까지 빈으로 자동 등록해줌.
@Component
- @Controller
- @Service
- @Repository


#### @Autowired

생성자,setter, 필드에 의존성 주입을 할 수 있음
기본적으로 동일한 타입의 빈이 여러개인 경우 주입을 못해줌


** 여러개의 빈을 주입받는 방법
- 빈을 지정해서 받는 방법
:  한개만 지정해서 받는 방법 : @Primary
:  여러개 중 원하는 빈을 여러개를 주입받는 방법: @Qualifier("빈이름")
- 빈을 지정하지 않고 받는 방법
:  해당 타입의 모든 빈을 주입해줘야 함 (어노테이션 이용)

#### @Scope
- 싱글톤
:  아무것도 설정하지 않을 경우 빈의 Scope(defalut)
:  빈의 인스턴스(객체) 를 오직 한번만 생성

- 프로토타입
: 빈의 인스턴스(객체)를 매번 생성

- 싱글톤 타입의 빈이 직접 프로토 타입의 빈을 참조할 경우 문제가 발생함
:  싱글톤 타입이 프로토타입을 업데이트 해줄 수 없음

- 프록시
:  중개자 역할, 프록시는 프로토 타입을 상속받음(프로토타입임)

#### 프로파일
- 빈들의 그룹
 : 각각의 환경마다 다른 빈을 사용해야하는 경우나, 특정 환경에서만 빈을 따로 등록해야 하는 경우
- 선언방법

1. 클래스 정의
: @Configuration @Profile("프로파일명")
: @Component @Profile("프로파일명")

2. 메소드 정의
: @Bean @Profile("프로파일명")

3. 프로파일 설정하기
- '-Dspring.profiles.active="test,A,B"
 
 cf) 테스트 프로파일 @ActiveProfiles

 
#### Property
- 다양한 방법으로 정의할 수 있는 설정값, 계층형으로 접근

- 프로파일 표현식
: !(not), &(and), |(or)

- 프로퍼티 설정법
: @Properties("classpath:app.properites")
: environment.getProperty("app.name")

#### MessageSource
- 국제화 (i18n사용) 기능을 제공하는 인터페이스

#### ApplicationEventPublisher
- 이벤트 기반의 프로그래밍 시 유용한 인터페이스
- 스프링 4.2 부터 이벤트 클래스를 상속받지 않아도 이벤트 사용가능.
- 이벤트 클래스
: 빈등록 안함.  원하는 데이터를 전송할 수 있는 이벤트를 만들거나 이벤트를 발생시킨 소스만 전달
- 이벤트 핸들러
: 이벤트를 전달 받아서 실행. 여러개일 경우 동시실행이 아닌 순차적으로 실행(동기적 실행), 빈으로 등록해야함. 
: 순서를 정하고 싶다면 @Order와 함께 사용
: 비동기 실행을 하고 싶다면 @Async를 사용

#### ResourceLoader
- 리소스를 읽어오는 인터페이스
: 파일시스템, 클래스패스, URL, 상대경로, 절대경로로 읽어올수 있음



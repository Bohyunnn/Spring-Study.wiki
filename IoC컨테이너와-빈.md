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




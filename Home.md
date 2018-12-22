## What?
### FrameWork?
   - 비유를 하자면 네비게이션으로 비유할 수 있다. 자동차를 운전할 때 목적지 까지 네비게이션이 없다면 운전자가 전부 길을 체크하고 가야한다는 번거로움이 있지만 네비게이션이 있다면 운전자는 안전하게 운전만 하면된다.
   - 즉 프레임워크는 개발자가 좀더 개발을 유연하고 손쉽게 하기위한 추상적인 기능들의 집합 이라고 볼 수 있다. 
   - 개발자들은 이러한 집합에서 필요한 기능들은 들고와서 개발하면된다.

### 의존성?
   - 말그대로 어떠한 기능(A)이 있는데 이 기능을 사용하려면 다른 기능(B)이 있어야한다. 
   - 즉 객체 A와 B가 있을 때 A클래스 안에서 B객체를 사용한다면 A는 B에 의존한다 라고 볼 수 있다.
     - example1 package 를 예로본다면 main class에서 calculation 객체를 이용하고 있기 때문에 main은 calculation에 의존한다 라고 본다.

***
## Spring!

### IoC (Inversion Of Controll)
   - 제어의 역전!
   - 보통 개발을 할 때는 개발자가 어떠한 기능에 제어권을 직접 관리를 한다.(ex 의존성) 하지만 IoC는 이러한 제어권의 역전 즉 개발자가 직접 관리 하는게 아니라 누군가가 해준다는 뜻이다.

### Spring IoC Conatiner
   - IoC 컨테이너는 Bean(객체)들을 만들어주고 서로 엮어주는 역활을 한다. 
   - Bean(객체)들의 집합체
   - IoC Container 정의 방법
     - .xml (applicationContext.xml) 로 정의
     - .class (@Configuration) 로 정의 
***
#### > Bean?
   - Bean(객체)는 Spring IoC Container가 관리하는 객체를 뜻 한다.
   - 이런 객체를 등록하는 방법은 크게 두가지가 있다.
     - Spring IoC Container에서 직접 정의 해서 생성 ( .class -> @Bean OR .xml -> Bean tag 로 생성)
     - Compoment-scan을 이용해서 Annotation 을 사용하는 방법 (@Compoment, @Repository, @Service, @Controller ... )
   - 이 Bean(객체)들은 2가지의 특성을 가진다.
     - Singleton(싱글톤) : 쉽게 말해서 생성된 Bean(객체)는 하나 뿐이라서 어느곳에서 사용해도 공유가 된다. ( = 동일한 객체의 참조), Spring IoC Container의 기본 값
     - ProtoType(프로토 타입) : Bean(객체)를 참조 하려 할 때마다 새롭게 생성되기 때문에 공유가 되지 않는다, 개발자가 직접 scope 값을 설정 해줘야한다.

***

### DI (Dependency Injection)
   - 의존성 주입, **이건 Spring 만의 기능이 절대 아니다.**
   - 위에서 의존성이 뭔지 정의 했다. 이런 의존성을 주입하는 방법이 크게 내부,외부 2가지가 있다.
     - ##### 내부 : A클래스에서 B객체를 직접 new 연산자로 만들어서 주입하는 방법. ex) 일체형 배터리 장난감
     - ##### 외부 : A클래스에서 Construct() 또는 Setter()로 B객체를 받아서 인스턴스 변수에 주입하는방법. ex) 교체형 배터리 장난감
   - 내부에서 주입 받는 경우는 정해놓으면 바꾸기가 힘들지만 외부에서 주입 받는 경우는 경우에 따라서 바꿀 수 있기 때문에 유연성이 좋다.
   - **Spring은 외부에서(Spring IoC Container) 주입 하는 방법을 사용하고 있다.**

### Spring 에서의 DI 방법들
   - 직접 주입
     - IoC Container에서 직접 Construct() 또는 Setter()로 직접 주입
   - 자동 주입 (직접 명시 하지 않아도 자동으로 주입)
     - Annotation을 사용 (@Autowired, @Resource, @inject)

     - @Autowired (Spring 표준)
       - 자동으로 IoC Container에 있는 Bean들중에 @Autowired를 사용한 객체와 타입이 같은 Bean을 찾아서 주입해준다. 
       - 필드, 생성자, 메서드에서 사용 
       - 자동주입 체크(@Autowired(required = "false or true") : 여기서 false값을 주면 자동 주입을 하려는 Bean이 없어도 Spring은 예외를 처리하지 않고 넘어간다.
     - @Resource 
       - @Autowired는 객체 타입을 보고 구별하지만 이건 객체의 이름을 보고 찾아서 자동 주입해준다.
       - 필드, 메서드에서 사용 
     - @Inject
       - @Autowired와 비슷하다.
     - 참고로 기본생성자가 없을 때 필드나 메서드에 자동주입을 할 경우 예외가 발생한다. 그래서 생성자에서 사용하는게 아니면 무조건 기본 생성자가 있어야한다!!
***
#### > @Autowired 또는 @Inject를 이용할 때 막약 Spring IoC Conatiner에 같은 타입의 Bean(객체)가 여러개있으면 어떻게 되는가?
   - 따로 설정을 하지 않으면 자동 주입객체 타입을 정하지 못해서 예외 처리가 발생한다! 그래서 따로 설정을 해줘야한다.
   - @Autowired 사용할 경우
     - Spring IoC Container에서 해당 Bean(객체)에 qualifier 속성으로 value 를 만들어준다.
     - 그리고 주입할 대상에서 @Autowired 밑에 @Qualifier 로 속성 값을 명시해준다.
     - @Qualifier("value")
   - @Inject 사용할 경우
     - Spring IoC Container에서 따로 값을 설정 할 필요없이 주입하려는 대상에서 @Named 를 사용한다.
     - @Named(value = "Bean id")   
***
### 생명주기
   - 스프링에서 제공하는 interface 이용, init_method, destory_method 이용

   - 스프링 컨테이너 생명주기
     1. GenericXmlApplicationContext ctx = new ... 로 컨테이너 생성
     2. 컨테이너가 생성되면서 동시에 Bean(객체) 생성 (이 Bean들은 서로 의존관계를 가지는 것 들도있음)
     3. 이 Bean(객체)는 서로 다른 객체에 주입되면서 사용된다. (getBean을 이용해서 Bean 이용)
     4. ctx.close()로 컨테이너 소멸
     5. 스프링 컨테이너가 소멸되면서 Bean(객체)들도 자동으로 소멸된다. 

   - Bean(객체) 생명주기 
     1. 스프링 컨테이너가 생성될때 Bean(객체) 생성
     2. 스프링 컨테이너가 소멸될때 Bean(객체) 소멸

   - 여기서 보면 스프링 컨테이너, Bean(객체)는 생명주기가 같다고 볼 수 있다.

   - **Bean의 생성 시점, 소멸 시점에 특정 작업을 하고 싶으면 어떻게 하는가 ? (interface 사용하는 방법)** 
     - 사용하고자 하는 Bean을 정의한 Class에 implements 해서 오버라이딩 후 사용
     1. **생성 시점** (InitializingBean interface implement -> Override afterPropertiesSet)
     2. **소멸 시점** (DisposableBean interface implement -> Override destroy)


   - **Bean의 생성 시점, 소멸 시점에 특정 작업을 하고 싶으면 어떻게 하는가 ? (Method 사용하는 방법)** 
     - bean 속성 이용 객체가 생성될때는 init_method속성에 명시된 함수를 호출해라, 소멸될때는 destroy_method속성에 명시된 함수를 호출해라.
     - **생성 시점** 
     1. 스프링 컨테이너에서 bean속성에 init_method="함수이름" 사용
     2. Bean(객체)가 정의된 class 에 "함수이름" 에 특정 작업 정의
     - **소멸 시점**
     1. 스프링 컨네이너에서 bean속성에 destroy_method="함수 이름" 사용
     2. Bean(객체)가 정의된 class 에 "함수이름" 에 특정 작업 정의
***

### 웹 프로그래밍을 구축하기 위한 설계 모델
   - 요청 순서 : 
      1. 브라우저 (클라이언트) - 요청(Request) 
      2. WAS(웹 어플리케이션 서버)
      3. 데이터베이스
      4. WAS(웹 어플리케이션 서버)
      5. 브라우저 (클라이언트) - 응답(Response)

   - **Model1** (M1)
      - 한 곳에 다 몰아 넣자! (html안에(하나의 문서에) java, tag를 모두 넣어서 프로그래밍한다)
      - 장점 : html안에다가 모든 언어를 넣어서 개발속도가 빠르다.
      - 단점 : 모든 언어가 한곳에 있어서 보기가 힘듬(유지보수가 힘들다.)

      - WAS : (사용자 <-> (JSP <-> Service & ADO) <-> DB)
    
   - **Model2** (M2)
      - Model1 방식을 보안하고자 나온 방식 
      - 각각의 기능들을 모듈화 시킨다.
        - Service를 다룰 Controller를 따로 만듬 (모듈화)
        - 웹상에서 보여줄 기능들을 Service 모듈을 따로 만듬
        - DAO 모듈을 따로만듬 (DAO가 Model을 이용해서 DB와 통신)
        - 사용자에게 보여주기위한 View 모듈을 따로 만듬

      - WAS : 
        - 요청 : 사용자 -> Controller -> Service -> DAO -> Model -> DB
        - 응답 : DB -> Model -> DAO -> service -> Controller -> view -> 사용자
               
### MVC (Model View Control) 
   - 위에서 제시한 Model2가 MVC 예시이다.

***
### 스프링 MVC프레임워크 설계 구조 
![](https://user-images.githubusercontent.com/43059335/49693819-bd1eb900-fbc0-11e8-9f79-c9445b80f653.png)

   - 최초로 사용자가 요청을 하면 spring 에서는 dispatcher servlet에 요청을 보낸다 그러면 dispatcher에서는 handler에게 현재 요청에 맞는 controller와 해당 controller에서 알맞은 메서드를 찾아서 처리 후 Model/view 형태로 dispatcher에 다시 전달해준다. 전달받은 dispatcher는 viewResolver에 처리에 알맞은 view를 선택해서 사용자에게 응답을 해준다. 

***

### 세선, 쿠키
   - 클라이언트와 서버와의 연결을 유지 시켜주는 것 
   - 웹 서비스는 HTTP 프로토콜을 사용하는데 **클라이언트와 서버와의 관계를 유지하지 _않는다_**
      - 클라이언트에서 요청 -> 연결관계를 맺는다 -> 서버에서 응답 후 바로 연결해제
      - 서버의 효율적인 운영을 할 수 있다는 장점이 있지만
      - 하지만 응답을 하고 바로 연결을 끊어버리기 때문에 로그인이나, 상품 요청 등등의 서비스를 이용할 수 없다는 단점이 존재한다.

   - **이런 HTTP 프로토콜의 단점을 해결하기 위해서 세션과 쿠키를 사용한다.**
      - 세션은 서버의 연결정보 유지 (세션은 서버가 관리)
      - 쿠키는 클라이언트의 연결정보 유지 (쿠키는 클라이언트가 관리)

***

### Redirect
   - 현재의 페이지에서 특정 페이지로 전환하는 기능

***
### interceptor
   - Redirect 가 빈번하게 일어나는 경우에 사용되는 기능 
   - 요청 -> DispatcherServlet <-> _**Handlerinterceptor(인터페이스)**_ <-> Handler <-> View (DispatcherServlet 과 Handler 사이에 존재해서 
   - Handlerinterceptor구성
     - preHandle() : Controller가 작업하기 전에 어떤 특정 작업을 걸어두겠다.
     - postHandle() : Controller가 작업한 후에 어떤 특정 작업을 걸어두겠다.
     - afterHandle() : Controller, View 작업이 완전히 끝난 이후에 특정 작업을 걸어두겠다.

   - Handlerinterceptor는 인터페이스라서 사용하려면 모두 오버라이딩 해서 구현해야하는 번거로움 때문에 HandlerAdpter class 가 있다.
***

### JDBC Template, Connection Pool
   - jdbc는 일련의 과정을 거치면서 db와 통신한다 ( 드라이버 로딩-> DB 연결 -> SQL작성-> 자원해제 )

   - 이러한 연결과 해제를 통신을 할 때마다 하면 너무 중복코드도 많고 번거롭기 때문에 그걸 해결하고자 spring에선 template를 제공한다.

   - 웹사이트를 구축하면 여러명의 사용자가 사용하게 된다. 그때 매번 여러명의 사용자가 사용할 때 마다 DB 커넥션, 로딩을 해주면 메모리를 상당히 많이 차지 하기 때문에 과부하가 올 수 도있다.

   - 그래서 매번 요청이 올때마다 만드는게 아니라 미리 만들어두고 그걸 계속해서 사용한다.

   - jdbc template는 로딩, db연결, 해제를 알아서 해준다. 개발자는 sql 작성 만 하면된다.

   - DriverManagerDataSource(DataSource) 사용

 
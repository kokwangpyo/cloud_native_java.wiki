# 6장. REST API
 - 스프링 부트를 이용해서 효과적으로 REST API를 방법을 소개한다. 
 - MSA는 서로간에 의존성을 줄이고 DB의 탈중앙화를 통해 각 서비스의 특성에 맞게 환경을 갖출 수 있다
    - 각 서비스간 필요한 상호작용은 데이터베이스의 호출이 아닌 API에 의해 이루어지게된다.
    
## 레너드 리차드슨의 성숙도 모델 
 - REST는 GET, PUT, POST, DELETE 등과 같은 동사와 HTTP헤더, 상태코드 등 HTTP가 이미 서비스 간 통신을 위해 제공하는 기능을 활용
 - Level 0 : POX (Plain Old XML)의 늪
    - 전송 수단으로 HTTP를 통해 API를 기술하지만 그 이상 REST와 관련된 것은 없다.
    - SOAP와 XML-RPC가 그런 예에 해당되고 HTTP 동사 중 POST 한가지만을 사용할 뿐이다.
 - Level 1 : 자원
    - 관련된 명사를 구별하기 위해 여러 개의 URI를 사용하는 API이다.
    - 하지만 다른 HTTP의 기능은 사용하지 않는다.
 - Level 2 : HTTP 동사
    - HTTP 동사나 상태 코드 같은 HTTP의 특성을 이용하는 API이다.
    - Spring MVC같은 REST 프레임워크를 쓴다면, Level2에는 부합한다.
 - Level 3 : 하이퍼미디어 컨트롤
    - 서비스의 균일한 인터페이스를 가지고 있으며, 서비스를 이용하기 위해 아무런 사전 지식을 요구하지 않는 수준의 API이다. 

 
## 스프링 MVC를 이용한 간단한 REST API 
 - org.springframework.boot:spring-boot-start-web을 의존관계로 추가하여 서블릿 컨테이너와 스프링 MVC의 모든 설정을 가져 옵니다.
```java
@RestController
@RequestMapping("v1/customers")
public class CustomerRestController {
    
    @RequestMapping(method = RequestMethod.OPTIONS)
    ResponseEntity<?> options() {
        return ResponseEntity
                .ok()
                .allow(HttpMethod.GET, HttpMethod.POST,
                        HttpMethod.HEAD, HttpMethod.OPTIONS,
                        HttpMethod.PUT, HttpMethod.DELETE)
                .build();
    }
    
    @GetMapping
    ResponseEntity<Collection<CustomerVo>> getCollection() {
        return ResponseEntity.ok(this.customerRepository.findAll());
    }

    @GetMapping(value = "/{id}")
    ResponseEntity<CustomerVo> get(@PathVariable Long id) {
        return this.customerRepository
                .findById(id)
                .map(ResponseEntity::ok)
                .orElseThrow(() -> new CustomerNotFoundException(id));
    }


    @PostMapping(value = "/{id}")
    ResponseEntity<CustomerVo> post(@RequestBody CustomerVo c) {
        CustomerVo customer = this.customerRepository.savef(
                new CustomerVo(c.geFirstName(), c.getLastName());
                URI uri = MvcUriComponentsBuilder
                        .fromController(getClass()).path("{/id")
                        .buildAndExpand(customer.getId()).toUri();
                return ResponseEntity.created(uri).body(customer);
        )
        
        return this.customerRepository
                .findById(id)
                .map(ResponseEntity::ok)
                .orElseThrow(() -> new CustomerNotFoundException(id));
    }
}
```
 - @RequestMapping 어노테이션
    - 핸들러 메소드를 특정 HTTP 요청에 매핑한다.
    - 요청의 헤더, 컨텐트 타입, 쿠키 등으로 구별할 수 있다.
    - 컨트롤러 클래스에 @RequestMapping을 통해 별도 경로를 지정하지 않을 경우, 해당 클래스의 핸들러 메소드에 붙은 @RequestMapping 에 지정된 경로는 애플리케이션 루트 경로가 기준이 된다.
    - 컨트롤러 클래스에 @RequestMapping을 별도로 지정할 경우, 해당 경로가 기준이 된다.
 - @RequestMapping 대신에 명시적으로HTTP 메소드 이름을 이용한 @GetMapping, @PostMapping 을 지원한다!


## 컨텐츠 협상 
 - 스프링 MVC는 HttpMessageConverter라는 전략 객체 를 사용하여 클라이언트나 서버가 원하는 방식으로 데이터를 변환한다.
    1. 클라이언트에서 서버로 @RequestBody를 통해 전달된 데이터는 HttpMessageConverter를 통해 애플리케이션에서 사용하는 객체로 변환
    2. 반대로 서버에서 클라이언트로 반환할 때도 요청의 Accept 헤더를 통해 application/json, application/xml 등 클라이언트가 지정한 미디어 타입을 파악하고 반환할 데이터를 HttpMessageConverter를 통해 해당 타입에 맞는 형식으로 변환 
```java
@RestController
@RequestMapping("customers/{id}/photo")
public class CustomerImageRestController {
    @GetMapping
    ResponseEntity<Resource> read(@PathVariable Long id) {
        return this.customerRepository
                .findById(id)
                .map(
                        customer -> {
                            File file = fileFor(customer);
                            // == new File(root + id);
                            
                            Resource fileSystemREsource = new FileSystemResource(file);
                            return ResponseEntity.ok()
                                    .contentType(MediaType.IMAGE_JPEG)
                                    .body(fileSystemREsource);
                        })
                .orElseThrow(() -> Exception());
    }


    @RequestMapping(method = {RequestMethod.POST, RequestMethod.PUT})
    Callable<ResponseEntity<?>> write(@PathVariable Long id, @RequestParam MultipartFile file) {
    // Callable<T>는 서블릿 컨테이너의 스레드풀에서 얻어오지 않고 Executor로 설정한 별도 스레드풀에서  가져온다
        return () -> this.customerRepository
                .findById(id)
                .map(
                    customer -> {
                      File fileForCustomer = fileFor(customer);

                      try (
                              InputStream in = file.getInputStream();
                              OutputStream out =
                                  new FileOutputStream(fileForCustomer)
                          ) {
                              FileCopyUtils.copy(in, out);
                          } catch (IOException ex) {
                              throw new RuntimeException(ex);
                          }

                          URI location = fromCurrentRequest()
                                  .buildAndExpand(id).toUri();

                          return ResponseEntity.created(location).build();
                      })
              .orElseThrow(() -> new CustomerException(id));
    }
}
```
 - 파일 업로드 / 다운로드 요청의 경우 장시간 스레드를 점유할 수 있기 때문에 서블릿 컨테이너의 스레드 풀을 독점하지 않는 것이 중요
 - Callable< T > 같은 형식을 반환하면 컨트롤러 메소드의 실행 흐름을 TaskExecutor 빈으로 지정할 수 있는 별도의 스레드 풀 사용 
 - Runnable과 비슷하지만, 결과 값을 반환할 수 있다는 특징이 있어 Callable로 실행된 비동기 처리 결과값을 HTTP 요청에 대한 응답으로 회신

## 구글 프로토콜 버퍼 
 - 구글 프로토콜 버퍼는 컨텐트 협상에서 한발짝 더 나아간 효율적인 크로스 플랫폼 통신 기술인데 요청하는 클라이언트도 구글 프로토콜을 지원하면 최적화 된 똑똑한 응답을 받고, 
   그렇지 않은 클라이언트도 기존 룰에 따라 정상적인 데이터를 받아 정상 동작할 수 있다.
   
## 에러 처리
- 각 핸들러 메소드는 여러가지 에러 상황에 대해 오류를 리턴하게 되는데, 여러 핸들러 메소드에서 공통적으로 발생할 수 있는 에러들의 경우 코드 중복 될 수 있음
- 위 처리들 한 로직에서 집중적으로 처리하는 것이 확장성, 일관성 측면에서 좋다.
```java
@ControllerAdvice(annotations = RestController.class)
public class CustomerControllerAdvice {  @ExceptionHandler(CustomerNotFoundException.class) ResponseEntity<VndErrors> notFoundException)CustomerNotFoundException e) {
	    return this.error(e, HttpStatu.NOT_FOUND, e.getCustomerId());
 }
}
```

## 하이퍼 미디어  
-  API로 API 목록들을 조회 할 수 있게 Hypertext ApplicationLanguage(HAL) 이란게 있다.
```bash
[Request]
http://localhost:8080/v2
```
```bash
[Response]
{
	"_links": {
		"customers": {"href": "http://localhost:8080/v2/customers"}
	}
}
```
- 위에는 자원에 대한 정보만 제공 했지만 종단점까지 하단에 제공 할 수도 있음
```bash
[Request]
http://localhost:8080/v2/customers/1
```
```bash
[Response]
{
	"id": 1,
	"name": "Aron",
	"email": "xenoaron@creative-developer.com",
	"isVip": true,
	"_links": {
		"self": { "href": "http://localhost:8080/v2/customers/1" },
		"profile-photo": {"href": "http://localhost:8080/v2/customers/1/photo"},
		"vip-coupon": {"href": "http://localhost:8080/v2/customers/1/vip"}
	}
}
```
- 이렇게 REST API에 하이퍼미디어 링크를 추가하는 방법을 HATEOAS 라고 한다. 


1. 몇몇 API에서는 여러 도메인에 접근해야 하는 경우가 있음.
2. 예를 들어 Company 도메인의 API에서 Student SPI를 사용한다고 가정하자.
    * 별도의 Student SPI에 접근하고자 했으나, Student 도메인에서는 사용하지 않는 SPI를 사용하여 SRP, ISP를 위반하게 된다.
    * Company에 CompanyQueryStudentPort 파일을 만들고 StudentPersistenceAdapter에서 직접 구현하게 하면 infra에서 domain에 직접 의존하게 된다.
        > 이게 왜 문제가 되냐? 의존성을 최소화하기 위해 멀티 모듈을 사용하는 것인데,, 이러면 말짱도루묵이다. 멀티 모듈의 장점을 살릴 수 없다. 
3. 그래서 고안한 이 방법..! 
    * A 도메인에서 B 도메인에 접근하기 위해서는 Spi Port를 하나 만들어야 한다. Spi Port 명명 규칙은 `(Port를 사용할 도메인)(행위:Query, Command)(정보를 가져올 도메인)Port`
        * 만약, Comany에서 Student에 접근할 때는 CompanyQueryStudentPort를 만든다.
    * 각 도메인 별 Port를 만들어 여러 UseCase에서 사용하는 Port를 상속받고, Adapter에서는 하나의 인터페이스만 구현하도록 한다.
        * `interface StudentPort extends QueryStudentPort, CommandStudentPort, CompanyQueryStudentPort`
        * `class StudentPersistenceAdapter implements StudentPort`
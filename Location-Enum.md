현재 작업하고 있는 Location Enum 입니다. 여정이나 제휴등 관광공사 api 를 제외한곳에서 쓰이고 있습니다.

파라미터를 넘길때 정확하게 (대소문자) 구분해서 넘겨주시길 바랍니다! 파라미터명은 `locationEnum` 으로 통일하겠습니다.

서버의 응답 또한 `locationEnum` 으로 드리겠습니다.


```java
    // 서울 인천 대전 대구 광주 부산 울산 세종시
    // 경기도 강원도 충청북도 충청남도 경상북도 경상남도 전라북도 전라남도 제주도
    Seoul(0,"Seoul"),
    Incheon(1,"Incheon"),
    Daejeon(2,"Daejeon"),
    Daegu(3,"Daegue"),
    Gwangju(4,"Gwangju"),
    Busan(5,"Busan"),
    Ulsan(6,"Ulsan"),
    Sejong(7,"Sejong"),
    GyeonggiDo(8,"GyeonggiDo"),
    GangwonDo(9,"GangwonDo"),
    ChungcheongbukDo(10,"ChungcheongbukDo"),
    ChungcheongnamDo(11,"ChungcheongnamDo"),
    GyeongsangbukDo(12,"GyeongsangbukDo"),
    GyeongsangnamDo(13,"GyeongsangnamDo"),
    Jeollabukdo(14,"Jeollabukdo"),
    JeollanamDo(15,"JeollanamDo"),
    Jejudo(16,"Jejudo");
```
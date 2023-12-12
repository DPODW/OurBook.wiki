### 결제 실패 AJAX 동작 이슈
 - **문제 정의** <br>

   **[IamPort API 를 이용한 결제 구현 도중, 결제 실패시에 결제 실패 화면으로 이동하지 않는 오류.]**

    - 의도했던 기능: 결제 실패시에 결제 실패 화면으로 리다이렉트 되도록 커스텀 예외인 `PaymentFailException` 을 구현, 결제 실패 화면으로 핸들링 하였음.
     
     PaymentFailException 핸들링 코드 <br>
     ![1](https://github.com/DPODW/OurBook/assets/110981825/40f6b02a-090c-46f3-b1ba-eb2fb6041dd8)

    - 발생한 문제: 결제에 실패할 시, 서버에서의 처리(환불, 구매 내역이 생겼다면 제거, `PaymentFailException` 의 정상 발생)<br>
      은 정상적으로 이루어지나 최종적으로 결제 실패 화면으로 이동하지 않음.

***

<br>

 - **사실 수집** <br>
   
   - Toss API 도 결제 실패시 동일한 예외와 예외 핸들링이 적용되어 있고, 정상적으로 작동하는 것을 확인 하였음. 

   - Toss API 와 IamPort API 의 차이점은 결제 요청 성공/실패 동작을 정의하는 법이 다르다는것임. 

     Toss API 의 결제 요청 방식<br>
     ![2](https://github.com/DPODW/OurBook/assets/110981825/05e8b494-592f-4f9f-af38-9667be8a3a30) <br>
   - Toss API 는 failUrl 이 작동하지 않아도, `PaymentFailException` 핸들링에 의해서 의도했던 결제 실패 화면으로 리다이렉트 되었음.

     <br>

     IamPort API 의 결제 요청 방식<br>
     ![3](https://github.com/DPODW/OurBook/assets/110981825/7e5f6e57-d7ff-4521-a91c-793712632b04)<br>
   - Toss API 는 결제 요청시, 성공/실패 URL 설정을 지원하는 반면에 IamPort API 는 해당 기능을 지원하지 않았기 때문에 
       AJAX 로 success/url 을 설정하여야 함.   
   - IamPort API 결제 요청 AJAX error 기능에 결제 실패 URL 을 설정하였지만, 이것도 동작하지 않음.
   
   - 최종적으로 IamPort API 는 `PaymentFailException` 의 결제 실패 화면 리다이렉트와 AJAX error 기능 동작 정의 두개 다 작동 하지 않는다는 사실을 확인함.

***
 <br>

 - **원인 추론** <br>

   - 서버에서의 모든 처리는 정상적으로 이루어지는데, AJAX error 기능만 비정상인 것으로 보여짐.

   - AJAX error 기능이 동작하지 않는다는것은, error 기능에 에러 자체가 도달하지 않았다는 의미로 해석할 수 있음.<br>

     → 서버에서 발생된 예외가 AJAX error 기능 까지 닿지 못했을 가능성이 있음.

***
 <br>

 - **해결 방법 구현** <br>
  
   - AJAX error 기능까지 예외가 전달되도록 `AjaxResponseException` 이라는 새로운 커스텀 예외를 구현함.
     
     `AjaxResponseException` 핸들러 코드 <br>

     ![4](https://github.com/DPODW/OurBook/assets/110981825/10badbbd-e9e2-439b-903b-0b23f88285d8)

   - AjaxResponseException이 발생하면, 응답 body에 오류 상태를 전달함. 

   - AJAX error 기능에 결제 실패 화면 URL 이 정의되어 있기 때문에 AjaxResponseException 핸들링 에서는 따로 리다이렉트 기능을 추가하지 않음.<br>
    (AJAX error 기능까지 예외가 전달되기만 하면, error 기능에서 화면 리다이렉트가 가능해지기 때문)


- 응답 바디에 오류를 전달해주니 정상적으로 AJAX error 기능이 작동함.

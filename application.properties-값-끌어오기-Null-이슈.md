### application.properties 값 끌어오기 Null 이슈
 - **문제 정의** <br>

   **[KGPaymentController 에서 IamportClient 연결을 위한 키와 시크릿 키 값을 application.properties에서 가져오지 못하는 오류 (NULL)]**

    - 의도했던 기능: application.properties에서 결제 키를 @Value 를 통해 `KGPaymentController` 로 가져오고, 생성자에 주입하여서 사용하려고 하였음.
     

      KGPaymentController 생성자에서 IamportClient 객체에 결제 키를 주입하는 코드 <br>
      ![11](https://github.com/DPODW/OurBook/assets/110981825/6282f4a4-e948-47d4-881b-964389cbad38)


    - 발생한 문제:  impKey 와 impSecret 에 NULL 값이 들어있어서 IamportClient 호출이 불가능해짐.

***

<br>

 - **사실 수집** <br>
   
   - application.properties 에서 @Value 로 값을 끌어오는 다른 클래스를 확인, 정상 작동하는것을 확인함.

   - 다른 클래스들과의 차이점 ⇒ KGPaymentController 에서는 @Value 로 값을 가져온다음, 생성자에 즉각 주입한다는 차이점이 있음.<br>
     (문제 정의에 설명되어있는 코드 참고)
  
   - 생성자가 아닌 다른 곳에서 사용된 @Value 값은 Null 이 아닌, 정상적인 값이 들어오는걸 확인

  
***
 <br>

 - **원인 추론** <br>

   - 생성자에서 @Value 로 값을 넣는다는 차이점 외에는, 정상 작동하는 클래스와 모두 동일한 코드를 가지고 있음.

   - 코드 자체의 문제는 아니라고 추측 가능. @Value 값과 생성자 서로의 관계에 중점을 두어서 원인 분석

     → 생성자 호출 시점이, @Value 로 값을 끌어오는 시점보다 빠르다는것을 확인. 호출 시점 간과로 인한 문제라고 원인을 특정함.

***
 <br>

 - **해결 방법 구현** <br>
  
   - @Value 로 끌어와야 하는 값을, 호출 시점과 관계 없이 가져올수 있어야 함. 

   - KGPaymentController 내부 호출 시점에 영향 받지 않게하기 위해 외부에서 @Value 로 값을 끌어와두고 get 메소드로 해당 값을 가져와 사용하게 하도록 하였음.  

   
    결제 키를 properties 에서 가져와주는 PaymentAPIkey 클래스<br>

   ![22](https://github.com/DPODW/OurBook/assets/110981825/3b1c737e-eb82-401c-9d59-31f203ce45c2)


   변경된 KGPaymentController 생성자에서 IamportClient 객체에 결제 키를 주입하는 코드 <br>

   ![33](https://github.com/DPODW/OurBook/assets/110981825/92e58547-1b47-4a95-b2b8-f6055d1052b2)


- 결제 키 값이 생성자 내부에서도 정상 작동함.

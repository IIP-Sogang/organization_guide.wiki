## 유지  
최소한 한명의 owner가 존재한다면 organization은 유지된다. 
마지막 owner는 organization을 나갈 수 없다. 

## 구성
member : read,write 권한 부여 중
owner  : member의 권한 + 구성원 관리 

## 가능
+ user의 public 을 organization 에서 fork
+ organization에서 새로 repository를 만들 떄, user의 private repository에서 import 할 수 있다. 
+ organization 의 private 를 user 가 private fork 할 수 있다.  
+ 기존의 owner가 다른 member 에게 owner권한을 준 다음 organization에서 나갈 수 있다. 

## 제한
+ organization의 private repository는 wiki를 사용할 수 없다(free license).
+ user의 private 를 organization 은 fork 할 수 없다(free license).

이미지 캡처까지 다 했지만 이미지 업로드가 불편한 관계로 텍스트로 설명하겠습니다.

1. MAMP를 켭니다.
2. 주소창에 http://localhost:8888/info.php 를 칩니다. (저는 포트번호가 8888이라 이렇게 쳤습니다.)
3. Loaded Configuration File 라고 적혀있는 곳을 보고 자신의 php.ini(php 설정파일)가 어디에 있는지 확인 후
4. php.ini 파일을 편집기로 엽니다.

<hr>
Error Display Setting
별다른 설정 추가를 안하셨을 경우 display_error로 검색해보시면 
바로 나타나는게 아니고 370번째 줄 근방에 관련 설정이 나타납니다.

; Default  
;  
display_errors =  on  

  관련 설정을 위와 같이 바꿔주시면 이제 Error Display Setting은 완료입니다.

<hr>
Time Zone Setting
같은 php.ini파일에서 이번에는 date로 검색해봅니다.
아래와 같이 바꾸면 됩니다. Error Display와 다르게 검색하자마자 바로 뜰겁니다.

[Date]  
; Defines the default timezone used by the date functions  
date.timezone = Asia/Seoul  

-끝-

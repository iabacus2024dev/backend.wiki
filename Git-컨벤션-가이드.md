Git 작업 시 일관성을 유지하기 위한 컨벤션입니다.  
</br>

## 1. Issue 만들기
 
**형식** 
 
```plaintext
[요구사항-기능사항] 작업 내용
대분류 없을 경우 common
```

**예시**
```plaintext
[REQ-01-01][FUN-01] 회원 등록 메인 화면
[COMMON] 헤더 컴포넌트
```
![Issue 작성법](https://github.com/user-attachments/assets/15053893-ecae-4685-9d9f-db187ffed324)


## 2. Branch 생성하기
 
**형식** 
 
```plaintext
{issue label 명}/{도메인명(대분류명)}#{issue 번호}
대분류 없을 경우 common
```

**예시**
```plaintext
feature/member/#001
feature/common/#100
```
![브랜치 생성](https://github.com/user-attachments/assets/7b291be6-6738-48fc-888d-e407c8212b94)   

 

## 3. Commit Message
 
**형식** 
 
```plaintext
{issue label 명}:{작업 내용}
```

**예시**
```plaintext
feature: 회원 등록 API 구현
refactor: 회원 수정 API 코드 리팩토링
```
![커밋 메시지](https://github.com/user-attachments/assets/e34cbe26-f999-45f0-ace4-01b0179891fc)   

 

## 4. Pull Request 
 
**형식** 
 
```plaintext
[요구사항-기능사항] 작업 내용
대분류 없을 경우 common
```

**예시**
```plaintext
[REQ01-FUN01] 회원 등록 메인 화면
[COMMON] 헤더 컴포넌트
```
![PR 작성법](https://github.com/user-attachments/assets/bd71a849-2f17-4c21-8da2-8f7dd53db164)

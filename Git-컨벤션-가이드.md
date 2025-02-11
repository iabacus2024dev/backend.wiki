# Git 컨벤션 가이드  

Git 작업 시 일관성을 유지하기 위한 컨벤션입니다.  


## 1. Issue 
 
**형식** 
 
```plaintext
[요구사항-기능사항] 작업 내용
```

**예시**
```plaintext
[REQ01-FUN01] 회원 등록 메인 화면
```

## 2. Pull Request 
 
**형식** 
 
```plaintext
[요구사항-기능사항] 작업 내용
```

**예시**
```plaintext
[REQ01-FUN01] 회원 등록 메인 화면
```

## 3. Branch Name
 
**형식** 
 
```plaintext
{issue label 명}/{요구사항-기능사항}#{issue 번호}
```

**예시**
```plaintext
feature/REQ01-FUN01#001
```


## 4. Commit Message
 
**형식** 
 
```plaintext
{issue label 명}:{작업 내용}
```

**예시**
```plaintext
feature: 회원 등록 API 구현
refactor: 회원 수정 API 코드 리팩토링
```

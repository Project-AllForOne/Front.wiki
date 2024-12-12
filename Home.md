# 프로젝트 위키

## 1. 개요
이 프로젝트는 React 기능을 통해 활성화된 페이지 데이터 통신과 UI 구조를 지정하고 사용자에게 친화적인 가이드를 제공합니다.

---

## 2. 주요 기능

### 2.1 로그인 기능
- **사용 기술**: React Router DOM, Axios를 활용.
- **기능**:
  - 카카오 계정과 연동하여 로그인/회원가입 관리.
  - 회원 탈퇴 가능
- **관련 코드**: [AuthAPICalls.js](#AuthAPICalls), [MemberAPICalls.js](#MemberAPICalls), [MemberModule.js](#MemberModule), [Sidebar.js](#Sidebar) 

### 2.2 향료 목록 불러오기 및 편집
- **사용 기술**: Redux, React를 활용.
- **기능**:
  - 방향 향료 데이터베이스로부터 목록을 불러와 전체 향료 조회.
  - 계열을 선택하여 해당 계열의 향료만 조회.
  - 향료의 이름과 설명을 검색하여 조회하는 기능.
  - 관리자 계정으로 향료를 추가하거나 수정하고 삭제하는 기능.
- **관련 코드**: [SpicesAPICalls.js](#SpicesAPICalls), [SpicesModule.js](#SpicesModule), [SpicesList.js](#SpicesList)

### 2.3 향수 목록 불러오기 및 편집
- **사용 기술**: Redux, React를 활용.
- **기능**:
  - 방향 향수 데이터베이스로부터 목록을 불러와 전체 향수 조회.
  - 부향률을 선택하여 해당 부향률의 향료만 조회.
  - 향수의 이름과 설명을 검색하여 조회하는 기능.
  - 관리자 계정으로 향를 추가하거나 수정하고 삭제하는 기능.
- **관련 코드**: [PerfumeAPICalls.js](#PerfumeAPICalls), [PerfumeModule.js](#PerfumeModule), [PerfumeList.js](#PerfumeList)

### 2.4 향수 추천 채팅 
- **사용 기술**: React, React Router DOM, Redux, Axios
- **기능**:
  - 입력된 질문을 ChatGPT로 전달
  - 추천 결과에 따른 동적 UI 색상 변경
  - 추천 결과의 피드백 결과와 생성된 이미지 제공
  - 비로그인 사용자가 3회 이상 사용시 로그인하도록 유도
- **관련 코드**: [ChatAPICalls.js](#ChatAPICalls), [ChatModule.js](#ChatModule), [Chat.js](#Chat), [ChatLogic.js](#ChatLogic)

### 2.5 향수 히스토리 조회
- **사용 기술**: React, React Router DOM, Redux, Axios
- **기능**:
  - 저장된 채팅 히스토리 조회
  - 키워드 기반 히스토리 검색
  - 히스토리를 이미지 파일로 내보내기
- **관련 코드**: [HistoryAPICalls.js](#HistoryAPICalls), [HistoryModule.js](#HistoryModule), [History.js](#History),
---

## 3. 협업 과정

### 3.1 이슈 관리
- 체계적인 이슈 룰 설정 및 담당자 지정.
- `[FEAT]`, `[FIX]` 등 이슈 네이밍 체계를 통해 작업 목적 명확화.

### 3.2 형상 관리
- 리뷰어와 형상 관리자의 역할 분담.
- 풀리퀘스트 리뷰를 통해 코드 품질 보장 후 형상 관리자가 최종 머지.

---

## 4. 코드 파일 설명

### 4.1 AuthAPICalls.js
- **역할**: 인증 관련 API 요청을 처리하는 모듈.
- **주요 기능**:
  - 카카오 로그인 및 회원가입 요청 전송.
  - 회원 탈퇴 API 요청 처리.
- **의존성**:
  - Axios를 사용하여 HTTP 요청 수행.

### 4.2 MemberAPICalls.js
- **역할**: 회원 관리 API 요청을 처리하는 모듈.
- **주요 기능**:
  - 회원 정보 조회 및 수정 요청.
  - 회원 탈퇴 요청 처리.
- **의존성**:
  - Axios를 사용하여 HTTP 요청 수행.

### 4.3 image_processing_router.py
- **역할**: 업로드된 이미지의 특징 분석 및 결과 반환.
- **주요 기능**:
  - 이미지 데이터를 처리하여 감정이나 설명을 반환.
- **에러 처리**:
  - 유효하지 않은 입력에 대해 명확한 에러 메시지 반환.
- **관련 코드**: [코드 보기](./image_processing_router.py)

### 4.4 llm_router.py
- **역할**: 사용자 입력을 기반으로 대화 응답 또는 추천 결과 반환.
- **주요 기능**:
  - GPT 및 데이터베이스와의 상호작용을 통해 입력 처리.
  - 입력 모드(chat/recommendation)에 따른 결과 제공.
- **환경 설정**:
  - 데이터베이스와 템플릿 경로를 환경 변수에서 로드.
- **관련 코드**: [코드 보기](./llm_router.py)

---

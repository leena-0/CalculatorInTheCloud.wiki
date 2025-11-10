# 🏛️ 프로젝트 구조도

## 1. 전체 흐름

아래는 사용자 요청부터 응답까지의 전체 흐름입니다.

```mermaid
graph LR
    A[👨‍💻 User] -- 1. 계산 요청 --> B(🌐 Frontend);
    B -- 2. API 요청 (JSON) --> C(☁️ Backend API);
    C -- 3. 계산 처리 --> C;
    C -- 4. 결과 반환 (JSON) --> B;
    B -- 5. 결과 표시 --> A;
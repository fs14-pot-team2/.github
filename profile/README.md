<div align="center">

<img src="./assets/logo.svg" width="180" alt="POT Logo" />

# POT — Plant On Trust

### 반려식물 보호자와 방문형 플랜트시터 매칭 서비스

**잠시 자리를 비워도,<br />
식물 곁에 마음이 놓이도록.**

<br />

[서비스 바로가기](https://pot-fe.vercel.app/) ·
[Frontend](https://github.com/fs14-pot-team2/pot-fe) ·
[Backend](https://github.com/fs14-pot-team2/pot-be)

<br />

<img src="./assets/landing.png" width="100%" alt="POT 랜딩 페이지" />

</div>

<br />

## 1. 프로젝트 소개

반려식물을 키우는 보호자는 여행, 출장, 장기간의 외출 등으로
직접 식물을 돌보기 어려운 상황을 마주할 수 있습니다.

**POT(Plant On Trust)**는 이러한 문제를 해결하기 위해
반려식물 보호자와 방문형 플랜트시터를 연결하는 서비스입니다.

보호자는 원하는 돌봄 방식과 일정, 장소를 등록하고,
여러 플랜트시터의 프로필, 리뷰 및 견적을 비교하여
자신에게 적합한 돌봄 제공자를 선택할 수 있습니다.

| 항목        | 내용                                        |
| ----------- | ------------------------------------------- |
| 개발 기간   | 2026.10.20 ~ 2026.12.03                     |
| 개발 인원   | 총 5명 (Frontend 3명, Backend 2명)          |
| 프로젝트    | 코드잇 풀스택 개발자 부트캠프 고급 프로젝트 |
| 서비스 형태 | 반응형 웹 기반 방문 돌봄 매칭 플랫폼        |
| 저장소 구조 | Multi Repository                            |

### 서비스 사용자

| 팟오너 (POT Owner)            | 팟트너 (POT Partner)             |
| :---------------------------- | :------------------------------- |
| 반려식물 돌봄이 필요한 보호자 | 방문형 식물 돌봄 제공자          |
| 팟트너 탐색 및 돌봄 요청      | 받은 돌봄 요청 조회 및 견적 제안 |
| 견적 비교 및 돌봄 확정        | 견적 관리 및 방문 돌봄           |
| 돌봄 완료 후 리뷰 작성        | 프로필 및 받은 리뷰 관리         |

<br />

## 2. 주요 서비스 기능

### 팟트너 탐색

닉네임 검색, 지역·돌봄 방식·성별 필터 및 정렬 기능을 통해
나에게 맞는 팟트너를 찾고 프로필과 리뷰를 확인할 수 있습니다.

|                              팟트너 찾기                              |                               팟트너 상세                               |
| :-------------------------------------------------------------------: | :---------------------------------------------------------------------: |
| <img src="./assets/sitter-list.png" width="100%" alt="팟트너 찾기" /> | <img src="./assets/sitter-detail.png" width="100%" alt="팟트너 상세" /> |

### 팟오너 — 돌봄 요청 및 견적 비교

원하는 돌봄 방식, 일정, 장소를 등록하고
일반 견적 및 지정 견적을 요청할 수 있습니다.
받은 견적의 금액과 내용을 비교하여 돌봄을 확정합니다.

|                               돌봄 요청                               |                              요청한 견적 현황                               |
| :-------------------------------------------------------------------: | :-------------------------------------------------------------------------: |
| <img src="./assets/owner-request.png" width="100%" alt="돌봄 요청" /> | <img src="./assets/owner-quotes.png" width="100%" alt="요청한 견적 현황" /> |

### 팟트너 — 받은 요청 및 견적 관리

활동 지역에 해당하는 일반 돌봄 요청과
직접 전달된 지정 돌봄 요청을 확인하고 견적을 제안할 수 있습니다.
제출한 견적과 확정·반려·만료 등의 이력을 관리합니다.

|                                받은 요청                                |                               보낸 견적                               |
| :---------------------------------------------------------------------: | :-------------------------------------------------------------------: |
| <img src="./assets/sitter-requests.png" width="100%" alt="받은 요청" /> | <img src="./assets/sitter-quotes.png" width="100%" alt="보낸 견적" /> |

### 프로필 및 리뷰

팟트너는 자신의 프로필, 제공 서비스, 활동 지역을 관리할 수 있습니다.
팟오너가 돌봄 완료 후 작성한 리뷰는 팟트너의 평점과 리뷰 통계에 반영됩니다.

|                             팟트너 마이페이지                             |                                 리뷰 및 별점 통계                                 |
| :-----------------------------------------------------------------------: | :-------------------------------------------------------------------------------: |
| <img src="./assets/sitter-my.png" width="100%" alt="팟트너 마이페이지" /> | <img src="./assets/sitter-my-reviews.png" width="100%" alt="리뷰 및 별점 통계" /> |

### 실시간 알림 및 쪽지

견적 도착, 지정 요청, 견적 확정, 돌봄 일정 등
주요 서비스 상태의 변화를 알림으로 제공합니다.

팟오너가 견적을 받은 팟트너에게 쪽지를 보내 대화를 시작할 수 있으며,
이후 양방향으로 메시지를 주고받을 수 있습니다.

SSE를 활용하여 접속 중인 사용자의 알림과 쪽지,
관련 서비스 데이터를 실시간으로 갱신합니다.

|                               실시간 알림                               |                            실시간 쪽지                             |
| :---------------------------------------------------------------------: | :----------------------------------------------------------------: |
| <img src="./assets/notifications.png" width="100%" alt="실시간 알림" /> | <img src="./assets/messages.png" width="100%" alt="실시간 쪽지" /> |

### 인증 및 계정 관리

- 팟오너·팟트너 역할별 회원가입 및 로그인
- 카카오·구글 소셜 로그인 및 계정 연동
- 역할별 페이지 및 API 접근 제어
- 개인정보 수정 전 비밀번호 재인증

<br />

## 3. 서비스 이용 흐름

```mermaid
flowchart LR
    A["돌봄 요청 등록"]
    B["일반·지정 견적 요청"]
    C["팟트너 견적 제안"]
    D["팟오너 견적 비교"]
    E["견적 확정"]
    F["방문 돌봄"]
    G["리뷰 작성"]

    A --> B --> C --> D --> E --> F --> G

    classDef owner fill:#E9F4EB,stroke:#6B9975,color:#294A32
    classDef partner fill:#EAF0F8,stroke:#7797BF,color:#304B6C
    classDef common fill:#F5F2E9,stroke:#B8A575,color:#554829

    class A,B,D,G owner
    class C partner
    class E,F common
```

- 팟오너당 활성 돌봄 요청은 최대 1건
- 하나의 돌봄 요청당 일반 견적 최대 5건, 지정 요청 최대 3명
- 받은 견적을 비교하여 하나의 견적 확정
- 돌봄 종료일 익일부터 리뷰 작성 가능

<br />

## 4. 반응형 웹 서비스

데스크톱, 태블릿, 모바일 환경에 대응하는 반응형 UI를 구현했습니다.
화면 크기에 따라 콘텐츠를 재배치하고,
모바일에서는 필터를 바텀시트 형태로 제공합니다.

<div align="center">

<table>
  <tr>
    <th>모바일 팟트너 찾기</th>
    <th>모바일 필터</th>
  </tr>
  <tr>
    <td>
      <img src="./assets/mobile-sitters.png"
           width="240"
           alt="모바일 팟트너 찾기" />
    </td>
    <td>
      <img src="./assets/mobile-filter.png"
           width="240"
           alt="모바일 필터" />
    </td>
  </tr>
</table>

</div>

<br />

## 5. 기술 스택

### Frontend

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![TanStack Query](https://img.shields.io/badge/TanStack_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white)
![Axios](https://img.shields.io/badge/Axios-5A29E4?style=flat-square&logo=axios&logoColor=white)
![React Hook Form](https://img.shields.io/badge/React_Hook_Form-EC5990?style=flat-square&logo=reacthookform&logoColor=white)
![CSS Modules](https://img.shields.io/badge/CSS_Modules-1572B6?style=flat-square)
![GSAP](https://img.shields.io/badge/GSAP-88CE02?style=flat-square&logo=greensock&logoColor=black)

### Backend

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

### Infrastructure & DevOps

![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

| 구분                    | 기술                                       |
| ----------------------- | ------------------------------------------ |
| Application             | Vercel, AWS Elastic Beanstalk              |
| Database                | Amazon RDS (PostgreSQL)                    |
| Storage & CDN           | Amazon S3, Amazon CloudFront               |
| Scheduled Tasks         | AWS Lambda, Amazon EventBridge Scheduler   |
| CI/CD & Migration       | GitHub Actions, CodeBuild, Systems Manager |
| Security & Network      | AWS IAM, OIDC, VPC                         |
| Management & Monitoring | AWS Systems Manager, Amazon CloudWatch     |

### Collaboration & Quality

![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Notion](https://img.shields.io/badge/Notion-000000?style=flat-square&logo=notion&logoColor=white)
![Obsidian](https://img.shields.io/badge/Obsidian-7C3AED?style=flat-square&logo=obsidian&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white)
![Discord](https://img.shields.io/badge/Discord-5865F2?style=flat-square&logo=discord&logoColor=white)
![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=flat-square&logo=eslint&logoColor=white)
![Prettier](https://img.shields.io/badge/Prettier-F7B93E?style=flat-square&logo=prettier&logoColor=black)

<br />

## 6. 시스템 아키텍처

Frontend와 Backend를 독립적으로 관리하는 멀티레포 구조를 채택했습니다.
REST API와 SSE는 Next.js Rewrites를 통한 Same-Origin 프록시를 경유하며,
예약 작업과 이미지 저장을 별도의 AWS 서비스로 구성했습니다.

```mermaid
flowchart TB
    USER["User Browser"]

    subgraph FE["Frontend"]
        VERCEL["Vercel / Next.js"]
        PROXY["Next.js Rewrites"]
        VERCEL --- PROXY
    end

    subgraph AWS["AWS Infrastructure"]
        EB["Elastic Beanstalk<br/>Express REST API / SSE"]
        RDS[("RDS PostgreSQL")]
        SCHEDULER["EventBridge Scheduler"]
        LAMBDA["AWS Lambda"]
        S3[("S3 Profile Images")]
        CDN["CloudFront"]
        ARTIFACT[("S3 Migration Artifacts")]
        BUILD["AWS CodeBuild"]
        SSM["AWS Systems Manager"]

        EB <-->|"Prisma"| RDS

        SCHEDULER --> LAMBDA
        LAMBDA -->|"예약 작업 및 알림 저장"| RDS
        LAMBDA -->|"내부 SSE 전달 요청"| EB

        CDN --> S3

        ARTIFACT --> BUILD
        BUILD -->|"DB Migration"| RDS
    end

    subgraph CICD["CI / CD"]
        GITFE["Frontend Repository"]
        GITBE["Backend Repository"]
        ACTIONS["GitHub Actions"]

        GITBE --> ACTIONS
    end

    USER <-->|"Web Application"| VERCEL
    USER <-->|"REST API / SSE"| PROXY
    PROXY <-->|"HTTPS"| EB

    USER -->|"Presigned URL Upload"| S3
    USER -->|"이미지 조회"| CDN

    GITFE -->|"Deployment"| VERCEL
    ACTIONS -->|"Migration Package"| ARTIFACT
    ACTIONS -->|"Migration 실행"| BUILD
    ACTIONS -->|"운영 Migration 실행"| SSM
    SSM -->|"운영 DB Migration"| RDS
    ACTIONS -->|"검증 및 Migration 성공 후 배포"| EB

    classDef frontend fill:#E9F4EB,stroke:#6B9975,color:#294A32
    classDef aws fill:#FFF3DF,stroke:#D1A254,color:#65491B
    classDef database fill:#EAF0F8,stroke:#7797BF,color:#304B6C
    classDef devops fill:#F0EBF8,stroke:#9B86BA,color:#50416D

    class USER,VERCEL,PROXY frontend
    class EB,SCHEDULER,LAMBDA,CDN,BUILD,SSM aws
    class RDS,S3,ARTIFACT database
    class GITFE,GITBE,ACTIONS devops
```

> 개발 DB와 운영 DB의 마이그레이션 경로를 구분합니다. 개발 DB는 CodeBuild,
> 운영 DB는 Systems Manager를 사용합니다. 개발 자동 배포는 현재 중단되어 있으며
> 운영 배포 실행 여부는 GitHub Actions 설정에 따릅니다.

<br />

## 7. 주요 기술적 성과

### SSE 기반 실시간 데이터 동기화

알림과 쪽지에서 공통 SSE 연결을 재사용하고,
TanStack Query의 캐시 무효화 및 API 재조회를 통해
알림, 쪽지, 견적 관련 화면의 데이터를 갱신하도록 구현했습니다.

토큰 만료 및 연결 중단에 대응하는 인증 복구와 재연결 처리도 적용했습니다.

### 예약 알림 및 만료 처리 자동화

EventBridge Scheduler와 Lambda를 활용하여
사용자 접속 여부와 관계없이 돌봄 요청 만료 및 예약 알림을 처리합니다.

Lambda에서 생성한 알림은 DB에 저장한 후 기존 EB의 SSE 서버로 전달하며,
실시간 전달 실패와 데이터베이스 저장을 분리했습니다.

### 동시성 제어 및 데이터 무결성

PostgreSQL Partial Unique Index, 행 잠금 및 트랜잭션을 활용하여
활성 돌봄 요청의 중복 생성과 동시 견적 제출에 따른 정책 위반을 방지하도록 구현했습니다.

별도의 PostgreSQL 통합 테스트 환경에서 관련 동작을 검증했습니다.

### CI/CD 및 DB 마이그레이션

GitHub Actions, S3, CodeBuild, Elastic Beanstalk를 연동하여
개발 환경의 코드 검증, DB 마이그레이션 및 서버 배포를 구성했으며 자동 배포는 현재 중단했습니다.
운영 환경의 마이그레이션은 Systems Manager를 통해 실행하도록 구성했습니다.

마이그레이션 성공 여부에 따라 후속 배포를 제어하도록 구성했습니다.
운영 서비스는 Elastic IP와 DuckDNS를 사용하며 개발 DB와 운영 DB를 분리합니다.

### 인증 및 사용자 데이터 보호

Next.js Rewrites를 통한 Same-Origin API 통신과
JWT·HttpOnly Cookie 기반 인증을 구현했습니다.

브라우저 탭 간 인증 상태를 동기화하고,
계정 전환 시 기존 사용자 캐시와 SSE 연결을 정리하도록 구성했습니다.

### 프로필 이미지 저장 구조 분리

Presigned URL을 활용한 브라우저 직접 업로드와
비공개 S3 버킷 및 CloudFront를 통한 이미지 제공 구조를 구성했습니다.

애플리케이션 서버와 이미지 저장·전달의 역할을 분리했습니다.

### QA를 통한 사용자 경험 개선

알림 클릭 시 연결 데이터의 최신 상태를 확인하도록 개선하고,
목록 데이터 감소에 따른 페이지네이션 보정,
유효하지 않은 지역 필터 처리 및 오류 대응을 보완했습니다.

<br />

> 상세 구현 및 설계 내용은 각 저장소의 기술 문서를 참고해 주세요.
>
> [Frontend README](https://github.com/fs14-pot-team2/pot-fe#readme) ·
> [Backend README](https://github.com/fs14-pot-team2/pot-be#readme)

<br />

## 8. 협업 및 품질 관리

| 구분              | 적용 방식                                       |
| ----------------- | ----------------------------------------------- |
| 개발 관리         | GitHub Issues, Projects, Milestones             |
| 브랜치 전략       | main / develop / 작업 단위 브랜치               |
| 코드 리뷰         | Pull Request 기반 변경사항 검토 및 Squash Merge |
| 코드 품질         | ESLint, Prettier, TypeScript, Husky, Commitlint |
| 자동화 검증       | GitHub Actions, 백엔드 단위·통합 테스트         |
| 프론트엔드 테스트 | 알림 이동 경로 및 SSE 핵심 로직 테스트          |
| QA                | FE·BE 교차 검증, Requestly 기반 API 오류 모킹   |
| 문서 관리         | Notion 및 Obsidian + GitHub                     |

서비스 정책과 API 계약을 팀원 간 논의하고 문서화했으며,
확정된 정책을 기준으로 기능 구현과 코드 리뷰를 진행했습니다.

통합 QA 과정에서는 사용자 흐름뿐 아니라 접근 권한,
데이터 정합성, 동시 요청, 인증 만료 및 오류 상황을 검증했습니다.

<br />

## 9. 팀원 소개

### Frontend

| 이름   | 역할                            | 주요 담당 영역                                                                                         |
| ------ | ------------------------------- | ------------------------------------------------------------------------------------------------------ |
| 양준원 | 총괄 팀장 / FE / Infrastructure | 팟트너 프로필·마이페이지, 받은 요청 및 견적 관리, FE SSE·알림, AWS 인프라, CI/CD, 배포 및 GitHub 관리  |
| 윤여진 | Frontend 팀장                   | 데이터 모델 및 공통 기반 작업, 팟오너 프로필, 돌봄 요청, 받은 견적 및 확정, 쪽지                       |
| 심주원 | Frontend                        | 랜딩 페이지, 인증 및 소셜 로그인, 팟트너 찾기·상세, 리뷰, 공통 컴포넌트 및 API 클라이언트, 데이터 시딩 |

### Backend

| 이름   | 역할                    | 주요 담당 영역                                                                              |
| ------ | ----------------------- | ------------------------------------------------------------------------------------------- |
| 한유진 | Backend 팀장            | 인증 및 소셜 계정, 프로필, 팟트너 검색·필터, 리뷰 및 통계, 쪽지 API, 공통 인증              |
| 이상경 | Backend / 스크럼 마스터 | 돌봄 요청 및 견적 API, 매칭 및 동시성 처리, 알림·SSE, Lambda 예약 작업 로직, 공통 오류 처리 |

서비스 흐름, 공통 비즈니스 정책 및 데이터 모델 설계는
팀원 모두가 함께 논의하고 결정했습니다.

<br />

## 10. 저장소 및 개발 문서

| 저장소                                                               | 설명                  |
| -------------------------------------------------------------------- | --------------------- |
| [pot-fe](https://github.com/fs14-pot-team2/pot-fe)                   | Next.js 기반 Frontend |
| [pot-be](https://github.com/fs14-pot-team2/pot-be)                   | Express 기반 Backend  |
| [POT-Docs](https://github.com/fs14-pot-team2/POT-Docs)               | 팀 개발 문서 저장소   |
| [GitHub Projects](https://github.com/orgs/fs14-pot-team2/projects/1) | 프로젝트 작업 관리    |

상세 서비스 정책, API 명세, 회의록 및 QA 기록은
팀 공식 Notion과 POT-Docs를 통해 관리했습니다.

<br />

---

<div align="center">

<img src="./assets/logo.svg" width="80" alt="POT Logo" />

**POT — Plant On Trust**

Codeit Full Stack Bootcamp · Advanced Project · Team 2

</div>

# TEST10 | PC 부품 쇼핑몰

![TEST10 배너](img/hero.svg)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-4F46E5?style=flat-square&logo=css&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white) ![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-222222?style=flat-square&logo=github&logoColor=white)

**나만의 PC를 완성하는 첫걸음.**

TEST10은 PC 부품을 소개하고 주문을 접수하는 웹 개발 실습용 쇼핑몰입니다. 별도의 서버나 빌드 도구 없이 GitHub Pages와 Supabase를 사용합니다.

> 실제 결제, 배송 및 상업적 판매는 이루어지지 않습니다. 주문 테스트에는 가상의 이름과 연락처를 사용해 주세요.

## 주요 기능

- 모바일과 PC를 지원하는 반응형 인디고 디자인 (`#4F46E5`)
- Supabase 기반 상품 목록 조회 및 판매 여부 관리
- 상품 담기, 수량 변경, 삭제 및 주문 합계 계산
- 브라우저 LocalStorage를 이용한 장바구니 유지
- 이름과 연락처 입력 및 주문 저장
- 주문 완료 안내 및 중복 클릭 방지
- 자체 제작 SVG·PNG 상품 이미지와 이미지 누락 시 대체 표시

## 기술 스택

| 구분 | 기술 |
| --- | --- |
| 프런트엔드 | HTML5, CSS3, Vanilla JavaScript |
| 데이터베이스 | Supabase (PostgreSQL) |
| API 연결 | supabase-js v2 (CDN) |
| 웹 호스팅 | GitHub Pages |
| 장바구니 | LocalStorage |
| 이미지 | SVG, PNG |

## 프로젝트 구조

```text
.
├── README.md       # 프로젝트 설명 및 배포 안내
├── index.html      # 쇼핑몰 화면, 스타일, 기능
├── schema.sql      # 데이터베이스 초기 설정
└── img/            # 이미지 및 아이콘
    ├── logo.svg
    ├── cart.svg
    ├── hero.svg
    ├── cpu.svg
    ├── gpu.svg
    ├── gpu.png
    ├── ram.svg
    ├── ssd.svg
    ├── ssd.png
    ├── board.svg
    ├── psu.svg
    └── psu.png
```

`schema.sql`은 Supabase에서 실행하는 파일이며 웹 호스팅에 반드시 업로드할 필요는 없습니다. 이미지 경로는 상대 경로를 사용하므로 `img` 폴더 구조를 유지해야 합니다.

## 예시 상품

| 상품 | 가격 |
| --- | ---: |
| AMD Ryzen 7 프로세서 | 389,000원 |
| GeForce RTX 그래픽카드 | 749,000원 |
| DDR5 32GB 메모리 | 139,000원 |
| NVMe 1TB SSD | 99,000원 |
| B650 메인보드 | 219,000원 |
| 750W 골드 파워 | 129,000원 |

상품명과 가격은 실습용 예시이며 이미지는 제조사 공식 제품 사진이 아닌 부품 일러스트입니다.

## 시작하기

1. [Supabase](https://supabase.com/dashboard)에서 새 프로젝트를 생성합니다.
2. SQL Editor에서 `schema.sql` 전체를 붙여 넣고 실행합니다. `products`, `orders` 테이블 및 예시 상품 6개가 생성됩니다. 같은 스키마를 다시 실행해도 기존 예시 상품이 중복 등록되지 않습니다.
3. 프로젝트 URL과 Publishable 공개 키를 확인하고 `index.html` 상단의 두 줄을 수정합니다. 대시보드 버전에 따른 세부 메뉴 위치는 확인 필요입니다.

   ```javascript
   const SUPABASE_URL = 'https://YOUR_PROJECT.supabase.co';
   const SUPABASE_KEY = 'YOUR_PUBLISHABLE_KEY';
   ```

   Publishable 키 또는 기존 anon 공개 키만 사용합니다. Secret 키나 service_role 키를 넣지 않습니다.

4. GitHub 저장소에 `index.html`, `img/`, `README.md`를 업로드하고 변경 사항을 커밋합니다. `schema.sql`도 함께 보관할 수 있습니다.
5. 저장소의 **Settings → Pages**에서 **Deploy from a branch → main → /(root)**를 선택하고 저장합니다. 실제 기본 브랜치가 다르면 해당 브랜치를 선택합니다. 무료 계정은 일반적으로 공개 저장소가 필요하므로 회사 업무용 비공개 저장소를 공개로 전환하지 말고 별도의 실습 저장소를 사용하세요.

   배포 주소 예시: `https://사용자명.github.io/저장소명/`

## 데이터베이스 구조

### products

| 필드 | 자료형 | 설명 |
| --- | --- | --- |
| id | text | 상품 고유 번호 |
| name | text | 상품명 |
| price | integer | 판매 가격(원) |
| description | text | 상품 설명 |
| image_url | text | 이미지 상대 경로 또는 주소 |
| is_active | boolean | 판매 여부 |

### orders

| 필드 | 자료형 | 설명 |
| --- | --- | --- |
| id | uuid | 주문 고유 번호(자동 생성) |
| customer_name | text | 주문자 이름 |
| phone | text | 연락처 |
| items | jsonb | 주문 상품 목록 및 수량 |
| total | integer | 주문 합계(원) |
| created_at | timestamptz | 주문 등록 시각(자동 생성) |

### 공개 API 접근 권한 (RLS)

| 권한 | products | orders |
| --- | --- | --- |
| SELECT | 허용 | 차단 |
| INSERT | 차단 | 허용 |
| UPDATE | 차단 | 차단 |
| DELETE | 차단 | 차단 |

두 테이블 모두 RLS를 적용합니다. 일반 방문자는 상품을 조회하거나 주문을 추가할 수 있으며, 다른 고객의 주문은 조회할 수 없습니다. 주문 등록 후 저장된 행을 다시 읽지 않습니다. 관리자는 Supabase 대시보드에서 주문을 확인할 수 있습니다.

## 상품 및 디자인 수정

| 변경 내용 | 수정 위치 |
| --- | --- |
| 상품명, 가격, 설명 | Supabase → Table Editor → products |
| 상품 이미지 | `img/`에 업로드 후 `image_url` 변경 |
| 판매 중단 | `is_active`를 `false`로 변경 |
| 주문 확인 | Supabase → Table Editor → orders |
| 테마 색상 | `index.html`의 CSS `:root` |
| 로고 및 배너 | `img/logo.svg`, `img/hero.svg` |
| 화면 문구 및 기능 | `index.html`의 한글 주석 참고 |

## 테스트 체크리스트

- [ ] 공개 주소에서 상품 6개, 가격, 이미지가 정상적으로 표시된다.
- [ ] CPU 2개와 메모리 1개를 담으면 917,000원이 표시되고 새로고침 후에도 수량이 유지된다.
- [ ] 가상의 주문자 정보를 입력하여 접수하면 완료 메시지가 나타나고 Supabase `orders`에 주문이 저장된다.

## 보안 및 제한 사항

- 공개 저장소에 비밀 키, DB 비밀번호 또는 실제 고객 개인정보를 올리지 않습니다.
- 비회원 주문 등록을 허용하므로 허위 주문이나 스팸이 발생할 수 있습니다.
- 주문 상품과 합계는 브라우저가 전달하므로 실제 운영에는 서버 측 가격 검증과 주문 남용 방지 기능이 필요합니다.
- 실제 개인정보 수집, 결제 및 배송 기능은 제공하지 않습니다.
- 라이브 Supabase 연결 및 배포 테스트는 프로젝트 설정 후 직접 진행해야 합니다.

## 참고 자료

- [Supabase 공식 문서](https://supabase.com/docs)
- [GitHub Pages 공식 문서](https://docs.github.com/en/pages)

---

**TEST10** · 웹 개발 학습 및 실습용 프로젝트

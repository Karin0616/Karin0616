# Karin0616

사용자가 직접 써보고 계속 찾게 되는 서비스를 만드는 데 관심이 있습니다.

기능 구현에 그치지 않고, 데이터 구조와 운영 도구, 배포 이후의 사용 경험까지 함께 정리해 나가고 있습니다. 현재는 애니메이션·웹툰 취향 기록 서비스 **ALLBLU**를 중심으로 작업하고 있습니다.

## 주요 프로젝트

### [Project ALLBLU](https://github.com/Project-ALLBLU)

애니메이션과 웹툰을 검색하고 감상 상태와 평가를 기록하며, 좋아한 작품을 바탕으로 다른 작품을 추천하는 서비스입니다.

- Next.js와 Supabase 기반 사용자 서비스
- Cloudflare Workers·D1 기반 작품 데이터 API와 작품 관리 도구
- 기존 서비스의 계정과 콘텐츠 데이터 마이그레이션
- 공지, 콘텐츠 숨김·복구, 회원 제재를 위한 별도 어드민
- Vercel과 GitHub Actions를 이용한 빌드·배포 운영

[서비스 보기](https://project-allblu.vercel.app) · [조직 보기](https://github.com/Project-ALLBLU)

### Webtoon Management System — Toondra

보고 있는 웹툰의 회차, 연재 일정, 휴재 상태와 감상 비용을 관리하는 개인용 웹 애플리케이션입니다. 반복적으로 확인하던 정보를 한 화면에서 정리하는 데서 시작했습니다.

- Next.js · TypeScript · PostgreSQL · Prisma
- Docker Compose 기반 로컬 실행 환경
- 연재 일정, 회차 기록, 휴재 예외와 소비 통계 관리

현재 저장소는 개인 개발 단계로 비공개 운영 중입니다.

## 작업 방식

- 필요한 기능의 이유와 완료 기준을 먼저 정리합니다.
- 데이터 변경은 되돌릴 수 있는 마이그레이션과 검증을 함께 준비합니다.
- 사용자 화면과 운영 화면을 분리하되 같은 정책을 바라보도록 설계합니다.
- 배포 이후의 성능, 오류, 관리 흐름까지 제품의 일부로 생각합니다.

## 주로 사용하는 기술

`TypeScript` · `Next.js` · `React` · `Supabase` · `PostgreSQL` · `Cloudflare Workers` · `D1` · `Vercel`

---

지금은 ALLBLU를 실제로 운영하며 제품과 개발 기반을 함께 개선하고 있습니다.

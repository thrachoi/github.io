# 48LH Liquid Handler Dashboard

## 개요

이 웹사이트는 48LH Liquid Handler 양산 장비별 실험 결과, Pass/Fail 판정, Kit 정보, SW/FW version, 오류사항, 특이사항을 관리하기 위한 내부 공유용 dashboard 예시다.

## 주요 기능

* 월간 Calendar Dashboard
* 날짜별 실험 건수 확인
* 날짜별 PASS/FAIL/WARNING 현황 확인
* 날짜 클릭 시 해당 날짜 실험 목록 확인
* Calendar에서 장비 상세 정보로 이동 가능
* 장비별 실험 결과 등록
* 장비별 Pass/Fail 상태 확인
* 추출키트/진단키트 제품번호 및 Lot 관리
* SW/FW version 관리
* 검색 및 필터
* JSON import/export
* CSV export
* localStorage 기반 데이터 저장
* GitHub Pages 배포 가능

## 파일 구성

```txt
48lh-dashboard/
  index.html
  README.md
```

## 실행 방법

브라우저에서 `index.html` 파일을 직접 열면 된다.

Dashboard 화면의 Calendar에서 날짜를 클릭하면 해당 날짜에 진행한 실험 결과 목록을 확인할 수 있다.
Fail 또는 Warning이 있는 날짜는 색상으로 강조되어 이상 결과를 빠르게 확인할 수 있다.

## GitHub Pages 배포 방법

1. GitHub에서 repository 생성
2. `index.html`과 `README.md` 업로드
3. Repository Settings → Pages 이동
4. Source를 Deploy from a branch로 선택
5. Branch를 main, folder를 `/root`로 선택
6. Save 클릭
7. 생성된 GitHub Pages URL 접속

## 담당자 관리

현재 dashboard에서 실험 결과 담당자는 다음 두 명 중 하나만 선택할 수 있습니다.

- 최슬아
- 맹효진

담당자는 자유 입력이 아니라 select box 방식으로 선택합니다.

현재 버전은 별도 로그인 기능이 없는 static dashboard입니다.
담당자 선택값은 최슬아, 맹효진 두 명으로 제한되어 있지만, 실제 사용자 인증 기능은 포함되어 있지 않습니다.
실제 운영 환경에서 사용자별 권한 관리가 필요하면 login, database, audit trail 기능을 추가해야 합니다.

## 결과 수정 방식

장비 목록, Calendar 날짜별 실험 목록, 장비 상세 화면에서 기존 실험 결과를 바로 수정할 수 있습니다.

수정 저장 시 dashboard, calendar, chart, table이 즉시 갱신됩니다.

## 운영상 주의사항

이 버전은 GitHub Pages에서 동작하는 static dashboard입니다.
localStorage를 사용하므로 데이터는 사용자의 브라우저에 저장됩니다.
여러 사용자가 같은 데이터를 동시에 공유하고 수정하려면 Google Sheets, Supabase, Firebase, 사내 database/API 등 별도 저장소 연동이 필요합니다.

## 주의사항

* 이 프로젝트는 sample data 기반이다.
* 실제 회사 내부 데이터, 장비 serial, kit lot, 실험 결과를 public repository에 업로드하지 말 것.
* 여러 사용자가 동시에 데이터를 입력해야 하는 운영 환경에서는 localStorage가 아닌 database 또는 사내 system 연동이 필요하다.
* 승인 이력, 수정 이력, 사용자 권한 관리가 필요한 경우 backend와 login 기능을 추가해야 한다.

## 향후 개선 아이디어

* Google Sheets 연동
* 사내 database 연동
* 사용자 login 기능
* 장비별 변경 이력 audit trail
* 시험 항목별 자동 판정 logic
* PDF report export
* 담당자별 권한 관리

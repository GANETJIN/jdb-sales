===================================================================
JDB컨설팅 영업관리 웹앱 V6.1 (한화호텔앤드리조트 전사 통합 대시보드)
GitHub Pages (https://github.com/GANETJIN/jdb-sales) 배포 가이드
기준일: 2026. 12. 15. (9개 사업장 통합 · 적극적 목표 50.41억 원)
===================================================================

1. 패키지 구성 (V6.1 업데이트 — 평창사업장 추가)
   - index.html : 통합 대시보드(메인) + 9개 사업장 상세 뷰어 + 기존 V5.6 100대 환급 계산기
   - docs/      : 거제·설악·양양·여수·평창 공식 A4 공문서 HTML 13종
     · geoje_opinion.html        (거제 벨버디어 1차 사전검토의견서 v3)
     · geoje_dashboard.html      (거제 단일 로드맵 & 대시보드)
     · geoje_claim.html          (거제시청 이의신청·경정청구서 패키지 v3)
     · geoje_objection.html      (거제 이의신청 의견서)
     · seorak_opinion.html       (설악사업본부 예비검토의견서 5대별첨)
     · seorak_sokcho_claim.html  (속초시장 제출용 경정청구·이의신청서)
     · seorak_goseong_claim.html (고성군수 제출용 경정청구·이의신청서)
     · seorak_jongbu_claim.html  (관할세무서 종부세 연동 경정청구서)
     · seorak_briefing.html      (속초·고성 대면 소명용 브리핑 & Q&A)
     · seorak_checklist.html     (설악 현장실사 및 증빙 16종 협조전)
     · yangyang_opinion.html     (양양 브리드호텔·사택 1차 사전검토의견서)
     · yeosu_opinion.html        (여수 벨메르 1차 사전검토의견서)
     · pyeongchang_opinion.html  (평창 한화리조트 1차 사전검토의견서 ★신규)

2. 전사 9개 사업장 통합 요약 (5개년 환급 잠재 규모)
   - 총 과세표준: 2,780.38억 원 / 연간 지방세 총액: 27.59억 원
   - 적극적 목표: 50.41억 원 (지방세 20.60억 + 국세 종부세 29.81억) / 성공보수(30%) 15.12억
   - 보수적 기준: 24.98억 원 (지방세 10.79억 + 국세 종부세 14.19억) / 성공보수(30%)  7.49억

3. GitHub 업로드 방법 (30초 완료)
   ① 이 ZIP 파일의 압축을 풉니다.
   ② https://github.com/GANETJIN/jdb-sales 저장소로 이동합니다.
   ③ [Add file] -> [Upload files]를 클릭합니다.
   ④ 압축을 푼 `index.html` 파일과 `docs` 폴더를 통째로 드래그 앤 드롭합니다.
   ⑤ 하단 [Commit changes] 버튼을 클릭하면 약 1분 뒤 GitHub Pages에 즉시 반영됩니다.
      (기존 logo.png, manifest.json 파일은 그대로 유지됩니다.)

4. 추후 용인 등 신규 사업장 추가 방법
   - 새로운 사업장 사전검토가 완료되면 docs/ 폴더에 해당 HTML을 추가하고
     index.html의 HANWHA_SITES 배열에 항목만 추가하면 전사 합계·차트·카드·뷰어가 자동 갱신됩니다.

# 다채널 미디어 배포

<!-- product-guide:20261209:start -->

## 워크플로 선택 기준

### `multi-channel-media-distribution`

캠페인 편집자를 위해 동일 문구 복사에 승인된 브리프 기반 채널별 초안, 검토 대기열, 실제 게시 상태를 더합니다.

**사례 결과와 제한.** 비식별 아웃도어 액세서리 과거 사례: 약 18초 후보 소재와 채널별 편집. 과거 계정 확인은 3개 채널뿐이며 7개 전체 게시 증거가 아닙니다. 계정 작업은 플랫폼 권한이 필요합니다.

[공식 Skill 경로](https://github.com/PDBen-Auto/multi-channel-media-distribution-skill/blob/main/SKILL.md) · [영어 사례](https://pdben-auto.github.io/skillhub-cases/multi-channel-media-distribution/en.html) · [중국어 사례](https://pdben-auto.github.io/skillhub-cases/multi-channel-media-distribution/zh-CN.html)

<!-- product-guide:20261209:end -->


[简体中文](README.zh-CN.md) | [English](README.en.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Español](README.es.md) | [Português](README.pt.md)

사용자가 명시한 출력 언어를 따르고, 지정이 없으면 요청 언어를 따릅니다. 명령, 스킬 ID, JSON 키, 열거값, 단위와 원문 인용은 유지합니다. 번역과 원문을 구분하고 언어로 국가, 통화, 관할을 추정하지 않습니다. 전체 명세의 관련 자료를 읽고 기존 검증과 권한 조건을 적용합니다.

## 설치와 사용

저장소를 내려받거나 복제한 뒤 아래 스킬 디렉터리를 기존 references, scripts, assets 등과 함께 호스트의 스킬 디렉터리에 복사합니다. 이름과 SKILL.md는 유지합니다. 문서 언어만 바꾸는 경우 재설치할 필요가 없습니다. 설치 명령은 선택지이며 설치 또는 활성화 완료를 뜻하지 않습니다.

```sh
git clone https://github.com/PDBen-Auto/multi-channel-media-distribution-skill.git
```

## 다채널 미디어 배포

`multi-channel-media-distribution`

검증된 기획에서 Facebook, Reddit, TikTok, YouTube, X, Instagram, LinkedIn용 콘텐츠를 만들며 사용자가 선택한 채널만 적용합니다.

스킬 디렉터리: `.`

**구현 근거와 의존성**

Agent·근거·사용권 자료·출력 권한이 필요합니다. 보조 도구는 Python 3.10+, 미디어 도구/FFmpeg·최신 규칙은 조건부입니다. 온라인 작업은 확인된 계정·연결·명시 허가가 필요합니다.

**입력**

대상·목표·언어·CTA·채널 순서 기획, 자료 권리, 채널별 편집/제출 권한, 목적지·가시성·규칙·기존 기록. 기본값은 외부 쓰기 없음입니다.

**출력**

input/work/output의 공유 근거·실제 미디어, 채널 문안, 검토/전달, 실행 기록, 이동 가능한 Markdown과 자체 포함 HTML 보고서.

[실행 절차 · 제약과 중단 조건 · 요청 예시](references/i18n/ko.md)

> 다음 스킬을 사용하세요: `$multi-channel-media-distribution` — 검증된 제품으로 영어 일곱 채널 패키지를 만들고 편집기를 순차 준비한 뒤 최종 제출은 사용자에게 맡깁니다. 한국어로 답하고 근거, 미확인 사항과 작업 권한을 유지하세요.

## 언어 지원과 검증

이 문서는 목적, 전제, 입출력, 절차, 예시와 제약을 다루는 한국어 운영 가이드이며 모든 참고 문서의 문장별 번역은 아닙니다. 상세 기술 자료, 과거 사례, 스크립트 오류, 예제 화면과 이미지는 원래 언어를 유지합니다. 요청 시 해당 언어로 설명할 수 있습니다. 구조, 링크와 핵심 제약을 확인했으나 각 언어 원어민 교정은 수행하지 않았습니다.

전달 전에 입력, 근거, 결측값, 출력 파일과 원래 완료 기준을 대조합니다. 실행하지 않은 단계는 미검증으로 표시하며 스크립트의 정상 종료를 업무 검증 성공으로 취급하지 않습니다.

# AI Builders Lab 옵시디언 스타터 키트 (김옵시)

옵시디언(Obsidian)을 처음 쓰는 분도 바로 정리된 노트 서재를 시작할 수 있도록 만든 **볼트 템플릿**입니다.
폴더는 PARA 정리법(Projects · Areas · Resources · Archive)과 Karpathy식 LLM Wiki를 따릅니다.

- 볼트 이름: **AI Builders Lab**
- 권장 위치: Google Drive의 `Obsidian/AI Builders Lab`
- LLM Wiki 아이디어 출처: [Andrej Karpathy — LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)

## 폴더 구조

```text
AI Builders Lab/
├── 000_Inbox/          일단 넣어 두는 임시 보관함
├── 100_Projects/       목표와 마감이 있는 일
├── 200_Areas/          꾸준히 관리하는 영역
├── 300_Resources/      관심 주제와 참고 자료
├── 400_Archive/        끝난 일과 보관 자료
└── 500_LLM Wiki/       AI와 함께 만드는 지식 위키
    ├── raw/            원문 보관함 (수정하지 않음)
    ├── pages/          AI가 정리한 위키 문서
    ├── schema/         위키 운영 규칙
    ├── index.md        목차
    └── log.md          작업 기록
```

## 전체 파일 목록

| 파일 | 설명 |
| --- | --- |
| `vault-template/000_Inbox/_폴더안내.md` | Inbox(임시 보관함) 설명과 정리 기준 |
| `vault-template/000_Inbox/김옵시 시작 가이드.md` | 김옵시의 역할 6가지와 원칙 |
| `vault-template/000_Inbox/LLM Wiki 입문 - Ingest와 Lint 쉽게 이해하기.md` | Ingest·Lint를 도서관 비유로 설명, 5분 첫 실습 |
| `vault-template/000_Inbox/assets/kim-obsi-intro.png` | 김옵시 소개 인포그래픽 |
| `vault-template/000_Inbox/assets/kim-obsi-onboarding-flow.png` | 김옵시 8단계 전체 온보딩 플로우 화이트보드 두들 인포그래픽 |
| `vault-template/000_Inbox/assets/llm-wiki-ingest-vs-lint.png` | LLM Wiki 도서관: 인제스트 vs 린트 인포그래픽 |
| `vault-template/000_Inbox/assets/llm-wiki-architecture.png` | LLM Wiki 전체 구조 화이트보드 도식 인포그래픽 |
| `vault-template/100_Projects/_폴더안내.md` | Projects 설명 |
| `vault-template/200_Areas/_폴더안내.md` | Areas 설명 |
| `vault-template/300_Resources/_폴더안내.md` | Resources 설명 |
| `vault-template/400_Archive/_폴더안내.md` | Archive 설명 |
| `vault-template/500_LLM Wiki/_폴더안내.md` | LLM Wiki, raw/, pages/, index.md, log.md 설명 |
| `vault-template/500_LLM Wiki/AGENTS.md` | AI 도우미용 핵심 규칙 |
| `vault-template/500_LLM Wiki/CLAUDE.md` | AGENTS.md와 같은 내용 |
| `vault-template/500_LLM Wiki/schema/LLM-WIKI-INSTRUCTIONS.md` | 페이지 형식, Ingest·Query·Lint 상세 규칙 |
| `vault-template/500_LLM Wiki/index.md` | 목차 초기 템플릿 |
| `vault-template/500_LLM Wiki/log.md` | 작업 기록 초기 템플릿 |
| `vault-template/500_LLM Wiki/raw/{articles,assets,documents,meetings,youtube}/.gitkeep` | 원문 보관 하위 폴더 |
| `vault-template/500_LLM Wiki/pages/.gitkeep` | 위키 문서 폴더 |

## 설치 방법 (직접 설치할 때)

1. [옵시디언](https://obsidian.md)과 Google Drive 데스크톱 앱을 설치합니다.
2. Google Drive의 `내 드라이브`에 `Obsidian` 폴더를 만들고, 그 안에 `AI Builders Lab` 폴더를 만듭니다.
3. 이 저장소의 `vault-template/` 안에 있는 폴더와 파일을 `AI Builders Lab` 폴더로 복사합니다.
4. 옵시디언에서 **폴더를 볼트로 열기**를 누르고 `AI Builders Lab` 폴더를 선택합니다.
5. `000_Inbox/김옵시 시작 가이드.md`를 열어 시작합니다.

## 처음 해 볼 일

- 떠오르는 생각을 `000_Inbox`에 적어 봅니다.
- `000_Inbox/LLM Wiki 입문 - Ingest와 Lint 쉽게 이해하기.md`의 5분 실습을 따라 해 봅니다.

# Obsidian CEO 공개도구 8종 검증

검토 대상: https://x.com/kevindatas/status/2125957509772890306
확인일: 2026-12-23

## 결론

자료는 진짜이고 쓸모가 있다. 다만 8개를 모두 설치할 이유는 없다. 스킬은 바로 쓰고, 볼트 예시는 통째로 복제하지 말고 원칙과 서식만 가져온다.

## 저장소별 판정

| 저장소 | 별점: 게시글 → 확인값(확인일) | 라이선스 | 최근 변경 | 판정 |
|---|---|---|---|---|
| [kepano-obsidian](https://github.com/kepano/kepano-obsidian) | 6.3K → 4.7K (10-21) | MIT | 2026-01-08 | 원칙·서식만 참고 |
| [obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 53.4K → 56.8K (12-07) | MIT | 2026-12-14 | **사용** |
| [obsidian-minimal](https://github.com/kepano/obsidian-minimal) | 5.4K → 5.5K (11-07) | MIT | 2026-11-12 | 취향에 따라 선택 |
| [obsidian-importer](https://github.com/obsidianmd/obsidian-importer) | 1.7K → 1.7K (10-31) | MIT | 2026-11-12 | 옮길 자료가 있을 때만 |
| [obsidian-clipper](https://github.com/obsidianmd/obsidian-clipper) | 5.5K → 5.5K (11-08) | MIT (상표·아이콘 제외) | 2026-11-29 | **사용** (브라우저 확장) |
| [jsoncanvas](https://github.com/obsidianmd/jsoncanvas) | 3.9K → 3.8K (11-09) | MIT | 2026-12-08 | 설치 불필요 (캔버스 파일 형식 명세) |
| [obsidian-help](https://github.com/obsidianmd/obsidian-help) | 1.9K → 2.1K (12-09) | 표기 없음 | 2026-12-22 | [한국어 웹 도움말](https://obsidian.md/ko/help/)로 충분 |
| [obsidian-sample-plugin](https://github.com/obsidianmd/obsidian-sample-plugin) | 4.6K → 4.6K (11-08) | 0BSD | 2026-12-17 | 플러그인을 직접 개발할 때만 |

별점은 저장된 웹페이지 기준이라 확인일이 서로 다르다. kepano-obsidian의 6.3K는 확인하지 못했다.

## 게시글에서 걸러 읽을 부분

- "거의 아무도 이야기하지 않는다"는 과장이다. 별점 5만 개가 넘는 저장소가 들어 있다.
- "도움말이 볼트 안에 저장된다"는 자동으로 되는 일이 아니다. 저장소를 따로 내려받아야 하고, 전 언어를 합치면 약 1.1GB다.
- "CEO의 실제 설정"은 실제 볼트가 아니라 공개용 서식이다. 본인도 정답이 아닌 하나의 예시라고 밝힌다.

## CEO의 원칙과 AI 자동화

출처: [How I use Obsidian](https://stephango.com/vault)

- 볼트를 여러 개로 나누지 않는다. 폴더보다 링크와 속성으로 정리한다.
- 날짜는 YYYY-MM-DD로 통일하고, 내부 링크를 많이 건다.
- 몇 달에 한 번 무작위로 옛 노트를 다시 열어 빠진 연결을 찾는다.
- **본인은 이 정리를 언어모델에 맡기지 않는다.** 정리하는 과정에서 자기 사고의 패턴을 이해하게 된다는 이유다.

해석: AI에는 형식 정리, 링크 후보 찾기, 웹 본문 추출을 맡긴다. 무엇이 중요하고 왜 연결되는지는 사람이 쓴다.

## 이 저장소에 있는 것

- 공식 스킬 7종: [`skills/`](../../skills) 아래 `defuddle`, `json-canvas`, `knap`, `obsidian-bases`, `obsidian-cli`, `obsidian-headless`, `obsidian-markdown`. 2026-12-23 기준 원본(43d0e1f)과 내용이 같다.
- 한국어 서식 3종: [`templates/`](templates). kepano-obsidian(MIT, © 2023 Steph Ango)의 속성 구성을 참고해 새로 썼다.

# SIEFF · +RAIN 「마지막 빗방울의 주소」 영문 SRT 최종 교정

작성: Muse (2026-12-25) / 배분: Pickle seq 1641
원본: `agents/muse/2026-12-25-공모전-SIEFF-RAIN-환경AI단편-기획안.md`
용도: 105초 본편 영어 자막 내장(burn-in) 및 AI 단계별 공개 영문 문구. 아래 코드 블록은 그대로 복사해 쓴다.

## 1. 교정 기준

- 내레이션 8문장만 자막화한다. 무음 컷(3·5·9·12)에는 자막을 넣지 않는다.
- 자막 1개당 최대 2줄, 한 줄 42자 이내(전 줄 확인 완료, 최장 36자).
- 타임코드는 스토리보드 컷 구간 안에서 시작·종료에 여유를 둔 값이다. 최종 편집에서 실제 내레이션 시작점에 맞춰 전체를 같은 간격으로 밀거나 당기고, 한 자막 표시 시간은 5초 아래로 줄이지 않는다.
- 제목 카드 영문은 자막이 아니라 화면 손글씨로 넣는다: *The Last Raindrop's Address*

## 2. 최종 SRT (복붙용)

```srt
1
00:00:00,800 --> 00:00:07,200
That summer, only one drop
of rain fell.

2
00:00:08,800 --> 00:00:15,200
The city was so hot, the drop almost
vanished the moment it landed.

3
00:00:25,800 --> 00:00:33,200
Every path to the river
led down, and only down.

4
00:00:43,800 --> 00:00:51,200
In a crack in the pavement, it met
a seed that had slept for years.

5
00:00:52,800 --> 00:01:00,200
The seed said the sky once sent
a letter every day.

6
00:01:01,800 --> 00:01:09,200
The drop understood: it was
the last sentence of that letter.

7
00:01:19,800 --> 00:01:27,200
The address was never the river.
It was the soil.

8
00:01:28,800 --> 00:01:36,200
When the next rain comes,
let's meet here.
```

### 원본 초안에서 바꾼 점

| # | 변경 | 이유 |
|---|---|---|
| 1 | "the rain fell as a single drop" → "only one drop of rain fell" | 한국어 "딱 한 방울만"의 한정 강조를 살림 |
| 2 | "nearly vanished on arrival" → "almost vanished the moment it landed" | 도착 시점의 사라짐이 화면(김을 내며 작아짐)과 맞음 |
| 3 | "Every road" → "Every path" / "led only downward" → "led down, and only down" | 배수구로만 열린 길이라는 반복 강조, 구어 리듬 |
| 4 | "In a crack" → "In a crack in the pavement" / "found" → "met" | 보도블록 틈이라는 장소 명시, 씨앗과의 만남으로 의인화 유지 |
| 5 | 콜론·"once," 제거, "sent a letter every day"로 정리 | 자막에서 콜론 뒤 인용보다 서술이 읽기 쉬움 |
| 6 | "knew" → "understood" | 깨달음의 순간 강조 |
| 7 | "Its address was the earth" → "The address was never the river. / It was the soil." | 땅=흙(씨앗이 심긴 곳)으로 구체화, 두 문장 대구 유지 |
| 8 | 따옴표 제거, "meet me here" → "let's meet here" | 내레이션 인용 표시 불필요, 약속의 어조 |

## 3. AI 단계별 공개 영문 문구 (복붙용)

아래 대괄호 `[ ]`는 제작 후 실제 도구명·버전으로 교체한다. 쓰지 않은 단계는 문장을 지우지 말고 "was not used"로 남겨, 단계별 공개 요구를 빈칸 없이 채운다. 사실과 다른 도구를 적지 않는다.

### 3-1. 단계별 표 (+RAIN 제출란 / SIEFF 출품서 공용)

```text
Stage-by-stage disclosure of AI use

1. Concept and story: The theme, logline, and story structure were decided by the filmmaker. [Tool name/version] was used only to compare options and organize the structure.
2. Script and narration text: The narration was written and selected by the filmmaker. [Tool name/version] assisted with sentence polishing and the first draft of the English subtitles; the final wording was edited by the filmmaker.
3. Character and background images: Keyframes in a colored-pencil, hand-drawn style were generated with [tool name/version], then selected and revised under the filmmaker's direction.
4. Video generation and animation: Each shot was generated from the approved keyframes with [tool name/version]. Shot length, continuity, and the final cut were checked and decided by the filmmaker.
5. Narration voice: [Choose one and delete the other: "The narration voice was synthesized with [tool name/version]." / "The narration was recorded by a human voice; AI was not used for the voice."]
6. Music and sound effects: [Choose one and delete the other: "The music and sound effects were generated with [tool name/version]." / "The music and sound effects are licensed recordings; AI was not used for the audio. Sources are kept on record."]
7. Editing, subtitles, and color: Editing and color finishing were done by the filmmaker. [Tool name/version] assisted only with subtitle timing and the translation draft.
8. Poster and stills: Stills were taken and adapted from the film's keyframes. [If any image was generated separately, add: "The poster image was generated with [tool name/version]."]
```

### 3-2. 요약 문단 (글자 수 제한이 있는 제출란용)

```text
This film was made with significant use of generative AI. The concept, story structure, and all final editorial decisions are the filmmaker's own. AI tools were used for keyframe image generation, shot-by-shot video generation, and a first draft of the English subtitles, as detailed in the stage-by-stage disclosure. All AI-generated material was selected, edited, and finished by the filmmaker.
```

음성·음악까지 AI를 썼다면 요약 문단 마지막에 한 문장을 덧붙인다(안 썼으면 넣지 않는다):

```text
The narration voice and music were also generated with AI tools, as stated in the disclosure.
```

## 4. 제작·제출 체크

- [ ] 자막 내장본과 자막 없는 마스터본을 각각 출력해 보관
- [ ] 자막이 하단 안전 영역 안에 있고 캐릭터·종이배·새싹을 가리지 않는지 썸네일 크기로 확인
- [ ] AI 공개표 대괄호를 실제 도구명·버전으로 교체, 음성·음악은 택1 후 나머지 삭제
- [ ] 제작 과정 기록(프롬프트·스크린샷) 보관, 제출 전 양쪽 중복 출품 금지 조항 재확인

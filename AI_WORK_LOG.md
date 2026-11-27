# AI Work Log

## 2026-10-07 / EP.18 — 사다리를 한 칸씩

### Purpose

- 기존 마인크래프트 비유 시리즈의 시즌 피날레 영상을 제작한다.

### User Request

- 제공한 EP.18 시나리오로 영상을 제작. 기존 더빙 배역과 자막 아래 용어 설명, 요약 후 Quick Check 형식을 유지.
- 사용자가 제작 도구 Remotion, ElevenLabs TTS·음성 인식 검증, FFmpeg의 설명을 요청하여 현재 제작 흐름에 맞춰 설명했다. 이해 확인은 아직 받지 않았으므로 상태는 ❓ 유지.

### Work AI Actually Performed

1. 지식 저장소 실제 위치를 심볼릭 링크로 확인했다. `TECH_KNOWLEDGE.md`, `WORKFLOW_KNOWLEDGE.md`의 미커밋 변경이 있어 pull하지 않고 현재 파일을 읽었다. 기존 변경은 보존했다.
2. EP.17 제작 코드와 EP.16 이미지·효과음을 확인하여 새 에피소드 폴더에 필요한 자산만 재사용했다. 새 이미지 생성은 하지 않았다.
3. Microsoft 공식 문서로 연결 오류·WSL 설명을 확인하고, 오류는 원인 확정이 아닌 단서라는 설명으로 보정했다. Linux와 macOS 주소 확인 명령을 구분했다.
4. 19장면·40대사 스크립트를 작성하고 Roger/Sarah/Laura로 한국어 TTS를 생성했다. 독립 STT로 각 실제 MP3를 받아 적어 모두 한국어로 인식되는지 확인했다. 불명확한 다섯 문장을 수정·재생성했다.
5. FFmpeg로 문장별 음량을 정리하고 음성 길이에 맞춘 자막·효과음 타임라인을 생성했다. Remotion/React 장면·자막 컴포넌트와 검증 스크립트를 작성했다.
6. 19장면 검수 이미지와 최종 MP4의 장면별 추출 이미지를 검토했다. HTTP 장면에서 옆 스프라이트 일부가 보이는 부분은 클리핑으로 수정한 뒤 최종 렌더링했다.
7. 1080×1920, 30fps, 4분 45.63초 H.264/AAC MP4를 생성했다. 총 프레임 수, 배역, 자막 타이밍, 한국어 인식, 요약 후 퀴즈 배치 검증을 통과했다.
8. 사용자가 요청한 제작 방식 설명을 `production-guide.txt`로 정리했다. Git commit/push는 하지 않았다.

### Technologies / Tools Used

| Technology or Tool | Reason for Use | Where Applied |
|---|---|---|
| React / Remotion / Chrome | 프레임 단위로 캐릭터·도표·자막을 정확히 제어 | `output/network-episode-18/src/`, `render.mjs` |
| ElevenLabs Flash v2.5 | 한국어 지정과 고정 배역 음성 생성 | `generate-voiceover.mjs`, `voiceover-raw/` |
| ElevenLabs Scribe v2 | TTS 입력이 아닌 생성된 오디오를 독립 검수 | `qa/*-transcript.json` |
| FFmpeg / FFprobe | 음량 정리·길이 측정·혼합·압축 | `prepare.mjs`, `mix.mjs`, `verify.py` |
| Python / Pillow | 장면 연락판 이미지와 타임라인·출력 검증 | `verify.py` |

### Commands Run

```text
git -C /Users/baejeonghun/Documents/Codex/knowledge_list rev-parse --is-inside-work-tree
git -C /Users/baejeonghun/Documents/Codex/knowledge_list status --porcelain
node output/network-episode-18/make-script.mjs
stty -echo && node output/network-episode-18/generate-voiceover.mjs
node output/network-episode-18/prepare.mjs
node output/network-episode-18/make-script.mjs && stty -echo && node output/network-episode-18/generate-voiceover.mjs
node output/network-episode-18/prepare.mjs
node output/network-episode-18/render.mjs --stills
/Users/baejeonghun/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/bin/python3 output/network-episode-18/verify.py
node output/network-episode-18/render.mjs
node output/network-episode-18/mix.mjs
/Users/baejeonghun/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/bin/python3 output/network-episode-18/verify.py --final
```

- 생성 중간에 시작한 첫 prepare는 아직 갱신되지 않은 `os-01` 대본을 감지해 중단했다. 음성 생성 완료 후 다시 실행하여 성공했다.
- 자산 복사와 node_modules 심볼릭 링크 생성, 원본·스킬·지식 파일 읽기도 수행했다. 비밀키는 표준 입력으로만 제공했고 소스나 로그에 기록하지 않았다.
- TTS 사용량은 첫 생성 831 + 재생성 116 = 947 크레딧. STT 요청은 별도 사용량이며 금액을 추정하지 않는다.
- 첫 합성 시 번들 FFmpeg에 `alimiter` 필터가 없어 중단했다. 지원되는 `loudnorm`으로 전체 혼합 음량·피크를 정리하도록 수정하고 재실행해 성공했다. 영상 프레임은 재인코딩하지 않고 복사했다.

### Important Settings / Options

| Setting or Option | Value | Reason and Effect |
|---|---|---|
| 영상 | 1080×1920, 30fps | 기존 세로 영상 규격 유지 |
| 음성 | `eleven_flash_v2_5`, `language_code=ko`, speed 0.95 | 한국어 지정·가독성 있는 말속도 |
| 음성 검수 | `scribe_v2`, 언어 강제 지정 없음 | 다른 언어 생성 여부 확인 |
| 음량 | `loudnorm=I=-18:TP=-2:LRA=7` | 대사 음량 차이 감소 |
| 출력 | H.264 / AAC / MP4, faststart | 일반 브라우저 재생·초기 로딩 지원 |
| 장면 길이 | 최소 대사당 7초, 긴 음성은 자동 연장 | 음성 잘림 방지 및 읽기 시간 확보 |

### Files Created or Changed

| File Path | Created or Changed | Description |
|---|---|---|
| `output/network-episode-18/` | Created | 대본, 영상 코드, 재사용 자산, 음성, 자막, 검수 파일 |
| `AI_WORK_LOG.md` | Created | 실제 작업과 판단·검수 기록 |
| 전역 `TECH_KNOWLEDGE.md` | Changed | 진단 단서, Remotion, TTS/STT, FFmpeg 항목을 ❓ 등록 |
| 전역 `WORKFLOW_KNOWLEDGE.md` | Changed | 네트워크 점검·영상 제작 검수 흐름을 ❓ 등록 |

### Technical Decisions AI Made on the User's Behalf

| Decision | Rationale | Directed by User? |
|---|---|---|
| refused/timeout 설명의 단정 제거 | 중간 장비 거부·응답 경로 문제 등도 가능 | 정확성 보정을 AI가 제안 |
| 403·404와 원 서버·프록시 구분 | HTTP 응답이 원 서버 도착을 항상 보장하지 않음 | AI 판단 |
| 사다리는 OSI 계층이 아닌 점검 순서라고 명시 | 7이라는 개수 때문에 계층으로 오해 방지 | AI 판단 |
| 바인딩·방화벽·터널 재현을 단계별 구성 | 한 변수 수정 후 재검증하는 흐름 전달 | 사용자 시나리오 기반 |
| 기존 픽셀 스타일 이미지 재사용 | 에피소드 간 캐릭터·소품 일관성 유지 | 기존 스타일 유지 요청 기반 |
| STT 불일치 다섯 문장 재생성 | 외국어처럼 들리는 발음 재발 방지 | 이전 17편 피드백 기반 |

### Items Requiring a User Knowledge Check

| Item | Question or Explanation Needed | Check Result |
|---|---|---|
| Remotion·React 영상 구성 | 프레임 기반 렌더링과 생성형 영상의 차이 | 설명 제공, 이해 확인 전 |
| TTS·STT | 음성 생성과 독립 받아쓰기 검수의 차이·한계 | 설명 제공, 이해 확인 전 |
| FFmpeg·MP4·H.264/AAC | 컨테이너와 코덱, 음량 정리·합성 역할 | 설명 제공, 이해 확인 전 |
| 진단 단서와 점검 순서 | 오류 하나로 원인을 확정하지 않는 이유 | 이해 확인 전 |

### Related Checklist Items

- TECH: Network troubleshooting evidence and error semantics; Remotion and React frame-based video rendering; ElevenLabs TTS and independent speech recognition; FFmpeg audio normalization and video encoding.
- WORKFLOW: Evidence-based network troubleshooting ladder; Produce and verify a narrated network explainer.

### Fact-check Sources

- https://learn.microsoft.com/en-us/windows/win32/winsock/windows-sockets-error-codes-2
- https://learn.microsoft.com/windows/wsl/networking
- https://www.rfc-editor.org/rfc/rfc9110.html#name-403-forbidden
- https://man7.org/linux/man-pages/man8/ip-address.8.html

### Completion and Verification

- 완료: `output/network-episode-18/episode-18.mp4`, 약 13MB, 285.633초, 8,569프레임.
- 최종 영상에서 추출한 19장면의 연락판을 시각적으로 확인했다. 배역·자막 구간·독립 STT 한국어 판별 40개·코덱·프레임 수 검사 통과.
- 최종 AAC를 다시 디코딩해 40개 대사 구간에 음성이 존재함을 확인했다. 16kHz 모노 검사용 신호의 최대 절댓값 0.799로 클리핑 검사 통과. 번들 FFmpeg의 raw f32le 출력 미지원은 WAV/PCM16 출력으로 수정했다.
- STT 검수는 직접 청취를 대체하는 완전한 발음 보증이 아니며 받아쓰기 오차가 있을 수 있다.
- 현재 작업에는 블로그 새 글 생성이나 Git commit/push를 포함하지 않음.

## 2026-10-07 / EP.18 울타리 이미지 수정

### Purpose / User Request

- 0:33의 단순 도형 울타리를 마인크래프트 울타리 이미지로 교체해 달라는 후속 요청.

### Work AI Actually Performed

- 원래 울타리는 HTML 사각형으로 구현되어 있었다. EP.16의 기존 `logic-assets.png`에서 픽셀 나뭇결 울타리 이미지를 재사용하도록 바꿨다. 새 이미지 생성이나 TTS API 호출은 하지 않았다.
- `FenceAsset.tsx`의 SVG는 그림을 그리는 용도가 아니라 기존 PNG의 나무 실루엣만 표시하는 마스크다. 나무 부분은 불투명하고 울타리 틈 사이로 골렘이 보인다.
- 울타리는 골렘 앞, 다리 높이의 약 절반 크기로 배치했다. 수정 장면 미리보기를 확인한 뒤 0:33~0:47의 420프레임만 Remotion으로 다시 렌더링했다.
- 번들 FFmpeg에 `setpts` 필터가 없어 최초 합성은 실패했다. 앞뒤 영상을 정확한 프레임 길이로 별도 재인코딩하여 이어 붙이는 방식으로 수정했다. 원본은 보존하고 출력은 `episode-18-v2.mp4`로 분리한다.

### Commands Run

```text
cp output/network-episode-16-v3/public/logic-assets.png output/network-episode-18/public/logic-assets.png
cp output/network-episode-16-v3/src/Props.tsx output/network-episode-18/src/FenceAsset.tsx
node output/network-episode-18/revise-fence.mjs --still
node output/network-episode-18/revise-fence.mjs
node output/network-episode-18/revise-fence.mjs --assemble-only
```

### Files and Decisions

- 수정: `src/index.tsx`, `verify.py`. 추가: `src/FenceAsset.tsx`, `public/logic-assets.png`, `revise-fence.mjs`, 수정 구간·미리보기·수정본 MP4.
- 배역, 더빙, 자막, 장면 길이는 변경하지 않는다. 원본 AAC 오디오는 재생성·재압축 없이 복사한다.
- 기존 Remotion/React·FFmpeg 작업의 작은 수정이므로 지식 저장소를 다시 동기화하지 않았다. 새 기술 항목이나 이해 상태 변경은 없다.

### Verification

- `verify.py --final --v2` 실행: 285.63초, 8,569프레임, 1080×1920/30fps, H.264/AAC, 대사 40구간 검사 통과.
- FFprobe의 `-show_packets -show_data_hash sha256`으로 원본과 수정본 AAC 패킷 12,302개의 데이터 해시·PTS·길이가 모두 동일함을 확인했다.
- 최종 인코딩된 시간 초과 장면에서 나뭇결 울타리와 골렘의 앞뒤 관계를 확인했다.

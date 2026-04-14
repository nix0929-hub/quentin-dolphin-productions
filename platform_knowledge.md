---
title: AI Video Platform Prompt Knowledge Base
version: 2.0 (Cinema Studio 3.0 + Kling 3.0 + Seedance 2.0)
updated: 2026-04
---

# AI 영상 플랫폼 프롬프트 지식 베이스

> qd-prompter 에이전트가 최종 프롬프트 검토 시 참고하는 핵심 레퍼런스.
> 모든 최종 프롬프트는 영어로 출력.

---

## 1. HIGGSFIELD CINEMA STUDIO 3.0

### 핵심 철학
- **"Shot First" 워크플로우**: 카메라 바디 → 렌즈 → 초점거리 → 무브먼트 → 프롬프트 순서
- CS 3.0은 "Cinematic Reasoning Engine" 탑재 → 레퍼런스 이미지만으로 서사 의도 파악
- Physics-Aware: 충돌 무게감, 관성, 타이어 마찰, 중력 물리 자동 계산
- 레퍼런스 이미지 최대 9장 (캐릭터 + 로케이션 혼합 가능)
- Native Audio: 사운드 이펙트 + 대사 + 배경음악 동시 생성

### 카메라 바디 선택
| 바디 | 특성 | 최적 장르 |
|------|------|-----------|
| RED V-RAPTOR | 가장 샤프, 고해상도 | Action, Sci-Fi, Commercial |
| ARRI Alexa 35 | 영화적 색재현, 넓은 다이나믹 레인지 | Drama, Noir, Art Film |
| Sony Venice 2 | 자연스러운 피부톤, 부드러운 롤오프 | Romance, Character Drama |
| IMAX | 압도적 스케일, 최대 해상도 | Epic, Blockbuster |
| Panavision DXL2 | 클래식 필름 룩 | Period Drama, Western |

### 렌즈 선택 (핵심)
| 렌즈 | 타입 | 특성 | 추천 용도 |
|------|------|------|-----------|
| Petzval 58mm | Spherical | 소용돌이 보케 + 비네팅 | 초현실적, 빈티지, 드림시퀀스 |
| JC XL Express | Anamorphic | 자연스러운 플레어, 수평 보케 | 현대 시네마, K-pop MV |
| Panavision C Series | Anamorphic | 파란 줄기 플레어, 넓은 시네마 감 | 서사 영화, Epic |
| Master Prime 35mm | Spherical | 클리어 + 샤프 | 다큐, 리얼리즘 |
| Ultra Panavision | Anamorphic | 2.76:1 극단적 와이드 | 서사시, 대형 스케일 |

### 초점거리 치트시트
- **16-24mm**: 광각, 공간감, 액션 추격, 환경 강조
- **35mm**: 표준 시네마, 자연스러운 인물
- **50mm**: 초상화, 인티밋한 대화씬
- **75-85mm**: 얼굴 압축, 드라마틱 클로즈업
- **135mm+**: 배경 압축, 망원 분리, 긴장감

### 장르 프리셋 (CS 3.0 고유)
각 프리셋은 페이싱 / 모션 에너지 / 조명 동작 / 카메라 로직을 통째로 변경:
- **General**: 중립, 유연
- **Action**: 빠른 에너지, 다이나믹 카메라
- **Horror**: 저속, 불안정한 조명, 그림자 강조
- **Comedy**: 밝고 선명한 색감, 표현적 움직임
- **Noir**: 고대비, 측면 조명, 느린 무드
- **Drama**: 절제된 움직임, 인물 중심
- **Epic**: 대형 스케일, 웅장한 카메라 아크

### 스피드 램프 프리셋
`Linear / Auto / Flash In / Flash Out / Slow-mo / Bullet Time / Impact / Ramp Up`

### 카메라 무브먼트 (40+ 옵션, 핵심만)
- Dolly In/Out, Dolly Left/Right
- Crane Up/Down, Overhead Crane
- FPV Drone, Low Angle FPV
- Bullet Time, 360 Orbit
- Dutch Angle Tilt
- Handheld Simulation
- Whip Pan
- Tracking Shot (Low Ground)
- Static + Focus Pull

### 고퀄리티 프롬프트 공식 (바이럴 작품 분석)

#### 공식 1: 캐릭터 앵커 + 액션 + 환경 + 무드
```
[Character reference @name] + [specific action verb] + [environment detail] + [atmospheric mood] + [camera setup]
```

#### 공식 2: $350K 상업 광고 스타일 (고급 합성)
```
[Angle/POV description] + [Character physique/identity] + [Location atmosphere: Gatsby-style mansion lobby / grand twin staircases] + [Lighting: warm golden, slight deep green shadows] + [Camera: shallow DOF / foreground sharp / background blurred]
```

#### 공식 3: 서베일런스/다큐 리얼리즘
```
[DVR dashcam look] / [CCTV fisheye lens distortion] + [cheap wide-angle distortion] + [dust particles / digital noise / compression artifacts] + [period-appropriate aesthetic]
```

#### 공식 4: 감성 씬 (롱테이크 드라마)
```
"The [character] sits at [specific location detail], staring at [object with emotional weight]. The camera dollies in slowly, closing in on [face/hands] as [emotional physical detail]."
```

#### 공식 5: 액션 추격 (로우앵글 트래킹)
```
"A [character descriptor] darts through [specific environment], the camera positioned low and directly behind, following every [movement descriptor]."
```

### 프롬프트 구성 5요소
1. **주체 묘사** — 정체, 체형, 의상, 눈빛
2. **액션/무브먼트 동사** — 구체적 동작
3. **환경/설정** — 시대, 장소, 날씨
4. **보조 시각 요소** — 소품, 빛, 반사, 연기
5. **분위기 명세** — 색감, 톤, 무드

### 레퍼런스 시트 구축법
- 캐릭터: 정면 + 측면 + 후면 + 클로즈업 초상화
- 로케이션: 정면 + 좌/우 앵글 + 리버스 와이드 + 디테일 3장
- 프롬프트: `"Create a professional [character/location] reference sheet based strictly on the uploaded reference image"`

---

## 2. KLING 3.0

### 핵심 아키텍처
- **Omni One**: 멀티샷 네이티브 지원 (단일 생성으로 여러 컷)
- 물리 정확도: 유체, 천 시뮬레이션, 관성 정밀 계산
- 최적 프롬프트 길이: **30-50단어** (초과 시 품질 저하)

### 프롬프트 구조 (Kling 최적화)
```
[Subject] + [Primary Action] + [Environment] + [Camera Movement] + [Style Tag]
```

### Kling 전용 스타일 태그
`cinematic | hyper-realistic | soft bokeh | golden hour | neon noir | slow motion | time-lapse | aerial | underwater | macro`

### Kling 고퀄리티 패턴
- **짧고 명확하게**: "A woman in red walks through rain-soaked Tokyo streets at night, neon reflections, cinematic, shallow depth of field"
- **모션 우선**: 정지 묘사보다 동작 묘사가 품질 향상
- **물리 활용**: "fabric rippling", "water splashing", "hair flowing" → 물리 엔진 트리거
- **멀티샷**: "Scene 1: ... Scene 2: ..." 형식으로 연속 컷 요청 가능

### Kling 피해야 할 것
- 50단어 초과 (품질 저하)
- 과도한 색상 지정 (자동 처리에 맡길 것)
- 여러 복잡한 캐릭터 동시 묘사 (한 번에 1-2인 권장)

---

## 3. SEEDANCE 2.0 (ByteDance, April 2026)

### 핵심 혁신
- **멀티모달 입력**: 텍스트 + 이미지 + 비디오 + 오디오 동시 처리
- **2K 네이티브**: 고해상도 기본 출력
- **오디오 네이티브**: 영상과 오디오 동시 생성
- 일관 캐릭터 유지 강화

### Seedance 5파트 프롬프트 구조
```
[1. Scene Setup] + [2. Character/Subject] + [3. Action/Motion] + [4. Style Reference] + [5. Technical Specs]
```

### 멀티모달 태그 문법
- `@image1` — 이미지 레퍼런스
- `@video1` — 비디오 레퍼런스
- `@audio1` — 오디오 레퍼런스

### Seedance 고퀄리티 패턴
```
@image1 [character description maintaining consistency], [action in environment], 
style: [visual reference], motion: [camera + subject movement], 
audio: @audio1 [sound description], resolution: 2K, duration: [Xs]
```

### 스타일 레퍼런스 태그 (Seedance)
`film grain | vintage | hyperreal | anime | oil painting | watercolor | neon cyberpunk | golden age Hollywood`

---

## 4. 크로스 플랫폼 고급 기법

### 반사 & 왜곡 활용
- 눈동자 반사: "spherically distorted reflection of [scene] within character's pupils, following real optics — curved geometry, correct light falloff, iris distortion"
- 유리/물 반사: "wet asphalt reflection", "window reflection layering foreground figure"

### 조명 명세 레시피
- 황금시간대: "golden hour backlight, rim light on hair, warm amber haze"
- 느와르: "single source side lighting, deep shadows, cigarette smoke diffusion"
- 사이버펑크: "neon sign reflections, rain-soaked surfaces, holographic glow"
- 자연광 드라마: "overcast diffused light, no harsh shadows, muted palette"
- 키아로스쿠로: "chiaroscuro lighting, 80% shadow, 20% highlight, candle source"

### 빈티지 텍스처 레이어
`16mm grain overlay | VHS scan lines | Super 8 warmth | film burn | light leak | halation glow`

### 신우석 시그니처 콤보 (돌고래유괴단 스타일)
```
[Everyday mundane setting] + [surreal/unexpected visual twist] + [handheld or slightly unstable camera] + 
[analog texture: Super 8 or 16mm grain] + [unconventional color grade: desaturated + one pop color] + 
[deliberate awkward timing / intentional imperfection]
```

---

## 5. 플랫폼별 선택 기준

| 목적 | 권장 플랫폼 |
|------|------------|
| 광고/상업 영상 (최고 퀄리티) | Higgsfield CS 3.0 |
| K-pop MV / 뮤직비디오 | Higgsfield + Kling 멀티샷 |
| 인디/실험 영상 | Higgsfield (Petzval 렌즈) |
| 빠른 소셜 콘텐츠 | Kling 3.0 |
| 캐릭터 일관성 스토리 | Seedance 2.0 |
| 오디오-비주얼 통합 | Seedance 2.0 (네이티브 오디오) |
| 물리 액션씬 | Kling 3.0 (Omni One) |

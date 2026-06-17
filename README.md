<div align="center">

# ⚛️ Quantum Mechanics Distilled

### 슈뢰딩거 방정식을 **푸는 것** 과,

$$-\frac{\hbar^2}{2m}\psi'' + V\psi = E\psi \;\;\xrightarrow{\;0 \lt x \lt L,\;\psi(0)=\psi(L)=0\;}\;\; E_n = \frac{n^2\pi^2\hbar^2}{2mL^2}$$

### **왜 세계가 이산적인지** — 갇힌 파동의 경계조건이 어떻게 불연속 에너지를 **강제하는지** 를 유도하는 것은 **다르다.**

<br/>

> *"중첩은 동시에 둘" 이라고 **외우는 것** 과,*
>
> $$|\psi\rangle = \alpha|0\rangle + \beta|1\rangle \quad\text{— 측정 전 에는 0 도 1 도 아닌 무규정}$$
>
> *중첩이 측정 전 무규정이며, 불확정성이 측정의 한계가 아니라 **상태 자체의 성질** 임을 — $[\hat x,\hat p]=i\hbar$ 에서 $\Delta x\,\Delta p\ge\hbar/2$ 를 — 아는 것은 다르다.*
>
> *"측정하면 붕괴한다" 고 **말하는 것** 과,*
>
> $$|\psi\rangle \;\xrightarrow[\text{유니터리·가역}]{\;\text{발전}\;}\; \text{vs} \;\xrightarrow[\text{확률·비가역?}]{\;\text{측정}\;}\; |0\rangle \text{ 또는 } |1\rangle$$
>
> *그 붕괴가 **법칙인지 근사인지** 가 물리학 최대의 미해결 문제임을 아는 것은 다르다.*
>
> *극한 $\hbar\to0$ 를 **취하는 것** 과,*
>
> $$\{q,p\}=1 \;\xrightarrow{\;\hbar\;}\; [\hat q,\hat p]=i\hbar, \qquad S \;\xrightarrow{\;\psi=e^{iS/\hbar}\;}\; \text{슈뢰딩거}, \qquad \text{양자}\xrightarrow{\hbar\to0}\text{고전}$$
>
> *어떤 극한이 양자를 고전으로 **매끄럽게** 잇고(대응원리), 어디서 양자가 더 근본적인 이론으로 남는지를 아는 것은 다르다.*

<br/>

**세계는 왜 이산적인가** — 갇힌 파동의 경계조건이 연속 에너지를 끊어 양자를 강제하고, 직관이 실패하는 바로 그곳(중첩·불확정성·측정)에 양자역학의 진짜 구조가 숨어 있다.

<br/>

**다루는 방법 (고전의 붕괴 → 측정의 미해결순)**

흑체복사 · 광전효과 · 원자 안정성 · 드브로이 물질파 · 이중슬릿 · 힐베르트 공간 · 상태벡터 · 중첩 · 에르미트 연산자 · 브라-켓 · 보른 규칙 · 사영 측정 · 기댓값·분산 · 양립불가능 관측가능량 · 불확정성 원리 · 교환자 대수 · 포아송→교환자 · 대칭과 보존 · 각운동량 $SO(3)/SU(2)$ · 사다리 연산자 · 스핀·슈테른-게를라흐 · 슈뢰딩거 방정식 · 정상상태 · 무한·유한 우물 · 영점 에너지 · 양자 터널링 · WKB · 조화진동자 · 수소 원자 · 슈뢰딩거 vs 하이젠베르크 그림 · 시간 의존/독립 섭동론 · 페르미 황금률 · 레일리-리츠 변분 · 경로적분 · 에렌페스트 정리 · 결맞은 상태 · 대응원리 · 측정 문제

<br/>

**핵심 질문**

> **왜 세계는 이산적인가 — 그리고 중첩·불확정성·측정의 진짜 의미는 무엇인가?** 이 레포는 **"에너지는 양자화된다"** 로 시작하기를 금지합니다. 자유 입자의 연속 에너지가 *경계조건* 으로 끊겨 $E_n\propto n^2$ 이 *강제* 되는 과정을(현의 배음과 같은 구조), 불확정성이 측정 교란이 아니라 교환자 $[\hat x,\hat p]=i\hbar$ 가 낳는 *상태의 성질* 임을, 고전이 포아송→교환자·해밀턴-야코비→슈뢰딩거로 양자에 *이어지는* 다리를, 그리고 붕괴가 법칙인지 근사인지가 *미해결* 임을 — 한 줄씩 유도합니다. 직관이 깨지는 곳에 장론·정보·창발물질로 가는 화살표를 답니다.

<br/>

[![Physis](https://img.shields.io/badge/Physis-L3_양자역학-6366f1?style=flat-square&logo=atom&logoColor=white)](https://github.com/iq-ai-lab)
[![GitHub](https://img.shields.io/badge/GitHub-iq--ai--lab-181717?style=flat-square&logo=github)](https://github.com/iq-ai-lab)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![NumPy](https://img.shields.io/badge/NumPy-1.26-013243?style=flat-square&logo=numpy&logoColor=white)](https://numpy.org/)
[![SciPy](https://img.shields.io/badge/SciPy-1.11-8CAAE6?style=flat-square&logo=scipy&logoColor=white)](https://scipy.org/)
[![QuTiP](https://img.shields.io/badge/QuTiP-4.7-on?style=flat-square)](https://qutip.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-3.8-11557C?style=flat-square)](https://matplotlib.org/)
[![Docs](https://img.shields.io/badge/Docs-38개-6366f1?style=flat-square&logo=readthedocs&logoColor=white)](./README.md)
[![Derivations](https://img.shields.io/badge/유도(□)-153개-success?style=flat-square)](./README.md)
[![Verifications](https://img.shields.io/badge/수치_실험-79개-critical?style=flat-square)](./README.md)
[![Exercises](https://img.shields.io/badge/Exercises-114개-orange?style=flat-square)](./README.md)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square&logo=opensourceinitiative&logoColor=white)](./LICENSE)

<br/>

***Derive, don't accept.***
*From the fewest principles, the widest world.*

</div>

---

## 🎯 이 레포에 대하여

양자역학을 다루는 자료는 대부분 **"슈뢰딩거 방정식을 풀어 에너지를 구한다"** 또는 **"중첩은 동시에 둘"** 에서 멈춥니다. 하지만 *왜* 에너지가 이산인지(갇힌 파동의 경계조건), *왜* 중첩이 "동시에 둘"이 아닌지(측정 전 무규정), 불확정성이 *왜* 측정 한계가 아니라 상태의 성질인지(교환자에서의 유도), 고전이 *어떻게* 양자로 이어지는지(포아송→교환자, $\hbar\to0$) — 이런 "왜" 와 "어떻게" 는 제대로 설명되지 않습니다.

이 레포는 **양자 현상을 제1원리에서 유도** 합니다. 각 결과를 슈뢰딩거 방정식·교환자 대수·경계조건에서 끌어내고, numpy/scipy 수치 고유값과 시간발전으로 그 주장을 눈으로 검증합니다. 그리고 붕괴의 정체가 *미해결* 임을 정직하게 표시하고, 다음 레이어(장론·양자정보·창발물질)로 화살표를 답니다.

| 일반 자료 | 이 레포 |
|----------|---------|
| "에너지는 양자화되어 있다" | **이산성을 유도** — 자유 입자는 연속 에너지. 우물에 가두면 정상파만 허용 → $\lambda_n = 2L/n$ → $E_n \propto n^2$. **양자화 = 갇힌 파동의 경계조건** (현의 배음과 같은 구조, → L1 oscillations) $\square$ |
| "광전효과로 광자가 증명됐다" | **고전이 강제로 무너진 곳** — 흑체 자외선 파탄, 광전효과 문턱진동수, 원자 안정성, 저온 비열. 네 실험이 *각각* 양자를 강제. 플랑크 $E=h\nu$ 의 잠정성(→ L2 흑체) $\square$ |
| "중첩은 동시에 둘이다" | **측정 전 무규정** — $\|\psi\rangle=\alpha\|0\rangle+\beta\|1\rangle$ 은 "0이면서 1"이 아니라 *어느 쪽도 규정되지 않음*. 기저 선택에 따라 중첩 여부가 바뀜. 흔한 오해의 정밀 교정 $\square$ |
| "불확정성은 측정이 교란해서다" | **상태의 성질** — $[\hat x,\hat p]=i\hbar$ + 코시-슈바르츠 → $\Delta x\,\Delta p\ge\hbar/2$. *어떤 상태든, 측정 전에도* 성립. 위치·운동량을 동시에 규정하는 상태가 *존재하지 않음*(푸리에 쌍대성, → L1) $\square$ |
| "측정하면 파동함수가 붕괴한다" | **법칙인가 근사인가 (미해결)** — 유니터리 발전(결정론·가역) vs 측정(확률·비가역). 두 법칙의 충돌이 물리학 최대 미해결. 결잃음이 답의 일부일 수 있음을 표시(→ entanglement-measurement) |
| "각운동량은 $\ell,m$ 으로 양자화" | **대칭이 양자수를 강제** — $[\hat L_i,\hat L_j]=i\hbar\epsilon_{ijk}\hat L_k$ ($SO(3)/SU(2)$). 사다리 연산자 $\hat L_\pm$ 가 사다리를 닫아 $\ell,m$ 을 *강제*. 뇌터의 양자판(→ L0 symmetry) $\square$ |
| "스핀은 작은 자석이다" | **고전 대응 없는 자유도** — 슈테른-게를라흐의 두 점. $SU(2)$ 스피너는 $2\pi$ 회전에 부호 반전, $4\pi$ 에 복귀. 파울리 행렬 $[\sigma_i,\sigma_j]=2i\epsilon_{ijk}\sigma_k$(→ L0 symmetry) $\square$ |
| "슈뢰딩거 방정식은 공준이다" | **어디서 오나** — 해밀턴-야코비 $S$ 에 $\psi=e^{iS/\hbar}$ 를 넣고 $\hbar\to0$ 에서 고전 회복. 포아송 괄호의 양자 승격. 공준이 아니라 *고전의 연장* 으로 동기화(→ L1 classical) $\square$ |
| "터널링은 그냥 일어난다" | **반고전 유도** — 고전 금지 영역에서 $\psi$ 가 지수 감쇠, 투과율 $T\sim e^{-2\int\|p\|dx/\hbar}$ (WKB). 알파붕괴 수명·STM 전류를 예측. **경계**: 전환점에서 WKB 붕괴 → Airy(→ L0 approximation) $\square$ |
| "조화진동자는 용수철이다" | **모든 장론의 빌딩블록** — 사다리 연산자 $\hat a,\hat a^\dagger$, $E_n=(n+\tfrac12)\hbar\omega$, 영점 에너지 $\tfrac12\hbar\omega$. 장을 진동자 모드의 모음으로 — QFT 의 씨앗(→ L1, → QFT) $\square$ |
| 방법 나열 | numpy 로 **1D 슈뢰딩거 고유값**($E_n\propto n^2$, $(n+\tfrac12)\hbar\omega$ 확인) · **스플릿-스텝 시간발전**(파속 분산·터널링) · **$\Delta x\Delta p$ 측정**(가우스가 등호) · **파울리 대수 $[\hat S_x,\hat S_y]=i\hbar\hat S_z$** · **에렌페스트 정리로 고전 궤도 회복** 을 직접 구현해 주장을 눈으로 확인 |

---

## 📌 Physis 레이어 지도 — 선행과 창발

```
                          ┌──────────────── L3 (이 레이어) ────────────────┐
[L1 classical-mechanics]──┤                                                │
   포아송·해밀턴-야코비    │   ⚛️  Quantum Mechanics Distilled              │
[L1 oscillations-waves]───┤   "왜 세계는 이산적인가"                       │
   파동·정규모드·푸리에    │   "중첩·불확정성·측정의 진짜 의미"             │
[L0 symmetry-conservation]┤                                                │
   각운동량·보존량(선행)   └────────────────────────┬───────────────────────┘
[L0 approximation]                                  │  직관이 깨지는 곳 = 새 물리
   섭동·WKB·변분(선행)                              │
        ┌─────────────────────────────────────────┼─────────────────────────────────┐
        ▼                      ▼                   ▼                  ▼                ▼
[L3 entanglement·measure] [L3 quantum-field]  [L3 quantum-info]  [L3 emergent-matter] [L4·L6]
 측정 문제의 본격 전개     조화진동자·경로적분    큐비트·정보로서     다체→창발 입자       천체(축퇴압)·우주
 결잃음으로 고전성 출현    이 장론의 빌딩블록      의 양자             표준모형(대칭·스핀)   인플레 요동·경로적분
```

> ⚠️ **선행 학습**: 이 레포는 **classical-mechanics-distilled**(L1, 포아송 괄호·해밀턴-야코비 — 양자의 선조)와 **oscillations-waves-distilled**(L1, 파동방정식·정규모드·고전 불확정성)를 **필수** 선행으로 둡니다. **symmetry-conservation-distilled**(L0, 각운동량·보존량)과 **approximation-perturbation-distilled**(L0, 섭동·WKB·변분)을 전제하지만 본문은 자족적으로 전개됩니다.

> 🤝 **L3 내부 시너지**: **entanglement-measurement-distilled**(측정 문제의 본격 전개·결잃음), **quantum-field-theory-distilled**(조화진동자·경로적분이 장론의 빌딩블록), **quantum-information-distilled**(큐비트·정보로서의 양자) — 이 레포가 *씨앗* 을 심고 위 셋이 자랍니다.

> 🪜 **창발 (위 레이어가 이 레포를 다시 쓴다)**: Ch4 의 대칭·스핀·각운동량은 **standard-model-distilled**(L3) 의 깊은 형태로, Ch5 의 조화진동자·경로적분은 **quantum-field-theory** 로, Ch3·7 의 측정 문제는 **entanglement-measurement** 로, 다체 양자는 **emergent-quantum-matter-distilled**(L3) 의 창발 입자로, 그리고 축퇴압·양자통계는 **astrophysics·black-holes**(L4), 인플레이션의 양자 요동은 **cosmology**(L4), 경로적분은 **least-action-everywhere**(L6) 로 이어집니다.

> 🟡 **이 레포의 성격**: 여기서 다루는 일부 주제 — **측정 문제(붕괴의 정체)**, **양자-고전 경계의 메커니즘**, **해석의 선택** — 은 여전히 **미해결 또는 진행 중인 물리** 입니다. 레포는 "정답 해석" 이 아니라 **"유도 가능한 것의 지도와 미해결이 시작되는 경계"** 를 제공합니다.

---

## 🚀 빠른 시작

각 챕터의 첫 문서부터 바로 시작하세요!

[![Ch1](https://img.shields.io/badge/🔹_Ch1-왜_양자인가-6366f1?style=for-the-badge)](./ch1-why-quantum/01-classical-collapse.md)
[![Ch2](https://img.shields.io/badge/🔹_Ch2-상태와_중첩-6366f1?style=for-the-badge)](./ch2-states-superposition/01-state-vector-hilbert.md)
[![Ch3](https://img.shields.io/badge/🔹_Ch3-측정과_확률-6366f1?style=for-the-badge)](./ch3-measurement-probability/01-born-rule.md)
[![Ch4](https://img.shields.io/badge/🔹_Ch4-불확정성과_대칭-6366f1?style=for-the-badge)](./ch4-uncertainty-symmetry/01-uncertainty-principle.md)
[![Ch5](https://img.shields.io/badge/🔹_Ch5-슈뢰딩거_풀이-6366f1?style=for-the-badge)](./ch5-schrodinger/01-schrodinger-equation.md)
[![Ch6](https://img.shields.io/badge/🔹_Ch6-동역학·근사-6366f1?style=for-the-badge)](./ch6-quantum-dynamics/01-time-evolution-pictures.md)
[![Ch7](https://img.shields.io/badge/🔹_Ch7-종합·계산-6366f1?style=for-the-badge)](./ch7-synthesis-computation/01-schrodinger-numerical.md)

---

## 📚 전체 학습 지도

> 💡 각 챕터를 클릭하면 상세 문서 목록이 펼쳐집니다 · **총 38개 문서**

<br/>

### 🔹 Chapter 1: 왜 양자인가 — 고전의 붕괴

> **핵심 질문:** 고전물리는 *정확히 어디서* 무너졌는가 — 흑체·광전·원자 안정성·저온 비열이 *각각* 무엇을 강제했나? "에너지가 이산"이라는 첫 단서(플랑크·아인슈타인·보어)는 어디까지 답이고 어디부터 잠정인가? 물질파는 왜 충격이었고, 이중슬릿은 왜 양자의 *핵심 미스터리* 인가 — 결정론·실재론·국소성 중 무엇을 포기해야 하나?

<details>
<summary><b>고전의 붕괴부터 양자역학의 충격까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 유도·실험·검증 |
|------|---------------------|
| [01. 고전이 실패한 곳](./ch1-why-quantum/01-classical-collapse.md) | **네 개의 균열** — 흑체 자외선 파탄(레일리-진스 발산), 광전효과 문턱진동수, 원자 안정성(고전 전자는 나선 추락), 저온 비열($T\to0$ 에서 $C\to0$). 각 실험이 양자를 *강제*(→ L2 흑체) $\square$ |
| [02. 양자화의 첫 단서](./ch1-why-quantum/02-first-quantization-clues.md) | **플랑크·아인슈타인·보어** — $E=h\nu$, 광자, 보어 궤도 $L=n\hbar$. "왜 이산인가"의 첫 답과 그 *잠정성*(왜 이 규칙인가는 미설명). 다음 챕터로의 빚 $\square$ |
| [03. 물질파](./ch1-why-quantum/03-matter-waves.md) | **드브로이** $\lambda=h/p$, 파동-입자 이중성. 전자 회절(데이비슨-거머)의 충격. 정상파 조건이 보어 궤도를 *설명*(→ L1 oscillations) $\square$ |
| [04. 이중슬릿](./ch1-why-quantum/04-double-slit.md) | **양자의 핵심 미스터리** — 단일 입자 간섭, "어느 경로" 정보와 간섭의 *양립 불가*. 진폭의 합 vs 확률의 합. 모든 양자 신비의 응축 $\square$ |
| [05. 양자역학의 충격](./ch1-why-quantum/05-quantum-shock.md) | **무엇을 포기하나** — 결정론·실재론·국소성 중 하나는 버려야 함(예고). 고전 직관의 한계 선언, 본문 전체의 로드맵 |

</details>

<br/>

### 🔹 Chapter 2: 상태와 중첩

> **핵심 질문:** 양자상태는 *왜* 벡터인가 — 힐베르트 공간과 중첩의 의미는? "동시에 둘"이라는 오해를 어떻게 정밀하게 교정하는가(측정 전 무규정, 기저 의존)? 관측가능량이 *왜* 에르미트 연산자이고 고유값이 측정값인가? 브라-켓이 어떻게 확률진폭을 인코딩하는가, 그리고 거시적 중첩(SQUID·분자 간섭)은 어디까지 가능한가?

<details>
<summary><b>상태벡터부터 거시 중첩의 한계까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 유도·실험·검증 |
|------|---------------------|
| [01. 상태벡터와 힐베르트 공간](./ch2-states-superposition/01-state-vector-hilbert.md) | **상태 = 벡터** — 힐베르트 공간 $\mathcal{H}$, 중첩 = 벡터합, 정규화 $\langle\psi\|\psi\rangle=1$. 선형성이 간섭을 낳음(→ L0 선형대수 교차) $\square$ |
| [02. 중첩의 진짜 의미](./ch2-states-superposition/02-meaning-of-superposition.md) | **"동시에 둘"의 교정** — $\|\psi\rangle=\alpha\|0\rangle+\beta\|1\rangle$ 은 측정 *전* 무규정. **기저 의존**: $\|+\rangle$ 기저에서는 중첩이 아님. 흔한 오해의 해체 $\square$ |
| [03. 관측가능량과 연산자](./ch2-states-superposition/03-observables-operators.md) | **에르미트 = 실수 고유값** — $\hat A=\hat A^\dagger$, 고유값 = 측정 가능값, 고유벡터 = 정규직교 기저. 스펙트럼 정리(→ L0 measurement) $\square$ |
| [04. 브라-켓과 내적](./ch2-states-superposition/04-bra-ket-inner-product.md) | **디랙 표기** — $\langle\phi\|\psi\rangle$ = 확률진폭, $\|\langle\phi\|\psi\rangle\|^2$ = 확률. 완전성 $\sum_n\|n\rangle\langle n\|=\mathbb{1}$, 기저 전개. 표기가 곧 계산 $\square$ |
| [05. 양자 중첩의 실험](./ch2-states-superposition/05-superposition-experiments.md) | **거시 중첩의 한계** — SQUID 의 시계/반시계 전류 중첩, 분자(C$_{60}$) 간섭. **경계**: 크기가 커지면 결잃음으로 중첩 소멸(→ entanglement 결잃음) $\square$ |

</details>

<br/>

### 🔹 Chapter 3: 측정과 확률

> **핵심 질문:** 보른 규칙의 확률은 *왜* 진폭의 *제곱* 인가? 측정 후 상태는 어떻게 사영되는가(붕괴 공준)? 기댓값·분산이 어떻게 반복 측정의 분포로 드러나는가? 교환하지 않는 두 관측가능량은 *왜* 동시 측정이 불가능한가? 그리고 붕괴는 *법칙인가 근사인가* — 측정 문제의 씨앗은 어디서 트는가?

<details>
<summary><b>보른 규칙부터 측정 문제의 씨앗까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 유도·실험·검증 |
|------|---------------------|
| [01. 보른 규칙](./ch3-measurement-probability/01-born-rule.md) | **왜 제곱인가** — $P(a)=\|\langle a\|\psi\rangle\|^2$. 확률 보존(유니터리)·기저 독립성이 제곱을 *강제*(글리슨 정리 맛보기). 진폭에서 확률로의 다리 $\square$ |
| [02. 측정 공준](./ch3-measurement-probability/02-measurement-postulate.md) | **사영·붕괴** — 측정 후 $\|\psi\rangle\to\|a\rangle$ (사영 연산자 $\hat P_a$). 반복 측정의 재현성. 공준의 *잠정성* 을 표시(→ Ch3-05) $\square$ |
| [03. 기댓값과 분산](./ch3-measurement-probability/03-expectation-variance.md) | **통계로 드러나는 양자** — $\langle\hat A\rangle=\langle\psi\|\hat A\|\psi\rangle$, $(\Delta A)^2=\langle\hat A^2\rangle-\langle\hat A\rangle^2$. 단일 측정이 아닌 *앙상블* 의 분포 $\square$ |
| [04. 양립불가능 관측가능량](./ch3-measurement-probability/04-incompatible-observables.md) | **교환 = 동시 측정 가능** — $[\hat A,\hat B]=0$ ⟺ 공통 고유기저. 교환하지 않으면 동시 규정 불가(불확정성의 뿌리, → Ch4) $\square$ |
| [05. 측정 문제의 씨앗](./ch3-measurement-probability/05-measurement-problem-seed.md) | **법칙인가 근사인가** — 유니터리(가역) vs 붕괴(비가역)의 충돌. 폰 노이만 사슬, 슈뢰딩거 고양이. *미해결* 임을 정직하게(→ entanglement-measurement) |

</details>

<br/>

### 🔹 Chapter 4: 불확정성과 대칭

> **핵심 질문:** $\Delta x\,\Delta p\ge\hbar/2$ 는 *측정 한계* 인가 *상태의 성질* 인가 — 교환자에서 어떻게 유도되는가? $[\hat x,\hat p]=i\hbar$ 가 고전 포아송 괄호의 *무엇* 인가? 대칭이 어떻게 보존량을 강제하는가(뇌터의 양자판)? 각운동량의 $\ell,m$ 은 *왜* $SU(2)$ 대수가 강제하는가? 그리고 스핀 — 고전 대응이 없는 자유도는 어디서 오는가?

<details>
<summary><b>불확정성 원리부터 스핀까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 유도·실험·검증 |
|------|---------------------|
| [01. 불확정성 원리](./ch4-uncertainty-symmetry/01-uncertainty-principle.md) | **상태의 성질** — $[\hat x,\hat p]=i\hbar$ + 코시-슈바르츠 → $\Delta x\,\Delta p\ge\hbar/2$. *측정 전에도* 성립, 가우스가 등호. 측정 교란이 아님(→ L1 푸리에) $\square$ |
| [02. 교환자와 포아송](./ch4-uncertainty-symmetry/02-commutators-poisson.md) | **고전의 양자 승격** — $\{q,p\}=1 \to [\hat q,\hat p]=i\hbar$. 정준 양자화, 디랙의 대응 $\{\cdot,\cdot\}\to\tfrac{1}{i\hbar}[\cdot,\cdot]$(→ L1 classical) $\square$ |
| [03. 대칭과 보존(양자)](./ch4-uncertainty-symmetry/03-symmetry-conservation.md) | **뇌터의 양자판** — 대칭 생성자 $\hat G$, 보존량 $\Leftrightarrow [\hat O,\hat H]=0$. 병진→운동량, 회전→각운동량, 시간→에너지(→ L0 symmetry) $\square$ |
| [04. 각운동량](./ch4-uncertainty-symmetry/04-angular-momentum.md) | **대수가 양자수를 강제** — $[\hat L_i,\hat L_j]=i\hbar\epsilon_{ijk}\hat L_k$, 사다리 $\hat L_\pm$ 가 사다리를 닫아 $\ell,m$ 강제. $SO(3)/SU(2)$(→ L0 symmetry) $\square$ |
| [05. 스핀](./ch4-uncertainty-symmetry/05-spin.md) | **고전 대응 없는 자유도** — 슈테른-게를라흐 두 점, 파울리 $[\hat S_i,\hat S_j]=i\hbar\epsilon_{ijk}\hat S_k$. 스피너는 $4\pi$ 주기. $SU(2)$ 의 이중덮개(→ L0 symmetry) $\square$ |

</details>

<br/>

### 🔹 Chapter 5: 슈뢰딩거 방정식과 풀이

> **핵심 질문:** 슈뢰딩거 방정식은 *어디서* 오는가(해밀턴-야코비의 양자판)? 정상상태와 에너지 고유상태의 의미는? 무한·유한 우물에서 *이산 에너지가 어떻게 강제* 되는가(경계조건), 영점 에너지는 왜 0이 아닌가? 터널링은 어떻게 고전 금지 영역을 뚫는가? 조화진동자가 *왜 모든 장론의 빌딩블록* 인가? 그리고 수소 원자의 완전 해가 주기율표의 씨앗을 어떻게 심는가?

<details>
<summary><b>슈뢰딩거 방정식부터 수소 원자까지 (6개 문서)</b></summary>

<br/>

| 문서 | 핵심 유도·실험·검증 |
|------|---------------------|
| [01. 슈뢰딩거 방정식](./ch5-schrodinger/01-schrodinger-equation.md) | **어디서 오나** — $i\hbar\partial_t\psi=\hat H\psi$. $\psi=e^{iS/\hbar}$ 를 넣고 $\hbar\to0$ 에서 해밀턴-야코비 회복. 공준이 아닌 *고전의 연장*(→ L1 classical) $\square$ |
| [02. 정상상태와 에너지](./ch5-schrodinger/02-stationary-states-energy.md) | **시간 독립 방정식** — $\hat H\psi_n=E_n\psi_n$, 시간발전은 위상 $e^{-iE_nt/\hbar}$ 만. 에너지 고유상태 = 정상상태, 일반해 = 중첩 $\square$ |
| [03. 우물과 장벽](./ch5-schrodinger/03-wells-barriers.md) | **이산 에너지의 기원** — 무한우물 경계조건 $\psi(0)=\psi(L)=0$ → $E_n=\tfrac{n^2\pi^2\hbar^2}{2mL^2}$. 유한우물의 속박상태, **영점 에너지**(불확정성의 결과) $\square$ |
| [04. 터널링](./ch5-schrodinger/04-tunneling.md) | **고전 금지 영역 침투** — 장벽 속 지수 감쇠, $T\sim e^{-2\int\|p\|dx/\hbar}$ (WKB, → L0 approximation). 알파붕괴 수명·주사터널현미경(STM) $\square$ |
| [05. 조화진동자](./ch5-schrodinger/05-harmonic-oscillator.md) | **모든 장론의 빌딩블록** — 사다리 $\hat a,\hat a^\dagger$, $E_n=(n+\tfrac12)\hbar\omega$, 영점 $\tfrac12\hbar\omega$. 대수적 풀이. 장 = 진동자 모드의 모음(→ L1, → QFT) $\square$ |
| [06. 수소 원자](./ch5-schrodinger/06-hydrogen-atom.md) | **완전 해** — 동경 방정식 → $E_n=-\tfrac{13.6\text{eV}}{n^2}$, 양자수 $n,\ell,m$ 의 기원. 축퇴와 그 깨짐. 주기율표의 씨앗(→ emergent-matter) $\square$ |

</details>

<br/>

### 🔹 Chapter 6: 양자 동역학과 근사

> **핵심 질문:** 슈뢰딩거 그림과 하이젠베르크 그림은 *같은 물리* 를 어떻게 다르게 보는가, 유니터리 발전이란? 정확히 풀리지 않는 문제에 섭동론(시간 독립/종속)은 어떻게 에너지 보정과 전이율(페르미 황금률)을 주는가? 변분법은 *왜 항상* 바닥상태 에너지의 상한인가? WKB 가 $\hbar\to0$ 반고전 극한과 보어-조머펠트를 어떻게 잇는가? 그리고 경로적분 — 모든 경로의 합이 어떻게 고전극한에서 최소작용을 회복하는가?

<details>
<summary><b>시간발전 그림부터 경로적분까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 유도·실험·검증 |
|------|---------------------|
| [01. 시간발전과 그림](./ch6-quantum-dynamics/01-time-evolution-pictures.md) | **유니터리 발전** — $\|\psi(t)\rangle=e^{-i\hat Ht/\hbar}\|\psi(0)\rangle$. 슈뢰딩거(상태가 발전) vs 하이젠베르크(연산자가 발전) 그림의 동등성 $\square$ |
| [02. 섭동론(양자)](./ch6-quantum-dynamics/02-perturbation-theory.md) | **에너지 보정** — 시간 독립 $E_n^{(1)}=\langle n\|\hat H'\|n\rangle$, 시간 종속 → **페르미 황금률** $\Gamma=\tfrac{2\pi}{\hbar}\|\langle f\|\hat H'\|i\rangle\|^2\rho$(→ L0 approximation) $\square$ |
| [03. 변분법(양자)](./ch6-quantum-dynamics/03-variational-method.md) | **항상 상한** — $E[\psi_\alpha]=\langle\hat H\rangle/\langle\psi\|\psi\rangle\ge E_0$, $\alpha$ 최적화로 조임. 헬륨 바닥상태 추정. 레일리-리츠(→ L0 variational) $\square$ |
| [04. WKB와 반고전](./ch6-quantum-dynamics/04-wkb-semiclassical.md) | **$\hbar\to0$ 극한** — $\psi\sim e^{iS/\hbar}$, 보어-조머펠트 $\oint p\,dx=(n+\tfrac12)h$. 전환점에서 연결 공식. 대응원리의 정량(→ L0 approximation) $\square$ |
| [05. 경로적분 맛보기](./ch6-quantum-dynamics/05-path-integral.md) | **모든 경로의 합** — $K=\int\mathcal{D}x\,e^{iS[x]/\hbar}$. $\hbar\to0$ 에서 정류위상 → 최소작용 $\delta S=0$ 회복. QFT 의 언어(→ L0 variational, → QFT) $\square$ |

</details>

<br/>

### 🔹 Chapter 7: 종합 · 계산

> **핵심 질문:** 1D 슈뢰딩거 고유값 문제를 유한차분으로 *직접* 풀어 $E_n\propto n^2$·$(n+\tfrac12)\hbar\omega$ 의 이산성을 눈으로 볼 수 있는가? 파속의 분산·터널링·우물 통과를 스플릿-스텝으로 시뮬레이션하면? $\Delta x\Delta p$ 를 측정해 가우스가 등호를 달성함을 확인하면? 에렌페스트 정리로 양자가 고전 궤도를 재현하는 대응원리를 볼 수 있는가? 그리고 — *무엇이 측정인가*, 다음 레포로의 다리는?

<details>
<summary><b>슈뢰딩거 수치해부터 종합까지 (7개 문서)</b></summary>

<br/>

| 문서 | 핵심 유도·실험·검증 |
|------|---------------------|
| [01. 슈뢰딩거 수치해](./ch7-synthesis-computation/01-schrodinger-numerical.md) | **유한차분 고유값** — 라플라시안 이산화 → $\hat H$ 행렬 → `eigh`. 무한우물 $E_n\propto n^2$, 조화진동자 $(n+\tfrac12)\hbar\omega$ 확인(**이산성!**)(Python) $\square$ |
| [02. 시간발전 시뮬레이션](./ch7-synthesis-computation/02-time-evolution-simulation.md) | **스플릿-스텝 푸리에** — 파속을 $V(x)$ 속에서 발전 → 분산·반사·**터널링**. 투과율을 WKB 예측과 대조(→ L0 approximation)(Python) $\square$ |
| [03. 조화진동자·수소 수치](./ch7-synthesis-computation/03-oscillator-hydrogen-numerical.md) | **에너지 준위·파동함수** — 조화진동자 사다리, 수소 동경 방정식 → $E_n\propto-1/n^2$, 양자수 $\ell,m$ 시각화(Python) $\square$ |
| [04. 불확정성 수치 검증](./ch7-synthesis-computation/04-uncertainty-numerical.md) | **$\Delta x\,\Delta p$ 측정** — 가우스 파속에서 FFT 로 $p$-공간 분산 계산 → $\Delta x\,\Delta p\ge\hbar/2$, **가우스가 등호 달성** 확인(Python) $\square$ |
| [05. 양자→고전 다리](./ch7-synthesis-computation/05-quantum-classical-bridge.md) | **에렌페스트 정리** — $\tfrac{d}{dt}\langle\hat x\rangle=\langle\hat p\rangle/m$. 결맞은 상태가 고전 궤도 재현. 대응원리의 수치 시연(→ L1, → entanglement 결잃음) $\square$ |
| [06. 해석의 문턱](./ch7-synthesis-computation/06-interpretation-threshold.md) | **무엇이 측정인가** — 코펜하겐·다세계·결잃음·파일럿파의 지형도. 어디까지가 물리이고 어디부터가 해석인가. 다음 레포로의 다리(→ entanglement-measurement) |
| [07. 종합](./ch7-synthesis-computation/07-synthesis.md) | **왜 세계는 이산적인가** — 갇힌 파동·교환자·대응원리·측정 문제를 하나로. L3 전체와 L6 으로의 발사대. 양자역학의 구조적 통합 |

</details>

---

> 🆕 **2026-06 최신 업데이트**: Ch1-01 의 네 균열(흑체·광전·원자·비열)을 각각의 수치 발산으로 명시, Ch3-01 의 보른 규칙 제곱을 글리슨 정리 직관으로 보강, Ch4-01 의 $\Delta x\Delta p\ge\hbar/2$ 유도를 코시-슈바르츠 한 줄로 정리하고 가우스 등호를 FFT 로 측정, Ch5-03 의 무한우물 경계조건 → $E_n\propto n^2$ 를 유한차분 고유값으로 재현, Ch5-05 의 조화진동자를 사다리 연산자 대수로 완전 대수화, Ch6-05 의 경로적분 정류위상 → $\delta S=0$ 회복을 toy 모델로, Ch7-05 의 에렌페스트 정리로 결맞은 상태의 고전 궤도 재현을 — **10-섹션 Principle → Boundary → Emergence 골격이 전체 38개 문서에서 일관** 됩니다.

## 📐 문서 형식 — Principle → Boundary → Emergence

모든 문서는 **Physis 표준 10-섹션** 으로 작성되고, 마지막 세 단(Principle · Boundary · Emergence)으로 종결됩니다.

| # | 섹션 | 내용 |
|:-:|------|------|
| 1 | 🎯 **핵심 질문** | 어떤 양자 현상을, 어떤 원리(슈뢰딩거·교환자·경계조건)에서 유도하나 |
| 2 | 🌍 **어디서 나타나나** | 이 양자 구조가 작동하는 구체적 장면 |
| 3 | 🔍 **직관의 함정** | "중첩=동시에 둘"·"불확정성=측정 교란" 같은 오해 |
| 4 | ⚙️ **제1원리 유도** | **슈뢰딩거 방정식 또는 교환자 대수에서 결과를 끌어낸다** |
| 5 | 🧪 **실험·관측 증거** | 이중슬릿·터널링·원자 스펙트럼의 실측 |
| 6 | 🔬 **경계** | 양자 기술이 흐려지는 곳 (측정 문제·거시 결잃음·고전극한) |
| 7 | 🧬 **횡단 원리** | 대칭(보존)·최소작용(경로적분)·정보가 여기서 어떻게 반복되나 |
| 8 | 🪜 **창발** | 위 레이어(장론·창발물질·천체)에서 무엇이 나타나나 |
| 9 | 📐 **예측·반증** | 에너지 준위·간섭·불확정성 등 검증 가능한 예측 |
| 10 | 🤔 **다음 질문** | 다음 문서/레이어로의 연결 |

```
🧩 Principle — 어떤 양자 원리에서 무엇이 나오나 (경계조건·교환자)
🔬 Boundary  — 양자가 흐려지는 조건: 측정 문제 · 거시 결잃음 · ℏ→0 고전극한
🪜 Emergence — 위 레이어가 같은 구조로 낳는 것 (장론·창발물질·천체) + 검증
```

> 📚 **연습문제 총 114개** (38 문서 × 3): **기초 / 심화 / 논문 비평** 3-tier, 모두 `<details>` 펼침 해설. 무한우물 에너지 손 유도부터 불확정성 코시-슈바르츠 증명, 각운동량 사다리, 조화진동자 대수, 보어-조머펠트, 경로적분 정류위상까지 단계적 심화.
>
> 🧮 **수치 실험 총 79개** (문서당 1~4개 — `### 실험 N` 형식): Python 3 + numpy + scipy + matplotlib (양자 도구 QuTiP 선택적). 슈뢰딩거 고유값 · 스플릿-스텝 시간발전 · $\Delta x\Delta p$ 측정 · 파울리 대수 · 에렌페스트 대응원리 · WKB vs 수치 터널링. 모든 코드 블록은 실행 검증을 거쳤습니다.
>
> 🧭 **푸터 네비게이션**: 각 문서 하단에 `◀ 이전 / 📚 README / 다음 ▶` 링크. 챕터 경계에서도 다음 챕터 첫 문서로 연결.

---

## 🏆 핵심 결과 인덱스

이 레포에서 **완전한 유도** 또는 **numpy/scipy 검증** 을 제공하는 대표 결과 모음입니다. 각 문서에서 $\square$ 로 종결되는 유도 또는 `results/` 하의 그림을 확인할 수 있습니다.

| 결과 | 서술 | 출처 문서 |
|------|------|----------|
| **무한우물 이산 에너지** | $E_n = \tfrac{n^2\pi^2\hbar^2}{2mL^2}$ — 경계조건이 강제 | [Ch5-03](./ch5-schrodinger/03-wells-barriers.md) |
| **불확정성 원리** | $\Delta x\,\Delta p \ge \hbar/2$ — 교환자에서, 가우스가 등호 | [Ch4-01](./ch4-uncertainty-symmetry/01-uncertainty-principle.md) |
| **정준 교환자** | $[\hat x,\hat p]=i\hbar$ — 포아송 $\{q,p\}=1$ 의 양자판 | [Ch4-02](./ch4-uncertainty-symmetry/02-commutators-poisson.md) |
| **보른 규칙** | $P(a)=\|\langle a\|\psi\rangle\|^2$ — 왜 제곱인가 | [Ch3-01](./ch3-measurement-probability/01-born-rule.md) |
| **각운동량 대수** | $[\hat L_i,\hat L_j]=i\hbar\epsilon_{ijk}\hat L_k$ → $\ell,m$ 강제 | [Ch4-04](./ch4-uncertainty-symmetry/04-angular-momentum.md) |
| **조화진동자 준위** | $E_n=(n+\tfrac12)\hbar\omega$ — 사다리 연산자, 영점 에너지 | [Ch5-05](./ch5-schrodinger/05-harmonic-oscillator.md) |
| **수소 에너지** | $E_n=-13.6\,\text{eV}/n^2$ — 양자수 $n,\ell,m$ 의 기원 | [Ch5-06](./ch5-schrodinger/06-hydrogen-atom.md) |
| **WKB 터널링** | $T \sim e^{-2\int\|p\|\,dx/\hbar}$ — 반고전 | [Ch5-04](./ch5-schrodinger/04-tunneling.md) |
| **페르미 황금률** | $\Gamma=\tfrac{2\pi}{\hbar}\|\langle f\|\hat H'\|i\rangle\|^2\rho$ | [Ch6-02](./ch6-quantum-dynamics/02-perturbation-theory.md) |
| **변분 상한** | $E[\psi_\alpha]\ge E_0$ — 항상 성립 | [Ch6-03](./ch6-quantum-dynamics/03-variational-method.md) |
| **보어-조머펠트** | $\oint p\,dx=(n+\tfrac12)h$ — 반고전 양자화 | [Ch6-04](./ch6-quantum-dynamics/04-wkb-semiclassical.md) |
| **경로적분 고전극한** | $\hbar\to0$ 정류위상 → $\delta S=0$ 회복 | [Ch6-05](./ch6-quantum-dynamics/05-path-integral.md) |
| **슈뢰딩거→해밀턴-야코비** | $\psi=e^{iS/\hbar}$, $\hbar\to0$ 에서 고전 회복 | [Ch5-01](./ch5-schrodinger/01-schrodinger-equation.md) |
| **에렌페스트 정리** | $\tfrac{d}{dt}\langle\hat x\rangle=\langle\hat p\rangle/m$ — 대응원리 | [Ch7-05](./ch7-synthesis-computation/05-quantum-classical-bridge.md) |
| **드브로이 정상파** | $\lambda=h/p$ → 보어 궤도 설명 | [Ch1-03](./ch1-why-quantum/03-matter-waves.md) |
| **측정 문제** | 유니터리 vs 붕괴 — 법칙인가 근사인가 (미해결) | [Ch3-05](./ch3-measurement-probability/05-measurement-problem-seed.md) |

> 💡 **챕터별 문서·결과 수** (실측 — 38개 문서 완성 기준):
>
> | 챕터 | 문서 수 | $\square$ 유도 | 수치 실험 | 연습문제 |
> |------|---------|---------------|-----------|----------|
> | Ch1 왜 양자인가 | 5 | 23 | 10 | 15 |
> | Ch2 상태와 중첩 | 5 | 16 | 10 | 15 |
> | Ch3 측정과 확률 | 5 | 15 | 10 | 15 |
> | Ch4 불확정성과 대칭 | 5 | 12 | 12 | 15 |
> | Ch5 슈뢰딩거 풀이 | 6 | 48 | 11 | 18 |
> | Ch6 동역학·근사 | 5 | 23 | 9 | 15 |
> | Ch7 종합·계산 | 7 | 16 | 17 | 21 |
> | **합계** | **38** | **153** | **79** | **114** |
>
> 연습문제는 문서당 3개 (기초/심화/논문 비평, 모두 `<details>` 해설) 로 총 **114개**, 수치 실험은 문서당 1~4개 (`### 실험 N` 형식) 로 총 **79개** 입니다.

---

## 💻 실험 환경

모든 챕터의 검증은 아래 환경에서 재현 가능합니다 (GPU 불필요 — 순수 numpy/scipy 기반, 양자 도구 QuTiP 선택적).

```bash
# requirements.txt
numpy==1.26.0
scipy==1.11.0
matplotlib==3.8.0
qutip==4.7.5       # 양자 동역학·연산자 대수 (선택적)
sympy==1.12        # 교환자·각운동량 대수 기호 검증
jupyter==1.0.0
```

```bash
# 환경 설치 (CPU only, 1~2분 내)
pip install numpy==1.26.0 scipy==1.11.0 matplotlib==3.8.0 \
            qutip==4.7.5 sympy==1.12 jupyter==1.0.0

jupyter notebook
```

```python
# 대표 실험 ① — 1D 슈뢰딩거 고유값: 이산 에너지 (Ch5-03, Ch7-01)
import numpy as np

def schrodinger_1d(V, x, hbar=1.0, m=1.0):
    """유한차분 해밀토니안의 고유값/고유벡터"""
    dx = x[1] - x[0]; N = len(x)
    lap = (np.diag(-2*np.ones(N))
           + np.diag(np.ones(N-1), 1)
           + np.diag(np.ones(N-1), -1)) / dx**2
    H = -hbar**2/(2*m)*lap + np.diag(V)
    E, psi = np.linalg.eigh(H)
    return E, psi

# 무한우물: E_n ∝ n²  (경계조건이 이산성을 강제!)
x = np.linspace(0, 1, 800)
E, _ = schrodinger_1d(np.zeros_like(x), x)
print("무한우물 E_1..5:", np.round(E[:5], 2))         # ∝ 1,4,9,16,25
print("E_n / E_1     :", np.round(E[:5]/E[0], 2))     # → 1, 4, 9, 16, 25 (n²!)

# 조화진동자: E_n = (n+½)ℏω
xo = np.linspace(-8, 8, 1200); w = 1.0
Eo, _ = schrodinger_1d(0.5*w**2*xo**2, xo)
print("진동자 E_0..4 :", np.round(Eo[:5], 3))         # → 0.5, 1.5, 2.5, 3.5, 4.5

# ─────────────────────────────────────────────
# 대표 실험 ② — 불확정성 검증 (Ch4-01, Ch7-04)
#   가우스 파속에서 Δx, Δp 측정 → Δx·Δp ≥ ℏ/2, 가우스가 등호 달성
def uncertainty(psi, x, hbar=1.0):
    dx = x[1]-x[0]
    p_x = np.abs(psi)**2; p_x /= p_x.sum()
    xm = (x*p_x).sum(); Dx = np.sqrt(((x-xm)**2*p_x).sum())
    # 운동량 공간은 FFT
    k = 2*np.pi*np.fft.fftfreq(len(x), d=dx)
    phi = np.fft.fft(psi); p_k = np.abs(phi)**2; p_k /= p_k.sum()
    pm = (hbar*k*p_k).sum(); Dp = np.sqrt(((hbar*k-pm)**2*p_k).sum())
    return Dx, Dp, Dx*Dp                              # Dx·Dp ≥ ℏ/2 = 0.5

# 대표 실험 ③ — 스플릿-스텝 시간발전 (Ch7-02)
#   파속을 장벽 V(x) 속에서 발전 → 분산·반사·터널링 관찰
#   투과율을 WKB 예측 T ~ exp(-2∫|p|dx/ℏ) 와 대조 (→ L0 approximation)
#
# 대표 실험 ④ — 파울리 / 각운동량 대수 (Ch4-04, Ch4-05; sympy/numpy)
#   스핀-½ Pauli, [Sx,Sy]=iℏSz 확인; 사다리 연산자로 고유값 사다리
#   → SU(2) 대수가 양자수 ℓ,m 을 강제함을 시연 (→ L0 symmetry)
#
# 대표 실험 ⑤ — 에렌페스트 / 대응원리 (Ch7-05)
#   ⟨x⟩,⟨p⟩ 의 시간발전이 고전 방정식을 따르는지 확인
#   → 결맞은 상태에서 양자가 고전 궤도를 재현 (→ L1 classical-mechanics)
```

---

## 🗺️ 추천 학습 경로

<details>
<summary><b>🟢 "양자의 직관을 빠르게 잡고 싶다" — 입문 투어 (1주, 약 10~12시간)</b></summary>

<br/>

```
Day 1  Ch1-01  고전이 실패한 곳
       Ch1-04  이중슬릿
Day 2  Ch2-01  상태벡터와 힐베르트 공간
       Ch2-02  중첩의 진짜 의미
Day 3  Ch3-01  보른 규칙
       Ch3-05  측정 문제의 씨앗
Day 4  Ch4-01  불확정성 원리
       Ch4-02  교환자와 포아송
Day 5  Ch5-03  우물과 장벽 (이산 에너지)
       Ch5-04  터널링
Day 6  Ch5-05  조화진동자
       Ch5-06  수소 원자
Day 7  Ch7-05  양자→고전 다리
       Ch7-06  해석의 문턱
```

</details>

<details>
<summary><b>🟡 "양자의 유도를 정복한다" — 이론 집중 (2주, 약 24~28시간)</b></summary>

<br/>

```
1주차 — 붕괴·상태·측정·불확정성
  Day 1  Ch1 전체            고전의 네 균열 + 물질파 + 이중슬릿
  Day 2  Ch2-01~03           힐베르트 + 중첩 + 에르미트 연산자
  Day 3  Ch2-04~05, Ch3-01   브라-켓 + 거시 중첩 + 보른 규칙
  Day 4  Ch3-02~05           측정 공준 + 기댓값 + 양립불가 + 측정 문제
  Day 5  Ch4-01~02           불확정성 + 교환자·포아송
  Day 6  Ch4-03             대칭과 보존(뇌터의 양자판)
  Day 7  Ch4-04~05           각운동량 + 스핀 (SU(2))

2주차 — 슈뢰딩거·동역학·종합
  Day 1  Ch5-01~02           슈뢰딩거 방정식 + 정상상태
  Day 2  Ch5-03~04           우물·장벽 + 터널링
  Day 3  Ch5-05~06           조화진동자 + 수소 원자
  Day 4  Ch6-01~02           시간발전 그림 + 섭동론
  Day 5  Ch6-03~05           변분 + WKB + 경로적분
  Day 6  Ch7-01~04           수치해 + 시간발전 + 불확정성 검증
  Day 7  Ch7-05~07           대응원리 + 해석의 문턱 + 종합
```

</details>

<details>
<summary><b>🔴 "양자역학을 완전 정복한다" — 전체 정복 (7주, 약 38~48시간 + 실험 재현 14~18시간)</b></summary>

<br/>

```
1주차  Chapter 1 — 왜 양자인가
        → 흑체 자외선 파탄·광전 문턱·원자 추락·저온 비열 각각 손 분석
        → 드브로이 정상파가 보어 궤도를 설명함을 유도
        → 이중슬릿: 진폭의 합 vs 확률의 합 구분

2주차  Chapter 2 — 상태와 중첩
        → 힐베르트 공간·정규화·완전성 손 정리
        → "동시에 둘"이 기저 의존임을 |+⟩ 기저로 반증
        → 에르미트 연산자의 실수 고유값·직교성 증명

3주차  Chapter 3 — 측정과 확률
        → 보른 규칙의 제곱을 확률 보존에서 유도
        → 사영 측정·반복 재현성
        → [A,B]=0 ⟺ 공통 고유기저 증명

4주차  Chapter 4 — 불확정성과 대칭
        → ΔxΔp ≥ ℏ/2 를 코시-슈바르츠로 손 유도, 가우스 등호 확인
        → {q,p}=1 → [q̂,p̂]=iℏ 정준 양자화
        → 각운동량 사다리 연산자로 ℓ,m 강제 + 스핀 SU(2)

5주차  Chapter 5 — 슈뢰딩거 풀이
        → ψ=e^{iS/ℏ}, ℏ→0 에서 해밀턴-야코비 회복
        → 무한우물 E_n ∝ n² 경계조건 손 유도 + 유한차분 수치
        → 조화진동자 사다리 대수 + 수소 동경 방정식

6주차  Chapter 6 — 동역학·근사
        → 슈뢰딩거 vs 하이젠베르크 그림 동등성
        → 섭동 1차 보정 + 페르미 황금률
        → 변분 상한 증명 + WKB 보어-조머펠트 + 경로적분 정류위상

7주차  Chapter 7 — 종합·계산
        → 슈뢰딩거 고유값·스플릿-스텝·ΔxΔp 직접 측정
        → 에렌페스트로 고전 궤도 재현 (대응원리)
        → 측정 문제의 지형도 + "왜 세계는 이산적인가" 종합
```

</details>

---

## 🔗 연관 레포지토리

| 레포 | 주요 내용 | 연관 챕터 |
|------|----------|-----------|
| [classical-mechanics-distilled](https://github.com/iq-ai-lab) | 포아송 괄호 · 해밀턴-야코비 | **Ch4-02, Ch5-01** (교환자·슈뢰딩거의 선조) — **필수 선행 (L1)** |
| [oscillations-waves-distilled](https://github.com/iq-ai-lab) | 파동방정식 · 정규모드 · 푸리에 | **Ch1-03, Ch4-01, Ch5-05** (물질파·불확정성·진동자) — **필수 선행 (L1)** |
| [symmetry-conservation-distilled](https://github.com/iq-ai-lab) | 각운동량 · 보존량 · 뇌터 | **Ch4-03~05** (대칭·각운동량·스핀) — 선행 (L0) |
| [approximation-perturbation-distilled](https://github.com/iq-ai-lab) | 섭동 · WKB · 변분 | **Ch6-02~05** (섭동·WKB·변분·경로적분) — 선행 (L0) |
| [entanglement-measurement-distilled](https://github.com/iq-ai-lab) | 측정 문제 · 결잃음 | **Ch3-05, Ch7-06** (붕괴의 정체) — 시너지 (L3) |
| [quantum-field-theory-distilled](https://github.com/iq-ai-lab) | 장 = 진동자 모드 · 경로적분 | **Ch5-05, Ch6-05** (빌딩블록) — 창발 (L3) |
| [quantum-information-distilled](https://github.com/iq-ai-lab) | 큐비트 · 정보로서의 양자 | **Ch2, Ch3** (중첩·측정) — 창발 (L3) |
| [emergent-quantum-matter-distilled](https://github.com/iq-ai-lab) | 다체 → 창발 입자 | **Ch5-06** (주기율표의 씨앗) — 창발 (L3) |
| [astrophysics-distilled](https://github.com/iq-ai-lab) | 축퇴압 · 별의 구조 | **Ch5-05~06** (양자통계) — 창발 (L4) |
| [least-action-everywhere](https://github.com/iq-ai-lab) | 경로적분이 회수되는 곳 | **Ch6-05** (최소작용) — 창발 (L6) |

> 💡 이 레포는 **"왜 세계는 이산적인가 — 중첩·불확정성·측정의 진짜 의미"** 에 집중합니다. L1 의 **classical-mechanics**(포아송·해밀턴-야코비)와 **oscillations-waves**(파동·푸리에)를 먼저 익히면 Ch4(교환자)·Ch5(슈뢰딩거)가 자연스럽습니다. 그리고 이 레포에서 심은 조화진동자·경로적분·측정 문제는 위 레이어(**L3 entanglement · QFT · 정보 · 창발물질**, **L4 천체 · 우주**, **L6 least-action**)에서 *다시, 더 깊게* 자랍니다.

---

## 📖 Reference

### 🏛️ 유도 중심의 표준
- **Principles of Quantum Mechanics** (R. Shankar, 1994) — 유도 중심의 표준, *이 레포의 골격*
- **Modern Quantum Mechanics** (J.J. Sakurai & Napolitano, 2017) — 대칭·스핀·각운동량의 깊이
- **Introduction to Quantum Mechanics** (D. Griffiths, 2018) — 친절한 입문

### 🔬 직관과 해석
- **The Feynman Lectures on Physics, Vol. III** (Feynman, 1965) — 양자의 직관(이중슬릿·스핀)
- **Lectures on Quantum Mechanics** (S. Weinberg, 2015) — 측정·해석의 엄밀함
- **Quantum Mechanics and Path Integrals** (Feynman & Hibbs, 1965) — 경로적분(→ QFT)

### 🧮 대칭·대수·계산
- **Quantum Mechanics: Symmetries** (Greiner & Müller) — $SO(3)/SU(2)$·각운동량
- **Mathematical Methods for Physicists** (Arfken, Weber, Harris, 2012) — 연산자·특수함수
- **Computational Quantum Mechanics** (Izaac & Wang, 2018) — numpy/scipy 수치 풀이

### 📐 측정·기초
- **Quantum Theory: Concepts and Methods** (A. Peres, 1995) — 측정·확률의 엄밀
- **Decoherence and the Quantum-to-Classical Transition** (Schlosshauer, 2007) — 결잃음(→ entanglement)
- **Speakable and Unspeakable in Quantum Mechanics** (J.S. Bell, 2004) — 실재론·국소성

---

<div align="center">

**⚛️ The Knowledge Tetrad**

*Physis 의 모든 문서는 지식이 제 자리를 얻는 네 가지 방식으로 검증된다 —*

**🧩 Derive** (제1원리에서 유도되는가) · **🔬 Boundary** (경계에서 살아남는가) · **🪜 Emergence** (위 레이어에서 창발하는가) · **📐 Falsify** (반증 가능한 예측을 내놓는가)

<br/>

**⭐️ 도움이 되셨다면 Star 를 눌러주세요!**

Made with ⚛️ by [IQ AI Lab](https://github.com/iq-ai-lab) · **Physis** Layer 3

<br/>

***Derive, don't accept. From the fewest principles, the widest world.***

<br/>

*"슈뢰딩거 방정식을 푸는 것과 — 무한우물의 경계조건이 $E_n\propto n^2$ 를 강제함을 손으로 유도하고 · 불확정성 $\Delta x\Delta p\ge\hbar/2$ 가 교환자 $[\hat x,\hat p]=i\hbar$ 에서 나오는 상태의 성질임을 코시-슈바르츠로 증명하며 · 각운동량 $\ell,m$ 이 $SU(2)$ 대수에서 강제됨을 사다리 연산자로 보이고 · 조화진동자가 모든 장론의 빌딩블록임을 사다리 대수로 도출하며 · 붕괴가 법칙인지 근사인지가 물리학 최대의 미해결임을 정직하게 표시하는 것 — 이 모든 '왜' 와 '어떻게' 를 직접 유도할 수 있는 것은 다르다."*

</div>

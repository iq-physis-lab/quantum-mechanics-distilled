# ⚛️ 5. 양자 중첩의 실험

양자 중첩은 미시 세계의 전유물이 아니다 — SQUID의 $10^{11}$ 개 쿠퍼 쌍이 시계방향·반시계방향 전류의 중첩을 보이고, 탄소 60개의 C₆₀ 풀러렌이 이중슬릿 간섭을 일으킨다. 그러나 계가 커질수록 중첩은 소멸한다 — 결잃음(decoherence)이 오프-대각 원소를 지수적으로 감쇠시키기 때문이다. 이 문서는 거시적 중첩의 실현 조건과 소멸 메커니즘을 정량적으로 분석한다.

---

## 🎯 핵심 질문

> **거시적 대상에서 중첩이 실현되는 조건은 무엇이고, 왜 크기가 커질수록 중첩이 소멸하는가 — 결잃음은 어떻게 중첩을 소멸시키는가?**

네 질문으로 분해한다:

1. SQUID에서 $10^{11}$ 쿠퍼 쌍의 집단적 자유도가 어떻게 양자 중첩을 보이는가?
2. C₆₀ 분자(질량 720 amu)가 왜 이중슬릿 간섭을 일으키고 야구공은 왜 못하는가?
3. 결잃음 시간 $\tau_D$는 계의 크기·분리·온도에 어떻게 의존하는가?
4. 결잃음은 "중첩을 파괴"하는가, 아니면 "중첩을 환경과의 얽힘으로 전환"하는가?

---

## 🌍 어디서 나타나나

- **SQUID (Superconducting Quantum Interference Device)**: 초전도 루프에서 플럭스 양자의 중첩. Nakamura et al. (1999)의 전하 큐비트, Friedman et al. (2000)의 플럭스 큐비트.
- **분자 간섭**: Arndt et al. (1999), Juffmann et al. (2012)의 C₆₀, C₁₀₈H₁₀₈ 등 거대 분자 이중슬릿.
- **오토모 레비탄 진동자**: 나노기계 공진기의 중첩 (O'Connell et al., 2010).
- **원자 BEC**: 수백만 개 원자의 집단적 중첩 상태 — 원자 간섭계.
- **광자 "고양이 상태"**: 결맞은 상태의 중첩 $|\alpha\rangle + |-\alpha\rangle$ — 양자 광학.

---

## 🔍 직관의 함정

**함정 1: "거시적 대상은 중첩 불가"**

"슈뢰딩거의 고양이는 살아있거나 죽어있다"는 생각 — 이것은 틀리지 않지만 이유가 틀리다. 거시적 대상이 중첩을 보이지 않는 이유는 "크다는 사실 자체"가 아니라 **환경과의 상호작용이 극히 강하기 때문**이다. SQUID가 거시적 중첩을 보이는 것은 초전도 상태에서 전자들이 환경으로부터 격리되기 때문이다.

**함정 2: "결잃음이 파동함수를 붕괴시킨다"**

결잃음은 파동함수를 붕괴시키지 않는다. 계+환경의 전체 상태는 **여전히 유니터리하게 발전**한다. 결잃음은 계의 밀도행렬에서 오프-대각 원소 — 간섭의 기반 — 를 소멸시키는 것이다. 이것은 "계가 고전처럼 보이게 만드는 과정"이지 "계가 고전이 되는 과정"이 아니다.

**함정 3: "결잃음이 측정 문제를 해결한다"**

결잃음은 왜 고전 세계가 나타나는지 (포인터 기저, 경험적 확률)를 설명하지만, "왜 특정 결과가 나오는가"의 문제 (단일 결과의 실현)를 해결하지 못한다. 붕괴의 정체는 여전히 미해결 (Ch3-05, Ch7-06).

**함정 4: "드브로이 파장이 작으면 간섭 불가"**

C₆₀의 드브로이 파장 $\lambda_{dB} = h/mv \approx 2.5$ pm (200 K에서)은 원자 크기보다 훨씬 작다. 그러나 이 파장보다 큰 슬릿 간격과 충분한 결맞음 길이가 있으면 간섭이 일어난다. 관건은 파장의 절대 크기가 아니라 **환경과의 결잃음 시간 대비 통과 시간**이다.

---

## ⚙️ 제1원리 유도

### 1단계: SQUID의 집단적 자유도와 중첩

초전도 SQUID에서 집단적 자유도는 루프를 통과하는 자기 플럭스 $\Phi$다. 플럭스는 두 값 $\Phi_L$과 $\Phi_R = \Phi_L + \Phi_0/2$ ($\Phi_0 = h/2e$는 플럭스 양자)에 해당하는 두 최솟값을 가진 이중 우물 포텐셜 속에 있다.

**유효 해밀토니안**:

$$\hat H = \frac{\hat Q^2}{2C} + \frac{(\Phi - \Phi_{\text{ext}})^2}{2L} - E_J\cos\left(\frac{2\pi\Phi}{\Phi_0}\right)$$

여기서 $\hat Q$는 플럭스에 켤레인 전하, $C$는 정전용량, $L$은 인덕턴스, $E_J$는 조셉슨 에너지. 외부 플럭스 $\Phi_{\text{ext}} = \Phi_0/2$에서 이중 우물 포텐셜은 대칭이 되고, 기저상태는

$$|0\rangle_{\text{SQUID}} = \frac{1}{\sqrt{2}}(|\circlearrowleft\rangle + |\circlearrowright\rangle)$$

— 시계방향 전류 $I_p$와 반시계방향 전류 $-I_p$의 중첩.

**터널 분리**: 두 우물 사이의 터널 연결이 에너지 분리 $\Delta E = 2t$ (터널 행렬 원소 $t$)를 만든다. 이 분리가 결잃음 시간보다 빠른 주기 $h/\Delta E$의 진동을 허용하면 중첩을 실험으로 관측할 수 있다.

**실험 조건** (Friedman et al. 2000): $I_p \approx 3\,\mu\text{A}$, $\Delta E/h \approx 6$ MHz. 이것은 $\sim 10^{11}$ 개 전자의 집단적 전류가 거시적 양자 중첩을 보임을 의미한다.

### 2단계: 분자 간섭 — C₆₀의 드브로이 파장

C₆₀의 질량 $m = 720\,\text{amu} = 1.20 \times 10^{-24}\,\text{kg}$, 온도 $T = 900$ K에서 분자빔 속도 $v \approx 190\,\text{m/s}$ (Maxwell-Boltzmann 분포의 최빈값).

**드브로이 파장**:

$$\lambda_{dB} = \frac{h}{mv} = \frac{6.626\times10^{-34}}{1.20\times10^{-24}\times190} \approx 2.9\,\text{pm}$$

이것은 C₆₀ 분자 크기($\sim 1$ nm)보다 300배 작다! 그러나 슬릿 간격 $d = 100$ nm, 슬릿-스크린 거리 $L = 1.25$ m에서 간섭 무늬 간격:

$$\Delta y = \frac{\lambda_{dB} L}{d} = \frac{2.9\times10^{-12} \times 1.25}{100\times10^{-9}} \approx 36\,\mu\text{m}$$

이 크기가 검출기의 분해능 내에 있으면 간섭무늬가 관측된다. **드브로이 파장이 슬릿 간격보다 훨씬 작아도 간섭이 가능하다.**

### 3단계: 결잃음 — 중첩에서 혼합상태로

계가 환경과 상호작용할 때 전체 상태:

$$|\Psi_{\text{total}}\rangle = |L\rangle|\epsilon_L\rangle + |R\rangle|\epsilon_R\rangle$$

(여기서 $|L\rangle, |R\rangle$은 계의 두 상태, $|\epsilon_L\rangle, |\epsilon_R\rangle$은 환경 상태.)

계의 밀도행렬 (환경에 대해 부분 트레이스):

$$\hat\rho_S = \text{Tr}_E[|\Psi_{\text{total}}\rangle\langle\Psi_{\text{total}}|]$$

$$= |L\rangle\langle L|\langle\epsilon_L|\epsilon_L\rangle + |L\rangle\langle R|\langle\epsilon_R|\epsilon_L\rangle + |R\rangle\langle L|\langle\epsilon_L|\epsilon_R\rangle + |R\rangle\langle R|\langle\epsilon_R|\epsilon_R\rangle$$

정규화 $\langle\epsilon_{L,R}|\epsilon_{L,R}\rangle = 1$이고, **오프-대각 원소의 크기**:

$$|\rho_{LR}| = |\langle\epsilon_R|\epsilon_L\rangle|$$

환경 상태 $|\epsilon_L\rangle$과 $|\epsilon_R\rangle$이 서로 직교해 갈수록 $|\rho_{LR}| \to 0$ — **결잃음의 본질**: 계가 환경을 "어느 상태에 있는지"를 각인하면, 환경 상태들이 구별되고 오프-대각 원소가 소멸한다.

### 4단계: 결잃음 시간의 정량적 추정

**환경 산란 모형** (Joos-Zeh 모형): 질량 $m_{\text{env}}$ 인 환경 입자가 계와 충돌하며 위상 정보를 얻을 때, 결잃음율:

$$\Gamma_D = \frac{1}{\tau_D} = \Lambda \left(\frac{\Delta x}{\lambda_{\text{th}}}\right)^2$$

- $\Lambda$: 환경 입자의 충돌율 (단위 시간당 충돌 수)
- $\Delta x$: 중첩되는 두 상태의 공간 분리
- $\lambda_{\text{th}} = \hbar/\sqrt{2m_{\text{env}}k_BT}$: 환경 입자의 열드브로이 파장

**물리적 의미**: 
- $\Delta x \gg \lambda_{\text{th}}$: 환경 입자가 계가 "어느 상태에 있는지" 분해할 수 있음 → 빠른 결잃음
- $\Delta x \ll \lambda_{\text{th}}$: 환경이 두 상태를 구별 못함 → 느린 결잃음

**스케일 추정**:

| 계 | $\Delta x$ | $\tau_D$ (공기 중) |
|----|-----------|-------------------|
| 전자 | 1 nm | $\sim 10^{-13}$ s |
| C₆₀ | 1 nm | $\sim 10^{-6}$ s |
| SQUID (초진공) | 1 $\mu$m | $\sim 10^{-3}$ s |
| 고양이 | 1 cm | $\sim 10^{-40}$ s |

고양이의 결잃음 시간이 우주 나이($\sim 4\times10^{17}$ s)보다 $10^{57}$ 배 짧다. **슈뢰딩거의 고양이가 역설이 아닌 이유.**

### 5단계: 결잃음 후 밀도행렬의 진화

시간 $t$에서 오프-대각 원소의 감쇠 (지수 모형):

$$\rho_{LR}(t) = \rho_{LR}(0)\,e^{-t/\tau_D}$$

$t \gg \tau_D$에서:

$$\hat\rho_S(t\to\infty) \approx P_L|L\rangle\langle L| + P_R|R\rangle\langle R|$$

이것은 **고전적 확률 분포**처럼 보인다 — $P_L$과 $P_R$의 확률로 $|L\rangle$ 또는 $|R\rangle$에 있다는 "고전적 혼합".

그러나 이것은 근사다. 전체 상태 $|\Psi_{\text{total}}\rangle$은 여전히 유니터리하게 발전하고, 오프-대각 원소는 계 자체에서 사라진 것이 아니라 계+환경의 **얽힘**으로 이동했다. 이것이 "결잃음은 붕괴를 해결하지 못한다"는 진술의 의미다. $\square$

---

## 🧪 실험·관측 증거

**Arndt et al. (1999) — C₆₀ 분자 간섭**

- 장치: 탄소 저항성 오븐에서 C₆₀ 증발 → 속도 선택기 → 100 nm 간격의 회절 격자 → 형광 스크린
- 결과: 격자 주기 $d = 100$ nm, 드브로이 파장 $\lambda_{dB} \approx 2.5$ pm에서 회절 최대점이 정확히 $\lambda_{dB}/d$ 각도에 위치
- 검증: 격자를 막으면 간섭무늬 사라짐 → 단일 입자 간섭 확인
- 가시도: $V = 14 \pm 2\%$ (기대치와 일치)

**Friedman et al. (2000) — SQUID 플럭스 큐비트**

- 계: 알루미늄 초전도 루프, 조셉슨 접합 3개
- 방법: RF SQUID의 플럭스 분광 — 라비 진동 주파수 측정
- 결과: $|\circlearrowleft\rangle$과 $|\circlearrowright\rangle$의 에너지 분리 $\Delta E \approx 6\,\mu\text{eV}$에서 결맞은 진동 관측
- 의의: $I_p \approx 2.5\,\mu\text{A}$의 집단 전류가 중첩을 보임

**O'Connell et al. (2010) — 나노기계 공진기**

- 계: 압전 나노기계 공진기 ($\omega/2\pi = 6$ GHz, 질량 $\sim 10^{-15}$ kg)
- 방법: 초전도 큐비트와 결합 → 큐비트가 공진기를 기저상태로 냉각
- 결과: 공진기를 $|0\rangle + |1\rangle$의 중첩으로 준비 → 큐비트와의 얽힘으로 확인
- 의의: 가장 무거운 양자 중첩 (그 당시)

**Juffmann et al. (2012) — C₁₆₈H₉₄F₁₅₂O₈N₄S₄ (질량 6910 amu)**

- 드브로이 파장: $\lambda_{dB} \approx 0.6$ pm
- 가시도: $V > 30\%$ (예측과 일치)
- 현재 기록 (2019): C₇₀₄H₂₉₆F₁₀₄N₁₆S₈, 질량 25,000 amu

---

## 🔬 경계

**경계 1: 어디서 중첩이 소멸하는가 — 정량적 한계**

결잃음이 빠를 조건: (a) 환경과 강한 상호작용 ($\Lambda$ 크다), (b) 두 상태의 큰 공간 분리 ($\Delta x$), (c) 높은 온도 ($\lambda_{\text{th}}$ 작다). 역으로 중첩을 유지하려면: **초진공, 극저온, 최소한의 환경 상호작용**. 양자 컴퓨터가 mK 온도의 희석 냉동기에서 작동하는 이유.

**경계 2: 결잃음 vs 붕괴 — 미해결 경계**

결잃음이 발생하면 밀도행렬이 대각화되고 고전적 혼합처럼 보인다. 그러나 "왜 특정 결과 하나만 나타나는가 (단일 결과의 실현)"는 결잃음이 답하지 못한다. 이것이 측정 문제의 핵심 — 결잃음은 "어떻게 고전처럼 보이는가"는 답하지만 "왜 하나의 결과인가"는 답하지 않는다. 미해결 (Ch3-05, Ch7-06).

**경계 3: 포인터 기저**

결잃음은 특정 기저 — **포인터 기저** — 를 선호한다. 환경과의 상호작용이 $[\hat H_{\text{int}}, \hat P_{\text{pointer}}] = 0$인 포인터 연산자 $\hat P$를 선택하고, 이 기저에서 오프-대각 원소가 빨리 소멸한다. 위치 기저가 거시적으로 포인터 기저인 이유 — 환경(공기 분자, 광자)이 위치를 "측정"하기 때문.

**경계 4: 측정 장치의 역할**

측정 장치 자체도 거대한 양자계이고, 계+장치의 얽힘이 결잃음을 가속한다. 이 관점에서 "측정"은 특별한 과정이 아니라 빠른 결잃음의 한계다 — 그러나 이것이 붕괴를 제거하는지는 여전히 논쟁 중.

---

## 🧬 횡단 원리

**결잃음과 열역학적 화살표**: 결잃음은 미시적으로 가역인 과정(유니터리 발전)에서 거시적으로 비가역적으로 보이는 효과를 낳는다. 이것은 볼츠만의 엔트로피 증가와 구조적으로 유사하다 — 시간의 화살이 양자적으로 어디서 오는가라는 깊은 질문과 연결.

**결잃음과 정보**: 계의 결맞음(오프-대각 원소)이 환경으로 "유출"되는 것은 정보의 환경으로의 이동이다. 이것이 **양자 채널**과 **양자 오류 정정**의 문제 설정 — 결잃음이 없는 이상적 채널은 양자 정보를 완벽히 전달한다.

**대칭과 결잃음**: 계의 어떤 대칭이 결잃음으로 파괴되는가 (대칭 파괴의 메커니즘)가 응집물리에서 상전이의 이해와 연결된다. 자발적 대칭 파괴에서 환경(열적 요동)이 특정 대칭 방향을 선택하는 메커니즘이 결잃음의 포인터 기저 선택과 구조적으로 유사하다.

---

## 🪜 창발

**양자→고전 전환**: 결잃음율 $\Gamma_D \propto (\Delta x/\lambda_{\text{th}})^2$의 스케일링은 거시적 대상($\Delta x \sim 1$ cm)에서 $\Gamma_D$가 우주 나이의 역수보다 엄청나게 크다는 것을 의미한다. 이것이 거시 세계의 고전성이 "창발"하는 과정 (Ch7-05, entanglement-measurement-distilled).

**양자 컴퓨터의 한계**: 큐비트의 결잃음 시간 $\tau_D$가 게이트 시간 $t_{\text{gate}}$보다 길어야 유용한 계산이 가능하다. 현재 초전도 큐비트: $\tau_D \sim 100\,\mu\text{s}$, $t_{\text{gate}} \sim 10$ ns → 약 $10^4$ 게이트 수행 가능. 결잃음이 양자 컴퓨팅의 핵심 기술적 장벽.

**우주론의 결잃음**: 인플레이션 시대의 양자 요동이 어떻게 고전적 밀도 요동으로 전환되었는가도 결잃음의 문제다 — 팽창하는 우주가 "환경" 역할을 하여 양자 요동을 고전적 구조(은하의 씨앗)로 전환했다 (cosmology-distilled, L4).

---

## 📐 예측·반증

**예측 1**: C₆₀ 간섭 가시도 $V = \frac{P_{\max}-P_{\min}}{P_{\max}+P_{\min}}$가 속도 $v$에 따라 변해야 한다. $v$가 증가하면 $\lambda_{dB} = h/mv$가 감소하고 가시도가 진동 패턴을 변경. **검증**: Arndt et al.의 속도 선택 데이터와 정확히 일치.

**예측 2**: 결잃음 시간 $\tau_D \propto (m\,v / k_B T)^2 / \Lambda$의 스케일링. 주변 기체 압력 $P$를 높이면 ($\Lambda \propto P$) 간섭 가시도가 $V \propto e^{-\Lambda t_{\text{fly}}}$로 감소해야 한다. **검증**: Hornberger et al. (2003)이 잔류 기체를 도입하여 예측과 일치함을 확인.

**예측 3**: SQUID 큐비트에서 라비 진동 주파수 $\Omega_R = \Delta E/\hbar$가 외부 플럭스 $\Phi_{\text{ext}}$에 따라 변해야 한다. 대칭점 $\Phi_{\text{ext}} = \Phi_0/2$에서 $\Delta E$가 최솟값, 그리고 분광에서 직접 측정 가능.

**반증 시도**: "양자-고전 경계가 크기(질량)의 절댓값에 의해 결정된다"고 가정하면, C₆₀(720 amu)과 같은 거대 분자의 간섭이 불가능해야 한다. 실험이 이를 반증 — 경계는 크기가 아니라 **결잃음 시간 대비 비행 시간**에 달린다.

---

## 🤔 다음 질문

중첩이 거시적으로 가능하지만 결잃음으로 소멸한다는 것을 배웠다. 이제 더 근본적인 질문으로 — 측정할 때 확률이 보른 규칙 $P = |\langle a|\psi\rangle|^2$을 따르는 이유는 무엇인가? 왜 진폭의 **제곱**인가?

**다음 문서 [01. 보른 규칙](../ch3-measurement-probability/01-born-rule.md)** 에서 이 핵심 질문에 답한다 — 확률 보존·기저 독립성이 왜 제곱을 강제하는지, 글리슨 정리의 함의를 다룬다.

---

🧩 **Principle** — 결잃음은 계+환경의 얽힘이 계의 밀도행렬 오프-대각 원소를 지수적으로 소멸시키는 과정이며, 결잃음율은 $\Gamma_D \propto (\Delta x/\lambda_{\text{th}})^2\Lambda$로 스케일링된다.

🔬 **Boundary** — 결잃음은 "고전처럼 보이게" 만들지만 단일 결과의 실현(붕괴의 정체)은 설명하지 못한다; 포인터 기저 선택과 측정 문제의 경계가 미해결로 남는다.

🪜 **Emergence** — 결잃음의 스케일링이 거시 세계의 고전성을 창발시키고, 인플레이션의 양자 요동을 고전적 밀도 요동으로 전환하며, 양자 컴퓨팅의 오류 정정 문제를 설정한다.

---

### 실험 1 — 분자 간섭: C₆₀ 드브로이 파장과 회절 패턴 시뮬레이션

```python
"""
실험 1: C₆₀ 분자 이중슬릿 간섭 시뮬레이션
드브로이 파장 계산 및 회절 격자 간섭 패턴
결잃음이 가시도에 미치는 영향
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import maxwell

# ---- 물리 상수 ----
hbar = 1.0545718e-34   # J·s
h    = 6.62607e-34     # J·s
kB   = 1.38065e-23     # J/K
amu  = 1.66054e-27     # kg

# ---- C₆₀ 물성 ----
m_C60 = 720 * amu       # kg
T_oven = 900            # K (오븐 온도)
T_env  = 300            # K (환경 온도)

# 속도 분포 (Maxwell-Boltzmann)
v_mp = np.sqrt(2 * kB * T_oven / m_C60)   # 최빈값 속도
v_range = np.linspace(50, 500, 1000)       # m/s

# 드브로이 파장 분포
lambda_dB = h / (m_C60 * v_range)

# 회절 격자 파라미터 (Arndt 1999)
d_slit = 100e-9      # 슬릿 간격 [m]
L_screen = 1.25      # 슬릿-스크린 거리 [m]
N_slits = 50         # 격자 슬릿 수 (회절 격자)

# 검출기 위치
y_screen = np.linspace(-2e-4, 2e-4, 1000)  # m

# 평균 속도에서 계산
v_mean = np.sqrt(8 * kB * T_oven / (np.pi * m_C60))
lambda_mean = h / (m_C60 * v_mean)

print(f"=== C₆₀ 분자 간섭 ===")
print(f"질량: {m_C60/amu:.0f} amu = {m_C60:.4e} kg")
print(f"오븐 온도: {T_oven} K")
print(f"평균 속도: {v_mean:.1f} m/s")
print(f"드브로이 파장 (평균 속도): {lambda_mean*1e12:.3f} pm")
print(f"슬릿 간격: {d_slit*1e9:.0f} nm")
print(f"간섭 무늬 간격: {lambda_mean*L_screen/d_slit*1e6:.2f} μm")

# ---- 회절 격자 강도 패턴 ----
def grating_intensity(y, lambda_dB, d, L, N):
    """N개 슬릿 회절 격자의 강도 패턴"""
    theta = np.arctan(y / L)
    delta = np.pi * d * np.sin(theta) / lambda_dB
    # N-슬릿 간섭: I ∝ (sin(Nδ)/sin(δ))²
    with np.errstate(divide='ignore', invalid='ignore'):
        I = np.where(np.abs(np.sin(delta)) < 1e-12,
                     float(N)**2,
                     (np.sin(N * delta) / np.sin(delta))**2)
    return I / N**2  # 정규화

# 단색 빔 (평균 속도)
I_mono = grating_intensity(y_screen, lambda_mean, d_slit, L_screen, N_slits)

# 속도 분포를 고려한 강도 (속도 평균)
# Maxwell-Boltzmann: f(v) ∝ v² exp(-mv²/2kT)
v_sample = np.linspace(100, 400, 30)
weights = v_sample**2 * np.exp(-m_C60 * v_sample**2 / (2 * kB * T_oven))
weights /= weights.sum()
I_thermal = sum(w * grating_intensity(y_screen, h/(m_C60*v), d_slit, L_screen, N_slits)
                for v, w in zip(v_sample, weights))

# ---- 결잃음 효과 ----
# 가스 산란에 의한 결잃음: 잔류 기체 압력에 따른 가시도 감소
P_gas_values = [0, 1e-5, 1e-4, 1e-3]  # mbar (잔류 기체 압력)
# 환경 분자: N₂, T=300K, σ_scatt ≈ 10^-18 m²
m_N2 = 28 * amu
v_N2 = np.sqrt(8*kB*T_env/(np.pi*m_N2))
sigma_scatt = 1e-18  # m²
L_flight = 0.5       # m (비행 거리)
t_flight = L_flight / v_mean

def decoherence_visibility(P_gas, T_env=300):
    """잔류 기체 압력에 따른 가시도 감소"""
    n_gas = P_gas / (kB * T_env)  # 기체 수밀도
    Lambda = n_gas * sigma_scatt * v_N2  # 충돌율
    # 결잃음 인자: exp(-Λ t_flight)
    return np.exp(-Lambda * t_flight)

visibilities = [decoherence_visibility(P) for P in P_gas_values]

# ---- 시각화 ----
fig = plt.figure(figsize=(15, 10))
fig.suptitle("C₆₀ 분자 간섭과 결잃음", fontsize=14, fontweight='bold')

# 드브로이 파장 vs 속도
ax1 = fig.add_subplot(2, 3, 1)
ax1.plot(v_range, lambda_dB*1e12, 'b-', lw=2)
ax1.axvline(v_mean, color='r', ls='--', lw=1.5, label=f'$v_{{mp}}$ = {v_mean:.0f} m/s')
ax1.axhline(lambda_mean*1e12, color='g', ls=':', lw=1.5, label=f'$\\lambda_{{dB}}$ = {lambda_mean*1e12:.2f} pm')
ax1.set_xlabel('속도 $v$ (m/s)')
ax1.set_ylabel('드브로이 파장 (pm)')
ax1.set_title('$\\lambda_{dB} = h/mv$')
ax1.legend(fontsize=8)
ax1.grid(alpha=0.3)

# Maxwell-Boltzmann 속도 분포
ax2 = fig.add_subplot(2, 3, 2)
f_v = v_range**2 * np.exp(-m_C60*v_range**2/(2*kB*T_oven))
f_v /= f_v.max()
ax2.fill_between(v_range, 0, f_v, alpha=0.4, color='blue')
ax2.plot(v_range, f_v, 'b-', lw=2)
ax2.axvline(v_mean, color='r', ls='--', lw=2, label=f'$\\langle v \\rangle$ = {v_mean:.0f} m/s')
ax2.set_xlabel('속도 (m/s)')
ax2.set_ylabel('확률밀도 (정규화)')
ax2.set_title(f'Maxwell-Boltzmann 분포 ({T_oven} K)')
ax2.legend(fontsize=9)
ax2.grid(alpha=0.3)

# 단색 vs 열적 간섭 패턴
ax3 = fig.add_subplot(2, 3, 3)
ax3.plot(y_screen*1e6, I_mono, 'b-', lw=1.5, label='단색 빔 ($v = \\langle v \\rangle$)', alpha=0.8)
ax3.plot(y_screen*1e6, I_thermal, 'r-', lw=2, label='열적 빔 (속도 평균)')
ax3.set_xlabel('스크린 위치 y ($\\mu$m)')
ax3.set_ylabel('강도 (정규화)')
ax3.set_title(f'회절 패턴 (슬릿: {d_slit*1e9:.0f} nm, N={N_slits})')
ax3.legend(fontsize=9)
ax3.grid(alpha=0.3)
ax3.set_xlim(-150, 150)

# 결잃음 가시도 vs 기체 압력
ax4 = fig.add_subplot(2, 3, 4)
P_fine = np.logspace(-7, -2, 100)  # mbar
V_fine = [decoherence_visibility(P) for P in P_fine]
ax4.semilogx(P_fine*1e3, V_fine, 'b-', lw=2)
for P, V in zip(P_gas_values[1:], visibilities[1:]):
    ax4.scatter([P*1e3], [V], s=80, zorder=5)
    ax4.annotate(f'V={V:.3f}', (P*1e3, V), textcoords="offset points", xytext=(5,5), fontsize=9)
ax4.set_xlabel('잔류 기체 압력 (μbar)')
ax4.set_ylabel('가시도 V')
ax4.set_title('결잃음: 기체 산란으로 가시도 감소\n$V = e^{-\\Lambda t_{\\rm flight}}$')
ax4.axhline(1.0, color='gray', ls='--', lw=1)
ax4.grid(alpha=0.3, which='both')
ax4.set_ylim(0, 1.1)

# 결잃음 시간 스케일링 vs 분리 거리
ax5 = fig.add_subplot(2, 3, 5)
Delta_x = np.logspace(-12, 0, 300)  # m: 1pm ~ 1m
# 공기 중 (P=1bar, T=300K): Lambda ≈ 10^10 /s
Lambda_air = 1e10  # s^-1
lambda_th_air = hbar / np.sqrt(2 * m_C60 * kB * T_env)  # C₆₀의 열드브로이 파장
tau_D = 1 / (Lambda_air * (Delta_x / lambda_th_air)**2)

ax5.loglog(Delta_x*1e12, tau_D, 'b-', lw=2)
# 스케일 기준점
ref_points = {
    '전자 (1nm)': (1e-9, 1/(Lambda_air*(1e-9/lambda_th_air)**2)),
    'C₆₀ (1nm)': (1e-9, 1e-6),  # 예시값
    '고양이 (1cm)': (1e-2, 1/(Lambda_air*(1e-2/lambda_th_air)**2)),
}
for label, (dx, td) in ref_points.items():
    ax5.scatter([dx*1e12], [td], s=100, zorder=5)
    ax5.annotate(label, (dx*1e12, td), textcoords="offset points", xytext=(5,5), fontsize=8)

ax5.axhline(4.3e17, color='orange', ls='--', lw=1, label='우주 나이')
ax5.axhline(1e0, color='gray', ls='--', lw=1, label='1초')
ax5.set_xlabel('공간 분리 $\\Delta x$ (pm)')
ax5.set_ylabel('결잃음 시간 $\\tau_D$ (s)')
ax5.set_title('결잃음 스케일링\n$\\tau_D \\propto (\\lambda_{th}/\\Delta x)^2 / \\Lambda$')
ax5.legend(fontsize=8)
ax5.grid(alpha=0.3, which='both')

# 밀도행렬 오프-대각 원소 감쇠
ax6 = fig.add_subplot(2, 3, 6)
t_arr = np.linspace(0, 5, 300)  # 단위: τ_D
# 다양한 초기 결맞음
for rho_init, color, label in [(1.0, 'blue', '순수 중첩 |ρ₀|=1'),
                                (0.7, 'green', '부분 결잃음 |ρ₀|=0.7'),
                                (0.3, 'orange', '|ρ₀|=0.3')]:
    rho_t = rho_init * np.exp(-t_arr)  # 단위: τ_D
    ax6.plot(t_arr, rho_t, '-', color=color, lw=2, label=label)

ax6.axhline(0.1, color='gray', ls='--', lw=1, label='|ρ|=0.1 (고전적)')
ax6.set_xlabel('시간 $t / \\tau_D$')
ax6.set_ylabel('오프-대각 원소 $|\\rho_{LR}(t)|$')
ax6.set_title('결잃음: $|\\rho_{LR}(t)| = |\\rho_0| e^{-t/\\tau_D}$')
ax6.legend(fontsize=9)
ax6.grid(alpha=0.3)
ax6.set_ylim(0, 1.1)

plt.tight_layout()
plt.savefig('ch2_05_decoherence.png', dpi=150, bbox_inches='tight')
plt.show()

print(f"\n=== 결잃음 스케일 ===")
print(f"C₆₀ 열드브로이 파장 (공기 분자 기준): {lambda_th_air*1e12:.3f} pm")
print(f"\n가시도 (잔류 기체 압력별):")
for P, V in zip(P_gas_values, visibilities):
    print(f"  P = {P*1000:.5f} mbar: V = {V:.6f}")
```

### 실험 2 — SQUID 플럭스 큐비트: 결잃음과 라비 진동

```python
"""
실험 2: SQUID 플럭스 큐비트 모델
이중 우물 포텐셜에서의 라비 진동 및 결잃음 감쇠
집단 자유도(플럭스)의 양자 중첩 시뮬레이션
"""
import numpy as np
import matplotlib.pyplot as plt

# ---- SQUID 유효 2준위 모델 ----
# |↑⟩ = |시계방향 전류⟩, |↓⟩ = |반시계방향 전류⟩
# H = -ε σz/2 - Δ σx/2 (에너지 편향 ε, 터널 진동 Δ)

hbar = 1.0545718e-34   # J·s
e    = 1.60218e-19     # C
Phi0 = h_const = 6.62607e-34 / (2*e)  # 플럭스 양자

# 실험 파라미터 (Friedman et al. 2000 참고)
Ip = 2.5e-6      # A (지속 전류)
Phi_ext_arr = np.linspace(0.45, 0.55, 500)  # Φ_ext / Φ₀
Delta_over_h = 6e6   # Hz (터널 분리 주파수)
Delta = 6.626e-34 * Delta_over_h  # J

def squid_hamiltonian(epsilon, Delta):
    """SQUID 유효 해밀토니안 (2×2 행렬)"""
    return np.array([[-epsilon/2, -Delta/2],
                     [-Delta/2,   epsilon/2]])

# 플럭스에 따른 에너지 편향
# ε = 2Ip * (Φ_ext - Φ₀/2) / ℏ (근사)
epsilon_scale = 2 * Ip * Phi0  # J/Φ₀

print("=== SQUID 플럭스 큐비트 ===")
print(f"지속 전류 Ip = {Ip*1e6:.1f} μA")
print(f"터널 분리 Δ/h = {Delta_over_h/1e6:.1f} MHz")

# 에너지 준위 vs 외부 플럭스
E_plus  = np.zeros(len(Phi_ext_arr))
E_minus = np.zeros(len(Phi_ext_arr))

for i, Phi_ext in enumerate(Phi_ext_arr):
    epsilon = epsilon_scale * (Phi_ext - 0.5) / (1.6e-34)  # 정규화 (단위 조정 단순화)
    # 에너지 준위: E± = ±√(ε²+Δ²)/2
    eps_phys = 2 * Ip * Phi0 * (Phi_ext - 0.5)
    E_plus[i]  =  np.sqrt(eps_phys**2 + Delta**2) / 2
    E_minus[i] = -np.sqrt(eps_phys**2 + Delta**2) / 2

# ---- 라비 진동 (대칭점 Φ_ext = Φ₀/2) ----
# 대칭점: ε=0, H = -Δ σx /2
# |↑⟩ = (|+⟩ + |-⟩)/√2, 초기 상태 |↑⟩에서 시간 발전
t_arr = np.linspace(0, 5e-7, 1000)  # s (500 ns)
omega_R = Delta / hbar               # 라비 주파수

# P(↑,t) = cos²(Ω_R t/2) (대칭점에서)
P_up_noDeco = np.cos(omega_R * t_arr / 2)**2

# 결잃음 포함: P(↑,t) = 1/2 + (1/2)cos(Ω_R t) exp(-t/T₂)
T2_values = [1e-7, 5e-8, 2e-8, 1e-8]  # s

# ---- 간섭 가시도 vs 분리 거리 (스케일링) ----
hbar_val = 1.0545718e-34
kB_val   = 1.38065e-23
m_env    = 28 * 1.66054e-27  # N₂
T_val    = 300  # K
lambda_th_env = hbar_val / np.sqrt(2 * m_env * kB_val * T_val)

Delta_x_arr = np.logspace(-11, -1, 200)  # m
Lambda_val  = 1e9  # 충돌율 (s^-1)
tau_D_arr   = 1 / (Lambda_val * (Delta_x_arr / lambda_th_env)**2)

# ---- 시각화 ----
fig, axes = plt.subplots(2, 2, figsize=(13, 10))
fig.suptitle("SQUID 플럭스 큐비트: 중첩과 결잃음", fontsize=13, fontweight='bold')

# 에너지 준위 vs 플럭스
ax = axes[0, 0]
ax.plot(Phi_ext_arr, E_plus / (6.626e-34 * 1e6), 'b-', lw=2, label='$E_+$')
ax.plot(Phi_ext_arr, E_minus / (6.626e-34 * 1e6), 'r-', lw=2, label='$E_-$')
ax.axvline(0.5, color='gray', ls='--', lw=1, label='대칭점 $\\Phi_{ext}/\\Phi_0 = 1/2$')
ax.set_xlabel('$\\Phi_{ext}/\\Phi_0$')
ax.set_ylabel('에너지 (MHz·h 단위)')
ax.set_title('SQUID 에너지 준위\n$E_\\pm = \\pm\\sqrt{\\varepsilon^2+\\Delta^2}/2$')
ax.legend(fontsize=9)
ax.grid(alpha=0.3)
ax.annotate(f'$\\Delta/h = {Delta_over_h/1e6:.1f}$ MHz', 
            xy=(0.5, Delta/(2*6.626e-34*1e6)),
            xytext=(0.52, Delta/(6.626e-34*1e6)*0.8),
            arrowprops=dict(arrowstyle='->', color='black'),
            fontsize=9)

# 결잃음 없는 라비 진동
ax = axes[0, 1]
ax.plot(t_arr*1e9, P_up_noDeco, 'k-', lw=2, label='결잃음 없음')
colors_deco = ['blue', 'green', 'orange', 'red']
for T2, color in zip(T2_values, colors_deco):
    P_deco = 0.5 + 0.5 * np.cos(omega_R * t_arr) * np.exp(-t_arr/T2)
    ax.plot(t_arr*1e9, P_deco, '-', color=color, lw=1.5, alpha=0.8,
            label=f'$T_2 = {T2*1e9:.0f}$ ns')
ax.set_xlabel('시간 (ns)')
ax.set_ylabel('$P(\\uparrow, t)$')
ax.set_title(f'라비 진동 ($\\Omega_R/2\\pi = {omega_R/(2*np.pi)/1e6:.1f}$ MHz)\n결잃음 $T_2$ 감쇠')
ax.legend(fontsize=8)
ax.grid(alpha=0.3)
ax.set_ylim(-0.05, 1.1)

# 결잃음 시간 스케일링
ax = axes[1, 0]
ax.loglog(Delta_x_arr*1e9, tau_D_arr, 'b-', lw=2, label='$\\tau_D \\propto (\\lambda_{th}/\\Delta x)^2$')
# 참조점
refs = [
    ('전자 1nm', 1e-9, 1/(Lambda_val*(1e-9/lambda_th_env)**2), '^'),
    ('C₆₀ 1nm', 1e-9, 1e-6, 's'),
    ('분자 100nm', 100e-9, 1/(Lambda_val*(100e-9/lambda_th_env)**2), 'o'),
]
for label, dx, td, marker in refs:
    ax.scatter([dx*1e9], [td], marker=marker, s=80, zorder=5)
    ax.annotate(label, (dx*1e9, td), textcoords='offset points', xytext=(5,5), fontsize=8)
ax.axhline(1e-6, color='gray', ls='--', lw=1, label='1 μs')
ax.axhline(1e0,  color='orange', ls='--', lw=1, label='1 s')
ax.set_xlabel('공간 분리 $\\Delta x$ (nm)')
ax.set_ylabel('결잃음 시간 $\\tau_D$ (s)')
ax.set_title('결잃음 스케일링\n$\\tau_D^{-1} = \\Lambda (\\Delta x/\\lambda_{th})^2$')
ax.legend(fontsize=8)
ax.grid(alpha=0.3, which='both')

# 밀도행렬 진화
ax = axes[1, 1]
t_norm = np.linspace(0, 3, 300)
for decay, label, color in [(1.0, '완전 결잃음', 'blue'),
                              (0.3, '부분 결잃음', 'green'),
                              (0.0, '결잃음 없음', 'red')]:
    rho_diag = 0.5 + 0.5*(1-decay)*np.ones_like(t_norm)  # 단순화
    rho_offdiag = 0.5 * np.exp(-decay * t_norm)
    ax.plot(t_norm, rho_offdiag, '-', color=color, lw=2, label=label + f' (γ={decay})')

t_ex = np.linspace(0, 3, 300)
ax.plot(t_ex, 0.5*np.exp(-t_ex), 'b-', lw=2.5, label='지수 감쇠 $e^{-t/\\tau_D}$/2')
ax.fill_between(t_ex, 0, 0.5*np.exp(-t_ex), alpha=0.2)
ax.axhline(0.0, color='black', lw=0.5)
ax.set_xlabel('시간 $t / \\tau_D$')
ax.set_ylabel('$|\\rho_{LR}(t)|$')
ax.set_title('오프-대각 원소 감쇠\n중첩 → 혼합상태')
ax.legend(fontsize=9)
ax.grid(alpha=0.3)
ax.set_ylim(-0.02, 0.55)
ax.text(1.5, 0.4, '결맞음 (간섭 가능)', ha='center', fontsize=9, color='blue')
ax.text(2.5, 0.02, '혼합상태 (고전적)', ha='center', fontsize=9, color='gray')

plt.tight_layout()
plt.savefig('ch2_05_squid_decoherence.png', dpi=150, bbox_inches='tight')
plt.show()

print(f"\n대칭점에서 라비 주파수: {omega_R/(2*np.pi)/1e6:.1f} MHz")
print(f"라비 진동 주기: {2*np.pi/omega_R*1e9:.0f} ns")
print(f"\n환경 열드브로이 파장 (N₂, 300K): {lambda_th_env*1e12:.3f} pm")
```

---

## 📝 연습문제

---

**문제 1 (기초)** — 결잃음 시간 추정

공기 중 (압력 $P = 10^5$ Pa, 온도 $T = 300$ K, 주성분 N₂)에서 다음 계의 결잃음 시간 $\tau_D$를 추정하라. 환경 충돌율 $\Lambda = n_{\text{gas}} \sigma_{\text{scatt}} v_{\text{th}}$ ($\sigma_{\text{scatt}} \approx 10^{-18}$ m², N₂ 열속도 $v_{\text{th}} = \sqrt{8k_BT/\pi m_{N_2}}$), 결잃음율 $\Gamma_D = \Lambda(\Delta x/\lambda_{\text{th}})^2$. (a) 전자, $\Delta x = 1$ nm. (b) C₆₀, $\Delta x = 1$ nm. (c) 단백질 분자 (질량 $10^5$ amu), $\Delta x = 10$ nm. (d) 유리구슬 (질량 $10^{-9}$ g), $\Delta x = 10\,\mu$m.

<details>
<summary>해설 펼치기</summary>

공통 값:
- $n_{\text{gas}} = P/(k_BT) = 10^5/(1.38\times10^{-23}\times300) \approx 2.4\times10^{25}$ m$^{-3}$
- $v_{\text{th,N₂}} = \sqrt{8\times1.38\times10^{-23}\times300/(\pi\times28\times1.66\times10^{-27})} \approx 476$ m/s
- $\Lambda = 2.4\times10^{25} \times 10^{-18} \times 476 \approx 1.1\times10^{10}$ s$^{-1}$
- $\lambda_{\text{th,N₂}} = \hbar/\sqrt{2m_{N_2}k_BT} = 1.055\times10^{-34}/\sqrt{2\times4.65\times10^{-26}\times4.14\times10^{-21}} \approx 1.7\times10^{-11}$ m

(a) 전자, $\Delta x = 1$ nm: $\Gamma_D = 1.1\times10^{10} \times (10^{-9}/1.7\times10^{-11})^2 = 1.1\times10^{10} \times 3500 \approx 3.8\times10^{13}$ s$^{-1}$. $\tau_D \approx 2.6\times10^{-14}$ s.

(b) C₆₀, $\Delta x = 1$ nm: $m = 720$ amu이지만 $\lambda_{\text{th}}$는 환경(N₂)의 파장이 아니라 환경이 계를 "구별할 수 있는" 능력이므로, $\lambda_{\text{th}}$ = 환경 산란 파장 $\sim 17$ pm. $\tau_D \sim 2.6\times10^{-14}$ s (전자와 비슷 — 두 계 모두 $\Delta x = 1$ nm이고 환경은 같으므로).

(c) 단백질 $10^5$ amu, $\Delta x = 10$ nm: $\Gamma_D = 1.1\times10^{10} \times (10^{-8}/1.7\times10^{-11})^2 \approx 3.8\times10^{16}$ s$^{-1}$. $\tau_D \approx 2.6\times10^{-17}$ s.

(d) 유리구슬 $10^{-9}$ g = $10^{-12}$ kg, $\Delta x = 10\,\mu$m: $\Gamma_D = 1.1\times10^{10} \times (10^{-5}/1.7\times10^{-11})^2 \approx 3.8\times10^{22}$ s$^{-1}$. $\tau_D \approx 2.6\times10^{-23}$ s. 우주 나이의 $\sim 10^{-41}$ 배.

결론: 계의 크기(분리 거리)가 환경의 열드브로이 파장보다 훨씬 크면 결잃음이 순식간에 일어난다.
</details>

---

**문제 2 (심화)** — Hornberger 결잃음 실험 분석

Hornberger et al., *Phys. Rev. Lett.* **90**, 160401 (2003): C₇₀ 분자 간섭계에 알려진 양의 잔류 기체(He)를 도입하여 결잃음을 정량적으로 측정했다. (a) 기체 압력 $P$에 따른 가시도 $V(P)$의 이론 예측: $V(P) = V_0 \exp(-n\sigma_{\text{eff}}L)$, 여기서 $n = P/k_BT$, $\sigma_{\text{eff}}$는 유효 산란 단면, $L$은 비행 길이. $\sigma_{\text{eff}}$를 결잃음 물리와 연결하라. (b) 실험 데이터: $V_0 = 40\%$, $P = 10^{-5}$ mbar에서 $V \approx 15\%$. 이로부터 $\sigma_{\text{eff}}$를 추정하라. (c) 이 결과가 "기체 충돌이 경로 정보를 기록한다"는 물리적 그림과 어떻게 일치하는가?

<details>
<summary>해설 펼치기</summary>

(a) 결잃음 물리와의 연결: $\sigma_{\text{eff}}$는 단순한 기하학적 단면이 아니라, 환경 입자가 충돌 후 계의 두 상태($L$과 $R$ 경로)를 "구별"하는 정도를 인코딩한다. 구체적으로: $\sigma_{\text{eff}} = \int d^2b\,(1 - |M(b)|^2)$, 여기서 $M(b)$는 충격 파라미터 $b$에서의 진폭 오버랩 $\langle\epsilon_R|\epsilon_L\rangle$. 환경이 두 경로를 완벽히 구별하면 $|M| = 0$이고 $\sigma_{\text{eff}} \to \sigma_{\text{geom}}$. 부분 구별이면 $\sigma_{\text{eff}} < \sigma_{\text{geom}}$.

(b) $V(P)/V_0 = e^{-n\sigma_{\text{eff}}L}$에서: $15/40 = e^{-n\sigma L}$. $n = 10^{-5}\,\text{mbar}/(k_BT) = 10^{-3}\,\text{Pa}/4.14\times10^{-21}\,\text{J} \approx 2.4\times10^{17}$ m$^{-3}$. $L \approx 0.5$ m. $-\ln(0.375) = n\sigma L = 2.4\times10^{17}\times\sigma\times0.5$. $\sigma_{\text{eff}} = 0.98/(1.2\times10^{17}) \approx 8\times10^{-18}$ m$^2 \approx 80$ Å$^2$. 이것은 C₇₀의 기하학적 단면 $\sim 100$ Å$^2$보다 약간 작다 — 일부 충돌이 "부분적" 경로 정보만 기록함.

(c) 물리적 그림: He 원자가 C₇₀와 충돌할 때, 충돌 후 He의 운동 상태가 C₇₀가 경로 L 또는 R에 있었는지에 따라 미묘하게 달라진다. 이 달라짐이 "경로 정보"다. He가 주변 공간(환경)으로 퍼져나가면 이 정보는 회수 불가능해지고, 두 경로의 결맞음 $\langle\epsilon_R|\epsilon_L\rangle$이 감소한다. 결잃음 = 경로 정보의 환경으로의 비가역적 확산.
</details>

---

**문제 3 (논문 비평)** — 측정 문제와 결잃음의 한계

Schlosshauer, *Rev. Mod. Phys.* **76**, 1267 (2004)을 참고하여: (a) "환경 유도 초선택"(einselection)이란 무엇이고, 어떻게 포인터 기저가 선택되는가? (b) Zurek의 주장: 결잃음이 "존재론적 붕괴"를 필요로 하지 않고 고전 세계의 출현을 설명한다. 이 주장의 강점과 약점을 각각 두 가지씩 서술하라. (c) "단일 결과 문제" (왜 나는 하나의 결과를 경험하는가)에 결잃음이 답하지 못하는 이유를 한 문단으로 서술하고, 이 미해결 문제가 어떤 방향의 연구로 이어지는지 예시를 들라.

<details>
<summary>해설 펼치기</summary>

(a) 환경 유도 초선택(einselection): 환경과의 상호작용 해밀토니안 $\hat H_{\text{int}}$이 특정 기저 $\{|\text{pointer}_n\rangle\}$을 선호한다. 이 포인터 기저에서는 오프-대각 원소가 빠르게 소멸하지만, 대각 원소는 보존된다. 즉 환경이 "어떤 기저에서 계를 측정하는지"를 결정하여, 그 기저가 고전적으로 관측되는 변수가 된다. 위치가 포인터 기저인 이유: 산란 상호작용($H_{\text{int}} \propto V(|r - r_{\text{env}}|)$)이 위치에 대각이기 때문.

(b) 강점: ① 별도의 "붕괴 메커니즘"이나 특별한 역할을 하는 "측정자"를 도입하지 않고, 유니터리 역학만으로 고전적 행동의 출현을 설명한다. ② 포인터 기저, 결맞음 길이, 고전-양자 경계의 크기 의존성 등 정량적으로 검증 가능한 예측을 제공한다.

약점: ① 단일 결과 문제를 해결하지 못한다 — 결잃음 후에도 전체 상태 $|\Psi\rangle$는 계+환경의 얽힘 중첩이고, "왜 나는 하나의 결과를 경험하는가"는 답이 없다. ② 순환 논리의 위험: 확률을 설명하기 위해 이미 확률 개념이 들어간 "대부분의 가지"라는 논리에 의존하면 순환.

(c) 단일 결과 문제: 결잃음 후 계의 밀도행렬 $\hat\rho_S$가 대각화되어 "50% 확률로 $|L\rangle$, 50% 확률로 $|R\rangle$"처럼 보인다. 그러나 전체 상태 $|\Psi\rangle$는 $\frac{1}{\sqrt 2}(|L\rangle|\epsilon_L\rangle + |R\rangle|\epsilon_R\rangle)$ — 여전히 중첩이다. 내가 실제로 $L$을 관측했을 때, 내 의식은 왜 $R$에 있는 "나"를 경험하지 않는가? 결잃음은 이 질문에 답하지 않는다. 이어지는 연구 방향: 다세계 해석에서 각 "가지"의 실재성과 Everett 확률의 정당화(Deutsch-Wallace), 파일럿파(드브로이-봄) 해석에서의 유일 결과, 객관적 붕괴 이론(GRW, Penrose의 중력 붕괴), 관계적 양자역학(Rovelli), 큐-베이즈주의(QBism) 등이 각각 다른 방식으로 이 문제에 접근한다.
</details>

---

<div align="center">

[◀ 이전: 브라-켓과 내적](./04-bra-ket-inner-product.md) · [🏠 README](../README.md) · [다음: 보른 규칙 ▶](../ch3-measurement-probability/01-born-rule.md)

</div>

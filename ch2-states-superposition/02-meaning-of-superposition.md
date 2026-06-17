# ⚛️ 2. 중첩의 진짜 의미

$|\psi\rangle = \alpha|0\rangle + \beta|1\rangle$은 "0이면서 동시에 1"인가 — 이 문서는 이 질문의 오류를 정밀하게 교정한다. 중첩은 측정 **전** 무규정(indeterminate) 상태이며, "동시에 둘"도 "번갈아 둘"도 아니다. 그리고 같은 상태벡터가 기저의 선택에 따라 "중첩"이기도 하고 "고유상태"이기도 한다.

---

## 🎯 핵심 질문

> **$|\psi\rangle = \alpha|0\rangle + \beta|1\rangle$ 은 측정 전 무엇을 뜻하는가 — 그리고 왜 "동시에 둘"은 틀린 표현인가?**

세 질문으로 나눈다:

1. "무규정"이란 정확히 무엇을 뜻하는가? 단순히 "우리가 모른다"는 인식론적 주장인가, 아니면 상태 자체의 성질인가?
2. 기저를 바꾸면 같은 상태가 "중첩이 아닌" 상태가 된다 — 이것은 모순인가?
3. 양자 지우개(quantum eraser)와 약한 측정은 "중첩의 실재성"에 무엇을 말하는가?

---

## 🌍 어디서 나타나나

- **양자 컴퓨터의 큐비트**: 하다마드 게이트가 $|0\rangle \to \frac{1}{\sqrt{2}}(|0\rangle + |1\rangle)$로 만드는 이 상태는 $z$-기저에서는 중첩이지만 $x$-기저에서는 $|+\rangle$이라는 단일 고유상태.
- **중성원자 시계**: $|F=3, m_F=0\rangle$과 $|F=4, m_F=0\rangle$의 Ramsey 중첩이 세슘 원자 시계의 핵심. 중첩 상태가 마이크로파 펄스 사이에 "무규정" 상태로 자유 발전.
- **광자의 편광 중첩**: 수평편광 $|H\rangle$과 수직편광 $|V\rangle$의 중첩이 대각편광. 이를 대각 기저로 측정하면 단일 고유상태 — 중첩 여부는 기저에 달렸다.
- **이중슬릿에서의 경로 중첩**: "입자가 어느 경로를 지나는가"는 측정 전 무규정 — 두 경로 모두를 지나지도, 한 경로를 지나지도 않는다.
- **슈뢰딩거의 고양이 사고실험**: 거시적 중첩의 역설 — 그러나 실제로는 결잃음이 중첩을 순식간에 소멸시킨다 (Ch2-05).

---

## 🔍 직관의 함정

**함정 1: "중첩 = 동시에 둘"**

$|+\rangle = \frac{1}{\sqrt{2}}(|0\rangle + |1\rangle)$이 "0이면서 동시에 1"이라는 표현은 두 가지 이유로 틀리다.

첫째, $|0\rangle$을 "$z$-방향 스핀 업", $|1\rangle$을 "$z$-방향 스핀 다운"이라 하면, $|+\rangle$은 $x$-방향 스핀 업이라는 **확정된 성질**을 가진다. "0이면서 1"이라는 표현은 이 확정성을 놓친다.

둘째, "$z$-방향 값이 0인가 1인가"는 측정 전 규정되지 않는다. 이것은 "우리가 모른다"(ignorance)가 아니라 **물리적 실재에 해당하는 값이 존재하지 않음**이다. 벨 부등식의 위반(Ch1-05)이 이 해석을 뒷받침한다.

**함정 2: "중첩은 기저 독립적 개념이다"**

$|+\rangle = \frac{1}{\sqrt{2}}(|0\rangle + |1\rangle)$은 $\{|0\rangle, |1\rangle\}$ 기저에서 중첩이지만, $\{|+\rangle, |-\rangle\}$ 기저에서는 단일 기저벡터다. **중첩은 기저 선택에 상대적인 개념**이다. "이 입자는 중첩 상태다"라는 절대적 서술은 의미가 없다.

**함정 3: "확률은 우리의 무지를 반영한다"**

"동전을 던지면 앞면 또는 뒷면이지만 아직 보지 않았을 뿐"이라는 **고전적 확률**(epistemic)과 달리, 양자 중첩의 확률은 **존재론적(ontic)**이다. 측정 전 $z$-방향 스핀 값은 "실제로 0 또는 1인데 모를 뿐"이 아니다. 이것을 가정하면 벨 부등식을 위반하지 않는 숨은변수 이론이 필요하고, 이는 실험적으로 배제된다.

**함정 4: "중첩과 혼합상태는 같다"**

$|\psi\rangle = \frac{1}{\sqrt{2}}(|0\rangle + |1\rangle)$의 순수 중첩과, "50% 확률로 $|0\rangle$, 50% 확률로 $|1\rangle$인" 혼합상태(통계적 앙상블)는 **다르다**. 혼합상태는 $\hat\rho = \frac{1}{2}|0\rangle\langle 0| + \frac{1}{2}|1\rangle\langle 1|$로 표현되고, 이와 순수상태 $\hat\rho = |\psi\rangle\langle\psi|$는 같은 $z$-방향 측정 결과를 주지만 **간섭 실험**에서 구별된다.

---

## ⚙️ 제1원리 유도

### 1단계: 상태벡터와 관측가능량의 관계

관측가능량 $\hat A$는 에르미트 연산자(Ch2-03)이고, 그 고유방정식은

$$\hat A |a_n\rangle = a_n|a_n\rangle$$

고유값 $a_n$이 실수이고 고유벡터 $\{|a_n\rangle\}$이 힐베르트 공간의 완전 정규직교 기저를 이룬다 (스펙트럼 정리, Ch2-03).

임의의 상태를 이 기저로 전개:

$$|\psi\rangle = \sum_n c_n|a_n\rangle, \qquad c_n = \langle a_n|\psi\rangle$$

### 2단계: "무규정"의 정확한 정의

보른 규칙(Ch3-01)에 의해, $\hat A$를 측정하면 값 $a_n$이 나올 확률은

$$P(a_n) = |c_n|^2 = |\langle a_n|\psi\rangle|^2$$

이다. 이제 "무규정"의 뜻을 정확히 정의한다:

> **정의** — 상태 $|\psi\rangle$에서 관측가능량 $\hat A$의 값이 **규정되어 있다(definite)**면 $|\psi\rangle$는 $\hat A$의 고유상태이다. 즉 $\hat A|\psi\rangle = a|\psi\rangle$인 $a$가 존재한다.

역으로, $|\psi\rangle$가 $\hat A$의 고유상태가 아니면, 적어도 두 개의 $c_n \ne 0$이 있고, 이때 $\hat A$의 값은 **어떤 확정된 값도 아니다** — 측정 전 $\hat A$의 값은 무규정(indeterminate)이다.

"무규정"은 인식론적 무지가 아니다. **만약** 측정 전 확정된 값이 있었다면(숨은변수 이론), $P(a_n)$의 구조에서 벨 부등식(또는 켄첸-슈페커 정리)을 위반하지 않아야 하는데, 실험은 이를 위반한다.

### 3단계: 기저 의존성의 유도

구체적 예: 스핀-½ 입자의 두 기저

$$z\text{-기저}: \{|0\rangle \equiv |+z\rangle,\ |1\rangle \equiv |-z\rangle\}$$
$$x\text{-기저}: \{|+\rangle \equiv |+x\rangle,\ |-\rangle \equiv |-x\rangle\}$$

두 기저의 관계:

$$|+x\rangle = \frac{1}{\sqrt{2}}(|+z\rangle + |-z\rangle), \qquad |-x\rangle = \frac{1}{\sqrt{2}}(|+z\rangle - |-z\rangle)$$

역변환:

$$|+z\rangle = \frac{1}{\sqrt{2}}(|+x\rangle + |-x\rangle), \qquad |-z\rangle = \frac{1}{\sqrt{2}}(|+x\rangle - |-x\rangle)$$

이제 상태 $|\psi\rangle = |+x\rangle$을 생각하자.

**$z$-기저에서의 전개:**

$$|+x\rangle = \frac{1}{\sqrt{2}}|+z\rangle + \frac{1}{\sqrt{2}}|-z\rangle$$

→ $\hat S_z$ 의 값은 무규정. $P(+\frac\hbar 2) = P(-\frac\hbar 2) = \frac{1}{2}$.

**$x$-기저에서의 전개:**

$$|+x\rangle = 1 \cdot |+x\rangle + 0 \cdot |-x\rangle$$

→ $\hat S_x$의 값은 $+\frac\hbar 2$로 **확정**. 이 기저에서 $|+x\rangle$은 고유상태이므로 중첩이 아니다.

**결론**: 같은 상태벡터 $|+x\rangle$가 $z$-기저에서는 중첩이고 $x$-기저에서는 고유상태다. **중첩 여부는 기저 선택에 달린 관계적 개념**이지, 상태 자체의 절대적 성질이 아니다. $\square$

### 4단계: 순수상태와 혼합상태의 구별

순수 중첩 $|\psi\rangle = \frac{1}{\sqrt{2}}(|0\rangle + |1\rangle)$의 밀도행렬:

$$\hat\rho_{\text{pure}} = |\psi\rangle\langle\psi| = \frac{1}{2}\begin{pmatrix}1 & 1\\ 1 & 1\end{pmatrix}$$

혼합상태 ("50/50으로 0이거나 1"): 

$$\hat\rho_{\text{mixed}} = \frac{1}{2}|0\rangle\langle 0| + \frac{1}{2}|1\rangle\langle 1| = \frac{1}{2}\begin{pmatrix}1 & 0\\ 0 & 1\end{pmatrix}$$

두 상태의 차이:

$$\hat\rho_{\text{pure}}^2 = \hat\rho_{\text{pure}} \qquad \text{(순수상태: } \text{Tr}[\hat\rho^2] = 1\text{)}$$
$$\hat\rho_{\text{mixed}}^2 = \frac{1}{4}\mathbb{1} \qquad \text{(혼합상태: } \text{Tr}[\hat\rho^2] = \frac{1}{2} < 1\text{)}$$

**오프-대각 원소 $\rho_{01}$** 이 순수 중첩에서는 $\frac{1}{2} \ne 0$이지만 혼합상태에서는 0이다. 이 원소가 **결맞음(coherence)**의 척도이며, **간섭 실험에서만 두 상태가 구별된다.** $\square$

### 5단계: 고유상태에서의 "중첩 없음"의 의미

만약 $|\psi\rangle = |a_1\rangle$ (고유상태)이라면:

$$\hat A|a_1\rangle = a_1|a_1\rangle \quad \Rightarrow \quad P(a_1) = 1,\ P(a_n) = 0\ (n \ne 1)$$

측정은 항상 $a_1$을 준다. 이 경우 "중첩이 없다"의 의미는 명확하다: $\hat A$-기저에서 하나의 항만 있다. 그러나 **다른 관측가능량** $\hat B$에 대해서는 $|a_1\rangle$이 여러 $|b_n\rangle$의 중첩일 수 있다 — "중첩이 없다"는 항상 특정 기저/관측가능량에 상대적이다. $\square$

---

## 🧪 실험·관측 증거

**Ramsey 간섭 (원자 시계)**: 두 마이크로파 펄스 사이에 원자가 두 에너지 준위의 중첩 상태로 자유 발전한다. 발전 시간 $T$ 후 측정하면 전이 확률이 $\cos^2(\Delta\omega T/2)$로 진동 (Ramsey 줄무늬). 이 진동은 중첩 상태의 상대 위상이 **실재하는 물리량**임의 증거 — "무규정이지만 위상은 발전한다."

**약한 측정(weak measurement)과 사후 선택**: Aharonov, Albert, Vaidman (1988)이 제안한 약한 측정으로 "측정 전 어느 경로를 지났는가"의 "약한 값"을 측정할 수 있다. 결과는 고전적 범위 $[0,1]$을 벗어나는 값 (예: $-100$ 또는 $3$)을 줄 수 있는데, 이는 "측정 전 경로가 확정되어 있었다"는 가정과 양립불가능하다.

**양자 지우개(quantum eraser)**: 이중슬릿에 "경로 정보"를 기록하면 간섭이 사라진다. 이 경로 정보를 이후에 "지우면" 간섭이 복원된다. 이 실험은 간섭무늬가 **중첩 상태의 결맞음(코히어런스)**에 달려 있으며, 경로 확정성과 간섭이 양립불가함을 보여준다.

---

## 🔬 경계

**경계 1: 중첩의 유지 시간 — 결잃음**

거시적 대상이 중첩을 보이지 않는 이유: 환경($N \sim 10^{23}$ 입자)과의 상호작용이 오프-대각 원소 $\rho_{01}$을 지수적으로 감쇠시킨다. 결잃음 시간:

$$\tau_D \sim \tau_{\text{coll}} \left(\frac{\lambda_{\text{th}}}{\Delta x}\right)^2$$

여기서 $\tau_{\text{coll}}$은 환경 충돌 시간, $\lambda_{\text{th}}$는 열드브로이 파장, $\Delta x$는 중첩되는 두 상태의 공간 분리. 거시적으로 $\Delta x \gg \lambda_{\text{th}}$이면 $\tau_D \to 0$ — **중첩은 측정 전에 이미 사라진다.** 이것이 슈뢰딩거의 고양이가 실제로 역설이 아닌 이유.

**경계 2: 해석의 의존성**

"측정 전 무규정"은 코펜하겐 해석의 언어다. 다세계 해석에서는 모든 가능한 결과가 "동시에" 다른 세계에서 실현된다. 파일럿파 해석에서는 입자는 항상 확정된 위치를 가지지만 파동함수가 안내한다. 어느 해석도 실험으로 구별되지 않는다 (Ch7-06). 이 문서의 "무규정" 서술은 코펜하겐적 언어이며, 이것이 유일한 진리라는 주장이 아니다.

**경계 3: 상대 상태와 맥락성**

켄첸-슈페커(Kochen-Specker) 정리: 양자역학의 관측가능량은 **맥락 없는(context-free) 값 할당**이 불가능하다. 즉, 어떤 측정을 다른 관측가능량과 함께 수행하느냐에 따라 결과가 달라진다. 이것은 "측정 전 숨은 값이 있다"는 가정을 더욱 강하게 제한한다.

---

## 🧬 횡단 원리

**기저 의존성과 대칭**: 물리적으로 유의미한 것은 기저 독립적인 양들 — 고유값(에너지, 스핀), 확률($|\langle a|\psi\rangle|^2$), 기댓값($\langle\hat A\rangle$). 기저 선택은 편의의 문제이고, 물리 법칙은 기저 변환(유니터리 변환)에 대해 불변이다. 이것이 양자역학판 **좌표 독립성** — L0 대칭의 양자 버전.

**결맞음과 정보**: 오프-대각 원소 $\rho_{01}$이 0인가 아닌가는 **양자 정보**의 핵심 개념인 결맞음(coherence)이다. 결잃음은 이 결맞음의 소멸이고, 양자 오류 정정은 이를 보호하는 기술 (quantum-information-distilled).

**포아송 괄호와의 유사성**: 고전역학에서 정준 변환은 $\{q,p\}=1$을 보존하며, 이 불변량이 양자의 $[\hat q, \hat p]=i\hbar$로 승격된다 (Ch4-02). 기저 변환(유니터리)이 내적 구조를 보존하는 것과 정확히 대응한다.

---

## 🪜 창발

**양자 컴퓨팅**: 하다마드 게이트가 만드는 중첩 상태 $\frac{1}{\sqrt{2^n}}\sum_{x=0}^{2^n-1}|x\rangle$이 양자 알고리즘(쇼어, 그로버)의 핵심 자원. 기저 의존성 덕분에 특정 기저에서 계산한 뒤 다른 기저에서 측정하여 정보를 추출한다.

**결잃음과 고전성의 출현**: 결잃음이 오프-대각 원소를 소멸시키면 밀도행렬이 대각화되고, 이것이 **고전적 확률 분포**처럼 보인다. 고전세계의 출현이 양자 중첩의 결잃음으로 설명된다 (Ch2-05, entanglement-measurement-distilled).

**양자장론의 응집**: 진공 상태는 수많은 장 모드의 중첩. 특히 자발적 대칭 깨짐(spontaneous symmetry breaking)에서 진공이 특정 고전 구성에 "붕괴"하는 것은 양자 중첩에서 고전 기댓값으로의 전환.

---

## 📐 예측·반증

**예측 1**: 상태 $|\psi\rangle = \alpha|0\rangle + \beta|1\rangle$에서 $z$-기저 측정을 반복하면 $|\alpha|^2 : |\beta|^2$의 빈도비가 나온다. $x$-기저 측정을 반복하면 $|\langle +|\psi\rangle|^2 = \frac{1}{2}|{(\alpha+\beta)}|^2$과 $|\langle -|\psi\rangle|^2 = \frac{1}{2}|{(\alpha-\beta)}|^2$가 나온다. 이 두 예측은 서로 다른 통계를 주며, **동일 앙상블로 다른 기저 측정**이 다른 분포를 주는 것이 기저 의존성의 직접 검증.

**예측 2**: 순수 중첩과 혼합상태의 구별. Mach-Zehnder 간섭계에서 순수 중첩은 $100\%$ 가시도(visibility)의 간섭무늬를 주지만, 혼합상태는 $0\%$ 가시도 — 간섭계 가시도 $V = \frac{P_{\max}-P_{\min}}{P_{\max}+P_{\min}}$가 결맞음의 직접 척도.

**반증 시도**: 만약 "측정 전 확정된 $z$-스핀 값"이 숨은변수로 존재한다면, 세 방향 스핀 측정에서 벨 부등식 $|E(AB)+E(AC)| \le 1 + E(BC)$가 만족되어야 한다. 양자역학은 이를 최대 $2\sqrt{2}$까지 위반한다 (Tsirelson 한계). 아스펙트(Aspect 1982) 이후 루프홀 없는 실험들이 위반을 확인 — "무규정"의 실재론적 해석을 강하게 지지.

---

## 🤔 다음 질문

중첩과 기저 의존성을 이해했다. 그런데 "$z$-기저에서의 스핀"이 "관측가능량"이고 그 값이 "고유값"이라는 말은 정확히 어떤 수학적 구조를 가리키는가? 에르미트 연산자와 스펙트럼 정리가 왜 측정값의 실수성을 보장하는가?

**다음 문서 [03. 관측가능량과 연산자](./03-observables-operators.md)** 에서 에르미트 연산자의 실수 고유값을 증명하고, 고유벡터가 정규직교 기저를 이루는 스펙트럼 정리를 유도한다.

---

🧩 **Principle** — 중첩은 특정 기저의 고유상태가 아닌 상태이며, 측정 전 해당 관측가능량의 값이 물리적으로 규정되지 않는 상태다. 중첩 여부는 기저 선택에 상대적이다.

🔬 **Boundary** — 결잃음이 오프-대각 원소를 소멸시켜 중첩을 혼합상태로 변환하고, "무규정"의 존재론적 해석은 벨 부등식 위반으로 지지되나 어떤 해석이 옳은지는 미해결이다.

🪜 **Emergence** — 결잃음에 의한 중첩 소멸이 고전세계를 창발시키고, 기저 독립성이 양자 알고리즘의 구조적 자원이 된다.

---

### 실험 1 — 기저 의존성: 같은 상태, 다른 측정 통계

```python
"""
실험 1: 중첩의 기저 의존성
상태 |+x⟩ = (|0⟩ + |1⟩)/√2 를 z-기저와 x-기저로 각각 측정
→ z-기저: 50/50 무규정
→ x-기저: 100% 확정 (+x)
"""
import numpy as np
import matplotlib.pyplot as plt

# 기저 벡터 (C²)
up_z   = np.array([1.0, 0.0], dtype=complex)  # |+z⟩ = |0⟩
down_z = np.array([0.0, 1.0], dtype=complex)  # |-z⟩ = |1⟩
up_x   = (up_z + down_z) / np.sqrt(2)         # |+x⟩
down_x = (up_z - down_z) / np.sqrt(2)         # |-x⟩

# 테스트 상태: |ψ⟩ = |+x⟩
psi = up_x.copy()

# z-기저 측정 확률
P_up_z   = abs(np.vdot(up_z, psi))**2
P_down_z = abs(np.vdot(down_z, psi))**2

# x-기저 측정 확률
P_up_x   = abs(np.vdot(up_x, psi))**2
P_down_x = abs(np.vdot(down_x, psi))**2

print("=== 상태 |+x⟩ 의 기저별 측정 통계 ===")
print(f"\nz-기저 측정:")
print(f"  P(+z) = {P_up_z:.6f}  ← 무규정: 0.5")
print(f"  P(-z) = {P_down_z:.6f}  ← 무규정: 0.5")
print(f"\nx-기저 측정:")
print(f"  P(+x) = {P_up_x:.6f}  ← 확정: 1.0")
print(f"  P(-x) = {P_down_x:.6f}  ← 확정: 0.0")
print(f"\n결론: 같은 상태, 기저에 따라 '중첩' 여부가 달라진다.")

# ---- 몬테카를로 실험 ----
np.random.seed(0)
N = 5000

# z-기저 측정
z_outcomes = np.random.rand(N) < P_up_z
# x-기저 측정
x_outcomes = np.random.rand(N) < P_up_x

# ---- 밀도행렬: 순수 vs 혼합 ----
rho_pure  = np.outer(psi, psi.conj())
rho_mixed = 0.5 * np.outer(up_z, up_z.conj()) + 0.5 * np.outer(down_z, down_z.conj())

print("\n=== 밀도행렬 비교 ===")
print("순수 중첩 ρ_pure:")
print(np.round(rho_pure, 4))
print(f"Tr[ρ²] = {np.trace(rho_pure @ rho_pure).real:.6f}  (순수상태 → 1)")
print("\n혼합상태 ρ_mixed:")
print(np.round(rho_mixed, 4))
print(f"Tr[ρ²] = {np.trace(rho_mixed @ rho_mixed).real:.6f}  (혼합상태 → 0.5 < 1)")
print(f"\n오프-대각 원소 (결맞음):")
print(f"  |ρ_pure[0,1]|  = {abs(rho_pure[0,1]):.6f}  ← 간섭 가능")
print(f"  |ρ_mixed[0,1]| = {abs(rho_mixed[0,1]):.6f}  ← 간섭 불가")

# ---- 시각화 ----
fig, axes = plt.subplots(1, 3, figsize=(15, 5))
fig.suptitle("중첩의 기저 의존성과 순수/혼합 상태 구별", fontsize=13, fontweight='bold')

# 측정 결과 막대그래프
ax = axes[0]
bar_width = 0.35
positions = np.arange(2)
z_counts = [z_outcomes.sum() / N, (~z_outcomes).sum() / N]
x_counts = [x_outcomes.sum() / N, (~x_outcomes).sum() / N]
bars1 = ax.bar(positions - bar_width/2, z_counts, bar_width, label='z-기저 측정', color='royalblue', alpha=0.8)
bars2 = ax.bar(positions + bar_width/2, x_counts, bar_width, label='x-기저 측정', color='tomato', alpha=0.8)
ax.axhline(0.5, color='gray', ls='--', lw=1, label='0.5')
ax.set_xticks(positions)
ax.set_xticklabels(['+방향', '-방향'])
ax.set_ylabel('측정 빈도')
ax.set_title(f'|+x⟩ 상태의 기저별 측정\n(N={N}회 몬테카를로)')
ax.legend(fontsize=9)
ax.set_ylim(0, 1.1)
ax.grid(axis='y', alpha=0.3)
ax.text(0 - bar_width/2, z_counts[0] + 0.02, f'{z_counts[0]:.3f}', ha='center', fontsize=9)
ax.text(1 - bar_width/2, z_counts[1] + 0.02, f'{z_counts[1]:.3f}', ha='center', fontsize=9)
ax.text(0 + bar_width/2, x_counts[0] + 0.02, f'{x_counts[0]:.3f}', ha='center', fontsize=9)
ax.text(1 + bar_width/2, x_counts[1] + 0.02, f'{x_counts[1]:.3f}', ha='center', fontsize=9)

# 밀도행렬 히트맵 (순수)
im1 = axes[1].imshow(np.abs(rho_pure), cmap='Blues', vmin=0, vmax=0.5)
axes[1].set_title('|ρ_pure| — 순수 중첩\n오프-대각 ≠ 0 (결맞음)')
axes[1].set_xticks([0,1]); axes[1].set_yticks([0,1])
axes[1].set_xticklabels(['|0⟩','|1⟩']); axes[1].set_yticklabels(['⟨0|','⟨1|'])
for i in range(2):
    for j in range(2):
        axes[1].text(j, i, f'{abs(rho_pure[i,j]):.3f}', ha='center', va='center', fontsize=14)
plt.colorbar(im1, ax=axes[1])

# 밀도행렬 히트맵 (혼합)
im2 = axes[2].imshow(np.abs(rho_mixed), cmap='Oranges', vmin=0, vmax=0.5)
axes[2].set_title('|ρ_mixed| — 혼합상태\n오프-대각 = 0 (결맞음 없음)')
axes[2].set_xticks([0,1]); axes[2].set_yticks([0,1])
axes[2].set_xticklabels(['|0⟩','|1⟩']); axes[2].set_yticklabels(['⟨0|','⟨1|'])
for i in range(2):
    for j in range(2):
        axes[2].text(j, i, f'{abs(rho_mixed[i,j]):.3f}', ha='center', va='center', fontsize=14)
plt.colorbar(im2, ax=axes[2])

plt.tight_layout()
plt.savefig('ch2_02_basis_dependence.png', dpi=150, bbox_inches='tight')
plt.show()
```

### 실험 2 — 간섭 가시도: 순수 중첩 vs 혼합상태

```python
"""
실험 2: 마하-젠더 간섭계 가시도 — 순수 중첩과 혼합상태 구별
가시도 V = (Pmax - Pmin)/(Pmax + Pmin)
순수 중첩: V = 1 (완전 간섭)
혼합상태: V = 0 (간섭 없음)
"""
import numpy as np
import matplotlib.pyplot as plt

phi_vals = np.linspace(0, 2 * np.pi, 500)

# 빔스플리터 행렬 (유니터리)
BS = np.array([[1, 1j], [1j, 1]]) / np.sqrt(2)

def mach_zehnder(rho_in, phi_vals):
    """밀도행렬 입력에 대한 마하-젠더 간섭계"""
    P_A = np.zeros(len(phi_vals))
    for idx, phi in enumerate(phi_vals):
        # 위상판
        P = np.diag([np.exp(1j * phi), 1.0])
        # 회로: BS → P → BS
        U = BS @ P @ BS
        rho_out = U @ rho_in @ U.conj().T
        P_A[idx] = rho_out[0, 0].real
    return P_A

# 순수 중첩 입력: |+⟩ = (|0⟩ + |1⟩)/√2 에서 |0⟩ 부분만 입력
# 실제로 단일 광자 |0⟩(경로 A) 입력 후 BS1 통과
psi_in = np.array([1.0, 0.0], dtype=complex)

# 순수상태 밀도행렬
rho_pure_in = np.outer(psi_in, psi_in.conj())
# 혼합상태 밀도행렬 (같은 통계, 결맞음 없음)
rho_mixed_in = np.diag([0.5, 0.5]).astype(complex)

P_pure  = mach_zehnder(rho_pure_in,  phi_vals)
P_mixed = mach_zehnder(rho_mixed_in, phi_vals)

# 가시도 계산
V_pure  = (P_pure.max()  - P_pure.min())  / (P_pure.max()  + P_pure.min())
V_mixed = (P_mixed.max() - P_mixed.min()) / (P_mixed.max() + P_mixed.min())

# 결잃음 시뮬레이션: 결잃음 파라미터 γ ∈ [0,1]
gammas = np.linspace(0, 1, 6)
fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(13, 5))
fig.suptitle("간섭 가시도: 순수 중첩 vs 혼합상태 (결잃음 효과)", fontsize=13, fontweight='bold')

colors = plt.cm.viridis(np.linspace(0.1, 0.9, len(gammas)))
for gamma, color in zip(gammas, colors):
    # γ: 오프-대각 감쇠 (결잃음)
    rho_deco = rho_pure_in.copy()
    rho_deco[0, 1] *= (1 - gamma)
    rho_deco[1, 0] *= (1 - gamma)
    P_deco = mach_zehnder(rho_deco, phi_vals)
    V_deco = (P_deco.max() - P_deco.min()) / (P_deco.max() + P_deco.min()) if P_deco.max() > P_deco.min() else 0
    ax1.plot(np.degrees(phi_vals), P_deco, color=color, lw=1.5, alpha=0.8,
             label=f'γ={gamma:.1f}, V={V_deco:.2f}')

ax1.set_xlabel('위상 φ (도)')
ax1.set_ylabel('검출기 A 확률')
ax1.set_title('결잃음 파라미터 γ에 따른 간섭 소멸')
ax1.legend(fontsize=8)
ax1.grid(alpha=0.3)

# 가시도 vs 오프-대각 원소
gamma_fine = np.linspace(0, 1, 200)
V_vs_gamma = []
for gamma in gamma_fine:
    rho_d = rho_pure_in.copy()
    rho_d[0,1] *= (1-gamma)
    rho_d[1,0] *= (1-gamma)
    P_d = mach_zehnder(rho_d, phi_vals)
    V = (P_d.max()-P_d.min())/(P_d.max()+P_d.min()) if P_d.max()>P_d.min() else 0
    V_vs_gamma.append(V)

ax2.plot(gamma_fine, V_vs_gamma, 'b-', lw=2, label='수치 계산')
ax2.plot(gamma_fine, 1 - gamma_fine, 'r--', lw=2, alpha=0.8, label='이론: V = 1-γ')
ax2.axhline(0, color='gray', ls=':', lw=1)
ax2.set_xlabel('결잃음 파라미터 γ')
ax2.set_ylabel('가시도 V')
ax2.set_title('가시도 = 결맞음의 척도\n(순수: V=1, 혼합: V=0)')
ax2.legend()
ax2.grid(alpha=0.3)
ax2.set_ylim(-0.05, 1.1)
ax2.text(0.5, 0.6, '← 간섭 가능\n(결맞음)', ha='center', fontsize=10, color='blue')
ax2.text(0.5, 0.1, '← 간섭 불가\n(결잃음)', ha='center', fontsize=10, color='red')

plt.tight_layout()
plt.savefig('ch2_02_visibility.png', dpi=150, bbox_inches='tight')
plt.show()

print(f"순수 중첩 가시도: V = {V_pure:.6f}  (이론: 1.0)")
print(f"혼합상태 가시도:  V = {V_mixed:.6f}  (이론: 0.0)")
print(f"\n→ 간섭 가시도가 순수 중첩과 혼합상태를 구별하는 실험적 척도")
```

---

## 📝 연습문제

---

**문제 1 (기초)** — 기저 변환과 중첩 여부

상태 $|\psi\rangle = \frac{1}{\sqrt{2}}|0\rangle + \frac{i}{\sqrt{2}}|1\rangle$을 $y$-기저 $\{|+y\rangle, |-y\rangle\}$ ($|+y\rangle = \frac{1}{\sqrt{2}}(|0\rangle + i|1\rangle)$, $|-y\rangle = \frac{1}{\sqrt{2}}(|0\rangle - i|1\rangle)$)로 전개하라. 이 기저에서 $|\psi\rangle$는 고유상태인가 중첩인가? $z$-기저 측정 및 $y$-기저 측정의 확률을 각각 구하라.

<details>
<summary>해설 펼치기</summary>

$y$-기저 성분 계산:

$\langle +y|\psi\rangle = \frac{1}{\sqrt{2}}(1, -i) \cdot \frac{1}{\sqrt{2}}(1, i)^T = \frac{1}{2}(1 \cdot 1 + (-i)(i)) = \frac{1}{2}(1+1) = 1$

$\langle -y|\psi\rangle = \frac{1}{\sqrt{2}}(1, i) \cdot \frac{1}{\sqrt{2}}(1, i)^T = \frac{1}{2}(1 \cdot 1 + i \cdot i) = \frac{1}{2}(1-1) = 0$

따라서 $|\psi\rangle = 1\cdot|+y\rangle + 0\cdot|-y\rangle = |+y\rangle$. **$y$-기저에서 고유상태** (중첩 아님).

$z$-기저 측정: $P(+z) = \frac{1}{2}$, $P(-z) = \frac{1}{2}$ (무규정).

$y$-기저 측정: $P(+y) = 1$, $P(-y) = 0$ (확정).

이 예는 "같은 상태가 한 기저에서 중첩이고 다른 기저에서 고유상태"임의 직접 예시다.
</details>

---

**문제 2 (심화)** — 켄첸-슈페커 정리의 맛보기

세 관측가능량 $\hat A, \hat B, \hat C$가 $[\hat A, \hat B] = 0$, $[\hat A, \hat C] = 0$이지만 $[\hat B, \hat C] \ne 0$이라 하자. (a) $\hat A$의 값이 측정 맥락($\hat B$와 함께 측정하는가, $\hat C$와 함께 측정하는가)에 무관하게 같아야 한다고 가정하고, 이것이 얼마나 강한 가정인지 논하라. (b) Mermin의 3-큐비트 마법 사각형을 검색하여 그 구조를 한 문단으로 서술하고, 이것이 "맥락 없는 숨은변수"를 배제하는 이유를 설명하라. (c) 이 결과가 "중첩은 무규정이지 단지 무지가 아님"이라는 주장을 어떻게 강화하는가?

<details>
<summary>해설 펼치기</summary>

(a) $[\hat A, \hat B]=0$이면 $\hat A$와 $\hat B$를 동시에 고유상태로 표현하는 공통 기저가 존재하고, 두 관측가능량을 동시 측정할 수 있다. 마찬가지로 $[\hat A, \hat C]=0$이면 $\hat A$와 $\hat C$도 동시 측정 가능. "맥락 없는 숨은변수"는 $\hat A$의 값이 맥락($\hat B$와 같이 또는 $\hat C$와 같이)에 무관하다고 가정한다. 이것은 강한 가정이다 — 양자역학에서는 어떤 관측가능량을 함께 측정하느냐가 결과의 통계에 영향을 줄 수 있다.

(b) Mermin의 마법 사각형: 3개 큐비트에 9개의 파울리 곱 연산자를 3×3 행렬에 배열하면, 각 행의 세 연산자는 서로 교환하고 그 곱이 $+\mathbb{1}$, 각 열의 세 연산자도 서로 교환하지만 그 곱이 마지막 열은 $-\mathbb{1}$이 된다. 맥락 없는 숨은변수 이론에서 각 연산자에 $\pm 1$값을 할당하면 행 곱(모두 $+1$)과 열 곱(하나가 $-1$)이 모순된다. 이것이 켄첸-슈페커 정리의 구체적 증거다.

(c) "무규정이 단지 무지"라면 측정 전에 확정된 값이 있어야 하고, 그 값은 맥락에 무관해야 한다(어떤 값이 "실제"라면 그 값은 뭘 같이 측정하든 같아야 한다). 마법 사각형은 이 맥락 없는 값 할당 자체가 불가능함을 보여준다. 따라서 "무지"가 아니라 "값이 존재하지 않음"(무규정)이 올바른 해석이다.
</details>

---

**문제 3 (논문 비평)** — Aharonov의 약한 측정

Aharonov, Albert, Vaidman, *Phys. Rev. Lett.* **60**, 1351 (1988)의 "약한 측정"을 분석하라. (a) 약한 측정의 정의: 사전 선택(pre-selection) 상태 $|\psi_i\rangle$, 측정 장치와의 약한 결합, 사후 선택(post-selection) $|\psi_f\rangle$. 약한 값의 공식 $A_w = \frac{\langle\psi_f|\hat A|\psi_i\rangle}{\langle\psi_f|\psi_i\rangle}$을 서술하라. (b) $A_w$가 $\hat A$의 스펙트럼 밖의 값(예: 스핀-½에서 스핀 100)을 가질 수 있는 이유는 무엇인가? (c) 약한 측정이 "측정 전 고유값이 확정되어 있었다"는 가정을 지지하는가 또는 반박하는가?

<details>
<summary>해설 펼치기</summary>

(a) 약한 측정은 측정 장치를 계와 아주 약하게(포인터의 파동함수가 크게 퍼진 상태) 결합시켜 계에 최소한의 교란을 주며 정보를 얻는 방식이다. 사전선택 $|\psi_i\rangle$과 사후선택 $|\psi_f\rangle$ 사이의 조건부 측정값이 약한 값이다. 공식 $A_w = \langle\psi_f|\hat A|\psi_i\rangle / \langle\psi_f|\psi_i\rangle$는 복소수일 수 있다.

(b) $A_w$가 스펙트럼 밖의 값을 갖는 이유: 분모 $\langle\psi_f|\psi_i\rangle$가 매우 작을 때(사전·사후 상태가 거의 직교할 때) 비율이 매우 커질 수 있다. 이것은 고전 조건부 기댓값과 유사하지만, 양자 간섭 때문에 분자가 복소수가 되고 분모가 0에 가까워질 수 있다.

(c) 약한 측정은 "중첩 상태에서 측정 전 고유값이 확정되어 있었다"는 가정을 지지하지 않는다. 오히려, 스펙트럼 밖의 약한 값이 나오는 것은 측정이 계를 교란시키는 방식과 사후선택의 조합 효과이지, 측정 전 계가 그 값을 "가지고 있었음"을 의미하지 않는다. 약한 측정은 중첩 상태의 풍부한 통계적 구조를 드러내는 도구이지, 실재론적 해석의 증거가 아니다 — 이 점이 Aharonov 학파와 정통 코펜하겐 학파의 주요 논쟁점이다.
</details>

---

<div align="center">

[◀ 이전: 상태벡터와 힐베르트 공간](./01-state-vector-hilbert.md) · [🏠 README](../README.md) · [다음: 관측가능량과 연산자 ▶](./03-observables-operators.md)

</div>

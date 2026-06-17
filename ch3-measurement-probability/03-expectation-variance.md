# ⚛️ 3.3. 기댓값과 분산 — 앙상블이 드러내는 양자

단일 측정은 확률적이다. 하지만 동일하게 준비된 계를 수백만 번 측정하면 그 분포의 평균과 퍼짐이 드러난다. 이것이 **기댓값** $\langle\hat{A}\rangle$ 과 **분산** $(\Delta A)^2$ 다. 놀라운 것은 이 통계량들이 연산자 대수 — 행렬 곱셈 — 만으로 계산된다는 점이다. 수백만 번의 실험 결과가 $\langle\psi|\hat{A}|\psi\rangle$ 라는 샌드위치 공식 하나로 나온다. 이 공식이 어디서 오는지, 그리고 그것이 불확정성 원리와 어떻게 연결되는지를 유도한다.

---

## 🎯 핵심 질문

$\langle\hat{A}\rangle = \langle\psi|\hat{A}|\psi\rangle$ 은 어디서 오는가? 분산 $(\Delta A)^2 = \langle\hat{A}^2\rangle - \langle\hat{A}\rangle^2$ 는 왜 연산자의 제곱으로 표현되는가? 기댓값이 0이지만 분산이 0이 아닌 상태 — "평균은 있지만 퍼짐이 있는 상태" — 는 무엇을 의미하는가? 그리고 분산이 정확히 0인 상태는 어떤 특별한 상태인가?

---

## 🌍 어디서 나타나나

기댓값과 분산은 양자역학이 실험과 만나는 인터페이스다.

- **원자 스펙트럼**: 에너지 고유상태의 에너지 기댓값 $\langle E_n|\hat{H}|E_n\rangle = E_n$, 에너지 분산 $\Delta E = 0$ — 정상상태는 에너지가 완벽하게 확정되어 있다.
- **에너지-시간 불확정성**: 불안정한 상태의 에너지 분산 $\Delta E$ 와 수명 $\tau$ 사이에 $\Delta E \cdot \tau \gtrsim \hbar$ — 스펙트럼 선의 자연 폭.
- **초전도체 기저 상태**: BCS 쌍 상태의 전자 수 분산이 0이 아닌 것이 초전도성의 원천 (상 대칭 파괴).
- **양자 컴퓨팅 오류 분석**: 연산자 분산이 큰 상태는 오류에 취약하다. 변동이 작은 상태(분산 최소화)가 오류에 강하다.
- **NMR/MRI**: 핵 스핀의 $\langle\hat{S}_z\rangle$ 기댓값이 자화(magnetization)를 결정하고, 분산이 신호의 신뢰도를 결정한다.

---

## 🔍 직관의 함정

**"기댓값은 가장 가능성 있는 값이다"** — 아니다. 기댓값은 통계적 평균이지 최빈값이 아니다. 심지어 기댓값이 측정 가능한 고유값이 아닐 수 있다. 예: 스핀-½ 에서 $\langle\hat{S}_z\rangle = 0$ 인 상태가 존재하지만 $S_z = 0$ 은 측정 불가능한 값이다.

**"분산이 작으면 더 좋은 상태다"** — 한 관측가능량의 분산을 줄이면 교환하지 않는 다른 관측가능량의 분산이 증가한다. 불확정성 원리다. "좋은 상태"의 기준은 목적에 의존한다.

**"단일 측정으로 기댓값을 알 수 있다"** — 아니다. 기댓값은 앙상블(동일하게 준비된 많은 계)의 평균이다. 단일 측정 결과 하나는 기댓값이 아니라 하나의 고유값이다.

**핵심 교정**: 기댓값은 양자 상태에 대한 가장 압축된 정보다. 그러나 그것은 앙상블의 성질이지 단일 계의 성질이 아니다. 분산은 그 앙상블의 퍼짐이고, 이 퍼짐이 0이 되는 조건이 고유상태다.

---

## ⚙️ 제1원리 유도

### 단계 1 — 기댓값의 유도

관측가능량 $\hat{A}$ 의 고유값·고유벡터: $\hat{A}|a_n\rangle = a_n|a_n\rangle$.

상태 $|\psi\rangle = \sum_n c_n|a_n\rangle$, $c_n = \langle a_n|\psi\rangle$.

보른 규칙: 결과 $a_n$ 의 확률 $P(a_n) = |c_n|^2$.

통계적 평균(기댓값):

$$\langle A \rangle \equiv \sum_n a_n P(a_n) = \sum_n a_n |c_n|^2 = \sum_n a_n c_n^* c_n$$

이것을 연산자 형태로 쓰면:

$$\langle A\rangle = \sum_n a_n \langle\psi|a_n\rangle\langle a_n|\psi\rangle = \langle\psi|\left(\sum_n a_n|a_n\rangle\langle a_n|\right)|\psi\rangle$$

스펙트럼 분해 $\hat{A} = \sum_n a_n|a_n\rangle\langle a_n|$ 를 대입하면:

$$\boxed{\langle\hat{A}\rangle = \langle\psi|\hat{A}|\psi\rangle}$$

$\square$

### 단계 2 — 분산의 유도

편차 연산자를 정의한다:

$$\widehat{\Delta A} \equiv \hat{A} - \langle\hat{A}\rangle\hat{\mathbb{1}}$$

분산의 정의는 편차 제곱의 기댓값:

$$(\Delta A)^2 \equiv \langle(\widehat{\Delta A})^2\rangle = \langle\psi|(\hat{A} - \langle\hat{A}\rangle)^2|\psi\rangle$$

전개:

$$(\Delta A)^2 = \langle\psi|(\hat{A}^2 - 2\langle\hat{A}\rangle\hat{A} + \langle\hat{A}\rangle^2)|\psi\rangle$$

$$= \langle\hat{A}^2\rangle - 2\langle\hat{A}\rangle\langle\hat{A}\rangle + \langle\hat{A}\rangle^2$$

$$\boxed{(\Delta A)^2 = \langle\hat{A}^2\rangle - \langle\hat{A}\rangle^2}$$

$\square$

### 단계 3 — 분산이 0인 조건

$(\Delta A)^2 = 0$ 이면 $\langle(\widehat{\Delta A})^2\rangle = \langle\psi|(\widehat{\Delta A})^\dagger(\widehat{\Delta A})|\psi\rangle = \|\widehat{\Delta A}|\psi\rangle\|^2 = 0$.

따라서 $\widehat{\Delta A}|\psi\rangle = 0$, 즉 $(\hat{A} - \langle\hat{A}\rangle)|\psi\rangle = 0$, 즉:

$$\hat{A}|\psi\rangle = \langle\hat{A}\rangle|\psi\rangle$$

이것은 $|\psi\rangle$ 이 $\hat{A}$ 의 고유벡터임을 의미한다. 고유값은 $\langle\hat{A}\rangle$ 이다.

**정리**: $(\Delta A)^2 = 0$ $\Leftrightarrow$ $|\psi\rangle$ 이 $\hat{A}$ 의 고유상태.

분산이 0인 것과 고유상태인 것은 동치다. $\square$

### 단계 4 — 앙상블 해석과 통계적 구조

동일하게 준비된 계 $\{|\psi\rangle\}$ 를 $N$ 번 측정하여 결과 $\{a_{n_1}, a_{n_2}, \ldots, a_{n_N}\}$ 를 얻는다. 큰 수의 법칙에 의해:

$$\frac{1}{N}\sum_{k=1}^N a_{n_k} \xrightarrow{N\to\infty} \sum_n a_n P(a_n) = \langle\hat{A}\rangle$$

**표준 오차**: $\sigma_{\bar{A}} = \frac{\Delta A}{\sqrt{N}}$ — $N$ 번 측정의 평균 오차가 $1/\sqrt{N}$ 로 감소한다.

이것은 완전히 고전 통계의 결과다. 양자역학의 특수성은 $\langle\hat{A}\rangle$ 과 $(\Delta A)^2$ 이 힐베르트 공간의 연산자 대수로 계산된다는 것이다.

### 단계 5 — 에르미트 연산자에서 기댓값의 실수성

$\hat{A}^\dagger = \hat{A}$ (에르미트) 이면 기댓값은 항상 실수:

$$\langle\hat{A}\rangle^* = \langle\psi|\hat{A}|\psi\rangle^* = \langle\psi|\hat{A}^\dagger|\psi\rangle = \langle\psi|\hat{A}|\psi\rangle = \langle\hat{A}\rangle$$

따라서 $\langle\hat{A}\rangle \in \mathbb{R}$. 에르미트 연산자만이 관측가능량인 이유다 — 실수 측정값을 준다. $\square$

---

## 🧪 실험·관측 증거

**라비 진동(Rabi oscillation)**: 두 준위 원자가 공명 빛에 의해 오가는 현상. $\langle\hat{S}_z\rangle(t) = \cos(\Omega t)\cdot\frac{\hbar}{2}$ — 기댓값이 시간에 따라 진동한다. 단일 측정마다 $\pm\hbar/2$ 만 나오지만, 앙상블 평균이 사인 곡선을 그린다.

**스핀 에코(NMR)**: 핵 스핀의 $\langle\hat{S}_x\rangle$, $\langle\hat{S}_y\rangle$ 를 시간의 함수로 측정하여 $T_1$, $T_2$ 완화 시간을 결정. 의료 MRI의 물리적 기초.

**양자 영점 에너지**: 조화진동자 바닥상태 $|0\rangle$ 에서 $\langle\hat{H}\rangle = \frac{1}{2}\hbar\omega$, $\Delta E = 0$. 위치 분산 $(\Delta x)^2 = \frac{\hbar}{2m\omega}$ 는 0이 아니다 — 진공 요동의 직접적 표현. 카시미르 효과로 측정된다.

**벨 부등식 검증**: 스핀 상관함수 $\langle\hat{S}_z^A \hat{S}_z^B\rangle$ 의 앙상블 측정 — 기댓값의 상관이 국소 숨은 변수가 허용하는 범위를 초과함을 실험으로 확인.

### 실험 1 — 기댓값과 분산 계산: 파울리 행렬

```python
import numpy as np

# 파울리 행렬 (ℏ=1 단위)
sigma_x = np.array([[0, 1], [1, 0]], dtype=complex)
sigma_y = np.array([[0, -1j], [1j, 0]], dtype=complex)
sigma_z = np.array([[1, 0], [0, -1]], dtype=complex)

def expect(op, psi):
    """기댓값 ⟨ψ|A|ψ⟩"""
    return (psi.conj() @ op @ psi).real

def variance(op, psi):
    """분산 ⟨A²⟩ - ⟨A⟩²"""
    A2 = expect(op @ op, psi)
    A1 = expect(op, psi)
    return A2 - A1**2

def std_dev(op, psi):
    return np.sqrt(variance(op, psi))

# 여러 상태에서 검증
states = {
    '|+z⟩': np.array([1, 0], dtype=complex),
    '|-z⟩': np.array([0, 1], dtype=complex),
    '|+x⟩': np.array([1, 1], dtype=complex) / np.sqrt(2),
    '|+y⟩': np.array([1, 1j], dtype=complex) / np.sqrt(2),
    'θ=π/3': np.array([np.cos(np.pi/6), np.sin(np.pi/6)], dtype=complex),
}

print(f"{'상태':<10} {'⟨Sx⟩':>8} {'⟨Sy⟩':>8} {'⟨Sz⟩':>8} {'ΔSx':>8} {'ΔSy':>8} {'ΔSz':>8}")
print("-" * 65)
for name, psi in states.items():
    ex = expect(sigma_x/2, psi)
    ey = expect(sigma_y/2, psi)
    ez = expect(sigma_z/2, psi)
    dx = std_dev(sigma_x/2, psi)
    dy = std_dev(sigma_y/2, psi)
    dz = std_dev(sigma_z/2, psi)
    print(f"{name:<10} {ex:>8.4f} {ey:>8.4f} {ez:>8.4f} {dx:>8.4f} {dy:>8.4f} {dz:>8.4f}")

# |+z⟩ 는 Sz 고유상태: ΔSz = 0 확인
print("\n|+z⟩에서 ΔSz = 0 (고유상태 조건):", np.isclose(std_dev(sigma_z/2, states['|+z⟩']), 0))
# |+z⟩에서 ⟨Sx²⟩ = 1/4, ⟨Sx⟩² = 0 → ΔSx = 1/2
print("|+z⟩에서 ΔSx = 1/2:", np.isclose(std_dev(sigma_x/2, states['|+z⟩']), 0.5))
```

### 실험 2 — 앙상블 시뮬레이션: 통계 수렴 확인

```python
import numpy as np
from scipy.stats import sem

rng = np.random.default_rng(42)

# 상태 설정: |ψ⟩ = cos(π/6)|+z⟩ + sin(π/6)|-z⟩
theta = np.pi / 3
psi = np.array([np.cos(theta/2), np.sin(theta/2)], dtype=complex)

# 이론값
sigma_z = np.array([[1, 0], [0, -1]], dtype=complex)
sigma_x = np.array([[0, 1], [1, 0]], dtype=complex)

Ez_theory    = (psi.conj() @ (sigma_z/2) @ psi).real
VarZ_theory  = (psi.conj() @ ((sigma_z/2) @ (sigma_z/2)) @ psi).real - Ez_theory**2
Ex_theory    = (psi.conj() @ (sigma_x/2) @ psi).real

print(f"이론값: ⟨Sz⟩ = {Ez_theory:.4f},  Var(Sz) = {VarZ_theory:.4f},  ΔSz = {np.sqrt(VarZ_theory):.4f}")
print(f"이론값: ⟨Sx⟩ = {Ex_theory:.4f}")

# Sz 측정 시뮬레이션
p_plus = abs(psi[0])**2
print(f"\n보른 규칙 P(+½) = {p_plus:.4f},  P(-½) = {1-p_plus:.4f}")

sample_sizes = [10, 100, 1_000, 10_000, 100_000]
print(f"\n{'N':>8} {'⟨Sz⟩_실험':>12} {'이론과 차이':>12} {'표준오차':>10}")
for N in sample_sizes:
    outcomes = np.where(rng.random(N) < p_plus, 0.5, -0.5)
    mean_obs = outcomes.mean()
    se = sem(outcomes)
    print(f"{N:>8} {mean_obs:>12.4f} {abs(mean_obs - Ez_theory):>12.4f} {se:>10.4f}")

# 분산 수렴
print(f"\n분산 수렴 (N=100,000):")
outcomes_large = np.where(rng.random(100_000) < p_plus, 0.5, -0.5)
var_obs = outcomes_large.var()
print(f"  실험 분산: {var_obs:.4f}  이론: {VarZ_theory:.4f}  차이: {abs(var_obs - VarZ_theory):.4f}")
print(f"  실험 ΔSz: {np.sqrt(var_obs):.4f}  이론: {np.sqrt(VarZ_theory):.4f}")
```

---

## 🔬 경계

**혼합 상태의 기댓값**: 순수 상태 $|\psi\rangle$ 에서 $\langle\hat{A}\rangle = \langle\psi|\hat{A}|\psi\rangle$. 혼합 상태(통계적 혼합) $\hat{\rho} = \sum_i p_i|\psi_i\rangle\langle\psi_i|$ 에서는 $\langle\hat{A}\rangle = \text{tr}(\hat{\rho}\hat{A})$. 순수 상태의 기댓값은 이 식의 특수 경우 ($\hat{\rho} = |\psi\rangle\langle\psi|$).

**연속 스펙트럼**: 위치 연산자 $\hat{x}$ 에 대해:

$$\langle\hat{x}\rangle = \int_{-\infty}^{\infty} x|\psi(x)|^2\, dx, \quad (\Delta x)^2 = \int x^2|\psi|^2\, dx - \left(\int x|\psi|^2\, dx\right)^2$$

이것은 $|\psi(x)|^2$ 를 확률 밀도로 취급한 고전 통계와 형태가 같다. 양자역학의 새로움은 확률 밀도가 복소 진폭의 제곱에서 나온다는 것이다.

**시간 의존성**: 기댓값은 시간에 의존할 수 있다:

$$\frac{d}{dt}\langle\hat{A}\rangle = \frac{i}{\hbar}\langle[\hat{H}, \hat{A}]\rangle + \left\langle\frac{\partial\hat{A}}{\partial t}\right\rangle$$

이것이 에렌페스트 정리 — 기댓값이 고전 방정식을 따르는 조건 (→ Ch7-05).

---

## 🧬 횡단 원리

**분산과 교환자**: 분산 $(\Delta A)^2$ 과 $(\Delta B)^2$ 의 곱에 하한이 있다:

$$(\Delta A)^2(\Delta B)^2 \geq \frac{1}{4}|\langle[\hat{A},\hat{B}]\rangle|^2$$

이것이 일반화된 불확정성 원리다 — 분산 개념에서 자연스럽게 교환자가 등장한다 (→ Ch4-01). 분산과 교환자는 분리되어 있지 않고 하나의 구조에 속한다.

**최소 불확정성 상태**: $(\Delta A)^2(\Delta B)^2$ 의 곱이 하한을 달성하는 상태를 최소 불확정성 상태라 한다. 위치-운동량에서 가우스 파속, 조화진동자의 결맞은 상태(coherent state)가 이에 해당한다 (→ Ch7-05).

**정보 이론과의 연결**: 분산은 섀넌 엔트로피와 연결된다. 분산이 $(\Delta A)^2$ 인 가우스 분포의 엔트로피는 $S = \frac{1}{2}\ln(2\pi e (\Delta A)^2)$. 최대 엔트로피 원리가 가우스 분포를 선택하는 이유다.

---

## 🪜 창발

**열역학적 평균**: 통계역학에서 거시적 물리량 $\langle A \rangle = \text{tr}(\hat{\rho}_{T}\hat{A})$ ($\hat{\rho}_T = e^{-\hat{H}/k_BT}/Z$ 정준 앙상블) — 기댓값 공식의 열역학 버전. 온도가 높아지면 고전 에너지 등분배로 수렴한다 (대응원리).

**스펙트럼 선폭**: 에너지 고유상태 $|n\rangle$ 에서 에너지 분산 $\Delta E = 0$ — 자연 선폭이 0이어야 하지만 실제로는 유한하다. 이것은 복사장(electromagnetic vacuum)과의 상호작용 때문이며, 에너지-시간 불확정성 $\Delta E \cdot \tau \approx \hbar$ 가 수명 $\tau$ 와 선폭을 연결한다 (→ quantum-field-theory-distilled).

**응집물질: 초전도 갭**: BCS 초전도체에서 $\langle\hat{c}_{k\uparrow}^\dagger\hat{c}_{-k\downarrow}^\dagger\rangle \neq 0$ — 쿠퍼 쌍의 기댓값이 0이 아닌 것이 기저 상태의 대칭 파괴를 의미한다. 기댓값 개념이 상 전이를 기술하는 도구로 확장된다 (→ emergent-quantum-matter-distilled).

---

## 📐 예측·반증

| 예측 | 정량적 내용 | 반증 조건 |
|------|-------------|-----------|
| 고유상태 분산 = 0 | $|a_n\rangle$ 에서 $(\Delta A)^2 = 0$ | 분산이 측정되면 |
| 앙상블 평균 수렴 | $N$이 크면 표준오차 $\propto 1/\sqrt{N}$ | 수렴하지 않으면 |
| 에르미트 연산자 기댓값 = 실수 | $\langle\hat{A}\rangle \in \mathbb{R}$ | 허수가 나오면 |
| 기댓값 공식 = 실험 빈도 극한 | $\langle\hat{A}\rangle = \lim_{N\to\infty}\frac{1}{N}\sum a_{n_k}$ | 체계적 편차가 있으면 |
| 분산의 불확정성 하한 | $\Delta A \cdot \Delta B \geq \frac{1}{2}|\langle[\hat{A},\hat{B}]\rangle|$ | 하한보다 아래이면 |

---

## 🤔 다음 질문

기댓값과 분산은 단일 관측가능량에 대한 통계를 준다. 하지만 두 관측가능량 $\hat{A}$ 와 $\hat{B}$ 를 *동시에* 측정하려 하면 어떤 일이 생기는가? $[\hat{A},\hat{B}] = 0$ 이면 동시 측정이 가능하고, 그렇지 않으면 불가능하다 — 이것이 불확정성 원리의 뿌리다. 다음 문서에서 교환자의 의미를 통해 **양립불가능 관측가능량**을 살펴본다.

→ [양립불가능 관측가능량](./04-incompatible-observables.md): $[\hat{A},\hat{B}]=0$ 이 동시 측정 가능성과 동치임을 증명

---

🧩 **Principle** — 기댓값 $\langle\hat{A}\rangle = \langle\psi|\hat{A}|\psi\rangle$ 은 보른 규칙과 스펙트럼 분해에서, 분산 $(\Delta A)^2 = \langle\hat{A}^2\rangle - \langle\hat{A}\rangle^2$ 는 편차 연산자에서 유도된다. 분산이 0인 조건은 고유상태와 동치다.

🔬 **Boundary** — 기댓값은 앙상블의 통계이지 단일 사건이 아니다. 연속 스펙트럼에서는 확률 밀도, 혼합 상태에서는 $\text{tr}(\hat\rho\hat A)$ 로 일반화된다.

🪜 **Emergence** — 기댓값 공식은 통계역학의 열역학 평균, 응집물질의 질서 변수, 양자장론의 진공 기댓값으로 확장된다. 분산의 하한이 불확정성 원리와 연결된다.

---

<div align="center">

[◀ 이전: 측정 공준](./02-measurement-postulate.md) · [🏠 README](../README.md) · [다음: 양립불가능 관측가능량 ▶](./04-incompatible-observables.md)

</div>

---

## 📝 연습문제

**문제 1 (기초)** — 조화진동자 첫 번째 들뜬 상태 $|1\rangle$ ($E_1 = \frac{3}{2}\hbar\omega$) 에서 위치 연산자 $\hat{x} = \sqrt{\frac{\hbar}{2m\omega}}(\hat{a}+\hat{a}^\dagger)$ 의 기댓값 $\langle\hat{x}\rangle$ 과 분산 $(\Delta x)^2$ 을 구하라. (단, $\hat{a}|n\rangle = \sqrt{n}|n-1\rangle$, $\hat{a}^\dagger|n\rangle = \sqrt{n+1}|n+1\rangle$)

<details>
<summary>해설</summary>

$\langle\hat{x}\rangle = \sqrt{\frac{\hbar}{2m\omega}}\langle 1|(\hat{a}+\hat{a}^\dagger)|1\rangle$

$\langle 1|\hat{a}|1\rangle = \langle 1|\sqrt{1}|0\rangle = 0$ (직교성)

$\langle 1|\hat{a}^\dagger|1\rangle = \langle 1|\sqrt{2}|2\rangle = 0$ (직교성)

따라서 $\langle\hat{x}\rangle = 0$.

$\hat{x}^2 = \frac{\hbar}{2m\omega}(\hat{a}^2 + \hat{a}\hat{a}^\dagger + \hat{a}^\dagger\hat{a} + (\hat{a}^\dagger)^2) = \frac{\hbar}{2m\omega}(\hat{a}^2 + 2\hat{N} + 1 + (\hat{a}^\dagger)^2)$

$\langle 1|\hat{x}^2|1\rangle = \frac{\hbar}{2m\omega}(0 + 2\cdot 1 + 1 + 0) = \frac{3\hbar}{2m\omega}$

$(\Delta x)^2 = \langle\hat{x}^2\rangle - \langle\hat{x}\rangle^2 = \frac{3\hbar}{2m\omega}$

(기저 상태 $|0\rangle$ 의 $(\Delta x)^2 = \frac{\hbar}{2m\omega}$ 보다 3배 크다.)

</details>

---

**문제 2 (심화)** — 에르미트 연산자 $\hat{A}$ 에 대해 $\langle(\Delta\hat{A})^2\rangle \geq 0$ 임을 내적의 양반한정성으로부터 직접 증명하고, 등호가 달성되는 조건이 $|\psi\rangle$ 이 $\hat{A}$ 의 고유상태임을 보여라.

<details>
<summary>해설</summary>

$\langle(\Delta\hat{A})^2\rangle = \langle\psi|(\hat{A}-\langle A\rangle)^2|\psi\rangle$

$\hat{A}$ 가 에르미트이고 $\langle A\rangle$ 이 실수이므로 $\hat{A} - \langle A\rangle$ 도 에르미트.

에르미트 연산자 $\hat{B} = \hat{A} - \langle A\rangle$ 에 대해:

$\langle\psi|\hat{B}^2|\psi\rangle = \langle\psi|\hat{B}^\dagger\hat{B}|\psi\rangle = \|\hat{B}|\psi\rangle\|^2 \geq 0$

등호: $\|\hat{B}|\psi\rangle\|^2 = 0 \Leftrightarrow \hat{B}|\psi\rangle = 0 \Leftrightarrow \hat{A}|\psi\rangle = \langle A\rangle|\psi\rangle$

즉 $|\psi\rangle$ 이 고유값 $\langle A\rangle$ 에 대응하는 고유상태. $\square$

</details>

---

**문제 3 (논문 비평)** — 코펜하겐 해석에서 기댓값은 앙상블의 실험 평균과 정의상 동일시된다. 그러나 에버렛(1957)의 "상대적 상태" 해석(다세계 해석)에서는 기댓값의 해석이 다르다. 두 해석에서 기댓값의 의미를 비교하고, 기댓값 공식 $\langle\hat{A}\rangle = \langle\psi|\hat{A}|\psi\rangle$ 자체가 어느 해석에서도 동일하게 성립하는 이유를 논하라.

<details>
<summary>해설</summary>

**코펜하겐**: 기댓값은 동일하게 준비된 많은 계를 측정한 실험 평균. "측정" 이 외부에서 주어진 원시 개념. $\langle\hat{A}\rangle$ 은 조작적 정의다.

**에버렛(다세계)**: 측정 시 파동함수가 붕괴하지 않고 모든 결과가 실현된다. 기댓값은 "가지"(branch)에 걸친 평균이다. 보른 규칙의 확률은 분기 가중치로 해석되며, 그 도출은 여전히 논쟁 중이다(도이치-왈러스 논증).

**공식의 보편성**: $\langle\hat{A}\rangle = \langle\psi|\hat{A}|\psi\rangle$ 은 순수하게 수학적 — 힐베르트 공간의 내적과 연산자 대수에서 나온다. 그것이 실험 평균을 의미하는지, 가지 평균인지는 *해석*의 문제다. 공식 자체는 해석에 독립적이며, 실험 예측은 어느 해석에서도 동일하다. 이것이 측정 문제의 핵심: 수식은 같지만 그 의미는 미해결이다.

</details>

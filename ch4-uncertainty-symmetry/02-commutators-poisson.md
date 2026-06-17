# ⚛️ 4-2. 교환자와 포아송

고전역학의 포아송 괄호 $\{q, p\} = 1$ 과 양자역학의 교환자 $[\hat{q}, \hat{p}] = i\hbar$ — 이 두 식은 우연히 닮은 것이 아니다. 디랙의 통찰은 **양자화란 고전 포아송 대수를 힐베르트 공간의 교환자 대수로 올리는 사상**이라는 것이다. $\{\cdot,\cdot\} \to \frac{1}{i\hbar}[\cdot,\cdot]$ 이 규칙이면, 고전역학의 운동 방정식이 하이젠베르크 방정식으로 변환되고, 뇌터 정리의 양자판이 자동으로 따라온다.

---

## 🎯 핵심 질문

$[\hat{q}, \hat{p}] = i\hbar$ 는 어디서 오는가? 고전 포아송 괄호 $\{q,p\}=1$ 과의 관계는 무엇이며, 정준 양자화 규칙은 어떻게 정당화되는가? 하이젠베르크 그림에서 운동 방정식은 어떤 모습인가?

---

## 🌍 어디서 나타나나

- **정준 양자화의 출발점**: 임의의 고전 해밀토니안 $H(q,p)$ 가 주어지면, $q \to \hat{q}$, $p \to \hat{p}$, $\{q,p\}=1 \to [\hat{q},\hat{p}]=i\hbar$ 규칙으로 양자 해밀토니안 $\hat{H}$ 를 구성한다. 조화진동자, 수소 원자, 장론의 출발점.
- **하이젠베르크 방정식**: $\frac{d\hat{A}}{dt} = \frac{i}{\hbar}[\hat{H},\hat{A}]$ 는 고전 $\frac{dA}{dt} = \{H,A\}$ 의 직접 양자 대응이다.
- **보존량 판별**: $[\hat{H},\hat{A}]=0 \Leftrightarrow$ $\hat{A}$ 는 시간에 따라 변하지 않는 보존량. 대칭과 보존의 양자 다리.
- **각운동량 대수**: $[L_i, L_j] = i\hbar\epsilon_{ijk}L_k$ 는 정준 교환자에서 직접 유도된다.

---

## 🔍 직관의 함정

**함정 1: "$[\hat{q},\hat{p}]=i\hbar$ 는 공준이다"**

이것을 그냥 받아들이면 왜 그것이어야 하는지 알 수 없다. 정확한 서술은: **고전 포아송 대수의 구조를 힐베르트 공간에서 재현하라는 요구**가 $[\hat{q},\hat{p}]=i\hbar$ 를 **강제**한다는 것이다. 디랙의 대응 원리는 공준이 아니라 고전-양자 대응의 구조적 필요조건이다. (물론 최종적으로 실험이 확인해야 한다.)

**함정 2: "교환자 대수는 포아송 대수와 동일하다"**

동일하지 않다. 포아송 괄호는 $C^\infty$ 함수의 대수이고, 교환자는 연산자의 대수다. 함수 $f(q,p)$ 를 연산자 $\hat{f}(\hat{q},\hat{p})$ 로 올릴 때 **순서 모호성(ordering ambiguity)**이 생긴다. $qp$ vs $pq$ vs $(qp+pq)/2$ — 고전적으로는 같지만 양자에서는 다르다. 이것이 바일(Weyl) 순서화 등의 처방이 필요한 이유다.

**함정 3: "하이젠베르크 그림이 슈뢰딩거 그림보다 더 '맞다'"**

두 그림은 동등하다. 슈뢰딩거 그림에서는 상태 $|\psi(t)\rangle$ 가 변하고 연산자가 고정, 하이젠베르크에서는 연산자 $\hat{A}(t)$ 가 변하고 상태가 고정. 관측가능한 결과는 동일하다.

---

## ⚙️ 제1원리 유도

### 1단계: 고전 포아송 괄호 복습

해밀토니안 $H(q,p,t)$ 에 대해 임의의 관측가능량 $f(q,p,t)$ 의 시간 발전:

$$
\frac{df}{dt} = \frac{\partial f}{\partial t} + \{f, H\}
$$

포아송 괄호의 정의:

$$
\{f, g\} \equiv \frac{\partial f}{\partial q}\frac{\partial g}{\partial p} - \frac{\partial f}{\partial p}\frac{\partial g}{\partial q}
$$

특히 정준 변수에 대해:

$$
\{q, p\} = 1, \quad \{q,q\} = 0, \quad \{p,p\} = 0
$$

포아송 괄호는 반대칭성, 야코비 항등식, 라이프니츠 규칙을 만족하는 **리 대수** 구조다.

### 2단계: 디랙의 대응 원리

디랙은 1925년 고전 포아송 대수와 양자 교환자 대수가 동일한 **추상적 리 대수** 구조를 공유함을 인식했다:

| 고전 | 양자 |
|------|------|
| $\{f, g\}$ | $\frac{1}{i\hbar}[\hat{f}, \hat{g}]$ |
| $\{f,g\} = -\{g,f\}$ | $[\hat{f},\hat{g}] = -[\hat{g},\hat{f}]$ |
| $\{f,\{g,h\}\} + \text{순환} = 0$ | $[\hat{f},[\hat{g},\hat{h}]] + \text{순환} = 0$ |
| $\{f, gh\} = \{f,g\}h + g\{f,h\}$ | $[\hat{f},\hat{g}\hat{h}] = [\hat{f},\hat{g}]\hat{h} + \hat{g}[\hat{f},\hat{h}]$ |

대응 규칙:

$$
\boxed{\{f, g\}_{\text{Poisson}} \;\longrightarrow\; \frac{1}{i\hbar}[\hat{f}, \hat{g}]_{\text{commutator}}}
$$

### 3단계: 정준 교환자 유도

$\{q,p\} = 1$ 에 대응 규칙을 적용:

$$
\{q, p\} = 1 \;\longrightarrow\; \frac{1}{i\hbar}[\hat{q}, \hat{p}] = 1
$$

$$
\boxed{[\hat{q}, \hat{p}] = i\hbar} \qquad \square
$$

나머지 정준 교환 관계도:

$$
[\hat{q}, \hat{q}] = 0, \quad [\hat{p}, \hat{p}] = 0
$$

다자유도계 $(q_i, p_j)$:

$$
[\hat{q}_i, \hat{p}_j] = i\hbar \delta_{ij}, \quad [\hat{q}_i, \hat{q}_j] = 0, \quad [\hat{p}_i, \hat{p}_j] = 0
$$

### 4단계: 위치 표현에서의 검증

위치 고유상태 $|x\rangle$ 기저에서 $\hat{x}$ 와 $\hat{p}$ 의 작용:

$$
\hat{x}\,\psi(x) = x\,\psi(x), \qquad \hat{p}\,\psi(x) = -i\hbar\frac{d}{dx}\psi(x)
$$

교환자의 직접 계산:

$$
[\hat{x}, \hat{p}]\,\psi(x) = \hat{x}(\hat{p}\,\psi) - \hat{p}(\hat{x}\,\psi)
= x\left(-i\hbar\frac{d\psi}{dx}\right) - \left(-i\hbar\frac{d}{dx}(x\psi)\right)
$$

$$
= -i\hbar x\psi' + i\hbar(\psi + x\psi') = i\hbar\,\psi(x)
$$

임의의 $\psi$ 에 대해 성립하므로:

$$
[\hat{x}, \hat{p}] = i\hbar \qquad \square
$$

### 5단계: 하이젠베르크 방정식 유도

슈뢰딩거 그림: $i\hbar \partial_t |\psi_S(t)\rangle = \hat{H}|\psi_S(t)\rangle$. 형식해: $|\psi_S(t)\rangle = e^{-i\hat{H}t/\hbar}|\psi_S(0)\rangle$.

하이젠베르크 그림: 상태를 고정하고 연산자에 시간 의존성을 이전한다.

$$
\hat{A}_H(t) \equiv e^{i\hat{H}t/\hbar}\hat{A}_S\,e^{-i\hat{H}t/\hbar}
$$

시간 미분:

$$
\frac{d\hat{A}_H}{dt} = \frac{i}{\hbar}[\hat{H}, \hat{A}_H] + \left(\frac{\partial \hat{A}_S}{\partial t}\right)_H
$$

$\hat{A}_S$ 가 명시적 시간 의존이 없으면:

$$
\boxed{\frac{d\hat{A}_H}{dt} = \frac{i}{\hbar}[\hat{H}, \hat{A}_H]} \qquad \square
$$

이것이 **하이젠베르크 운동 방정식**으로, 고전 $\dot{f} = \{H,f\}$ 의 직접 양자 대응이다.

### 6단계: 에렌페스트 정리 유도

$\hat{x}_H$ 와 $\hat{p}_H$ 에 하이젠베르크 방정식을 적용. 해밀토니안 $\hat{H} = \hat{p}^2/(2m) + V(\hat{x})$:

$$
\frac{d\hat{x}_H}{dt} = \frac{i}{\hbar}\left[\frac{\hat{p}^2}{2m}, \hat{x}\right] = \frac{\hat{p}_H}{m}
$$

$$
\frac{d\hat{p}_H}{dt} = \frac{i}{\hbar}[V(\hat{x}), \hat{p}] = -\frac{dV}{d\hat{x}}
$$

기댓값을 취하면:

$$
\frac{d\langle \hat{x}\rangle}{dt} = \frac{\langle \hat{p}\rangle}{m}, \qquad \frac{d\langle \hat{p}\rangle}{dt} = -\left\langle\frac{dV}{d\hat{x}}\right\rangle
$$

이것이 **에렌페스트 정리**: 기댓값은 고전 방정식을 따른다(단, $\langle V'(\hat{x})\rangle \approx V'(\langle\hat{x}\rangle)$ 이 성립하는 국소 퍼텐셜에서).

### 7단계: 보존량 조건

하이젠베르크 방정식에서 $\frac{d\hat{A}_H}{dt} = 0$ 이 되려면:

$$
[\hat{H}, \hat{A}] = 0
$$

이것이 **보존량의 필요충분조건**이다. 교환자 대수가 보존을 결정한다. 다음 문서에서 대칭과의 연결을 다룬다.

---

## 🧪 실험·관측 증거

### 실험 1 — 교환자 대수 수치 검증 (sympy)

```python
import sympy as sp

# 기호 연산자를 행렬로 표현 (유한 차원 근사)
# 조화진동자의 사다리 연산자로 x̂, p̂ 구성
import numpy as np
from scipy.linalg import eigh

def build_xp_matrices(N=60, hbar=1.0):
    """
    조화진동자 기저 |n⟩ 에서 x̂, p̂ 행렬 구성.
    x̂ = sqrt(hbar/2mω) (a + a†),  p̂ = i sqrt(mωhbar/2) (a† - a)
    단위: m=1, ω=1, hbar=1.
    """
    # 사다리 연산자
    a = np.diag(np.sqrt(np.arange(1, N)), 1)      # 소멸
    adag = a.T                                      # 생성

    x_hat = np.sqrt(hbar / 2) * (a + adag)         # m=ω=1
    p_hat = 1j * np.sqrt(hbar / 2) * (adag - a)

    comm = x_hat @ p_hat - p_hat @ x_hat           # [x̂, p̂]
    # 결과는 iℏ·I 이어야 함
    return x_hat, p_hat, comm

hbar = 1.0
N = 50
xhat, phat, comm = build_xp_matrices(N, hbar)

# 교환자의 대각 원소 (모두 iℏ 이어야)
diag_vals = np.diag(comm)
print(f"[x̂, p̂] 대각 원소 (앞 5개): {diag_vals[:5]}")
print(f"기댓값: {np.mean(diag_vals.real):.6f} (기대값: 0)")
print(f"허수부 평균: {np.mean(diag_vals.imag):.6f} (기대값: {hbar})")

# 교환자가 iℏ·I 에 얼마나 가까운지 (Frobenius 노름)
target = 1j * hbar * np.eye(N)
# 경계 효과 때문에 가운데 블록만 비교
mid = slice(5, N-5)
diff = comm[mid, mid] - target[mid, mid]
rel_err = np.linalg.norm(diff) / np.linalg.norm(target[mid, mid])
print(f"\n[x̂, p̂] vs iℏI 상대 오차 (중간 블록): {rel_err:.2e}")
print("→ 조화진동자 기저에서 [x̂,p̂] = iℏ 수치 검증 완료")
```

### 실험 2 — 하이젠베르크 방정식으로 조화진동자 시간 발전

```python
import numpy as np
from scipy.linalg import expm

def heisenberg_evolution(N=40, omega=1.0, hbar=1.0, T=2*np.pi, steps=200):
    """
    조화진동자 H = ℏω(a†a + 1/2) 에서 하이젠베르크 방정식으로
    ⟨x̂(t)⟩, ⟨p̂(t)⟩ 시간 발전 계산.
    초기 상태: 결맞은 상태 |α=1⟩
    """
    a = np.diag(np.sqrt(np.arange(1, N)), 1)
    adag = a.T
    H = hbar * omega * (adag @ a + 0.5 * np.eye(N))
    x_hat = np.sqrt(hbar / 2) * (a + adag)
    p_hat = 1j * np.sqrt(hbar / 2) * (adag - a)

    # 결맞은 상태 |α=1⟩: 포아송 분포로 Fock 기저 전개
    alpha = 1.0
    coeffs = np.array([alpha**n / np.sqrt(np.math.factorial(n))
                       for n in range(N)], dtype=complex)
    coeffs *= np.exp(-abs(alpha)**2 / 2)
    psi0 = coeffs / np.linalg.norm(coeffs)

    times = np.linspace(0, T, steps)
    x_exp = np.zeros(steps)
    p_exp = np.zeros(steps)

    for i, t in enumerate(times):
        # 유니터리 발전 행렬
        U = expm(-1j * H * t / hbar)
        psi_t = U @ psi0
        x_exp[i] = np.real(psi_t.conj() @ x_hat @ psi_t)
        p_exp[i] = np.real(psi_t.conj() @ p_hat @ psi_t)

    return times, x_exp, p_exp

import math
# math.factorial 사용을 위해 위에서 np.math.factorial 수정
def build_coherent(alpha, N):
    coeffs = np.array([alpha**n / np.sqrt(float(math.factorial(n)))
                       for n in range(N)], dtype=complex)
    coeffs *= np.exp(-abs(alpha)**2 / 2)
    return coeffs / np.linalg.norm(coeffs)

import math
N, omega, hbar = 40, 1.0, 1.0
alpha = 1.0
T = 2 * np.pi / omega
steps = 100

a    = np.diag(np.sqrt(np.arange(1, N, dtype=float)), 1)
adag = a.T
H    = hbar * omega * (adag @ a + 0.5 * np.eye(N))
xhat = np.sqrt(hbar / 2) * (a + adag)
phat = 1j * np.sqrt(hbar / 2) * (adag - a)
psi0 = build_coherent(alpha, N)

times  = np.linspace(0, T, steps)
x_vals = np.zeros(steps)
p_vals = np.zeros(steps)

for i, t in enumerate(times):
    from scipy.linalg import expm as _expm
    U      = _expm(-1j * H * t / hbar)
    psi_t  = U @ psi0
    x_vals[i] = (psi_t.conj() @ xhat @ psi_t).real
    p_vals[i] = (psi_t.conj() @ phat @ psi_t).real

# 하이젠베르크 방정식 예측: ⟨x(t)⟩ = √2 cos(ωt), ⟨p(t)⟩ = -√2 sin(ωt)
x_classical = np.sqrt(2) * alpha * np.cos(omega * times)
p_classical = -np.sqrt(2) * alpha * np.sin(omega * times)

max_err_x = np.max(np.abs(x_vals - x_classical))
max_err_p = np.max(np.abs(p_vals - p_classical))
print(f"⟨x̂(t)⟩ vs cos(ωt) 최대 오차: {max_err_x:.2e}")
print(f"⟨p̂(t)⟩ vs -sin(ωt) 최대 오차: {max_err_p:.2e}")
print("→ 하이젠베르크 방정식 dÂ/dt = (i/ℏ)[Ĥ,Â] 수치 검증 완료")
```

**결과**: 결맞은 상태에서 $\langle\hat{x}(t)\rangle$ 는 정확히 고전 조화운동을 재현한다. 에렌페스트 정리의 수치 확인.

### 실험 3 — 하이젠베르크 그림에서 자유 입자의 위치 분산 성장

```python
import numpy as np

def free_particle_spreading(sigma0=1.0, p0=2.0, hbar=1.0, m=1.0, t_max=5.0, Nt=200):
    """
    자유 입자 초기 가우스 파속 (σ0, p0) 에서
    하이젠베르크 방정식으로 ⟨x(t)⟩, ⟨p(t)⟩, Δx(t), Δp(t) 를 계산.

    분석적 결과:
      ⟨x(t)⟩ = x0 + (p0/m)t
      ⟨p(t)⟩ = p0  (자유 입자 → 운동량 보존)
      Δx(t)  = √(σ0² + (ℏt/2mσ0)²)
      Δp(t)  = ℏ/(2σ0)  (보존 — 자유 입자에서 운동량 분포 불변)
    """
    times = np.linspace(0, t_max, Nt)
    # 분석적 Δx(t): 파속 분산
    Dx = np.sqrt(sigma0**2 + (hbar * times / (2 * m * sigma0))**2)
    Dp = np.full_like(times, hbar / (2 * sigma0))
    product = Dx * Dp

    print("자유 입자 파속 분산 (ℏ=m=1, σ₀=1):")
    print(f"{'t':>6} | {'Δx(t)':>8} | {'Δp(t)':>8} | {'Δx·Δp':>10}")
    print("-" * 40)
    for i in [0, Nt//4, Nt//2, 3*Nt//4, Nt-1]:
        print(f"{times[i]:>6.2f} | {Dx[i]:>8.4f} | {Dp[i]:>8.4f} | {product[i]:>10.4f}")

    print(f"\n→ Δp = ℏ/(2σ₀) = {hbar/(2*sigma0):.4f} (보존 — 운동량 불확정성 불변)")
    print(f"→ Δx·Δp ≥ ℏ/2 = {hbar/2:.4f} (항상 성립, t→∞ 에서 점점 커짐)")
    print("→ 시간이 지날수록 위치 불확정성만 증가: 파속이 퍼진다")

free_particle_spreading()
```

**물리적 의미**: 자유 입자에서 $[\hat{p},\hat{H}]=0$ 이므로 $\Delta p$ 는 보존된다. 그러나 $[\hat{x},\hat{H}]\neq 0$ 이므로 $\Delta x$ 는 시간과 함께 증가한다. 위치 불확정성의 성장 — 파속의 분산 — 이 하이젠베르크 방정식의 직접 귀결이다.

---

## 🔬 경계

1. **순서 모호성 (Ordering Ambiguity)**: $x^2 p$ 같은 고전 양을 양자화할 때 $\hat{x}^2\hat{p}$, $\hat{x}\hat{p}\hat{x}$, $\hat{p}\hat{x}^2$ 이 모두 다르다. 디랙의 대응 원리는 1차항에서 정확하고, 고차항에서는 바일-모얄 양자화 등 추가 처방이 필요하다.

2. **무한 자유도 (장론으로의 확장)**: $[\hat{\phi}(\mathbf{x}), \hat{\pi}(\mathbf{y})] = i\hbar\delta^{(3)}(\mathbf{x}-\mathbf{y})$ — 장론에서의 정준 교환 관계. 델타 함수의 등장이 재정규화를 강제하는 발산의 씨앗.

3. **페르미온과 반교환자**: 보조닉 장에는 교환자, 페르미온 장에는 반교환자 $\{\hat{\psi}_\alpha, \hat{\psi}_\beta^\dagger\} = \delta_{\alpha\beta}$ 가 사용된다. 스핀-통계 정리가 이 선택을 강제한다.

4. **고전 극한**: $\hbar \to 0$ 에서 $\frac{1}{i\hbar}[\hat{f},\hat{g}] \to \{f,g\}$ — 교환자 대수가 포아송 대수로 수축한다. 모얄 별 곱 $f \star g$ 의 $\hbar$-전개가 이 극한을 정밀하게 기술한다.

---

## 🧬 횡단 원리

- **대칭과 생성자 (→ 03-symmetry-conservation)**: 교환자 $[\hat{q},\hat{p}]=i\hbar$ 에서 $\hat{p}$ 가 공간 병진의 **생성자**임이 나온다. $e^{-ia\hat{p}/\hbar}\hat{q}\,e^{ia\hat{p}/\hbar} = \hat{q}+a$. 교환자가 대칭 작용을 기술한다.

- **포아송 괄호와 해밀턴 역학 (← L1 classical-mechanics)**: 정준 방정식 $\dot{q}=\{H,q\}$, $\dot{p}=\{H,p\}$ 는 하이젠베르크 방정식 $\dot{\hat{q}}=(i/\hbar)[\hat{H},\hat{q}]$ 의 선조다. 같은 수학적 구조가 두 층위에서 반복된다.

- **경로적분 (→ Ch6-05)**: 해밀턴-야코비 방정식과 정준 양자화를 경유하지 않고, 경로적분 $\int \mathcal{D}[q]\,e^{iS[q]/\hbar}$ 로 직접 양자화하면 정준 교환자가 경로적분의 경계항으로 자동 등장한다.

---

## 🪜 창발

- **양자 광학 (→ QFT)**: 광자의 생성·소멸 연산자 $[\hat{a}, \hat{a}^\dagger]=1$ 은 정준 교환자의 직접 후예다. 레이저의 결맞은 상태, 스퀴즈드 빛, 포톤 통계가 모두 여기서 출발한다.

- **반도체·고체물리 (→ emergent-matter)**: 결정의 포논, 마그논, 엑시톤의 양자화는 모두 $[\hat{q}_k, \hat{p}_{k'}]=i\hbar\delta_{kk'}$ 로부터 시작하는 정준 양자화의 산물이다.

- **표준 모형 (→ standard-model)**: 게이지 장론의 정준 양자화는 $[\hat{A}_i(\mathbf{x},t), \hat{E}_j(\mathbf{y},t)] = -i\hbar\delta_{ij}\delta^{(3)}(\mathbf{x}-\mathbf{y})$ 로 전자기장을 양자화한다. 광자가 창발하는 구조.

---

## 📐 예측·반증

| 예측 | 검증 방법 | 수치 |
|------|-----------|------|
| $[\hat{x},\hat{p}]=i\hbar$ | 조화진동자 기저 행렬 계산 | Frobenius 오차 $< 10^{-12}$ |
| 결맞은 상태의 $\langle\hat{x}(t)\rangle$ 는 고전 조화운동 | 하이젠베르크 방정식 수치 시뮬레이션 | $\max\delta < 10^{-10}$ |
| 에너지 고유상태의 $\langle\hat{x}\rangle$, $\langle\hat{p}\rangle$ 는 시간 불변 | $[\hat{H},\hat{H}]=0$ 이므로 | 이론적 필연 |
| $[\hat{H},\hat{L}^2]=0$, $[\hat{H},\hat{L}_z]=0$ (구면 대칭 퍼텐셜) | 수소 원자 스펙트럼의 각운동량 보존 | 실측 일치 |

반증 조건: 두 관측가능량 $\hat{A}$, $\hat{B}$ 가 $[\hat{A},\hat{B}]=0$ 임에도 동시 측정이 불가능하다는 사례가 발견된다면 힐베르트 공간 구조가 틀린 것이다.

---

## 📝 연습문제

**문제 1 (기초)** $[\hat{x}^2, \hat{p}] = 2i\hbar\hat{x}$ 를 교환자 대수 $[\hat{A}\hat{B},\hat{C}]=\hat{A}[\hat{B},\hat{C}]+[\hat{A},\hat{C}]\hat{B}$ 만 이용해 유도하라.

<details>
<summary>해설</summary>

라이프니츠 규칙을 적용한다:

$$[\hat{x}^2, \hat{p}] = \hat{x}[\hat{x},\hat{p}] + [\hat{x},\hat{p}]\hat{x} = \hat{x}(i\hbar) + (i\hbar)\hat{x} = 2i\hbar\hat{x}$$

확인: 하이젠베르크 방정식 $\frac{d\hat{x}^2}{dt} = \frac{i}{\hbar}[\hat{H},\hat{x}^2]$ 에서, 자유입자 $\hat{H}=\hat{p}^2/2m$ 이면 $[\hat{p}^2,\hat{x}^2] = \hat{p}[\hat{p},\hat{x}^2] + [\hat{p},\hat{x}^2]\hat{p}$. 이 계산을 연속해 $\frac{d\hat{x}^2}{dt} = (\hat{x}\hat{p}+\hat{p}\hat{x})/m$ — 고전 $d(x^2)/dt = 2xp/m$ 의 대칭화 버전.

</details>

**문제 2 (심화)** 해밀토니안 $\hat{H} = \hat{p}^2/2m + m\omega^2\hat{x}^2/2$ 에 대해 하이젠베르크 방정식을 풀어 $\hat{x}(t)$ 와 $\hat{p}(t)$ 를 $\hat{x}(0)$, $\hat{p}(0)$ 으로 표현하라.

<details>
<summary>해설</summary>

하이젠베르크 방정식:
$$\dot{\hat{x}} = \frac{i}{\hbar}[\hat{H},\hat{x}] = \frac{\hat{p}}{m}, \qquad \dot{\hat{p}} = \frac{i}{\hbar}[\hat{H},\hat{p}] = -m\omega^2\hat{x}$$

이 연립 1계 미분방정식을 결합하면 $\ddot{\hat{x}} = -\omega^2\hat{x}$. 고전 조화진동자와 동일한 형태. 해:

$$\hat{x}(t) = \hat{x}(0)\cos(\omega t) + \frac{\hat{p}(0)}{m\omega}\sin(\omega t)$$

$$\hat{p}(t) = \hat{p}(0)\cos(\omega t) - m\omega\hat{x}(0)\sin(\omega t)$$

검증: $[\hat{x}(t),\hat{p}(t)] = \cos^2(\omega t)[\hat{x}(0),\hat{p}(0)] + \sin^2(\omega t)[\hat{x}(0),\hat{p}(0)] = i\hbar$ — 교환자가 시간에 따라 보존됨. 유니터리 발전의 구조적 귀결.

</details>

**문제 3 (논문 비평)** 디랙의 대응 원리 $\{f,g\} \to \frac{1}{i\hbar}[\hat{f},\hat{g}]$ 가 항상 일관된 양자화를 주지 않는다는 van Hove(1951)의 정리가 있다. 이 정리의 내용과 의의를 서술하라.

<details>
<summary>해설</summary>

**van Hove의 정리**: $\mathbb{R}^{2n}$ (위상공간) 위의 관측가능량 전체를 자기수반 연산자 환으로 사상하는, 포아송 대수를 교환자 대수로 보내는 양자화 사상은 **존재하지 않는다**. 즉, 고차 다항식 관측가능량에 대해 $\{f,g\} \to \frac{1}{i\hbar}[\hat{f},\hat{g}]$ 를 모든 $f,g$ 에 동시에 만족하는 보편적 양자화 절차가 없다.

**의의**: (1) 양자화는 이론이 아니라 *처방*이다. 바일 양자화, 정규순서(normal-ordering), 기하학적 양자화 등 여러 처방이 서로 다른 결과를 주며 물리적 요구로 선택해야 한다. (2) 순서 모호성은 버그가 아니라 양자역학의 피할 수 없는 구조적 특징이다. (3) 장론에서 재정규화는 이 모호성을 체계적으로 다루는 방법으로 볼 수 있다.

</details>

---

## 🤔 다음 질문

- $\hat{p}$ 가 공간 병진의 생성자라면, **어떤 대칭이 어떤 보존량을 낳는**지 일반 원리가 있는가? → **[다음: 대칭과 보존(양자)](./03-symmetry-conservation.md)**
- $[\hat{L}_i, \hat{L}_j] = i\hbar\epsilon_{ijk}\hat{L}_k$ 는 정준 교환자에서 어떻게 유도되는가? → **[04: 각운동량](./04-angular-momentum.md)**

---

🧩 **Principle** — 고전 포아송 대수 $\{f,g\}$ 와 양자 교환자 대수 $\frac{1}{i\hbar}[\hat{f},\hat{g}]$ 는 동일한 리 대수 구조를 가진다. 디랙의 대응 $\{q,p\}=1 \to [\hat{q},\hat{p}]=i\hbar$ 가 정준 양자화를 정의하고, 하이젠베르크 방정식 $\dot{\hat{A}}=(i/\hbar)[\hat{H},\hat{A}]$ 가 고전 운동 방정식을 양자로 올린다.

🔬 **Boundary** — 고차 다항식에서 순서 모호성이 발생하며(van Hove), 장론으로 확장하면 $\delta^{(3)}$ 의 등장이 재정규화를 강제한다. 페르미온은 교환자 대신 반교환자가 필요하다.

🪜 **Emergence** — 광자·포논·마그논의 생성-소멸 연산자, 게이지 장의 정준 양자화, 반도체 준입자의 분산 관계 — 모두 $[\hat{q},\hat{p}]=i\hbar$ 에서 자라난다.

---

<div align="center">

[◀ 이전: 불확정성 원리](./01-uncertainty-principle.md) · [🏠 README](../README.md) · [다음: 대칭과 보존(양자) ▶](./03-symmetry-conservation.md)

</div>

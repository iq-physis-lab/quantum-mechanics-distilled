# ⚛️ 6-3. 변분법(양자)

정확한 해가 없고 섭동도 작지 않을 때 — 임의의 시도 함수(trial function)로 에너지를 추정하면 그것은 **항상 바닥상태 에너지의 상한**임을 증명할 수 있다. 이 변분 원리는 추측으로 상한을 조이는 전략이다. 헬륨 바닥상태, 레일리-리츠 방법, 그리고 **L0 variational** 레포와의 다리.

---

## 🎯 핵심 질문

임의의 정규화된 상태 $|\psi_\alpha\rangle$ 에 대해:

- $E[\psi_\alpha] = \frac{\langle\psi_\alpha|\hat{H}|\psi_\alpha\rangle}{\langle\psi_\alpha|\psi_\alpha\rangle} \ge E_0$ 는 **왜** 항상 성립하는가 — 어떤 가정도 없이?
- 매개변수 $\alpha$ 를 최적화하면 왜 상한이 "조여드는가"?
- 헬륨 원자 바닥상태를 변분법으로 추정하면 실험값에 얼마나 근접하는가?
- 레일리-리츠(Rayleigh-Ritz) 방법은 변분법의 어떤 일반화인가?

---

## 🌍 어디서 나타나나

| 물리적 장면 | 변분법 역할 |
|------------|-----------|
| 헬륨 원자 바닥상태 | 전자-전자 반발 때문에 정확한 해가 없음 — 시도 함수로 추정 |
| 분자 궤도 이론(MO theory) | LCAO(Atomic Orbital 선형 결합)의 계수를 변분으로 결정 |
| 밀도 범함수 이론(DFT) | 에너지를 전자 밀도의 범함수로, 변분으로 Kohn-Sham 방정식 유도 |
| 핵 구조 모형 | 껍질 모형 파동함수를 변분으로 최적화 |
| 격자 QCD | 진공 에너지를 시도 작용으로 변분 추정 |

---

## 🔍 직관의 함정

**함정 1 — "변분법으로 하한도 구할 수 있다"**  
아니다. 변분 원리는 **상한만** 준다. 하한 정리(Temple's inequality 등)는 별도이며 훨씬 강한 조건이 필요하다.

**함정 2 — "시도 함수를 잘 고르면 정확한 답에 수렴한다"**  
원칙적으로 그렇지만, 시도 함수의 함수 공간이 실제 바닥상태를 포함하지 않으면 아무리 최적화해도 정확한 $E_0$ 에 도달할 수 없다.

**함정 3 — "$\alpha$ 최적화에서 얻은 에너지가 가장 좋은 상한이다"**  
$\alpha$ 공간에서의 최솟값이 전체 함수 공간에서의 최솟값이 아닐 수 있다 — 시도 함수族의 선택이 결과를 결정적으로 제한한다.

---

## ⚙️ 제1원리 유도

### 1. 변분 원리의 증명

$\hat{H}$ 의 완전 정규직교 고유계 $\{|n\rangle\}$, 고유값 $E_0 \le E_1 \le E_2 \le \cdots$ 가 존재한다고 하자 (에르미트 연산자의 스펙트럼 정리).

임의의 정규화된 시도 상태 $|\psi\rangle$ 를 고유벡터로 전개:

$$|\psi\rangle = \sum_n c_n|n\rangle, \qquad \sum_n|c_n|^2 = 1$$

에너지 기댓값:

$$\langle\psi|\hat{H}|\psi\rangle = \sum_n |c_n|^2 E_n$$

각 항에서 $E_n \ge E_0$ 를 이용하면:

$$\langle\psi|\hat{H}|\psi\rangle \ge \sum_n |c_n|^2 E_0 = E_0\sum_n|c_n|^2 = E_0$$

따라서:

$$\boxed{E[\psi] \equiv \frac{\langle\psi|\hat{H}|\psi\rangle}{\langle\psi|\psi\rangle} \ge E_0}$$

가정: $\hat{H}$ 이 에르미트, 바닥상태가 존재. **다른 가정 없음**. $\square$

**등호 성립 조건**: $c_n = 0$ for all $n \ne 0$, 즉 $|\psi\rangle = |0\rangle$ — 정확한 바닥상태일 때만.

### 2. 매개변수 최적화

시도 함수족 $|\psi_\alpha\rangle$ ($\alpha$ 는 연속 매개변수)에 대해:

$$E(\alpha) = \frac{\langle\psi_\alpha|\hat{H}|\psi_\alpha\rangle}{\langle\psi_\alpha|\psi_\alpha\rangle}$$

변분 조건:

$$\frac{\partial E(\alpha)}{\partial\alpha} = 0$$

로부터 최적 $\alpha^*$ 를 구하면 $E(\alpha^*) \ge E_0$ — 현재 함수족에서 가장 낮은 상한.

**왜 조여드는가**: 더 유연한(매개변수 많은) 함수족은 더 넓은 힐베르트 공간 부분집합을 커버 → 최솟값이 더 낮아짐. 함수 공간을 확장할수록 상한이 실제 $E_0$ 에 수렴한다. $\square$

### 3. 헬륨 원자 바닥상태 추정

헬륨 해밀토니안:

$$\hat{H} = -\frac{\hbar^2}{2m}(\nabla_1^2 + \nabla_2^2) - \frac{Ze^2}{4\pi\epsilon_0 r_1} - \frac{Ze^2}{4\pi\epsilon_0 r_2} + \frac{e^2}{4\pi\epsilon_0 r_{12}}$$

$Z=2$, $r_{12} = |\mathbf{r}_1 - \mathbf{r}_2|$. 마지막 항 때문에 정확한 해가 없다.

**시도 함수**: 각 전자를 유효 핵전하 $Z_{\text{eff}}$ 의 수소 $1s$ 함수로:

$$\psi(\mathbf{r}_1, \mathbf{r}_2) = \frac{Z_{\text{eff}}^3}{\pi a_0^3}e^{-Z_{\text{eff}}(r_1+r_2)/a_0}$$

$Z_{\text{eff}}$ 는 다른 전자가 핵전하를 "차폐"하는 효과를 모사하는 변분 매개변수.

**에너지 계산** (원자단위 $e=m=\hbar=a_0=1$):

$$E(Z_{\text{eff}}) = 2\left(-\frac{Z_{\text{eff}}^2}{2}\right) + 2Z_{\text{eff}}^2(Z_{\text{eff}}-Z) + \frac{5Z_{\text{eff}}}{8}$$

정리하면:

$$E(Z_{\text{eff}}) = Z_{\text{eff}}^2 - 2Z\cdot Z_{\text{eff}} + \frac{5Z_{\text{eff}}}{8} = Z_{\text{eff}}^2 - \left(2Z-\frac{5}{8}\right)Z_{\text{eff}}$$

최적화 $\frac{dE}{dZ_{\text{eff}}} = 0$:

$$2Z_{\text{eff}} = 2Z - \frac{5}{8} \;\Rightarrow\; Z_{\text{eff}}^* = Z - \frac{5}{16} = 2 - \frac{5}{16} = \frac{27}{16} \approx 1.6875$$

최적 에너지:

$$E_{\min} = -\left(Z-\frac{5}{16}\right)^2 = -\left(\frac{27}{16}\right)^2 \approx -2.848 \text{ Hartree} \approx -77.5 \text{ eV}$$

실험값: $-79.0$ eV, 오차 $\sim 2\%$ — 단 하나의 변분 매개변수로 달성. $\square$

### 4. 레일리-리츠(Rayleigh-Ritz) 방법

시도 함수를 $N$ 개의 기저함수 선형 결합으로:

$$|\psi\rangle = \sum_{k=1}^N c_k|\phi_k\rangle$$

에너지 범함수:

$$E[\{c_k\}] = \frac{\sum_{jk}c_j^*\langle\phi_j|\hat{H}|\phi_k\rangle c_k}{\sum_{jk}c_j^*\langle\phi_j|\phi_k\rangle c_k} = \frac{\mathbf{c}^\dagger \mathbf{H}\mathbf{c}}{\mathbf{c}^\dagger\mathbf{S}\mathbf{c}}$$

$H_{jk} = \langle\phi_j|\hat{H}|\phi_k\rangle$ (해밀토니안 행렬), $S_{jk} = \langle\phi_j|\phi_k\rangle$ (겹침 행렬).

$\partial E/\partial c_k^* = 0$ 으로부터 **일반화 고유값 방정식**:

$$\mathbf{H}\mathbf{c} = E\mathbf{S}\mathbf{c}$$

이 $N\times N$ 행렬 방정식의 고유값 $E_0^{(N)} \le E_1^{(N)} \le \cdots$ 은 실제 고유값의 상한이다:

$$E_k^{(N)} \ge E_k, \quad k=0,1,\ldots,N-1$$

$N \to \infty$ 이면 $E_k^{(N)} \to E_k$ — 레일리-리츠는 계통적 상한을 제공한다. $\square$

> **→ L0 variational 연결**: 변분의 수학적 구조(범함수 미적분, 오일러-라그랑주), 구속조건 변분, 근사 방법의 수렴성 분석은 **approximation-perturbation-distilled** 레포에서 전개된다.

---

## 🧪 실험·관측 증거

변분 상한의 주장을 수치로 검증한다.

### 실험 1 — 헬륨 바닥상태 변분법: Z_eff 최적화

```python
import numpy as np
from scipy.optimize import minimize_scalar

# 헬륨 원자 변분법 (원자단위: ħ=m=e=a₀=1)
# 시도함수: ψ(r₁,r₂) = (Z_eff³/π) exp(-Z_eff(r₁+r₂))
# 핵전하 Z=2

Z = 2.0

def helium_energy(Z_eff):
    """
    헬륨 에너지 (원자단위 Hartree)
    E(Z_eff) = Z_eff² - 2Z·Z_eff + 5Z_eff/8
    """
    kinetic = Z_eff**2               # 운동에너지 (양전자 × 2, 1/2 × 2)
    nuclear = -2 * Z * Z_eff         # 핵-전자 퍼텐셜 (× 2 전자)
    electron_repulsion = 5 * Z_eff / 8  # 전자-전자 반발 (⟨1/r₁₂⟩)
    return kinetic + nuclear + electron_repulsion

# Z_eff 범위에 걸쳐 에너지 계산
Z_eff_arr = np.linspace(1.0, 3.0, 200)
E_arr = np.array([helium_energy(z) for z in Z_eff_arr])

# 최적화: dE/dZ_eff = 0
result = minimize_scalar(helium_energy, bounds=(1.0, 3.0), method='bounded')
Z_eff_opt = result.x
E_min = result.fun

# 해석적 최적값
Z_eff_analytic = Z - 5/16
E_analytic = -Z_eff_analytic**2

print("=" * 50)
print("헬륨 바닥상태 변분법 결과")
print("=" * 50)
print(f"최적 Z_eff (수치): {Z_eff_opt:.6f}")
print(f"최적 Z_eff (해석): {Z_eff_analytic:.6f} = 27/16")
print(f"차이: {abs(Z_eff_opt - Z_eff_analytic):.2e}")
print()
print(f"최솟값 E (수치): {E_min:.6f} Hartree")
print(f"최솟값 E (해석): {E_analytic:.6f} Hartree")
print(f"eV 환산: {E_min * 27.211:.2f} eV")
print()
print(f"실험값: -79.0 eV = -2.904 Hartree")
print(f"변분 상한 오차: {(E_min * 27.211 - (-79.0)) / 79.0 * 100:.1f}%")
print()
print("변분 원리 검증:")
print(f"  E_min = {E_min:.4f} ≥ E_0(실험) = {-79.0/27.211:.4f} Hartree? "
      f"{'✓' if E_min >= -79.0/27.211 else '✗'}")

# 비교: Z_eff = Z (차폐 없음, 독립 전자 근사)
E_no_screen = helium_energy(Z)
print(f"\nZ_eff = Z = {Z} (차폐 없음): E = {E_no_screen:.4f} Hartree = {E_no_screen*27.211:.2f} eV")
print(f"변분 최적화로 {(E_no_screen - E_min)*27.211:.2f} eV 개선")
```

---

### 실험 2 — 레일리-리츠: 무한우물 바닥상태 근사

```python
import numpy as np
from scipy.linalg import eigh

# 무한우물 [0, L] 에서 레일리-리츠로 바닥상태 에너지 근사
# 시도함수: φₖ(x) = x^k (1-x) (경계조건 φ(0)=φ(L)=0 만족)
# L=1, ħ=2m=1 (단위계)

L = 1.0
hbar2_over_2m = 1.0  # ħ²/2m = 1 (단위)

def phi(k, x):
    """기저함수 φₖ(x) = xᵏ(1-x)"""
    return x**k * (1 - x)

def dphi(k, x):
    """도함수 dφₖ/dx"""
    return k * x**(k-1) * (1 - x) - x**k

# 수치 적분으로 H, S 행렬 구성
def build_matrices(N, n_pts=1000):
    x = np.linspace(1e-6, L-1e-6, n_pts)
    dx = x[1] - x[0]
    H = np.zeros((N, N))
    S = np.zeros((N, N))
    for j in range(1, N+1):
        for k in range(1, N+1):
            # Hmk = ħ²/2m ∫ dφⱼ/dx · dφₖ/dx dx (부분적분 후)
            H[j-1, k-1] = hbar2_over_2m * np.sum(dphi(j, x) * dphi(k, x)) * dx
            S[j-1, k-1] = np.sum(phi(j, x) * phi(k, x)) * dx
    return H, S

# 정확한 바닥상태 에너지: E₀ = π²ħ²/2mL² = π²
E_exact = np.pi**2 * hbar2_over_2m / L**2
print(f"정확한 바닥상태 에너지: E₀ = π² = {E_exact:.6f}")
print()

# N = 1, 2, 3, 4 기저로 수렴 확인
for N in [1, 2, 3, 4]:
    H, S = build_matrices(N)
    E_vals, _ = eigh(H, S)
    E_var = E_vals[0]
    error = (E_var - E_exact) / E_exact * 100
    print(f"N={N}: E_var = {E_var:.6f}, 오차 = {error:.4f}%  {'✓' if E_var >= E_exact else '✗'} (상한 여부)")

print()
print("결론: N이 커질수록 상한이 정확한 값에 수렴 (항상 위에서 접근)")
```

---

## 🔬 경계

**경계 1 — 여기 상태(excited state)**: 변분법은 바닥상태에 대해서만 자동으로 상한을 보장한다. 첫 번째 여기 상태 $E_1$ 의 상한은 시도 함수가 바닥상태와 **직교**함을 보장해야 한다 — 그런데 정확한 바닥상태를 모르면 직교 조건을 정확히 부과할 수 없다. 레일리-리츠는 이 문제를 행렬 고유값으로 우회한다.

**경계 2 — 비 속박 시스템**: 연속 스펙트럼만 있는 계(산란 문제)에서는 바닥상태 자체가 없어 변분법이 직접 적용되지 않는다.

**경계 3 — 계산 비용**: 헬륨은 2전자 — 정확한 6차원 슈뢰딩거 방정식. 탄소(6전자)는 18차원. 실제 계산에서는 DFT, 해트리-폭(Hartree-Fock), MP2, CCSD(T) 등의 계층적 근사가 필요하다.

---

## 🧬 횡단 원리

**최소작용 원리와의 유사성**: 고전역학의 $\delta S = 0$ 은 작용을 정류하는 경로를 찾는다. 변분법의 $\delta E[\psi] = 0$ 은 에너지를 정류하는 상태를 찾는다. 두 원리는 동일한 수학 구조 — 범함수의 정류점.

**불확정성 원리와 영점 에너지**: 무한우물의 $E_0 > 0$ 을 변분법으로도 확인할 수 있다. $\psi = 0$ (영점 에너지 없음)은 허용된 상태가 아니고($\Delta p \to 0$ 이 되어 불확정성 위반), 최적 시도 함수는 $E_0 = \hbar^2\pi^2/2mL^2 > 0$ 을 강제한다.

**섭동론과의 관계**: 2차 섭동 보정 $E_n^{(2)} \le 0$ (바닥상태)은 변분 원리와 정합적이다. 섭동론은 특정 함수족으로 한 변분 계산으로 해석할 수 있다.

---

## 🪜 창발

**밀도 범함수 이론(DFT)**: 호헨베르크-콘 정리는 에너지가 전자 밀도의 유일한 범함수임을 보이고, 콘-샴 방정식은 이 범함수의 변분 최솟값 조건이다. 현대 계산 화학·물리의 기반.

**변분 몬테카를로(VMC)**: 시도 함수에서 몬테카를로 샘플링으로 기댓값을 계산하고 매개변수를 최적화 — 10~1000 전자 시스템에 적용 가능.

**신경망 양자 상태(NQS)**: 딥러닝 네트워크를 시도 파동함수로 사용 — 매개변수 최적화가 신경망 학습으로. 강자성·고온 초전도의 많은 체 문제에 적용 중.

> **→ L0 variational 연결**: 변분의 수학적 구조, 오일러-라그랑주 방정식, 최적 제어 이론과의 연결은 **approximation-perturbation-distilled** 레포에서 심층 전개된다.

---

## 📐 예측·반증

| 예측 | 검증 방법 |
|------|----------|
| $E[\psi_\alpha] \ge E_0$ — 어떤 시도 함수에도 성립 | 수치 실험: 임의 $\alpha$ 로 계산, 항상 $E_{\min}$ 이상 |
| 헬륨 변분 추정: $-77.5$ eV (2% 오차) | 실험 $-79.0$ eV, 오차 $\sim 2\%$ |
| 레일리-리츠: $N$ 증가 시 단조 감소하는 상한 | 수치 실험 2: $N=1,2,3,4$ 수렴 확인 |
| $Z_{\text{eff}} < Z$ (차폐 효과) | $Z_{\text{eff}}^* = 27/16 \approx 1.69 < 2 = Z$ |

---

## 🤔 다음 질문

변분법은 에너지의 **상한**이다. 그렇다면 WKB 는 무엇을 주는가 — 고전 금지 영역에서 지수 감쇠, 전환점에서의 연결, 그리고 보어-조머펠트 양자화를 어떻게 $\hbar \to 0$ 반고전 극한에서 유도하는가?

---

## 📝 연습문제

**문제 1 (기초)** — 1D 조화진동자 $\hat{H} = -\frac{\hbar^2}{2m}\frac{d^2}{dx^2} + \frac{1}{2}m\omega^2 x^2$ 에 시도 함수 $\psi_\alpha(x) = e^{-\alpha x^2}$ 를 적용해 최적 $\alpha^*$ 를 구하고, 변분 에너지와 정확한 바닥상태 에너지를 비교하라.

<details>
<summary>해설</summary>

가우스 적분 $\int e^{-2\alpha x^2}dx = \sqrt{\pi/2\alpha}$ 를 이용:

$$\langle\psi_\alpha|\psi_\alpha\rangle = \sqrt{\frac{\pi}{2\alpha}}$$

$$\langle T\rangle = \frac{\hbar^2\alpha}{2m}\sqrt{\frac{\pi}{2\alpha}} \cdot \sqrt{\frac{2\alpha}{\pi}} = \frac{\hbar^2\alpha}{2m}$$

$$\langle V\rangle = \frac{m\omega^2}{2}\cdot\frac{1}{4\alpha}$$

$$E(\alpha) = \frac{\hbar^2\alpha}{2m} + \frac{m\omega^2}{8\alpha}$$

최적화 $\frac{dE}{d\alpha} = 0$:

$$\frac{\hbar^2}{2m} = \frac{m\omega^2}{8\alpha^2} \;\Rightarrow\; \alpha^* = \frac{m\omega}{2\hbar}$$

최솟값:

$$E_{\min} = \frac{\hbar^2}{2m}\cdot\frac{m\omega}{2\hbar} + \frac{m\omega^2}{8}\cdot\frac{2\hbar}{m\omega} = \frac{\hbar\omega}{4} + \frac{\hbar\omega}{4} = \frac{\hbar\omega}{2}$$

정확한 바닥상태 $E_0 = \hbar\omega/2$ — 오차 0%! 이는 가우스 시도 함수가 **정확한 바닥상태**이기 때문이다.

</details>

---

**문제 2 (심화)** — 수소 원자 바닥상태 에너지를 시도 함수 $\psi_\alpha(r) = e^{-\alpha r}$ 로 추정하라. 구 좌표계에서 운동 에너지와 퍼텐셜 에너지 기댓값을 계산하고, 변분으로 $\alpha^*$ 를 구해 정확한 에너지와 비교하라.

<details>
<summary>해설</summary>

정규화: $\int_0^\infty e^{-2\alpha r}\cdot 4\pi r^2 dr = \pi/\alpha^3$, 따라서 $N^2 = \alpha^3/\pi$.

운동 에너지: $\langle T\rangle = \frac{\hbar^2}{2m}\alpha^2$ (구 좌표 라플라시안 계산)

퍼텐셜: $\langle V\rangle = -\frac{e^2}{4\pi\epsilon_0}\cdot\alpha$ (원자단위로 $-\alpha$)

$$E(\alpha) = \frac{\hbar^2\alpha^2}{2m} - \frac{e^2\alpha}{4\pi\epsilon_0}$$

원자단위($\hbar=m=e^2/4\pi\epsilon_0=1$):

$$E(\alpha) = \frac{\alpha^2}{2} - \alpha$$

최적화: $\alpha^* = 1$ (원자단위: $\alpha^* = 1/a_0$)

$$E_{\min} = \frac{1}{2} - 1 = -\frac{1}{2} \text{ Hartree} = -13.6 \text{ eV}$$

정확한 값 $E_0 = -13.6$ eV — 오차 0%! $\psi \propto e^{-r/a_0}$ 가 정확한 수소 $1s$ 함수이기 때문. 변분 매개변수가 자동으로 $\alpha^* = 1/a_0$ 를 찾는다.

</details>

---

**문제 3 (논문 비평)** — 현대 전자구조 계산에서 DFT(밀도 범함수 이론)는 "교환-상관 에너지" $E_{xc}[\rho]$ 를 근사해야 한다. (a) 이 범함수를 정확히 알 수 없는 이유를 변분 원리의 관점에서 설명하라. (b) LDA(국소 밀도 근사)가 실제 분자 에너지를 항상 과소 또는 과대 평가하는 경향이 있는 이유를 논하라. (c) 변분법의 "항상 상한" 특성이 DFT 에서 왜 더 이상 직접 보장되지 않는지 설명하라.

<details>
<summary>해설</summary>

**(a)**: 정확한 $E_{xc}[\rho]$ 를 알면 슈뢰딩거 방정식을 정확히 푸는 것과 동등 — $N$-전자 파동함수의 모든 정보를 1전자 밀도로 압축해야 하므로 원칙적으로 무한히 비국소적이고 복잡하다. 실제로 다체 상관 효과를 정확히 표현하는 닫힌 형식이 존재하지 않음이 알려져 있다.

**(b)**: LDA는 균일 전자 가스의 교환-상관 에너지를 각 점의 밀도에 적용 — 실제 원자·분자의 밀도 기울기(gradient) 효과를 무시. 분자에서는 전자 밀도가 크게 변하므로 국소 근사가 correlation 에너지를 과소 또는 과대 추정. LDA는 결합 에너지를 과대평가하는 경향("overbinding") 이 알려져 있다.

**(c)**: 변분 원리 $E[\psi] \ge E_0$ 는 **파동함수**에 대한 것. DFT 에서는 에너지를 밀도 $\rho$ 의 범함수로 쓰는데, 만약 $E_{xc}[\rho]$ 를 근사하면 최솟값이 진짜 $E_0$ 아래로 떨어질 수 있다 — "variational collapse". 정확한 $E_{xc}$ 를 쓰면 DFT 도 변분 상한을 보장하지만, 근사적 범함수를 쓰는 순간 이 보장이 사라진다.

</details>

---

🧩 **Principle** — 임의의 시도 파동함수에 대한 에너지 기댓값은 항상 바닥상태 에너지의 상한 — 에르미트 스펙트럼 정리와 바닥상태 정의만으로 증명된다.

🔬 **Boundary** — 여기 상태에는 직교 조건이 필요하고, 시도 함수 공간이 실제 상태를 포함하지 않으면 임의로 최적화해도 수렴하지 않는다.

🪜 **Emergence** — DFT의 콘-샴 방정식, 변분 몬테카를로, 신경망 양자 상태가 모두 변분 원리의 수치·학습 구현이다.

---

<div align="center">

[◀ 이전: 섭동론(양자)](./02-perturbation-theory.md) · [🏠 README](../README.md) · [다음: WKB와 반고전 ▶](./04-wkb-semiclassical.md)

</div>

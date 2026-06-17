# ⚛️ 6-4. WKB와 반고전

$\hbar \to 0$ 극한은 양자를 고전으로 돌려보낸다. WKB(Wentzel-Kramers-Brillouin) 근사는 이 극한을 **체계적**으로 전개해 $\psi \sim p^{-1/2}e^{\pm i\int p\,dx/\hbar}$ 를 유도하고, 전환점을 건너는 연결 공식과 보어-조머펠트 양자화 규칙 $\oint p\,dx = (n+\frac{1}{2})h$ 를 도출한다. 대응원리의 정량적 구현. **→ L0 approximation** 연결.

---

## 🎯 핵심 질문

- 슈뢰딩거 방정식에 $\psi = e^{iS(x)/\hbar}$ 를 대입하면 $\hbar \to 0$ 에서 무엇이 나타나는가 — 해밀턴-야코비 방정식인가?
- 고전 허용 영역($E > V$)과 고전 금지 영역($E < V$)에서 WKB 해의 형태는 어떻게 다른가?
- 전환점에서 WKB 가 발산하는 이유는 무엇이고, Airy 함수가 어떻게 구출하는가?
- 보어-조머펠트 양자화 규칙 $\oint p\,dx = (n+\frac{1}{2})h$ 는 어디서 $\frac{1}{2}$ 이 나오는가?

---

## 🌍 어디서 나타나나

| 물리적 장면 | WKB 역할 |
|------------|---------|
| 알파 붕괴 수명 | 전위 장벽 투과율 $T\sim e^{-2\int|p|dx/\hbar}$ → 가이거-너털 법칙 |
| 진공 요동과 양자 터널링 | 순간자(instanton) — 유클리드 경로적분의 안장점 |
| 조화진동자 준위 (반고전 확인) | $\oint p\,dx = (n+\frac{1}{2})h$, 정확한 에너지 재현 |
| 대기·해양 파동 | 내부파·음향파의 기준면 근사(WKB analogy) |
| 행성 궤도의 세차 (PN 근사) | 중력 퍼텐셜에서 유사 WKB 전개 |

---

## 🔍 직관의 함정

**함정 1 — "WKB 는 고전역학이다"**  
아니다. WKB 는 $\hbar \to 0$ 의 첫 번째 항을 취한 **반고전 근사**다. 터널링($E < V$ 영역 투과)은 순수 양자 효과이며 WKB 가 포착한다 — 고전역학은 터널링이 없다.

**함정 2 — "보어-조머펠트에서 $\frac{1}{2}$ 은 임의로 더한 것이다"**  
아니다. 전환점 연결 공식에서 Airy 함수의 위상이 $\pi/4$ 씩 두 번 더해지며, 이것이 정확히 $\frac{1}{2}h$ 를 강제한다. 보어의 원래 규칙 $\oint p\,dx = nh$ 는 이 위상을 무시해 오차가 있었다.

**함정 3 — "전환점 연결 공식은 항상 유효하다"**  
전환점 근처($p \to 0$)에서 WKB 자체가 발산한다. 연결 공식은 Airy 함수를 매개로 한 패치이며, 전환점 두 개가 너무 가까우면(얇은 장벽) 연결 공식이 교차 干涉하여 수정이 필요하다.

---

## ⚙️ 제1원리 유도

### 1. WKB 파동함수의 유도

1D 정상상태 슈뢰딩거 방정식:

$$-\frac{\hbar^2}{2m}\frac{d^2\psi}{dx^2} + V(x)\psi = E\psi$$

$\psi(x) = e^{iS(x)/\hbar}$ 로 놓으면 ($S$ 는 복소 수):

$$\frac{i\hbar}{2m}S'' - \frac{1}{2m}(S')^2 + [E - V(x)] = 0$$

$S = S_0 + \hbar S_1 + \hbar^2 S_2 + \cdots$ 로 전개.

**$\hbar^0$ 계수**: $-\frac{(S_0')^2}{2m} + [E-V] = 0$

$$S_0' = \pm p(x), \qquad p(x) = \sqrt{2m[E-V(x)]}$$

이것은 고전 해밀턴-야코비 방정식 $\frac{p^2}{2m} + V = E$ 이다. $\square$

**$\hbar^1$ 계수**: $\frac{i}{2m}S_0'' = \frac{S_0' S_1'}{m}$, 따라서:

$$S_1' = \frac{i}{2}\frac{S_0''}{S_0'} = \frac{i}{2}\frac{d}{dx}\ln p$$

$$S_1 = \frac{i}{2}\ln p + \text{const}$$

두 계수를 합산:

$$\psi \approx e^{iS_0/\hbar + iS_1} = \frac{C}{\sqrt{p(x)}}e^{\pm\frac{i}{\hbar}\int^x p(x')\,dx'}$$

$$\boxed{\psi_{\text{WKB}}(x) = \frac{A}{\sqrt{p(x)}}\exp\!\left(\frac{i}{\hbar}\int^x p(x')\,dx'\right) + \frac{B}{\sqrt{p(x)}}\exp\!\left(-\frac{i}{\hbar}\int^x p(x')\,dx'\right)}$$

$\square$

**물리적 해석**: $|\psi|^2 \propto 1/p$ — 입자가 느린 곳($p$ 작음)에서 확률 밀도가 큼. 고전 통계(시간의 역수)와 동일한 구조.

### 2. 고전 금지 영역 ($E < V$)

$E < V$ 에서 $p(x) = \sqrt{2m[E-V]} = i\kappa$, $\kappa = \sqrt{2m[V-E]} > 0$:

$$\psi_{\text{WKB}}(x) = \frac{C}{\sqrt{\kappa(x)}}\exp\!\left(\pm\frac{1}{\hbar}\int^x \kappa(x')\,dx'\right)$$

지수 감쇠 해가 고전 금지 영역에서 터널링을 기술한다. 투과율:

$$T \approx \exp\!\left(-\frac{2}{\hbar}\int_{x_1}^{x_2}\kappa(x)\,dx\right) = e^{-2\int|p|dx/\hbar}$$

$\square$

### 3. 전환점과 연결 공식

전환점 $x = a$ 에서 $p(a) = 0$ — WKB 해의 $1/\sqrt{p}$ 가 발산한다. $V(x) \approx V'(a)(x-a)$ 로 선형 근사하면 슈뢰딩거 방정식이 **Airy 방정식**이 된다:

$$\frac{d^2\psi}{d\xi^2} = \xi\psi, \qquad \xi = \left(\frac{2mV'(a)}{\hbar^2}\right)^{1/3}(x-a)$$

Airy 함수 $\text{Ai}(\xi)$, $\text{Bi}(\xi)$ 는 전환점 양쪽에서 WKB 와 점근적으로 일치:

$$\text{Ai}(\xi) \sim \begin{cases} \dfrac{1}{\sqrt{\pi}|\xi|^{1/4}}e^{-\frac{2}{3}|\xi|^{3/2}} & \xi \to +\infty \text{ (금지)} \\ \dfrac{1}{\sqrt{\pi}|\xi|^{1/4}}\cos\!\left(\frac{2}{3}|\xi|^{3/2} - \frac{\pi}{4}\right) & \xi \to -\infty \text{ (허용)} \end{cases}$$

**연결 공식** (오른쪽 전환점 $x = b$):

$$\frac{2}{\sqrt{p}}\cos\!\left(\int_x^b \frac{p}{\hbar}dx - \frac{\pi}{4}\right) \longleftrightarrow \frac{1}{\sqrt{\kappa}}e^{-\int_b^x\kappa/\hbar\,dx}$$

$\pi/4$ 위상 이동이 핵심이다. $\square$

### 4. 보어-조머펠트 양자화 규칙

두 전환점 $x_1$, $x_2$ ($p(x_1)=p(x_2)=0$) 사이 우물에서 파동함수의 단일값 조건을 적용:

왼쪽 전환점에서 연결: 위상 $+\pi/4$  
오른쪽 전환점에서 연결: 위상 $+\pi/4$

두 방향 전파의 간섭 조건 (정상파 = 공명 조건):

$$\int_{x_1}^{x_2}\frac{p(x)}{\hbar}dx - \frac{\pi}{4} - \frac{\pi}{4} = n\pi, \quad n = 0, 1, 2, \ldots$$

$$\int_{x_1}^{x_2} p(x)\,dx = \left(n + \frac{1}{2}\right)\frac{h}{2}$$

완전한 왕복 경로($x_1 \to x_2 \to x_1$)에 대한 위상 조건:

$$\boxed{\oint p(x)\,dx = \left(n + \frac{1}{2}\right)h, \quad n = 0, 1, 2, \ldots}$$

$\frac{1}{2}$ 이 **두 전환점의 Airy 위상 $\pi/4$ 합**에서 강제된다. 보어의 원래 규칙 $\oint p\,dx = nh$ 는 이 위상을 무시한 근사였다. $\square$

### 5. 조화진동자 검증

$V = \frac{1}{2}m\omega^2 x^2$, $E = E_n$ 에서 전환점 $x_\pm = \pm\sqrt{2E_n/m\omega^2}$.

$$\oint p\,dx = \int_{x_-}^{x_+}2\sqrt{2m\left(E_n - \frac{1}{2}m\omega^2 x^2\right)}\,dx$$

치환 $x = x_+ \sin\theta$:

$$\oint p\,dx = \frac{2\pi E_n}{\omega} = \frac{E_n}{\nu}$$

보어-조머펠트:

$$\frac{E_n}{\nu} = \left(n+\frac{1}{2}\right)h \;\Rightarrow\; E_n = \left(n+\frac{1}{2}\right)h\nu = \left(n+\frac{1}{2}\right)\hbar\omega$$

정확한 양자역학적 결과와 동일. $\square$

> **→ L0 approximation 연결**: WKB 근사의 유효성 조건 $|\lambda_\text{dB}' | \ll 1$ 의 정밀한 분석, 고차 WKB 보정, 다차원 WKB, 복소 전환점은 **approximation-perturbation-distilled** 레포에서 전개된다.

---

## 🧪 실험·관측 증거

WKB 반고전 예측을 정확한 수치 해와 대조한다.

### 실험 1 — WKB 터널링 투과율 vs 수치 해

```python
import numpy as np
from scipy.linalg import eigh

def schrodinger_scatter(V, x, E, hbar=1.0, m=1.0):
    """
    전송 행렬법으로 투과율 계산
    V: 퍼텐셜 배열, x: 격자, E: 에너지
    """
    dx = x[1] - x[0]
    N = len(x)
    # 전송 행렬 누적
    M = np.eye(2, dtype=complex)
    for i in range(N-1):
        k_sq = 2 * m * (E - V[i]) / hbar**2
        k = np.sqrt(k_sq + 0j)
        # 단일 슬라이스 전송 행렬
        if np.abs(k) < 1e-10:
            layer = np.array([[1, dx], [0, 1]], dtype=complex)
        else:
            cos_kd = np.cos(k * dx)
            sin_kd = np.sin(k * dx)
            layer = np.array([
                [cos_kd, sin_kd / k],
                [-k * sin_kd, cos_kd]
            ], dtype=complex)
        M = layer @ M
    return M

# 사각 장벽: 0 ≤ x ≤ a 에서 V₀, 나머지 0
hbar = 1.0
m = 1.0
V0 = 5.0   # 장벽 높이
a = 2.0    # 장벽 폭

x = np.linspace(0, a, 500)
dx = x[1] - x[0]
V = V0 * np.ones_like(x)

E_arr = np.linspace(0.5, 4.5, 100)  # E < V₀ (터널링 영역)
T_exact = np.zeros(len(E_arr))
T_wkb = np.zeros(len(E_arr))

for i, E in enumerate(E_arr):
    # 전송 행렬법 (수치)
    kappa = np.sqrt(2 * m * (V0 - E)) / hbar  # 허수 파수
    # 사각 장벽 해석 공식
    sinh_val = np.sinh(kappa * a)
    T_exact[i] = 1.0 / (1 + (V0**2 * sinh_val**2) / (4 * E * (V0 - E)))
    # WKB 투과율: T ≈ exp(-2κa)
    T_wkb[i] = np.exp(-2 * kappa * a)

# 비교 출력
print("E     | T_exact  | T_WKB    | 비율")
print("-" * 45)
for i in [0, 10, 30, 50, 70, 90]:
    E = E_arr[i]
    print(f"{E:.2f}  | {T_exact[i]:.6f} | {T_wkb[i]:.6f} | "
          f"{T_wkb[i]/T_exact[i]:.3f}")

# WKB 유효성 조건: |d(λ_dB)/dx| << 1
# λ_dB = 2πħ/p, d(λ)/dx = 2πħ F/(p³) 여기서 F = -dV/dx
print("\nWKB 유효성 지표 |dλ/dx| (장벽 내부, V=V₀=const):")
E_test = 2.0
kappa_test = np.sqrt(2*m*(V0-E_test))/hbar
lambda_dB = 2*np.pi/kappa_test
print(f"  E={E_test}, κ={kappa_test:.4f}, λ_dB={lambda_dB:.4f}")
print(f"  dV/dx = 0 (장벽 내부) → |dλ/dx| = 0 ✓")
print(f"  전환점 근처에서 p→0 이므로 WKB 붕괴 (Airy 필요)")
```

---

### 실험 2 — 보어-조머펠트 vs 정확한 양자 에너지

```python
import numpy as np
from scipy.integrate import quad

hbar = 1.0
m = 1.0

# 1D 조화진동자 보어-조머펠트 적분 확인
omega = 1.0

def bohr_sommerfeld_HO(n, omega=1.0):
    """
    조화진동자: ∮ p dx = (n+1/2)h
    E_n = (n+1/2)ħω
    """
    E = (n + 0.5) * hbar * omega
    # 전환점 x± = ±√(2E/mω²)
    x_plus = np.sqrt(2 * E / (m * omega**2))
    # ∮ p dx = 2∫₀^{x_+} √(2m(E-V)) dx
    def integrand(x):
        return np.sqrt(max(2 * m * (E - 0.5 * m * omega**2 * x**2), 0))
    integral, _ = quad(integrand, 0, x_plus)
    action = 2 * integral  # 전체 왕복
    quantization = (n + 0.5) * 2 * np.pi * hbar  # (n+1/2)h
    return E, action, quantization

print("조화진동자 보어-조머펠트 검증")
print(f"{'n':>3} | {'E_n(QM)':>10} | {'∮p dx':>12} | {'(n+1/2)h':>12} | 오차")
print("-" * 60)
for n in range(5):
    E, action, target = bohr_sommerfeld_HO(n)
    print(f"{n:>3} | {E:>10.4f} | {action:>12.6f} | {target:>12.6f} | {abs(action-target)/target*100:.2e}%")

print()

# 무한 사각우물 보어-조머펠트: ∮ p dx = nπh (전환점에 위상 없음 — 딱딱한 벽)
# 실제로는 (n+1/2)h 이지만 무한우물은 전환점이 수직 — 위상 π/2 기여가 다름
L = 1.0
print("무한우물 보어-조머펠트 (전환점 위상 = π/2 × 2):")
print(f"{'n':>3} | {'E_n(WKB)':>12} | {'E_n(정확)':>12} | 비율")
print("-" * 45)
for n in range(1, 6):
    # 무한우물 WKB: 전환점이 수직이므로 위상 π/2 × 2 = π → n만 등장
    # ∮p dx = nh → p·2L = nh → p = nπħ/L → E = n²π²ħ²/2mL²
    E_wkb = (n * np.pi * hbar / (2 * L))**2 / (2 * m)  # 보어 원래 규칙 (n 만)
    E_exact = (n * np.pi * hbar)**2 / (2 * m * (2*L)**2)  # 정확한 값
    # 더 정확하게: 무한우물 전환점에서 위상 π/2 발생 (완전 반사)
    # 양쪽 전환점 합산 → π → ∮ p dx = nh 이지만 n은 1부터
    print(f"{n:>3} | {E_wkb:>12.4f} | {E_exact:>12.4f} | {E_wkb/E_exact:.4f}")
```

---

## 🔬 경계

**경계 1 — WKB 유효성 조건**:

$$\left|\frac{d\lambda_\text{dB}}{dx}\right| = \left|\frac{d}{dx}\frac{2\pi\hbar}{p}\right| = \frac{2\pi\hbar}{p^2}\left|\frac{dV}{dx}\right| \ll 1$$

$p \to 0$ 인 전환점 근처에서 이 조건이 반드시 깨진다. Airy 함수로의 패치가 필수.

**경계 2 — 얇은 장벽 (두 전환점 근접)**: 두 전환점이 $\sim\lambda_\text{dB}$ 이내로 근접하면 연결 공식이 교차 干涉 — 수정된 WKB 또는 수치 계산이 필요하다.

**경계 3 — 다차원**: 1D WKB 는 2D, 3D 로 직접 일반화되지 않는다. 다차원에서는 각운동량 장벽, 전환면(caustic)에서 더 복잡한 위상 기여(Maslov 지수)가 등장한다.

**경계 4 — 복소 전환점**: 순간자(instanton) 계산에서 복소 $x$ 로 해석 연속하면 탈당-사다리 기여를 포착 — Borel 총합과 레지 대학의 영역.

---

## 🧬 횡단 원리

**해밀턴-야코비와의 동일성 (Ch5-01)**: WKB 의 $S_0' = p$ 는 고전 작용의 운동량 표현 $p = \partial S/\partial q$ — 양자에서 $\hbar \to 0$ 극한이 고전 해밀턴-야코비 방정식으로 수렴.

**대응원리의 정량화**: 보어-조머펠트는 "각 양자수 $n$ 에 해당하는 위상 공간 넓이 = $(n+\frac{1}{2})h$" — 대응원리의 수학적 표현. $n \gg 1$ 에서 $\frac{1}{2}$ 이 무시 가능 → 고전으로 수렴.

**경로적분과의 연결 (Ch6-05)**: WKB 해는 정류위상(stationary phase) 근사를 한 경로적분 — 모든 경로 중 $\delta S = 0$ 만족 경로의 기여. 반고전 근사 = 1루프 경로적분.

---

## 🪜 창발

**알파 붕괴 — 가이거-너털 법칙**: 핵 내부 알파 입자가 쿨롱 장벽을 터널링. 수명 $\tau \propto e^{+2G}$, $G = \int\kappa\,dx/\hbar$ (가모프 인자). 수명이 $10^{-6}$ s 에서 $10^{10}$ 년에 이르는 막대한 범위를 단 하나의 지수 공식이 기술한다.

**주사 터널 현미경(STM)**: 탐침-시료 간격 $d$ 에 전류 $I \propto e^{-2\kappa d}$ — WKB 터널링이 원자 분해능 이미징을 가능케 한다.

**반도체 터널 소자**: 에사키(Esaki) 터널 다이오드, 플래시 메모리의 파울러-노르트하임 터널링이 WKB 로 기술된다.

**우주론적 터널링**: 거짓 진공(false vacuum) 붕괴율 $\Gamma \propto e^{-S_E/\hbar}$, $S_E$ 는 유클리드 작용 — WKB 의 허수 시간(터널) 버전.

> **→ L0 approximation 연결**: WKB 근사의 수학적 기초(JWKB 이론), 비선형 연결 공식, 다차원 WKB(Maslov 지수), 복소 시간 방법은 **approximation-perturbation-distilled** 레포에서 전개된다.

---

## 📐 예측·반증

| 예측 | 검증 방법 |
|------|----------|
| $T \approx e^{-2\kappa a}$ (사각 장벽) | 수치 실험 1: 정확한 해와 비교 — 두꺼운 장벽에서 일치 |
| 조화진동자 $E_n = (n+\frac{1}{2})\hbar\omega$ 재현 | 보어-조머펠트 적분 수치 확인 (실험 2) |
| 알파 붕괴 수명 $\ln\tau \propto Z/\sqrt{E}$ (가이거-너털) | 핵 데이터로 직접 검증 가능 |
| STM 전류 $I \propto e^{-2d\sqrt{2m\phi}/\hbar}$ | 간격-전류 곡선의 지수 의존성 |

---

## 🤔 다음 질문

WKB 는 고전 경로 **하나**에 집중한다. 그런데 양자역학의 완전한 그림은 **모든 경로의 합**이다 — 경로적분 $K = \int\mathcal{D}x\,e^{iS[x]/\hbar}$. WKB 는 이 합에서 어떤 경로를 취한 것인가? 그리고 $\hbar \to 0$ 극한에서 정류위상 조건 $\delta S = 0$ 이 최소작용을 어떻게 회복하는가?

---

## 📝 연습문제

**문제 1 (기초)** — WKB 유효성 조건 $|d\lambda_\text{dB}/dx| \ll 1$ 을 이용해, 선형 퍼텐셜 $V(x) = Fx$ (균일 전기장) 에서 WKB 가 붕괴하는 영역을 전환점 $x_0 = E/F$ 근방에서 구하라. 유효성이 보장되는 최소 거리를 $F, E$ 로 표현하라.

<details>
<summary>해설</summary>

$p(x) = \sqrt{2m(E-Fx)}$, $\lambda_\text{dB} = 2\pi\hbar/p$.

$$\left|\frac{d\lambda_\text{dB}}{dx}\right| = \frac{2\pi\hbar mF}{p^3} = \frac{2\pi\hbar mF}{[2m(E-Fx)]^{3/2}}$$

전환점 $x_0 = E/F$ 에서 $p \to 0$ 으로 발산. WKB 유효성 조건:

$$\frac{2\pi\hbar mF}{[2m(E-Fx)]^{3/2}} \ll 1$$

$[2m(E-Fx)]^{3/2} \gg 2\pi\hbar mF$, 따라서 $E - Fx \gg \left(\frac{\pi\hbar F\sqrt{m}}{\sqrt{2}}\right)^{2/3}$

특성 거리: $\Delta x = x_0 - x \gg \left(\frac{\pi^2\hbar^2 F}{2m^2}\right)^{1/3}/F$

이 조건이 깨지는 전환점 근방에서 Airy 함수(선형 퍼텐셜의 정확한 해)로 교체해야 한다.

</details>

---

**문제 2 (심화)** — 수소 원자의 라디알 방정식을 반고전 근사로 다루어 에너지 준위를 보어-조머펠트 양자화로 유도하라. 원심 퍼텐셜 $\hbar^2\ell(\ell+1)/2mr^2$ 의 처리에서 $\ell \to \ell + \frac{1}{2}$ 의 Langer 수정이 왜 필요한지 설명하라.

<details>
<summary>해설</summary>

라디알 슈뢰딩거 방정식에서 유효 퍼텐셜:

$$V_\text{eff}(r) = -\frac{e^2}{r} + \frac{\hbar^2\ell(\ell+1)}{2mr^2}$$

WKB 양자화 조건을 라디알 방향에 적용:

$$\int_{r_1}^{r_2}\sqrt{2m(E-V_\text{eff})}\,dr = \left(n_r + \frac{1}{2}\right)\pi\hbar$$

$r=0$ 근처에서 원심 장벽이 있어 전환점이 존재. 구형 대칭 때문에 $r=0$ 의 경계 조건이 **반전환점**(구면 반사) 처럼 작동 — 위상 기여가 $\pi/4$ 가 아닌 $\pi/2$.

**Langer 수정**: 1D WKB 를 구면 좌표에 바로 적용하면 $\ell(\ell+1) \to \ell^2$ 로 위상 오차 발생. 올바른 처리는 $u = rR(r)$ 로 치환 후 $\ell(\ell+1) \to (\ell+\frac{1}{2})^2$ 의 Langer 대체.

이 보정으로 보어-조머펠트 적분이 정확한 수소 에너지 $E_n = -me^4/2\hbar^2n^2 = -13.6\text{eV}/n^2$, $n = n_r + \ell + 1$ 을 재현한다.

</details>

---

**문제 3 (논문 비평)** — 가이거-너털 법칙은 1911년에 경험적으로 발견되었고, 가모프(1928)가 WKB 터널링으로 이론적으로 유도했다. (a) 가모프 인자 $G = \int_{r_1}^{r_2}\kappa(r)dr/\hbar$ 를 실제 쿨롱 퍼텐셜로 계산하고 수명 $\tau$ 와의 관계를 쓰라. (b) 실험 데이터에서 $\ln\tau$ 대 $1/\sqrt{E_\alpha}$ 의 선형 관계를 어떻게 검증하겠는가? (c) 가이거-너털 법칙의 "경계" — WKB 가 실패하는 조건은 무엇인가?

<details>
<summary>해설</summary>

**(a) 가모프 인자**: 핵 반지름 $r_1 = R_\text{nuc}$, 쿨롱 장벽 소멸점 $r_2 = 2Ze^2/4\pi\epsilon_0 E_\alpha$에서

$$G = \frac{1}{\hbar}\int_{r_1}^{r_2}\sqrt{2m_\alpha\left(\frac{2Ze^2}{4\pi\epsilon_0 r}-E_\alpha\right)}dr \approx \pi Z_d e^2/\hbar v_\alpha$$

(쿨롱 적분; $v_\alpha$ 는 알파 입자 속도, $Z_d$ 는 딸핵 전하)

수명: $\tau \sim \frac{1}{\nu_0}e^{+2G}$, $\nu_0$ 는 핵 내 알파 진동 진동수.

**(b) 검증**: 다양한 핵종의 알파 에너지 $E_\alpha$ 와 수명 $\tau$ 를 수집. $\ln\tau$ 대 $E_\alpha^{-1/2}$ 그래프에서 기울기 $\propto Z_d$ 와 절편을 비교 — 가이거-너털 법칙이 직선 관계를 예측. 실험적으로 수명이 $10^{-6}$ s 에서 $10^{17}$ 년에 걸쳐 $\sim 23$ 오더의 범위를 하나의 지수 공식이 기술.

**(c) 경계**: 
- 아주 가벼운 핵(핵자 수 $A \lesssim 8$): 핵 구조가 단순한 2체 모형으로 기술되지 않음
- 양성자 방출: 쿨롱 장벽 + 원심 장벽의 결합 → 단순 WKB 수정 필요
- 전환점 간격이 드브로이 파장 수준으로 좁은 경우(공명 터널링): 수정된 WKB 또는 수치 행렬 계산 필요

</details>

---

🧩 **Principle** — $\psi = e^{iS/\hbar}$ 전개에서 $\hbar^0$ 항은 고전 해밀턴-야코비, $\hbar^1$ 항은 진폭 $1/\sqrt{p}$ 를 주며, 두 전환점의 Airy 위상이 정확히 $h/2$ 를 보어-조머펠트에 더한다.

🔬 **Boundary** — 전환점에서 $p\to0$ 으로 WKB 가 발산하므로 Airy 패치가 필수이고, 두 전환점이 $\lambda_\text{dB}$ 이내로 근접하거나 다차원에서 Maslov 지수가 필요하다.

🪜 **Emergence** — 알파 붕괴 수명의 가이거-너털 법칙, STM 원자 분해능, 반도체 터널 소자, 거짓 진공 붕괴율이 모두 WKB 터널링에서 나온다.

---

<div align="center">

[◀ 이전: 변분법(양자)](./03-variational-method.md) · [🏠 README](../README.md) · [다음: 경로적분 맛보기 ▶](./05-path-integral.md)

</div>

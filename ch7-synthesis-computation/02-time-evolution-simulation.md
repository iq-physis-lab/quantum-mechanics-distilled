# ⚛️ 2. 시간발전 시뮬레이션 — 스플릿-스텝 푸리에로 파속을 보다

정지 상태의 에너지 준위를 구하는 것과, 파속이 실시간으로 분산하고 반사되고 장벽을 터널링하는 것을 시뮬레이션으로 직접 보는 것은 다르다. 이 문서는 스플릿-스텝 푸리에(split-step Fourier) 방법으로 파속의 시간발전을 계산하고, WKB 투과율 예측과 수치 결과를 나란히 비교한다.

---

## 🎯 핵심 질문

시간 의존 슈뢰딩거 방정식 $i\hbar\partial_t\psi = \hat{H}\psi$ 를 수치적으로 적분할 때, 운동에너지 연산자 $\hat{T}$ 와 포텐셜 에너지 연산자 $\hat{V}$ 의 비가환성 $[\hat{T}, \hat{V}] \neq 0$ 은 어떻게 처리하는가? 스플릿-스텝 방법이 이것을 Trotter-Suzuki 분해로 해결하는 방식은? 그리고 수치 시뮬레이션에서 계산된 투과율 $T_{\text{num}}$ 이 WKB 예측

$$T_{\text{WKB}} \sim \exp\!\left(-\frac{2}{\hbar}\int_{x_1}^{x_2} |p(x)|\,dx\right), \quad p(x) = \sqrt{2m(V(x) - E)}$$

와 얼마나 일치하는가?

---

## 🌍 어디서 나타나나

- **알파 붕괴**: 핵 내부의 알파 입자가 쿨롱 장벽을 터널링 — 가이거-너탈 법칙의 수치 확인
- **터널 다이오드·STM**: 전류가 고전적으로 절연된 장벽을 통과 — $I \propto e^{-2\kappa d}$, $\kappa = \sqrt{2m\phi}/\hbar$
- **분자 반응 동역학**: 화학 반응의 전이 상태에서 영점 에너지 터널링이 반응 속도를 높인다
- **레이저 물리**: 강한 레이저 장에서의 이온화(over-barrier / tunnel ionization)

---

## 🔍 직관의 함정

**함정 1 — "터널링이면 다 통과한다"**: 투과율 $T \in [0, 1]$ — 장벽이 두껍고 높을수록 $T \to 0$. 장벽 너머로 전달되는 것은 *확률진폭의 일부*이지 입자 전체가 아니다. 파속은 반사파와 투과파로 나뉜다.

**함정 2 — "WKB는 항상 맞다"**: WKB는 $\lambda_{\text{dB}} \ll$ 포텐셜 변화 스케일인 반고전 근사. 얇은 장벽(폭 $d \lesssim \lambda_{\text{dB}}$)에서 WKB 는 과소추정하고, 전환점(turning point) 근처에서 Airy 함수 연결이 필요하다.

**함정 3 — "수치 발전이 항상 확률 보존을 한다"**: 단순 Euler 시간적분은 비유니터리 — 확률이 새어나간다. 스플릿-스텝이 유니터리를 *구조적으로* 보장하는 이유를 이해해야 한다.

---

## ⚙️ 제1원리 유도

### 1. 형식적 해와 Trotter-Suzuki 분해

시간 $\Delta t$ 후 파동함수의 형식 해:

$$\psi(x, t + \Delta t) = e^{-i\hat{H}\Delta t/\hbar}\psi(x, t) = e^{-i(\hat{T} + \hat{V})\Delta t/\hbar}\psi$$

$[\hat{T}, \hat{V}] \neq 0$ 이므로 $e^{-i(\hat{T}+\hat{V})\Delta t/\hbar} \neq e^{-i\hat{T}\Delta t/\hbar} e^{-i\hat{V}\Delta t/\hbar}$.

**Trotter-Suzuki 2차 분해** (대칭 스플릿):

$$e^{-i(\hat{T}+\hat{V})\Delta t/\hbar} = e^{-i\hat{V}\Delta t/2\hbar}\,e^{-i\hat{T}\Delta t/\hbar}\,e^{-i\hat{V}\Delta t/2\hbar} + O\!\left((\Delta t)^3\right)$$

오차는 $O((\Delta t)^3)$ — 2차 정확도. 각 인자:

- $e^{-i\hat{V}\Delta t/2\hbar}$: 위치공간에서 곱셈 연산 (대각 행렬)
- $e^{-i\hat{T}\Delta t/\hbar}$: 운동량 공간에서 곱셈 연산 (FFT 대각화)

### 2. 알고리즘 (한 타임스텝)

$$\psi \;\xrightarrow{\times\, e^{-iV\Delta t/2\hbar}}\; \tilde\psi \;\xrightarrow{\mathcal{F}}\; \hat\psi(k) \;\xrightarrow{\times\, e^{-i\hbar k^2\Delta t/2m}}\; \hat\psi'(k) \;\xrightarrow{\mathcal{F}^{-1}}\; \psi' \;\xrightarrow{\times\, e^{-iV\Delta t/2\hbar}}\; \psi(t+\Delta t)$$

각 단계가 복소수 곱셈 — 유니터리성이 구조적으로 보장된다.

### 3. WKB 투과율

포텐셜 $V(x)$ 의 고전 금지 영역 $[x_1, x_2]$ 에서 $V(x) > E$:

$$T_{\text{WKB}} = \exp\!\left(-\frac{2}{\hbar}\int_{x_1}^{x_2}\!\sqrt{2m(V(x) - E)}\,dx\right)$$

직사각형 장벽 ($V_0$, 폭 $d$):

$$T_{\text{WKB}} = \exp\!\left(-\frac{2d}{\hbar}\sqrt{2m(V_0 - E)}\right) = e^{-2\kappa d}, \quad \kappa = \frac{\sqrt{2m(V_0-E)}}{\hbar}$$

수치 투과율:

$$T_{\text{num}} = \int_{x > x_2} |\psi(x, T_{\text{final}})|^2\,dx$$

$\square$

---

## 🧪 실험·관측 증거

### 실험 1 — 파속의 분산과 반사

```python
"""
실험 1: 자유 입자 파속 분산 + 단일 장벽 반사
스플릿-스텝 푸리에 시간발전
"""
import numpy as np
import matplotlib.pyplot as plt

# ─── 격자 설정 ───
hbar, m = 1.0, 1.0
Nx   = 2048
L    = 100.0
x    = np.linspace(-L/2, L/2, Nx, endpoint=False)
dx   = x[1] - x[0]
dt   = 0.005
Nstep = 1200

# 운동량 격자 (FFT 주파수)
k    = 2 * np.pi * np.fft.fftfreq(Nx, d=dx)

# ─── 초기 파속: 가우스 파속 ───
x0   = -15.0    # 초기 위치
k0   = 3.0      # 초기 운동량 (→ 양의 방향)
sigma = 2.0     # 공간 폭

psi0 = np.exp(-(x - x0)**2 / (2 * sigma**2) + 1j * k0 * x)
psi0 /= np.sqrt(np.trapz(np.abs(psi0)**2, x))   # 정규화

# ─── 포텐셜: 단일 직사각형 장벽 ───
V0   = 6.0      # 장벽 높이
d    = 2.0      # 장벽 폭
V    = np.where((x > 0) & (x < d), V0, 0.0)

# ─── 전파 연산자 사전 계산 ───
expV_half = np.exp(-1j * V * dt / (2 * hbar))
expT_full = np.exp(-1j * hbar * k**2 * dt / (2 * m))

# ─── 스플릿-스텝 시간발전 ───
psi = psi0.copy()
snapshots = {0: np.abs(psi)**2}
snap_times = [300, 600, 900, 1200]

for step in range(1, Nstep + 1):
    # (1) V/2 위상 kick (위치공간)
    psi *= expV_half
    # (2) T 위상 kick (운동량공간)
    psi_k = np.fft.fft(psi)
    psi_k *= expT_full
    psi = np.fft.ifft(psi_k)
    # (3) V/2 위상 kick (위치공간)
    psi *= expV_half

    if step in snap_times:
        snapshots[step] = np.abs(psi)**2

# ─── 확률 보존 확인 ───
norm = np.trapz(np.abs(psi)**2, x)
print(f"최종 규범(정규화): {norm:.8f}  (1.0 이어야 함)")

# ─── 투과율 계산 ───
T_num = np.trapz(np.abs(psi)**2 * (x > d), x)
R_num = np.trapz(np.abs(psi)**2 * (x < 0), x)
print(f"\n투과율  T = {T_num:.4f}")
print(f"반사율  R = {R_num:.4f}")
print(f"T + R   = {T_num + R_num:.6f}  (1.0 이어야 함)")

E_kin = hbar**2 * k0**2 / (2 * m)
kappa = np.sqrt(2 * m * (V0 - E_kin)) / hbar
T_WKB = np.exp(-2 * kappa * d)
print(f"\nWKB 투과율: {T_WKB:.4f}")
print(f"수치 투과율: {T_num:.4f}")
print(f"상대 오차:  {abs(T_num - T_WKB)/T_WKB*100:.2f}%")

# ─── 시각화 ───
fig, axes = plt.subplots(2, 2, figsize=(13, 9))
axes = axes.flatten()
titles = ["초기 (t=0)", f"t={snap_times[0]*dt:.1f}", f"t={snap_times[1]*dt:.1f}",
          f"t={snap_times[2]*dt:.1f}"]
snap_keys = [0] + snap_times[:3]

for ax, key, title in zip(axes, snap_keys, titles):
    rho = snapshots[key]
    ax.plot(x, rho, "royalblue", lw=1.6)
    # 장벽 표시
    ax.fill_between(x, 0, np.where((x > 0) & (x < d), max(rho)*0.8, 0),
                    alpha=0.25, color="red", label="장벽 $V_0$")
    ax.set_xlim(-35, 25)
    ax.set_ylim(bottom=0)
    ax.set_xlabel("$x$", fontsize=11)
    ax.set_ylabel("$|\\psi|^2$", fontsize=11)
    ax.set_title(title, fontsize=12)
    ax.legend(fontsize=9)

plt.suptitle(f"가우스 파속의 장벽 산란: $k_0={k0}$, $V_0={V0}$, $d={d}$", fontsize=13)
plt.tight_layout()
plt.savefig("wavepacket_scattering.png", dpi=150)
plt.show()
print("✓ 저장: wavepacket_scattering.png")
```

---

### 실험 2 — 투과율 vs 장벽 두께: WKB 대조

```python
"""
실험 2: 장벽 두께 d 변화에 따른 투과율
수치 T_num 과 WKB T_WKB 비교
"""
import numpy as np
import matplotlib.pyplot as plt

hbar, m = 1.0, 1.0
Nx = 2048; L = 100.0
x  = np.linspace(-L/2, L/2, Nx, endpoint=False)
dx = x[1] - x[0]
dt = 0.004
k  = 2 * np.pi * np.fft.fftfreq(Nx, d=dx)

k0    = 2.5     # 입사 운동량
V0    = 5.0     # 장벽 높이
sigma = 1.8     # 파속 폭
x0    = -18.0
E_kin = hbar**2 * k0**2 / (2 * m)

d_vals = np.linspace(0.5, 5.0, 12)
T_num_vals = []
T_WKB_vals = []

for d in d_vals:
    V = np.where((x > 0) & (x < d), V0, 0.0)
    psi = np.exp(-(x - x0)**2 / (2 * sigma**2) + 1j * k0 * x)
    psi /= np.sqrt(np.trapz(np.abs(psi)**2, x))

    expV_half = np.exp(-1j * V * dt / (2 * hbar))
    expT_full = np.exp(-1j * hbar * k**2 * dt / (2 * m))

    Nstep = int(35 / dt)
    for _ in range(Nstep):
        psi *= expV_half
        psi = np.fft.ifft(np.fft.fft(psi) * expT_full)
        psi *= expV_half

    T_num = float(np.trapz(np.abs(psi)**2 * (x > d + 1), x))
    T_num_vals.append(T_num)

    kappa  = np.sqrt(2 * m * (V0 - E_kin)) / hbar
    T_wkb  = np.exp(-2 * kappa * d)
    T_WKB_vals.append(T_wkb)

    print(f"d={d:.1f}:  T_num={T_num:.4f}  T_WKB={T_wkb:.4f}  "
          f"오차={abs(T_num-T_wkb)/T_wkb*100:.1f}%")

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

ax = axes[0]
ax.semilogy(d_vals, T_WKB_vals, "o--", lw=2, label=f"WKB: $e^{{-2\\kappa d}}$")
ax.semilogy(d_vals, T_num_vals, "s-",  lw=2, label="수치 스플릿-스텝")
ax.set_xlabel("장벽 두께 $d$", fontsize=13)
ax.set_ylabel("투과율 $T$ (log scale)", fontsize=13)
ax.set_title(f"$T$ vs $d$  ($V_0={V0}$, $k_0={k0}$, $E={E_kin:.2f}$)", fontsize=13)
ax.legend(fontsize=11)
ax.grid(True, which="both", alpha=0.3)

ax = axes[1]
ax.plot(d_vals, np.array(T_num_vals) / np.array(T_WKB_vals), "^-g", lw=2)
ax.axhline(1.0, ls="--", color="gray")
ax.set_xlabel("장벽 두께 $d$", fontsize=13)
ax.set_ylabel("$T_{\\rm num} / T_{\\rm WKB}$", fontsize=13)
ax.set_title("WKB 대비 수치 정확도", fontsize=13)
ax.set_ylim(0.5, 2.0)
ax.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig("transmission_vs_WKB.png", dpi=150)
plt.show()
print("✓ 저장: transmission_vs_WKB.png")
```

두꺼운 장벽($d \gg \lambda_{\text{dB}}$)에서는 WKB와 수치가 잘 일치하고, 얇은 장벽에서는 WKB 가 과소추정한다 — 반고전 근사의 경계가 수치로 드러난다.

---

### 실험 3 — 파속 분산: 자유 입자의 퍼짐

```python
"""
실험 3: 자유 입자 파속 분산 — Δx(t) 성장 측정
이론: Δx(t)² = σ² + (ℏt/2mσ)²
"""
import numpy as np
import matplotlib.pyplot as plt

hbar, m = 1.0, 1.0
Nx = 2048; L = 200.0
x  = np.linspace(-L/2, L/2, Nx, endpoint=False)
dx = x[1] - x[0]
dt = 0.02
k  = 2 * np.pi * np.fft.fftfreq(Nx, d=dx)

sigma = 3.0; k0 = 2.0; x0 = 0.0
psi = np.exp(-(x - x0)**2 / (2 * sigma**2) + 1j * k0 * x)
psi /= np.sqrt(np.trapz(np.abs(psi)**2, x))

expT = np.exp(-1j * hbar * k**2 * dt / (2 * m))

t_vals, Dx_vals = [0.0], []
rho = np.abs(psi)**2; rho /= np.trapz(rho, x)
xm  = np.trapz(x * rho, x)
Dx  = np.sqrt(np.trapz((x - xm)**2 * rho, x))
Dx_vals.append(Dx)

Nstep = 500
record = 10

for step in range(1, Nstep + 1):
    psi = np.fft.ifft(np.fft.fft(psi) * expT)   # 자유 입자: V=0
    if step % record == 0:
        t_vals.append(step * dt)
        rho = np.abs(psi)**2; rho /= np.trapz(rho, x)
        xm  = np.trapz(x * rho, x)
        Dx  = np.sqrt(np.trapz((x - xm)**2 * rho, x))
        Dx_vals.append(Dx)

t_arr  = np.array(t_vals)
Dx_arr = np.array(Dx_vals)
Dx_theory = np.sqrt(sigma**2 + (hbar * t_arr / (2 * m * sigma))**2)

fig, ax = plt.subplots(figsize=(8, 5))
ax.plot(t_arr, Dx_arr,    "o-", ms=4, lw=2, label="수치 $\\Delta x(t)$")
ax.plot(t_arr, Dx_theory, "--", lw=2, label=r"이론 $\sqrt{\sigma^2 + (\hbar t/2m\sigma)^2}$")
ax.set_xlabel("시간 $t$", fontsize=13)
ax.set_ylabel("$\\Delta x$", fontsize=13)
ax.set_title(f"자유 파속 분산: $\\sigma={sigma}$, $k_0={k0}$", fontsize=13)
ax.legend(fontsize=11)
plt.tight_layout()
plt.savefig("wavepacket_spreading.png", dpi=150)
plt.show()

print("수치 vs 이론 Δx(t) 표:")
for t, Dn, Dt in zip(t_arr[::5], Dx_arr[::5], Dx_theory[::5]):
    print(f"  t={t:5.1f}:  Δx_num={Dn:.4f}  Δx_theory={Dt:.4f}  "
          f"오차={abs(Dn-Dt)/Dt*100:.3f}%")
print("✓ 저장: wavepacket_spreading.png")
```

자유 파속의 폭은 $\Delta x(t) = \sqrt{\sigma^2 + (\hbar t / 2m\sigma)^2}$ 로 커진다 — 운동량 불확정성이 시간이 지남에 따라 위치 불확정성으로 전환된다.

---

## 🔬 경계

- **수치 분산 관계**: 스플릿-스텝에서 실제 분산은 $E(k) = \hbar^2 k^2 / 2m$ 이 아니라 약간 왜곡된다. 큰 $k$ (높은 운동량) 성분에서 위상 속도 오차가 축적된다.
- **Aliasing**: 격자에서 $k > \pi/\Delta x$ 인 성분은 접힘(aliasing) — 파속이 너무 좁거나 빠르면 신호 왜곡.
- **경계 반사**: 유한 격자에서 파속이 경계에 닿으면 반사된다. 흡수 경계(absorbing boundary)나 완벽 정합층(PML)이 필요하다.
- **비선형 포텐셜**: 스플릿-스텝은 선형 슈뢰딩거에서 정확. Gross-Pitaevskii 방정식처럼 $|\psi|^2$ 에 의존하는 포텐셜에서는 수정이 필요하다.

---

## 🧬 횡단 원리

**Trotter-Suzuki 분해**는 양자 계산의 핵심 기법이다.

- 해밀토니안 시뮬레이션: $e^{-i\hat{H}\Delta t}$ 를 단순한 게이트의 곱으로 분해 — 양자 컴퓨터의 디지털 양자 시뮬레이션 원형
- 분자동역학의 Verlet 적분: 위치·운동량의 교대 업데이트가 같은 구조 — 고전 대응 (→ L1 classical)
- 파동광학의 빔 전파법(BPM): 회절과 굴절을 교대로 적용 — 스플릿-스텝의 광학판

---

## 🪜 창발

- **보즈-아인슈타인 응축**: Gross-Pitaevskii 방정식의 수치 풀이가 스플릿-스텝 변형 — 응축체의 솔리톤, 소용돌이 시뮬레이션 (→ emergent-quantum-matter)
- **양자 화학 반응 동역학**: 핵 파속의 시간발전으로 화학 반응 경로를 추적 — $ab\ initio$ 분자동역학
- **레이저 이온화**: 강한 장 아래 전자 파속의 터널링과 재산란 — 아토초 물리 (→ L4)

---

## 📐 예측·반증

| 예측 | 수치 검증 | 반증 조건 |
|------|----------|-----------|
| $T + R = 1$ (확률 보존) | `norm = np.trapz(abs(psi)**2, x)` | 규범이 1에서 $10^{-4}$ 이상 벗어남 |
| $T_{\text{num}} \approx T_{\text{WKB}}$ (두꺼운 장벽) | 두께 스캔 | 두꺼운 장벽에서도 두 값이 30% 이상 차이 |
| $\Delta x(t) \propto t$ (큰 $t$ 자유 분산) | 폭 측정 | 선형 성장이 아님 |
| 파속 중심 속도 $= \hbar k_0 / m$ (군속도) | 중심 위치 추적 | 다른 속도로 이동 |

---

## 📝 연습문제

**문제 1 (기초)** — 가우스 장벽 $V(x) = V_0 e^{-x^2/2a^2}$ 에 대해 스플릿-스텝 코드를 수정하고, $V_0 = 5$, $a = 1$, $k_0 = 2.0$ 일 때 투과율을 구하라. 직사각형 장벽 WKB 와의 차이는 왜 나타나는가?

<details>
<summary>해설 펼치기</summary>

가우스 장벽은 전환점이 연속적으로 분포하므로 WKB 적분 $\int \sqrt{2m(V(x)-E)}\,dx$ 를 수치로 계산해야 한다. 직사각형 장벽의 WKB 는 날카로운 전환점 근방의 오차가 없지만, 부드러운 가우스 장벽에서는 WKB 가 더 잘 성립한다 (전환점 근방의 Airy 연결이 자연스럽게 처리되기 때문). 코드에서 `V = V0 * np.exp(-x**2 / (2*a**2))` 로 교체하고 동일한 스플릿-스텝을 적용하면 된다.

</details>

**문제 2 (심화)** — 스플릿-스텝에서 $\Delta t$ 를 두 배로 늘리면 투과율 오차가 어떻게 변하는가? Trotter-Suzuki 2차 오차 $O((\Delta t)^3)$ 이 1 스텝당 오차라면, $T_{\text{final}} = N\Delta t$ 고정 시 총 오차는 $O((\Delta t)^2)$ 임을 보여라.

<details>
<summary>해설 펼치기</summary>

총 스텝 수 $N_{\text{step}} = T_{\text{final}} / \Delta t$ 에서 1 스텝 오차 $O((\Delta t)^3)$ 이 누적되면:

$$\text{총 오차} \sim N_{\text{step}} \times (\Delta t)^3 = \frac{T_{\text{final}}}{\Delta t} \times (\Delta t)^3 = T_{\text{final}} \cdot (\Delta t)^2$$

따라서 $\Delta t \to 2\Delta t$ 로 늘리면 총 오차가 4배 커진다. 수치로 확인하려면 같은 최종 시간에 대해 여러 $\Delta t$ 로 시뮬레이션하고 투과율의 차이를 `log-log` 그래프로 그리면 기울기 2 (2차 수렴)가 보인다.

</details>

**문제 3 (논문 비평)** — WKB 투과율이 두꺼운 장벽에서 과대추정한다고 주장하는 경우가 있다. 이 주장의 물리적 근거를 평가하라: 다중 반사(Fabry-Pérot 공진)가 있는 직사각형 장벽에서 정확한 양자역학적 투과율 $T_{\text{exact}} = [1 + (V_0^2 \sinh^2(\kappa d) / 4E(V_0-E))]^{-1}$ 과 WKB 를 비교하라.

<details>
<summary>해설 펼치기</summary>

정확한 직사각형 장벽 투과율:

$$T_{\text{exact}} = \left[1 + \frac{V_0^2 \sinh^2(\kappa d)}{4E(V_0-E)}\right]^{-1}$$

$\kappa d \gg 1$ 에서 $\sinh(\kappa d) \approx e^{\kappa d}/2$ 이므로:

$$T_{\text{exact}} \approx \frac{16 E(V_0-E)}{V_0^2} e^{-2\kappa d}$$

WKB 는 전지수 인자(prefactor) $16E(V_0-E)/V_0^2$ 을 1로 놓는다. $E \ll V_0$ 에서는 이 인자가 작아져 WKB 가 **과대추정**한다. 반대로 $E \to V_0/2$ 에서 인자 $> 1$ 이면 WKB 가 과소추정. 즉 WKB 의 오차는 전지수 인자의 에너지 의존성을 무시하는 데서 온다.

</details>

---

## 🤔 다음 질문

파속의 시간발전을 보았다. 이제 그 파속이 어떤 에너지 준위로 이루어져 있는지 — 특히 조화진동자와 수소 원자의 에너지 구조를 수치로 확인하면?

$\Rightarrow$ **[03. 조화진동자·수소 수치](./03-oscillator-hydrogen-numerical.md)** — 사다리 연산자 대수와 동경 방정식을 수치로 검증한다.

---

🧩 **Principle** — 스플릿-스텝 푸리에는 Trotter-Suzuki 분해 $e^{-i(\hat{T}+\hat{V})\Delta t/\hbar} \approx e^{-i\hat{V}\Delta t/2\hbar}e^{-i\hat{T}\Delta t/\hbar}e^{-i\hat{V}\Delta t/2\hbar}$ 로 유니터리를 구조적으로 보장하며 파속의 분산·반사·터널링을 재현한다.

🔬 **Boundary** — WKB 는 $d \gg \lambda_{\text{dB}}$ 인 두꺼운 장벽에서 성립하고, 전환점 근방과 얇은 장벽에서 전지수 인자 오차가 드러난다.

🪜 **Emergence** — 이 방법이 보즈-아인슈타인 응축의 Gross-Pitaevskii 시뮬레이션, 핵 파속 화학 반응 동역학, 아토초 레이저 물리의 수치 엔진이 된다.

---

<div align="center">

[◀ 이전: 슈뢰딩거 수치해](./01-schrodinger-numerical.md) · [🏠 README](../README.md) · [다음: 조화진동자·수소 수치 ▶](./03-oscillator-hydrogen-numerical.md)

</div>

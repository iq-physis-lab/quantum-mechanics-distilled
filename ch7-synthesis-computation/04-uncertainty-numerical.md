# ⚛️ 4. 불확정성 수치 검증 — 가우스가 등호를 달성한다

$[\hat{x}, \hat{p}] = i\hbar$ 와 코시-슈바르츠 부등식으로 $\Delta x \, \Delta p \geq \hbar/2$ 를 손으로 유도하는 것과, 임의의 파동함수에 대해 FFT 로 운동량 공간 분산을 직접 계산해 그 부등식이 성립하는지, 그리고 가우스 파속이 정확히 등호를 달성하는지를 수치로 확인하는 것은 다르다. 이 문서는 불확정성 원리를 수치 실험으로 검증한다.

---

## 🎯 핵심 질문

가우스 파속 $\psi(x) = \mathcal{N}\exp\!\left(-\frac{x^2}{4\sigma^2} + ik_0 x\right)$ 에서 위치 분산 $\Delta x = \sigma$ 와 운동량 분산 $\Delta p = \hbar/(2\sigma)$ 를 수치로 계산해 $\Delta x \, \Delta p = \hbar/2$ 등호를 실제로 확인할 수 있는가? 비가우스 파동함수(사각파, 무한우물 고유상태)는 $\Delta x \, \Delta p > \hbar/2$ 을 얼마만큼 초과하는가? 그리고 $\sigma$ 를 변화시키며 $\Delta x \, \Delta p$ 를 측정하면 $\sigma$ 독립적으로 항상 $\hbar/2$ 이상임을 볼 수 있는가?

---

## 🌍 어디서 나타나나

- **원자 분광**: 에너지 준위 폭 $\Delta E$ 와 수명 $\tau$ 의 관계 $\Delta E \cdot \tau \geq \hbar/2$ — 자연선폭(natural linewidth)의 기원
- **전자 회절**: 슬릿 폭 $d$ 로 위치를 제한하면 회절각 $\sim \lambda/d$ 로 운동량이 퍼진다
- **레이저 펄스**: 시간 폭 $\Delta t$ 와 주파수 폭 $\Delta\omega$ 의 관계 $\Delta t \, \Delta\omega \geq 1/2$ — 변환 한계 펄스(transform-limited pulse)가 가우스 등호 달성
- **하이젠베르크 현미경**: 광자의 파장으로 위치를 측정하면 콤프턴 산란이 운동량을 교란 — *설명은 옳지만 원리의 원인이 아님* (불확정성은 측정 전에도 성립)

---

## 🔍 직관의 함정

**함정 — "불확정성은 측정이 입자를 교란해서다"**: 하이젠베르크가 처음 제시한 현미경 사고실험은 직관적이지만 틀린 설명이다. $\Delta x \, \Delta p \geq \hbar/2$ 는 **어떤 상태든, 측정 전에도** 성립하는 *상태의 성질*이다. 교환자 $[\hat{x}, \hat{p}] = i\hbar$ 에서 유도되는 이 부등식은 측정 행위와 무관하다.

더 정확히: 위치와 운동량을 **동시에** 확정값으로 갖는 상태가 힐베르트 공간에 **존재하지 않는다** — 측정이 교란하기 전에 이미.

---

## ⚙️ 제1원리 유도

### 1. 교환자에서 불확정성으로

두 에르미트 연산자 $\hat{A}$, $\hat{B}$ 에 대해:

$$\Delta A \equiv \sqrt{\langle\hat{A}^2\rangle - \langle\hat{A}\rangle^2}, \quad \text{이탈 연산자: } \delta\hat{A} = \hat{A} - \langle\hat{A}\rangle$$

코시-슈바르츠 부등식 $\|\delta\hat{A}|\psi\rangle\|^2 \cdot \|\delta\hat{B}|\psi\rangle\|^2 \geq |\langle\psi|\delta\hat{A}\delta\hat{B}|\psi\rangle|^2$ 와

$$\langle\delta\hat{A}\delta\hat{B}\rangle = \frac{1}{2}\langle[\delta\hat{A},\delta\hat{B}]\rangle + \frac{1}{2}\langle\{\delta\hat{A},\delta\hat{B}\}\rangle$$

허수부($\frac{1}{2}[\hat{A},\hat{B}]$)만 취하면:

$$(\Delta A)^2 (\Delta B)^2 \geq \left|\frac{1}{2}\langle[\hat{A},\hat{B}]\rangle\right|^2$$

$[\hat{x},\hat{p}] = i\hbar$ 대입:

$$\boxed{\Delta x \, \Delta p \geq \frac{\hbar}{2}}$$

### 2. 가우스가 등호를 달성하는 이유

가우스 파속 $\psi(x) \propto e^{-x^2/4\sigma^2}$ 이 등호를 달성하는 조건: $\delta\hat{x}|\psi\rangle$ 가 $\delta\hat{p}|\psi\rangle$ 의 **순허수 배**여야 한다.

$$\delta\hat{p}|\psi\rangle = i\lambda\,\delta\hat{x}|\psi\rangle \;\Rightarrow\; \left(-\frac{\hbar}{i}\frac{d}{dx} - \langle p\rangle\right)\psi = i\lambda(x - \langle x\rangle)\psi$$

이 미분방정식의 해가 정확히 가우스 함수. $\lambda = \hbar/(2\sigma^2)$ 으로 $\Delta x = \sigma$, $\Delta p = \hbar/(2\sigma)$, $\Delta x\,\Delta p = \hbar/2$. $\square$

### 3. FFT 로 운동량 분산 계산

운동량 공간 파동함수: $\tilde\psi(p) = \frac{1}{\sqrt{2\pi\hbar}}\int \psi(x)e^{-ipx/\hbar}dx$

이산 FFT 로 근사:

$$\tilde\psi(k) \approx \frac{\Delta x}{\sqrt{2\pi}}\sum_j \psi(x_j)e^{-ik_j x_j}$$

$k = p/\hbar$ 이고 FFT 주파수 격자 $k_j = 2\pi j / (N\Delta x)$.

$$\Delta p = \hbar\sqrt{\langle k^2\rangle - \langle k\rangle^2}, \quad \langle k^n\rangle = \frac{\sum_j k_j^n |\tilde\psi(k_j)|^2}{\sum_j |\tilde\psi(k_j)|^2}$$

---

## 🧪 실험·관측 증거

### 실험 1 — 가우스 파속: 등호 $\Delta x \, \Delta p = \hbar/2$ 달성

```python
"""
실험 1: 가우스 파속 불확정성 측정
σ 변화에 따라 Δx·Δp = ℏ/2 (등호) 임을 확인
"""
import numpy as np
import matplotlib.pyplot as plt

hbar = 1.0
Nx   = 4096
L    = 100.0
x    = np.linspace(-L/2, L/2, Nx, endpoint=False)
dx   = x[1] - x[0]
k    = 2 * np.pi * np.fft.fftfreq(Nx, d=dx)   # 파수 격자

def measure_uncertainty(psi, x, k, hbar=1.0):
    """위치·운동량 분산 계산 (FFT 사용)"""
    dx = x[1] - x[0]

    # 위치 공간
    rho_x = np.abs(psi)**2
    norm_x = np.trapz(rho_x, x)
    rho_x /= norm_x

    xm  = np.trapz(x * rho_x, x)
    x2m = np.trapz(x**2 * rho_x, x)
    Dx  = np.sqrt(x2m - xm**2)

    # 운동량 공간 (FFT)
    psi_k  = np.fft.fft(psi) * dx / np.sqrt(2 * np.pi)
    rho_k  = np.abs(psi_k)**2
    norm_k = np.sum(rho_k) * (k[1] - k[0])   # 적분
    rho_k /= norm_k

    dk   = k[1] - k[0]
    # FFT 결과: 음수 주파수를 올바른 순서로 처리 (fftshift)
    k_s  = np.fft.fftshift(k)
    rk_s = np.fft.fftshift(rho_k)

    km   = np.trapz(k_s * rk_s, k_s)
    k2m  = np.trapz(k_s**2 * rk_s, k_s)
    Dp   = hbar * np.sqrt(k2m - km**2)

    return Dx, Dp, Dx * Dp

# ─── σ 스캔 ───
sigma_vals = np.logspace(-1, 1.5, 20)   # σ = 0.1 ~ 30
DxDp_vals  = []
Dx_vals    = []
Dp_vals    = []

k0 = 3.0   # 초기 운동량 (결과에 영향 없음)

for sigma in sigma_vals:
    psi = np.exp(-x**2 / (4 * sigma**2) + 1j * k0 * x)
    psi /= np.sqrt(np.trapz(np.abs(psi)**2, x))

    Dx, Dp, DxDp = measure_uncertainty(psi, x, k, hbar)
    Dx_vals.append(Dx)
    Dp_vals.append(Dp)
    DxDp_vals.append(DxDp)

DxDp_arr = np.array(DxDp_vals)
Dx_arr   = np.array(Dx_vals)
Dp_arr   = np.array(Dp_vals)

print("═" * 70)
print(f"{'σ':>8}  {'Δx (수치)':>12}  {'Δx (이론)':>12}  "
      f"{'Δp (수치)':>12}  {'ΔxΔp':>10}")
print("─" * 70)
for sig, Dx, Dp, DxDp in zip(sigma_vals[::3], Dx_arr[::3],
                               Dp_arr[::3], DxDp_arr[::3]):
    print(f"{sig:>8.3f}  {Dx:>12.5f}  {sig:>12.5f}  "
          f"{hbar/(2*sig):>12.5f}  {DxDp:>10.6f}")

print("─" * 70)
print(f"ℏ/2 = {hbar/2:.6f}")
print(f"수치 ΔxΔp 평균: {DxDp_arr.mean():.6f} ± {DxDp_arr.std():.6f}")
print(f"최솟값: {DxDp_arr.min():.6f}  (= ℏ/2 = {hbar/2:.6f} ?)")

# ─── 시각화 ───
fig, axes = plt.subplots(1, 3, figsize=(15, 5))

ax = axes[0]
ax.loglog(sigma_vals, Dx_arr, "o-", lw=2, label="$\\Delta x$ (수치)")
ax.loglog(sigma_vals, sigma_vals, "--k", lw=1.5, label="$\\sigma$ (이론)")
ax.loglog(sigma_vals, Dp_arr, "s-", lw=2, label="$\\Delta p$ (수치)")
ax.loglog(sigma_vals, hbar/(2*sigma_vals), "--r", lw=1.5,
          label="$\\hbar/2\\sigma$ (이론)")
ax.set_xlabel("$\\sigma$", fontsize=13)
ax.set_ylabel("$\\Delta x$, $\\Delta p$", fontsize=13)
ax.set_title("분산의 $\\sigma$ 의존성", fontsize=13)
ax.legend(fontsize=9)

ax = axes[1]
ax.semilogx(sigma_vals, DxDp_arr, "D-", lw=2, color="indigo")
ax.axhline(hbar/2, ls="--", color="red", lw=2, label=f"$\\hbar/2 = {hbar/2}$")
ax.set_xlabel("$\\sigma$", fontsize=13)
ax.set_ylabel("$\\Delta x \\cdot \\Delta p$", fontsize=13)
ax.set_title("$\\Delta x \\cdot \\Delta p$ vs $\\sigma$ — 등호 달성", fontsize=13)
ax.legend(fontsize=11)
ax.set_ylim(0, 2)

# 대표 σ 에서 위치·운동량 분포
ax = axes[2]
sigma_demo = [0.5, 1.5, 4.0]
colors_demo = ["royalblue", "seagreen", "tomato"]
for sig, col in zip(sigma_demo, colors_demo):
    psi = np.exp(-x**2 / (4 * sig**2) + 1j * k0 * x)
    psi /= np.sqrt(np.trapz(np.abs(psi)**2, x))
    rho = np.abs(psi)**2
    norm = np.trapz(rho, x)
    ax.plot(x, rho/norm, color=col, lw=2, label=f"$\\sigma={sig}$")

ax.set_xlim(-15, 15)
ax.set_xlabel("$x$", fontsize=13)
ax.set_ylabel("$|\\psi(x)|^2$", fontsize=13)
ax.set_title("다양한 $\\sigma$ 의 파속", fontsize=13)
ax.legend(fontsize=10)

plt.tight_layout()
plt.savefig("uncertainty_gaussian.png", dpi=150)
plt.show()
print("✓ 저장: uncertainty_gaussian.png")
```

---

### 실험 2 — 비가우스 파동함수: 등호 초과 확인

```python
"""
실험 2: 다양한 파동함수에서 ΔxΔp 비교
- 가우스: 등호 (ΔxΔp = ℏ/2)
- 무한우물 고유상태: 초과
- 균일 사각파: 초과
"""
import numpy as np
import matplotlib.pyplot as plt

hbar = 1.0
Nx   = 4096; L = 100.0
x    = np.linspace(-L/2, L/2, Nx, endpoint=False)
dx   = x[1] - x[0]
k    = 2 * np.pi * np.fft.fftfreq(Nx, d=dx)

def measure_uncertainty(psi, x, k, hbar=1.0):
    dx_grid = x[1] - x[0]
    rho_x = np.abs(psi)**2
    rho_x /= np.trapz(rho_x, x)
    xm  = np.trapz(x * rho_x, x)
    x2m = np.trapz(x**2 * rho_x, x)
    Dx  = np.sqrt(x2m - xm**2)

    psi_k  = np.fft.fft(psi) * dx_grid / np.sqrt(2 * np.pi)
    rho_k  = np.abs(psi_k)**2
    k_s    = np.fft.fftshift(k)
    rk_s   = np.fft.fftshift(rho_k)
    rk_s  /= np.trapz(rk_s, k_s)
    km     = np.trapz(k_s * rk_s, k_s)
    k2m    = np.trapz(k_s**2 * rk_s, k_s)
    Dp     = hbar * np.sqrt(k2m - km**2)
    return Dx, Dp, Dx * Dp

wave_functions = {}

# 1. 가우스 파속
sigma = 2.0; k0 = 0.0
psi = np.exp(-x**2 / (4 * sigma**2) + 1j * k0 * x)
psi /= np.sqrt(np.trapz(np.abs(psi)**2, x))
wave_functions["가우스 (σ=2)"] = psi

# 2. 균일 사각파
a = 4.0
psi_sq = np.where(np.abs(x) < a, 1.0 + 0j, 0.0 + 0j)
psi_sq /= np.sqrt(np.trapz(np.abs(psi_sq)**2, x))
wave_functions[f"사각파 (a={a})"] = psi_sq

# 3. 삼각파
psi_tri = np.maximum(0.0, 1.0 - np.abs(x) / a) + 0j
psi_tri /= np.sqrt(np.trapz(np.abs(psi_tri)**2, x))
wave_functions[f"삼각파 (a={a})"] = psi_tri

# 4. 무한우물 n=1 고유상태
L_well = 10.0
psi_well = np.where(np.abs(x) < L_well/2,
                    np.cos(np.pi * x / L_well) + 0j, 0j)
psi_well /= np.sqrt(np.trapz(np.abs(psi_well)**2, x))
wave_functions["무한우물 n=1"] = psi_well

# 5. 무한우물 n=2 고유상태
psi_well2 = np.where(np.abs(x) < L_well/2,
                     np.sin(2 * np.pi * x / L_well) + 0j, 0j)
psi_well2 /= np.sqrt(np.trapz(np.abs(psi_well2)**2, x))
wave_functions["무한우물 n=2"] = psi_well2

print("═" * 65)
print(f"{'파동함수':>18}  {'Δx':>10}  {'Δp':>10}  {'ΔxΔp':>10}  {'ΔxΔp/(ℏ/2)':>12}")
print("─" * 65)
results = {}
for name, psi in wave_functions.items():
    Dx, Dp, DxDp = measure_uncertainty(psi, x, k, hbar)
    ratio = DxDp / (hbar / 2)
    results[name] = (Dx, Dp, DxDp, ratio)
    print(f"{name:>18}  {Dx:>10.4f}  {Dp:>10.4f}  {DxDp:>10.4f}  {ratio:>12.4f}")

print("─" * 65)
print(f"  ℏ/2 = {hbar/2:.4f}  (등호 달성 = 가우스만)")

# ─── 시각화 ───
fig, axes = plt.subplots(2, 3, figsize=(15, 9))
axes = axes.flatten()

for ax, (name, psi) in zip(axes, wave_functions.items()):
    Dx, Dp, DxDp, ratio = results[name]

    rho_x = np.abs(psi)**2
    psi_k = np.fft.fftshift(np.fft.fft(psi)) * dx / np.sqrt(2 * np.pi)
    rho_k = np.abs(psi_k)**2
    k_s   = np.fft.fftshift(k)

    color = "indigo" if ratio < 1.01 else "tomato"

    # 위치 분포
    l1, = ax.plot(x, rho_x / np.max(rho_x), color=color, lw=2, label="$|\\psi(x)|^2$")
    ax.set_xlim(-15, 15)

    # 운동량 분포 (오른쪽 y축)
    ax2 = ax.twinx()
    l2, = ax2.plot(k_s * hbar, rho_k / np.max(rho_k), "g--", lw=1.5,
                   alpha=0.7, label="$|\\tilde\\psi(p)|^2$")
    ax2.set_xlim(-8, 8)

    ax.set_title(f"{name}\n$\\Delta x\\Delta p = {DxDp:.3f}$ "
                 f"($= {ratio:.2f}\\cdot\\hbar/2$)", fontsize=10)
    ax.set_xlabel("$x$", fontsize=10)
    ax.set_ylabel("위치 분포", fontsize=10)
    ax2.set_ylabel("운동량 분포", fontsize=10, color="green")
    lines = [l1, l2]
    ax.legend(lines, [l.get_label() for l in lines], fontsize=8, loc="upper right")

# 빈 칸 숨기기
if len(wave_functions) < len(axes):
    for ax in axes[len(wave_functions):]:
        ax.set_visible(False)

plt.suptitle("파동함수별 $\\Delta x \\cdot \\Delta p$ — 가우스만 등호", fontsize=13, y=1.01)
plt.tight_layout()
plt.savefig("uncertainty_comparison.png", dpi=150, bbox_inches="tight")
plt.show()
print("✓ 저장: uncertainty_comparison.png")
```

---

### 실험 3 — 에너지-시간 불확정성 수치 시뮬레이션

```python
"""
실험 3: 에너지-시간 불확정성 ΔE·Δt ≥ ℏ/2
파속의 시간 폭 vs 에너지(주파수) 폭 측정
"""
import numpy as np
import matplotlib.pyplot as plt

hbar = 1.0
Nt   = 4096
T    = 100.0
t    = np.linspace(-T/2, T/2, Nt, endpoint=False)
dt   = t[1] - t[0]
omega = 2 * np.pi * np.fft.fftfreq(Nt, d=dt)

tau_vals = np.logspace(-0.5, 1.5, 15)   # 시간 폭 τ
DtDE_vals = []
Dt_vals   = []
DE_vals   = []

omega0 = 5.0   # 중심 주파수

for tau in tau_vals:
    # 가우스 파동 패킷 (시간 영역)
    f_t = np.exp(-t**2 / (4 * tau**2)) * np.exp(1j * omega0 * t)
    norm = np.trapz(np.abs(f_t)**2, t)
    f_t /= np.sqrt(norm)

    # 시간 분산
    rho_t = np.abs(f_t)**2
    tm    = np.trapz(t * rho_t, t)
    t2m   = np.trapz(t**2 * rho_t, t)
    Dt    = np.sqrt(t2m - tm**2)

    # 주파수(에너지) 분산
    f_omega = np.fft.fftshift(np.fft.fft(f_t)) * dt / np.sqrt(2 * np.pi)
    rho_o   = np.abs(f_omega)**2
    o_s     = np.fft.fftshift(omega)
    rho_o  /= np.trapz(rho_o, o_s)
    om      = np.trapz(o_s * rho_o, o_s)
    o2m     = np.trapz(o_s**2 * rho_o, o_s)
    Do      = np.sqrt(o2m - om**2)
    DE      = hbar * Do

    DtDE = Dt * DE
    Dt_vals.append(Dt)
    DE_vals.append(DE)
    DtDE_vals.append(DtDE)

DtDE_arr = np.array(DtDE_vals)

print("에너지-시간 불확정성 ΔE·Δt:")
print(f"{'τ':>8}  {'Δt':>10}  {'ΔE':>10}  {'ΔEΔt':>10}  {'/(ℏ/2)':>10}")
print("-" * 52)
for tau, Dt, DE, DtDE in zip(tau_vals[::3], Dt_vals[::3],
                               DE_vals[::3], DtDE_vals[::3]):
    print(f"{tau:>8.3f}  {Dt:>10.4f}  {DE:>10.4f}  {DtDE:>10.5f}  "
          f"{DtDE/(hbar/2):>10.4f}")
print(f"\n평균 ΔE·Δt = {DtDE_arr.mean():.5f}  (ℏ/2 = {hbar/2:.5f})")

fig, ax = plt.subplots(figsize=(8, 5))
ax.semilogx(tau_vals, DtDE_arr, "D-", lw=2, color="indigo",
            label="$\\Delta E \\cdot \\Delta t$ (수치)")
ax.axhline(hbar/2, ls="--", color="red", lw=2, label=f"$\\hbar/2 = {hbar/2}$")
ax.set_xlabel("시간 폭 $\\tau$", fontsize=13)
ax.set_ylabel("$\\Delta E \\cdot \\Delta t$", fontsize=13)
ax.set_title("에너지-시간 불확정성: 가우스 등호", fontsize=13)
ax.legend(fontsize=11)
ax.set_ylim(0, 2)
plt.tight_layout()
plt.savefig("energy_time_uncertainty.png", dpi=150)
plt.show()
print("✓ 저장: energy_time_uncertainty.png")
```

---

## 🔬 경계

- **$\Delta t \, \Delta E \geq \hbar/2$ 의 지위**: 위치-운동량 불확정성은 상태의 **성질**(교환자에서 유도). 에너지-시간 불확정성은 $[\hat{t}, \hat{H}] = i\hbar$ 가 성립하지 않음 — $\hat{t}$ 는 양자역학에서 연산자가 아니다. 이 부등식은 다른 방식(계의 변화 속도와 에너지 분산의 관계)으로 유도된다.
- **FFT 분해능 한계**: 격자 $\Delta x$ 로 최대 파수 $k_{\max} = \pi/\Delta x$ (Nyquist). 고운동량 성분이 있는 파속은 aliasing 오차가 생긴다.
- **상대론적 영역**: $\Delta x \lesssim \hbar/mc$ (콤프턴 파장) 에서는 상대론적 불확정성이 비상대론적 원리를 대체한다 — Dirac 방정식 필요.

---

## 🧬 횡단 원리

$\Delta x \, \Delta p \geq \hbar/2$ 는 **푸리에 쌍대성**의 양자 버전이다.

- 신호처리: $\Delta t \, \Delta\omega \geq 1/2$ — 좁은 펄스는 넓은 주파수 스펙트럼을 가진다
- 회절 광학: 슬릿 폭 $a$ → 회절각 $\sim \lambda/a$ — 기하학적 음영이 아닌 파동의 본성
- L1 Oscillations: 파동-입자 이중성의 수학적 기반이 푸리에 변환의 불확정성 관계

등호를 달성하는 가우스는 통계학에서 **최대 엔트로피 분포**(주어진 분산에서 정보 엔트로피 최대)와 동일 — 불확정성 원리와 정보 이론의 연결 (→ quantum-information).

---

## 🪜 창발

- **영점 에너지**: $\Delta x \, \Delta p \geq \hbar/2$ 에서 고정된 위치($\Delta x \to 0$)는 $\Delta p \to \infty$ 를 요구 → 운동에너지 최소값이 0이 아님 → **영점 에너지 $E_0 = \hbar\omega/2$** (→ QFT: 진공 에너지, 카시미르 효과)
- **레이저 변환 한계 펄스**: 가우스 시간 프로파일이 등호를 달성 → 최소 펄스 폭(transform-limited) → 아토초 과학의 기반 (→ L4)
- **양자 암호**: 위치·운동량 스퀴징(squeezing) — $\Delta x$ 를 줄이고 $\Delta p$ 를 늘리는 상태. 가우스 등호에서 벗어나 한쪽만 줄인다 (→ quantum-information)

---

## 📐 예측·반증

| 예측 | 수치 방법 | 반증 조건 |
|------|----------|-----------|
| 가우스: $\Delta x\,\Delta p = \hbar/2$ | `measure_uncertainty` 반환값 | $\Delta x\,\Delta p < 0.499$ |
| 비가우스: $\Delta x\,\Delta p > \hbar/2$ | 사각파·무한우물 측정 | 등호 이하 |
| $\Delta x \propto \sigma$, $\Delta p \propto 1/\sigma$ | $\sigma$ 스캔 | 역비례 관계 깨짐 |
| 에너지-시간 가우스: $\Delta E\,\Delta t = \hbar/2$ | 주파수 스펙트럼 분석 | 등호 미달 |

---

## 📝 연습문제

**문제 1 (기초)** — 균일 사각파 $\psi(x) = (2a)^{-1/2}$ ($|x| < a$), $0$ ($|x| > a$) 에 대해 $\Delta x = a/\sqrt{3}$, $\Delta p \to \infty$ (불연속점 때문에 이론적으로 발산)임을 해석적으로 보여라. 수치에서 $\Delta p$ 가 격자 크기에 의존하는 이유는?

<details>
<summary>해설 펼치기</summary>

$\langle x \rangle = 0$, $\langle x^2 \rangle = \frac{1}{2a}\int_{-a}^{a} x^2 dx = a^2/3$, 따라서 $\Delta x = a/\sqrt{3}$.

운동량 공간: $\tilde\psi(k) = \frac{\sin(ka)}{\sqrt{2\pi a}k}$ — $k \to \infty$ 에서 $\sim 1/k$ 로 천천히 감소. $\langle k^2 \rangle = \int k^2 |\tilde\psi|^2 dk$ 는 발산. 불연속 파동함수는 유한 운동량 분산이 없다.

수치에서는 격자가 $k_{\max} = \pi/\Delta x$ 로 자르므로 $\Delta p$ 가 격자 간격에 의존한다 — 이것은 물리적 발산이 아닌 수치 자름(cutoff).

</details>

**문제 2 (심화)** — 스퀴즈드(squeezed) 가우스 상태 $\psi(x) \propto \exp(-x^2/4\sigma^2 + i\beta x^2)$ ($\beta$ 실수) 는 $\Delta x \, \Delta p$ 등호를 달성하지 못함을 보여라 ($\beta \neq 0$ 이면 초과). 단, $\beta$ 를 다른 방식으로 쓰면 스퀴징이 발생하는 정확한 상태는?

<details>
<summary>해설 펼치기</summary>

$\psi \propto e^{-x^2/4\sigma^2 + i\beta x^2} = e^{-(1/4\sigma^2 - i\beta)x^2}$. 유효 폭: $\sigma_{\text{eff}} = (2\text{Re}[1/4\sigma^2 - i\beta])^{-1/2}/2 = \sigma$ (변화 없음). 그러나 운동량 분포 폭이 $\beta$ 에 의해 증가:

$$\Delta p^2 = \hbar^2 \left(\frac{1}{4\sigma^2} + 4\beta^2\sigma^2\right)\cdot 4\sigma^2 = \hbar^2\left(1 + 16\beta^2\sigma^4\right)/4\sigma^2$$

$\beta \neq 0$ 이면 $\Delta p > \hbar/(2\sigma)$, 따라서 $\Delta x\,\Delta p > \hbar/2$. 진짜 스퀴즈드 상태는 $\hat{a}\propto(\hat{x}/\sigma' + i\hat{p}/p')$ 의 코히런트 상태로, $\sigma' \neq x_0$ 인 경우.

</details>

**문제 3 (논문 비평)** — "하이젠베르크 현미경은 불확정성 원리를 설명하지 못한다"는 오즈와 위즈먼(Ozawa-Wiseman, 2003)의 논문 주장을 평가하라. 측정 교란의 오차-교란 관계와 상태의 성질인 표준 불확정성 원리는 어떻게 다른가?

<details>
<summary>해설 펼치기</summary>

오자와(Ozawa, 2003)는 측정 오차 $\varepsilon(x)$ 와 교란 $\eta(p)$ 에 대한 일반화된 관계

$$\varepsilon(x)\eta(p) + \varepsilon(x)\Delta p + \Delta x\,\eta(p) \geq \hbar/2$$

를 제안했다. 이에 의하면 교란-오차 곱이 $\hbar/2$ 아래로 내려갈 수 있다 (단, 나머지 항들이 보충). 표준 불확정성 $\Delta x\,\Delta p \geq \hbar/2$ 는 **상태의 통계적 분산**에 대한 것이고, 오자와 관계는 **특정 측정 장치의 오차와 교란**에 대한 것이다. 이 구분이 중요한 이유: 표준 불확정성은 측정 기술에 무관하게 항상 성립하지만, 오차-교란 관계는 측정 방법에 따라 달라진다.

</details>

---

## 🤔 다음 질문

불확정성 원리가 상태의 성질임을 수치로 확인했다. 이제 양자가 어떻게 고전 역학으로 이어지는가? 에렌페스트 정리가 $\langle\hat{x}\rangle$ 와 $\langle\hat{p}\rangle$ 의 시간발전을 뉴턴 방정식 형태로 만든다는 것을 수치로 보면?

$\Rightarrow$ **[05. 양자→고전 다리](./05-quantum-classical-bridge.md)** — 에렌페스트 정리와 결맞은 상태가 고전 궤도를 재현한다.

---

🧩 **Principle** — $[\hat{x},\hat{p}]=i\hbar$ + 코시-슈바르츠에서 $\Delta x\,\Delta p \geq \hbar/2$ 가 나오고, 가우스 파속이 그 등호를 수치적으로 확인한다. 비가우스 파동함수는 모두 초과한다.

🔬 **Boundary** — 에너지-시간 불확정성은 $\hat{t}$ 가 연산자가 아니어서 다른 방식으로 유도되며, 콤프턴 파장 이하에서는 상대론적 처리가 필요하다.

🪜 **Emergence** — 가우스 등호가 변환 한계 레이저 펄스(아토초 물리), QFT 진공의 영점 에너지, 양자 암호의 스퀴징으로 이어진다.

---

<div align="center">

[◀ 이전: 조화진동자·수소 수치](./03-oscillator-hydrogen-numerical.md) · [🏠 README](../README.md) · [다음: 양자→고전 다리 ▶](./05-quantum-classical-bridge.md)

</div>

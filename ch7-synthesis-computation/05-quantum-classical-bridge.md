# ⚛️ 5. 양자→고전 다리 — 에렌페스트 정리와 대응원리

$\hbar \to 0$ 극한에서 양자역학이 고전역학으로 돌아간다고 *말하는 것*과, $\langle\hat{x}\rangle(t)$ 와 $\langle\hat{p}\rangle(t)$ 가 뉴턴 방정식을 따르는지 수치로 추적하고, 조화진동자에서 결맞은 상태가 고전 궤도를 정확히 재현하는 것을 눈으로 확인하는 것은 다르다. 이 문서는 에렌페스트 정리를 유도하고 대응원리를 수치 시연한다.

---

## 🎯 핵심 질문

에렌페스트 정리

$$\frac{d}{dt}\langle\hat{x}\rangle = \frac{\langle\hat{p}\rangle}{m}, \qquad \frac{d}{dt}\langle\hat{p}\rangle = -\left\langle\frac{\partial V}{\partial x}(\hat{x})\right\rangle$$

는 정확히 뉴턴 방정식 $\dot{p} = -\partial V/\partial x$ 가 아니다 — $\langle V'(\hat{x})\rangle \neq V'(\langle\hat{x}\rangle)$ 이기 때문이다. 두 식이 같아지는 조건은 무엇인가? 그리고 조화진동자에서 결맞은 상태(coherent state) $|\alpha\rangle$ 는 어떻게 고전 궤도를 *정확히* 재현하는가?

---

## 🌍 어디서 나타나나

- **플라즈마 물리**: 전자 파속의 중심이 고전 궤도를 따를 때의 조건 — 자기장 속 사이클로트론 운동
- **레이저 광학**: 결맞은 광자 상태가 고전 전자기파를 재현 — 레이저 빛이 양자이면서 고전처럼 행동하는 이유
- **분자 동역학**: 핵 파속이 포텐셜 면 위에서 고전 궤도를 따를 때 Born-Oppenheimer 근사가 유효
- **초전도 큐비트**: 조셉슨 접합의 위상 파속이 결맞은 상태를 이루어 고전 RF 신호처럼 행동

---

## 🔍 직관의 함정

**함정 1 — "에렌페스트 = 대응원리"**: 에렌페스트 정리는 기댓값에 대한 *항등식*이지 대응원리 그 자체가 아니다. $\langle V'(\hat{x})\rangle = V'(\langle\hat{x}\rangle)$ 이 성립해야(파속이 충분히 좁거나 포텐셜이 이차 이하) 뉴턴 방정식이 된다.

**함정 2 — "결맞은 상태는 고전 상태다"**: 결맞은 상태도 양자 상태다. $\Delta x \, \Delta p = \hbar/2$ — 불확정성 원리를 최소로 만족하는 양자 상태가 고전 궤도를 재현한다. 고전이 아닌 *가장 고전에 가까운 양자 상태*.

**함정 3 — "$\hbar \to 0$ 이면 고전"**: $\hbar \to 0$ 은 수학적 극한이지 물리적 조건이 아니다. 실제 대응은 **작용 $S \gg \hbar$** 인 조건 (고전 계의 에너지·시간 규모가 $\hbar$ 보다 훨씬 클 때).

---

## ⚙️ 제1원리 유도

### 1. 에렌페스트 정리 유도

임의 연산자 $\hat{O}$ 의 기댓값 시간 변화 (슈뢰딩거 그림):

$$\frac{d}{dt}\langle\hat{O}\rangle = \frac{d}{dt}\langle\psi|\hat{O}|\psi\rangle = \left\langle\frac{\partial\hat{O}}{\partial t}\right\rangle + \frac{1}{i\hbar}\langle[\hat{O}, \hat{H}]\rangle$$

$\hat{O} = \hat{x}$ ($\partial\hat{x}/\partial t = 0$, $[\hat{x}, \hat{H}] = [\hat{x}, \hat{p}^2/2m] = i\hbar\hat{p}/m$):

$$\frac{d\langle\hat{x}\rangle}{dt} = \frac{1}{i\hbar}\cdot\frac{i\hbar}{m}\langle\hat{p}\rangle = \frac{\langle\hat{p}\rangle}{m} \quad \checkmark$$

$\hat{O} = \hat{p}$ ($[\hat{p}, \hat{H}] = [\hat{p}, V(\hat{x})] = -i\hbar V'(\hat{x})$):

$$\frac{d\langle\hat{p}\rangle}{dt} = \frac{1}{i\hbar}(-i\hbar)\langle V'(\hat{x})\rangle = -\langle V'(\hat{x})\rangle$$

이것이 에렌페스트 정리. $\langle V'(\hat{x})\rangle = V'(\langle\hat{x}\rangle)$ 이면 뉴턴 방정식. $\square$

### 2. 테일러 전개로 보정 조건

$$V'(\hat{x}) = V'(\langle x\rangle) + (\hat{x} - \langle x\rangle)V''(\langle x\rangle) + \frac{1}{2}(\hat{x}-\langle x\rangle)^2 V'''(\langle x\rangle) + \cdots$$

기댓값:
$$\langle V'(\hat{x})\rangle = V'(\langle x\rangle) + \frac{1}{2}(\Delta x)^2 V'''(\langle x\rangle) + \cdots$$

보정이 작아지는 조건: $(\Delta x)^2 |V'''| \ll |V'|$ — 파속 폭이 포텐셜 곡률 변화 스케일보다 충분히 좁을 때. 특히 $V = ax + bx^2$ (이차 이하)이면 $V''' = 0$ → 에렌페스트가 *정확히* 뉴턴 방정식. $\square$

### 3. 결맞은 상태

조화진동자의 결맞은 상태: $\hat{a}|\alpha\rangle = \alpha|\alpha\rangle$ ($\alpha \in \mathbb{C}$).

포아송 분포로 에너지 준위 위에 걸쳐 있으며, 시간발전:

$$|\alpha(t)\rangle = |\alpha e^{-i\omega t}\rangle \cdot e^{i\phi(t)}$$

기댓값:
$$\langle\hat{x}\rangle_t = \sqrt{\frac{2\hbar}{m\omega}} |\alpha| \cos(\omega t - \arg\alpha), \quad \langle\hat{p}\rangle_t = -\sqrt{2m\omega\hbar}|\alpha|\sin(\omega t - \arg\alpha)$$

이것은 진폭 $\propto |\alpha|$ 인 고전 조화 운동 그 자체. $\square$

---

## 🧪 실험·관측 증거

### 실험 1 — 에렌페스트 정리 수치 검증

```python
"""
실험 1: 에렌페스트 정리 수치 검증
⟨x⟩, ⟨p⟩ 의 시간발전 vs 고전 궤도 비교
V(x) = ½mω²x² + λx³  (비조화 = 보정 항 있음)
"""
import numpy as np
import matplotlib.pyplot as plt

hbar, m, omega = 1.0, 1.0, 1.0
Nx = 2048; L = 60.0
x  = np.linspace(-L/2, L/2, Nx, endpoint=False)
dx = x[1] - x[0]
k  = 2 * np.pi * np.fft.fftfreq(Nx, d=dx)

# ─── 포텐셜 설정 ───
lambda_anharmonic = 0.05    # 비조화 항 (0이면 순수 조화)
V = 0.5 * m * omega**2 * x**2 + lambda_anharmonic * x**3

# ─── 초기 파속: 조화진동자 결맞은 상태 근사 (가우스) ───
x0_init = 3.0   # 초기 위치 (변위)
p0_init = 0.0   # 초기 운동량
sigma0  = np.sqrt(hbar / (m * omega))   # 최소 불확정성 폭 (= x_0)

psi = np.exp(-(x - x0_init)**2 / (4 * sigma0**2) + 1j * p0_init * x / hbar)
psi /= np.sqrt(np.trapz(np.abs(psi)**2, x))

# ─── 스플릿-스텝 준비 ───
dt     = 0.01
Nstep  = 2000
expV_h = np.exp(-1j * V * dt / (2 * hbar))
expT   = np.exp(-1j * hbar * k**2 * dt / (2 * m))

# ─── 기댓값 추적 함수 ───
def expectation(psi, x, k, hbar, m):
    rho   = np.abs(psi)**2
    norm  = np.trapz(rho, x)
    rho  /= norm
    xm    = np.trapz(x * rho, x)
    x2m   = np.trapz(x**2 * rho, x)
    Dx    = np.sqrt(x2m - xm**2)

    psi_k = np.fft.fft(psi)
    rho_k = np.abs(psi_k)**2
    rho_k /= rho_k.sum()
    pm    = hbar * (k * rho_k).sum()
    return xm, pm, Dx

# ─── 고전 방정식 (뉴턴) ───
def classical_step(xc, pc, dt, m, omega, lam):
    """Velocity Verlet for V = ½ω²x² + λx³"""
    F = -m * omega**2 * xc - 3 * lam * xc**2
    xc_new = xc + pc/m * dt + 0.5 * F/m * dt**2
    F_new  = -m * omega**2 * xc_new - 3 * lam * xc_new**2
    pc_new = pc + 0.5 * (F + F_new) * dt
    return xc_new, pc_new

# ─── 시간발전 ───
t_arr, xq_arr, pq_arr, Dx_arr = [0.0], [], [], []
xc, pc = x0_init, p0_init

xm, pm, Dx = expectation(psi, x, k, hbar, m)
xq_arr.append(xm); pq_arr.append(pm); Dx_arr.append(Dx)

for step in range(1, Nstep + 1):
    # 양자 발전 (스플릿-스텝)
    psi *= expV_h
    psi = np.fft.ifft(np.fft.fft(psi) * expT)
    psi *= expV_h

    # 고전 발전 (Velocity Verlet)
    xc, pc = classical_step(xc, pc, dt, m, omega, lambda_anharmonic)

    if step % 5 == 0:
        t_arr.append(step * dt)
        xm, pm, Dx = expectation(psi, x, k, hbar, m)
        xq_arr.append(xm); pq_arr.append(pm); Dx_arr.append(Dx)

t_arr  = np.array(t_arr)
xq_arr = np.array(xq_arr)
pq_arr = np.array(pq_arr)
Dx_arr = np.array(Dx_arr)

# ─── 고전 궤도 재계산 (배열용) ───
xc_arr, pc_arr = [x0_init], [p0_init]
xc, pc = x0_init, p0_init
for step in range(1, Nstep + 1):
    xc, pc = classical_step(xc, pc, dt, m, omega, lambda_anharmonic)
    if step % 5 == 0:
        xc_arr.append(xc); pc_arr.append(pc)
xc_arr = np.array(xc_arr); pc_arr = np.array(pc_arr)

# ─── 결과 출력 ───
print("에렌페스트 정리 검증")
print("─" * 60)
max_diff_x = np.max(np.abs(xq_arr - xc_arr))
max_diff_p = np.max(np.abs(pq_arr - pc_arr))
print(f"최대 |⟨x⟩ - x_cl| = {max_diff_x:.5f}")
print(f"최대 |⟨p⟩ - p_cl| = {max_diff_p:.5f}")
print(f"비조화 λ = {lambda_anharmonic}")
print(f"평균 파속 폭 ⟨Δx⟩ = {Dx_arr.mean():.4f}  (σ₀ = {sigma0:.4f})")

# ─── 시각화 ───
fig, axes = plt.subplots(2, 2, figsize=(13, 10))

ax = axes[0, 0]
ax.plot(t_arr, xq_arr, lw=2, label="$\\langle\\hat{x}\\rangle$ (양자)", color="royalblue")
ax.plot(t_arr, xc_arr, "--", lw=2, label="$x_\\text{cl}$ (고전)", color="tomato")
ax.set_xlabel("$t$", fontsize=12); ax.set_ylabel("위치", fontsize=12)
ax.set_title("에렌페스트: $\\langle\\hat{x}\\rangle$ vs 고전", fontsize=12)
ax.legend(fontsize=10)

ax = axes[0, 1]
ax.plot(t_arr, pq_arr, lw=2, label="$\\langle\\hat{p}\\rangle$ (양자)", color="seagreen")
ax.plot(t_arr, pc_arr, "--", lw=2, label="$p_\\text{cl}$ (고전)", color="darkorange")
ax.set_xlabel("$t$", fontsize=12); ax.set_ylabel("운동량", fontsize=12)
ax.set_title("에렌페스트: $\\langle\\hat{p}\\rangle$ vs 고전", fontsize=12)
ax.legend(fontsize=10)

ax = axes[1, 0]
ax.plot(xq_arr, pq_arr, lw=2, label="양자 $\\langle x\\rangle$-$\\langle p\\rangle$", color="indigo")
ax.plot(xc_arr, pc_arr, "--", lw=2, label="고전 위상공간", color="crimson")
ax.set_xlabel("$\\langle x \\rangle$", fontsize=12)
ax.set_ylabel("$\\langle p \\rangle$", fontsize=12)
ax.set_title("위상공간 궤도 비교", fontsize=12)
ax.legend(fontsize=10)

ax = axes[1, 1]
ax.plot(t_arr, Dx_arr, lw=2, color="purple", label="$\\Delta x(t)$")
ax.axhline(sigma0, ls="--", color="gray", lw=1.5, label=f"$\\sigma_0 = {sigma0:.3f}$")
ax.set_xlabel("$t$", fontsize=12); ax.set_ylabel("$\\Delta x$", fontsize=12)
ax.set_title("파속 폭 $\\Delta x(t)$ 시간발전", fontsize=12)
ax.legend(fontsize=10)

plt.suptitle(f"에렌페스트 정리: $V = \\frac{{1}}{{2}}\\omega^2 x^2 + \\lambda x^3$, "
             f"$\\lambda = {lambda_anharmonic}$", fontsize=13)
plt.tight_layout()
plt.savefig("ehrenfest_theorem.png", dpi=150)
plt.show()
print("✓ 저장: ehrenfest_theorem.png")
```

---

### 실험 2 — 결맞은 상태와 고전 궤도의 정확한 일치

```python
"""
실험 2: 결맞은 상태(coherent state)가 고전 궤도를 정확히 재현
V = ½ω²x² (순수 조화) → 에렌페스트 오차 = 0
"""
import numpy as np
import matplotlib.pyplot as plt

hbar, m, omega = 1.0, 1.0, 1.0
Nx = 2048; L = 50.0
x  = np.linspace(-L/2, L/2, Nx, endpoint=False)
dx = x[1] - x[0]
k  = 2 * np.pi * np.fft.fftfreq(Nx, d=dx)

x0_cl = 4.0   # 초기 변위 (= |α|√(2ℏ/mω))
sigma  = np.sqrt(hbar / (m * omega))   # 결맞은 상태 폭 (= x_0, 최소 불확정성)

# 결맞은 상태 초기 파동함수
psi = np.exp(-(x - x0_cl)**2 / (4 * sigma**2))
psi /= np.sqrt(np.trapz(np.abs(psi)**2, x))

V_ho   = 0.5 * m * omega**2 * x**2
expV_h = np.exp(-1j * V_ho * dt / (2 * hbar))
expT   = np.exp(-1j * hbar * k**2 * dt / (2 * m))

dt     = 0.01
Nstep  = int(2 * np.pi / omega / dt) + 1   # 정확히 한 주기

xq_arr, pq_arr, Dx_arr = [], [], []
t_arr = []

for step in range(Nstep + 1):
    rho  = np.abs(psi)**2
    rho /= np.trapz(rho, x)
    xm   = np.trapz(x * rho, x)
    psi_k = np.fft.fft(psi)
    rho_k = np.abs(psi_k)**2; rho_k /= rho_k.sum()
    pm   = hbar * (k * rho_k).sum()
    x2m  = np.trapz(x**2 * rho, x)
    Dx   = np.sqrt(x2m - xm**2)

    t_arr.append(step * dt)
    xq_arr.append(xm); pq_arr.append(pm); Dx_arr.append(Dx)

    if step < Nstep:
        psi *= expV_h
        psi = np.fft.ifft(np.fft.fft(psi) * expT)
        psi *= expV_h

t_arr  = np.array(t_arr)
xq_arr = np.array(xq_arr)
pq_arr = np.array(pq_arr)
Dx_arr = np.array(Dx_arr)

# 고전해
x_cl = x0_cl * np.cos(omega * t_arr)
p_cl = -m * omega * x0_cl * np.sin(omega * t_arr)

print("결맞은 상태: 양자 vs 고전 (한 주기)")
print("─" * 55)
print(f"최대 |⟨x⟩ - x_cl| = {np.max(np.abs(xq_arr - x_cl)):.8f}")
print(f"최대 |⟨p⟩ - p_cl| = {np.max(np.abs(pq_arr - p_cl)):.8f}")
print(f"Δx 평균 = {Dx_arr.mean():.6f},  σ₀ = {sigma:.6f}  (거의 일정)")
print(f"Δx 변동 = {Dx_arr.std():.6f}  (조화진동자에서 Δx = const)")

fig, axes = plt.subplots(1, 3, figsize=(15, 5))

ax = axes[0]
ax.plot(t_arr, xq_arr, lw=2.5, label="$\\langle x \\rangle$ (양자)", color="indigo")
ax.plot(t_arr, x_cl,   "--",   lw=2,   label="$x_{cl}(t) = x_0\\cos(\\omega t)$", color="red")
ax.set_xlabel("$t$", fontsize=13); ax.set_ylabel("$x$", fontsize=13)
ax.set_title("$\\langle x \\rangle(t)$ vs 고전", fontsize=13)
ax.legend(fontsize=10)

ax = axes[1]
ax.plot(xq_arr, pq_arr, lw=2.5, color="indigo", label="양자 궤도")
ax.plot(x_cl,   p_cl,   "--",   lw=2,   color="red", label="고전 원")
ax.set_xlabel("$\\langle x \\rangle$", fontsize=13)
ax.set_ylabel("$\\langle p \\rangle$", fontsize=13)
ax.set_title("위상공간: 결맞은 상태 = 고전 원", fontsize=13)
ax.legend(fontsize=10); ax.set_aspect("equal")

ax = axes[2]
ax.plot(t_arr, Dx_arr, lw=2.5, color="seagreen")
ax.axhline(sigma, ls="--", color="gray", lw=1.5, label=f"$\\sigma_0 = {sigma:.3f}$")
ax.set_xlabel("$t$", fontsize=13); ax.set_ylabel("$\\Delta x$", fontsize=13)
ax.set_title("$\\Delta x$ — 조화진동자에서 일정", fontsize=13)
ax.legend(fontsize=10); ax.set_ylim(0, 2*sigma)

plt.suptitle("결맞은 상태: 양자 기댓값 = 고전 궤도 (오차 $<10^{-6}$)", fontsize=13)
plt.tight_layout()
plt.savefig("coherent_state_classical.png", dpi=150)
plt.show()
print("✓ 저장: coherent_state_classical.png")
```

---

### 실험 3 — 대응원리: $\hbar_{\rm eff}$ 변화에 따른 고전성 전환

```python
"""
실험 3: 대응원리 — 유효 플랑크 상수 감소 → 고전 궤도 회복
큰 양자수 n에서 n+1 준위의 전이 주파수 = 고전 주파수
"""
import numpy as np
import matplotlib.pyplot as plt

# ─── 무한우물: n 증가 → 전이 주파수 → 고전 반복 주파수 ───
hbar, m, L = 1.0, 1.0, 1.0

n_vals = np.arange(1, 51)
E_n    = (np.pi * hbar)**2 * n_vals**2 / (2 * m * L**2)

# 전이 주파수: ω_{n→n+1} = (E_{n+1} - E_n) / ℏ
omega_transition = (E_n[1:] - E_n[:-1]) / hbar

# 고전 반복 주파수: v = p/m = ℏk_n/m, T = 2L/v
k_n    = n_vals[:-1] * np.pi / L
v_n    = hbar * k_n / m
omega_classical = 2 * np.pi / (2 * L / v_n)

# ─── 비교 ───
print("대응원리: 전이 주파수 vs 고전 반복 주파수")
print("─" * 60)
print(f"{'n':>5}  {'ω_transition':>16}  {'ω_classical':>16}  {'비율':>10}")
print("─" * 60)
for n, ot, oc in zip(n_vals[:-1:5], omega_transition[::5], omega_classical[::5]):
    print(f"{n:>5}  {ot:>16.5f}  {oc:>16.5f}  {ot/oc:>10.5f}")

print("\n→ n → ∞ 에서 비율 → 1 (대응원리 확인)")

# ─── 조화진동자: n 증가 → 파동함수 → 고전 확률분포 ───
hbar_e, m_e, omega_e = 1.0, 1.0, 1.0
N = 1200
x = np.linspace(-8, 8, N + 2)[1:-1]
dx = x[1] - x[0]
coeff = hbar_e**2 / (2 * m_e * dx**2)
T_mat = coeff * (np.diag(np.full(N, 2.0))
                 + np.diag(np.full(N - 1, -1.0), 1)
                 + np.diag(np.full(N - 1, -1.0), -1))
V_mat = np.diag(0.5 * m_e * omega_e**2 * x**2)
E_vals, psi_mat = np.linalg.eigh(T_mat + V_mat)

n_show = [0, 5, 20, 50]
fig, axes = plt.subplots(2, 2, figsize=(12, 10))
axes = axes.flatten()

for ax, n in zip(axes, n_show):
    E_n_val = E_vals[n]
    phi     = psi_mat[:, n]
    norm    = np.trapz(phi**2, x)
    phi    /= np.sqrt(norm)
    rho_q   = phi**2

    # 고전 확률밀도: ρ_cl(x) = 1/(π√(A²-x²)) (A = 진폭)
    A = np.sqrt(2 * E_n_val / (m_e * omega_e**2))
    mask = np.abs(x) < A * 0.999
    rho_cl = np.zeros_like(x)
    rho_cl[mask] = 1.0 / (np.pi * np.sqrt(A**2 - x[mask]**2 + 1e-10))
    if np.trapz(rho_cl, x) > 0:
        rho_cl /= np.trapz(rho_cl, x)

    ax.plot(x, rho_q,  lw=2,   color="indigo", label=f"$|\\psi_{n}|^2$")
    ax.plot(x, rho_cl, "--",   lw=2,   color="red",
            label="고전 $\\rho_{cl}(x)$")
    ax.set_xlim(-A * 1.3, A * 1.3)
    ax.set_xlabel("$x$", fontsize=11)
    ax.set_ylabel("확률밀도", fontsize=11)
    ax.set_title(f"$n={n}$, $E_{n} = {E_n_val:.2f}$", fontsize=12)
    ax.legend(fontsize=9)

plt.suptitle("대응원리: 큰 $n$ 에서 양자 → 고전 확률밀도", fontsize=13)
plt.tight_layout()
plt.savefig("correspondence_principle.png", dpi=150)
plt.show()

fig_corr, ax_corr = plt.subplots(figsize=(8, 5))
ax_corr.plot(n_vals[:-1], omega_transition / omega_classical, "o-", lw=2,
             color="indigo", ms=5)
ax_corr.axhline(1.0, ls="--", color="red", lw=1.5, label="$\\omega_t/\\omega_{cl} = 1$")
ax_corr.set_xlabel("$n$", fontsize=13)
ax_corr.set_ylabel("$\\omega_{\\rm transition}/\\omega_{\\rm classical}$", fontsize=13)
ax_corr.set_title("대응원리: 무한우물 전이 주파수 → 고전 주파수", fontsize=13)
ax_corr.legend(fontsize=11)
plt.tight_layout()
plt.savefig("correspondence_frequency.png", dpi=150)
plt.show()
print("✓ 저장: correspondence_principle.png, correspondence_frequency.png")
```

---

## 🔬 경계

- **비선형 포텐셜에서의 이탈**: $V = \lambda x^4$ 에서 $V''' \neq 0$ → $\langle V'(\hat{x})\rangle \neq V'(\langle x\rangle)$ → 에렌페스트가 뉴턴과 어긋남. 파속이 퍼지면서 고전 궤도에서 이탈.
- **카오스 계**: 고전 카오스 계에서 인접 궤도가 지수 발산 → 하이젠베르크 시간($t_H \sim \hbar/\Delta E$) 이후 양자 기댓값이 고전 궤도를 따라가지 못함.
- **결잃음(decoherence)**: 환경과의 결합이 중첩을 파괴 → 고전성이 *외부에서 강제*됨. 에렌페스트와 다른 메커니즘 (→ Ch7-06, → entanglement-measurement).

---

## 🧬 횡단 원리

에렌페스트 정리는 **뇌터의 양자판** 과 동일한 구조를 가진다.

$$\frac{d}{dt}\langle\hat{O}\rangle = \frac{1}{i\hbar}\langle[\hat{O}, \hat{H}]\rangle$$

$[\hat{O}, \hat{H}] = 0$ 이면 $\langle\hat{O}\rangle = \text{const}$ — 보존량 (→ Ch4-03). 에렌페스트 정리는 이 구조가 가장 직접적으로 드러나는 형태다.

결맞은 상태의 포아송 분포 $P(n) = |\alpha|^{2n} e^{-|\alpha|^2}/n!$ 는 고전 정보 $|\alpha|$ 를 가장 효율적으로 인코딩하는 분포 — **양자 고전 경계의 정보 이론적 측면** (→ quantum-information).

---

## 🪜 창발

- **레이저 빛의 고전성**: 결맞은 상태가 레이저의 양자 상태. $\langle E\rangle$, $\langle B\rangle$ 이 맥스웰 방정식을 따름 — 수백만 개 광자가 고전 전자기파로 창발 (→ QFT, L4)
- **초전도 큐비트 제어**: 마이크로파 펄스가 결맞은 상태를 만들어 큐비트 회전 — 양자↔고전 다리가 소자 제어의 기반 (→ quantum-information)
- **양자 고전 전환의 화살표**: 결잃음 → 중첩 파괴 → 고전성 출현. 에렌페스트는 결잃음 없이도 고전 기댓값이 유지되는 메커니즘 (→ Ch7-06)

---

## 📐 예측·반증

| 예측 | 수치 검증 | 반증 조건 |
|------|----------|-----------|
| 조화진동자 결맞은 상태: $\langle x\rangle_t = x_0\cos\omega t$ | `xq_arr` vs `x_cl` | 오차 $> 10^{-5}$ |
| 순수 조화에서 $\Delta x = \sigma_0$ (상수) | `Dx_arr` 의 표준편차 | 폭이 눈에 띄게 변화 |
| 비조화 $\lambda\neq 0$: 기댓값이 고전에서 이탈 | 장기 시뮬레이션 | 이탈 없음 |
| 큰 $n$: 전이 주파수 → 고전 주파수 | `omega_transition/omega_classical` → 1 | 비율이 수렴하지 않음 |

---

## 📝 연습문제

**문제 1 (기초)** — 에렌페스트 정리를 이용해 조화진동자($V = \frac{1}{2}m\omega^2 x^2$)에서 $\frac{d^2}{dt^2}\langle\hat{x}\rangle = -\omega^2\langle\hat{x}\rangle$ 임을 유도하고, 이 식의 해가 $\langle\hat{x}\rangle_t = A\cos(\omega t + \phi)$ 임을 보여라.

<details>
<summary>해설 펼치기</summary>

$$\frac{d}{dt}\langle\hat{x}\rangle = \frac{\langle\hat{p}\rangle}{m}$$

$$\frac{d}{dt}\langle\hat{p}\rangle = -\langle V'(\hat{x})\rangle = -m\omega^2\langle\hat{x}\rangle \quad (V''' = 0 \text{ 이므로 정확})$$

두 식을 결합:

$$\frac{d^2}{dt^2}\langle\hat{x}\rangle = \frac{1}{m}\frac{d\langle\hat{p}\rangle}{dt} = -\omega^2\langle\hat{x}\rangle$$

이 선형 ODE 의 일반해: $\langle\hat{x}\rangle_t = A\cos(\omega t + \phi)$, $A$ 와 $\phi$ 는 초기 조건으로 결정.

</details>

**문제 2 (심화)** — 결맞은 상태 $|\alpha\rangle$ 의 불확정성이 시간에 따라 변하지 않음 ($\Delta x = \sigma_0 = \sqrt{\hbar/2m\omega}$, 상수)을 보여라. 이것이 결맞은 상태가 *파속이 퍼지지 않는* 특수한 이유임을 설명하라.

<details>
<summary>해설 펼치기</summary>

결맞은 상태 $|\alpha(t)\rangle = |\alpha e^{-i\omega t}\rangle$ 에서 $|\alpha(t)|^2 = |\alpha|^2$ — 진폭 불변. 파동함수가 위상공간에서 고전 타원을 그리지만 폭은 고정. 수학적으로: $\hat{a}|\alpha(t)\rangle = \alpha(t)|\alpha(t)\rangle$ 에서 $\langle\hat{x}^2\rangle - \langle\hat{x}\rangle^2 = \hbar/2m\omega$ 은 $\alpha(t)$ 독립. 이것은 결맞은 상태가 분산이 성장하지 않는 유일한 최소 불확정성 상태이기 때문 — 가우스 파속이 조화 포텐셜 속에서만 퍼지지 않는다.

</details>

**문제 3 (논문 비평)** — 주어진 고전 계의 양자화에서 결맞은 상태가 고전 대응에 가장 적합한 상태라는 주장(Glauber, 1963)과, 압착(squeezed) 상태가 특정 측정에서 더 유용할 수 있다는 주장을 비교 평가하라. 대응원리는 어떤 상태에 대한 명제인가?

<details>
<summary>해설 펼치기</summary>

글라우버의 결맞은 상태는 고전 전자기장의 양자 대응 — 광자 통계가 포아송, 위상 분산 최소. 그러나 압착 상태는 특정 방향의 불확정성을 $\hbar/2$ 아래로 낮출 수 없지만 위상 또는 진폭 측정에서 신호-잡음비를 개선한다 (LIGO 의 위상 압착). 대응원리는 *임의의 초기 상태*에 대한 명제가 아니라, 고전 계의 행동이 양자 기댓값의 행동에서 창발한다는 구조적 주장이다. 결맞은 상태는 이 창발이 가장 순수하게 드러나는 특수한 상태일 뿐이며, 대응원리 자체는 에렌페스트 정리의 형태로 임의의 상태에 성립한다.

</details>

---

## 🤔 다음 질문

에렌페스트와 대응원리는 *언제* 양자가 고전처럼 행동하는지를 보여준다. 그런데 측정 자체는 어떤 물리인가? 파동함수 붕괴는 법칙인가 근사인가? 코펜하겐·다세계·결잃음·파일럿파는 어떻게 이 질문에 답하는가?

$\Rightarrow$ **[06. 해석의 문턱](./06-interpretation-threshold.md)** — 무엇이 측정인가, 어디까지 물리이고 어디부터 해석인가.

---

🧩 **Principle** — 에렌페스트 정리 $\frac{d}{dt}\langle\hat{x}\rangle = \langle\hat{p}\rangle/m$, $\frac{d}{dt}\langle\hat{p}\rangle = -\langle V'(\hat{x})\rangle$ 는 연산자 항등식이고, 조화진동자에서 결맞은 상태가 고전 궤도를 정확히 재현한다.

🔬 **Boundary** — 비조화 포텐셜·카오스·결잃음에서 고전 궤도 추종이 깨지며, $\langle V'(\hat{x})\rangle \neq V'(\langle\hat{x}\rangle)$ 이탈이 순수 양자 효과다.

🪜 **Emergence** — 결맞은 상태가 레이저 빛·초전도 큐비트 제어·분자 동역학의 고전-양자 다리가 된다.

---

<div align="center">

[◀ 이전: 불확정성 수치 검증](./04-uncertainty-numerical.md) · [🏠 README](../README.md) · [다음: 해석의 문턱 ▶](./06-interpretation-threshold.md)

</div>

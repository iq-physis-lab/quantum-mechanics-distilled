# ⚛️ 3. 조화진동자·수소 수치 — 사다리와 동경 방정식을 행렬로

조화진동자의 사다리 연산자 대수 $[\hat{a}, \hat{a}^\dagger] = 1 \Rightarrow E_n = (n+\frac{1}{2})\hbar\omega$ 와 수소 원자의 동경 방정식 $\Rightarrow E_n = -13.6\,\text{eV}/n^2$ 을 손으로 유도하는 것과, 그 결과를 유한차분 행렬 고유값으로 검증하고 파동함수와 오비탈을 시각화하는 것은 다르다. 이 문서는 두 가장 중요한 양자계의 수치 풀이를 완전하게 구현한다.

---

## 🎯 핵심 질문

조화진동자에서 사다리 연산자 $\hat{a} = \frac{1}{\sqrt{2}}(\hat{x}/x_0 + i\hat{p}/p_0)$ 의 대수가 어떻게 등간격 스펙트럼을 강제하는가? 수소의 동경 방정식

$$-\frac{\hbar^2}{2m}\frac{d^2u}{dr^2} + \left[\frac{\ell(\ell+1)\hbar^2}{2mr^2} - \frac{e^2}{4\pi\epsilon_0 r}\right]u = Eu, \quad u = rR(r)$$

을 유한차분으로 이산화하면 $E_n = -13.6\,\text{eV}/n^2$ 가 수치 고유값으로 나오는가? 그리고 양자수 $\ell, m$ 에 따른 오비탈 모양을 $Y_\ell^m$ 구면조화함수와 결합해 어떻게 시각화하는가?

---

## 🌍 어디서 나타나나

- **조화진동자**: 분자 진동 스펙트럼 (IR/Raman), 격자 진동(포논), 레이저 공동(광자), 초전도 큐비트 설계
- **수소 원자 오비탈**: 원자가 결합 이론, 분자 오비탈(LCAO), 주기율표의 껍질 구조, X선 흡수 스펙트럼(XANES)
- **각운동량 양자수**: 자기 공명(NMR/MRI)의 스핀 공명 조건, 원자 레이저 냉각의 선택 규칙

---

## 🔍 직관의 함정

**함정 1 — "조화진동자는 고전 용수철과 같다"**: 영점 에너지 $E_0 = \frac{1}{2}\hbar\omega \neq 0$ — 고전 진동자는 정지할 수 있지만 양자 진동자는 불확정성 원리에 의해 절대 정지하지 못한다. 이것이 액체 헬륨이 0 K에서도 고체가 안 되는 이유.

**함정 2 — "수소의 바닥 상태 반지름은 보어 반지름이다"**: $\langle r \rangle_{1s} = \frac{3}{2}a_0 \neq a_0$ — 확률밀도의 최대점이 $a_0$ (가장 가능한 반지름)이지만 기댓값은 $\frac{3}{2}a_0$. 확률밀도 $|R_{10}|^2 r^2$ 의 최대점 vs. 평균을 혼동하지 말 것.

**함정 3 — "p 오비탈은 실제로 아령 모양이다"**: $Y_1^0 = \sqrt{3/4\pi}\cos\theta$ 는 실함수이지만 $Y_1^{\pm 1}$ 은 복소수. 실험실에서 보이는 $p_x, p_y, p_z$ 오비탈은 $Y_1^m$ 의 실수 선형결합 — 독립된 에너지 고유상태가 아니라 동일 에너지의 중첩이다.

---

## ⚙️ 제1원리 유도

### 1. 조화진동자 사다리 연산자 대수

무차원화: $x_0 = \sqrt{\hbar/m\omega}$, $p_0 = \sqrt{m\omega\hbar}$.

$$\hat{a} = \frac{1}{\sqrt{2}}\left(\frac{\hat{x}}{x_0} + i\frac{\hat{p}}{p_0}\right), \quad \hat{a}^\dagger = \frac{1}{\sqrt{2}}\left(\frac{\hat{x}}{x_0} - i\frac{\hat{p}}{p_0}\right)$$

교환자:
$$[\hat{a}, \hat{a}^\dagger] = \frac{1}{2}\left[\frac{\hat{x}}{x_0} + i\frac{\hat{p}}{p_0},\; \frac{\hat{x}}{x_0} - i\frac{\hat{p}}{p_0}\right] = \frac{-2i}{2x_0 p_0}[\hat{x},\hat{p}] = \frac{-2i}{2x_0 p_0}(i\hbar) = \frac{\hbar}{m\omega\hbar} \cdot m\omega = 1 \;\checkmark$$

해밀토니안:
$$\hat{H} = \hbar\omega\left(\hat{a}^\dagger\hat{a} + \frac{1}{2}\right) = \hbar\omega\left(\hat{N} + \frac{1}{2}\right)$$

$[\hat{N}, \hat{a}^\dagger] = \hat{a}^\dagger$ 와 $[\hat{N}, \hat{a}] = -\hat{a}$ 로부터 사다리:

$$\hat{H}(\hat{a}^\dagger|n\rangle) = \hbar\omega(n+1+\tfrac{1}{2})\hat{a}^\dagger|n\rangle \;\Rightarrow\; E_n = \left(n+\frac{1}{2}\right)\hbar\omega$$

사다리가 닫히는 조건 $\hat{a}|0\rangle = 0$ 으로 바닥상태 고정. $\square$

### 2. 수소 동경 방정식

3D 슈뢰딩거 방정식의 구면 대칭 분리: $\psi_{n\ell m} = R_{n\ell}(r)Y_\ell^m(\theta, \phi)$.

$u(r) = rR(r)$ 치환으로 동경 방정식:

$$-\frac{\hbar^2}{2m_e}\frac{d^2u}{dr^2} + V_{\text{eff}}(r)u = Eu$$

$$V_{\text{eff}}(r) = -\frac{e^2}{4\pi\epsilon_0 r} + \frac{\ell(\ell+1)\hbar^2}{2m_e r^2}$$

경계조건: $u(0) = 0$, $u(r \to \infty) = 0$. 이것이 수소의 이산 에너지 준위를 강제.

해석해 (원자단위 $a_0 = \hbar^2/(m_e e^2/4\pi\epsilon_0) = 1$, $E_0 = m_e e^4/(2\hbar^2) = 1/2$):

$$E_n = -\frac{1}{2n^2} \;\text{(원자단위)} = -\frac{13.6\,\text{eV}}{n^2}$$ $\square$

---

## 🧪 실험·관측 증거

### 실험 1 — 조화진동자 수치해: 사다리 연산자 검증

```python
"""
실험 1: 조화진동자 수치 고유값 + 사다리 연산자 행렬 표현
E_n = (n+1/2)ℏω, 사다리 a|n⟩ = √n|n-1⟩ 수치 확인
"""
import numpy as np
import matplotlib.pyplot as plt

# ─── 파라미터 (자연단위: ℏ = m = ω = 1) ───
hbar, m, omega = 1.0, 1.0, 1.0
N  = 1500
x  = np.linspace(-10, 10, N + 2)[1:-1]
dx = x[1] - x[0]
x0 = np.sqrt(hbar / (m * omega))   # 특성 길이

# ─── 해밀토니안 행렬 ───
coeff = hbar**2 / (2 * m * dx**2)
T = coeff * (np.diag(np.full(N, 2.0))
             + np.diag(np.full(N - 1, -1.0), 1)
             + np.diag(np.full(N - 1, -1.0), -1))
V = np.diag(0.5 * m * omega**2 * x**2)
H = T + V

E, psi_mat = np.linalg.eigh(H)

# ─── 에너지 준위 확인 ───
n_max = 8
E_exact = (np.arange(n_max) + 0.5) * hbar * omega
E_num   = E[:n_max]

print("=" * 65)
print(f"{'n':>3}  {'E_exact':>12}  {'E_num':>12}  {'오차(%)':>10}  마디수")
print("-" * 65)
for n in range(n_max):
    # 마디 수 계산 (부호 변환 횟수)
    phi = psi_mat[:, n]
    nodes = np.sum(phi[:-1] * phi[1:] < 0)
    err   = abs(E_num[n] - E_exact[n]) / E_exact[n] * 100
    print(f"{n:>3}  {E_exact[n]:>12.5f}  {E_num[n]:>12.5f}  {err:>9.5f}%  {nodes}")

# ─── 사다리 연산자 수치 검증 ───
# a† = (x/x0 - d/dx·x0/√2) in grid
# 더 간단하게: a|n⟩ = √n|n-1⟩ 를 행렬 원소로 확인
print("\n── 사다리 연산자 ⟨n-1|a|n⟩ 검증 ──")
print(f"{'n':>3}  {'이론 √n':>12}  {'수치 |⟨n-1|a|n⟩|':>18}")
print("-" * 40)
for n in range(1, 6):
    phi_n   = psi_mat[:, n]; phi_nm1 = psi_mat[:, n-1]
    # a = (x̂/x0 + x0 d/dx)/√2 → 수치 미분
    # 간단 근사: ⟨n-1|x̂|n⟩ 으로 확인 (x 행렬 원소)
    # ⟨n-1|x̂|n⟩ = x0/√2 · √n (해석해)
    norm_phi_n   = phi_n   / np.sqrt(np.trapz(phi_n**2,   x))
    norm_phi_nm1 = phi_nm1 / np.sqrt(np.trapz(phi_nm1**2, x))
    # 부호 보정
    if norm_phi_n[N//2 + 1] * ((-1)**n) < 0:
        norm_phi_n = -norm_phi_n
    if norm_phi_nm1[N//2 + 1] * ((-1)**(n-1)) < 0:
        norm_phi_nm1 = -norm_phi_nm1
    xmat  = np.trapz(norm_phi_nm1 * x * norm_phi_n, x)
    # ⟨n-1|a|n⟩ = ⟨n-1|x̂|n⟩/x0 * √2 = √n (이론)
    ladder_num  = abs(xmat) / x0 * np.sqrt(2)
    ladder_exact = np.sqrt(n)
    print(f"{n:>3}  {ladder_exact:>12.5f}  {ladder_num:>18.5f}")

# ─── 파동함수 시각화 ───
fig, axes = plt.subplots(1, 2, figsize=(13, 5))
mask = (x > -6) & (x < 6)

ax = axes[0]
V_plot = 0.5 * m * omega**2 * x[mask]**2
ax.plot(x[mask], V_plot, "k-", lw=2, label="$V = \\frac{1}{2}\\omega^2 x^2$")
colors = plt.cm.viridis(np.linspace(0.1, 0.9, 5))
for i in range(5):
    phi = psi_mat[:, i][mask]
    norm = np.trapz(phi**2, x[mask])
    phi = phi / np.sqrt(norm) * 0.7
    ax.plot(x[mask], phi + E_num[i], color=colors[i], lw=2, label=f"$n={i}$")
    ax.axhline(E_num[i], color=colors[i], lw=0.8, ls="--")
ax.set_xlim(-7, 7); ax.set_ylim(-0.3, 5.5)
ax.set_xlabel("$x/x_0$", fontsize=13)
ax.set_ylabel("$E$", fontsize=13)
ax.set_title("조화진동자 파동함수", fontsize=13)
ax.legend(fontsize=9, ncol=2)

ax = axes[1]
n_arr    = np.arange(n_max)
ax.plot(n_arr, E_exact, "o--", lw=2, label=f"$(n+\\frac{{1}}{{2}})\\hbar\\omega$")
ax.plot(n_arr, E_num,   "s-",  lw=2, label="수치 고유값")
ax.set_xlabel("$n$", fontsize=13)
ax.set_ylabel("$E_n$", fontsize=13)
ax.set_title("등간격 에너지 준위", fontsize=13)
ax.legend(fontsize=11)

plt.tight_layout()
plt.savefig("harmonic_oscillator_ladder.png", dpi=150)
plt.show()
print("\n✓ 저장: harmonic_oscillator_ladder.png")
```

---

### 실험 2 — 수소 동경 방정식 수치해: $E_n \propto -1/n^2$

```python
"""
실험 2: 수소 원자 동경 방정식 유한차분 풀이
원자단위: ℏ = m_e = e²/4πε₀ = 1, a₀ = 1
E_n = -1/(2n²), n = 1,2,3,...
"""
import numpy as np
import matplotlib.pyplot as plt

# ─── 원자단위 (a₀ = ℏ = mₑ = e²/4πε₀ = 1) ───
hbar, me = 1.0, 1.0

def hydrogen_radial(ell, Nr=3000, r_max=80.0):
    """
    수소 동경 방정식: -½ u'' + V_eff(r) u = E u
    u(r) = r R(r), V_eff = -1/r + ℓ(ℓ+1)/(2r²)
    """
    r   = np.linspace(1e-6, r_max, Nr + 2)[1:-1]  # r>0, 경계 제외
    dr  = r[1] - r[0]
    N   = len(r)

    V_eff = -1.0 / r + ell * (ell + 1) / (2 * r**2)

    coeff = hbar**2 / (2 * me * dr**2)
    T = coeff * (np.diag(np.full(N, 2.0))
                 + np.diag(np.full(N - 1, -1.0), 1)
                 + np.diag(np.full(N - 1, -1.0), -1))
    H = T + np.diag(V_eff)
    E, u_mat = np.linalg.eigh(H)

    # 속박 상태만 (E < 0)
    bound = E < 0
    return r, E[bound], u_mat[:, bound]

# ─── ℓ = 0 (s-wave): E_n = -1/(2n²) ───
r, E_s, u_s = hydrogen_radial(ell=0)

n_vals  = np.arange(1, 6)
E_exact = -1.0 / (2 * n_vals**2)

print("═" * 65)
print("수소 원자 에너지 준위 (ℓ=0, 원자단위)")
print(f"{'n':>3}  {'E_exact':>14}  {'E_num':>14}  {'오차(%)':>10}")
print("─" * 65)
for i, (n, Ee) in enumerate(zip(n_vals, E_exact)):
    En  = E_s[i]
    err = abs(En - Ee) / abs(Ee) * 100
    print(f"{n:>3}  {Ee:>14.6f}  {En:>14.6f}  {err:>9.5f}%")

print("\n수소 E_n 비율 E_1/E_n:")
for i in range(5):
    ratio = E_s[0] / E_s[i]
    print(f"  E_1/E_{i+1} = {ratio:.4f}  (이론: {(i+1)**2})")

# ─── 여러 ℓ 에서 에너지 비교 ───
print("\n═" * 35)
print("ℓ 별 최저 에너지 (n = ℓ+1, ℓ+2, ...)")
for ell in range(3):
    r_ell, E_ell, _ = hydrogen_radial(ell=ell)
    n_min = ell + 1
    print(f"  ℓ={ell}: E_{n_min}={E_ell[0]:.5f} (이론: {-1/(2*n_min**2):.5f})")

# ─── 동경 파동함수 시각화 ───
fig, axes = plt.subplots(1, 2, figsize=(13, 5))

ax = axes[0]
r_plot = r[r < 40]
n_show = min(4, len(E_s))
colors = plt.cm.plasma(np.linspace(0.1, 0.85, n_show))

for i in range(n_show):
    u  = u_s[:, i][r < 40]
    R  = u / r_plot
    norm = np.trapz(R**2 * r_plot**2, r_plot)
    R = R / np.sqrt(norm)
    ax.plot(r_plot, R, color=colors[i], lw=2, label=f"$n={i+1}$, $\\ell=0$")

ax.axhline(0, color="gray", lw=0.7, ls="--")
ax.set_xlim(0, 35)
ax.set_xlabel("$r/a_0$", fontsize=13)
ax.set_ylabel("$R_{n0}(r)$", fontsize=13)
ax.set_title("수소 동경 파동함수 $R_{n0}(r)$", fontsize=13)
ax.legend(fontsize=10)

ax = axes[1]
# 확률 밀도 r²|R|²
for i in range(n_show):
    u    = u_s[:, i][r < 40]
    R    = u / r_plot
    norm = np.trapz(R**2 * r_plot**2, r_plot)
    R    = R / np.sqrt(norm)
    rho  = R**2 * r_plot**2
    ax.plot(r_plot, rho, color=colors[i], lw=2, label=f"$n={i+1}$")
    # 가장 가능한 반지름 표시
    r_peak = r_plot[np.argmax(rho)]
    ax.axvline(r_peak, color=colors[i], lw=0.8, ls=":")

ax.set_xlim(0, 35)
ax.set_xlabel("$r/a_0$", fontsize=13)
ax.set_ylabel("$r^2|R_{n0}|^2$", fontsize=13)
ax.set_title("동경 확률밀도 $r^2|R|^2$\n(점선: 가장 가능한 반지름)", fontsize=13)
ax.legend(fontsize=10)

plt.tight_layout()
plt.savefig("hydrogen_radial.png", dpi=150)
plt.show()
print("✓ 저장: hydrogen_radial.png")
```

---

### 실험 3 — 수소 오비탈 $(\ell, m)$ 시각화

```python
"""
실험 3: 수소 오비탈 2D 확률밀도 시각화
|ψ_{nlm}|² = |R_{nℓ}(r)|² |Y_ℓ^m(θ,φ)|²
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy.special import sph_harm

# ─── 수소 파동함수 해석식 (원자단위) ───
def hydrogen_wf(n, ell, m, r, theta, phi):
    """
    수소 파동함수 (원자단위)
    n=1,2,3 / ell=0..n-1 / m=-ell..ell
    """
    from scipy.special import assoc_laguerre, factorial
    a0 = 1.0
    rho = 2 * r / (n * a0)

    # 정규화 계수
    norm_R = np.sqrt((2/(n*a0))**3 * factorial(n-ell-1) /
                     (2*n * factorial(n+ell)**3))
    # 연관 라게르 다항식
    L = assoc_laguerre(rho, n-ell-1, 2*ell+1)
    R = norm_R * np.exp(-rho/2) * rho**ell * L
    Y = sph_harm(m, ell, phi, theta)
    return R * Y

# ─── xz 평면 격자 ───
Ngrid = 400
lim   = 20.0
x_arr = np.linspace(-lim, lim, Ngrid)
z_arr = np.linspace(-lim, lim, Ngrid)
X, Z  = np.meshgrid(x_arr, z_arr)
Y_coord = np.zeros_like(X)   # y=0 평면

R_cyl   = np.sqrt(X**2 + Y_coord**2 + Z**2)
R_cyl   = np.maximum(R_cyl, 1e-10)
Theta   = np.arccos(Z / R_cyl)
Phi     = np.arctan2(Y_coord, X)

# ─── 오비탈 목록 ───
orbitals = [
    (1, 0,  0, "$1s$  ($n=1, \\ell=0, m=0$)"),
    (2, 0,  0, "$2s$  ($n=2, \\ell=0, m=0$)"),
    (2, 1,  0, "$2p_z$ ($n=2, \\ell=1, m=0$)"),
    (3, 2,  0, "$3d_{z^2}$ ($n=3, \\ell=2, m=0$)"),
]

fig, axes = plt.subplots(2, 2, figsize=(12, 11))
axes = axes.flatten()

for ax, (n, ell, m, title) in zip(axes, orbitals):
    psi = hydrogen_wf(n, ell, m, R_cyl, Theta, Phi)
    rho = np.abs(psi)**2

    # 로그 스케일 (동적 범위가 넓음)
    rho_plot = np.log1p(rho / rho.max() * 500)

    im = ax.pcolormesh(X, Z, rho_plot, cmap="inferno", shading="auto")
    ax.set_aspect("equal")
    ax.set_xlabel("$x/a_0$", fontsize=11)
    ax.set_ylabel("$z/a_0$", fontsize=11)
    ax.set_title(title, fontsize=12)
    ax.set_xlim(-lim, lim)
    ax.set_ylim(-lim, lim)
    plt.colorbar(im, ax=ax, label="$\\log(1 + c|\\psi|^2)$")

plt.suptitle("수소 오비탈 확률밀도 ($xz$ 평면, 원자단위)", fontsize=14, y=1.01)
plt.tight_layout()
plt.savefig("hydrogen_orbitals.png", dpi=150, bbox_inches="tight")
plt.show()
print("✓ 저장: hydrogen_orbitals.png")

# ─── 에너지와 양자수 요약 ───
print("\n수소 에너지 준위 축퇴도:")
for n in range(1, 5):
    degen = n**2
    E_n   = -1.0 / (2 * n**2)
    print(f"  n={n}: E_n = {E_n:.4f} Ha = {E_n*27.2114:.2f} eV, "
          f"축퇴도 = {degen}  (ℓ=0..{n-1}, m=-ℓ..ℓ)")
```

---

## 🔬 경계

- **스핀-궤도 결합**: 수소 스펙트럼의 미세 구조 $\Delta E \sim \alpha^2 E_n$ 는 비상대론적 슈뢰딩거 방정식으로 나오지 않는다. 파울리 방정식 또는 디랙 방정식이 필요.
- **다전자 원자**: 헬륨부터 전자-전자 반발 $e^2/r_{12}$ 가 방정식을 분리 불가능하게 만든다. DFT 또는 하트리-폭 근사가 필요 (→ emergent-quantum-matter).
- **격자 경계**: 유한 격자에서 $r_{\text{max}}$ 를 충분히 크게 취하지 않으면 높은 $n$ 상태가 잘린다.

---

## 🧬 횡단 원리

조화진동자의 **사다리 연산자 대수** 구조 $[\hat{a}, \hat{a}^\dagger] = 1$ 은:

- **양자장론**: 생성·소멸 연산자 $[\hat{a}_k, \hat{a}_{k'}^\dagger] = \delta_{kk'}$ 로 직접 일반화 — 광자·포논·마그논의 입자수 연산자 (→ quantum-field-theory)
- **결맞은 상태**: $\hat{a}|\alpha\rangle = \alpha|\alpha\rangle$ — 레이저 빛의 양자 상태, 고전 전자기파의 양자 대응
- **수소의 $n^2$ 축퇴**: 수소에서 같은 $n$ 의 모든 $(\ell, m)$ 이 같은 에너지를 가지는 것은 $SO(4)$ 대칭(쿨롱 포텐셜에 특유)의 결과 (→ Ch4-03 대칭과 보존)

---

## 🪜 창발

- **주기율표**: 수소의 $n, \ell, m, m_s$ 가 파울리 배타 원리와 결합해 껍질 구조를 낳는다 (→ emergent-quantum-matter)
- **레이저 냉각**: 알칼리 원자의 $D$ 선($s \to p$ 전이)의 선택 규칙 $\Delta\ell = \pm 1$, $\Delta m = 0, \pm 1$ 이 냉각의 기반 (→ L3)
- **초전도 큐비트(transmon)**: 조셉슨 결합 전기회로가 비조화 조화진동자 — 사다리 연산자로 에너지 준위 설계 (→ quantum-information)

---

## 📐 예측·반증

| 예측 | 수치 검증 | 반증 조건 |
|------|----------|-----------|
| $E_n^{\text{(진동자)}} = (n+\tfrac{1}{2})\hbar\omega$, 등간격 | `eigh` 고유값 간격 | 간격이 불균일 |
| $E_n^{\text{(수소)}} = -\frac{1}{2n^2}$ Ha | `eigh` 음 고유값 | 비율 $E_1/E_n \neq n^2$ |
| $n=2$ 에서 $\ell = 0, 1$ 이 같은 에너지 ($n^2$ 축퇴) | ℓ별 최저 고유값 비교 | 에너지가 $\ell$ 에 의존 |
| $R_{n0}(r)$ 의 마디 수 $= n-1$ | 영점 개수 계산 | 어긋남 |

---

## 📝 연습문제

**문제 1 (기초)** — 조화진동자에서 $\langle x^2 \rangle_n = (2n+1)x_0^2/2$ 임을 사다리 연산자 $\hat{x} = x_0(\hat{a}+\hat{a}^\dagger)/\sqrt{2}$ 를 이용해 유도하고, 수치 적분으로 $n = 0, 1, 2$ 에서 확인하라.

<details>
<summary>해설 펼치기</summary>

$$\hat{x}^2 = \frac{x_0^2}{2}(\hat{a}+\hat{a}^\dagger)^2 = \frac{x_0^2}{2}(\hat{a}^2 + \hat{a}^{\dagger 2} + 2\hat{N} + 1)$$

$\langle n|\hat{a}^2|n\rangle = \langle n|\hat{a}^{\dagger 2}|n\rangle = 0$ 이므로:

$$\langle x^2 \rangle_n = \frac{x_0^2}{2}(2n+1) = (n+\tfrac{1}{2})x_0^2$$

수치 확인: `np.trapz(x**2 * phi**2, x)` 로 각 파동함수에서 계산하면 $0.5, 1.5, 2.5$ ($x_0 = 1$ 단위) 를 얻는다.

</details>

**문제 2 (심화)** — 수소 $2p$ 오비탈 ($n=2, \ell=1$) 의 동경 방정식을 수치로 풀고, 마디 수가 $n - \ell - 1 = 0$ 임을 확인하라. 또한 가장 가능한 반지름이 $r_{\text{peak}} = 4a_0$ (해석 결과) 임을 수치로 검증하라.

<details>
<summary>해설 펼치기</summary>

`hydrogen_radial(ell=1)` 을 호출하면 $2p$ 가 첫 번째 고유상태. 동경 파동함수 $R_{21}(r) \propto r e^{-r/2a_0}$ 는 원점에서 0 (마디 없음). $r^2|R_{21}|^2 \propto r^4 e^{-r/a_0}$ 의 최대점: $d/dr(r^4 e^{-r/a_0}) = 0 \Rightarrow r = 4a_0$. 수치로는 `r[np.argmax(rho)]` 가 $\approx 4.0$ 을 반환.

</details>

**문제 3 (논문 비평)** — 수소 원자 $n=2$ 준위의 $s$-$p$ 축퇴($\Delta E = 0$)는 비상대론적 슈뢰딩거 방정식의 결과다. 실제 수소 원자에서는 Lamb shift 로 $2s_{1/2}$ 와 $2p_{1/2}$ 의 에너지가 $\Delta E_{\text{Lamb}} \approx 1.06\,\text{GHz}$ 차이난다. 이 차이가 왜 비상대론적 이론으로는 예측 불가능한지 설명하고, QED 진공 요동이 어떤 기여를 하는지 서술하라.

<details>
<summary>해설 펼치기</summary>

비상대론적 슈뢰딩거 방정식에서 에너지는 $n$ 과 $\ell$ 에 의존하지만, $\ell$ 이 같은 경우(예: $2s$ 와 $2p_{1/2}$ 는 같은 $n=2$, $\ell=0,1$ 이지만 총 각운동량 $j=1/2$ 로 같음) 쿨롱 포텐셜의 $SO(4)$ 대칭에 의해 같은 에너지다. Lamb shift 는 **전자와 전자기 진공의 상호작용**(광자의 가상 방출·흡수)에서 온다. $2s$ 상태의 전자는 원점 근처에 머무는 시간이 $2p$ 보다 많아 진공 요동에 더 강하게 노출 → 에너지 위로 밀림. 이것은 QED 의 첫 번째 실험적 성공 (Lamb, 1947).

</details>

---

## 🤔 다음 질문

에너지 준위와 파동함수를 수치로 구했다. 이제 파동함수 자체의 위치·운동량 불확정성을 수치로 측정하고, 가우스 파속이 정말로 $\Delta x \Delta p = \hbar/2$ 등호를 달성하는지 확인하면?

$\Rightarrow$ **[04. 불확정성 수치 검증](./04-uncertainty-numerical.md)** — FFT 로 운동량 공간 분산을 계산해 불확정성 원리를 수치로 검증한다.

---

🧩 **Principle** — 조화진동자의 사다리 대수 $[\hat{a},\hat{a}^\dagger]=1$ 이 $E_n=(n+\frac{1}{2})\hbar\omega$ 를, 수소 동경 방정식의 경계조건이 $E_n=-1/(2n^2)$ 를 강제하며, 유한차분 고유값이 이 두 결과를 재현한다.

🔬 **Boundary** — 스핀-궤도·Lamb shift·다전자 반발은 비상대론적 단입자 슈뢰딩거 방정식의 영역 밖이다.

🪜 **Emergence** — 조화진동자 사다리가 QFT 의 생성·소멸 연산자로, 수소 양자수가 주기율표·선택 규칙·초전도 큐비트 설계로 이어진다.

---

<div align="center">

[◀ 이전: 시간발전 시뮬레이션](./02-time-evolution-simulation.md) · [🏠 README](../README.md) · [다음: 불확정성 수치 검증 ▶](./04-uncertainty-numerical.md)

</div>

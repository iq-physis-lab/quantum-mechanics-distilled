# ⚛️ 5-3. 우물과 장벽

**이산성의 기원은 경계조건이다.** 자유 입자는 연속 에너지를 가진다. 길이 $L$ 인 무한 우물에 파동을 가두면 경계에서 파동함수가 $0$ 이 되어야 하는 조건이 정상파만 허용하고, 에너지를 끊어낸다. 현악기 배음의 양자 버전이다. 이 챕터는 그 과정을 처음부터 유도하고 수치로 확인한다.

---

## 🎯 핵심 질문

1. **이산 에너지는 어디서 오는가?** — 무한 우물의 경계조건 $\psi(0) = \psi(L) = 0$ 이 어떻게 $E_n = n^2\pi^2\hbar^2/(2mL^2)$ 를 강제하는가?
2. **왜 영점 에너지($E_1 > 0$)가 존재하는가?** — $n=0$ 은 왜 허용되지 않는가?
3. **유한 우물의 속박 상태** — 벽이 유한하면 어떻게 달라지는가, 왜 유한 개의 속박 상태만 존재하는가?
4. **수치로 $E_n \propto n^2$ 확인** — 유한차분 고유값이 이산성을 재현하는가?

---

## 🌍 어디서 나타나나

- **반도체 양자점**: 나노미터 우물에 갇힌 전자의 $E_n \propto n^2/L^2$ 의존성 → 크기로 색을 조절하는 QD LED.
- **원자 속의 전자**: 쿨롱 퍼텐셜 우물이 $E_n \propto -1/n^2$ 의 이산 스펙트럼을 만든다 (→ Ch5-06).
- **광자 결정·마이크로캐비티**: 전자기 우물이 광자 모드를 이산화 — 강결합 양자광학.
- **핵 내부**: 핵자가 핵력 우물에 갇혀 이산 준위 — 핵 스펙트럼.
- **양자선(quantum wire)**: $2$D 전자계를 $1$D 선으로 가두면 $1$D 무한 우물 준위가 나타난다.

---

## 🔍 직관의 함정

**함정 1 — "에너지가 이산인 것은 양자역학의 특별한 공리다"**
자유 입자는 연속 에너지를 가진다. 이산성은 공간의 구속(경계조건)에서 나온다. 현악기의 $f_n = n \cdot v/(2L)$ 배음 구조와 완전히 같은 메커니즘이다 (→ L1 oscillations-waves).

**함정 2 — "바닥상태($n=1$)에서 입자는 정지한다"**
$n=1$ 에서도 $E_1 = \pi^2\hbar^2/(2mL^2) > 0$ 이다 — **영점 에너지**. 불확정성 원리 $\Delta x \sim L$ → $\Delta p \gtrsim \hbar/L$ → $E \gtrsim \hbar^2/(2mL^2)$ 이 입자가 완전히 멈추는 것을 금지한다.

**함정 3 — "유한 우물은 무한 우물을 근사한다"**
유한 우물의 파동함수는 고전 금지 영역(벽 너머)에서 지수 감쇠하며 스며들고, 이 때문에 유효 파장이 길어져 이산 에너지가 무한 우물 값보다 낮아진다. 근사가 아니라 정성적으로 다른 현상이다.

---

## ⚙️ 제1원리 유도

### 1. 무한 사각 우물: 퍼텐셜 설정

$$V(x) = \begin{cases} 0 & 0 < x < L \\ \infty & x \leq 0,\; x \geq L \end{cases}$$

벽 내부($x \leq 0$, $x \geq L$)에서 $\psi = 0$ (무한 퍼텐셜은 침투를 완전히 막는다).

### 2. 내부 방정식

$0 < x < L$ 에서 $V = 0$:

$$-\frac{\hbar^2}{2m}\frac{d^2\psi}{dx^2} = E\psi \implies \frac{d^2\psi}{dx^2} = -k^2\psi, \quad k = \sqrt{\frac{2mE}{\hbar^2}}.$$

$E > 0$ 이면 일반해:

$$\psi(x) = A\sin(kx) + B\cos(kx). \tag{1}$$

### 3. 경계조건 적용

**$\psi(0) = 0$**: (1) 에 대입 → $B = 0$.

$$\psi(x) = A\sin(kx). \tag{2}$$

**$\psi(L) = 0$**: $A\sin(kL) = 0$. $A \neq 0$ 이면:

$$\sin(kL) = 0 \implies kL = n\pi, \quad n = 1, 2, 3, \ldots \tag{3}$$

$n = 0$ 은 $\psi = 0$ (물리적이지 않음) 이므로 제외.

### 4. 이산 에너지: $E_n \propto n^2$

(3)에서 $k_n = n\pi/L$. 에너지:

$$\boxed{E_n = \frac{\hbar^2 k_n^2}{2m} = \frac{n^2\pi^2\hbar^2}{2mL^2}.} \tag{4}$$

- 에너지는 $n^2$ 에 비례한다.
- $n = 1$ 이 최솟값: $E_1 = \pi^2\hbar^2/(2mL^2) > 0$ — **영점 에너지**.
- 이산성은 경계조건 $kL = n\pi$ 에서 왔다. $\square$

### 5. 파동함수 정규화

$$\int_0^L |A|^2 \sin^2\!\left(\frac{n\pi x}{L}\right) dx = |A|^2 \frac{L}{2} = 1 \implies A = \sqrt{\frac{2}{L}}.$$

$$\psi_n(x) = \sqrt{\frac{2}{L}}\sin\!\left(\frac{n\pi x}{L}\right), \quad E_n = \frac{n^2\pi^2\hbar^2}{2mL^2}. \tag{5}$$

$\square$

### 6. 영점 에너지의 기원

불확정성 원리에서 하한을 설정할 수 있다:

$$\Delta x \leq L \implies \Delta p \geq \frac{\hbar}{2\Delta x} \geq \frac{\hbar}{2L}.$$

운동 에너지의 하한:

$$E \geq \frac{(\Delta p)^2}{2m} \geq \frac{\hbar^2}{8mL^2}.$$

수치적으로 $\pi^2/8 \approx 1.23$ 이므로 $E_1 = \pi^2\hbar^2/(2mL^2)$ 은 불확정성 하한보다 약간 크다. 영점 에너지는 **갇힌 입자의 위치 불확정성에서 운동량 불확정성이 강제되기 때문**에 존재한다. $\square$

### 7. 유한 사각 우물: 속박 상태

$$V(x) = \begin{cases} 0 & |x| < a \\ V_0 & |x| > a \end{cases} \quad (V_0 > 0)$$

$0 < E < V_0$ 인 속박 상태: 내부 $\psi \sim \sin/\cos(kx)$, 외부 $\psi \sim e^{-\kappa x}$ ($\kappa = \sqrt{2m(V_0-E)/\hbar^2}$).

**짝함수 (even)** 연속 조건: $x = a$ 에서 $\psi$ 와 $\psi'$ 의 연속:

$$k\tan(ka) = \kappa. \tag{6}$$

**홀함수 (odd)** 연속 조건:

$$-k\cot(ka) = \kappa. \tag{7}$$

초월 방정식 (6), (7)을 그래프로 풀면 유한 개의 해 — **유한 개의 속박 상태** — 가 존재한다. $V_0 \to \infty$ 에서 무한 우물로 수렴한다. $\square$

**속박 상태 개수의 하한**: $V_0$ 가 아무리 작아도 최소 하나의 속박 상태가 항상 존재한다 (1D 대칭 우물의 정리). $\square$

---

## 🧪 실험·관측 증거

| 계 | 예측 | 관측 |
|----|------|------|
| CdSe 양자점 $d = 2\,\text{nm}$ | $E_1 \propto 1/L^2$ → $\lambda \approx 500\,\text{nm}$ | 형광 파장 $480\text{–}530\,\text{nm}$, $L$ 변화에 $\propto L^2$ |
| GaAs 양자우물 $L = 10\,\text{nm}$ | $E_1 \approx 56\,\text{meV}$, $E_2 \approx 224\,\text{meV}$ | 광흡수 피크 정확히 일치 |
| 핵 준위 (탄소-12) | 이산 감마선 에너지 | $4.44\,\text{MeV}$ 전이 측정 |
| STM 양자 우리(corral) | $Fe$ 원자 56개로 만든 우리의 전자 정상파 이미지 | $E_n$ 이산성을 직접 이미징 |

---

## 🔬 경계

- **$1$D 무한 우물의 한계**: 실제 우물은 유한 깊이를 가지며 파동함수가 벽 밖으로 스며든다 (터널링). 유효 상자 크기 $L_\text{eff} > L$ 이 되어 에너지가 낮아진다.
- **$3$D 우물**: 3차원에서는 $E_{n_x, n_y, n_z} = (n_x^2 + n_y^2 + n_z^2)\pi^2\hbar^2/(2mL^2)$ — 축퇴가 나타난다.
- **연속 극한**: $L \to \infty$ 에서 $\Delta E_n = E_{n+1} - E_n \propto n/L^2 \to 0$, 에너지는 연속이 된다 — 대응원리.
- **비정방 형태**: 비선형 퍼텐셜(예: 쿨롱)에서는 $E_n \propto n^2$ 이 성립하지 않는다. 수소 원자에서는 $E_n \propto -1/n^2$ (→ Ch5-06).

---

## 🧬 횡단 원리

- **파동-현의 유비**: 무한 우물의 $\psi_n = \sqrt{2/L}\sin(n\pi x/L)$ 은 현의 배음 $y_n = A\sin(n\pi x/L)\cos(n\omega_0 t)$ 와 완전히 같은 공간 구조를 가진다. **에너지 이산화 = 갇힌 파동의 정상파 조건** (→ L1 oscillations-waves).
- **대칭과 홀·짝**: $V(-x) = V(x)$ 인 대칭 우물에서 고유함수는 반드시 짝함수 또는 홀함수다. 이것은 반전 대칭 $\hat{P}$ 의 고유상태 조건이다 (→ Ch4-03).
- **변분 상한**: 어떤 시험 함수 $\phi$ 에 대해서도 $\langle\phi|\hat{H}|\phi\rangle \geq E_1$. 정규화된 $\sin^2(\pi x/L)$ 이 정확히 $E_1$ 을 준다 (→ Ch6-03).

---

## 🪜 창발

- **원자 구조**: 쿨롱 우물의 이산 에너지 준위가 원자 스펙트럼을 낳고, 전자 배치 + 파울리 원리가 주기율표를 만든다 (→ Ch5-06, emergent-matter).
- **반도체 띠 구조**: 주기 퍼텐셜 우물들의 배열에서 에너지 띠(band)와 띠틈(gap)이 창발한다. 반도체·금속·절연체의 구분이 이 이산 준위 구조에서 나온다 (→ emergent-quantum-matter).
- **핵합성**: 핵 우물의 이산 준위가 핵합성 공명 단면적을 결정하고, 우주의 원소 비율을 정한다 (→ astrophysics L4).

---

## 📐 예측·반증

| 예측 | 검증 방법 | 반증 기준 |
|------|----------|-----------|
| $E_n \propto n^2$ | 광흡수 피크의 $n$ 의존성 | 비 $n^2$ 비례 |
| $E_n \propto 1/L^2$ | $L$ 변화 시 에너지 측정 | 비 $L^{-2}$ 스케일링 |
| 영점 에너지 $E_1 > 0$ | 헬륨이 $0\,\text{K}$ 에서도 액체로 남음 (양자 압력) | 영점 에너지가 없으면 고체화 |
| 유한 우물의 속박 상태 개수 $\propto \sqrt{V_0}$ | 우물 깊이 변화에 따른 준위 수 계산 | 예측 개수와 불일치 |

### 실험 1 — 유한차분으로 $E_n \propto n^2$ 재현

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.linalg import eigh

# ── 유한차분 해밀토니안 ─────────────────────────────────────────────
def fdm_1d(V, x, hbar=1.0, m=1.0):
    """1D 슈뢰딩거 방정식의 유한차분 고유값"""
    N = len(x); dx = x[1] - x[0]
    diag = hbar**2 / (m * dx**2) + V
    off  = -hbar**2 / (2 * m * dx**2) * np.ones(N-1)
    H = np.diag(diag) + np.diag(off, 1) + np.diag(off, -1)
    E, psi = eigh(H)
    psi /= np.sqrt(np.sum(psi**2, axis=0) * dx)   # 정규화
    return E, psi

# ── 무한 우물: E_n ∝ n² 검증 ──────────────────────────────────────
L = 1.0; N_pts = 1000
x_inf = np.linspace(0, L, N_pts+2)[1:-1]  # 경계 제외
V_inf = np.zeros(N_pts)
E_inf, psi_inf = fdm_1d(V_inf, x_inf)

n_max = 8
n_arr  = np.arange(1, n_max+1)
E_num  = E_inf[:n_max]
E_ana  = n_arr**2 * np.pi**2 / 2          # ℏ=m=L=1

print("=== 무한 우물: E_n ∝ n² ===")
print(f"{'n':>3} {'수치':>10} {'n²π²/2':>10} {'비 E_n/E_1':>10} {'이론 n²':>8}")
for i, n in enumerate(n_arr):
    print(f"{n:>3} {E_num[i]:>10.4f} {E_ana[i]:>10.4f} "
          f"{E_num[i]/E_num[0]:>10.4f} {n**2:>8}")

# ── 유한 우물: 짝함수 초월방정식 수치 풀이 ────────────────────────
V0_values = [10.0, 20.0, 50.0, 100.0]
a = 0.5   # 반폭 (우물: -a < x < a)
x_fin = np.linspace(-3, 3, 2000)

fig, axes = plt.subplots(2, 2, figsize=(14, 10))

# 그림 1: E_n vs n (무한 우물)
ax = axes[0, 0]
ax.plot(n_arr, E_num, 'o', color='#6366f1', ms=8, label='수치 (유한차분)')
ax.plot(n_arr, E_ana, 'k--', lw=2, label='$n^2\\pi^2/2$ (해석)')
ax.set_xlabel('$n$'); ax.set_ylabel('$E_n$')
ax.set_title('무한 우물: $E_n$ vs $n$\n수치 = 해석 (오차 $<0.1\\%$)')
ax.legend(); ax.grid(True, alpha=0.3)

# 그림 2: E_n/E_1 비 (n² 스케일링)
ax = axes[0, 1]
ax.plot(n_arr, E_num/E_num[0], 'o', color='#10b981', ms=8, label='$E_n/E_1$ (수치)')
ax.plot(n_arr, n_arr**2, 'k--', lw=2, label='$n^2$ (이론)')
ax.set_xlabel('$n$'); ax.set_ylabel('$E_n / E_1$')
ax.set_title('$E_n/E_1 = n^2$ 확인\n경계조건이 이산성 강제')
ax.legend(); ax.grid(True, alpha=0.3)

# 그림 3: 파동함수 ψ₁~ψ₄
ax = axes[1, 0]
colors_psi = ['#6366f1','#10b981','#f59e0b','#ef4444']
for i in range(4):
    offset = E_num[i]
    ax.axhline(offset, color=colors_psi[i], ls='--', lw=1, alpha=0.4)
    ax.plot(x_inf, psi_inf[:, i]*0.25 + offset, color=colors_psi[i], lw=2,
            label=f'$n={i+1}$, $E={E_num[i]:.2f}$')
    ax.fill_between(x_inf, offset, psi_inf[:, i]*0.25 + offset,
                    alpha=0.12, color=colors_psi[i])
ax.set_xlabel('$x$'); ax.set_ylabel('$E + \\psi_n$')
ax.set_title('무한 우물 파동함수 $\\psi_n(x)$\n$\\psi_n(0)=\\psi_n(L)=0$ 경계조건')
ax.legend(fontsize=8); ax.grid(True, alpha=0.2)

# 그림 4: 유한 우물 V₀ 변화에 따른 속박 상태
ax = axes[1, 1]
for V0 in V0_values:
    V_fin = np.where(np.abs(x_fin) <= a, 0.0, V0)
    E_fin, _ = fdm_1d(V_fin, x_fin)
    bound = E_fin[E_fin < V0][:5]   # 속박 상태만
    n_b = len(bound)
    ax.scatter([V0]*n_b, bound, s=60, label=f'$V_0={V0}$, {n_b}개')

# 무한 우물 비교 (a → L/2 = 0.5, L=1)
ax.set_xlabel('$V_0$'); ax.set_ylabel('$E_n$')
ax.set_title('유한 우물: $V_0$ 증가 → 속박 상태 수 증가\n$V_0\\to\\infty$ 에서 무한 우물 준위 수렴')
ax.legend(fontsize=8); ax.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('wells_barriers.png', dpi=150, bbox_inches='tight')
plt.show()

# 영점 에너지 확인
print(f"\n영점 에너지 E₁ = {E_num[0]:.4f}")
print(f"불확정성 하한 ℏ²/(8mL²) = {1/(8*1**2):.4f}")
print(f"E₁ > 불확정성 하한: {E_num[0] > 1/8}")
```

### 실험 2 — 유한 우물 초월방정식의 그래픽 풀이

```python
import numpy as np
import matplotlib.pyplot as plt

# ── 유한 우물 초월방정식 (짝함수·홀함수) 그래픽 풀이 ───────────────
# 단위: ℏ=2m=1, 우물 반폭 a=1 → z₀ = a√(2mV₀)/ℏ

a = 1.0

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

for ax_idx, V0 in enumerate([5.0, 25.0]):
    ax = axes[ax_idx]
    z0 = a * np.sqrt(V0)    # ℏ=1, 2m=1
    z  = np.linspace(0.01, z0 - 0.01, 2000)

    # z = ka, κa = √(z₀²-z²)
    kappa_a = np.sqrt(np.maximum(z0**2 - z**2, 0))

    # 짝함수: z·tan(z) = κa
    even_lhs = z * np.tan(z)
    even_lhs[np.abs(np.cos(z)) < 0.05] = np.nan   # 불연속 제거

    # 홀함수: -z·cot(z) = κa
    odd_lhs  = -z / np.tan(z)
    odd_lhs[np.abs(np.sin(z)) < 0.05] = np.nan

    ax.plot(z, even_lhs, '#6366f1', lw=2, label='짝함수 $z\\tan z$')
    ax.plot(z, odd_lhs,  '#10b981', lw=2, label='홀함수 $-z\\cot z$')
    ax.plot(z, kappa_a,  'k--',     lw=2, label='$\\kappa a = \\sqrt{z_0^2-z^2}$')
    ax.set_ylim(0, min(z0+1, 20))
    ax.set_xlim(0, z0)
    ax.set_xlabel('$z = ka$')
    ax.set_title(f'유한 우물 초월방정식 ($V_0={V0}$, $z_0={z0:.1f}$)\n교점 = 속박 상태')
    ax.legend(fontsize=9); ax.grid(True, alpha=0.3)

    # 교점 찾기 (sign change)
    n_even = n_odd = 0
    for i in range(len(z)-1):
        if not (np.isfinite(even_lhs[i]) and np.isfinite(kappa_a[i])): continue
        if (even_lhs[i] - kappa_a[i]) * (even_lhs[i+1] - kappa_a[i+1]) < 0:
            n_even += 1
    for i in range(len(z)-1):
        if not (np.isfinite(odd_lhs[i]) and np.isfinite(kappa_a[i])): continue
        if (odd_lhs[i] - kappa_a[i]) * (odd_lhs[i+1] - kappa_a[i+1]) < 0:
            n_odd += 1
    print(f"V₀={V0}: 짝함수 속박 {n_even}개, 홀함수 속박 {n_odd}개, 총 {n_even+n_odd}개")

plt.tight_layout()
plt.savefig('finite_well_transcendental.png', dpi=150, bbox_inches='tight')
plt.show()
```

---

## 🤔 다음 질문

우물 안에 갇힌 입자를 유도했다. 그런데 고전적으로 **들어갈 수 없는** 영역 — 에너지가 퍼텐셜보다 낮은 장벽 — 을 파동함수가 뚫고 지나갈 수 있다. 이것이 **터널링**이다. 어떻게 가능한가?

→ **[5-4. 터널링](./04-tunneling.md)**

---

## 📝 연습문제

**문제 1 (기초)** 무한 우물 $[0, L]$ 에서 $\psi_n(x) = \sqrt{2/L}\sin(n\pi x/L)$ 을 이용해 $n = 1$ 상태에서 $\langle x\rangle$, $\langle x^2\rangle$, $\langle p\rangle$, $\langle p^2\rangle$ 을 구하고 $\Delta x \cdot \Delta p$ 를 계산하라. $\hbar/2$ 의 몇 배인가?

<details>
<summary>해설 보기</summary>

$$\langle x\rangle = \frac{L}{2}, \quad \langle x^2\rangle = \frac{L^2}{3} - \frac{L^2}{2\pi^2}, \quad \Rightarrow \Delta x = L\sqrt{\frac{1}{12} - \frac{1}{2\pi^2}}.$$

$$\langle p\rangle = 0, \quad \langle p^2\rangle = \frac{\pi^2\hbar^2}{L^2} = 2mE_1, \quad \Rightarrow \Delta p = \frac{\pi\hbar}{L}.$$

$$\Delta x\,\Delta p = \pi\hbar\sqrt{\frac{1}{12}-\frac{1}{2\pi^2}} \approx 0.568\,\hbar > \frac{\hbar}{2}. \quad \square$$

불확정성 하한 $\hbar/2$ 의 약 $1.14$ 배. 가우스가 등호를 달성하고 정사각 우물 바닥상태는 약간 크다.

</details>

---

**문제 2 (심화)** 유한 우물 ($|x| < a$, 깊이 $V_0$) 에서 짝함수 속박 상태 조건 $k\tan(ka) = \kappa$ ($k = \sqrt{2mE}/\hbar$, $\kappa = \sqrt{2m(V_0-E)}/\hbar$) 를 유도하라. 이 조건을 $z = ka$, $z_0 = a\sqrt{2mV_0}/\hbar$ 로 바꿔 쓰면?

<details>
<summary>해설 보기</summary>

내부($|x|<a$): $\psi_\text{in} = A\cos(kx)$ (짝함수). 외부($x>a$): $\psi_\text{out} = Be^{-\kappa x}$.

$x=a$ 에서 $\psi$ 와 $\psi'$ 의 연속:

$$A\cos(ka) = Be^{-\kappa a}, \quad -Ak\sin(ka) = -B\kappa e^{-\kappa a}.$$

나누면 $k\tan(ka) = \kappa$.

$z = ka$, $\kappa a = \sqrt{z_0^2 - z^2}$ 로 놓으면:

$$z\tan z = \sqrt{z_0^2 - z^2}. \quad \square$$

이 초월방정식을 $z \in (0, z_0)$ 에서 그래픽으로 풀면 유한 개의 짝함수 속박 상태가 나온다.

</details>

---

**문제 3 (논문 비평)** D. M. Eigler & E. K. Schweizer (1990, Nature)는 STM 탐침으로 $Fe$ 원자 35개를 $Cu$ 표면에 배치해 "IBM" 글자를 썼다. 이후 Crommie et al. (1993, Science)은 $Fe$ 원자로 "quantum corral" (양자 우리)을 만들어 표면 전자의 정상파를 직접 이미징했다. 양자 우리 실험이 무한 우물 이론과 어떻게 연결되는가? 실측 에너지 준위와 이론 예측은 얼마나 일치하는가?

<details>
<summary>해설 보기</summary>

양자 우리(quantum corral): $Fe$ 원자 48개를 반지름 $R = 7.13\,\text{nm}$ 의 원으로 배치 → 내부 전자 정상파 = **원통형 무한 우물**의 베셀 함수 $J_m(k_{mn}r)$ 해.

에너지 준위: $E_{mn} = \hbar^2 k_{mn}^2/(2m_\text{eff})$, $k_{mn} = j_{mn}/R$ ($j_{mn}$: 베셀 함수의 영점).

Crommie et al. 측정 결과: STM $dI/dV$ 지도에서 $J_0$ 패턴의 첫 번째 링을 확인. 에너지 준위 간격이 2D 원통 우물 이론과 $10\%$ 이내로 일치 (유효 질량 $m_\text{eff} \approx 0.38 m_e$ 를 넣으면 오차 $<5\%$).

이 실험은 양자 우물 이산 에너지 준위를 실공간에서 직접 시각화한 첫 사례다. $\square$

</details>

---

🧩 **Principle** — 경계조건 $\psi(0) = \psi(L) = 0$ 이 정상파만 허용해 $E_n = n^2\pi^2\hbar^2/(2mL^2)$ 의 이산 에너지를 강제한다.
🔬 **Boundary** — 유한 우물에서 파동함수가 벽 너머로 스며들고, $3$D·다입자계에서 이산성 구조가 바뀐다.
🪜 **Emergence** — 이산 준위가 원자 스펙트럼·주기율표·반도체 띠 구조·양자점 색의 씨앗이 된다.

---

<div align="center">

[◀ 이전: 정상상태와 에너지](./02-stationary-states-energy.md) · [🏠 README](../README.md) · [다음: 터널링 ▶](./04-tunneling.md)

</div>

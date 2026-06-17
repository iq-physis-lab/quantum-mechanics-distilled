# ⚛️ 7. 종합 — 왜 세계는 이산적인가

이 레포의 처음 질문이 여기서 완전한 답을 얻는다. "에너지는 양자화되어 있다"고 외우는 것과, 자유 입자의 연속 에너지가 *경계조건*에 의해 이산으로 끊기는 과정을, 불확정성이 측정 한계가 아니라 *교환자의 수학적 결과*임을, 고전이 *어떻게* 양자에서 창발하는지를, 그리고 측정 문제가 *왜* 미해결인지를 — 하나의 구조로 통합하는 것은 다르다.

---

## 🎯 핵심 질문

이 레포의 여정은 하나의 물음에서 시작했다: **왜 세계는 이산적인가?** 그 답은 네 개의 층위로 이루어진다.

1. **갇힌 파동의 경계조건**: 자유 입자는 연속 에너지 — 경계가 가두면 정상파만 허용 $\Rightarrow$ $E_n \propto n^2$
2. **교환자 대수의 구조**: $[\hat{x}, \hat{p}] = i\hbar$ $\Rightarrow$ $\Delta x\,\Delta p \geq \hbar/2$ — 상태가 이산적 관측값을 가져야 하는 이유
3. **대응원리의 방향**: 대칭·보존·최소작용이 양자에서 고전으로 이어지는 다리
4. **측정 문제의 경계**: 유도 가능한 것이 끝나고 해석의 선택이 시작되는 곳

이 네 층위가 Ch1부터 Ch7까지의 전체 구조다.

---

## 🌍 어디서 나타나나

이산성의 구조가 작동하는 장면의 전체 지도:

| 현상 | 이산성의 원인 | 레포 위치 |
|------|------------|---------|
| 원자 스펙트럼 | 수소 경계조건 $\Rightarrow$ $E_n = -13.6/n^2$ eV | Ch5-06, Ch7-03 |
| 주기율표 | $n, \ell, m, m_s$ + 파울리 배타 | Ch5-06 |
| 고체 에너지 띠 | 결정 격자의 경계조건 | Ch5-03 (확장) |
| 빛의 양자 (광자) | 전자기장 모드의 조화진동자 $\Rightarrow$ $E_n = n\hbar\omega$ | Ch5-05 (→ QFT) |
| 핵 스핀 | $SU(2)$ 대수 $\Rightarrow$ $m_s = \pm\hbar/2$ | Ch4-05 |
| 터널링 | 금지 영역의 지수 감쇠 | Ch5-04, Ch7-02 |
| 영점 에너지 | 불확정성 원리에서 강제 | Ch5-05, Ch7-04 |

---

## 🔍 직관의 함정

**최종 함정 — "이제 양자역학을 이해했다"**: 파인만의 말: "아무도 양자역학을 이해하지 못한다." 이것은 겸손의 표현이 아니라 정확한 진술이다. 우리가 유도하고 계산하고 예측할 수 있는 것 — 에너지 준위, 터널링 확률, 불확정성의 하한, 고전극한 — 과, 여전히 열린 질문 — 측정 문제, 보른 규칙의 기원, 파동함수의 실재론적 지위 — 의 경계를 정직하게 아는 것이 이 레포의 목표였다.

양자역학을 *이해*한다는 것은 이 경계를 알고, 유도 가능한 것은 유도하고, 해석의 선택은 물리적 결과가 같은 한 열어두는 것이다.

---

## ⚙️ 제1원리 유도 — 네 가지 핵심 구조의 통합

### 1. 경계조건 → 이산성

자유 입자 슈뢰딩거 방정식 ($V=0$):

$$-\frac{\hbar^2}{2m}\psi'' = E\psi \;\Rightarrow\; \psi = Ae^{ikx} + Be^{-ikx}, \quad k = \sqrt{2mE}/\hbar$$

경계조건 $\psi(0) = \psi(L) = 0$ 부과:

$$k_n = \frac{n\pi}{L}, \quad E_n = \frac{\hbar^2 k_n^2}{2m} = \frac{n^2\pi^2\hbar^2}{2mL^2}, \quad n = 1,2,3,\ldots$$

연속 에너지 $\to$ **이산 에너지**: 경계조건이 허용되는 $k$ 를 끊는다. 현의 배음과 구조적으로 동일. $\square$

### 2. 교환자 → 불확정성

$[\hat{x}, \hat{p}] = i\hbar$ (포아송 괄호 $\{x,p\}=1$ 의 양자 승격, $\{,\} \to \frac{1}{i\hbar}[,]$) 에서:

$$(\Delta x)^2(\Delta p)^2 \geq \left|\frac{\langle[\hat{x},\hat{p}]\rangle}{2}\right|^2 = \frac{\hbar^2}{4}$$

$$\boxed{\Delta x\,\Delta p \geq \frac{\hbar}{2}}$$

측정과 무관한 *상태의 성질* — 위치와 운동량을 동시에 확정하는 상태가 힐베르트 공간에 존재하지 않는다. $\square$

### 3. 에렌페스트 → 대응원리

$$\frac{d}{dt}\langle\hat{x}\rangle = \frac{\langle\hat{p}\rangle}{m}, \quad \frac{d}{dt}\langle\hat{p}\rangle = -\langle V'(\hat{x})\rangle$$

$\langle V'(\hat{x})\rangle \approx V'(\langle\hat{x}\rangle)$ (파속이 좁을 때, 또는 $V$ 가 이차 이하):

$$\ddot{\langle x\rangle} = -\frac{1}{m}V'(\langle x\rangle) \;\Rightarrow\; \text{뉴턴 방정식}$$

결맞은 상태에서 이 근사가 정확 → 양자에서 고전이 창발. $\hbar\to 0$ 에서 작용 $S \gg \hbar$ → 경로적분의 정류위상이 고전 경로 하나로 수렴. $\square$

### 4. 유니터리 vs 붕괴 → 미해결

$$i\hbar\partial_t|\psi\rangle = \hat{H}|\psi\rangle \;\Rightarrow\; |\psi(t)\rangle = e^{-i\hat{H}t/\hbar}|\psi(0)\rangle \quad (\text{유니터리·가역})$$

측정 후: $|\psi\rangle \to |a_k\rangle$ (확률 $|\langle a_k|\psi\rangle|^2$, 비가역)

두 규칙의 충돌 = **측정 문제** — 어디서, 어떻게, 왜 하나의 결과가 실현되는지. 결잃음이 거시 중첩의 불관찰을 설명하지만 개별 사건의 실현은 해석의 영역. $\square$

---

## 🧪 실험·관측 증거 — 이산성의 네 얼굴

### 실험 1 — 네 가지 이산성을 하나의 코드로 통합

```python
"""
종합 실험: 이산성의 네 얼굴을 하나의 그림으로
1. 무한우물: E_n ∝ n²     (경계조건)
2. 조화진동자: E_n = (n+½)ℏω (사다리 대수)
3. 수소: E_n ∝ -1/n²     (쿨롱 + 구면 경계)
4. 스핀-½: E = ±ℏω/2     (SU(2) 대수)
"""
import numpy as np
import matplotlib.pyplot as plt

hbar, m = 1.0, 1.0

# ─── 공통 유한차분 함수 ───
def solve_1d(V, x, hbar=1.0, m=1.0):
    N  = len(x); dx = x[1] - x[0]
    c  = hbar**2 / (2 * m * dx**2)
    H  = c * (np.diag(np.full(N, 2.0))
              + np.diag(np.full(N-1, -1.0), 1)
              + np.diag(np.full(N-1, -1.0), -1)) + np.diag(V)
    return np.linalg.eigh(H)

# ─── 1. 무한우물 ───
L = 1.0; N = 600
x_w = np.linspace(0, L, N + 2)[1:-1]
E_w, _ = solve_1d(np.zeros(N), x_w)
n_w = np.arange(1, 6)
E_w_exact = (n_w * np.pi)**2 * hbar**2 / (2 * m * L**2)

# ─── 2. 조화진동자 ───
omega = 1.0; N = 1000
x_o = np.linspace(-8, 8, N + 2)[1:-1]
E_o, _ = solve_1d(0.5 * m * omega**2 * x_o**2, x_o)
n_o = np.arange(0, 6)
E_o_exact = (n_o + 0.5) * hbar * omega

# ─── 3. 수소 (원자단위, ℓ=0) ───
N = 2000
r = np.linspace(1e-4, 60, N + 2)[1:-1]
V_h = -1.0 / r
E_h, _ = solve_1d(V_h, r)
E_h_bound = E_h[E_h < 0][:5]
n_h = np.arange(1, 6)
E_h_exact = -1.0 / (2 * n_h**2)

# ─── 4. 스핀-½ (파울리 행렬, B 필드) ───
omega_L = 1.0   # 라모어 주파수
Sz = 0.5 * hbar * np.array([[1, 0], [0, -1]])
H_spin = -omega_L * Sz
E_spin = np.linalg.eigvalsh(H_spin)

# ─── 비교 출력 ───
print("═" * 70)
print("이산성의 네 얼굴 — 유한차분 고유값 vs 해석해")
print("═" * 70)

print("\n1. 무한우물 E_n ∝ n²")
for n, Ee, En in zip(n_w, E_w_exact, E_w[:5]):
    print(f"   n={n}: 해석={Ee:.4f}  수치={En:.4f}  비율 n²={n**2}")

print("\n2. 조화진동자 E_n = (n+½)ℏω")
for n, Ee, En in zip(n_o, E_o_exact, E_o[:6]):
    print(f"   n={n}: 해석={Ee:.4f}  수치={En:.4f}")

print("\n3. 수소 E_n = -1/(2n²) Ha")
for n, Ee, En in zip(n_h, E_h_exact, E_h_bound):
    print(f"   n={n}: 해석={Ee:.5f}  수치={En:.5f}  비율={En/E_h_bound[0]:.3f} (이론:{1/n**2:.3f})")

print("\n4. 스핀-½ 준위")
for i, E in enumerate(E_spin):
    label = "↑ (m_s=+½)" if E > 0 else "↓ (m_s=-½)"
    print(f"   E_{i} = {E:.4f} ({label})")

# ─── 시각화: 이산성의 비교 ───
fig = plt.figure(figsize=(15, 10))

# 에너지 준위 다이어그램
panels = [
    ("무한우물 $E_n \\propto n^2$",
     np.arange(1, 6), E_w[:5], "$n$"),
    ("조화진동자 $E_n = (n+\\frac{1}{2})\\hbar\\omega$",
     np.arange(0, 6), E_o[:6], "$n$"),
    ("수소 $E_n = -\\frac{1}{2n^2}$ Ha",
     np.arange(1, 6), E_h_bound[:5], "$n$"),
]

colors_panels = ["royalblue", "seagreen", "tomato"]

for idx, (title, n_arr, E_arr, xlabel) in enumerate(panels):
    ax = fig.add_subplot(2, 3, idx + 1)
    for i, (n, E) in enumerate(zip(n_arr, E_arr)):
        ax.hlines(E, n - 0.4, n + 0.4, lw=3, color=colors_panels[idx])
        ax.text(n + 0.5, E, f"  {E:.3f}", va="center", fontsize=9)
    ax.set_xticks(n_arr)
    ax.set_xlabel(xlabel, fontsize=12)
    ax.set_ylabel("$E$", fontsize=12)
    ax.set_title(title, fontsize=11)

# 스핀 준위
ax4 = fig.add_subplot(2, 3, 4)
for i, (E, lbl) in enumerate(zip(E_spin, ["$m_s = -\\frac{1}{2}$", "$m_s = +\\frac{1}{2}$"])):
    ax4.hlines(E, 0.6, 1.4, lw=4, color="purple")
    ax4.text(1.5, E, f"  {lbl}, $E={E:.2f}$", va="center", fontsize=10)
ax4.set_xlim(0, 3); ax4.set_ylim(-1, 1)
ax4.set_title("스핀-$\\frac{1}{2}$ $E = \\pm\\frac{1}{2}\\hbar\\omega_L$", fontsize=11)
ax4.set_ylabel("$E$", fontsize=12)
ax4.set_xticks([])

# 이산성의 공통 구조
ax5 = fig.add_subplot(2, 3, 5)
n_ratio = np.arange(1, 7)
ax5.plot(n_ratio, n_ratio**2,  "o-", lw=2, label="$n^2$ (우물)")
ax5.plot(n_ratio, n_ratio - 0.5, "s-", lw=2, label="$n-\\frac{1}{2}$ (진동자, ×10)")
ax5.plot(n_ratio, 1/n_ratio**2, "^-", lw=2, label="$1/n^2$ (수소, 절댓값)")
ax5.set_xlabel("$n$", fontsize=12); ax5.set_ylabel("규격화 에너지", fontsize=11)
ax5.set_title("이산 스펙트럼의 패턴 비교", fontsize=11)
ax5.legend(fontsize=9)

# 이산성의 기원 도식
ax6 = fig.add_subplot(2, 3, 6)
ax6.axis("off")
text = (
    "이산성의 기원\n\n"
    "경계조건 → 정상파 조건\n"
    "  현: $L = n\\lambda/2$\n"
    "  우물: $\\psi(0)=\\psi(L)=0$\n\n"
    "대수 구조 → 사다리 닫힘\n"
    "  $[\\hat{a},\\hat{a}^\\dagger]=1 \\Rightarrow E_n$\n"
    "  $[\\hat{L}_i,\\hat{L}_j]=i\\hbar\\epsilon_{ijk}\\hat{L}_k \\Rightarrow \\ell,m$\n\n"
    "불확정성 → 영점 에너지\n"
    "  $\\Delta x\\Delta p\\geq\\hbar/2$\n"
    "  $\\Rightarrow$ $E_0 = \\hbar\\omega/2 \\neq 0$"
)
ax6.text(0.05, 0.95, text, transform=ax6.transAxes,
         fontsize=10, verticalalignment="top",
         bbox=dict(boxstyle="round", facecolor="lavender", alpha=0.5))

plt.suptitle("왜 세계는 이산적인가 — 네 얼굴의 종합", fontsize=14, y=1.01)
plt.tight_layout()
plt.savefig("synthesis_discreteness.png", dpi=150, bbox_inches="tight")
plt.show()
print("✓ 저장: synthesis_discreteness.png")
```

---

### 실험 2 — L3 전체 구조의 수치 회고

```python
"""
실험 2: L3 레포의 핵심 수치 결과 재현 요약
각 챕터의 핵심 결과를 한 화면에
"""
import numpy as np
import matplotlib.pyplot as plt

hbar = 1.0

# ─── Ch4: 불확정성 ΔxΔp = ℏ/2 (가우스) ───
Nx = 2048; L = 50.0
x  = np.linspace(-L/2, L/2, Nx, endpoint=False)
dx = x[1] - x[0]
k  = 2 * np.pi * np.fft.fftfreq(Nx, d=dx)

sigmas   = np.logspace(-1, 1.5, 15)
DxDp_vals = []
for sigma in sigmas:
    psi = np.exp(-x**2 / (4 * sigma**2))
    psi /= np.sqrt(np.trapz(np.abs(psi)**2, x))
    rho = np.abs(psi)**2; rho /= np.trapz(rho, x)
    xm  = np.trapz(x * rho, x)
    x2m = np.trapz(x**2 * rho, x)
    Dx  = np.sqrt(x2m - xm**2)

    psi_k = np.fft.fft(psi) * dx / np.sqrt(2 * np.pi)
    rho_k = np.abs(psi_k)**2
    k_s   = np.fft.fftshift(k)
    rk_s  = np.fft.fftshift(rho_k); rk_s /= np.trapz(rk_s, k_s)
    km    = np.trapz(k_s * rk_s, k_s)
    k2m   = np.trapz(k_s**2 * rk_s, k_s)
    Dp    = hbar * np.sqrt(k2m - km**2)
    DxDp_vals.append(Dx * Dp)

# ─── Ch7-01: E_n / E_1 = n² ───
m = 1.0; N_w = 600
x_w = np.linspace(0, 1.0, N_w + 2)[1:-1]
dx_w = x_w[1] - x_w[0]
c_w  = hbar**2 / (2 * m * dx_w**2)
H_w  = c_w * (np.diag(np.full(N_w, 2.0))
               + np.diag(np.full(N_w - 1, -1.0), 1)
               + np.diag(np.full(N_w - 1, -1.0), -1))
E_w  = np.linalg.eigh(H_w)[0]

# ─── Ch7-03: 수소 E_n ∝ -1/n² ───
N_h = 2000
r   = np.linspace(1e-4, 60, N_h + 2)[1:-1]
dx_h = r[1] - r[0]
c_h  = hbar**2 / (2 * m * dx_h**2)
H_h  = (c_h * (np.diag(np.full(N_h, 2.0))
               + np.diag(np.full(N_h - 1, -1.0), 1)
               + np.diag(np.full(N_h - 1, -1.0), -1))
        + np.diag(-1.0 / r))
E_h  = np.linalg.eigh(H_h)[0]
E_h  = E_h[E_h < 0][:5]

# ─── 시각화 ───
fig, axes = plt.subplots(1, 3, figsize=(15, 5))

ax = axes[0]
ax.semilogx(sigmas, DxDp_vals, "D-", lw=2.5, color="indigo")
ax.axhline(hbar/2, ls="--", color="red", lw=2, label=f"$\\hbar/2={hbar/2}$")
ax.set_xlabel("$\\sigma$", fontsize=13)
ax.set_ylabel("$\\Delta x \\cdot \\Delta p$", fontsize=13)
ax.set_title("Ch4: $\\Delta x\\Delta p \\geq \\hbar/2$\n가우스 등호", fontsize=12)
ax.legend(fontsize=11); ax.set_ylim(0, 2)

ax = axes[1]
n_arr     = np.arange(1, 6)
ratio_num = E_w[:5] / E_w[0]
ratio_th  = n_arr**2
ax.plot(n_arr, ratio_th,  "o--", lw=2, label="$n^2$ (해석)", color="royalblue")
ax.plot(n_arr, ratio_num, "s-",  lw=2, label="수치 $E_n/E_1$", color="tomato")
ax.set_xlabel("$n$", fontsize=13); ax.set_ylabel("$E_n/E_1$", fontsize=13)
ax.set_title("Ch7-01: 무한우물\n$E_n/E_1 = n^2$", fontsize=12)
ax.legend(fontsize=10)

ax = axes[2]
n_h_arr  = np.arange(1, 6)
E_h_th   = -1.0 / (2 * n_h_arr**2)
ax.plot(n_h_arr, E_h_th,   "o--", lw=2, label="$-1/(2n^2)$ Ha (해석)")
ax.plot(n_h_arr, E_h[:5],  "s-",  lw=2, label="수치 고유값")
ax.set_xlabel("$n$", fontsize=13); ax.set_ylabel("$E_n$ (Ha)", fontsize=13)
ax.set_title("Ch7-03: 수소\n$E_n \\propto -1/n^2$", fontsize=12)
ax.legend(fontsize=10)

plt.suptitle("Quantum Mechanics Distilled — 핵심 수치 결과 종합", fontsize=14)
plt.tight_layout()
plt.savefig("synthesis_numerical_summary.png", dpi=150)
plt.show()

print("최종 수치 요약:")
print(f"  가우스 ΔxΔp = {np.mean(DxDp_vals):.5f}  (ℏ/2 = {hbar/2:.5f})")
print(f"  무한우물 E_n/E_1 = {np.round(ratio_num, 3)}")
print(f"  수소 E_n (수치) = {np.round(E_h[:5], 5)}")
print(f"  수소 E_n (해석) = {np.round(E_h_th, 5)}")
print("✓ 저장: synthesis_numerical_summary.png")
```

---

## 🔬 경계

이 레포가 정직하게 표시하는 세 종류의 경계:

**1. 물리적 경계 (양자역학의 적용 한계)**:
- 상대론적 영역 ($E \gtrsim mc^2$): 디랙 방정식 필요
- 다체 상호작용: 하트리-폭, DFT, 상관 방법
- 중력과의 결합: 양자중력 — 미완성

**2. 방법의 경계 (유한차분의 한계)**:
- 높은 고유값: 격자 인공물
- 고차원 계: 지수 규모 성장
- 비국소 포텐셜: 추가 처리 필요

**3. 해석의 경계 (물리 vs 철학)**:
- 측정 문제: 결잃음이 완화하지만 해결하지 못함
- 보른 규칙의 기원: 공준인가 유도되는가
- 파동함수의 실재론적 지위: 온톨로지인가 인식론인가

---

## 🧬 횡단 원리 — L3 전체의 구조적 반복

이 레포에서 반복된 하나의 패턴이 있다: **대칭이 구조를 강제하고, 경계가 이산성을 만들고, 근사가 더 풍부한 물리를 연다.**

| 챕터 | 패턴 | 결과 |
|------|------|------|
| Ch1: 왜 양자인가 | 고전의 실패 → 양자의 필요 | $E = h\nu$, 물질파 |
| Ch2: 상태와 중첩 | 힐베르트 공간의 선형성 | 간섭, 측정 전 무규정 |
| Ch3: 측정과 확률 | 보른 규칙의 공준 | $P = |\langle a|\psi\rangle|^2$ |
| Ch4: 불확정성과 대칭 | 교환자 → 불확정성, 대칭 → 보존 | $\Delta x\Delta p \geq \hbar/2$, $[\hat{L}_i,\hat{L}_j]=i\hbar\epsilon_{ijk}\hat{L}_k$ |
| Ch5: 슈뢰딩거 풀이 | 경계조건 → 이산성 | $E_n \propto n^2$, $E_n = -13.6/n^2$ |
| Ch6: 동역학·근사 | 근사가 더 넓은 물리 | 섭동·WKB·경로적분 |
| Ch7: 종합·계산 | 수치가 유도를 검증 | 이 문서 |

이 패턴이 L4·L6으로도 반복된다:
- **QFT**: 장 = 조화진동자의 모음 → 입자가 창발 (Ch5-05의 확장)
- **표준모형**: 대칭 $SU(3) \times SU(2) \times U(1)$ → 상호작용이 강제 (Ch4-03의 확장)
- **일반상대론 + 양자**: 경로적분이 시공간 기하에 적용 → 양자중력의 미래

---

## 🪜 창발 — L3에서 시작하는 화살표

```
Quantum Mechanics Distilled (L3 이 레포)
│
├── entanglement-measurement-distilled (L3 시너지)
│     얽힘·결잃음·벨 부등식·측정 문제의 본격 전개
│     ← Ch3-05, Ch7-06 의 측정 문제 씨앗
│
├── quantum-field-theory-distilled (L3 시너지)
│     장 = 조화진동자 모드의 모음 → 입자 창발
│     ← Ch5-05 사다리 연산자, Ch6-05 경로적분
│
├── quantum-information-distilled (L3 시너지)
│     큐비트 = |0⟩,|1⟩ 중첩 · 측정 = 정보 추출
│     ← Ch2-04 브라켓, Ch3-01 보른 규칙
│
├── emergent-quantum-matter-distilled (L3 시너지)
│     다체 양자 → 초전도·자성·위상 물질
│     ← Ch5-06 수소·파울리 배타
│
├── astrophysics-distilled (L4)
│     축퇴압 → 백색왜성·중성자별 안정성
│     ← Ch5-05 영점 에너지, Ch5-06 양자통계
│
├── cosmology-distilled (L4)
│     인플레이션 양자 요동 → 우주 구조
│     ← Ch6-05 경로적분
│
└── least-action-everywhere (L6)
      경로적분이 모든 물리법칙을 통일하는 관점
      ← Ch6-05 경로적분 정류위상
```

---

## 📐 예측·반증 — L3의 반증 가능한 예측 목록

이 레포에서 유도하고 수치로 검증한, 반증 가능한 예측들:

| 예측 | 정확도 | 실험 검증 |
|------|-------|---------|
| $E_n \propto n^2$ (무한우물) | 이산성 자체 | 양자점 PL 스펙트럼 |
| $E_n = (n+\tfrac{1}{2})\hbar\omega$ (조화진동자) | 등간격 | 분자 IR 스펙트럼 |
| $E_n = -13.6/n^2$ eV (수소) | 1 ppm 이내 | 수소 리드버그 스펙트럼 |
| $\Delta x\,\Delta p \geq \hbar/2$ | 등호 달성 가능 | 압착 광자 실험 |
| $T_{\rm WKB} \sim e^{-2\kappa d}$ (터널링) | 두꺼운 장벽 | 알파붕괴 수명, STM |
| 에렌페스트: $\langle x\rangle_t = A\cos\omega t$ | 조화진동자에서 정확 | 결맞은 광자 |
| 결잃음 시간 $\tau_D$ (거시계) | 수치 추정 | $\rm C_{70}$ 간섭 실험 |

---

## 🤔 다음 질문 — 이 레포 이후

이 레포는 **"왜 세계는 이산적인가"** 라는 질문에 네 층위의 답을 제시했다. 그러나 새로운 질문들이 열렸다:

- **얽힘과 비국소성**: 두 입자가 공간적으로 분리되어도 측정이 즉시 상관될 수 있는가? 벨 부등식은 왜, 그리고 어떻게 위반되는가? $\to$ **entanglement-measurement-distilled**

- **장의 양자화**: 조화진동자가 어떻게 광자·포논·마그논·힉스의 씨앗이 되는가? $\to$ **quantum-field-theory-distilled**

- **정보로서의 양자**: 큐비트가 어떻게 계산을 병렬화하고, 양자 암호가 왜 정보 이론적으로 안전한가? $\to$ **quantum-information-distilled**

- **다체의 창발**: 동일 입자 다체 계에서 어떻게 초전도체·자석·위상 부도체가 창발하는가? $\to$ **emergent-quantum-matter-distilled**

- **측정 문제의 본론**: 결잃음 너머에서 붕괴는 물리인가 정보인가? $\to$ **entanglement-measurement-distilled**

---

## 📝 연습문제

**문제 1 (기초)** — 다음 세 계의 바닥상태 에너지를 같은 공식 틀($E_0 = \hbar^2/(2mL^2) \times C$)로 표현하라: (1) 무한우물($L=1$ nm, $m=m_e$), (2) 조화진동자($\omega = 10^{13}$ rad/s, $m=m_e$), (3) 수소 원자. 각 $C$ 는 무엇이고, 단위는?

<details>
<summary>해설 펼치기</summary>

(1) 무한우물: $E_1 = \pi^2\hbar^2/(2m_e L^2)$. $C = \pi^2$, $L = 1$ nm → $E_1 \approx 0.38$ eV.

(2) 조화진동자: $E_0 = \hbar\omega/2$. $L_{\rm osc} = \sqrt{\hbar/m_e\omega}$ (특성 길이) 로 쓰면 $E_0 = \hbar^2/(2m_e L_{\rm osc}^2)$. $C = 1$, $\omega = 10^{13}$ rad/s → $E_0 \approx 3.3$ meV.

(3) 수소: $E_1 = -m_e e^4/(2\hbar^2) = -\hbar^2/(2m_e a_0^2)$. $C = -1$, $L = a_0 = 0.053$ nm → $E_1 = -13.6$ eV. 음수인 이유: 퍼텐셜 에너지가 운동에너지를 압도.

</details>

**문제 2 (심화)** — 이 레포에서 유도한 네 가지 핵심 공식 — (1) $\Delta x\Delta p \geq \hbar/2$, (2) $E_n \propto n^2$, (3) $d\langle\hat{x}\rangle/dt = \langle\hat{p}\rangle/m$, (4) $\alpha|0\rangle|A_0\rangle + \beta|1\rangle|A_1\rangle$ — 이 각각 어떤 단일 수학 구조에서 나오는지 추적하라. (교환자, 경계조건, 연산자 방정식, 텐서 곱 힐베르트 공간)

<details>
<summary>해설 펼치기</summary>

(1) $\Delta x\Delta p \geq \hbar/2$ ← $[\hat{x},\hat{p}]=i\hbar$ (교환자 대수) + 코시-슈바르츠

(2) $E_n \propto n^2$ ← $\psi(0)=\psi(L)=0$ (경계조건) → $k = n\pi/L$ → $E \propto k^2$

(3) $d\langle\hat{x}\rangle/dt = \langle\hat{p}\rangle/m$ ← $\frac{d}{dt}\langle\hat{O}\rangle = \frac{1}{i\hbar}\langle[\hat{O},\hat{H}]\rangle$ (연산자 기댓값 방정식)

(4) $\alpha|0\rangle|A_0\rangle + \beta|1\rangle|A_1\rangle$ ← $\mathcal{H}_S \otimes \mathcal{H}_A$ (텐서 곱 힐베르트 공간) + 유니터리 발전

네 구조 모두 힐베르트 공간의 선형 대수에 뿌리를 둔다. 선형성 → 중첩, 에르미트 연산자 → 실수 고유값, 유니터리 → 확률 보존 — 이 세 기둥이 양자역학의 수학적 뼈대.

</details>

**문제 3 (논문 비평)** — "Quantum Mechanics Is Complete" (코펜하겐)와 "There Are Hidden Variables" (드브로이-봄)와 "All Outcomes Are Real" (에버렛)이라는 세 주장을 현재 실험적 증거의 관점에서 평가하라. 세 해석이 공통으로 예측하는 것과 서로 다르게 예측하는 것은?

<details>
<summary>해설 펼치기</summary>

**공통 예측**: 세 해석 모두 이중슬릿 간섭, 수소 스펙트럼, 불확정성 원리, 벨 부등식 위반을 동일하게 예측한다. 이것이 현재까지 수행된 모든 실험이 세 해석을 구별하지 못하는 이유다.

**차이**: GRW/CSL (자발 붕괴)는 표준 양자역학과 다른 예측을 한다 — 거시 중첩의 붕괴율. 이론적으로 측정 가능하지만 현재 실험의 정밀도가 부족. 드브로이-봄은 측정 맥락에 따른 숨은 변수 분포를 예측하지만 표준 QM과 같은 통계를 준다. 에버렛은 "분기"를 직접 관찰할 수 없어 반증 불가능에 가깝다.

**결론**: 세 해석의 물리적 구별은 *현재 실험으로는 불가능*하다. 이것이 측정 문제가 물리 문제이자 철학 문제인 이유다. Leggett-Garg 부등식, 위그너의 친구 실험 등이 일부 구별을 시도하고 있다.

</details>

---

## 🤔 다음 질문 (최종)

이 레포는 여기서 끝나지만 물리학은 끝나지 않는다. "왜 세계는 이산적인가"의 답 — 갇힌 파동의 경계조건 — 은 다음 질문을 낳는다: **왜 입자가 갇히는가? 그 갇힘의 구조는 어디서 오는가?** 원자핵의 강한 핵력(→ 표준모형), 결정 격자의 화학 결합(→ 창발 물질), 우주의 경계조건(→ 우주론) — 이산성의 기원을 추적하는 여정은 계속된다.

**모든 물리학은 결국 하나의 물음으로 수렴한다: 왜 이 법칙들인가?**

---

🧩 **Principle** — 세계의 이산성은 경계조건이 파동에 부과하는 정상파 조건에서 오고, 불확정성은 교환자 대수에서 오며, 고전은 기댓값의 방정식으로 창발하고, 측정 문제는 유니터리와 붕괴의 충돌로 미해결이다.

🔬 **Boundary** — 유도 가능한 것(에너지 준위·불확정성·대응원리)의 경계에서 해석의 선택(측정 문제·보른 규칙의 기원)이 시작되며, 이 경계를 정직하게 아는 것이 이 레포의 목표였다.

🪜 **Emergence** — 조화진동자 사다리가 QFT 의 생성·소멸 연산자로, 교환자 대수가 표준모형의 대칭으로, 경로적분이 모든 물리법칙의 통일 언어(least-action-everywhere)로 이어진다.

---

<div align="center">

[◀ 이전: 해석의 문턱](./06-interpretation-threshold.md) · [🏠 README](../README.md)

</div>

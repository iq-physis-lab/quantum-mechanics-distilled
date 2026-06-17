# ⚛️ 5-2. 정상상태와 에너지

**시간을 분리하면 공간만 남는다.** 퍼텐셜이 시간에 무관할 때 슈뢰딩거 방정식은 변수 분리를 허용하고, 에너지 고유상태 — 정상상태 — 가 등장한다. 정상상태는 확률밀도가 시간에 무관한 특별한 해다. 그리고 일반해는 이 정상상태들의 중첩이다. 이 구조 전체를 유도로 확보한다.

---

## 🎯 핵심 질문

1. 시간 독립 해밀토니안 $\hat{H}$ 가 있을 때, 슈뢰딩거 방정식은 어떻게 분리되는가?
2. 에너지 고유상태 $\hat{H}\psi_n = E_n\psi_n$ 이 왜 **정상상태**인가 — $|\psi_n(x,t)|^2$ 가 왜 시간에 무관한가?
3. 일반 상태는 어떻게 정상상태들의 중첩으로 표현되며, 시간 발전은 어떻게 기술되는가?
4. 에너지 불확정성이 $\Delta E = 0$ 인 상태가 정상상태임을 어떻게 확인하는가?

---

## 🌍 어디서 나타나나

- **원자 스펙트럼**: 수소 원자의 $1s, 2s, 2p, \ldots$ 상태가 정상상태다. 전이는 두 정상상태 사이의 에너지 차를 광자로 방출한다.
- **레이저 준위**: $3$-준위·$4$-준위 레이저는 에너지 고유상태 사이의 전이를 이용한다.
- **반도체 양자점**: 나노미터 크기의 우물에 갇힌 전자가 이산 에너지 정상상태를 점유해 특정 색의 빛을 낸다.
- **핵 에너지 준위**: 핵 스펙트럼의 감마선 전이도 핵 해밀토니안의 정상상태 사이의 도약이다.

---

## 🔍 직관의 함정

**함정 1 — "정상상태는 멈춰 있는 상태다"**
정상상태의 파동함수는 $\Psi_n(x,t) = \psi_n(x) e^{-iE_n t/\hbar}$ 로 시간 의존 위상 $e^{-iE_n t/\hbar}$ 를 포함한다. 상태 자체는 진동한다. "멈춘다"는 것은 **확률밀도** $|\Psi_n|^2 = |\psi_n|^2$ 가 시간에 무관하다는 것이지, 파동함수가 정지했다는 뜻이 아니다.

**함정 2 — "에너지가 이산인 것은 양자역학의 공리다"**
이산성은 경계조건에서 온다. 자유 입자(무한 공간)의 에너지는 연속이다. 공간에 가두는 순간 — 벽이 있거나 퍼텐셜이 유한한 순간 — 정상파 조건이 이산 에너지를 강제한다. 이것은 현악기의 배음 구조와 같은 원리다 (→ Ch5-03).

**함정 3 — "중첩은 에너지가 불확정이라 물리적이지 않다"**
중첩 상태는 에너지가 확정되지 않지만 완전히 물리적이다. 측정하면 확률 $|c_n|^2$ 로 $E_n$ 이 나오고, 반복 측정의 분산이 $\Delta E > 0$ 이다. 에너지가 확정된 상태(정상상태)는 오히려 특수한 경우다.

---

## ⚙️ 제1원리 유도

### 1. 변수 분리

$\hat{H}$ 가 시간에 무관하면 $\Psi(x,t) = \psi(x) T(t)$ 로 놓자. 슈뢰딩거 방정식:

$$i\hbar \frac{\partial \Psi}{\partial t} = \hat{H}\Psi \implies i\hbar\,\psi(x)\,\dot{T}(t) = T(t)\,\hat{H}\psi(x).$$

양변을 $\psi(x)T(t)$ 로 나누면:

$$\underbrace{i\hbar\frac{\dot{T}}{T}}_{\text{우변: 시간만}} = \underbrace{\frac{\hat{H}\psi}{\psi}}_{\text{좌변: 공간만}} = E \quad (\text{분리 상수}).$$

### 2. 시간 방정식

$$i\hbar\dot{T} = ET \implies T(t) = e^{-iEt/\hbar}. \tag{T}$$

### 3. 시간 독립 슈뢰딩거 방정식 (TISE)

$$\hat{H}\psi = E\psi. \tag{TISE}$$

이것은 에르미트 연산자 $\hat{H}$ 의 고유값 방정식이다. 고유값 $E_n$, 고유함수 $\psi_n(x)$ 는 퍼텐셜 $V(x)$ 와 경계조건에 의해 결정된다.

### 4. 정상상태의 성질

$$\Psi_n(x,t) = \psi_n(x)\,e^{-iE_nt/\hbar}. \tag{SS}$$

**확률밀도의 시간 독립성**:

$$|\Psi_n(x,t)|^2 = |\psi_n(x)|^2 \left|e^{-iE_nt/\hbar}\right|^2 = |\psi_n(x)|^2. \quad \square$$

위상 $e^{-iE_nt/\hbar}$ 는 절댓값이 $1$ 이므로 확률밀도에 영향을 주지 않는다.

**에너지 불확정성 $\Delta E = 0$**:

$$\langle E \rangle = \langle\Psi_n|\hat{H}|\Psi_n\rangle = E_n\langle\Psi_n|\Psi_n\rangle = E_n,$$

$$\langle E^2\rangle = E_n^2 \implies \Delta E = \sqrt{\langle E^2\rangle - \langle E\rangle^2} = 0. \quad \square$$

정상상태에서는 에너지가 완전히 확정된다.

**기댓값의 시간 독립성**: 임의의 시간 독립 연산자 $\hat{A}$ 에 대해

$$\langle\hat{A}\rangle(t) = \langle\Psi_n|\hat{A}|\Psi_n\rangle = \langle\psi_n|\hat{A}|\psi_n\rangle \cdot \underbrace{e^{+iE_nt/\hbar}e^{-iE_nt/\hbar}}_{=1} = \text{상수}. \quad \square$$

### 5. 직교규격화와 완전성

$\hat{H}$ 는 에르미트이므로 고유함수들은 직교규격화된다:

$$\langle\psi_m|\psi_n\rangle = \int \psi_m^*(x)\psi_n(x)\,dx = \delta_{mn}. \tag{ortho}$$

완전성:

$$\sum_n |\psi_n\rangle\langle\psi_n| = \mathbb{1}. \tag{completeness}$$

### 6. 일반해 = 중첩

임의의 초기 상태 $\Psi(x,0) = \Phi(x)$ 는 정상상태들로 전개된다:

$$\Phi(x) = \sum_n c_n\,\psi_n(x), \qquad c_n = \langle\psi_n|\Phi\rangle = \int \psi_n^*(x)\Phi(x)\,dx.$$

시간 발전은 각 항에 위상 $e^{-iE_nt/\hbar}$ 를 붙인다:

$$\Psi(x,t) = \sum_n c_n\,\psi_n(x)\,e^{-iE_nt/\hbar}. \tag{GS}$$

이것이 슈뢰딩거 방정식의 일반해다. $\square$

### 7. 에너지 측정 확률

일반해에서 에너지를 측정하면 $E_n$ 을 얻을 확률은:

$$P(E_n) = |c_n|^2. \tag{born}$$

에너지 기댓값:

$$\langle E\rangle = \sum_n |c_n|^2 E_n. \tag{exp}$$

확률 보존:

$$\sum_n |c_n|^2 = 1. \tag{norm}$$

### 8. 두 에너지 상태의 중첩: 시간 의존 확률밀도

$|\Psi\rangle = c_1|\psi_1\rangle + c_2|\psi_2\rangle$ ($|c_1|^2 + |c_2|^2 = 1$):

$$|\Psi(x,t)|^2 = |c_1|^2|\psi_1|^2 + |c_2|^2|\psi_2|^2 + 2\,\text{Re}\!\left[c_1^*c_2\,\psi_1^*\psi_2\,e^{-i(E_2-E_1)t/\hbar}\right].$$

마지막 항은 **진동 주기** $T = 2\pi\hbar/(E_2 - E_1) = h/\Delta E$ 로 진동한다. 이것이 에너지 전이 시의 양자 비트(beat) 현상이다. $\square$

---

## 🧪 실험·관측 증거

| 계 | 에너지 준위 | 실험 확인 |
|----|------------|----------|
| 수소 원자 $1s \to 2p$ | $\Delta E = 10.2\,\text{eV}$ → $\lambda = 121.6\,\text{nm}$ | Ly-$\alpha$ 선, 오차 $<10^{-5}$ |
| 양자점 (CdSe, $d = 3\,\text{nm}$) | $E_1 \approx 2.5\,\text{eV}$ | 형광 파장 $\sim 500\,\text{nm}$ (크기 조정으로 확인) |
| 암모니아 마이크로파 (NH$_3$) | $\nu = 23.87\,\text{GHz}$ | 최초 메이저 전이, 정상상태 비트 |
| 라비 진동 | $|0\rangle$-$|1\rangle$ 비트 주기 $= h/\Delta E$ | 원자시계·NMR·큐비트에서 측정 |

---

## 🔬 경계

- **연속 스펙트럼**: 퍼텐셜이 산란 상태를 허용하면 (예: $E > V_{\text{max}}$) 에너지는 연속이다. "정상상태 = 이산 에너지"는 속박 상태에서만 성립한다.
- **시간 의존 퍼텐셜**: $V = V(x, t)$ 이면 변수 분리가 깨진다. 정상상태가 사라지고, 시간 의존 섭동론이 필요하다 (→ Ch6-02).
- **다입자계·얽힘**: $N$-입자계에서 TISE는 $3N$-차원 배위 공간에서 정의된다. 단일 입자의 정상상태로는 얽힘 상태를 기술할 수 없다.
- **열적 혼합**: 유한 온도에서 계는 에너지 고유상태의 순수 중첩이 아니라 혼합 밀도행렬 $\rho = \sum_n p_n|\psi_n\rangle\langle\psi_n|$ 로 기술된다. 정상상태는 $T = 0$ 의 개념이다.

---

## 🧬 횡단 원리

- **대칭과 축퇴**: 해밀토니안이 대칭 $[\hat{H}, \hat{O}] = 0$ 을 가지면, 서로 다른 $\hat{O}$ 고유값을 갖는 고유상태들이 같은 $E_n$ 을 공유할 수 있다 (축퇴). 수소 원자의 $\ell$-축퇴가 전형적 예다 (→ Ch5-06).
- **푸리에와의 유비**: (GS)의 구조는 정확히 푸리에 변환의 양자 버전이다. $\psi_n$ 이 기저함수, $c_n$ 이 계수, $e^{-iE_nt/\hbar}$ 가 시간 의존 위상이다 (→ L1 oscillations-waves).
- **통계역학과의 연결**: 에너지 고유상태는 통계역학의 볼츠만 인수 $e^{-E_n/k_BT}$ 의 가중치 기반이다. 분배함수 $Z = \sum_n e^{-E_n\beta}$ 는 정상상태 스펙트럼을 완전히 담는다 (→ L2 thermal-physics).

---

## 🪜 창발

- **스펙트럼 = 주기율표의 씨앗**: 원자의 에너지 고유상태 스펙트럼이 화학 원소의 전자 배치를 결정한다. 파울리 배타 원리와 합쳐지면 주기율표가 나온다 (→ Ch5-06, emergent-matter).
- **레이저 코히어런스**: 원자의 두 정상상태 사이 비트 진동이 레이저 복사의 위상을 고정한다. 레이저의 단색성은 이 정상상태 에너지 차의 정확성에서 나온다.
- **양자 컴퓨터의 큐비트**: $|0\rangle$, $|1\rangle$ 상태는 에너지 고유상태다. 연산은 이 사이의 중첩과 위상 진화를 제어한다. 에너지 비트 $e^{-i(E_1-E_0)t/\hbar}$ 가 큐비트의 클록이다.

---

## 📐 예측·반증

| 예측 | 검증 방법 | 반증 기준 |
|------|----------|-----------|
| 무한우물 $E_n \propto n^2$ | 양자점 크기 $L$ 변화, 형광 파장 이동 | 비 $n^2$ 비례 |
| 비트 주기 $T = h/\Delta E$ | 라비 진동, NMR, 원자시계 | 주기가 $\Delta E$ 와 무관 |
| 중첩 에너지 평균 $\langle E\rangle = \sum|c_n|^2 E_n$ | 많은 동일 상태 제조 후 에너지 측정 앙상블 | 분포가 $|c_n|^2$ 아님 |
| 정상상태 $\Delta E = 0$, 수명 $\tau \to \infty$ | 복사 폭 $\Gamma = \hbar/\tau \to 0$ | 이상적 격리계에서 유한 폭 |

### 실험 1 — 시간 독립 슈뢰딩거 방정식의 유한차분 고유값

```python
import numpy as np
import matplotlib.pyplot as plt

# ── 유한차분 해밀토니안 ─────────────────────────────────────────────
def tise_solve(V, x, hbar=1.0, m=1.0):
    """시간 독립 슈뢰딩거 방정식의 고유값·고유함수 (유한차분)"""
    N = len(x); dx = x[1] - x[0]
    diag = hbar**2 / (m * dx**2) + V          # 주대각
    off  = -hbar**2 / (2*m*dx**2) * np.ones(N-1)  # 부대각
    H    = np.diag(diag) + np.diag(off, 1) + np.diag(off, -1)
    E, psi = np.linalg.eigh(H)
    # 정규화: ∫|ψ|² dx = 1
    psi = psi / np.sqrt(np.sum(psi**2, axis=0) * dx)
    return E, psi

# ── 무한 사각 우물 (0 < x < L) ──────────────────────────────────────
L = 1.0; N = 800
x = np.linspace(0, L, N+2)[1:-1]   # 경계점 제외 (ψ=0 강제)
V_inf = np.zeros(N)                  # 내부 V=0

E_inf, psi_inf = tise_solve(V_inf, x)

# 해석적 값: Eₙ = n²π²ℏ²/(2mL²), ℏ=m=L=1 → Eₙ = n²π²/2
n_vals = np.arange(1, 6)
E_analytic = n_vals**2 * np.pi**2 / 2

print("=== 무한 사각 우물 에너지 준위 ===")
print(f"{'n':>3} {'수치':>10} {'해석':>10} {'오차(%)':>10}")
for i, n in enumerate(n_vals):
    err = abs(E_inf[i] - E_analytic[i]) / E_analytic[i] * 100
    print(f"{n:>3} {E_inf[i]:>10.4f} {E_analytic[i]:>10.4f} {err:>9.4f}%")

# E_n / E_1 비 확인: 1, 4, 9, 16, 25 (n²!)
print("\nEₙ/E₁ 비:", np.round(E_inf[:5] / E_inf[0], 3),
      "→ 이론: 1, 4, 9, 16, 25")

# ── 그림: 파동함수 + 에너지 준위 ──────────────────────────────────────
fig, axes = plt.subplots(1, 2, figsize=(13, 5))

ax = axes[0]
colors = ['#6366f1', '#10b981', '#f59e0b', '#ef4444', '#8b5cf6']
for i in range(5):
    offset = E_inf[i]
    psi_plot = psi_inf[:, i] * 0.3   # 시각화용 스케일
    ax.axhline(y=offset, xmin=0.05, xmax=0.95, color=colors[i], lw=1, ls='--', alpha=0.5)
    ax.plot(x, psi_plot + offset, color=colors[i], lw=2, label=f'$n={i+1}$, $E_{i+1}={E_inf[i]:.2f}$')
    ax.fill_between(x, offset, psi_plot + offset, alpha=0.15, color=colors[i])

ax.set_xlabel('$x$'); ax.set_ylabel('에너지 (+ 파동함수)')
ax.set_title('무한 우물: $\\psi_n(x)$ + 에너지 준위\n경계조건 $\\psi(0)=\\psi(L)=0$ 이 이산성 강제')
ax.legend(fontsize=8); ax.grid(True, alpha=0.2)

# ── 중첩 상태의 시간발전 확률밀도 ──────────────────────────────────
ax2 = axes[1]
c = np.array([1, 0, 1, 0, 0], dtype=complex) / np.sqrt(2)   # ψ₁+ψ₃ 중첩
t_vals = np.linspace(0, 2*np.pi / (E_inf[2] - E_inf[0]), 200)

# |Ψ(x,t)|² = |Σ cₙ ψₙ(x) exp(-iEₙt/ℏ)|²
hbar = 1.0
prob_xt = np.zeros((len(t_vals), len(x)))
for ti, t in enumerate(t_vals):
    Psi = sum(c[n] * psi_inf[:, n] * np.exp(-1j * E_inf[n] * t / hbar) for n in range(5))
    prob_xt[ti] = np.abs(Psi)**2

im = ax2.imshow(prob_xt.T, aspect='auto',
                extent=[t_vals[0], t_vals[-1], x[0], x[-1]],
                origin='lower', cmap='inferno')
fig.colorbar(im, ax=ax2, label='$|\\Psi(x,t)|^2$')
ax2.set_xlabel('시간 $t$'); ax2.set_ylabel('$x$')
ax2.set_title('$\\psi_1+\\psi_3$ 중첩의 확률밀도 $|\\Psi|^2(x,t)$\n비트 주기 $T=2\\pi\\hbar/(E_3-E_1)$')

plt.tight_layout()
plt.savefig('stationary_states.png', dpi=150, bbox_inches='tight')
plt.show()
```

### 실험 2 — 비트 진동: 두 정상상태의 중첩

```python
import numpy as np
import matplotlib.pyplot as plt

# ── 두 에너지 상태의 중첩 ψ = (ψ₁ + ψ₂)/√2 ──────────────────────
L = 1.0; N = 600
x = np.linspace(0, L, N+2)[1:-1]
V = np.zeros(N)

E, psi = (lambda V, x: (
    lambda E, p: (E, p / np.sqrt(np.sum(p**2, axis=0) * (x[1]-x[0])))
)(*(lambda dx: (
    lambda H: np.linalg.eigh(H)
)(np.diag(1.0/(1.0*dx**2) + V) + np.diag(-0.5/dx**2*np.ones(N-1), 1) + np.diag(-0.5/dx**2*np.ones(N-1), -1))
)(x[1]-x[0])))(V, x)

E1, E2 = E[0], E[1]
psi1, psi2 = psi[:, 0], psi[:, 1]

# 비트 주기 T = 2πℏ/(E₂-E₁)
T_beat = 2 * np.pi / (E2 - E1)   # ℏ=1
t_arr  = np.linspace(0, 2*T_beat, 500)

# ⟨x⟩(t) 시간 발전
x_exp = np.zeros(len(t_arr))
for ti, t in enumerate(t_arr):
    Psi = (psi1 * np.exp(-1j*E1*t) + psi2 * np.exp(-1j*E2*t)) / np.sqrt(2)
    rho = np.abs(Psi)**2
    x_exp[ti] = np.trapz(x * rho, x)

fig, axes = plt.subplots(1, 2, figsize=(12, 4))

axes[0].plot(t_arr, x_exp, color='#6366f1', lw=2)
axes[0].axhline(y=0.5, color='k', ls='--', alpha=0.4, label='$\\langle x\\rangle$ (정상상태)')
axes[0].axvline(x=T_beat, color='#ef4444', ls=':', alpha=0.7, label=f'비트 주기 $T={T_beat:.2f}$')
axes[0].set_xlabel('시간 $t$'); axes[0].set_ylabel('$\\langle x\\rangle(t)$')
axes[0].set_title('$\\psi_1+\\psi_2$ 중첩: $\\langle x\\rangle$ 진동\n주기 $T=2\\pi\\hbar/(E_2-E_1)$')
axes[0].legend(); axes[0].grid(True, alpha=0.3)

# t=0, T/4, T/2, 3T/4 에서 확률밀도
for ti, (t, label) in enumerate([(0, '$t=0$'), (T_beat/4, '$T/4$'),
                                   (T_beat/2, '$T/2$'), (3*T_beat/4, '$3T/4$')]):
    Psi = (psi1 * np.exp(-1j*E1*t) + psi2 * np.exp(-1j*E2*t)) / np.sqrt(2)
    axes[1].plot(x, np.abs(Psi)**2, lw=2, label=label)

axes[1].set_xlabel('$x$'); axes[1].set_ylabel('$|\\Psi(x,t)|^2$')
axes[1].set_title('4개 시각의 확률밀도 스냅샷')
axes[1].legend(); axes[1].grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('beat_oscillation.png', dpi=150, bbox_inches='tight')
plt.show()
print(f"비트 주기 T = 2πℏ/(E₂-E₁) = {T_beat:.4f}")
print(f"진동 주기: 그래프의 ⟨x⟩ 반복 주기 = T_beat 와 일치")
```

---

## 🤔 다음 질문

정상상태의 구조를 이해했다. 그런데 에너지 고유값 $E_n$ 은 어떻게 결정되는가? 자유입자는 연속 에너지를 가진다. **우물에 가두는 순간** 경계조건이 정상파만을 허용하고, 에너지는 이산이 된다. 그 과정을 처음부터 유도하자.

→ **[5-3. 우물과 장벽](./03-wells-barriers.md)**

---

## 📝 연습문제

**문제 1 (기초)** $\hat{H}\psi_1 = E_1\psi_1$, $\hat{H}\psi_2 = E_2\psi_2$ ($E_1 \neq E_2$) 라 하자. $\Psi = (1/\sqrt{2})(\psi_1 + \psi_2)$ 일 때 (a) $\langle E\rangle$, (b) $\Delta E$ 를 구하라.

<details>
<summary>해설 보기</summary>

$$\langle E\rangle = \frac{1}{2}E_1 + \frac{1}{2}E_2 = \frac{E_1+E_2}{2}.$$

$$\langle E^2\rangle = \frac{1}{2}E_1^2 + \frac{1}{2}E_2^2.$$

$$\Delta E = \sqrt{\langle E^2\rangle - \langle E\rangle^2} = \frac{|E_2 - E_1|}{2}. \quad \square$$

중첩 상태에서 에너지 측정은 $E_1$ 또는 $E_2$ 를 각각 확률 $1/2$ 로 낸다.

</details>

---

**문제 2 (심화)** 일반해 $\Psi(x,t) = \sum_n c_n \psi_n(x) e^{-iE_nt/\hbar}$ 의 확률밀도를 계산하라. 시간 의존 항이 나타나는 조건은 무엇이며, 진동 주파수는 얼마인가?

<details>
<summary>해설 보기</summary>

$$|\Psi|^2 = \sum_n |c_n|^2|\psi_n|^2 + \sum_{m\neq n} c_m^* c_n\,\psi_m^*\psi_n\,e^{i(E_m-E_n)t/\hbar}.$$

- **정상항**: $|c_n|^2|\psi_n|^2$ — 시간에 무관.
- **교차항**: $m \neq n$ 일 때만 존재. 진동 주파수 $\omega_{mn} = (E_m - E_n)/\hbar$, 주기 $T_{mn} = h/|E_m - E_n|$.
- 단 하나의 $c_n \neq 0$ (정상상태)이면 교차항이 없어 $|\Psi|^2$ 이 상수. $\square$

</details>

---

**문제 3 (논문 비평)** 라비 진동(Rabi oscillation)은 두 에너지 상태 $|0\rangle$, $|1\rangle$ 을 교번 전기장으로 결합할 때 나타나는 $|c_1(t)|^2$ 의 주기적 진동이다. 왜 이것이 슈뢰딩거 방정식의 예측인가? 큐비트에서 라비 진동의 주기 $T$ 와 에너지 갭 $\Delta E$ 의 관계를 기술하고, 현재 기술로 측정 가능한 최소 $\Delta E$ 는 얼마인지 문헌에서 찾아 논하라.

<details>
<summary>해설 보기</summary>

라비 진동은 시간 의존 섭동 $\hat{H}' = \epsilon\cos(\omega t)\hat{\sigma}_x$ 가 두 상태를 공명 $(\omega = \Delta E/\hbar)$ 으로 결합할 때 발생한다. (GS)의 계수 $c_n(t)$ 가 시간에 따라 진동하는 것이 슈뢰딩거 방정식의 직접적 귀결이다.

주기: $T_\text{Rabi} = 2\pi\hbar/\Omega_R$ ($\Omega_R$: 라비 주파수, 구동 세기에 의존).

큐비트의 에너지 갭: 초전도 트랜스몬 큐비트에서 $\Delta E/h \approx 5\,\text{GHz}$, 실제 조작 펄스 $t_\pi \sim 10\text{–}50\,\text{ns}$ 로 측정 가능. 이온 트랩의 경우 $\Delta E/h \sim \text{MHz}$ 대역. 현재 기술로 수 $\mu\text{eV}$ ($\sim\text{GHz}$) 에너지 갭을 수 ns 단위로 조작한다. $\square$

</details>

---

🧩 **Principle** — $\hat{H}\psi_n = E_n\psi_n$ 의 에너지 고유상태는 확률밀도와 모든 기댓값이 시간 불변인 정상상태이며, 일반해는 이 상태들의 위상 중첩이다.
🔬 **Boundary** — 시간 의존 퍼텐셜·다입자 얽힘·유한 온도 혼합에서 정상상태 분해가 무너진다.
🪜 **Emergence** — 에너지 준위가 원자 스펙트럼·주기율표·레이저 준위·큐비트 클록을 만들어낸다.

---

<div align="center">

[◀ 이전: 슈뢰딩거 방정식](./01-schrodinger-equation.md) · [🏠 README](../README.md) · [다음: 우물과 장벽 ▶](./03-wells-barriers.md)

</div>

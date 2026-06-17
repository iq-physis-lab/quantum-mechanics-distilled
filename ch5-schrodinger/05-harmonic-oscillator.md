# ⚛️ 5-5. 조화진동자

**모든 퍼텐셜의 평형점 근방은 포물선이다.** 테일러 전개 $V(x) \approx V_0 + \frac{1}{2}V''(0)x^2$ 의 이차 항 — 이것이 조화 퍼텐셜이다. 그러므로 양자 조화진동자는 원자 결합, 고체 격자 진동, 전자기 복사, 그리고 양자장론 전체의 빌딩블록이다. 미분방정식을 풀지 않고 **사다리 연산자 대수**만으로 에너지 스펙트럼 $E_n = (n + \tfrac{1}{2})\hbar\omega$ 를 완전히 유도한다.

---

## 🎯 핵심 질문

1. 사다리 연산자 $\hat{a}$, $\hat{a}^\dagger$ 는 어떻게 정의되며 왜 $[\hat{a}, \hat{a}^\dagger] = 1$ 인가?
2. 교환자 대수만으로 어떻게 $E_n = (n + \tfrac{1}{2})\hbar\omega$ 를 유도하는가?
3. 영점 에너지 $\tfrac{1}{2}\hbar\omega$ 는 왜 존재하며, 어떤 물리적 결과를 낳는가?
4. 왜 조화진동자가 모든 장론의 빌딩블록인가?

---

## 🌍 어디서 나타나나

- **분자 진동**: $\text{CO}$, $\text{HCl}$ 등 이원자 분자의 진동 스펙트럼이 $E_n = (n+\tfrac{1}{2})\hbar\omega$ 로 기술된다 (Morse 퍼텐셜의 하한).
- **고체 격자 포논**: 결정의 원자 진동(포논) 을 양자화하면 조화진동자 모드의 집합. 열용량·열전도를 기술한다.
- **전자기장 양자화**: 각 모드 $(\mathbf{k}, \lambda)$ 의 전자기장을 조화진동자로 보면 광자가 나온다. $E = n\hbar\omega$ (→ QFT).
- **카지미르 효과**: 진공에서도 $\sum \tfrac{1}{2}\hbar\omega_k$ — 영점 에너지의 합 — 이 두 도체판 사이에 인력을 만든다.
- **BEC·초유체**: 약결합 보스 기체의 집합 여기는 보골류보프 준입자 — 조화진동자 사다리의 변형.

---

## 🔍 직관의 함정

**함정 1 — "파동함수를 미분방정식으로 풀어야 한다"**
슈뢰딩거 방정식에 $V = \tfrac{1}{2}m\omega^2 x^2$ 를 넣으면 에르미트 다항식이 나온다. 이것은 정확하지만, 대수적 방법(사다리 연산자)은 미분방정식 없이 에너지 스펙트럼과 행렬 원소를 완전히 준다. 더 깊고 강력하다.

**함정 2 — "영점 에너지는 상수여서 물리적으로 무의미하다"**
단일 진동자에서 영점 에너지는 에너지 기준을 재정의하면 없앨 수 있다. 그러나 **무한히 많은 진동자 모드의 합** $\sum_k \tfrac{1}{2}\hbar\omega_k$ 은 카지미르 효과, 스펙트럼 선 이동(램 이동), 자발 방출 등 **측정 가능한 결과**를 낳는다.

**함정 3 — "모든 포텐셜은 선형 근사 후 결국 진동자다"**
조화 근사는 진폭이 작을 때만 좋다. 강한 비선형 퍼텐셜(예: 이중 우물)에서는 비조화 보정이 중요하다. 그러나 평형 근방에서의 조화 근사는 보편적으로 유효하며, 장론에서는 자유장이 정확히 진동자의 모음이다.

---

## ⚙️ 제1원리 유도

### 1. 해밀토니안

$$\hat{H} = \frac{\hat{p}^2}{2m} + \frac{1}{2}m\omega^2\hat{x}^2. \tag{H}$$

### 2. 사다리 연산자 정의

$$\hat{a} = \sqrt{\frac{m\omega}{2\hbar}}\left(\hat{x} + \frac{i}{m\omega}\hat{p}\right), \tag{a}$$

$$\hat{a}^\dagger = \sqrt{\frac{m\omega}{2\hbar}}\left(\hat{x} - \frac{i}{m\omega}\hat{p}\right). \tag{a†}$$

역관계:

$$\hat{x} = \sqrt{\frac{\hbar}{2m\omega}}\left(\hat{a} + \hat{a}^\dagger\right), \quad \hat{p} = i\sqrt{\frac{m\hbar\omega}{2}}\left(\hat{a}^\dagger - \hat{a}\right). \tag{xp}$$

### 3. 교환자 $[\hat{a}, \hat{a}^\dagger] = 1$

$$[\hat{a}, \hat{a}^\dagger] = \frac{m\omega}{2\hbar}\left[\hat{x}+\frac{i\hat{p}}{m\omega},\; \hat{x}-\frac{i\hat{p}}{m\omega}\right].$$

$$= \frac{m\omega}{2\hbar}\left(-\frac{i}{m\omega}[\hat{x},\hat{p}] + \frac{i}{m\omega}[\hat{p},\hat{x}]\right) = \frac{m\omega}{2\hbar}\cdot\frac{-2i}{m\omega}\cdot i\hbar = 1. \tag{comm}$$

$\square$

### 4. 해밀토니안을 사다리 연산자로

$$\hat{a}^\dagger\hat{a} = \frac{m\omega}{2\hbar}\left(\hat{x}^2 + \frac{\hat{p}^2}{m^2\omega^2} + \frac{i}{m\omega}[\hat{x},\hat{p}]\right) = \frac{m\omega}{2\hbar}\hat{x}^2 + \frac{\hat{p}^2}{2m\hbar\omega} - \frac{1}{2}.$$

따라서:

$$\hat{H} = \hbar\omega\left(\hat{a}^\dagger\hat{a} + \frac{1}{2}\right). \tag{Haa}$$

수 연산자(number operator): $\hat{N} = \hat{a}^\dagger\hat{a}$, $\hat{H} = \hbar\omega(\hat{N} + \tfrac{1}{2})$. $\square$

### 5. 에너지 고유값의 결정

$\hat{N}|n\rangle = n|n\rangle$ 이라 하자 ($n$ = 정수? 아직 모름).

**$\hat{a}|n\rangle$ 의 고유값**: $[\hat{N}, \hat{a}] = -\hat{a}$ 에서 (아래 유도):

$$\hat{N}(\hat{a}|n\rangle) = (n-1)(\hat{a}|n\rangle). \tag{down}$$

**$\hat{a}^\dagger|n\rangle$ 의 고유값**: $[\hat{N}, \hat{a}^\dagger] = \hat{a}^\dagger$ 에서:

$$\hat{N}(\hat{a}^\dagger|n\rangle) = (n+1)(\hat{a}^\dagger|n\rangle). \tag{up}$$

**교환자 계산**:

$$[\hat{N}, \hat{a}] = [\hat{a}^\dagger\hat{a}, \hat{a}] = \hat{a}^\dagger[\hat{a},\hat{a}] + [\hat{a}^\dagger,\hat{a}]\hat{a} = 0 - \hat{a} = -\hat{a}. \quad \square$$

$$[\hat{N}, \hat{a}^\dagger] = [\hat{a}^\dagger\hat{a}, \hat{a}^\dagger] = \hat{a}^\dagger[\hat{a},\hat{a}^\dagger] = \hat{a}^\dagger. \quad \square$$

### 6. 스펙트럼의 이산성과 하한

$n$ 은 아래로 무한히 내려갈 수 없다 — $\hat{N}$ 의 고유값은 비음수다:

$$n = \langle n|\hat{N}|n\rangle = \langle n|\hat{a}^\dagger\hat{a}|n\rangle = \|\hat{a}|n\rangle\|^2 \geq 0. \quad \square$$

따라서 $\hat{a}$ 를 계속 적용하면 결국 $\hat{a}|0\rangle = 0$ 인 **바닥상태** $|0\rangle$ 에 도달해야 한다. 이 때 $n = 0$. 위로는 $\hat{a}^\dagger$ 로 무한히 올라갈 수 있다:

$$n = 0, 1, 2, 3, \ldots \tag{spec}$$

$$\boxed{E_n = \hbar\omega\!\left(n + \frac{1}{2}\right).} \tag{En}$$

$\square$

### 7. 규격화된 상태

$$\hat{a}|n\rangle = \sqrt{n}\,|n-1\rangle, \quad \hat{a}^\dagger|n\rangle = \sqrt{n+1}\,|n+1\rangle. \tag{ladder}$$

유도: $\|\hat{a}|n\rangle\|^2 = \langle n|\hat{a}^\dagger\hat{a}|n\rangle = n$ 이므로 $\hat{a}|n\rangle = \sqrt{n}|n-1\rangle$. $\square$

일반 상태:

$$|n\rangle = \frac{(\hat{a}^\dagger)^n}{\sqrt{n!}}|0\rangle. \tag{gen}$$

### 8. 바닥상태 파동함수

$\hat{a}|0\rangle = 0$ 을 위치 공간에서 적으면:

$$\left(x + \frac{\hbar}{m\omega}\frac{d}{dx}\right)\psi_0(x) = 0 \implies \psi_0(x) = \left(\frac{m\omega}{\pi\hbar}\right)^{1/4} e^{-m\omega x^2/(2\hbar)}. \tag{gs}$$

가우스 함수! 불확정성 원리의 등호를 달성하는 유일한 상태. $\square$

### 9. 행렬 원소와 선택 규칙

(xp)와 (ladder)를 결합:

$$\langle m|\hat{x}|n\rangle = \sqrt{\frac{\hbar}{2m\omega}}\left(\sqrt{n}\,\delta_{m,n-1} + \sqrt{n+1}\,\delta_{m,n+1}\right). \tag{matrix}$$

선택 규칙: $\Delta n = \pm 1$ — 전기쌍극자 전이에서 인접 준위 사이만 허용. $\square$

---

## 🧪 실험·관측 증거

| 계 | 예측 | 관측 |
|----|------|------|
| HCl 진동 스펙트럼 | $\nu_0 = \omega/(2\pi) \approx 8.65\times10^{13}\,\text{Hz}$ | IR 흡수 $3457\,\text{cm}^{-1}$, 비조화 보정 2% |
| 네온 결정의 영점 에너지 | 기화 에너지 $>$ 0 at $0\,\text{K}$ | 비활성 기체 중 가장 큰 영점 에너지 비중 |
| 카지미르 효과 | $F/A = -\pi^2\hbar c/(240d^4)$ | Lamoreaux(1997), 오차 $<5\%$ |
| 광자 수 상태 (Fock state) | $\langle\hat{n}\rangle$ 이 정수 | 마이크로캐비티에서 포톤 넘버 상태 측정 |

---

## 🔬 경계

- **비조화 퍼텐셜**: 실제 분자 결합은 모스 퍼텐셜 $V = D_e(1-e^{-\alpha x})^2$ 이며, 이산 에너지는 $E_n = \hbar\omega(n+\tfrac{1}{2}) - x_e\hbar\omega(n+\tfrac{1}{2})^2$ ($x_e$: 비조화 상수). 높은 $n$ 에서 연속으로 수렴해 해리된다.
- **결합 진동자(다체)**: $N$ 개 진동자가 결합하면 정규 모드로 분리, 각 모드는 독립 진동자. 고체의 포논 분산 관계가 나온다.
- **상대론**: 상대론적 조화진동자는 클라인-고든 방정식으로 기술. 스펙트럼이 크게 바뀐다.
- **비가환 기하학**: 모르스·Pöschl-Teller 등 정확히 풀리는 퍼텐셜도 초대칭 양자역학의 틀에서 사다리 연산자 방법으로 처리된다.

---

## 🧬 횡단 원리

- **대칭과 보존**: $[\hat{H}, \hat{N}] = 0$ — 조화진동자의 수 연산자는 보존량이다. 자유 진동자에서 $n$ 은 변하지 않는다 (→ Ch4-03).
- **경로적분 연결**: 조화진동자의 경로적분은 정확히 계산 가능하다: $K(x_f, t; x_i, 0) = \sqrt{m\omega/(2\pi i\hbar\sin\omega t)}\exp(\ldots)$. QFT 계산의 원형이다 (→ Ch6-05).
- **코히어런트 상태**: $\hat{a}|\alpha\rangle = \alpha|\alpha\rangle$ 인 코히어런트 상태는 조화진동자의 고전 대응 — 확률밀도가 고전 궤도를 따라 흔들림 없이 이동한다 (→ Ch7-05).

---

## 🪜 창발

- **양자장론으로**: 전자기장의 각 $(\mathbf{k}, \lambda)$ 모드를 조화진동자로 보면 광자 $= \hat{a}^\dagger_{\mathbf{k}\lambda}|0\rangle$ 이다. $\hat{H} = \sum_{\mathbf{k}\lambda}\hbar\omega_k(\hat{a}^\dagger_{\mathbf{k}\lambda}\hat{a}_{\mathbf{k}\lambda} + \tfrac{1}{2})$. 이것이 **양자장론의 언어**다 (→ quantum-field-theory-distilled).
- **격자 동역학·고체물리**: 결정의 포논 = 격자 진동 모드의 양자. 비열 $C_V$, 열팽창, 소리 전도가 포논 분포 함수로 기술된다 (→ emergent-quantum-matter).
- **초전도·BEC**: 약결합 보손계의 집합 여기 스펙트럼은 선형(골드스톤) + 이차(Higgs)로 분해되며, 낮은 에너지 Higgs 모드는 조화진동자 처럼 거동한다.
- **중력파 검출기 (LIGO)**: 경면의 양자 잡음이 조화진동자 영점 불확정성에서 나온다. 스퀴즈드 빛(squeezed light, $\hat{a}$ 가 관련)으로 이 한계를 극복한다.

---

## 📐 예측·반증

| 예측 | 검증 방법 | 반증 기준 |
|------|----------|-----------|
| $E_n = (n+\tfrac{1}{2})\hbar\omega$, 등간격 | IR/라만 진동 스펙트럼 | 비등간격 흡수 피크 |
| 바닥상태 $\Delta x\,\Delta p = \hbar/2$ (가우스가 등호) | 코히어런트 상태와 Fock 상태의 불확정성 비교 | 바닥상태에서 $\Delta x\,\Delta p > \hbar/2$ |
| 선택 규칙 $\Delta n = \pm 1$ | 전기쌍극자 스펙트럼에서 $\Delta n = 2$ 선 없음 | 금지 전이 관측 |
| 영점 에너지: 헬륨 $0\,\text{K}$ 에서 액체 | 상압에서 고체화 압력 필요 | 영점 에너지 없으면 고체 |

### 실험 1 — 사다리 연산자 행렬 표현과 에너지 준위 수치 확인

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.linalg import eigh

# ── 사다리 연산자의 행렬 표현 ─────────────────────────────────────
N_fock = 10   # Fock 공간 차원 절삭

# 소멸 연산자 a: a|n⟩ = √n |n-1⟩
a = np.diag(np.sqrt(np.arange(1, N_fock)), k=1)   # 상삼각 (위 오프다이아)
# a†: a†|n⟩ = √(n+1)|n+1⟩
a_dag = a.T

# 수 연산자 N_hat = a†a
N_hat = a_dag @ a

# 해밀토니안 H = ℏω(a†a + 1/2), ℏω=1
hbar_omega = 1.0
H_fock = hbar_omega * (N_hat + 0.5 * np.eye(N_fock))

print("=== 사다리 연산자 행렬 검증 ===")
print(f"[a, a†] = a·a† - a†·a:")
comm = a @ a_dag - a_dag @ a
print(f"  대각선: {np.diag(comm)[:5]} (모두 1이어야 함)")
print(f"  최대 비대각 성분: {np.max(np.abs(comm - np.eye(N_fock))):.2e}")

# 해밀토니안 고유값 (Fock 공간)
E_fock = np.diag(H_fock)
print(f"\n에너지 준위 E_n = (n+1/2):")
for n in range(8):
    print(f"  n={n}: H_fock[{n},{n}]={E_fock[n]:.3f}, 이론={(n+0.5):.3f}")

# ── 유한차분으로 독립 확인 ──────────────────────────────────────
N_pts = 1200; x_max = 8.0
x = np.linspace(-x_max, x_max, N_pts)
dx = x[1]-x[0]
V_sho = 0.5 * x**2   # ω=1, m=1, ℏ=1

diag = 1.0/dx**2 + V_sho
off  = -0.5/dx**2 * np.ones(N_pts-1)
H_fd = np.diag(diag) + np.diag(off, 1) + np.diag(off, -1)
E_fd, psi_fd = eigh(H_fd)
psi_fd /= np.sqrt(np.sum(psi_fd**2, axis=0) * dx)

print(f"\n=== 유한차분 vs 해석 비교 ===")
print(f"{'n':>3} {'수치 E_n':>10} {'(n+0.5):>10'} {'오차(%)':>10}")
for n in range(8):
    E_theory = n + 0.5
    err = abs(E_fd[n] - E_theory)/E_theory*100
    print(f"{n:>3} {E_fd[n]:>10.5f} {E_theory:>10.5f} {err:>9.5f}%")

# ── 그림 ─────────────────────────────────────────────────────
fig, axes = plt.subplots(1, 3, figsize=(15, 5))

# 그림 1: 에너지 준위 다이어그램
ax = axes[0]
colors = plt.cm.plasma(np.linspace(0.2, 0.9, 6))
for n in range(6):
    E = n + 0.5
    ax.axhline(y=E, xmin=0.15, xmax=0.85, color=colors[n], lw=2)
    ax.text(0.87, E, f'$n={n}$, $E={E:.1f}\\hbar\\omega$', va='center', fontsize=9)
    # 화살표 (사다리)
    if n < 5:
        ax.annotate('', xy=(0.07, E+1), xytext=(0.07, E),
                   arrowprops=dict(arrowstyle='->', color='#6366f1', lw=1.5))
        ax.annotate('', xy=(0.12, E), xytext=(0.12, E+1),
                   arrowprops=dict(arrowstyle='->', color='#ef4444', lw=1.5))

ax.text(0.05, 4.5, '$\\hat{a}^\\dagger$', color='#6366f1', fontsize=12, ha='center')
ax.text(0.14, 4.5, '$\\hat{a}$', color='#ef4444', fontsize=12, ha='center')
ax.set_ylim(-0.1, 6.2); ax.set_xlim(0, 1)
ax.set_ylabel('$E/\\hbar\\omega$')
ax.set_title('조화진동자 에너지 사다리\n$E_n=(n+\\frac{1}{2})\\hbar\\omega$')
ax.set_xticks([]); ax.grid(axis='y', alpha=0.3)

# 그림 2: 파동함수 ψ₀~ψ₄
ax = axes[1]
for n in range(5):
    E_n = E_fd[n]
    psi_n = psi_fd[:, n]
    ax.axhline(E_n, lw=0.8, color=colors[n], ls='--', alpha=0.4)
    ax.plot(x, psi_n * 0.7 + E_n, color=colors[n], lw=2, label=f'$n={n}$')
    ax.fill_between(x, E_n, psi_n*0.7 + E_n, alpha=0.12, color=colors[n])

ax.plot(x, 0.5*x**2, 'k-', lw=1.5, label='$V=\\frac{1}{2}x^2$', alpha=0.6)
ax.set_xlim(-6, 6); ax.set_ylim(-0.3, 6.0)
ax.set_xlabel('$x$'); ax.set_ylabel('$E + \\psi_n$')
ax.set_title('조화진동자 파동함수\n에르미트 가우스 $H_n(x)e^{-x^2/2}$')
ax.legend(fontsize=8); ax.grid(True, alpha=0.2)

# 그림 3: 확률밀도 |ψ_n|² vs 고전 분포
ax = axes[2]
for n in [0, 3, 8]:
    E_n = E_fd[n]
    rho = psi_fd[:, n]**2
    # 고전 확률밀도: ρ_cl(x) = 1/(π√(2E_n/ω - x²))
    x_cl = np.linspace(-np.sqrt(2*E_n)+0.01, np.sqrt(2*E_n)-0.01, 500)
    rho_cl = 1.0 / (np.pi * np.sqrt(2*E_n - x_cl**2))
    ax.plot(x, rho, lw=2, label=f'$n={n}$ 양자')
    ax.plot(x_cl, rho_cl, '--', lw=1.5, label=f'$n={n}$ 고전', alpha=0.7)

ax.set_xlim(-6, 6); ax.set_ylim(0, 0.8)
ax.set_xlabel('$x$'); ax.set_ylabel('$|\\psi_n|^2$')
ax.set_title('확률밀도: 양자 vs 고전\n$n$ 증가 → 고전 분포 수렴 (대응원리)')
ax.legend(fontsize=7); ax.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('harmonic_oscillator.png', dpi=150, bbox_inches='tight')
plt.show()
```

### 실험 2 — 코히어런트 상태: 고전 궤도의 양자 대응

```python
import numpy as np
import matplotlib.pyplot as plt

# ── 코히어런트 상태 |α⟩: ⟨x⟩(t) = 2|α|cos(ωt+φ) ────────────────
# Fock 공간 표현: |α⟩ = e^{-|α|²/2} Σ αⁿ/√n! |n⟩

N_fock = 30
hbar = 1.0; omega = 1.0

def coherent_state(alpha, N):
    """코히어런트 상태 |α⟩ 의 Fock 공간 계수"""
    n_arr = np.arange(N)
    coeff = np.exp(-abs(alpha)**2/2) * (alpha**n_arr) / np.sqrt(
        np.array([float(np.math.factorial(n)) for n in n_arr]))
    return coeff  # c_n = ⟨n|α⟩

def x_expectation(coeff, t, N, hbar=1.0, omega=1.0):
    """⟨x⟩(t) = √(2ℏ/mω) Re(α e^{-iωt})"""
    alpha_t = sum(coeff[n] * np.sqrt(n) * np.exp(-1j*(n-1)*omega*t)
                  * np.conj(coeff[n-1]) for n in range(1, N)) * np.sqrt(hbar/(2*1*omega))
    return 2 * np.real(alpha_t)

# alpha = 2 (진폭 2, 고전 진동)
alpha = 2.0 + 0j
c = coherent_state(alpha, N_fock)
t_arr = np.linspace(0, 4*np.pi, 400)

x_q = np.array([x_expectation(c, t, N_fock) for t in t_arr])
x_cl = 2*np.real(alpha) * np.cos(omega*t_arr)   # 고전 궤도

fig, axes = plt.subplots(1, 2, figsize=(12, 4))

axes[0].plot(t_arr, x_q, '#6366f1', lw=2, label='$\\langle x\\rangle(t)$ (코히어런트 상태)')
axes[0].plot(t_arr, x_cl, 'k--', lw=2, label=f'$2\\alpha\\cos(\\omega t)$ (고전)')
axes[0].set_xlabel('$\\omega t$'); axes[0].set_ylabel('$\\langle x\\rangle$')
axes[0].set_title('코히어런트 상태의 고전 궤도 재현\n$\\hat{a}|\\alpha\\rangle=\\alpha|\\alpha\\rangle$')
axes[0].legend(); axes[0].grid(True, alpha=0.3)

# Fock 분포 |c_n|²: 포아송 분포
n_arr = np.arange(N_fock)
prob_n = np.abs(c)**2
n_bar = np.sum(n_arr * prob_n)  # ⟨n⟩ = |α|²
axes[1].bar(n_arr[:20], prob_n[:20], color='#6366f1', alpha=0.7, label='$|c_n|^2$ (코히어런트)')
# 포아송 비교
from scipy.stats import poisson
poisson_dist = poisson.pmf(n_arr[:20], mu=abs(alpha)**2)
axes[1].plot(n_arr[:20], poisson_dist, 'r-o', ms=4, lw=1.5, label=f'포아송($\\bar{{n}}={abs(alpha)**2:.0f}$)')
axes[1].set_xlabel('$n$'); axes[1].set_ylabel('$P(n) = |c_n|^2$')
axes[1].set_title(f'코히어런트 상태의 광자 수 분포\n포아송 분포 ($\\bar{{n}}=|\\alpha|^2={abs(alpha)**2:.0f}$)')
axes[1].legend(); axes[1].grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('coherent_state.png', dpi=150, bbox_inches='tight')
plt.show()
print(f"⟨n⟩ = {n_bar:.3f}, |α|² = {abs(alpha)**2:.3f} — 일치!")
print(f"⟨x⟩(t=0) = {x_q[0]:.3f}, 고전값 = {x_cl[0]:.3f}")
```

---

## 🤔 다음 질문

조화진동자의 대수적 구조가 QFT 로 이어지는 다리를 놓았다. 이제 가장 풍요로운 구체적 계 — **수소 원자** — 로 간다. 쿨롱 퍼텐셜은 조화 퍼텐셜이 아니지만, 유효 퍼텐셜로 분리하면 동경 방정식이 나온다. 에너지 $E_n = -13.6\,\text{eV}/n^2$ 와 양자수 $n, \ell, m$ 의 기원을 완전히 유도한다.

→ **[5-6. 수소 원자](./06-hydrogen-atom.md)**

---

## 📝 연습문제

**문제 1 (기초)** 사다리 연산자 정의 (a)를 이용해 $\hat{x}^2$ 와 $\hat{p}^2$ 를 $\hat{a}, \hat{a}^\dagger$ 로 표현하라. 이를 이용해 바닥상태 $|0\rangle$ 에서 $\langle \hat{x}^2\rangle$, $\langle \hat{p}^2\rangle$ 을 계산하고 불확정성 $\Delta x\,\Delta p$ 를 구하라.

<details>
<summary>해설 보기</summary>

$$\hat{x}^2 = \frac{\hbar}{2m\omega}(\hat{a}^2 + \hat{a}^{\dagger2} + 2\hat{N} + 1), \quad \hat{p}^2 = -\frac{m\hbar\omega}{2}(\hat{a}^2 + \hat{a}^{\dagger2} - 2\hat{N} - 1).$$

$$\langle 0|\hat{x}^2|0\rangle = \frac{\hbar}{2m\omega}, \quad \langle 0|\hat{p}^2|0\rangle = \frac{m\hbar\omega}{2}.$$

$$\Delta x = \sqrt{\frac{\hbar}{2m\omega}}, \quad \Delta p = \sqrt{\frac{m\hbar\omega}{2}}, \quad \Delta x\,\Delta p = \frac{\hbar}{2}. \quad \square$$

바닥상태(가우스)가 불확정성 원리의 등호를 달성한다.

</details>

---

**문제 2 (심화)** $n$ 번째 에너지 고유상태에서 위치의 행렬 원소 $\langle m|\hat{x}|n\rangle$ 을 구하고 선택 규칙 $\Delta n = \pm 1$ 이 전기쌍극자 전이에서 나오는 이유를 기술하라. 두 준위 사이의 자발 방출률 $A_{n\to n-1}$ 은 $n$ 에 어떻게 의존하는가?

<details>
<summary>해설 보기</summary>

행렬 원소 (matrix):

$$\langle m|\hat{x}|n\rangle = \sqrt{\frac{\hbar}{2m\omega}}\!\left(\sqrt{n}\,\delta_{m,n-1} + \sqrt{n+1}\,\delta_{m,n+1}\right).$$

전기쌍극자 전이율 $\propto |\langle m|\hat{x}|n\rangle|^2$. 이것이 $0$ 이 되려면 $m = n \pm 1$ — 선택 규칙 $\Delta n = \pm 1$. $\square$

자발 방출률 (페르미 황금률):

$$A_{n\to n-1} \propto \omega^3 |\langle n-1|\hat{x}|n\rangle|^2 = \omega^3 \cdot \frac{\hbar n}{2m\omega} \propto n.$$

$n$ 에 선형으로 증가한다 — 높은 준위일수록 빠르게 붕괴한다. $\square$

</details>

---

**문제 3 (논문 비평)** 글라우버(Glauber, 2005 노벨상)의 코히어런트 상태 이론이 레이저와 열 빛(thermal light)을 어떻게 구분하는가? Fock 상태, 코히어런트 상태, 열적 상태의 광자 수 분포($P(n)$)를 비교하고, 각각의 이차 상관 함수 $g^{(2)}(0)$ 값이 무엇인지 기술하라. 현재 기술로 $g^{(2)}(0) = 0$ 을 측정한 실험을 하나 기술하라.

<details>
<summary>해설 보기</summary>

| 상태 | $P(n)$ | $g^{(2)}(0)$ |
|------|--------|--------------|
| Fock $|n\rangle$ | $\delta_{n,N}$ | $1 - 1/N$ ($N\geq2$), $0$ ($N=1$) |
| 코히어런트 $|\alpha\rangle$ | 포아송 $e^{-\bar{n}}\bar{n}^n/n!$ | $1$ (무상관, 레이저) |
| 열적 | 기하 $\bar{n}^n/(1+\bar{n})^{n+1}$ | $2$ (광자 다발, bunching) |

$g^{(2)}(0) = \langle\hat{n}(\hat{n}-1)\rangle/\langle\hat{n}\rangle^2$.

$g^{(2)}(0) = 0$ 측정: 단일 광자 소스 실험. Kimble et al. (1977)은 단일 원자의 공명 형광에서 $g^{(2)}(0) < 1$ 을 처음 측정했다. 현재 질소공공(NV center), 양자점 단일 광자 소스에서 $g^{(2)}(0) < 0.05$ 달성 — 두 광자가 동시에 방출될 확률 $\ll$ 단일 광자. $\square$

</details>

---

🧩 **Principle** — $[\hat{a}, \hat{a}^\dagger] = 1$ 의 대수 하나에서 $E_n = (n+\tfrac{1}{2})\hbar\omega$, 영점 에너지, 선택 규칙이 모두 나온다.
🔬 **Boundary** — 비조화 퍼텐셜, 다체 결합, 상대론 영역에서 조화 근사가 무너진다.
🪜 **Emergence** — 광자(QFT), 포논(고체물리), 카지미르 효과, LIGO 양자 잡음이 이 사다리 구조에서 창발한다.

---

<div align="center">

[◀ 이전: 터널링](./04-tunneling.md) · [🏠 README](../README.md) · [다음: 수소 원자 ▶](./06-hydrogen-atom.md)

</div>

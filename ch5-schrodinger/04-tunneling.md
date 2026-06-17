# ⚛️ 5-4. 터널링

**고전역학은 에너지 장벽을 통과할 수 없다고 선언한다.** $E < V_0$ 이면 입자는 되돌아온다. 양자역학에서는 파동함수가 장벽 속에서 지수 감쇠하며 스며들고, 반대편에서 다시 진행파로 살아난다. 이것이 터널링이다. $\alpha$ 붕괴 수명, STM 전류, 핵합성 반응률이 모두 이 지수 감쇠의 결과다.

---

## 🎯 핵심 질문

1. 장벽 속에서 파동함수가 왜 지수 감쇠하는가 — 슈뢰딩거 방정식에서 직접 나오는가?
2. WKB 근사로 투과율 $T \sim e^{-2\int |p|\,dx/\hbar}$ 을 어떻게 유도하는가?
3. $\alpha$ 붕괴 수명이 왜 장벽 두께에 지수적으로 의존하는가?
4. **경계**: 전환점(turning point)에서 WKB 가 왜 무너지는가 — Airy 함수가 왜 필요한가?

---

## 🌍 어디서 나타나나

- **$\alpha$ 붕괴**: 핵에서 $\alpha$ 입자가 쿨롱 장벽을 터널링. 수명이 $10^{-7}\,\text{s}$ 에서 $10^{17}\,\text{yr}$ 까지 지수적으로 분포 (가이거-너털 법칙).
- **STM (주사터널현미경)**: 탐침과 시료 사이 진공 간격 $d \sim 1\,\text{nm}$ 를 전자가 터널링. 전류 $I \propto e^{-2\kappa d}$, $d$ 변화 $0.1\,\text{nm}$ 에 전류 $10$ 배 변화.
- **핵합성**: 별 내부에서 양성자-양성자 쿨롱 장벽 터널링 → 태양 에너지의 원천.
- **터널 다이오드**: 반도체 접합에서 전자 터널링으로 음성 저항 특성.
- **효소 반응**: 수소 전달 반응에서 양성자 터널링이 반응 속도를 높임.

---

## 🔍 직관의 함정

**함정 1 — "터널링은 에너지 보존을 위반한다"**
장벽 속에서 입자의 에너지는 여전히 $E$ 다. 단지 $E < V_0$ 인 영역에서 운동 에너지가 "음수"($K = E - V_0 < 0$)처럼 보인다. 이것은 파동함수가 실수 지수 $e^{\pm\kappa x}$ 로 표현됨을 뜻하며, 에너지 보존 위반이 아니라 **고전적 운동량이 허수**가 되는 것이다.

**함정 2 — "터널링은 순간적이다"**
페이저 지연 시간(phase time) 측정에서 터널링 시간이 장벽 두께에 거의 무관해 보여 "초광속"이라는 오해가 생겼다. 그러나 이것은 신호 전송 속도가 아니라 파동 패킷 피크의 그룹 지연을 측정한 것이다. 정보는 초광속으로 전달되지 않는다.

**함정 3 — "WKB 는 항상 좋은 근사다"**
WKB 는 $\lambda_\text{dB}$ 가 퍼텐셜 변화 스케일보다 짧을 때, 즉 $|\nabla V| \ll k V$ 일 때 성립한다. **전환점** $E = V(x)$ 에서 $k \to 0$, 파장 $\lambda \to \infty$ 이므로 WKB 가 발산한다.

---

## ⚙️ 제1원리 유도

### 1. 직사각형 장벽의 정확한 풀이

$$V(x) = \begin{cases} 0 & x < 0 \\ V_0 & 0 \leq x \leq a \\ 0 & x > a \end{cases}, \quad 0 < E < V_0.$$

**영역 I** ($x < 0$): 진행파 + 반사파

$$\psi_\text{I} = A e^{ikx} + B e^{-ikx}, \quad k = \sqrt{2mE}/\hbar. \tag{1}$$

**영역 II** ($0 \leq x \leq a$): 실수 지수 (고전 금지 영역!)

$$\psi_\text{II} = C e^{\kappa x} + D e^{-\kappa x}, \quad \kappa = \sqrt{2m(V_0-E)}/\hbar > 0. \tag{2}$$

**영역 III** ($x > a$): 투과파만 (왼쪽으로 가는 파 없음)

$$\psi_\text{III} = F e^{ikx}. \tag{3}$$

### 2. 경계조건

$x = 0$ 에서 $\psi$ 와 $\psi'$ 의 연속:

$$A + B = C + D, \tag{4}$$

$$ik(A - B) = \kappa(C - D). \tag{5}$$

$x = a$ 에서:

$$Ce^{\kappa a} + De^{-\kappa a} = Fe^{ika}, \tag{6}$$

$$\kappa(Ce^{\kappa a} - De^{-\kappa a}) = ikFe^{ika}. \tag{7}$$

### 3. 투과율 $T = |F/A|^2$

(4)–(7)을 $F/A$ 에 대해 풀면 ($\kappa a \gg 1$ 극한):

$$T = \frac{|F|^2}{|A|^2} = \left[1 + \frac{(k^2+\kappa^2)^2}{4k^2\kappa^2}\sinh^2(\kappa a)\right]^{-1}. \tag{8}$$

$\kappa a \gg 1$ 이면 $\sinh(\kappa a) \approx \frac{1}{2}e^{\kappa a}$ 이므로:

$$\boxed{T \approx \frac{16k^2\kappa^2}{(k^2+\kappa^2)^2}\,e^{-2\kappa a} \sim e^{-2\kappa a}.} \tag{9}$$

투과율은 **장벽 두께 $a$ 에 지수적으로 감소**한다. $\square$

### 4. WKB 근사: 일반 장벽

퍼텐셜이 서서히 변하는 경우, $\psi = e^{iS/\hbar}$ 를 넣고 $\hbar$ 의 차수별로 전개 (→ Ch5-01). 고전 금지 영역 $V(x) > E$ 에서 국소 파수:

$$p(x) = \sqrt{2m(E-V(x))} \quad\text{(허수)}, \quad |p(x)| = \sqrt{2m(V(x)-E)}.$$

WKB 근사의 감쇠 인자:

$$\psi(x) \sim \exp\!\left(-\frac{1}{\hbar}\int_{x_1}^{x_2}|p(x')|dx'\right).$$

따라서 일반 장벽 ($x_1 < x < x_2$ 에서 $V > E$) 의 투과율:

$$\boxed{T \sim \exp\!\left(-\frac{2}{\hbar}\int_{x_1}^{x_2}|p(x)|dx\right) = e^{-2\Gamma},\quad \Gamma = \frac{1}{\hbar}\int_{x_1}^{x_2}\sqrt{2m(V(x)-E)}\,dx.} \tag{WKB}$$

$\square$

### 5. $\alpha$ 붕괴: 가모프 인자

$\alpha$ 입자 ($m_\alpha = 4u$, 전하 $q = 2e$) 가 핵번호 $Z$ 의 핵에서 탈출. 장벽: $r_1$ (핵 반지름) 에서 $r_2 = 2Ze^2/(4\pi\epsilon_0 E)$ (쿨롱 전환점):

$$V(r) = \frac{2Ze^2}{4\pi\epsilon_0 r} \quad (r > r_1).$$

가모프 인자:

$$\Gamma = \frac{1}{\hbar}\int_{r_1}^{r_2}\sqrt{2m_\alpha\!\left(\frac{2Ze^2}{4\pi\epsilon_0 r}-E\right)}dr.$$

$r_1 \ll r_2$ 극한에서 $\Gamma \approx \pi Z e^2/(\hbar v_\alpha) = \pi Z\alpha_\text{FS} c/v_\alpha$ ($\alpha_\text{FS} \approx 1/137$). 수명 $\tau \propto e^{2\Gamma}$.

**가이거-너털 법칙**: $\log\tau \propto Z/\sqrt{E_\alpha}$ — 실험 데이터와 정확히 일치. $\square$

### 6. WKB 의 경계: 전환점과 Airy 함수

전환점 $x_0$: $V(x_0) = E$ 에서 $p(x_0) = 0$, $\lambda \to \infty$, WKB 붕괴.

전환점 근방 $V(x) \approx E + F(x - x_0)$ (선형 근사):

$$\frac{d^2\psi}{dx^2} = \frac{2mF}{\hbar^2}(x - x_0)\,\psi.$$

$u = (2mF/\hbar^2)^{1/3}(x-x_0)$ 으로 치환하면 **Airy 방정식**:

$$\frac{d^2\psi}{du^2} = u\,\psi.$$

해: $\psi = c_1\,\text{Ai}(u) + c_2\,\text{Bi}(u)$. 물리적 해는 $\text{Ai}(u)$ (발산하지 않는 쪽).

Airy 함수의 점근 거동이 고전 허용 영역의 WKB 진행파와 금지 영역의 지수 감쇠를 이어주는 **연결 공식** 을 제공한다. $\square$

---

## 🧪 실험·관측 증거

| 현상 | WKB 예측 | 관측 |
|------|----------|------|
| $^{238}$U $\alpha$ 붕괴 수명 $4.47\times10^9\,\text{yr}$ | $T \propto e^{-2\Gamma}$, $\Gamma \approx 87$ | 오차 $<1$ 자릿수 내 |
| STM 전류 $I \propto e^{-2\kappa d}$ | $\kappa \approx 1\,\text{Å}^{-1}$ (금속) | $d$ 변화 $1\,\text{Å}$ 당 전류 $\times 7$–$10$ |
| 핵 $pp$ 융합 | 가모프 창 에너지 $\sim 15\,\text{keV}$ (태양 중심) | 태양 광도 계산 일치 |
| 터널 다이오드 I-V | 역방향 전압에서 음성 저항 피크 | Esaki, 1958 (노벨상 1973) |

---

## 🔬 경계

- **WKB 의 실패 — 전환점**: $E \approx V(x_0)$ 에서 국소 파장 $\lambda \propto 1/|p| \to \infty$. WKB 유효 조건 $|\hbar\,dp/dx| \ll p^2$ 가 무너진다. Airy 함수로 대체하고 연결 공식으로 두 WKB 해를 잇는다.
- **두꺼운 장벽 vs 얇은 장벽**: 식 (8)은 임의 두께에서 정확하다. WKB 식 (WKB)은 $\kappa a \gg 1$ 에서만 좋다. 얇은 장벽에서는 식 (8)의 전체 표현을 써야 한다.
- **다차원·비구형 장벽**: 3D 쿨롱 장벽은 각운동량 $\ell$ 이 WKB 인자에 추가 원심 장벽 $\hbar^2\ell(\ell+1)/(2mr^2)$ 을 더한다. 각운동량이 높을수록 터널링이 억제된다.
- **다체 효과**: 고체에서 전자-전자 상호작용, 페르미 에너지, 밴드 구조가 단순 장벽 투과 공식을 수정한다.

---

## 🧬 횡단 원리

- **WKB = 반고전 전개**: $\hbar \to 0$ 극한에서 위상 $S/\hbar$ 가 빠르게 진동 → 정류위상 원리 → 최소작용. WKB 는 이 극한으로 가는 첫 번째 보정이다 (→ Ch6-04, L0 approximation).
- **경로적분 관점**: 장벽 투과는 허수 시간 경로 (유클리드 경로적분) 의 기여다. 가모프 인자 $\Gamma = S_\text{instanton}/\hbar$ 로 해석된다 (→ Ch6-05, QFT instanton).
- **불확정성과의 연결**: 터널링은 불확정성 원리의 결과다. 위치가 장벽 내부로 확정되면 운동량 불확정성이 커져 장벽을 넘을 에너지가 순간적으로 "빌릴" 수 있다는 직관 (엄밀한 언어는 지수 감쇠지만).

---

## 🪜 창발

- **핵물리**: $\alpha$ 붕괴·핵분열·핵융합이 모두 쿨롱 장벽 터널링의 산물이다. 가모프 인자가 수명과 단면적을 지배한다.
- **천체물리·항성 에너지**: 태양 중심 온도($\sim 1.5\times10^7\,\text{K}$)에서 $pp$ 쿨롱 장벽을 넘을 확률은 $e^{-2\Gamma}$ 이 작지만, 가모프 창(Gamow window) 에너지에서 단면적이 최대가 되어 핵합성이 가능해진다 (→ astrophysics L4).
- **나노기술·STM**: 터널 전류의 지수 민감성이 STM 의 원자 분해능을 준다. 표면 원자 이미지의 배경이 이 공식이다.
- **양자 컴퓨터**: 조셉슨 접합(초전도체-절연체-초전도체)에서 쿠퍼 쌍의 터널링이 큐비트의 비선형성과 에너지 구조를 만들어낸다.

---

## 📐 예측·반증

| 예측 | 검증 방법 | 반증 기준 |
|------|----------|-----------|
| STM 전류 $I \propto e^{-2\kappa d}$ | 탐침 높이를 바꾸며 전류 측정 | 지수 의존성 이탈 |
| $\ln\tau_{\alpha} \propto Z/\sqrt{E_\alpha}$ (가이거-너털) | 다양한 핵의 $\alpha$ 수명 데이터 | 직선 관계 깨짐 |
| 두꺼운 장벽에서 $T \to 0$ | $V_0$ 또는 $a$ 증가에 따른 전류 감소 | 지수 의존성 포화 |
| WKB 가 전환점 근방 실패 | Airy 함수 대비 WKB 해 비교 | 전환점 근방에서 WKB 정확 |

### 실험 1 — 직사각형 장벽 투과율: 정확한 해 vs WKB

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.linalg import eigh

# ── 정확한 투과율 (식 8) ─────────────────────────────────────────
def T_exact(E, V0, a, hbar=1.0, m=1.0):
    """직사각형 장벽 E < V0 의 정확한 투과율"""
    k = np.sqrt(2*m*E) / hbar
    kappa = np.sqrt(2*m*np.maximum(V0-E, 1e-30)) / hbar
    # E < V0: 지수 감쇠
    sh = np.sinh(kappa*a)
    factor = (k**2 + kappa**2)**2 / (4*k**2*kappa**2)
    return 1.0 / (1.0 + factor * sh**2)

def T_wkb(E, V0, a, hbar=1.0, m=1.0):
    """WKB 투과율 (직사각형): T ≈ exp(-2κa)"""
    kappa = np.sqrt(2*m*np.maximum(V0-E, 1e-30)) / hbar
    pre = 16*E*(V0-E)/V0**2
    return pre * np.exp(-2*kappa*a)

# ── E 변화에 따른 T ─────────────────────────────────────────────
V0 = 5.0; a = 2.0
E_arr = np.linspace(0.05, V0-0.05, 500)
T_ex  = T_exact(E_arr, V0, a)
T_wb  = T_wkb(E_arr, V0, a)

fig, axes = plt.subplots(1, 3, figsize=(15, 5))

ax = axes[0]
ax.semilogy(E_arr, T_ex, '#6366f1', lw=2, label='정확한 해')
ax.semilogy(E_arr, T_wb, '#ef4444', lw=2, ls='--', label='WKB')
ax.axvline(V0, color='k', ls=':', alpha=0.5, label=f'$V_0={V0}$')
ax.set_xlabel('에너지 $E$'); ax.set_ylabel('투과율 $T$ (로그)')
ax.set_title(f'직사각형 장벽 투과율\n$V_0={V0}$, $a={a}$')
ax.legend(); ax.grid(True, alpha=0.3)

# ── a 변화에 따른 T ─────────────────────────────────────────────
ax = axes[1]
E0 = 2.0  # 고정 에너지
a_arr = np.linspace(0.1, 5.0, 200)
T_vs_a_ex = T_exact(E0, V0, a_arr)
T_vs_a_wb = T_wkb(E0, V0, a_arr)
kappa0 = np.sqrt(2*(V0-E0))

ax.semilogy(a_arr, T_vs_a_ex, '#6366f1', lw=2, label='정확한 해')
ax.semilogy(a_arr, T_vs_a_wb, '#ef4444', lw=2, ls='--', label='WKB: $e^{-2\\kappa a}$')
ax.semilogy(a_arr, np.exp(-2*kappa0*a_arr), 'k:', lw=1, label=f'$e^{{-2\\kappa a}}$, $\\kappa={kappa0:.2f}$')
ax.set_xlabel('장벽 두께 $a$'); ax.set_ylabel('투과율 $T$ (로그)')
ax.set_title(f'장벽 두께에 따른 $T$ (지수 감쇠)\n$E={E0}$, $V_0={V0}$')
ax.legend(); ax.grid(True, alpha=0.3)

# ── 가이거-너털: α 붕괴 수명 ─────────────────────────────────────
ax = axes[2]
# 단위: MeV, fm. α 입자 m=4u, 2e 전하
# 간소화: Gamow factor Γ = π Z e²/(ℏ vα)
# 데이터 (근사): Z=83(Bi) ~ Z=92(U), E_alpha 범위
Z_vals  = np.array([83,  84,  86,  88,  90,  92])
E_alpha = np.array([5.87, 5.30, 5.49, 5.79, 5.52, 4.27])  # MeV
log_tau = np.array([-7.0, -4.2, -3.7, -2.8, 5.0, 17.5])   # log10(s)

# WKB 예측: log T ∝ -Z/√E → log τ ∝ Z/√E
gamow = Z_vals / np.sqrt(E_alpha)
ax.scatter(gamow, log_tau, s=80, color='#6366f1', zorder=5)
# 선형 피팅
coeffs = np.polyfit(gamow, log_tau, 1)
g_fit = np.linspace(gamow.min()-1, gamow.max()+1, 100)
ax.plot(g_fit, np.polyval(coeffs, g_fit), 'k--', lw=2,
        label=f'$\\log\\tau = {coeffs[0]:.2f}(Z/\\sqrt{{E}}) + {coeffs[1]:.1f}$')
ax.set_xlabel('$Z / \\sqrt{E_\\alpha}$ (가모프 변수)')
ax.set_ylabel('$\\log_{10}(\\tau / \\text{s})$')
ax.set_title('가이거-너털 법칙 (α 붕괴)\n$\\log\\tau \\propto Z/\\sqrt{E}$ — WKB 예측')
ax.legend(fontsize=8); ax.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('tunneling.png', dpi=150, bbox_inches='tight')
plt.show()

# ── STM 전류 지수 의존성 ─────────────────────────────────────────
print("\n=== STM 전류 지수 의존성 ===")
kappa_stm = 1.0  # Å⁻¹ (금속 일함수 ~4eV)
for d_ang in [3.0, 4.0, 5.0, 6.0]:
    T = np.exp(-2*kappa_stm*d_ang)
    print(f"d = {d_ang} Å: T ∝ e^(-{2*kappa_stm*d_ang:.1f}) = {T:.3e}")
print(f"\nd = 3→4 Å 변화 시 T 비: {np.exp(-2*kappa_stm*3)/np.exp(-2*kappa_stm*4):.1f} 배")
```

### 실험 2 — Airy 함수: 전환점 근방의 파동함수

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.special import airy

# ── Airy 함수와 WKB 비교 ─────────────────────────────────────────
# 선형 퍼텐셜 V(x) = Fx, E = 0 → 전환점 x_0 = 0
F = 1.0  # 힘 (퍼텐셜 기울기)
x = np.linspace(-8, 4, 1000)

# Airy 함수 (정확한 해)
Ai, Aip, Bi, Bip = airy((F)**(1/3) * x)   # F=1, 단위 단순화

# WKB 해: x < 0 (고전 허용), x > 0 (고전 금지)
x_allow = x[x < -0.2]
x_forbid = x[x > 0.2]
psi_wkb_allow  = np.cos(2/3 * (-F*x_allow)**(3/2) - np.pi/4) / ((-F*x_allow)**(1/4)+1e-10)
psi_wkb_forbid = 0.5 * np.exp(-2/3 * (F*x_forbid)**(3/2)) / (F*x_forbid)**(1/4)

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

ax = axes[0]
ax.plot(x, Ai, '#6366f1', lw=2, label='Airy $\\mathrm{Ai}(x)$ (정확한 해)')
ax.plot(x_allow, psi_wkb_allow * 0.7, '#ef4444', lw=2, ls='--', label='WKB (허용 영역)')
ax.plot(x_forbid, psi_wkb_forbid * 0.7, '#10b981', lw=2, ls='--', label='WKB (금지 영역)')
ax.axvline(0, color='k', ls=':', alpha=0.5, label='전환점 $x_0=0$')
ax.fill_betweenx([-0.4, 0.6], 0, 4, alpha=0.08, color='#ef4444', label='고전 금지 영역')
ax.set_xlim(-8, 4); ax.set_ylim(-0.4, 0.6)
ax.set_xlabel('$x$'); ax.set_ylabel('$\\psi(x)$')
ax.set_title('Airy 함수 vs WKB\n전환점 근방에서 WKB 발산, Airy 가 올바름')
ax.legend(fontsize=8); ax.grid(True, alpha=0.3)

# ── 투과율의 에너지 의존성 (수치 스플릿-스텝) ─────────────────────
ax = axes[1]
V0_arr = [2.0, 5.0, 10.0]
E_scan = np.linspace(0.1, 12, 300)
a_bar = 1.5

for V0 in V0_arr:
    T_vals = np.array([T_exact(E, V0, a_bar) if E < V0 else
                       (lambda k: 1/(1+(V0**2*np.sin(np.sqrt(2*(E-V0))*a_bar)**2)/(4*E*(E-V0))))(
                           np.sqrt(2*(E-V0))) for E in E_scan])
    ax.semilogy(E_scan, T_vals, lw=2, label=f'$V_0={V0}$')
    ax.axvline(V0, lw=0.8, ls=':', alpha=0.5)

ax.set_xlabel('에너지 $E$'); ax.set_ylabel('투과율 $T$')
ax.set_title('장벽 투과율 $T(E)$\n$E < V_0$: 지수 감쇠, $E > V_0$: 공명 진동')
ax.legend(); ax.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('airy_wkb.png', dpi=150, bbox_inches='tight')
plt.show()
```

---

## 🤔 다음 질문

터널링에서 장벽 속의 지수 감쇠를 다뤘다. 이제 **퍼텐셜이 우물** 형태인 가장 중요한 계를 보자 — 조화진동자. 모든 퍼텐셜은 평형점 근방에서 포물선으로 근사되므로, 조화진동자는 물리학 전체의 빌딩블록이다.

→ **[5-5. 조화진동자](./05-harmonic-oscillator.md)**

---

## 📝 연습문제

**문제 1 (기초)** $V_0 = 10\,\text{eV}$, $a = 0.5\,\text{nm}$, $E = 5\,\text{eV}$ 인 전자 ($m = 9.11\times10^{-31}\,\text{kg}$) 에 대해 WKB 투과율 $T \approx e^{-2\kappa a}$ 를 계산하라. STM 에서 이 장벽 두께가 $1\,\text{Å}$ 변하면 투과율이 몇 배 바뀌는가?

<details>
<summary>해설 보기</summary>

$$\kappa = \frac{\sqrt{2m(V_0-E)}}{\hbar} = \frac{\sqrt{2\times9.11\times10^{-31}\times5\times1.6\times10^{-19}}}{1.055\times10^{-34}} \approx 1.15\times10^{10}\,\text{m}^{-1} = 1.15\,\text{Å}^{-1}.$$

$$T \approx e^{-2\times1.15\times5} = e^{-11.5} \approx 10^{-5}.$$

두께 $\Delta a = 0.1\,\text{nm} = 1\,\text{Å}$ 변화:

$$\frac{T(a+\Delta a)}{T(a)} = e^{-2\kappa\Delta a} = e^{-2\times1.15\times1} \approx e^{-2.3} \approx \frac{1}{10}.$$

두께가 $1\,\text{Å}$ 늘면 전류가 약 $10$ 분의 $1$ 로 줄어든다. 이것이 STM 의 원자 분해능의 근원이다. $\square$

</details>

---

**문제 2 (심화)** 직사각형 장벽 $E > V_0$ (위-장벽 통과) 에서 투과율은 $1$ 이 아니다. 식 (8) 에서 $\kappa \to ik'$ ($k' = \sqrt{2m(E-V_0)}/\hbar$) 으로 치환해 $T$ 를 구하라. 공명 조건 $T = 1$ 은 언제 성립하는가?

<details>
<summary>해설 보기</summary>

$E > V_0$: $\kappa \to ik'$, $\sinh(\kappa a) \to i\sin(k'a)$ 이므로:

$$T = \left[1 + \frac{(k^2-k'^2)^2}{4k^2k'^2}\sin^2(k'a)\right]^{-1}.$$

$T = 1$ 조건: $\sin(k'a) = 0 \implies k'a = n\pi$, 즉

$$a = \frac{n\pi\hbar}{\sqrt{2m(E-V_0)}} = \frac{n\lambda'}{2} \quad (n = 1,2,\ldots).$$

장벽 두께가 드브로이 파장의 반정수 배가 될 때 **공명 투과** $T = 1$ 가 발생한다. 이것이 Ramsauer-Townsend 효과다. $\square$

</details>

---

**문제 3 (논문 비평)** 가모프(Gamow, 1928)의 원논문 "Zur Quantentheorie des Atomkernes"는 터널링으로 $\alpha$ 붕괴 수명의 지수적 변이를 설명했다. 당시 이 결과가 혁명적이었던 이유를 기술하라. 현재 WKB 와 수치 계산을 비교했을 때, 어떤 원소의 수명에서 가장 큰 오차가 나타나며 그 이유는 무엇인가?

<details>
<summary>해설 보기</summary>

**혁명성**: 1928년 이전에는 $\alpha$ 붕괴 수명의 $10^{24}$ 배 범위(초단위 수명 ~ 지구 나이)를 설명할 이론이 없었다. 가모프는 슈뢰딩거 방정식과 WKB 로 $\log\tau \propto Z/\sqrt{E_\alpha}$ (가이거-너털 법칙)를 **유도** 해 냈다. 처음으로 핵 현상이 파동역학에서 도출된 것이다.

**수치 vs WKB 오차**: 가장 큰 오차는 **전환점 근방의 퍼텐셜이 빠르게 변하는 경우**, 특히 핵 반지름 $r_1$ 이 실제 핵-강한핵력 경계와 가까운 경우다. 중간 질량 핵 ($Z \sim 50$–$70$) 에서 핵반지름 불확실성이 $\pm 10\%$ 로, 수명 불확실성이 수십 배가 된다. 무거운 핵 ($Z > 90$) 에서는 쿨롱 장벽이 매우 높아 WKB 가 잘 성립한다. $\square$

</details>

---

🧩 **Principle** — 고전 금지 영역에서 슈뢰딩거 방정식의 해가 지수 감쇠 $e^{-\kappa x}$ 이고, WKB 일반화 $T \sim e^{-2\int|p|dx/\hbar}$ 가 성립한다.
🔬 **Boundary** — 전환점에서 WKB 가 발산하고 Airy 함수로 대체되며, 다체·상대론 영역에서 단순 장벽 공식이 무너진다.
🪜 **Emergence** — $\alpha$ 붕괴 수명·STM 분해능·태양 핵합성·조셉슨 큐비트가 모두 이 지수 감쇠에서 나온다.

---

<div align="center">

[◀ 이전: 우물과 장벽](./03-wells-barriers.md) · [🏠 README](../README.md) · [다음: 조화진동자 ▶](./05-harmonic-oscillator.md)

</div>

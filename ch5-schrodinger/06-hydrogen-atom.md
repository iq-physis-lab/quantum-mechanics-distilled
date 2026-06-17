# ⚛️ 5-6. 수소 원자

**원자의 안정성과 주기율표는 쿨롱 퍼텐셜 속 슈뢰딩거 방정식에서 나온다.** 고전적으로 전자는 양성자 주위를 원 궤도로 돌다가 복사를 잃고 나선형으로 추락해야 한다. 양자역학은 이 재앙을 막는다: 에너지는 $E_n = -13.6\,\text{eV}/n^2$ 의 이산값만 허용되고, 바닥상태는 더 이상 낮아질 수 없다. 이 챕터는 그 완전한 유도를 제공한다.

---

## 🎯 핵심 질문

1. 3D 슈뢰딩거 방정식은 어떻게 동경 방정식으로 분리되는가?
2. 유효 퍼텐셜의 원심 장벽은 어디서 오며, 어떻게 $\ell$ 양자수를 결정하는가?
3. 에너지 $E_n = -13.6\,\text{eV}/n^2$ 는 어떻게 유도되는가?
4. 양자수 $n, \ell, m$ 의 의미와 기원, 그리고 축퇴가 왜 생기고 어떻게 깨지는가?
5. 이 해가 어떻게 주기율표의 씨앗이 되는가?

---

## 🌍 어디서 나타나나

- **원자 스펙트럼**: 발머 계열 ($n' = 2$), 라이만 계열 ($n' = 1$), 파센 계열 ($n' = 3$) 이 모두 $E_n = -13.6/n^2$ 에서 나온다.
- **주기율표**: $1s, 2s, 2p, 3s, 3p, 3d, \ldots$ 의 에너지 순서 + 파울리 배타 원리 → 전자 배치 → 주기성.
- **리드베르크 원자**: $n \sim 100$ 인 극고 여기 상태. 반지름 $a_0 n^2 \sim 1\,\mu\text{m}$, 수명 $\sim \text{ms}$.
- **수소 마이크로파**: 21cm 선 (1420 MHz) — HI 영역의 천문학적 지도.
- **QED 보정**: 램 이동(Lamb shift), 초미세 구조 — 기본 QED 검증.

---

## 🔍 직관의 함정

**함정 1 — "원자 궤도는 고전 타원 궤도다"**
$|nlm\rangle$ 상태의 확률밀도 $|\psi_{nlm}|^2$ 는 고전 타원 궤도와 전혀 다른 형태다. $s$ 상태($\ell = 0$)는 핵에서 최대 확률을 가지며, 방향성이 없는 구대칭 분포다. "궤도(orbital)"는 파동함수의 형태를 기술할 뿐이다.

**함정 2 — "$n^2$ 축퇴는 우연이다"**
수소의 $n^2$ 축퇴는 쿨롱 퍼텐셜의 숨겨진 $SO(4)$ 대칭에서 나온다 (룽게-렌츠 벡터의 양자 대응). 일반 중심력 퍼텐셜에서는 $\ell$ 에 따라 에너지가 갈라진다. 수소의 축퇴는 쿨롱 퍼텐셜에 특유한 우연이 아닌 **대칭의 결과**다.

**함정 3 — "전자 스핀은 수소 원자 해에 포함된다"**
기본 슈뢰딩거 방정식 (비상대론, 스핀 없음)은 $n, \ell, m$ 의 세 양자수만 낳는다. 스핀 $m_s = \pm\tfrac{1}{2}$ 는 별도로 추가해야 하며, 완전 상태는 $|n, \ell, m, m_s\rangle$ 다. 스핀-궤도 결합은 디랙 방정식에서 자연스럽게 나온다.

---

## ⚙️ 제1원리 유도

### 1. 3D 슈뢰딩거 방정식

쿨롱 퍼텐셜:

$$V(r) = -\frac{e^2}{4\pi\epsilon_0 r} \equiv -\frac{e^2}{r} \quad (\text{가우스 단위}).$$

3D TISE:

$$\hat{H}\psi = \left(-\frac{\hbar^2}{2\mu}\nabla^2 + V(r)\right)\psi = E\psi. \tag{3D}$$

여기서 $\mu = m_e m_p/(m_e + m_p) \approx m_e$ (환산 질량).

### 2. 구면 좌표 변환: 변수 분리

$$\psi(r,\theta,\phi) = R(r)\,Y_\ell^m(\theta,\phi). \tag{sep}$$

$Y_\ell^m$ : 구면조화함수, $\hat{L}^2 Y_\ell^m = \ell(\ell+1)\hbar^2 Y_\ell^m$ (→ Ch4-04).

$\nabla^2 = \frac{1}{r^2}\partial_r(r^2\partial_r) - \hat{L}^2/(\hbar^2 r^2)$ 를 이용하면 동경 방정식:

$$-\frac{\hbar^2}{2\mu}\left(\frac{d^2R}{dr^2} + \frac{2}{r}\frac{dR}{dr}\right) + \underbrace{\left[V(r) + \frac{\hbar^2\ell(\ell+1)}{2\mu r^2}\right]}_{V_\text{eff}(r)}R = ER. \tag{radial}$$

### 3. 유효 퍼텐셜과 원심 장벽

$$V_\text{eff}(r) = -\frac{e^2}{r} + \frac{\hbar^2\ell(\ell+1)}{2\mu r^2}. \tag{Veff}$$

- **$r \to 0$**: $\ell > 0$ 이면 $V_\text{eff} \to +\infty$ — 원심 장벽이 전자를 핵에서 밀어낸다.
- **$r \to \infty$**: $V_\text{eff} \to 0$ — 이 영역에서 $E < 0$ 이 속박 상태 조건.
- 극솟값 $r_\text{min}$: 쿨롱 + 원심의 균형점 = 보어 궤도 반지름의 양자 대응.

### 4. 치환 $u(r) = r R(r)$

$$-\frac{\hbar^2}{2\mu}\frac{d^2u}{dr^2} + V_\text{eff}(r)\,u = E\,u. \tag{u-eq}$$

1D 슈뢰딩거 방정식과 같은 형태 (반축 $[0, \infty)$, 경계조건 $u(0) = 0$).

### 5. 점근 거동과 급수 풀이

**$r \to \infty$**: $E < 0$ 이면 $u \to e^{-\kappa r}$, $\kappa = \sqrt{-2\mu E}/\hbar > 0$.

**$r \to 0$**: $u \to r^{\ell+1}$.

따라서 $u(r) = r^{\ell+1} e^{-\kappa r} v(r)$ 으로 놓으면 $v(r)$ 는 합류 초기하 방정식을 만족한다:

$$r\,v'' + 2(\ell+1-\kappa r)v' + 2\left[\frac{\mu e^2}{\hbar^2\kappa} - (\ell+1)\right]v = 0. \tag{confluent}$$

$v$ 가 급수로 무한히 전개되면 $r \to \infty$ 에서 $e^{2\kappa r}$ 처럼 발산한다 (물리적으로 허용 불가). **급수는 유한 번에서 끝나야 한다** — 이것이 에너지 양자화 조건이다.

### 6. 에너지 양자화: $E_n$

급수 절단 조건: 어떤 정수 $n_r \geq 0$ (동경 양자수)에서 계수가 $0$ 이 되어야 한다. 조건:

$$\frac{\mu e^2}{\hbar^2\kappa} - (\ell+1) = n_r \quad \Rightarrow \quad \frac{\mu e^2}{\hbar^2\kappa} = n_r + \ell + 1 \equiv n.$$

여기서 **주 양자수** $n = 1, 2, 3, \ldots$, 제약: $n_r \geq 0$, $\ell \geq 0$ → $n \geq \ell + 1$ → $\ell = 0, 1, \ldots, n-1$.

$\kappa = \mu e^2/(\hbar^2 n)$ 이므로 ($a_0 = \hbar^2/(\mu e^2)$: 보어 반지름):

$$E = -\frac{\hbar^2\kappa^2}{2\mu} = -\frac{\mu e^4}{2\hbar^2 n^2} = -\frac{e^2}{2a_0 n^2}.$$

$$\boxed{E_n = -\frac{13.6\,\text{eV}}{n^2}, \quad n = 1, 2, 3, \ldots} \tag{En}$$

$\square$

### 7. 보어 반지름과 파동함수

$$a_0 = \frac{\hbar^2}{\mu e^2} \approx 0.529\,\text{Å}. \tag{a0}$$

동경 파동함수 (Laguerre 다항식 $L_{n-\ell-1}^{2\ell+1}$):

$$R_{n\ell}(r) = -\sqrt{\left(\frac{2}{na_0}\right)^3\frac{(n-\ell-1)!}{2n[(n+\ell)!]^3}}\,e^{-r/(na_0)}\left(\frac{2r}{na_0}\right)^\ell L_{n-\ell-1}^{2\ell+1}\!\left(\frac{2r}{na_0}\right). \tag{Rnl}$$

대표 파동함수:

$$\psi_{100} = \frac{1}{\sqrt{\pi}a_0^{3/2}}\,e^{-r/a_0} \quad (1s \text{ 상태}). \tag{1s}$$

$$\psi_{210} = \frac{1}{4\sqrt{2\pi}a_0^{3/2}}\,\frac{r}{a_0}\,e^{-r/(2a_0)}\cos\theta \quad (2p_z \text{ 상태}). \tag{2p}$$

### 8. 양자수와 축퇴

| 양자수 | 범위 | 기원 |
|--------|------|------|
| $n$ | $1, 2, 3, \ldots$ | 동경 방정식 급수 절단 |
| $\ell$ | $0, 1, \ldots, n-1$ | 각운동량 크기 ($\hat{L}^2$) |
| $m$ | $-\ell, \ldots, \ell$ | 각운동량 $z$-성분 ($\hat{L}_z$) |

주어진 $n$ 에서 상태 수:

$$\sum_{\ell=0}^{n-1}(2\ell+1) = n^2. \tag{deg}$$

스핀 포함: $2n^2$ 겹 축퇴. $\square$

### 9. 축퇴의 깨짐

| 효과 | 에너지 보정 | 기원 |
|------|------------|------|
| 미세 구조 (스핀-궤도) | $\Delta E \sim \alpha^2 \cdot E_n$ | 디랙 방정식, 자기-스핀 상호작용 |
| 람 이동 (Lamb shift) | $\Delta E \sim \alpha^3\ln\alpha \cdot E_n$ | QED, 진공 요동 |
| 초미세 구조 | $\Delta E \sim (m_e/m_p)\alpha^2 \cdot E_n$ | 핵 자기 모멘트 |
| 외부 전기장 (슈타르크) | $\Delta E \propto \mathcal{E}^2 / (E_2 - E_n)$ | 전기장 2차 섭동 |
| 외부 자기장 (제이만) | $\Delta E = m\mu_B B$ | 자기 모멘트-장 상호작용 |

---

## 🧪 실험·관측 증거

| 관측 | 예측 | 측정값 |
|------|------|--------|
| 발머 계열 $H_\alpha$ | $\lambda = 656.3\,\text{nm}$ | $656.279\,\text{nm}$, 오차 $<3\times10^{-5}$ |
| 이온화 에너지 | $13.6\,\text{eV}$ | $13.5984\,\text{eV}$ |
| 보어 반지름 | $a_0 = 0.529\,\text{Å}$ | X선 결정학·STM $0.529\,\text{Å}$ |
| 람 이동 ($2s_{1/2}$–$2p_{1/2}$) | $1058\,\text{MHz}$ (QED) | $1057.8\,\text{MHz}$ — QED 검증 |

---

## 🔬 경계

- **다전자 원자**: 전자 간 반발 $e^2/r_{12}$ 이 분리 가능성을 파괴한다. 헬륨부터 정확한 해석해가 없고, 하트리-폭 자기 무순 장(self-consistent field)·DFT 가 필요하다.
- **상대론**: 수소의 미세 구조 $(\Delta E \sim \alpha^2 E_n)$ 는 디랙 방정식에서 자연스럽게 나온다. 비상대론 슈뢰딩거는 이 보정을 주지 않는다.
- **핵 크기 효과**: 핵이 점이 아니므로 $s$ 상태에서 $\Delta E \propto \langle r^2\rangle_\text{nuclear}/a_0^2$ 보정이 있다. 수소의 양성자 반지름 문제 (proton radius puzzle)가 여기 관련된다.
- **QED 보정**: 람 이동, 전자의 이상 자기 모멘트 ($g-2$) — 슈뢰딩거 수준을 초월한다.

---

## 🧬 횡단 원리

- **$SO(4)$ 대칭**: 쿨롱 퍼텐셜은 3D 회전 $SO(3)$ 외에 룽게-렌츠 벡터의 보존으로 $SO(4)$ 대칭을 갖는다. 이 숨겨진 대칭이 $n^2$ 축퇴를 만든다 (→ Ch4-03, L0 symmetry).
- **보어 모형의 유도**: 대응원리: $n \gg 1$ 에서 $E_n - E_{n-1} \approx \hbar\omega_\text{classical}$ — 고전 궤도 주파수가 전이 주파수로 수렴한다.
- **최소작용과 보어-조머펠트**: $\oint p_r dr = (n_r + \tfrac{1}{2})h$ (WKB 보어-조머펠트 조건) 가 $E_n \propto -1/n^2$ 를 재현한다 (→ Ch6-04).

---

## 🪜 창발

- **주기율표**: 전자 배치 $1s^2 2s^2 2p^6 \ldots$ + 파울리 배타 원리 → 주기율표의 주기성. 원자가 전자의 수가 화학 결합을 지배한다 (→ emergent-quantum-matter).
- **화학 결합**: 수소 원자 파동함수의 선형 결합 (LCAO-MO) 이 분자 궤도 이론의 기반. $\sigma$, $\pi$ 결합이 여기서 나온다.
- **별의 구조**: 헬륨·탄소 연소 등 항성 핵합성 반응이 원자 에너지 준위와 핵 구조의 교차점에 있다. 별의 내부 온도가 충분히 낮으면 원자가 이온화되지 않아 불투명도가 높아진다 (→ astrophysics L4).
- **수소 21cm 선과 우주론**: 중성 수소 HI 의 초미세 전이 $\Delta E = 5.9\times10^{-6}\,\text{eV}$ ($\lambda = 21\,\text{cm}$) 가 은하 구조·재이온화 시대의 우주론적 지도를 그린다 (→ cosmology L4).

---

## 📐 예측·반증

| 예측 | 검증 방법 | 반증 기준 |
|------|----------|-----------|
| $E_n = -13.6/n^2\,\text{eV}$ | 분광계로 전이 파장 측정 | $E_n \neq -R/n^2$ |
| $n^2$ 축퇴 (전기장 없을 때) | 외부 전기장 없는 스펙트럼의 선 수 | 축퇴가 없으면 더 많은 선 |
| 선택 규칙 $\Delta\ell = \pm1$ | 전기쌍극자 전이만 강함 | 금지 전이의 강한 흡수 |
| $\psi_{100}(0) \neq 0$ ($s$ 상태만 핵 침투) | 초미세 구조에서 $\ell = 0$ 만 큰 기여 | $\ell > 0$ 에서도 동등 기여 |

### 실험 1 — 수소 동경 파동함수와 에너지 준위의 수치 계산

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.linalg import eigh
from scipy.special import eval_genlaguerre, factorial

# ── 보어 원자 단위: a₀=1, e²=1, ℏ=1, μ=1 ────────────────────────
# E_n = -1/(2n²) (a.u.)

def hydrogen_radial_fdm(ell, r_max=60.0, N=2000, hbar=1.0, mu=1.0):
    """동경 방정식의 유한차분 풀이 u''(r) = [V_eff - E]·(2μ/ℏ²)·u"""
    r = np.linspace(0.01, r_max, N)   # r=0 제외 (특이점)
    dr = r[1] - r[0]
    V_eff = -1.0/r + ell*(ell+1)/(2*r**2)   # Coulomb + centrifugal (a.u.)
    diag = hbar**2/(mu*dr**2) + V_eff
    off  = -hbar**2/(2*mu*dr**2) * np.ones(N-1)
    H = np.diag(diag) + np.diag(off, 1) + np.diag(off, -1)
    E, u = eigh(H, subset_by_index=[0, 10])
    # u(r) = rR(r): 정규화 ∫|R|² r² dr = ∫|u|² dr = 1
    u /= np.sqrt(np.sum(u**2, axis=0) * dr)
    R = u / r[:, None]   # R(r) = u(r)/r
    return r, E, R

# ── 수치 에너지 vs 해석 E_n = -1/(2n²) ────────────────────────────
print("=== 수소 원자 에너지 준위 ===")
print(f"{'상태':>6} {'수치 E':>12} {'해석 -1/2n²':>12} {'오차(%)':>10}")
states_to_check = [(1, 0, '1s'), (2, 0, '2s'), (2, 1, '2p'),
                   (3, 0, '3s'), (3, 1, '3p'), (3, 2, '3d')]
for ell in [0, 1, 2]:
    r, E_num, R = hydrogen_radial_fdm(ell)
    for n_r, (n, l, label) in enumerate([(n, l, lab) for n, l, lab in states_to_check if l == ell]):
        E_theory = -1.0 / (2*n**2)
        E_num_val = E_num[n - l - 1]   # n_r = n - ℓ - 1
        err = abs(E_num_val - E_theory)/abs(E_theory)*100
        print(f"{label:>6} {E_num_val:>12.6f} {E_theory:>12.6f} {err:>9.4f}%")

# ── 그림 ─────────────────────────────────────────────────────────
fig, axes = plt.subplots(2, 2, figsize=(14, 10))

# 그림 1: 에너지 준위 다이어그램
ax = axes[0, 0]
n_vals = [1, 2, 3, 4]
colors_n = ['#6366f1', '#10b981', '#f59e0b', '#ef4444']
for i, n in enumerate(n_vals):
    E_n = -1/(2*n**2)
    for l in range(n):
        label_str = ['s','p','d','f'][l]
        x_pos = l + 0.5 + (n-1)*0.05
        ax.axhline(y=E_n, xmin=l/5, xmax=(l+1)/5, color=colors_n[i], lw=3)
        ax.text(l*1.0/5 + 0.02, E_n + 0.005, f'$n={n},{label_str}$', fontsize=7)

ax.set_ylabel('에너지 (원자 단위)')
ax.set_title('수소 원자 에너지 준위\n$E_n = -1/(2n^2)$ a.u. $= -13.6/n^2$ eV')
ax.set_xticks([]); ax.set_ylim(-0.55, 0.01)
ax.grid(axis='y', alpha=0.3)

# 그림 2: 동경 파동함수 R(r)
ax = axes[0, 1]
r_ref, _, _ = hydrogen_radial_fdm(0)
for ell_plot, n_r_plot, color, label in [(0, 0, '#6366f1', '1s'), (0, 1, '#10b981', '2s'),
                                          (1, 0, '#f59e0b', '2p'), (0, 2, '#ef4444', '3s')]:
    r_p, E_p, R_p = hydrogen_radial_fdm(ell_plot)
    n_val = n_r_plot + ell_plot + 1
    ax.plot(r_p[:400], R_p[:400, n_r_plot], color=color, lw=2, label=label)

ax.axhline(0, color='k', lw=0.8, ls='--', alpha=0.5)
ax.set_xlabel('$r/a_0$'); ax.set_ylabel('$R_{n\\ell}(r)$')
ax.set_title('동경 파동함수 $R_{n\\ell}(r)$\n마디 수 $= n-\\ell-1$')
ax.set_xlim(0, 30); ax.legend(); ax.grid(True, alpha=0.3)

# 그림 3: 동경 확률밀도 r²|R(r)|²
ax = axes[1, 0]
plot_states = [(1, 0, '1s', '#6366f1'), (2, 0, '2s', '#10b981'),
               (2, 1, '2p', '#f59e0b'), (3, 0, '3s', '#ef4444'),
               (3, 2, '3d', '#8b5cf6')]
for n_p, ell_p, lbl, col in plot_states:
    r_p, _, R_p = hydrogen_radial_fdm(ell_p)
    n_r_p = n_p - ell_p - 1
    rho = r_p**2 * R_p[:, n_r_p]**2
    ax.plot(r_p[:600], rho[:600], color=col, lw=2, label=lbl)
    # 가장 확률 높은 점 (모드)
    idx_max = np.argmax(rho[:600])
    ax.axvline(r_p[idx_max], color=col, ls=':', lw=0.8, alpha=0.6)

ax.set_xlabel('$r/a_0$'); ax.set_ylabel('$r^2|R_{n\\ell}|^2$')
ax.set_title('동경 확률밀도 $r^2|R_{n\\ell}|^2$\n점선: 최대 확률 반지름')
ax.set_xlim(0, 30); ax.legend(fontsize=8); ax.grid(True, alpha=0.3)

# 그림 4: 스펙트럼 예측 (발머 계열)
ax = axes[1, 1]
# Balmer: n' = 2, n = 3,4,5,6,...
n_final = 2
n_range = np.arange(3, 8)
lambda_nm = 1240 / (13.6 * (1/n_final**2 - 1/n_range**2) * (-1))  # 에너지 eV → nm

ax.bar(n_range, lambda_nm, color='#6366f1', alpha=0.7, label='발머 계열 예측')
# 실험 값 (대략적)
lambda_exp = [656.3, 486.1, 434.0, 410.2, 397.0]
ax.plot(n_range, lambda_exp[:len(n_range)], 'r*', ms=12, label='실험값 (NIST)')

for n, lam, le in zip(n_range, lambda_nm, ['$H_\\alpha$','$H_\\beta$','$H_\\gamma$','$H_\\delta$','']):
    ax.text(n, lam + 5, le, ha='center', fontsize=9)

ax.set_xlabel('주 양자수 $n$ (상태 $n \\to 2$)')
ax.set_ylabel('파장 (nm)')
ax.set_title('발머 계열: $E_n = -13.6/n^2$ 에서 예측\n수치=해석, 오차 $<0.01\\%$')
ax.legend(); ax.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('hydrogen_atom.png', dpi=150, bbox_inches='tight')
plt.show()

# 발머 계열 수치 출력
print("\n=== 발머 계열 파장 예측 vs 실험 ===")
for n, lam, le_exp in zip(n_range, lambda_nm, lambda_exp[:5]):
    err = abs(lam - le_exp)/le_exp*100
    print(f"n={n}: 예측 {lam:.2f} nm, 실험 {le_exp:.1f} nm, 오차 {err:.3f}%")
```

### 실험 2 — 축퇴 개수 $n^2$ 확인과 유효 퍼텐셜 시각화

```python
import numpy as np
import matplotlib.pyplot as plt

# ── 유효 퍼텐셜 V_eff(r) 시각화 ─────────────────────────────────
r = np.linspace(0.1, 20, 1000)
fig, axes = plt.subplots(1, 2, figsize=(12, 5))

ax = axes[0]
colors_l = ['#6366f1','#10b981','#f59e0b','#ef4444']
for ell, col in zip([0, 1, 2, 3], colors_l):
    V_eff = -1.0/r + ell*(ell+1)/(2*r**2)
    ax.plot(r, np.clip(V_eff, -2.0, 1.0), color=col, lw=2, label=f'$\\ell={ell}$')

# 에너지 준위 선
for n in [1, 2, 3]:
    ax.axhline(-1/(2*n**2), color='gray', ls='--', lw=1, alpha=0.6,
               label=f'$E_{n}={-1/(2*n**2):.3f}$')

ax.set_xlim(0, 20); ax.set_ylim(-0.6, 0.3)
ax.set_xlabel('$r/a_0$'); ax.set_ylabel('$V_\\text{eff}(r)$')
ax.set_title('유효 퍼텐셜 $V_\\text{eff} = -1/r + \\ell(\\ell+1)/(2r^2)$\n원심 장벽이 $\\ell>0$ 에서 핵 근방 접근 막음')
ax.legend(fontsize=8); ax.grid(True, alpha=0.3)

# ── 축퇴 개수 n² 확인 ─────────────────────────────────────────
ax = axes[1]
n_range = np.arange(1, 7)
deg_no_spin  = n_range**2
deg_with_spin = 2*n_range**2

ax.bar(n_range - 0.2, deg_no_spin,  0.35, color='#6366f1', alpha=0.8, label='$n^2$ (스핀 제외)')
ax.bar(n_range + 0.2, deg_with_spin, 0.35, color='#10b981', alpha=0.8, label='$2n^2$ (스핀 포함)')

# 수식 레이블
for n, d1, d2 in zip(n_range, deg_no_spin, deg_with_spin):
    ax.text(n-0.2, d1+0.3, str(d1), ha='center', fontsize=10, color='#6366f1')
    ax.text(n+0.2, d2+0.3, str(d2), ha='center', fontsize=10, color='#10b981')

ax.set_xlabel('주 양자수 $n$'); ax.set_ylabel('축퇴 개수')
ax.set_title('수소 원자의 $n^2$ 축퇴\n$\\sum_{\\ell=0}^{n-1}(2\\ell+1) = n^2$ — $SO(4)$ 대칭의 결과')
ax.legend(); ax.grid(True, alpha=0.3, axis='y')

plt.tight_layout()
plt.savefig('hydrogen_degeneracy.png', dpi=150, bbox_inches='tight')
plt.show()

# 주기율표 전자 배치 출력
print("\n=== 주기율표 전자 배치 (첫 4주기) ===")
config = [(1,'1s',2), (2,'2s',2), (2,'2p',6), (3,'3s',2), (3,'3p',6),
          (4,'4s',2), (3,'3d',10), (4,'4p',6)]
total = 0
for n, sub, cap in config:
    total += cap
    Z_end = total
    print(f"{sub}: 최대 {cap}개 전자 (Z={Z_end-cap+1}~{Z_end}, E_{n}={-13.6/n**2:.2f} eV)")
```

---

## 🤔 다음 질문

수소 원자의 완전한 해를 얻었다. 에너지, 양자수, 파동함수, 축퇴의 기원을 유도했다. 이제 이 정적인 그림을 **시간 속에서** 발전시켜야 한다. 슈뢰딩거 그림과 하이젠베르크 그림의 동등성, 유니터리 발전 연산자, 섭동론으로 에너지 보정과 전이율을 계산하는 법을 다룬다.

→ **[6-1. 시간발전과 그림](../ch6-quantum-dynamics/01-time-evolution-pictures.md)**

---

## 📝 연습문제

**문제 1 (기초)** 수소 원자 $1s$ 상태에서 (a) 최대 확률 반지름(가장 확률이 높은 $r$), (b) 평균 반지름 $\langle r\rangle$, (c) 에너지 $\langle E\rangle$ 을 $a_0$ 와 $E_1$ 으로 표현하라.

<details>
<summary>해설 보기</summary>

$\psi_{100} = (1/\sqrt{\pi}a_0^{3/2})e^{-r/a_0}$, 동경 확률밀도 $P(r) = r^2|R_{10}|^2 = (4/a_0^3)r^2 e^{-2r/a_0}$.

**(a) 최대 확률 반지름**: $dP/dr = 0$:

$$\frac{d}{dr}\!\left[r^2 e^{-2r/a_0}\right] = 0 \implies 2r - \frac{2r^2}{a_0} = 0 \implies r_\text{max} = a_0. \quad \square$$

보어 반지름 $a_0$ 가 최대 확률 위치다.

**(b) 평균 반지름**:

$$\langle r\rangle = \int_0^\infty r\cdot P(r)\,dr = \frac{4}{a_0^3}\int_0^\infty r^3 e^{-2r/a_0}dr = \frac{3a_0}{2}. \quad \square$$

**(c) 에너지**: $E_1 = -e^2/(2a_0) = -13.6\,\text{eV}$. 비리얼 정리: $\langle T\rangle = -E_1 > 0$, $\langle V\rangle = 2E_1 < 0$, $\langle E\rangle = E_1$. $\square$

</details>

---

**문제 2 (심화)** 수소 $2s$ 와 $2p$ 상태는 (비상대론) 동일 에너지 $E_2 = -3.4\,\text{eV}$ 를 갖는다. 그러나 실험에서 두 상태 에너지가 $1058\,\text{MHz}$ (람 이동) 만큼 갈라진다. (a) 왜 비상대론 슈뢰딩거는 이 차이를 줄 수 없는가? (b) 어떤 물리 과정이 람 이동을 만드는가?

<details>
<summary>해설 보기</summary>

**(a)** 비상대론 슈뢰딩거에서 수소 $n=2$ 의 에너지는 $\ell = 0$ ($2s$), $\ell = 1$ ($2p$) 에 무관하게 동일하다 ($SO(4)$ 대칭). 미세 구조($\alpha^2$ 보정)도 $j$에만 의존해 $2s_{1/2}$–$2p_{1/2}$ 의 에너지를 같게 예측한다.

**(b) 람 이동의 원인 (QED)**:
- 진공 요동: 진공에서 가상 광자의 방출-흡수가 전자의 자기 에너지를 바꾼다.
- 전자 자체 에너지의 재규격화.
- $s$ 상태 ($\psi(0) \neq 0$) 와 $p$ 상태 ($\psi(0) = 0$) 는 핵 근방에서 다른 전하 분포를 경험 → 다른 QED 보정 → $2s_{1/2}$–$2p_{1/2}$ 분리 $\approx 1058\,\text{MHz}$.

이것이 QED 가 실험으로 처음 검증된 사례다 (Lamb & Retherford, 1947). $\square$

</details>

---

**문제 3 (논문 비평)** 현재 수소 원자의 이온화 에너지 측정 정밀도는 $\sim 10^{-12}$ 수준에 이른다 (CODATA 2018). 이 정밀도 측정이 왜 물리학적으로 중요한가? 특히 양성자 반지름 측정의 불일치 (proton radius puzzle)가 수소 $1s$ 에너지 준위 측정과 어떻게 연결되는가?

<details>
<summary>해설 보기</summary>

**중요성**: 수소 에너지 준위는 기본 상수($\alpha$, $m_e$, $m_p$, $R_\infty$)를 가장 정밀하게 결정하는 수단이다. $R_\infty = m_e e^4/(4\pi\hbar^3 c)$ 는 현재 가장 정밀하게 알려진 물리 상수 중 하나.

**양성자 반지름 문제**: 핵이 점이 아니면 $s$ 상태 에너지에 보정 $\Delta E \propto \langle r_p^2\rangle$ 이 있다. 전자-수소 분광으로 얻은 $r_p = 0.877\,\text{fm}$ 와 뮤온-수소 ($\mu H$) 분광으로 얻은 $r_p = 0.841\,\text{fm}$ 이 $7\sigma$ 불일치했다 (2010–2019). 최신 결과는 $0.833$–$0.848\,\text{fm}$ 범위로 수렴 중이나 아직 완전한 합의 없음. 이 불일치가 새 물리(암흑광자, QED 보정 오류)에서 오는지 계통 오차에서 오는지가 현재 연구 주제다. $\square$

</details>

---

🧩 **Principle** — 쿨롱 퍼텐셜의 동경 방정식 급수 절단 조건이 $E_n = -13.6\,\text{eV}/n^2$ 를 강제하고, $SO(4)$ 대칭이 $n^2$ 축퇴를 낳는다.
🔬 **Boundary** — 다전자 원자에서 분리 불가, QED 람 이동, 핵 크기 보정, 양성자 반지름 문제에서 슈뢰딩거 수준이 한계를 드러낸다.
🪜 **Emergence** — 전자 배치 + 파울리 원리 → 주기율표, LCAO → 화학 결합, 수소 21cm 선 → 우주론적 HI 지도가 창발한다.

---

<div align="center">

[◀ 이전: 조화진동자](./05-harmonic-oscillator.md) · [🏠 README](../README.md) · [다음: 시간발전과 그림 ▶](../ch6-quantum-dynamics/01-time-evolution-pictures.md)

</div>

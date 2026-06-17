# ⚛️ 4. 이중슬릿

리처드 파인만은 이중슬릿 실험을 "양자역학의 심장에 있는 유일한 미스터리"라고 불렀다. 모든 양자 역설 — 중첩, 측정, 경로, 간섭 — 이 이 하나의 실험 안에 응축되어 있다.

---

## 🎯 핵심 질문

단 하나의 전자(또는 광자)가 이중슬릿을 통과할 때 왜 간섭 무늬가 나타나는가? "어느 슬릿을 통과했는가"를 알아내려 하면 왜 간섭이 사라지는가? 그리고 가장 근본적인 질문: 진폭의 합 $|\psi_1 + \psi_2|^2$과 확률의 합 $|\psi_1|^2 + |\psi_2|^2$의 차이는 무엇이며, 그 차이가 왜 양자역학의 핵심인가?

---

## 🌍 어디서 나타나나

- **전자 이중슬릿** (Jönsson, 1961; Tonomura et al., 1989): 단일 전자를 하나씩 보내도 장기간 축적하면 간섭 무늬가 나타난다.
- **원자 이중슬릿** (Carnal & Mlynek, 1991): 헬륨 원자도 이중슬릿에서 간섭한다.
- **분자 이중슬릿** (C$_{60}$, 차일링거 그룹, 1999): 축구공 모양의 풀러렌이 간섭 무늬를 만든다.
- **광자 이중슬릿**: 빛을 매우 약하게 조여 광자를 하나씩 보내도 축적하면 간섭 무늬가 나온다.
- **중성자 이중슬릿**: 중성자도 마찬가지. 이것은 단지 전자에 국한된 현상이 아니다.

---

## 🔍 직관의 함정

**함정 1 — "전자가 두 슬릿을 동시에 통과한다"**: 이 말은 맞기도 하고 틀리기도 하다. 어느 경로를 통과했는지 *측정하지 않는다면*, 전자는 두 슬릿 모두를 통과한 것처럼 행동한다. 그러나 측정하면 반드시 하나의 슬릿만 통과한다. "동시에 두 슬릿을 통과한다"는 말은 측정 이전 상태에서만 의미가 있다.

**함정 2 — "전자는 작아서 슬릿에 부딪혀 간섭이 생긴다"**: 전자의 크기가 간섭의 원인이 아니다. 광자도 (크기가 없어도) 동일하게 간섭한다. 중요한 것은 두 경로의 *진폭의 합*이다.

**함정 3 — "어느 슬릿인지 모르기 때문에 간섭이 생긴다"**: 절반만 맞다. 단순히 "모르는 것"이 아니라, 어떤 원리적인 방법으로도 경로를 알 수 없을 때 간섭이 생긴다. 만약 경로 정보가 우주 어딘가에 기록된다면(비록 우리가 보지 않더라도) 간섭이 사라진다. 이것이 "관측"의 물리적 의미다.

**함정 4 — "이것은 파동이기 때문이다 — 파동은 간섭한다"**: 맞지만 불완전하다. 핵심은 전자가 **파동처럼** 전파되지만 **점**으로 검출된다는 것이다. 단일 전자를 검출할 때는 항상 하나의 점으로 나타난다. 간섭 무늬는 많은 검출 사건의 *통계적 분포*다. 이것이 고전 파동의 간섭과 근본적으로 다른 점이다.

---

## ⚙️ 제1원리 유도

### 진폭의 합 vs 확률의 합

슬릿 1과 슬릿 2가 있다. 슬릿 $j$에서 스크린의 점 $x$까지의 전파 진폭을 $\psi_j(x)$라 하자.

**고전 파동 (빛의 세기)**: 두 파동이 중첩되면 세기는

$$I(x) = |\psi_1(x) + \psi_2(x)|^2 = |\psi_1|^2 + |\psi_2|^2 + 2\text{Re}(\psi_1^* \psi_2)$$

마지막 항 $2\text{Re}(\psi_1^* \psi_2)$이 **간섭항**이다.

**고전 입자 (총알, 모래알)**: 각 입자는 하나의 슬릿만 통과한다. 도착 확률은

$$P(x) = P_1(x) + P_2(x) = |\psi_1|^2 + |\psi_2|^2$$

간섭항이 **없다**.

**양자 입자**: 어느 슬릿인지 모를 때 (경로 정보 없음):

$$P(x) = |\psi_1(x) + \psi_2(x)|^2 \quad \text{(진폭의 합, 그 후 제곱)}$$

어느 슬릿인지 알 때 (경로 정보 있음):

$$P(x) = |\psi_1(x)|^2 + |\psi_2(x)|^2 \quad \text{(확률의 합)}$$

이것이 **양자 간섭의 핵심**이다. 경로 정보가 없으면 진폭을 더하고 나서 제곱한다. 경로 정보가 있으면 확률을 직접 더한다. $\square$

---

### 이중슬릿 간섭 무늬 계산

두 슬릿의 간격 $d$, 스크린까지의 거리 $L$, 파장 $\lambda = h/p$.

슬릿 1의 진폭: $\psi_1(x) = A e^{ikr_1}$, 슬릿 2의 진폭: $\psi_2(x) = A e^{ikr_2}$.

$r_1 \approx \sqrt{L^2 + (x - d/2)^2} \approx L + \frac{(x-d/2)^2}{2L}$,

$r_2 \approx L + \frac{(x+d/2)^2}{2L}$ (파락시알 근사).

경로차: $\delta = r_2 - r_1 \approx \frac{xd}{L}$.

$$\psi_1 + \psi_2 = Ae^{ikr_1}(1 + e^{ik\delta}) = Ae^{ikr_1}(1 + e^{ikxd/L})$$

$$P(x) = |\psi_1 + \psi_2|^2 = |A|^2\left|1 + e^{ikxd/L}\right|^2 = 4|A|^2\cos^2\left(\frac{\pi xd}{\lambda L}\right)$$

보강 간섭 조건: $xd/(\lambda L) = n$, 즉 $x_n = n\lambda L/d$.

소멸 간섭 조건: $x_n = (n + \frac{1}{2})\lambda L/d$.

간격 $\Delta x = \lambda L/d$ — 파장이 길수록, 슬릿 간격이 작을수록, 스크린이 멀수록 무늬 간격이 커진다. $\square$

---

### 경로 측정과 간섭 소멸: 보완성 원리

슬릿 가까이에 "경로 탐지기"를 설치한다고 하자. 전자가 어느 슬릿을 지나는지 알아내려면 탐지기가 전자와 상호작용해야 한다. 이 상호작용은 전자의 파동함수에 변화를 준다.

더 정밀하게: 탐지기가 전자의 경로 정보를 얻으면, 전자의 상태와 탐지기의 상태가 **얽힌다(entangled)**:

$$|\psi\rangle = \psi_1|D_1\rangle + \psi_2|D_2\rangle$$

여기서 $|D_j\rangle$은 "전자가 슬릿 $j$를 통과했다"는 탐지기 상태다.

스크린에서의 확률밀도:

$$P(x) = |\langle x|\psi\rangle|^2 = |\psi_1(x)|^2\langle D_1|D_1\rangle + |\psi_2(x)|^2\langle D_2|D_2\rangle + 2\text{Re}[\psi_1^*(x)\psi_2(x)\langle D_1|D_2\rangle]$$

탐지기 상태가 직교($\langle D_1|D_2\rangle = 0$)이면 — 경로를 완전히 구별할 수 있으면 — 간섭항이 사라진다:

$$P(x) = |\psi_1(x)|^2 + |\psi_2(x)|^2$$

탐지기 상태가 같음($\langle D_1|D_2\rangle = 1$)이면 — 경로를 전혀 알 수 없으면 — 원래 간섭 무늬가 유지된다.

이것이 **보어의 상보성 원리**: 경로 정보와 간섭 무늬는 *상보적*이다. 하나를 얻으면 다른 하나를 잃는다. 이 상보성은 불확정성 원리의 또 다른 표현이다. $\square$

---

### 불확정성 원리와의 연결

슬릿 폭 $a$를 통과하는 전자에 대해: 위치 불확정성 $\Delta y \sim a$이면 운동량 불확정성 $\Delta p_y \geq \hbar/(2a)$.

이것이 단일슬릿 회절을 낳는다. 이중슬릿 간섭과 단일슬릿 회절의 조합이 실제 패턴을 결정한다.

경로를 알아내려면 전자에 광자를 쪼여 어느 슬릿인지 확인한다. 이때 광자와 전자의 충돌로 $\Delta p_y \sim h/\lambda_\text{photon}$만큼 운동량 교란이 생긴다. 간섭 무늬를 유지하려면 이 교란이 슬릿 간격에 비해 작아야 한다: $\Delta p_y \ll h/d$, 즉 $\lambda_\text{photon} \gg d$.

그러나 광자 파장이 $d$보다 크면 어느 슬릿인지 구별할 수 없다. 경로를 알아내는 것과 간섭을 유지하는 것이 동시에 불가능하다 — 불확정성 원리의 직접적 귀결. $\square$

---

## 🧪 실험·관측 증거

**토노무라 실험(1989)**: 단일 전자를 1000개, 10000개, 100000개 축적할수록 처음에는 무작위 점들이었다가 점차 간섭 무늬가 나타난다. 이것은 각 전자 하나하나가 파동처럼 전파되지만 점으로 검출됨을 보인다. 이 실험의 영상은 양자역학의 가장 직관적인 증거 중 하나다.

**지연 선택 실험** (Wheeler's delayed choice, 자크 등 2007): 광자가 슬릿을 통과한 *후에* 어느 경로인지 알아낼지 말지를 결정해도 간섭 무늬의 유무가 그에 따라 결정된다. 즉 미래의 측정 선택이 현재의 검출 패턴에 영향을 준다.

**양자 지우개 실험** (Kim et al., 2000): 경로 정보를 얻었다가 나중에 "지우면" 간섭이 복원된다. 단, 지우지 않은 사건들과 분리해서 보았을 때만.

**어느-경로 실험의 한계**: 도어 & 슐만(1998): 전자가 슬릿을 통과하는 순간 전혀 교란 없이(운동량 전달 없이) 어느 슬릿인지 알 수 있다면? — 이론적으로 불가능함이 증명되었다. 상보성은 단순한 기술적 한계가 아니라 원리다.

---

## 🔬 경계

- **결잃음 한계**: 분자 이중슬릿 실험에서 주변 기체 분자와 충돌시키면 간섭이 사라진다. 분자량이 클수록 더 빨리 결잃음이 일어난다. 이것이 왜 거시 물체에서 간섭을 볼 수 없는지의 실질적 이유다(Ch3-05, entanglement-measurement).
- **이중슬릿 미시역학**: 전자가 어느 슬릿을 통과했는지는 *어떤 의미에서도* 정해져 있지 않다 — 측정 전에는. 이것은 해석에 따라 다르게 기술된다: 코펜하겐(측정 전 물음 무의미), 다세계(두 가지 결과가 모두 다른 분기에), 파일럿파(드브로이-봄, 전자는 하나의 슬릿, 파동이 다른 슬릿도 통과).
- **고체 내부의 전자**: 결정 속 전자는 드브로이 파동을 가지며 결정 격자의 모든 원자에 의해 산란된다. 이것이 에너지 밴드 구조(블로흐 정리)의 기원이다 — 이중슬릿의 무한한 반복(emergent-quantum-matter).

---

## 🧬 횡단 원리

- **경로 적분**: 파인만의 경로 적분(Ch6-05)은 이중슬릿의 직접적 일반화다. "입자가 시작점에서 끝점까지 가는 가능한 모든 경로에 진폭 $e^{iS/\hbar}$를 부여하고 더한다." 이중슬릿은 두 경로만 있는 가장 단순한 경우다.
- **간섭의 수학적 본질**: $|\psi_1 + \psi_2|^2 \neq |\psi_1|^2 + |\psi_2|^2$는 **확률 이론이 아닌 진폭 이론**이 필요함을 보인다. 이것이 보른 규칙(Ch3-01)의 필요성을 낳는다.
- **얽힘의 씨앗**: 경로 탐지기와 전자의 얽힘 $|\psi\rangle = \psi_1|D_1\rangle + \psi_2|D_2\rangle$은 양자 얽힘의 가장 단순한 예다. 탐지기가 거시 장치일 때 이것이 측정 문제(Ch3-05)의 핵심이다.

---

## 🪜 창발

- **전자 회절 → 결정학**: 고체 내 전자의 이중슬릿 무늬(결정 회절)는 에너지 밴드 구조를 낳는다. 금속, 반도체, 절연체의 구분이 여기서 나온다.
- **레이저 간섭계 → 중력파 검출기**: LIGO는 광자의 간섭을 이용해 10$^{-21}$ m 수준의 길이 변화를 측정한다. 이중슬릿의 원리가 우주 규모의 관측을 가능하게 한다.
- **양자 컴퓨팅**: 중첩 상태 $|\psi\rangle = \alpha|0\rangle + \beta|1\rangle$의 간섭은 양자 알고리즘(쇼어, 그로버)의 핵심 원리다. 답이 되는 경로는 보강 간섭으로 증폭하고, 나쁜 경로는 상쇄 간섭으로 소멸시킨다.
- **물질파 간섭계**: 냉원자 간섭계는 중력, 회전(사냐크 효과), 가속도를 이중슬릿 원리로 측정한다. GPS 정밀도를 훨씬 능가하는 관성 센서.

---

## 📐 예측·반증

1. **간섭 무늬 간격**: $\Delta x = \lambda L/d = (h/p)L/d$. 가속 전압 $V$, 슬릿 간격 $d$, 거리 $L$을 알면 무늬 간격 예측 가능. 반증 가능하며 실험과 일치한다.
2. **경로 정보 = 간섭 소멸**: 어느 경로 정보를 얻으면 반드시 간섭이 사라져야 한다. 이 예측은 수십 년간의 정교한 실험들로 확인되었으며, 한 번도 반증되지 않았다.
3. **가시성(Visibility)**: $V = (I_\text{max} - I_\text{min})/(I_\text{max} + I_\text{min}) = |\langle D_1|D_2\rangle|$. 탐지기 상태의 내적이 간섭 가시성을 정확히 결정한다. 정량적으로 검증 가능한 예측이다.
4. **양자 지우개**: 경로 정보를 지우면 해당 부분 집합에서 간섭이 복원되어야 한다. Kim et al. (2000) 실험으로 확인.

---

## 🤔 다음 질문

이중슬릿은 측정이 무엇인가를 묻는다. 경로 탐지기가 "경로를 안다"는 것은 물리적으로 무엇인가? 탐지기는 어디서 끝나고 "관측자"는 어디서 시작하는가? 관측자의 의식이 중요한가, 아니면 물리적 기록이 남으면 충분한가?

이 질문들은 Ch1-05(양자역학의 충격)에서 결정론·실재론·국소성과의 관계로 심화되고, Ch3-05(측정 문제의 씨앗)에서 물리학의 미해결 문제로 자리 잡는다. 이중슬릿은 끝이 아니라 시작이다.

---

### 실험 1 — 이중슬릿 간섭 무늬: 진폭의 합 vs 확률의 합

```python
import numpy as np
import matplotlib.pyplot as plt

# 이중슬릿 간섭 계산
# 전자: 가속 전압 V = 50 kV → 드브로이 파장 계산
h = 6.626e-34
m_e = 9.109e-31
eV = 1.602e-19

V_acc = 50e3  # 50 kV
K = V_acc * eV
p = np.sqrt(2 * m_e * K)
lam = h / p  # 드브로이 파장

# 이중슬릿 파라미터
d = 1e-6      # 슬릿 간격 1 μm
a = 2e-7      # 슬릿 폭 0.2 μm
L = 0.5       # 스크린까지 거리 0.5 m

x = np.linspace(-5e-3, 5e-3, 5000)  # 스크린 위치 [-5mm, 5mm]

# 이중슬릿 간섭 (단일슬릿 회절 × 이중슬릿 간섭)
k = 2 * np.pi / lam

# 이중슬릿 간섭 인수
theta = x / L  # 파락시알 근사
delta = k * d * theta / 2  # 슬릿 간격에 의한 위상차의 절반
beta = k * a * theta / 2   # 슬릿 폭에 의한 회절 위상의 절반

# 단일슬릿 회절: sinc^2(beta)
single_slit = np.sinc(beta / np.pi)**2  # np.sinc는 sinc(x) = sin(πx)/(πx)

# 이중슬릿: cos^2(delta) × sinc^2(beta)
double_slit_amplitude = np.cos(delta)   # 진폭의 합
I_quantum = single_slit * np.cos(delta)**2 * 4  # 정규화

# 고전 입자 (각 슬릿에서 독립적으로, 가우시안으로 근사)
sigma_d = lam * L / a  # 단일슬릿 회절 폭
I_classical = (np.exp(-0.5*(x - d/2)**2/sigma_d**2) +
               np.exp(-0.5*(x + d/2)**2/sigma_d**2))
I_classical *= (I_quantum.max() / I_classical.max())

fig, axes = plt.subplots(2, 2, figsize=(14, 10))

# 왼쪽 위: 간섭 무늬 비교
ax = axes[0, 0]
ax.plot(x * 1e3, I_quantum, '#6366f1', lw=2, label='양자 (진폭의 합 제곱)')
ax.plot(x * 1e3, I_classical, 'tomato', lw=2, ls='--', alpha=0.8,
        label='고전 입자 (확률의 합)')
ax.set_xlabel('스크린 위치 x [mm]', fontsize=11)
ax.set_ylabel('강도 [a.u.]', fontsize=11)
ax.set_title(f'이중슬릿 간섭 (λ={lam*1e12:.1f} pm, d={d*1e6:.0f} μm)', fontsize=11)
ax.legend(fontsize=10)
ax.grid(alpha=0.3)

# 오른쪽 위: 전자 하나씩 축적 시뮬레이션
ax2 = axes[0, 1]
rng = np.random.default_rng(42)

# 확률 분포로부터 전자 위치 샘플링
P_norm = I_quantum / I_quantum.sum()  # 정규화
x_samples = rng.choice(x, size=10000, p=P_norm)

for n_electrons, color, marker_size in [(10, '#ef4444', 8),
                                         (100, '#f59e0b', 4),
                                         (1000, '#10b981', 2),
                                         (10000, '#6366f1', 1)]:
    pass

# 점진적 축적 보이기
counts_10 = np.histogram(x_samples[:10], bins=200, range=(-5e-3, 5e-3))[0]
counts_100 = np.histogram(x_samples[:100], bins=200, range=(-5e-3, 5e-3))[0]
counts_1000 = np.histogram(x_samples[:1000], bins=200, range=(-5e-3, 5e-3))[0]
counts_10000 = np.histogram(x_samples[:10000], bins=200, range=(-5e-3, 5e-3))[0]
x_bins = np.linspace(-5e-3, 5e-3, 200) * 1e3

fig2, axes2 = plt.subplots(1, 4, figsize=(16, 4), sharey=False)
for ax_sub, counts, n_e in zip(axes2,
                                [counts_10, counts_100, counts_1000, counts_10000],
                                [10, 100, 1000, 10000]):
    ax_sub.bar(x_bins, counts, width=0.05, color='#6366f1', alpha=0.7)
    ax_sub.set_title(f'{n_e}개 전자', fontsize=12)
    ax_sub.set_xlabel('위치 [mm]', fontsize=10)
    if ax_sub == axes2[0]:
        ax_sub.set_ylabel('검출 횟수', fontsize=10)

plt.suptitle('단일 전자의 이중슬릿 축적 (토노무라 실험 시뮬레이션)', fontsize=13)
plt.tight_layout()
plt.savefig('double_slit_accumulation.png', dpi=150, bbox_inches='tight')
plt.show()

# 간섭 vs 비간섭 정량 비교
ax3 = axes[1, 0]
visibility_data = []
overlap = np.linspace(0, 1, 100)  # <D1|D2> = 0 (완전구별) → 1 (구별불가)
for ov in overlap:
    I_with_interference = single_slit * (1 + ov * np.cos(2*delta)) * 2
    I_max = I_with_interference.max()
    I_min = I_with_interference.min()
    V = (I_max - I_min) / (I_max + I_min)
    visibility_data.append(V)

ax3.plot(overlap, visibility_data, '#6366f1', lw=2.5)
ax3.set_xlabel('탐지기 상태 내적 |⟨D₁|D₂⟩|', fontsize=11)
ax3.set_ylabel('간섭 가시성 V', fontsize=11)
ax3.set_title('경로 구별 가능성 vs 간섭 가시성', fontsize=11)
ax3.annotate('경로 완전 구별\n→ 간섭 소멸', xy=(0, 0), xytext=(0.15, 0.15),
             fontsize=9, color='tomato',
             arrowprops=dict(arrowstyle='->', color='tomato'))
ax3.annotate('경로 구별 불가\n→ 완전 간섭', xy=(1, 1), xytext=(0.7, 0.75),
             fontsize=9, color='#10b981',
             arrowprops=dict(arrowstyle='->', color='#10b981'))
ax3.grid(alpha=0.3)
ax3.set_xlim(0, 1)
ax3.set_ylim(0, 1.1)

# 경로 구별: 광자 파장과 슬릿 간격의 관계
ax4 = axes[1, 1]
lam_photon = np.logspace(-10, -6, 200)  # 광자 파장 [m]
# 운동량 교란 Δp ~ h/λ_photon
# 간섭 무늬 간격 ~ h/(p * d/L) = λ_e * L/d
Delta_x_fringe = lam * L / d  # 간섭 무늬 간격
# 경로를 알 수 있는 조건: λ_photon < d
which_path = lam_photon < d
visibility_photon = np.where(which_path, 0.0, 1.0)
# 부드러운 전환
visibility_photon_smooth = 1 / (1 + (d / lam_photon)**2)

ax4.semilogx(lam_photon * 1e9, visibility_photon_smooth, '#6366f1', lw=2.5)
ax4.axvline(d * 1e9, color='tomato', ls='--')
ax4.text(d * 1e9 * 1.2, 0.5, f'슬릿 간격 d={d*1e6:.0f} μm', 
         fontsize=9, color='tomato')
ax4.set_xlabel('경로 탐지 광자의 파장 [nm]', fontsize=11)
ax4.set_ylabel('간섭 가시성 V', fontsize=11)
ax4.set_title('어느-경로 측정: 광자 파장 vs 간섭', fontsize=11)
ax4.grid(alpha=0.3)
ax4.set_ylim(0, 1.1)

plt.tight_layout()
plt.savefig('double_slit_which_path.png', dpi=150, bbox_inches='tight')
plt.show()

print(f"전자 파라미터 (V = {V_acc/1e3:.0f} kV):")
print(f"  드브로이 파장: λ = {lam*1e12:.2f} pm")
print(f"  간섭 무늬 간격: Δx = λL/d = {lam*L/d*1e6:.1f} μm")
print(f"\n진폭의 합 vs 확률의 합:")
print(f"  |ψ₁+ψ₂|² 최대값: {I_quantum.max():.2f} (간섭 있음)")
print(f"  |ψ₁|²+|ψ₂|² 최대값: {I_classical.max():.2f} (간섭 없음)")
```

---

### 실험 2 — 양자 지우개 시뮬레이션

```python
import numpy as np
import matplotlib.pyplot as plt

# 양자 지우개 실험 시뮬레이션
# Kim et al. (2000) 실험의 핵심 구조를 단순화

rng = np.random.default_rng(123)

# 드브로이 파장 (임의 단위)
lam = 1.0
d = 5.0    # 슬릿 간격
L = 100.0  # 스크린까지 거리
a = 0.5    # 슬릿 폭

x = np.linspace(-30, 30, 3000)
k = 2 * np.pi / lam
delta = k * d * x / (2 * L)
beta = k * a * x / (2 * L)
single = np.sinc(beta / np.pi)**2

# 시나리오 1: 경로 정보 없음 → 간섭
I_interference = single * np.cos(delta)**2 * 4

# 시나리오 2: 경로 정보 있음 → 간섭 소멸
I_no_interference = single * 2  # 단순히 각 슬릿의 회절 합

# 시나리오 3: 경로 정보 지움 → 일부 부분집합에서 간섭 복원
# 양자 지우개에서 "지운" 사건들만 골라보면 간섭 복원
# "지우지 않은" 사건들은 여전히 간섭 없음

# 확률 분포에서 샘플링
P_interference = I_interference / I_interference.sum()
P_no_interference = I_no_interference / I_no_interference.sum()

n_photons = 50000
x_samples_int = rng.choice(x, p=P_interference, size=n_photons)
x_samples_noint = rng.choice(x, p=P_no_interference, size=n_photons)

# "지움" 사건: 각 광자에 경로 표지를 붙인 후, 무작위로 절반을 "지움"
# 지운 것 → 간섭 분포, 지우지 않은 것 → 비간섭 분포
erased_mask = rng.random(n_photons) < 0.5
x_erased = np.where(erased_mask, x_samples_int, x_samples_noint)

fig, axes = plt.subplots(2, 3, figsize=(15, 9))
bins = np.linspace(-30, 30, 150)

# 행 1: 강도 분포 (이론)
axes[0, 0].plot(x, I_interference, '#6366f1', lw=2)
axes[0, 0].set_title('경로 정보 없음\n(진폭의 합: 간섭)', fontsize=11)
axes[0, 0].set_ylabel('강도', fontsize=10)
axes[0, 0].grid(alpha=0.3)

axes[0, 1].plot(x, I_no_interference, 'tomato', lw=2)
axes[0, 1].set_title('경로 정보 있음\n(확률의 합: 비간섭)', fontsize=11)
axes[0, 1].grid(alpha=0.3)

# 지운 사건 + 지우지 않은 사건 합치면 → 전체는 비간섭처럼 보임
counts_all, _ = np.histogram(x_erased, bins=bins)
counts_erased, _ = np.histogram(x_erased[erased_mask], bins=bins)
counts_not_erased, _ = np.histogram(x_erased[~erased_mask], bins=bins)
x_bins_center = (bins[:-1] + bins[1:]) / 2

axes[0, 2].bar(x_bins_center, counts_all, width=0.4, color='gray', alpha=0.6)
axes[0, 2].set_title('전체 사건\n(지움 + 비지움 합산)', fontsize=11)
axes[0, 2].grid(alpha=0.3)

# 행 2: 시뮬레이션 데이터
axes[1, 0].bar(x_bins_center, counts_erased, width=0.4,
               color='#6366f1', alpha=0.7)
axes[1, 0].set_title(f'지운 사건만 (n={erased_mask.sum()})\n→ 간섭 복원!', fontsize=11)
axes[1, 0].set_ylabel('검출 횟수', fontsize=10)
axes[1, 0].set_xlabel('위치', fontsize=10)
axes[1, 0].grid(alpha=0.3)

axes[1, 1].bar(x_bins_center, counts_not_erased, width=0.4,
               color='tomato', alpha=0.7)
axes[1, 1].set_title(f'비지운 사건만 (n={(~erased_mask).sum()})\n→ 간섭 없음', fontsize=11)
axes[1, 1].set_xlabel('위치', fontsize=10)
axes[1, 1].grid(alpha=0.3)

# 가시성 정량화
def visibility(data, bins_range=(-25, 25)):
    hist, _ = np.histogram(data, bins=100, range=bins_range)
    if hist.max() > 0 and hist.min() >= 0:
        V = (hist.max() - hist.min()) / (hist.max() + hist.min())
    else:
        V = 0
    return V

V_erased = visibility(x_erased[erased_mask])
V_not_erased = visibility(x_erased[~erased_mask])
V_all = visibility(x_erased)

axes[1, 2].bar(['지운 사건', '비지운 사건', '전체'],
               [V_erased, V_not_erased, V_all],
               color=['#6366f1', 'tomato', 'gray'],
               alpha=0.8)
axes[1, 2].set_ylabel('간섭 가시성 V', fontsize=10)
axes[1, 2].set_title('양자 지우개: 가시성 정량화', fontsize=11)
axes[1, 2].set_ylim(0, 1)
axes[1, 2].grid(alpha=0.3, axis='y')
for i, v in enumerate([V_erased, V_not_erased, V_all]):
    axes[1, 2].text(i, v + 0.02, f'{v:.2f}', ha='center', fontsize=11)

plt.suptitle('양자 지우개 실험: 경로 정보와 간섭의 상보성', fontsize=13, y=1.01)
plt.tight_layout()
plt.savefig('quantum_eraser.png', dpi=150, bbox_inches='tight')
plt.show()

print("양자 지우개 실험 결과:")
print(f"  지운 사건 간섭 가시성: V = {V_erased:.3f}")
print(f"  비지운 사건 간섭 가시성: V = {V_not_erased:.3f}")
print(f"  전체 사건 가시성: V = {V_all:.3f}")
print(f"\n핵심: 지운 사건에서만 간섭이 복원된다!")
print(f"단, 지우는 행위 자체가 인과율을 위반하지는 않는다:")
print(f"  '전체 사건'은 항상 비간섭처럼 보인다 (V = {V_all:.3f} ≈ 0)")
```

---

## 📝 연습문제

**기초 — 이중슬릿 무늬 계산**

슬릿 간격 $d = 0.1\,\text{mm}$, 스크린까지 거리 $L = 1\,\text{m}$인 이중슬릿에 파장 $\lambda = 500\,\text{nm}$ 빛을 비춘다. (a) 간섭 무늬 간격 $\Delta x = \lambda L/d$를 계산하라. (b) 이제 빛 대신 1 keV 전자빔을 사용한다면 파장과 무늬 간격은 얼마인가? (c) $|\psi_1 + \psi_2|^2 = |\psi_1|^2 + |\psi_2|^2 + 2\text{Re}(\psi_1^*\psi_2)$에서 간섭항 $2\text{Re}(\psi_1^*\psi_2)$이 최대값과 최솟값을 가지는 조건을 위상차 $\delta = k\cdot xd/L$로 표현하라.

<details>
<summary>해설 보기</summary>

**(a) 빛**: $\Delta x = \lambda L/d = (500\times10^{-9}\,\text{m})(1\,\text{m})/(0.1\times10^{-3}\,\text{m}) = 5\,\text{mm}$.

**(b) 1 keV 전자**: $K = 10^3\,\text{eV}$, $m_e = 9.109\times10^{-31}$ kg, $p = \sqrt{2m_e K} = \sqrt{2\times9.109\times10^{-31}\times10^3\times1.602\times10^{-19}} \approx 1.71\times10^{-23}$ kg·m/s.

$\lambda = h/p = 6.626\times10^{-34}/(1.71\times10^{-23}) \approx 3.88\times10^{-11}$ m $= 0.0388$ nm.

$\Delta x = \lambda L/d = (3.88\times10^{-11})(1)/(10^{-4}) \approx 3.88\times10^{-7}$ m $= 0.388\,\mu\text{m}$. 매우 촘촘한 무늬.

**(c) 간섭 조건**: $\psi_j = A e^{ik r_j}$로 놓으면 간섭항

$$2\text{Re}(\psi_1^*\psi_2) = 2|A|^2\cos(\delta), \quad \delta = k\cdot\frac{xd}{L}$$

- **최대값** ($+2|A|^2$): $\delta = 2n\pi$, 즉 $xd/(\lambda L) = n$ (정수) → 보강 간섭.
- **최솟값** ($-2|A|^2$): $\delta = (2n+1)\pi$, 즉 $xd/(\lambda L) = n + 1/2$ → 소멸 간섭.

전체 강도: $P(x) = 2|A|^2(1 + \cos\delta) = 4|A|^2\cos^2(\delta/2)$. 보강간섭 위치에서 4배, 소멸 위치에서 0.

</details>

---

**심화 — 경로 정보와 보완성 부등식**

엥글레르트(Englert, 1996)가 제안한 보완성 부등식: $D^2 + V^2 \leq 1$. 여기서 $D$는 경로 구별도(distinguishability), $V$는 간섭 가시성이다. $D = \sqrt{1-|\langle D_1|D_2\rangle|^2}$, $V = |\langle D_1|D_2\rangle|$임을 이용해 이 부등식이 등호를 가짐을 보여라. 이 부등식이 불확정성 원리의 또 다른 표현임을 물리적으로 설명하라.

<details>
<summary>해설 보기</summary>

$|\langle D_1|D_2\rangle| = c$로 놓으면 ($0 \leq c \leq 1$):

$V = c$, $D = \sqrt{1-c^2}$.

$$D^2 + V^2 = (1-c^2) + c^2 = 1$$

따라서 항상 등호가 성립한다: $D^2 + V^2 = 1$.

**물리적 의미**: 탐지기 상태 $|D_1\rangle$, $|D_2\rangle$이 완전히 직교($c=0$)이면 $D=1$, $V=0$ — 경로를 완전히 알 수 있고 간섭이 완전히 없다. 완전히 같은($c=1$) 이면 $D=0$, $V=1$ — 경로를 전혀 알 수 없고 간섭이 최대다.

**불확정성 원리와의 연결**: 경로를 알기 위해 전자에 운동량 $\Delta p_y \sim h/\lambda_\text{photon}$의 교란을 주면, 간섭 무늬의 위치가 $\Delta y \sim \lambda L/d$만큼 흩어진다. 경로 정보를 완전히 얻으려면 $\Delta p_y \sim h/d$가 필요하고, 이것이 무늬를 $\Delta y \sim \lambda L/d$ 이상 흩어뜨려 무늬를 없앤다. 불확정성 원리 $\Delta y \Delta p_y \geq \hbar/2$의 이중슬릿 버전이다.

이 관계는 불확정성이 측정 교란에서 오는 것처럼 보이지만, 더 근본적으로는 $|D_1\rangle$, $|D_2\rangle$이 얼마나 구별되는지(힐베르트 공간에서의 각도)의 문제다 — 즉 상태 공간의 기하학이다.

</details>

---

**논문 비평 — 파인만의 이중슬릿 강의와 해석 문제**

파인만은 「Feynman Lectures on Physics」 Vol. III, Chapter 1에서 이중슬릿을 "양자역학의 유일한 미스터리"라고 불렀다. 이 주장을 비평하라. 특히: (1) 파인만이 "미스터리"라고 할 때 그가 의미한 것은 무엇인가 — 설명 불가능한 것인가, 아니면 직관에 반하는 것인가? (2) 코펜하겐 해석, 다세계 해석, 드브로이-봄 이론에서 이중슬릿을 각각 어떻게 설명하는가? (3) 세 해석이 동일한 관측 예측을 내놓는다면, 어떤 실험으로 이들을 구별할 수 있는가?

<details>
<summary>해설 보기</summary>

**(1) 파인만의 "미스터리"**: 파인만은 설명 불가능한 것이 아니라 "직관이 완전히 실패하는 것"을 의미했다. 이중슬릿의 결과는 완벽하게 수학적으로 기술되고 예측된다. 미스터리는 그 수학이 우리의 일상 경험과 어떤 방식으로도 조화되지 않는다는 점이다. 파인만은 "이것을 이해하려 하지 말라, 왜냐하면 아무도 이해하지 못하기 때문"이라고 했는데, 이것은 "수학적 기술은 완전하지만 물리적 직관은 형성할 수 없다"는 뜻이다.

**(2) 세 해석에서의 이중슬릿**:
- **코펜하겐**: 전자가 어느 슬릿을 통과했는지 묻는 것은 측정 전에는 무의미하다. $|\psi|^2$은 측정 결과의 확률밀도다. 파동함수의 "실재성"에 대한 질문은 하지 말아야 한다.
- **다세계**: 전자는 두 슬릿을 모두 통과한다 — 두 가지 결과가 다른 분기에 함께 실현된다. 간섭은 다른 분기들 사이의 "그림자 전자"가 서로 영향을 미치는 것이다(도이치의 언어). 측정 시 세계가 분기되고 각 관측자는 하나의 결과만 본다.
- **드브로이-봄**: 전자는 하나의 슬릿만 통과하되, 양 슬릿을 통과하는 파일럿 파(pilot wave)가 전자를 인도한다. 간섭은 파일럿 파의 간섭이다. 전자의 실제 경로가 존재하고 (비국소적으로) 결정론적이다.

**(3) 실험적 구별 가능성**: 세 해석은 모두 동일한 관측 예측을 한다 — 이것이 "해석 문제"가 발생하는 이유다. 원리적 구별이 가능한 실험이 있는가? 
- 다세계의 경우: 분기된 세계 사이에 간섭 채널이 있다면 원리적으로 다른 예측을 할 수 있다. 그러나 현재 기술로는 불가능하다.
- 드브로이-봄의 경우: 상대론적 QFT와의 일관성, 스핀-1/2 입자, 장론으로의 확장에서 추가 가정이 필요하며 이것이 검증 가능한 차이를 낳을 수 있다.
- 현재로서는 "어느 해석이 맞는가"는 실험적 질문이 아니라 형이상학적 질문이다. 물리학의 과제는 이 경계를 밀어붙이는 것이다.

</details>

---

🧩 **Principle** — 경로 정보가 없을 때: $P = |\psi_1 + \psi_2|^2$ (진폭의 합, 간섭 있음). 경로 정보가 있을 때: $P = |\psi_1|^2 + |\psi_2|^2$ (확률의 합, 간섭 없음). 이 차이가 고전과 양자의 경계다.

🔬 **Boundary** — 결잃음이 간섭을 소멸시킨다. 분자 크기가 커질수록 간섭이 사라지는 문턱이 있다. "관측"은 의식이 아니라 환경과의 물리적 얽힘이다.

🪜 **Emergence** — 경로 적분(Ch6-05)은 이중슬릿의 무한 경로 버전이다. 결정 속 전자 회절은 에너지 밴드(반도체)로, 양자 간섭계는 중력파 검출기(LIGO)로, 큐비트 간섭은 양자 컴퓨팅 알고리즘으로 이어진다.

---

<div align="center">

[◀ 이전: 물질파](./03-matter-waves.md) · [🏠 README](../README.md) · [다음: 양자역학의 충격 ▶](./05-quantum-shock.md)

</div>

# ⚛️ 1. 고전이 실패한 곳

19세기 말 물리학자들은 자신들이 세계를 거의 완벽히 이해했다고 믿었다. 뉴턴 역학과 맥스웰 전자기학은 행성 궤도부터 전파까지 설명했다. 그런데 네 개의 실험이, 각각 독립적으로, 그 확신을 산산조각 냈다.

---

## 🎯 핵심 질문

고전물리는 *정확히 어디서* 무너졌는가? 흑체복사·광전효과·원자 안정성·저온 비열이 *각각* 어떤 가정에서 발산 또는 모순을 낳았는가? 그리고 이 네 균열은 서로 다른 계기에서 출발했음에도 *하나의 같은 결론* — "에너지 교환은 연속이 아니라 덩어리(量子)로 일어난다" — 을 강제한 것인가?

---

## 🌍 어디서 나타나나

- **흑체복사**: 용광로·별·우주배경복사 등 온도 $T$의 물체가 방출하는 복사 스펙트럼. 실험실에서는 작은 구멍이 뚫린 공동(空洞, cavity)으로 구현한다.
- **광전효과**: 금속 표면에 자외선·X선을 쪼이면 전자가 튀어나오는 현상. 태양전지·광전관·CCD 이미지 센서의 원리.
- **원자 안정성**: 러더퍼드 산란 실험(1911)이 밝힌 핵-전자 구조. 고전 전자기학이 예측하는 전자의 나선형 추락이 실제로는 일어나지 않는 이유.
- **저온 비열**: 고체의 몰 비열이 상온에서는 뒤롱-프티 법칙($C \approx 3R$)을 따르지만 극저온에서 $C \to 0$으로 떨어지는 현상. 고전 통계역학은 이것을 설명하지 못한다.

---

## 🔍 직관의 함정

**함정 1 — "흑체 문제는 고주파에서만 틀렸다"**: 레일리-진스 법칙은 저주파에서는 실험과 잘 맞는다. 그래서 "고주파에서만 약간 보정하면 된다"고 생각하기 쉽다. 그러나 에너지 밀도를 전체 주파수에 걸쳐 적분하면 *무한대* 가 나온다. 이것은 "약간의 보정" 문제가 아니라 이론의 근본 전제가 틀렸다는 신호다.

**함정 2 — "광전효과는 빛의 세기 문제다"**: 고전파동론에서 빛의 에너지는 진폭(세기)에 비례한다. 더 밝은 빛을 쪼이면 더 빠른 전자가 나와야 한다. 그런데 실험에서 전자의 최대 운동에너지는 빛의 세기와 무관하고 *진동수* 에만 의존한다. 고전파동론은 이것을 원리적으로 설명할 수 없다.

**함정 3 — "전자가 나선으로 추락하는 데 오래 걸리겠지"**: 고전 계산을 실제로 해보면 추락 시간이 $\sim 10^{-11}\,\text{s}$다. 수소 원자가 0.01나노초 안에 붕괴해야 한다. 물론 실제 원자는 수십억 년이 지나도 안정하다.

**함정 4 — "저온에서 비열이 줄어드는 건 자연스럽지 않나"**: 고전 등분배 정리는 온도와 무관하게 각 자유도에 $\frac{1}{2}k_BT$의 에너지를 배분한다. 이 예측은 온도가 낮아질수록 더 *정확히* 틀린다. $T \to 0$ 에서 $C \to 0$이 되는 것은 고전이 원리적으로 예측하지 못하는 결과다.

---

## ⚙️ 제1원리 유도

### 균열 1: 흑체 자외선 파탄

온도 $T$의 공동 안에는 전자기 복사가 갇혀 있다. 고전 통계역학의 등분배 정리를 주파수 $\nu$의 정상파 모드에 적용하면, 각 모드의 평균 에너지는

$$\langle E \rangle_\text{고전} = k_B T$$

이다. 단위 부피당 $\nu$와 $\nu+d\nu$ 사이의 모드 수는 전자기파의 2개 편광을 고려해

$$g(\nu)\,d\nu = \frac{8\pi\nu^2}{c^3}\,d\nu$$

이므로, 에너지 밀도(스펙트럼)는

$$u(\nu) = g(\nu)\,\langle E \rangle_\text{고전} = \frac{8\pi\nu^2}{c^3}\,k_B T \quad \cdots \text{(레일리-진스 법칙)}$$

이것을 모든 $\nu$에 걸쳐 적분하면

$$U = \int_0^\infty u(\nu)\,d\nu = \frac{8\pi k_B T}{c^3}\int_0^\infty \nu^2\,d\nu = \infty$$

이것이 **자외선 파탄**(ultraviolet catastrophe)이다. 고주파 모드 수가 $\nu^2$으로 증가하는데, 각 모드에 동일하게 $k_BT$를 배분하면 총 에너지가 발산한다.

**플랑크의 해결**: 1900년 플랑크는 각 모드의 에너지가 $\varepsilon = h\nu$의 정수배만 가능하다고 *가정*했다. 그러면 보스-아인슈타인 분포로부터

$$\langle E \rangle_\text{플랑크} = \frac{h\nu}{e^{h\nu/k_BT}-1}$$

이고, 에너지 밀도는

$$\boxed{u(\nu) = \frac{8\pi h\nu^3}{c^3}\cdot\frac{1}{e^{h\nu/k_BT}-1}}$$

이것이 **플랑크 분포**다. 저주파($h\nu \ll k_BT$) 극한에서 $e^{h\nu/k_BT}-1 \approx h\nu/k_BT$ 이므로 $u(\nu) \approx \frac{8\pi\nu^2}{c^3}k_BT$, 즉 레일리-진스로 환원된다. 고주파($h\nu \gg k_BT$)에서는 볼츠만 억제 $e^{-h\nu/k_BT}$가 모드를 얼려 에너지가 기하급수적으로 감소한다.

전체 에너지를 적분하면 **스테판-볼츠만 법칙** $U \propto T^4$이 나온다 (슈테판 상수 $\sigma$). $\square$

---

### 균열 2: 광전효과 문턱진동수

금속에 주파수 $\nu$의 빛을 쪼인다. 고전파동론 예측:
- 빛 세기(진폭)가 크면 전자에 더 많은 에너지 전달 → 더 빠른 전자 방출
- 주파수가 낮더라도 세기를 높이면 결국 전자 방출

실험 결과(레나르트, 1902; 밀리컨, 1915):
1. 전자의 최대 운동에너지 $K_\text{max}$는 빛의 세기와 **무관**하다.
2. $\nu$가 문턱진동수 $\nu_0$보다 낮으면 세기에 무관하게 전자가 **방출되지 않는다**.
3. $K_\text{max}$는 $\nu$에 **선형 비례**한다.

아인슈타인(1905)은 빛이 에너지 $h\nu$의 덩어리(광자)로 이루어졌다고 제안했다. 광자 하나가 금속의 전자 하나에 에너지를 전달하면:

$$K_\text{max} = h\nu - W$$

여기서 $W = h\nu_0$는 **일함수**(work function), 전자를 금속에서 떼어내는 데 필요한 최소 에너지다. 빛의 세기는 광자의 개수(단위 시간당 방출되는 전자의 수)를 결정할 뿐, 각 광자의 에너지에는 영향을 주지 않는다.

밀리컨의 정밀 측정: 기울기 $\Delta K_\text{max}/\Delta\nu = h = 6.626\times10^{-34}\,\text{J·s}$ — 플랑크 상수가 두 완전히 다른 실험(흑체복사, 광전효과)에서 일치한다. $\square$

---

### 균열 3: 원자 안정성 — 고전 전자의 나선 추락

러더퍼드 모형(1911): 원자는 양전하를 가진 무거운 핵과, 그 주위를 도는 가벼운 전자로 이루어져 있다. 전자는 핵 주위를 원운동한다. 그런데 **원운동하는 전하는 가속도를 가지므로 전자기파를 방출한다** — 라모 복사 공식에 의해.

반지름 $r$에서 원운동하는 전자의 원심가속도 $a = v^2/r$이고, 방출 전력은

$$P = \frac{e^2 a^2}{6\pi\varepsilon_0 c^3} = \frac{e^2 v^4}{6\pi\varepsilon_0 c^3 r^2}$$

보어 반지름 $r_0 = a_0 \approx 5.29\times10^{-11}\,\text{m}$에서 대략적인 추락 시간을 추정한다. 전자의 총 에너지는

$$E = -\frac{e^2}{8\pi\varepsilon_0 r}$$

에너지 손실률 $dE/dt = -P$에서

$$\frac{dE}{dt} = \frac{e^2}{8\pi\varepsilon_0 r^2}\frac{dr}{dt} = -P$$

이를 적분하면 $r^3(t) = r_0^3 - \frac{e^4}{12\pi^2\varepsilon_0^2 m_e^2 c^3}t$. 전자가 $r\to 0$에 도달하는 시간:

$$t_\text{collapse} = \frac{12\pi^2\varepsilon_0^2 m_e^2 c^3 r_0^3}{e^4} \approx 1.6\times10^{-11}\,\text{s}$$

**0.016나노초 안에 수소 원자가 붕괴해야 한다.** 실제 수소 원자는 우주 나이보다 훨씬 오래 안정적이다. 고전 전자기학은 원자의 존재 자체를 설명하지 못한다. $\square$

---

### 균열 4: 저온 비열 — 등분배 정리의 한계

3D 단순조화진동자 $N$개로 모형화한 고체(아인슈타인, 1907): 고전 등분배 정리는 운동에너지 3항 + 퍼텐셜에너지 3항 = 6자유도에 각각 $\frac{1}{2}k_BT$를 배분한다:

$$U_\text{고전} = N \cdot 6 \cdot \frac{1}{2}k_BT = 3Nk_BT \quad \Rightarrow \quad C_V = 3Nk_B = 3R$$

이것이 **뒤롱-프티 법칙**으로, 상온에서는 잘 들어맞는다.

그러나 각 진동자의 에너지가 $\varepsilon = h\nu$의 정수배만 가능하다고 하면, 진동자의 평균 에너지는

$$\langle E \rangle = \frac{h\nu}{e^{h\nu/k_BT}-1}$$

이를 미분하면 **아인슈타인 비열**:

$$C_V = 3Nk_B \left(\frac{h\nu}{k_BT}\right)^2 \frac{e^{h\nu/k_BT}}{(e^{h\nu/k_BT}-1)^2}$$

$T \to \infty$ 극한: $e^x \approx 1+x$ 이므로 $C_V \to 3Nk_B$ (뒤롱-프티 회복).

$T \to 0$ 극한: $e^{h\nu/k_BT} \gg 1$ 이므로 $C_V \to 3Nk_B\left(\frac{h\nu}{k_BT}\right)^2 e^{-h\nu/k_BT} \to 0$.

진동수 분포를 더 현실적으로 고려한 **디바이 모형**(1912)은 $T \ll \Theta_D$에서

$$C_V \propto T^3$$

를 예측하며 실험과 잘 들어맞는다. 이 $T^3$ 거동은 고전 등분배 정리로는 결코 얻을 수 없다. 저온에서 격자 진동이 "얼어붙는" 것은 진동 에너지의 양자화 때문이다. $\square$

---

## 🧪 실험·관측 증거

| 실험 | 연도 | 고전 예측 | 실험 결과 | 모순 |
|------|------|-----------|-----------|------|
| 루머·프링스하임 흑체 | 1899 | $u(\nu) \propto \nu^2 T$ (발산) | 봉우리 후 감소 | 자외선 파탄 |
| 레나르트 광전효과 | 1902 | $K_\text{max} \propto I$ | $K_\text{max}$ 세기 무관 | 고전파동론 실패 |
| 밀리컨 광전 정밀측정 | 1915 | — | $h = 6.626\times10^{-34}$ J·s | 플랑크 상수 확인 |
| 뒤롱-프티 vs 저온 비열 | 1872~1905 | $C = 3R$ (온도 무관) | $C \to 0$ ($T\to0$) | 등분배 실패 |
| 러더퍼드 산란 | 1911 | 원자 구조 불명 | 핵+전자 구조 | 고전 나선 추락 |

플랑크 상수 $h = 6.626\times10^{-34}\,\text{J·s}$는 흑체복사, 광전효과, 원자 스펙트럼 세 곳에서 독립적으로 같은 값으로 측정된다. 이 우연의 일치는 우연이 아니다.

---

## 🔬 경계

- **플랑크 분포의 한계**: 플랑크의 유도는 복사장이 여러 광자의 앙상블임을 암묵적으로 가정한다. 단일 광자 수준에서는 양자 전기역학(QED)이 필요하다.
- **광전효과와 반고전 이론**: 반고전 이론(빛을 고전파, 전자를 양자로 취급)도 광전효과의 일부 측면을 설명한다. 광자의 실재성은 안티번칭(antibunching) 실험으로야 완전히 확립된다.
- **아인슈타인 비열 vs 디바이**: 아인슈타인 모형은 단일 진동수를 가정해 저온에서 실험보다 빠르게 감소한다. 디바이 모형은 음속까지 선형인 포논 분산을 가정해 $T^3$ 거동을 정확히 재현하지만, 이 역시 상호작용이 약한 영역의 근사다.
- **원자 추락 시간**: $\sim 10^{-11}$ s는 수소 원자에 대한 비상대론적 추정치다. 더 무거운 원자나 상대론적 효과를 고려하면 수치는 달라지지만 "0으로 추락한다"는 결론은 동일하다.

---

## 🧬 횡단 원리

- **에너지 양자화 = 이산 모드의 허용**: 플랑크의 핵심 아이디어는 연속 에너지를 덩어리로 바꾸는 것이다. 이것은 나중에 "경계조건이 연속 스펙트럼을 끊는다"(무한 우물, Ch5-03)는 더 깊은 원리로 이해된다.
- **최소작용과의 연결**: 보어 모형(Ch1-02)에서 $L = n\hbar$는 정수 배음 조건 $2\pi r = n\lambda$와 같다(Ch1-03). 이것은 경계조건이 허용 모드를 선택한다는 파동역학의 언어로 L1(oscillations-waves)에서 이미 등장한 구조다.
- **대칭과 보존**: 플랑크 분포는 보손(photon)의 보스-아인슈타인 통계에서 나온다. 이 통계는 광자가 교환 대칭을 가진 입자임을 반영한다(Ch4-03, L0 symmetry).

---

## 🪜 창발

- **흑체복사 → 우주배경복사**: CMB의 스펙트럼은 $T = 2.725\,\text{K}$의 플랑크 분포를 정밀하게 따른다. 우주론의 표준모형(L4)은 이 2.725 K가 빅뱅 이후 냉각의 결과임을 예측한다.
- **아인슈타인/디바이 → 포논 물리학**: 고체의 저온 비열은 포논(양자화된 격자 진동)의 창발적 기술로 이어진다. 초전도, 열전도, 음향학 — 모두 포논이 주연이다(emergent-quantum-matter, L3).
- **광전효과 → 태양전지·CCD**: 현대 광전자공학의 기초. 밴드갭 공학은 $W$를 제어하는 것이다.
- **원자 안정성 → 보어 모형 → 수소 파동함수**: Ch1-02, Ch1-03을 거쳐 Ch5-06의 완전한 양자역학적 수소 원자 해로 이어진다. 주기율표의 씨앗.

---

## 📐 예측·반증

1. **빈 변위 법칙**: 플랑크 분포의 피크 주파수 $\nu_\text{max} = (2.821\ldots)\,k_BT/h$. 태양 표면($T \approx 5778\,\text{K}$)에서 $\lambda_\text{max} \approx 502\,\text{nm}$ (가시광선 녹색). 이 예측은 태양 스펙트럼과 일치한다.
2. **스테판-볼츠만 법칙**: $P = \sigma T^4$, $\sigma = 5.67\times10^{-8}\,\text{W·m}^{-2}\text{K}^{-4}$. 주어진 온도의 물체가 방출하는 총 전력을 예측하며, 별의 광도 계산에 사용된다.
3. **광전효과 문턱**: 특정 금속의 일함수 $W$를 알면, $\nu_0 = W/h$ 아래에서는 얼마나 강한 빛을 쪼여도 전자가 방출되지 않아야 한다. 이는 개별 광자-전자 충돌의 반증 가능한 예측이다.
4. **디바이 온도**: 고체마다 특성 온도 $\Theta_D = h\nu_\text{max}/k_B$가 있고, $T \ll \Theta_D$에서 $C_V \propto T^3$이 성립해야 한다. 구리($\Theta_D \approx 347\,\text{K}$)에서 측정된 $T^3$ 거동은 디바이 이론과 1% 수준으로 일치한다.

---

## 🤔 다음 질문

이 네 균열은 "에너지가 $h\nu$ 단위로 전달된다"는 최소한의 가정으로 봉합된다. 그러나 플랑크 본인도 이 양자를 수학적 편법으로 여겼다. **왜** 에너지는 연속이 아닌 덩어리인가? 원자 안정성을 제대로 설명하려면 무엇이 필요한가?

다음 문서(Ch1-02)에서는 플랑크·아인슈타인·보어가 내놓은 첫 번째 답 — $E = h\nu$, 광자, $L = n\hbar$ — 과 그 답의 한계(왜 이 규칙인지는 여전히 미설명)를 다룬다.

---

### 실험 1 — 플랑크 분포 vs 레일리-진스: 자외선 파탄 시각화

```python
import numpy as np
import matplotlib.pyplot as plt

# 물리 상수
h = 6.626e-34   # 플랑크 상수 [J·s]
c = 3e8         # 광속 [m/s]
k_B = 1.381e-23 # 볼츠만 상수 [J/K]

def planck(nu, T):
    """플랑크 분포: 단위 부피당 에너지 밀도 [J/m^3/Hz]"""
    x = h * nu / (k_B * T)
    return (8 * np.pi * h * nu**3 / c**3) / (np.exp(x) - 1)

def rayleigh_jeans(nu, T):
    """레일리-진스 법칙 (고전)"""
    return (8 * np.pi * nu**2 / c**3) * k_B * T

T = 5000  # 온도 [K]
nu = np.linspace(1e12, 1.5e15, 2000)  # 주파수 [Hz]

u_planck = planck(nu, T)
u_rj = rayleigh_jeans(nu, T)

fig, axes = plt.subplots(1, 2, figsize=(13, 5))

# 왼쪽: 전체 스펙트럼
ax = axes[0]
ax.plot(nu / 1e14, u_planck / u_planck.max(), 'indigo', lw=2.5, label='플랑크 분포')
ax.plot(nu / 1e14, u_rj / u_planck.max(), 'tomato', lw=2, ls='--', label='레일리-진스 (고전)')
ax.set_xlim(0, 15)
ax.set_ylim(0, 1.5)
ax.set_xlabel('진동수 ν [×10¹⁴ Hz]', fontsize=12)
ax.set_ylabel('정규화 에너지 밀도', fontsize=12)
ax.set_title(f'흑체복사 스펙트럼 (T = {T} K)', fontsize=13)
ax.legend(fontsize=11)
ax.annotate('자외선 파탄:\n레일리-진스는 ∞로 발산',
            xy=(12, 1.3), fontsize=10, color='tomato',
            ha='center', style='italic')
ax.grid(alpha=0.3)

# 오른쪽: 여러 온도에서 플랑크 분포
ax2 = axes[1]
for T_val in [3000, 4000, 5000, 6000]:
    u = planck(nu, T_val)
    ax2.plot(nu / 1e14, u / planck(nu, 6000).max(),
             lw=2, label=f'T = {T_val} K')
ax2.set_xlabel('진동수 ν [×10¹⁴ Hz]', fontsize=12)
ax2.set_ylabel('정규화 에너지 밀도', fontsize=12)
ax2.set_title('온도에 따른 플랑크 분포', fontsize=13)
ax2.legend(fontsize=10)
ax2.grid(alpha=0.3)

plt.tight_layout()
plt.savefig('blackbody_planck_vs_rj.png', dpi=150, bbox_inches='tight')
plt.show()

# 빈 변위 법칙 확인
nu_peak = nu[np.argmax(u_planck)]
lambda_peak = c / nu_peak
print(f"피크 주파수: {nu_peak:.3e} Hz")
print(f"피크 파장: {lambda_peak*1e9:.1f} nm")
print(f"빈 상수 (측정): b = λ_max × T = {lambda_peak * T * 1e6:.4f} μm·K")
print(f"빈 상수 (이론): b = hc/(4.965 k_B) = {h*c/(4.965*k_B)*1e6:.4f} μm·K")
```

---

### 실험 2 — 광전효과: 문턱진동수와 $K_\text{max}$ vs $\nu$

```python
import numpy as np
import matplotlib.pyplot as plt

# 물리 상수
h = 6.626e-34   # J·s
eV = 1.602e-19  # J

# 몇 가지 금속의 일함수 (eV)
metals = {
    '세슘 (Cs)': 2.1,
    '알루미늄 (Al)': 4.1,
    '구리 (Cu)': 4.7,
    '금 (Au)': 5.1,
}

nu = np.linspace(0, 2e15, 1000)  # 주파수 [Hz]

fig, axes = plt.subplots(1, 2, figsize=(13, 5))

# 왼쪽: 각 금속의 K_max vs ν
ax = axes[0]
colors = ['#6366f1', '#10b981', '#f59e0b', '#ef4444']
for (name, W_eV), color in zip(metals.items(), colors):
    W = W_eV * eV          # 일함수 [J]
    nu0 = W / h             # 문턱진동수 [Hz]
    K_max = np.maximum(0, h * nu - W) / eV  # [eV]
    ax.plot(nu / 1e14, K_max, color=color, lw=2, label=f'{name} (W={W_eV} eV)')
    ax.axvline(nu0 / 1e14, color=color, ls=':', alpha=0.6)

ax.set_xlabel('진동수 ν [×10¹⁴ Hz]', fontsize=12)
ax.set_ylabel('최대 운동에너지 K_max [eV]', fontsize=12)
ax.set_title('광전효과: K_max = hν - W', fontsize=13)
ax.legend(fontsize=9)
ax.set_ylim(-0.5, 5)
ax.set_xlim(0, 20)
ax.axhline(0, color='black', lw=0.8)
ax.text(1, -0.35, '↑ 문턱진동수 ν₀', fontsize=9, color='gray')
ax.grid(alpha=0.3)

# 오른쪽: 플랑크 상수 h를 기울기로 측정하는 밀리컨 방식
ax2 = axes[1]
# 가상의 실험 데이터 (알루미늄 W=4.1 eV)
W_Al = 4.1 * eV
nu_data = np.array([1.0, 1.2, 1.4, 1.6, 1.8, 2.0]) * 1e15
K_data = np.maximum(0, h * nu_data - W_Al) / eV
# 실험 오차 시뮬레이션
rng = np.random.default_rng(42)
K_noisy = K_data + rng.normal(0, 0.05, len(K_data))

nu_fit = np.linspace(0.9e15, 2.1e15, 200)
K_fit = np.maximum(0, h * nu_fit - W_Al) / eV

ax2.scatter(nu_data / 1e15, K_noisy, color='#6366f1', s=80, zorder=5,
            label='실험 데이터 (가상)')
ax2.plot(nu_fit / 1e15, K_fit, 'indigo', lw=2, label=f'이론 (기울기=h={h:.3e} J·s)')
ax2.set_xlabel('진동수 ν [×10¹⁵ Hz]', fontsize=12)
ax2.set_ylabel('K_max [eV]', fontsize=12)
ax2.set_title('밀리컨 실험: 기울기 = h (플랑크 상수)', fontsize=13)
ax2.legend(fontsize=10)
ax2.grid(alpha=0.3)

# 선형회귀로 h 측정
from numpy.polynomial.polynomial import polyfit
coeffs = np.polyfit(nu_data, K_noisy * eV, 1)
h_measured = coeffs[0]
print(f"측정된 플랑크 상수: h = {h_measured:.4e} J·s")
print(f"공식 플랑크 상수: h = {h:.4e} J·s")
print(f"오차: {abs(h_measured - h)/h * 100:.2f}%")

plt.tight_layout()
plt.savefig('photoelectric_effect.png', dpi=150, bbox_inches='tight')
plt.show()
```

---

## 📝 연습문제

**기초 — 자외선 파탄의 정량적 확인**

레일리-진스 법칙 $u(\nu) = \frac{8\pi\nu^2}{c^3}k_BT$를 $\nu = 0$부터 $\nu = \nu_\text{max}$까지 적분하여 에너지 밀도가 $\nu_\text{max}$의 3승에 비례함을 보여라. 그런 다음 $\nu_\text{max} \to \infty$ 극한을 취하면 왜 총 에너지가 발산하는지 설명하라. 플랑크 분포에서는 왜 이 발산이 일어나지 않는가 — $e^{h\nu/k_BT}$의 어떤 성질이 고주파 모드를 억제하는지 설명하라.

<details>
<summary>해설 보기</summary>

레일리-진스를 $[0, \nu_\text{max}]$에서 적분하면:

$$\int_0^{\nu_\text{max}} \frac{8\pi\nu^2}{c^3}k_BT\,d\nu = \frac{8\pi k_BT}{c^3}\cdot\frac{\nu_\text{max}^3}{3}$$

이것은 $\nu_\text{max}^3$에 비례하므로, $\nu_\text{max} \to \infty$이면 적분값이 무한히 커진다. 즉 무한히 많은 고주파 모드 각각에 $k_BT$를 배분하면 총 에너지가 발산한다.

플랑크 분포에서 고주파($h\nu \gg k_BT$, 즉 $x = h\nu/k_BT \gg 1$) 거동:

$$u(\nu) = \frac{8\pi h\nu^3}{c^3}\cdot\frac{1}{e^x - 1} \approx \frac{8\pi h\nu^3}{c^3}e^{-x} = \frac{8\pi h\nu^3}{c^3}e^{-h\nu/k_BT}$$

지수 감쇠 $e^{-h\nu/k_BT}$가 대수 증가 $\nu^3$보다 훨씬 빨리 감소하므로 ($\nu \to \infty$에서 $\nu^3 e^{-a\nu} \to 0$), 적분이 수렴한다. 물리적으로: 고주파 모드는 최소 에너지 $h\nu$가 열에너지 $k_BT$보다 훨씬 커서 볼츠만 인자 $e^{-h\nu/k_BT}$로 강하게 억제된다. 에너지를 연속으로 배분할 수 없기 때문이다.

</details>

---

**심화 — 원자 추락 시간 유도**

고전 전자기학의 라모 복사 공식 $P = \frac{e^2 a^2}{6\pi\varepsilon_0 c^3}$을 이용해 수소 원자 전자의 추락 시간을 유도하라. 전자의 원운동에서 $a = e^2/(4\pi\varepsilon_0 m_e r^2)$이고 총 에너지 $E = -e^2/(8\pi\varepsilon_0 r)$임을 이용하라. $\frac{dr}{dt}$에 대한 미분방정식을 세우고 $r$을 $r_0$ (보어 반지름)에서 0까지 적분해 추락 시간 $t \approx 1.6\times10^{-11}\,\text{s}$를 구하라.

<details>
<summary>해설 보기</summary>

원운동에서 쿨롱 힘 = 구심력: $\frac{e^2}{4\pi\varepsilon_0 r^2} = \frac{m_e v^2}{r}$이므로 $v^2 = \frac{e^2}{4\pi\varepsilon_0 m_e r}$.

구심가속도: $a = v^2/r = \frac{e^2}{4\pi\varepsilon_0 m_e r^2}$.

총 에너지: $E = \frac{1}{2}m_e v^2 - \frac{e^2}{4\pi\varepsilon_0 r} = -\frac{e^2}{8\pi\varepsilon_0 r}$.

$\frac{dE}{dt} = -P$ 에서:

$$\frac{e^2}{8\pi\varepsilon_0 r^2}\frac{dr}{dt} = -\frac{e^2}{6\pi\varepsilon_0 c^3}\left(\frac{e^2}{4\pi\varepsilon_0 m_e r^2}\right)^2$$

$$\frac{dr}{dt} = -\frac{e^4}{12\pi^2\varepsilon_0^2 m_e^2 c^3 r^2}$$

변수 분리: $r^2\,dr = -\frac{e^4}{12\pi^2\varepsilon_0^2 m_e^2 c^3}\,dt$.

$r_0$에서 0까지 적분:

$$-\frac{r_0^3}{3} = -\frac{e^4}{12\pi^2\varepsilon_0^2 m_e^2 c^3}\cdot t_\text{collapse}$$

$$t_\text{collapse} = \frac{12\pi^2\varepsilon_0^2 m_e^2 c^3 r_0^3}{3e^4} = \frac{m_e^2 c^3 r_0^3}{3e^4/(4\pi\varepsilon_0)^2}$$

수치 대입: $r_0 = 5.29\times10^{-11}$ m, $m_e = 9.11\times10^{-31}$ kg, $e^2/(4\pi\varepsilon_0) = 1.44$ eV·nm = $2.30\times10^{-28}$ J·m, $c = 3\times10^8$ m/s.

$$t \approx 1.6\times10^{-11}\,\text{s} \approx 16\,\text{ps}$$

이는 우주 나이($\sim 4\times10^{17}$ s)와 비교해 무한히 짧다. 고전 전자기학에 따르면 수소 원자는 존재할 수 없다.

</details>

---

**논문 비평 — 아인슈타인 1905년 광전효과 논문**

아인슈타인의 1905년 논문 "빛의 생성과 변환에 관한 발견적 관점에 대하여" (Annalen der Physik 17, 132)의 논증 구조를 비평하라. 특히: (1) 아인슈타인이 빛의 에너지 덩어리를 "발견적(heuristic)"이라고 부른 이유는 무엇인가? (2) 당시 맥스웰 전자기학의 성공을 고려할 때 광자 가설을 제안하는 것이 얼마나 급진적이었나? (3) 밀리컨이 1915년 실험으로 $h$를 측정했지만 처음에는 결과를 불신했다 — 그 이유는 무엇이었고 무엇이 그를 설득했는가?

<details>
<summary>해설 보기</summary>

**(1) 발견적 관점의 이유**: 아인슈타인은 맥스웰 방정식이 연속 전자기장을 매우 성공적으로 기술함을 잘 알고 있었다. 간섭·회절 현상은 빛의 파동성을 명확히 보인다. 광자 가설은 맥스웰 이론과 정면 충돌하므로, 그는 이것을 이론이 아니라 "발견적 관점" — 즉 실험을 이해하는 데 유용한 임시 아이디어 — 으로 제시했다. 아인슈타인 자신도 빛의 파동-입자 이중성을 수용하는 데 수년이 걸렸다.

**(2) 급진성**: 당시 맥스웰 전자기학은 빛의 속도 예측, 무선 전파 발생(헤르츠), 광학 현상 등에서 압도적인 성공을 거두고 있었다. 빛을 "덩어리"로 보는 것은 수십 년간 확립된 파동론을 부정하는 것이었다. 실제로 대부분의 물리학자들은 1920년대 콤프턴 효과가 확인될 때까지 광자 개념을 받아들이지 않았다.

**(3) 밀리컨의 전환**: 밀리컨은 1915년 실험에서 $h = 6.57\times10^{-34}$ J·s (현재값과 0.8% 차이)를 얻었지만, 광자 개념이 너무 급진적이라며 아인슈타인의 해석을 거부했다. 그는 자신의 실험이 아인슈타인의 방정식은 확인했지만 그 이론 기반은 아니라고 주장했다. 그를 최종적으로 설득한 것은 1923년 콤프턴 산란 실험 — X선이 전자와 충돌할 때 파장이 변하는 현상이 광자의 운동량 $p = h/\lambda$로 완벽히 설명되는 것 — 이었다.

**핵심 교훈**: 실험이 이론의 예측과 일치하더라도, 이론의 개념적 기반이 기존 패러다임과 충돌하면 수용에는 시간이 걸린다. 과학적 혁명은 데이터가 아니라 개념 구조의 변화다.

</details>

---

🧩 **Principle** — 레일리-진스 발산·광전효과 문턱·원자 나선 추락·저온 비열 제로, 네 독립적 실험이 "에너지는 $h\nu$ 단위로 교환된다"는 하나의 결론을 강제한다.

🔬 **Boundary** — 플랑크 법칙은 단일 광자 수준에서 QED가 필요하고, 광전효과의 '광자 실재성'은 안티번칭 실험으로야 완전히 확립된다. 원자 추락 시간은 비상대론적 추정치다.

🪜 **Emergence** — 흑체복사는 CMB 우주론(L4)으로, 아인슈타인/디바이 비열은 포논 물리학(L3 emergent-matter)으로, 광전효과는 밴드갭 공학(태양전지·CCD)으로 이어진다.

---

<div align="center">

[🏠 README](../README.md) · [다음: 양자화의 첫 단서 ▶](./02-first-quantization-clues.md)

</div>

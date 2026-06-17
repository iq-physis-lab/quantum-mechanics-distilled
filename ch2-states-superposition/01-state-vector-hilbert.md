# ⚛️ 1. 상태벡터와 힐베르트 공간

양자상태는 *왜* 벡터인가 — 그리고 그 벡터가 사는 힐베르트 공간은 어떤 구조를 가지는가. 이 문서는 "상태 = 벡터"라는 공리를 받아들이는 것이 아니라, 중첩·간섭·정규화의 세 요청이 **힐베르트 공간 구조를 강제**함을 제1원리에서 끌어낸다.

---

## 🎯 핵심 질문

> **양자상태는 왜 벡터인가, 그리고 그 벡터들의 공간은 왜 힐베르트 공간이어야 하는가?**

구체적으로 세 질문을 묶는다.

1. 전자의 "스핀 위"와 "스핀 아래"를 동시에 기술하는 수학적 대상은 무엇인가?
2. 두 상태를 합산할 때 간섭이 생기는 이유는 어디에 있는가?
3. 정규화 $\langle\psi|\psi\rangle = 1$ 은 왜 필요하고, 어떤 구조가 그것을 보장하는가?

---

## 🌍 어디서 나타나나

- **스핀-½ 입자 (전자·양성자·중성자)**: 스핀 상태는 2차원 복소 힐베르트 공간 $\mathbb{C}^2$ 의 벡터. 슈테른-게를라흐 실험이 두 개의 점으로 이 구조를 드러냈다.
- **편광된 광자**: 수평·수직 편광이 기저를 이루고, 임의의 편광 상태는 두 기저벡터의 선형결합.
- **원자의 에너지 준위**: 수소 원자의 $|1s\rangle, |2s\rangle, |2p\rangle, \ldots$ 는 무한차원 힐베르트 공간의 정규직교 기저를 구성한다.
- **양자 컴퓨터의 큐비트**: $|0\rangle$과 $|1\rangle$의 중첩이 계산의 병렬성을 가능하게 하는 바로 이 구조.
- **파동함수 $\psi(x)$**: 위치 공간 $L^2(\mathbb{R})$ — 제곱적분가능 함수들의 공간 — 이 연속적인 경우의 힐베르트 공간.

---

## 🔍 직관의 함정

**함정 1: "벡터는 화살표다"**

고전역학의 벡터는 공간에서의 방향과 크기다. 양자역학의 상태벡터는 물리 공간의 화살표가 아니다. $|+z\rangle$과 $|-z\rangle$은 서로 반대 방향의 화살표가 아니라, 서로 직교하는 수학적 대상이다.

**함정 2: "복소수는 단지 수학적 편의다"**

$\alpha \in \mathbb{C}$ 인 이유는 편의가 아니라 **필수**다. 간섭 패턴(이중슬릿, 마하-젠더 간섭계)은 진폭의 *위상*이 실재하는 물리량임을 요구한다. $|\alpha|^2 + |\beta|^2 = 1$ 에서 $\alpha, \beta \in \mathbb{R}$ 로 제한하면 위상 간섭을 기술할 수 없다.

**함정 3: "힐베르트 공간은 임의의 복소벡터공간이다"**

내적 $\langle\cdot|\cdot\rangle$ 의 존재(확률의 정의를 위한 기하학적 구조)와 **완비성**(코시 수열이 수렴) 이 두 조건이 단순 복소벡터공간과 힐베르트 공간을 구별한다. 완비성은 무한차원에서 결정적이다 — 함수 공간 $L^2$ 이 힐베르트 공간인 이유가 바로 이것.

**함정 4: "상태벡터를 알면 모든 것을 안다"**

순수상태는 $|\psi\rangle$ 로 기술되지만, 현실의 많은 계는 **혼합상태**(밀도행렬 $\hat\rho$)로 기술된다. 이 문서의 범위는 순수상태에 한정하며, 혼합상태는 Ch3에서 다룬다.

---

## ⚙️ 제1원리 유도

### 1단계: 중첩과 간섭이 선형성을 강제한다

이중슬릿 실험 (Ch1-04)의 핵심은 **진폭의 합산**이다. 슬릿 A 만 열었을 때 스크린의 확률분포를 $P_A(x)$, 슬릿 B 만 열었을 때를 $P_B(x)$, 둘 다 열었을 때를 $P_{AB}(x)$ 라 하면,

$$P_{AB}(x) \ne P_A(x) + P_B(x)$$

이것은 **진폭** $\psi_A(x), \psi_B(x)$ 가 존재하여

$$\psi_{AB}(x) = \psi_A(x) + \psi_B(x), \qquad P_{AB}(x) = |\psi_{AB}(x)|^2$$

임을 강제한다. 이 구조가 의미하는 것은: **상태를 기술하는 수학적 대상은 합산을 허용하는 벡터여야 한다**.

더 일반적으로, 두 상태 $|\psi_1\rangle$과 $|\psi_2\rangle$가 물리적으로 허용되면

$$|\psi\rangle = \alpha|\psi_1\rangle + \beta|\psi_2\rangle, \qquad \alpha, \beta \in \mathbb{C}$$

도 허용되어야 한다. 이것이 **중첩 원리(superposition principle)**이고, 이 원리는 상태공간이 **복소벡터공간**임을 강제한다.

### 2단계: 확률의 정의가 내적을 강제한다

어떤 상태 $|\psi\rangle$를 측정했을 때 특정 결과가 나올 확률을 정의하려면, 두 상태 사이의 "겹침(overlap)"을 측정하는 수학적 구조가 필요하다. 이 구조가 **내적** $\langle\cdot|\cdot\rangle$이다.

내적이 갖추어야 할 물리적 요건:

| 요건 | 수식 | 이유 |
|------|------|------|
| 확률은 실수 | $\langle\psi|\psi\rangle \in \mathbb{R}$ | $P(\text{결과}) \in [0,1]$ |
| 확률은 비음 | $\langle\psi|\psi\rangle \ge 0$ | 확률의 정의 |
| 영벡터만 노름 0 | $\langle\psi|\psi\rangle = 0 \Rightarrow |\psi\rangle = 0$ | 물리적 상태와 영벡터의 구별 |
| 선형성 (두 번째 인자) | $\langle\phi|\alpha\psi_1 + \beta\psi_2\rangle = \alpha\langle\phi|\psi_1\rangle + \beta\langle\phi|\psi_2\rangle$ | 중첩과 일관성 |
| 켤레 대칭 | $\langle\phi|\psi\rangle = \langle\psi|\phi\rangle^*$ | 확률의 실수성 |

이 다섯 조건이 정확히 **반선형 내적(sesquilinear inner product)**의 공리다.

### 3단계: 완비성이 힐베르트 공간을 정의한다

내적을 갖춘 복소벡터공간을 **내적공간**(pre-Hilbert space)이라 한다. 힐베르트 공간은 여기에 **완비성**을 추가한다:

> 코시 수열 $\{|\psi_n\rangle\}$ — 즉 $\||\psi_n\rangle - |\psi_m\rangle\| \to 0$ — 은 반드시 공간 안의 원소로 수렴한다.

왜 완비성이 필요한가? 물리적으로, 에너지 고유상태의 중첩으로 임의의 상태를 표현하려면 (무한급수의 수렴이 공간 안에 머물러야 하므로) 완비성이 없으면 그 합산이 공간 밖으로 나갈 수 있다. 수소 원자 파동함수를 에너지 고유함수로 전개할 때 이 완비성이 작동한다.

$$\mathcal{H} = \{\text{내적공간} + \text{완비성}\}$$

### 4단계: 정규화 조건의 유도

상태 $|\psi\rangle \in \mathcal{H}$ 가 물리적 상태를 기술하려면, **모든 가능한 측정 결과의 확률의 합이 1**이어야 한다. 완전한 관측가능량 $\hat A$의 고유상태 $\{|a_n\rangle\}$ (완전 정규직교 기저)로 전개하면:

$$|\psi\rangle = \sum_n c_n |a_n\rangle, \qquad c_n = \langle a_n|\psi\rangle$$

각 결과 $a_n$이 나올 확률: $P(a_n) = |c_n|^2 = |\langle a_n|\psi\rangle|^2$

확률의 합:

$$\sum_n P(a_n) = \sum_n |c_n|^2 = \sum_n \langle\psi|a_n\rangle\langle a_n|\psi\rangle = \langle\psi|\left(\sum_n |a_n\rangle\langle a_n|\right)|\psi\rangle$$

완전성 관계 $\sum_n |a_n\rangle\langle a_n| = \mathbb{1}$ (다음 문서에서 유도)를 쓰면:

$$\sum_n P(a_n) = \langle\psi|\mathbb{1}|\psi\rangle = \langle\psi|\psi\rangle$$

이것이 1이 되려면:

$$\boxed{\langle\psi|\psi\rangle = 1}$$

이것이 정규화 조건이다. **확률 보존이 정규화 조건을 강제한다.**

### 5단계: 선형성이 간섭을 낳는다

두 정규화된 상태의 중첩 $|\psi\rangle = \alpha|0\rangle + \beta|1\rangle$이 특정 관측가능량 $\hat A$의 고유상태 $|a\rangle$로 측정될 확률을 계산하자:

$$P(a) = |\langle a|\psi\rangle|^2 = |\alpha\langle a|0\rangle + \beta\langle a|1\rangle|^2$$

$$= |\alpha|^2|\langle a|0\rangle|^2 + |\beta|^2|\langle a|1\rangle|^2 + 2\,\text{Re}\left[\alpha^*\beta\langle 0|a\rangle\langle a|1\rangle\right]$$

마지막 항이 **간섭항**이다. $\alpha, \beta$의 위상이 이 항의 부호를 결정한다. **선형성(벡터합)이 간섭항을 낳는다** — 이것이 양자역학의 가장 근본적인 특징의 수학적 기원이다.

$$P(a) = |\alpha|^2 P_0(a) + |\beta|^2 P_1(a) + \underbrace{2\,\text{Re}\left[\alpha^*\beta\langle 0|a\rangle\langle a|1\rangle\right]}_{\text{간섭항}}$$

고전적 확률의 합 $P = |\alpha|^2 P_0 + |\beta|^2 P_1$과 달리, 양자역학은 **진폭을 먼저 합산하고 나중에 제곱한다.** $\square$

---

## 🧪 실험·관측 증거

**마하-젠더 간섭계**: 빔스플리터, 반사경, 위상판으로 구성된 광학 장치. 단일 광자가 두 경로의 중첩 상태로 전파될 때, 위상판의 위상 $\phi$를 조절하면 검출기 A와 B의 확률이 정확히 $\cos^2(\phi/2)$와 $\sin^2(\phi/2)$로 변한다. 이것은 고전적 강도의 합으로는 설명 불가 — **힐베르트 공간의 선형성이 직접 측정된 것**이다.

**슈테른-게를라흐 직렬 실험**: $z$방향 SG 장치로 $|+z\rangle$을 선택한 뒤 $x$방향 SG 장치를 통과시키면 $|+x\rangle = \frac{1}{\sqrt 2}(|+z\rangle + |-z\rangle)$와 $|-x\rangle = \frac{1}{\sqrt 2}(|+z\rangle - |-z\rangle)$의 두 결과가 등확률로 나온다. 이 실험은 스핀 상태공간이 2차원 복소 힐베르트 공간 $\mathbb{C}^2$임을 직접 입증한다.

**이중슬릿 (전자, C₆₀ 분자)**: Ch1-04 에서 상세히 다뤘다. 간섭 패턴은 진폭의 선형 중첩이 실재함의 직접 증거.

---

## 🔬 경계

**경계 1: 힐베르트 공간의 차원**

- 스핀-½: $\dim \mathcal{H} = 2$
- 조화진동자: $\dim \mathcal{H} = \infty$ (가산 무한)
- 장론의 Fock 공간: $\dim \mathcal{H} = \infty$ (비가산 무한 — 연속 스펙트럼)

**경계 2: 중첩 소멸 (결잃음)**

힐베르트 공간의 중첩 원리는 **닫힌 계**에 적용된다. 실제 물리계는 환경과 상호작용하고, 이 상호작용이 환경과의 **얽힘(entanglement)**을 유도하여 관측 가능한 중첩을 소멸시킨다. 이 과정이 **결잃음(decoherence)**이다. 거시적 대상(야구공)이 중첩을 보이지 않는 이유가 바로 이것 — Ch2-05와 entanglement-measurement-distilled에서 상세히 다룬다.

**경계 3: 상대론적 양자역학**

힐베르트 공간 구조는 비상대론적 양자역학의 틀이다. 상대론적으로는 입자 수가 보존되지 않아 단일 입자의 힐베르트 공간으로는 부족하다 → **Fock 공간** (양자장론의 언어).

**경계 4: 관측 불가능한 위상**

전체 위상 $e^{i\theta}|\psi\rangle$는 $|\psi\rangle$와 동일한 물리적 상태를 기술한다. 물리적으로 의미 있는 것은 **상대적** 위상이다. 따라서 물리적 상태 공간은 엄밀히 $\mathcal{H}$의 **사영공간** $P\mathcal{H}$.

---

## 🧬 횡단 원리

**선형성의 편재**: 고전역학의 포아송 구조(L1), 파동방정식(L1), 그리고 힐베르트 공간 — 세 레이어 모두에서 선형성이 핵심 역할을 한다. 양자역학에서 선형성은 중첩·간섭을 낳고, 고전역학에서 선형화는 정규모드(L1 oscillations)를 낳으며, 이 정규모드 구조가 양자 조화진동자로 이어진다 (Ch5-05).

**내적과 보존량**: 힐베르트 공간의 내적 구조는 유니터리 시간발전을 강제한다 — $\langle\psi(t)|\psi(t)\rangle = 1$이 모든 $t$에 대해 성립해야 하므로 시간발전 연산자 $\hat U$는 반드시 유니터리 $\hat U^\dagger \hat U = \mathbb{1}$. 이것은 뇌터의 양자판 (Ch4-03)과 직결된다.

**푸리에 이중성**: 위치 표현 $\psi(x) \in L^2(\mathbb{R})$과 운동량 표현 $\phi(p) \in L^2(\mathbb{R})$은 같은 힐베르트 공간의 두 기저 표현이다. 푸리에 변환이 두 표현을 연결하고, 이것이 위치-운동량 불확정성의 수학적 기원이다 (Ch4-01, L1 oscillations).

---

## 🪜 창발

**양자장론 (QFT)**: 단일 입자의 힐베르트 공간 $\mathcal{H}$를 확장한 Fock 공간 $\mathcal{F} = \bigoplus_{n=0}^\infty \mathcal{H}^{\otimes n}$에서 장을 기술한다. 조화진동자의 사다리 연산자 (Ch5-05)가 입자 생성·소멸 연산자로 승격되어 장론의 언어가 된다.

**양자 정보**: 힐베르트 공간의 텐서곱 구조 $\mathcal{H}_A \otimes \mathcal{H}_B$가 **얽힘**의 수학적 기반. 큐비트는 $\mathbb{C}^2$의 원소이고, $n$-큐비트 레지스터는 $(\mathbb{C}^^2)^{\otimes n} = \mathbb{C}^{2^n}$ — 지수적으로 성장하는 힐베르트 공간이 양자 계산의 "속도"의 원천.

**창발 물질 (응집물리)**: 다체 시스템의 힐베르트 공간은 단일 입자 힐베르트 공간의 (반)대칭화된 텐서곱. 페르미온은 교대화 텐서곱(반대칭) → 파울리 배타 원리 → 페르미 바다 → 금속·반도체·절연체의 구분.

---

## 📐 예측·반증

**예측 1**: 스핀-½ 입자를 $z$방향으로 측정하여 $|+z\rangle$을 선택한 뒤, 임의의 방향 $\hat n = (\sin\theta\cos\phi, \sin\theta\sin\phi, \cos\theta)$으로 측정하면 $|+\hat n\rangle$이 나올 확률은

$$P(+\hat n\,|\,+z) = \cos^2(\theta/2)$$

이다. **검증**: 슈테른-게를라흐 실험으로 $\theta$를 변화시키며 측정 — $\cos^2(\theta/2)$ 패턴이 정확히 재현된다.

**예측 2**: 마하-젠더 간섭계에서 한 팔의 위상을 $\phi$만큼 변화시키면 검출기 확률이 $\cos^2(\phi/2)$로 진동한다.

**반증 시도**: 만약 상태공간이 실수 벡터공간($\mathbb{R}^n$)이라면 위상 간섭이 불가능하고, 마하-젠더 간섭계의 결과를 설명할 수 없다. Stueckelberg(1960)와 최근 Renou et al.(2021)의 실험은 복소수 힐베르트 공간이 실수 힐베르트 공간으로 대체될 수 없음을 입증했다.

---

## 🤔 다음 질문

힐베르트 공간과 상태벡터를 정의했다. 그런데 $|\psi\rangle = \alpha|0\rangle + \beta|1\rangle$이 "0이면서 동시에 1"이라는 말이 정말 맞는가? 기저를 바꾸면 이 벡터가 "중첩"이 아닌 상태가 되는 것 아닌가?

**다음 문서 [02. 중첩의 진짜 의미](./02-meaning-of-superposition.md)** 에서 이 질문에 답한다 — "동시에 둘"이라는 직관을 정밀하게 교정하고, 중첩이 **기저 의존적** 개념임을 보인다.

---

🧩 **Principle** — 중첩(간섭)·확률(내적)·완비성의 세 요청이 힐베르트 공간 구조를 강제하며, 선형성이 간섭항을 낳는다.

🔬 **Boundary** — 환경과의 상호작용(결잃음)이 중첩을 소멸시키고, 상대론적 확장은 Fock 공간을 요구하며, 전체 위상은 관측 불가하다.

🪜 **Emergence** — 힐베르트 공간의 텐서곱이 얽힘과 양자 계산의 지수적 공간을 낳고, Fock 공간의 사다리 연산자가 양자장론의 언어가 된다.

---

### 실험 1 — 슈테른-게를라흐: $\cos^2(\theta/2)$ 검증

```python
"""
실험 1: 스핀-½ 상태의 힐베르트 공간 구조 검증
z-방향 측정으로 |+z⟩ 선택 후 θ 방향 측정 확률 P(+n̂|+z) = cos²(θ/2)
"""
import numpy as np
import matplotlib.pyplot as plt

# 스핀-½ 기저 벡터 (2차원 복소 힐베르트 공간 C²)
up_z   = np.array([1.0 + 0j, 0.0 + 0j])   # |+z⟩
down_z = np.array([0.0 + 0j, 1.0 + 0j])   # |-z⟩

def spin_eigenstate(theta, phi):
    """방향 (θ,φ)에서의 스핀-업 고유상태 |+n̂⟩"""
    return np.array([
        np.cos(theta / 2),
        np.exp(1j * phi) * np.sin(theta / 2)
    ])

theta_vals = np.linspace(0, np.pi, 300)
phi = 0.0  # 방위각

# 이론 예측: P = cos²(θ/2)
P_theory = np.cos(theta_vals / 2)**2

# 힐베르트 공간 내적으로 계산: P = |⟨+n̂|+z⟩|²
P_computed = np.array([
    abs(np.vdot(spin_eigenstate(theta, phi), up_z))**2
    for theta in theta_vals
])

# ---- 몬테카를로로 "실험" 시뮬레이션 ----
np.random.seed(42)
N_exp = 3000  # 실험 횟수
theta_exp = np.linspace(0, np.pi, 20)
P_mc = np.zeros(len(theta_exp))

for i, theta in enumerate(theta_exp):
    state = spin_eigenstate(theta, phi)
    # |⟨+z|+n̂⟩|² 로 위쪽 결과 확률 계산
    prob_up = abs(np.vdot(up_z, state))**2
    # 베르누이 시행 N_exp번
    outcomes = np.random.rand(N_exp) < prob_up
    P_mc[i] = outcomes.mean()

# ---- 그래프 ----
fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(12, 5))
fig.suptitle("스핀-½ 힐베르트 공간: Stern-Gerlach 검증", fontsize=14, fontweight='bold')

ax1.plot(np.degrees(theta_vals), P_theory, 'b-', lw=2, label=r'이론: $\cos^2(\theta/2)$')
ax1.plot(np.degrees(theta_vals), P_computed, 'r--', lw=2, alpha=0.7, label='힐베르트 내적 계산')
ax1.scatter(np.degrees(theta_exp), P_mc, color='green', zorder=5, s=60, label=f'몬테카를로 ({N_exp}회)')
ax1.set_xlabel('θ (도)')
ax1.set_ylabel('$P(+\\hat{n} \\mid +z)$')
ax1.set_title('측정 확률 vs 각도')
ax1.legend()
ax1.grid(alpha=0.3)
ax1.set_ylim(-0.05, 1.05)

# 정규화 검증
norms = [abs(np.vdot(spin_eigenstate(t, phi), spin_eigenstate(t, phi))) for t in theta_vals]
ax2.plot(np.degrees(theta_vals), norms, 'b-', lw=2)
ax2.axhline(1.0, color='r', ls='--', lw=1, label='기대값: 1.0')
ax2.set_xlabel('θ (도)')
ax2.set_ylabel(r'$\langle\psi|\psi\rangle$')
ax2.set_title('정규화 조건 검증')
ax2.legend()
ax2.grid(alpha=0.3)
ax2.set_ylim(0.95, 1.05)

plt.tight_layout()
plt.savefig('ch2_01_stern_gerlach.png', dpi=150, bbox_inches='tight')
plt.show()

# 수치 확인
print("=== 힐베르트 공간 구조 검증 ===")
print(f"이론 P(θ=90°) = cos²(45°) = {np.cos(np.pi/4)**2:.6f}")
print(f"내적 계산    = {abs(np.vdot(spin_eigenstate(np.pi/2, 0), up_z))**2:.6f}")
print(f"몬테카를로   ≈ {P_mc[10]:.4f}  (θ≈90°)")
print(f"\n내적 ⟨+z|-z⟩ = {np.vdot(up_z, down_z):.6f}  (직교성 확인)")
print(f"|+z⟩ 정규화  = {np.vdot(up_z, up_z):.6f}")
print(f"|+x⟩ 정규화  = {np.vdot(spin_eigenstate(np.pi/2,0), spin_eigenstate(np.pi/2,0)):.6f}")
```

### 실험 2 — 마하-젠더 간섭계: 선형성이 간섭을 낳는다

```python
"""
실험 2: 마하-젠더 간섭계 — 진폭의 선형 중첩이 간섭을 낳음을 수치로 확인
힐베르트 공간 구조: 확률진폭을 먼저 더하고 나중에 제곱
"""
import numpy as np
import matplotlib.pyplot as plt

def beamsplitter(state, reflectivity=0.5):
    """50:50 빔스플리터 (유니터리 변환)
    
    |in1⟩ → (1/√2)(|out1⟩ + i|out2⟩)
    |in2⟩ → (1/√2)(i|out1⟩ + |out2⟩)
    
    행렬: BS = (1/√2) [[1, i], [i, 1]]
    """
    r = np.sqrt(reflectivity)
    t = np.sqrt(1 - reflectivity)
    BS = np.array([[t, 1j * r],
                   [1j * r, t]])
    return BS @ state

def phase_shifter(state, phi, arm=0):
    """팔(arm)에 위상 φ 부여"""
    P = np.eye(2, dtype=complex)
    P[arm, arm] = np.exp(1j * phi)
    return P @ state

# 단일 광자 입력: |in⟩ = |1,0⟩ (경로 A)
initial = np.array([1.0 + 0j, 0.0 + 0j])

phi_values = np.linspace(0, 2 * np.pi, 500)
P_detector_A = np.zeros(len(phi_values))
P_detector_B = np.zeros(len(phi_values))

for idx, phi in enumerate(phi_values):
    # 마하-젠더: BS1 → 위상판 → BS2
    after_bs1   = beamsplitter(initial)
    after_phase = phase_shifter(after_bs1, phi, arm=0)
    after_bs2   = beamsplitter(after_phase)
    
    P_detector_A[idx] = abs(after_bs2[0])**2
    P_detector_B[idx] = abs(after_bs2[1])**2

# 이론 예측
P_A_theory = np.cos(phi_values / 2)**2
P_B_theory = np.sin(phi_values / 2)**2

# 고전적 예측 (중첩 없이 강도만 더하면)
# 각 팔에 1/2의 "고전 강도"만 있다고 가정하면 간섭항 없음
P_A_classical = 0.5 * np.ones_like(phi_values)

fig, axes = plt.subplots(1, 2, figsize=(13, 5))
fig.suptitle("마하-젠더 간섭계: 힐베르트 선형성 → 간섭", fontsize=13, fontweight='bold')

ax = axes[0]
ax.plot(np.degrees(phi_values), P_detector_A, 'b-', lw=2, label='검출기 A (수치)')
ax.plot(np.degrees(phi_values), P_A_theory, 'r--', lw=2, alpha=0.8, label=r'이론: $\cos^2(\phi/2)$')
ax.plot(np.degrees(phi_values), P_A_classical, 'gray', ls=':', lw=2, label='고전적 예측 (1/2)')
ax.set_xlabel('위상 φ (도)')
ax.set_ylabel('검출 확률')
ax.set_title('검출기 A')
ax.legend(fontsize=9)
ax.grid(alpha=0.3)
ax.set_ylim(-0.05, 1.1)

ax = axes[1]
ax.plot(np.degrees(phi_values), P_detector_B, 'g-', lw=2, label='검출기 B (수치)')
ax.plot(np.degrees(phi_values), P_B_theory, 'r--', lw=2, alpha=0.8, label=r'이론: $\sin^2(\phi/2)$')
ax.plot(np.degrees(phi_values), P_detector_A + P_detector_B, 'k-', lw=1.5,
        alpha=0.5, label='A+B 합 (확률 보존)')
ax.set_xlabel('위상 φ (도)')
ax.set_ylabel('검출 확률')
ax.set_title('검출기 B + 확률 보존')
ax.legend(fontsize=9)
ax.grid(alpha=0.3)
ax.set_ylim(-0.05, 1.1)

plt.tight_layout()
plt.savefig('ch2_01_mach_zehnder.png', dpi=150, bbox_inches='tight')
plt.show()

# 수치 검증
print("=== 마하-젠더 간섭계 ===")
print(f"φ=0°:   P_A={P_detector_A[0]:.6f}, P_B={P_detector_B[0]:.6f}, P_A+P_B={P_detector_A[0]+P_detector_B[0]:.6f}")
print(f"φ=180°: P_A={P_detector_A[249]:.6f}, P_B={P_detector_B[249]:.6f}")
print(f"φ=90°:  P_A={P_detector_A[124]:.6f} (이론 0.5), P_B={P_detector_B[124]:.6f}")
print(f"\n확률 보존 최대 오차: {max(abs(P_detector_A + P_detector_B - 1)):.2e}")
print(f"→ 고전 예측(1/2)과 달리 0~1 범위를 진동: 선형성이 간섭을 낳는다")
```

---

## 📝 연습문제

**기초** · **심화** · **논문 비평** 순으로 구성된다.

---

**문제 1 (기초)** — 정규화 조건

$|\psi\rangle = \alpha|+z\rangle + \beta|-z\rangle$ 이 정규화되어 있다고 하자($\langle\psi|\psi\rangle = 1$). $|+z\rangle, |-z\rangle$이 정규직교 기저일 때, $|\alpha|^2 + |\beta|^2 = 1$임을 내적의 정의에서 직접 유도하라. 그리고 $\alpha = \frac{1}{\sqrt{2}}, \beta = \frac{i}{\sqrt{2}}$일 때 이 조건이 만족됨을 확인하라.

<details>
<summary>해설 펼치기</summary>

$\langle\psi|\psi\rangle = (\alpha^*\langle+z| + \beta^*\langle-z|)(\alpha|+z\rangle + \beta|-z\rangle)$

$= |\alpha|^2\langle+z|+z\rangle + \alpha^*\beta\langle+z|-z\rangle + \beta^*\alpha\langle-z|+z\rangle + |\beta|^2\langle-z|-z\rangle$

정규직교 조건 $\langle+z|+z\rangle = \langle-z|-z\rangle = 1$, $\langle+z|-z\rangle = \langle-z|+z\rangle = 0$ 을 쓰면:

$\langle\psi|\psi\rangle = |\alpha|^2 + |\beta|^2$

이것이 1이 되어야 하므로 $|\alpha|^2 + |\beta|^2 = 1$. $\square$

$\alpha = \frac{1}{\sqrt 2}, \beta = \frac{i}{\sqrt 2}$이면 $|\alpha|^2 = \frac{1}{2}, |\beta|^2 = \frac{|i|^2}{2} = \frac{1}{2}$이므로 합은 1. 이 상태의 물리적 의미: $z$방향으로 측정하면 각각 $\frac{1}{2}$ 확률로 $+z$ 또는 $-z$. 그러나 $x$방향으로 측정하면 $|+x\rangle = \frac{1}{\sqrt 2}(|+z\rangle + |-z\rangle)$과의 내적이 $\frac{1}{\sqrt 2}\cdot\frac{1+i}{2}$... 이는 $|+x\rangle$이 나올 확률이 $\frac{1}{2}$임을 준다.
</details>

---

**문제 2 (심화)** — 실수 힐베르트 공간의 불충분성

상태공간을 실수 벡터공간 $\mathbb{R}^n$으로 제한하면 마하-젠더 간섭계를 기술할 수 없음을 다음 단계로 보여라. (a) 실수 50:50 빔스플리터 행렬을 $\frac{1}{\sqrt 2}\begin{pmatrix}1&1\\-1&1\end{pmatrix}$로 정의하고, 위상판을 $\begin{pmatrix}\cos\phi & -\sin\phi\\ \sin\phi & \cos\phi\end{pmatrix}$ (실수 회전)으로 정의하라. (b) 이 때 검출기 A의 확률 $P_A(\phi)$를 계산하고 복소 경우와 비교하라. (c) Renou et al., *Nature* **600**, 625 (2021)이 무엇을 입증했는지 한 문단으로 서술하라.

<details>
<summary>해설 펼치기</summary>

(a) 실수 BS: $M = \frac{1}{\sqrt 2}\begin{pmatrix}1&1\\-1&1\end{pmatrix}$. 입력 $|1,0\rangle^T$에 적용하면 $M|1,0\rangle^T = \frac{1}{\sqrt 2}(1,-1)^T$.

위상판(실수 회전 $\phi$): $R(\phi) = \begin{pmatrix}\cos\phi & -\sin\phi\\ \sin\phi & \cos\phi\end{pmatrix}$.

$R(\phi)\frac{1}{\sqrt 2}(1,-1)^T = \frac{1}{\sqrt 2}(\cos\phi + \sin\phi, \sin\phi - \cos\phi)^T$

두 번째 BS: $M \cdot \frac{1}{\sqrt 2}(\cos\phi+\sin\phi, \sin\phi-\cos\phi)^T$.

첫 번째 성분(검출기 A): $\frac{1}{2}[(\cos\phi+\sin\phi) + (\sin\phi-\cos\phi)] = \sin\phi$. 따라서 $P_A = \sin^2\phi$.

복소 경우: $P_A = \cos^2(\phi/2)$. 두 함수는 위상도 주기도 다르다 — 특히 실수 경우는 $\phi=0$에서 $P_A=0$, 복소 경우는 $P_A=1$.

(c) Renou et al. (2021)은 삼각형 네트워크에서 공유 얽힘 자원을 써서 어떤 실수 힐베르트 공간 이론으로도 재현할 수 없는 상관관계를 실험으로 관측했다. 이는 양자역학의 힐베르트 공간이 복소수 위에 정의되어야 함을 물리적으로 입증한 것으로, "복소수는 편의"라는 입장을 실험적으로 반증한다.
</details>

---

**문제 3 (논문 비평)** — Stueckelberg의 실수 양자역학

E.C.G. Stueckelberg (1960)는 실수 힐베르트 공간 위에서 양자역학을 재공식화하려 시도했다. (a) Stueckelberg의 접근에서 복소수 구조를 어떻게 "구출"하는지 (슈퍼선택 연산자 $J$ 도입) 개략적으로 서술하라. (b) 이 접근과 표준 복소 힐베르트 공간 접근의 물리적 차이는 무엇인가? (c) Renou et al. (2021)의 결과가 Stueckelberg 접근에 어떤 함의를 갖는지 논하라. 힌트: Wootters (1990), *Annals of Physics* **197**, 62 참조.

<details>
<summary>해설 펼치기</summary>

(a) Stueckelberg는 실수 힐베르트 공간 $\mathcal{H}_\mathbb{R}$에 연산자 $J$($J^2=-1$, 켤레 선형)를 도입하여 복소 구조를 모방한다. $\psi \in \mathcal{H}_\mathbb{R}$에서 "$i$" 역할을 $J$가 수행한다. 슈뢰딩거 방정식은 $\partial_t\psi = J\hat H\psi/\hbar$가 된다.

(b) 단일 입자계에서는 두 접근이 동등하다 — 복소 상태 $\psi_c = \psi_1 + i\psi_2$를 실수 쌍 $(\psi_1, \psi_2)$로 표현하면 수학적으로 같다. 그러나 다중 입자계(텐서곱)에서 $J$가 **공유**되어야 하는가(글로벌) 아니면 각 입자마다 정의되는가(로컬)에 따라 예측이 갈린다.

(c) Renou et al.은 로컬 실수 이론(각 입자의 Hilbert 공간이 실수)으로 재현 불가능한 상관관계를 실험으로 확인했다. 이는 Stueckelberg 접근에서도 $J$가 로컬일 수 없음, 즉 표준 복소 힐베르트 공간이 실질적으로 필요함을 의미한다. 단, 글로벌 $J$가 있는 실수 이론이 완전히 배제된 것은 아니라는 미묘함도 있다 — Wootters(1990)는 실수 이론이 추가 "자매 입자"와 함께 성립할 수 있음을 보였다.
</details>

---

<div align="center">

[◀ 이전: 양자역학의 충격](../ch1-why-quantum/05-quantum-shock.md) · [🏠 README](../README.md) · [다음: 중첩의 진짜 의미 ▶](./02-meaning-of-superposition.md)

</div>

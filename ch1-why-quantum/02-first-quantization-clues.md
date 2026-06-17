# ⚛️ 2. 양자화의 첫 단서

플랑크·아인슈타인·보어는 각자의 방식으로 양자 규칙을 제안했다. 이들은 "왜 이산인가"에 대한 첫 답을 내놓았지만, 동시에 더 깊은 질문을 열었다 — 왜 *이* 규칙이어야 하는가.

---

## 🎯 핵심 질문

플랑크의 $E = h\nu$, 아인슈타인의 광자, 보어의 양자 조건 $L = n\hbar$은 각각 어떤 실험을 설명했고, 어떤 질문에 답하지 못했는가? "이산 에너지"라는 개념이 처음 등장한 맥락과, 그 규칙들이 *임시방편*임을 인식하면서도 쓸 수밖에 없었던 이유는 무엇인가? 그리고 이 잠정적인 답들이 어떻게 더 깊은 이론(Ch1-03, Ch2 이후)으로의 빚을 남겼는가?

---

## 🌍 어디서 나타나나

- **원자 스펙트럼**: 수소 원자는 특정 파장의 빛만 방출·흡수한다. 발머(1885)는 가시광선 스펙트럼을 $\lambda = B\cdot n^2/(n^2-4)$ ($n=3,4,5,...$)으로 기술했다. 이것이 이산 에너지 준위의 첫 증거.
- **프랑크-헤르츠 실험(1914)**: 전자를 수은 증기에 가속하면 4.9 eV 간격으로 에너지를 잃는다. 원자가 특정 에너지 덩어리만 흡수함을 직접 보인다.
- **보어 모형의 성공과 한계**: 수소 스펙트럼을 정량적으로 예측하지만, 헬륨(전자 두 개) 이상에서 실패한다.

---

## 🔍 직관의 함정

**함정 1 — "보어 모형은 틀렸으니 무의미하다"**: 보어 모형은 원자의 올바른 기술이 아니다. 그러나 $E_n = -13.6\,\text{eV}/n^2$라는 에너지 준위는 완전한 양자역학의 수소 원자 해(Ch5-06)와 정확히 일치한다. 틀린 모형이 맞는 에너지를 주는 이유는 Ch1-03(물질파 정상파 조건)에서 밝혀진다.

**함정 2 — "플랑크의 양자화는 진동자에 대한 것이다"**: 플랑크의 원래 가정은 흑체 벽의 *진동자*가 에너지를 $h\nu$ 단위로 교환한다는 것이다. 복사장 자체의 양자화(광자)는 아인슈타인이 1905년에 제안했다. 이 두 가지는 개념적으로 다르다.

**함정 3 — "$L = n\hbar$는 왜 각운동량이 정수배인가"**: 보어는 이 조건을 대응원리(양자수가 클수록 고전역학에 가까워야 한다)에서 동기를 얻었지만, 이것이 *왜* 성립하는지는 설명하지 않았다. 진짜 이유는 드브로이 물질파의 정상파 조건이다(Ch1-03).

**함정 4 — "광자는 빛의 입자다"**: 광자는 정지질량이 없고 파동함수를 가지며, 간섭·회절 현상에서는 파동처럼 행동한다. "입자"라는 단어는 오해를 낳는다. 광자는 고전 입자가 아니라 *양자 전자기장의 들뜸 양자*다(QFT의 언어).

---

## ⚙️ 제1원리 유도

### 플랑크의 에너지 양자화 조건

주파수 $\nu$의 조화진동자 앙상블을 고려한다. 각 진동자의 에너지가 연속이 아니라 이산값

$$E_n = n h\nu, \quad n = 0, 1, 2, \ldots$$

만 가능하다고 가정하면, 볼츠만 분포에 의해 에너지 $E_n$에 있을 확률은

$$p_n = \frac{e^{-E_n/k_BT}}{Z}, \quad Z = \sum_{n=0}^{\infty} e^{-nh\nu/k_BT}$$

$\beta = h\nu/k_BT$로 놓으면 $Z = \sum_{n=0}^{\infty} e^{-n\beta} = \frac{1}{1-e^{-\beta}}$ (등비급수).

평균 에너지:

$$\langle E \rangle = \sum_{n=0}^{\infty} n h\nu \cdot p_n = \frac{h\nu}{Z}\sum_{n=0}^{\infty} n e^{-n\beta} = h\nu \cdot \frac{-\partial}{\partial\beta}\ln Z$$

$\ln Z = -\ln(1-e^{-\beta})$이므로

$$\langle E \rangle = h\nu \cdot \frac{e^{-\beta}}{1-e^{-\beta}} = \frac{h\nu}{e^{\beta}-1} = \frac{h\nu}{e^{h\nu/k_BT}-1}$$

이것을 상태 밀도 $g(\nu) = 8\pi\nu^2/c^3$에 곱하면 플랑크 분포가 나온다. $\square$

**핵심**: 이 유도에서 사용된 유일한 가정은 $E_n = nh\nu$이다. 왜 에너지가 이산이어야 하는지는 이 수준에서 설명되지 않는다. 플랑크 본인은 이것을 수학적 트릭으로 여겼다.

---

### 아인슈타인의 광자 가설과 콤프턴 산란

아인슈타인(1905)은 빛이 에너지 $E = h\nu$, 운동량 $p = h/\lambda = h\nu/c$의 입자(광자)로 이루어진다고 제안했다.

**콤프턴 효과(1923)에서의 검증**: 광자가 정지한 전자와 충돌한다. 에너지-운동량 보존을 적용하자.

입사 광자: $E_\gamma = h\nu$, $\vec{p}_\gamma = h\nu/c$ (방향 $\hat{x}$).
산란 광자: $E_{\gamma'} = h\nu'$, 방향 $\theta$.
반동 전자: 에너지 $E_e$, 운동량 $\vec{p}_e$.

에너지 보존: $h\nu + m_e c^2 = h\nu' + E_e$.
운동량 보존 ($x$, $y$ 성분).

이를 연립해 풀면 (**콤프턴 공식**):

$$\Delta\lambda = \lambda' - \lambda = \frac{h}{m_e c}(1 - \cos\theta)$$

여기서 $\lambda_C = h/(m_e c) = 2.426\times10^{-12}\,\text{m}$는 **콤프턴 파장**이다.

이 예측은 광자의 운동량 $p = h/\lambda$를 사용한 것이며, 고전 전자기학(전자가 빛의 주파수를 변화시킬 수 없음)으로는 $\Delta\lambda$를 설명할 수 없다. $\square$

---

### 보어 모형: 양자 조건 $L = n\hbar$

보어(1913)는 수소 원자에 두 가지 가정을 도입했다:

**가정 1**: 전자는 "허용된" 원형 궤도에서만 운동하며, 이 궤도에서는 에너지를 방출하지 않는다.

**가정 2 (양자 조건)**: 허용 궤도는 각운동량이 $\hbar$의 정수배인 것들이다:

$$L = m_e v r = n\hbar, \quad n = 1, 2, 3, \ldots$$

이 두 가정에서 수소 원자 에너지를 유도한다.

쿨롱 힘 = 구심력:

$$\frac{e^2}{4\pi\varepsilon_0 r^2} = \frac{m_e v^2}{r} \quad \Rightarrow \quad m_e v^2 = \frac{e^2}{4\pi\varepsilon_0 r}$$

양자 조건 $m_e v r = n\hbar$에서 $v = n\hbar/(m_e r)$을 대입:

$$m_e \left(\frac{n\hbar}{m_e r}\right)^2 = \frac{e^2}{4\pi\varepsilon_0 r}$$

허용 반지름:

$$r_n = \frac{4\pi\varepsilon_0\hbar^2}{m_e e^2}\cdot n^2 = a_0 n^2, \quad a_0 = \frac{4\pi\varepsilon_0\hbar^2}{m_e e^2} \approx 5.29\times10^{-11}\,\text{m}$$

$a_0$가 **보어 반지름**이다. 전체 에너지 $E = \frac{1}{2}m_e v^2 - \frac{e^2}{4\pi\varepsilon_0 r} = -\frac{e^2}{8\pi\varepsilon_0 r_n}$:

$$\boxed{E_n = -\frac{m_e e^4}{2(4\pi\varepsilon_0)^2\hbar^2}\cdot\frac{1}{n^2} = -\frac{13.6\,\text{eV}}{n^2}}$$

**전이 진동수**: $n_i \to n_f$ 전이에서 방출되는 광자의 에너지:

$$h\nu = E_{n_i} - E_{n_f} = 13.6\,\text{eV}\left(\frac{1}{n_f^2} - \frac{1}{n_i^2}\right)$$

이것이 **발머-리드베리 공식**이다. $n_f = 2$이면 발머 계열 (가시광선), $n_f = 1$이면 라이먼 계열 (자외선), $n_f = 3$이면 파셴 계열 (적외선). $\square$

---

### 잠정성: 이 모형이 설명하지 못하는 것

보어 모형은 다음을 설명하지 못한다:

1. **왜** $L = n\hbar$인가 — 이 규칙은 직접 유도된 것이 아니라 가정이다.
2. 헬륨 이상의 원자 에너지 준위 (두 전자 이상의 상호작용).
3. 원자 전이의 세기(선 강도)와 선택 규칙.
4. 스핀 관련 효과 (미세구조, 제만 효과).
5. 분자 결합.

이 모형은 "이산 에너지"라는 개념을 수소에 대해 정량화했지만, *왜* 이산인지의 진짜 이유는 드브로이(Ch1-03)와 슈뢰딩거(Ch5)에서야 나온다.

---

## 🧪 실험·관측 증거

**수소 스펙트럼 — 발머 계열**: 관측된 파장과 보어 모형 예측의 비교.

| 전이 | 파장 (이론) | 파장 (실험) | 오차 |
|------|------------|------------|------|
| $n=3\to2$ (H$\alpha$) | 656.3 nm | 656.3 nm | $<0.01\%$ |
| $n=4\to2$ (H$\beta$) | 486.1 nm | 486.1 nm | $<0.01\%$ |
| $n=5\to2$ (H$\gamma$) | 434.0 nm | 434.1 nm | $0.02\%$ |
| $n=6\to2$ (H$\delta$) | 410.2 nm | 410.2 nm | $<0.01\%$ |

**프랑크-헤르츠 실험**: 전자가 수은 원자에서 4.9 eV씩 에너지를 잃는다. 이는 수은의 첫 번째 들뜸 에너지에 해당하며, 에너지의 이산 흡수를 직접 입증한다.

**리드베리 상수**: $R_\infty = m_e e^4/(8\varepsilon_0^2 h^3 c) = 1.0974\times10^7\,\text{m}^{-1}$. 플랑크 상수, 전자 질량, 전자 전하로만 구성된 이 상수가 모든 수소 스펙트럼 선을 단 하나의 공식으로 기술한다.

---

## 🔬 경계

- **헬륨**: 전자 두 개의 상호작용 때문에 보어 모형은 헬륨 에너지조차 10% 이상 틀린다. 다전자 원자는 완전한 슈뢰딩거 방정식이 필요하다.
- **미세구조**: 수소 스펙트럼 선을 고해상도로 보면 이중선 구조가 보인다(스핀-궤도 결합). 보어 모형에는 스핀이 없다.
- **제만 효과**: 자기장 속에서 에너지 준위가 갈라진다. 보어 모형은 이것을 부분적으로만 설명한다.
- **대응원리의 한계**: 보어가 양자 조건을 정당화하는 데 사용한 대응원리($n\to\infty$에서 양자 → 고전)는 큰 양자수에서는 유용하지만, 소수 원리가 아니다.

---

## 🧬 횡단 원리

- **이산 스펙트럼 = 경계조건의 결과**: 보어의 양자 조건 $L = n\hbar$는 나중에 $2\pi r = n\lambda$ (드브로이 정상파, Ch1-03)로 재해석된다. 이것은 경계조건이 연속 값을 끊는 L1(oscillations-waves)의 구조와 동일하다. 현의 정수 배음, 파이프의 정상파, 보어 궤도 — 같은 수학.
- **광자의 에너지-진동수 관계**: $E = h\nu$는 상대론적 에너지-운동량 $E = pc$에서 $p = h/\lambda = h\nu/c$로 일관된다. 이것은 나중에 $E = \hbar\omega$, $p = \hbar k$로 쓰여 드브로이 관계의 파동 버전이 된다.
- **양자수의 기원**: 보어의 $n$은 임시 규칙이지만, 완전한 이론에서 $n$은 수소 파동함수의 마디 수에서 자연스럽게 나온다(Ch5-06). 양자수는 "가정"이 아니라 경계조건과 정규화에서 "강제"된다.

---

## 🪜 창발

- **보어 모형 → 수소 원자 → 주기율표**: $E_n = -13.6\,\text{eV}/n^2$는 수소에서는 정확하지만 다전자 원자에서는 변형된다. 그러나 주양자수 $n$, 궤도 양자수 $\ell$, 자기 양자수 $m$의 구조는 유지되며 이것이 주기율표의 껍질 구조를 만든다(Ch5-06, emergent-quantum-matter).
- **리드베리 원자**: 매우 높은 양자수 $n$의 수소 원자(리드베리 원자)는 지름이 마이크로미터 수준이고 고전 궤도처럼 행동한다. 대응원리의 실험적 실현.
- **레이저의 원리**: 들뜸 상태 $n_i$에서 바닥 상태 $n_f$로의 전이에서 $h\nu = E_{n_i} - E_{n_f}$인 광자가 방출된다. 유도 방출(아인슈타인 $A,B$ 계수, 1917)이 레이저의 원리다.

---

## 📐 예측·반증

1. **수소 스펙트럼 선**: 발머 공식의 예측은 0.01% 이내의 정밀도로 실험과 일치한다. 보어 모형의 가장 강력한 성공.
2. **이온화 에너지**: 수소의 이온화 에너지($n=1$에서 $\infty$로) = 13.6 eV. 측정값: 13.598 eV. 오차 0.01% 이내.
3. **보어 반지름 $a_0$**: X선 회절, 전자 산란으로 측정한 수소 원자 크기와 일치.
4. **반증 — 헬륨**: 보어 모형은 헬륨 이온(He$^+$, 전자 하나)은 정확히 예측하지만 중성 헬륨(전자 둘)의 이온화 에너지(24.59 eV)를 맞추지 못한다. 이것이 모형의 한계이자 반증.

---

## 🤔 다음 질문

보어의 양자 조건 $L = n\hbar$는 왜 성립하는가? 이 질문에 드브로이(1924)는 "전자도 파동이다"라는 답을 제시했다. 궤도 둘레가 드브로이 파장의 정수배일 때만 정상파가 형성되고 — 그것이 바로 허용 궤도다.

다음 문서(Ch1-03)에서는 $\lambda = h/p$로부터 시작해 물질파의 개념, 데이비슨-거머 실험, 그리고 정상파 조건이 보어 궤도를 어떻게 *설명*하는지를 유도한다.

---

### 실험 1 — 수소 스펙트럼 시각화: 보어 모형 예측

```python
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.patches as mpatches

# 물리 상수
h = 6.626e-34   # J·s
c = 3e8         # m/s
eV = 1.602e-19  # J

# 수소 에너지 준위 (보어 모형)
def E_hydrogen(n):
    return -13.6 / n**2  # eV

# 발머-리드베리 공식: 파장 계산
def wavelength_nm(n_i, n_f):
    """전이 n_i -> n_f의 파장 (nm)"""
    delta_E = (E_hydrogen(n_f) - E_hydrogen(n_i)) * eV  # J (음수, 방출)
    if delta_E >= 0:
        return None
    nu = -delta_E / h
    lam = c / nu * 1e9  # nm
    return lam

fig, axes = plt.subplots(1, 2, figsize=(14, 6))

# 왼쪽: 에너지 준위 다이어그램
ax = axes[0]
n_levels = range(1, 9)
colors_series = {'라이먼 (n_f=1)': '#6366f1', '발머 (n_f=2)': '#10b981',
                 '파셴 (n_f=3)': '#f59e0b'}

for n in n_levels:
    E = E_hydrogen(n)
    ax.axhline(E, xmin=0.2, xmax=0.8, color='gray', lw=1.5)
    ax.text(0.85, E, f'n={n}  {E:.2f} eV', va='center', fontsize=9)

# 발머 계열 전이 표시
for n_i in [3, 4, 5, 6]:
    lam = wavelength_nm(n_i, 2)
    E_i = E_hydrogen(n_i)
    E_f = E_hydrogen(2)
    ax.annotate('', xy=(0.5, E_f), xytext=(0.5, E_i),
                arrowprops=dict(arrowstyle='->', color='#10b981', lw=2))
    ax.text(0.55, (E_i + E_f)/2, f'{lam:.0f} nm', fontsize=8, color='#10b981')

ax.set_xlim(0, 1)
ax.set_ylim(-15, 1)
ax.set_ylabel('에너지 (eV)', fontsize=12)
ax.set_title('수소 원자 에너지 준위와 발머 계열', fontsize=12)
ax.set_xticks([])
ax.axhline(0, color='black', lw=0.8, ls='--')
ax.text(0.1, 0.3, '이온화 에너지 = 0', fontsize=9, color='black')

# 오른쪽: 발머 계열 스펙트럼 (가시광선)
ax2 = axes[1]
lam_range = np.linspace(380, 780, 2000)
spectrum = np.zeros_like(lam_range)

# 발머 계열 선 (n_f=2, n_i=3,4,5,6)
balmer_lines = []
for n_i in range(3, 10):
    lam = wavelength_nm(n_i, 2)
    if lam and 380 <= lam <= 780:
        balmer_lines.append((lam, n_i))

# 가우시안 선형(선폭 2 nm)
for lam_c, n_i in balmer_lines:
    spectrum += np.exp(-((lam_range - lam_c)/2)**2)

# 가시광선 색상 배경
for i in range(len(lam_range)-1):
    lam_c_val = lam_range[i]
    if lam_c_val < 450:
        col = [0.3, 0.1, 0.9]
    elif lam_c_val < 495:
        col = [0.0, 0.2, 1.0]
    elif lam_c_val < 570:
        col = [0.1, 0.9, 0.1]
    elif lam_c_val < 620:
        col = [1.0, 0.8, 0.0]
    elif lam_c_val < 680:
        col = [1.0, 0.3, 0.0]
    else:
        col = [0.8, 0.0, 0.0]
    alpha = spectrum[i] * 0.8
    ax2.axvspan(lam_range[i], lam_range[i+1], alpha=min(alpha, 1.0),
                color=col)

for lam_c, n_i in balmer_lines:
    ax2.axvline(lam_c, color='white', lw=2, alpha=0.9)
    ax2.text(lam_c, 0.8, f'n={n_i}→2\n{lam_c:.0f}nm',
             ha='center', fontsize=7, color='white',
             bbox=dict(boxstyle='round,pad=0.2', facecolor='black', alpha=0.5))

ax2.set_xlim(380, 780)
ax2.set_ylim(0, 1)
ax2.set_xlabel('파장 (nm)', fontsize=12)
ax2.set_title('수소 발머 계열 스펙트럼', fontsize=12)
ax2.set_yticks([])

plt.tight_layout()
plt.savefig('hydrogen_spectrum_bohr.png', dpi=150, bbox_inches='tight')
plt.show()

# 이론값 출력
print("발머 계열 파장 (보어 모형):")
for n_i in [3, 4, 5, 6, 7]:
    lam = wavelength_nm(n_i, 2)
    if lam:
        print(f"  n={n_i}→2: λ = {lam:.2f} nm")

print(f"\n이온화 에너지: {abs(E_hydrogen(1)):.3f} eV")
print(f"보어 반지름: a₀ = {5.292e-11*1e10:.4f} Å")
```

---

### 실험 2 — 프랑크-헤르츠 실험 시뮬레이션: 이산 에너지 흡수

```python
import numpy as np
import matplotlib.pyplot as plt

# 프랑크-헤르츠 실험 시뮬레이션
# 전자가 수은 증기를 통과하면서 4.9 eV마다 에너지를 잃는다

E_excitation = 4.9  # eV (수은 첫 번째 들뜸 에너지)
V = np.linspace(0, 30, 1000)  # 가속 전압 [V]

def frank_hertz_current(V, V_excite=4.9, V_contact=1.5, broadening=0.3):
    """
    프랑크-헤르츠 전류 곡선 시뮬레이션
    전자가 V_excite 마다 에너지를 잃고 전류가 감소
    """
    V_eff = V - V_contact  # 접촉 전위차 보정
    current = np.zeros_like(V)

    for i, v in enumerate(V_eff):
        if v < 0:
            current[i] = 0
        else:
            # 몇 번의 충돌이 가능한가
            n_collisions = int(v / V_excite)
            residual = v - n_collisions * V_excite
            # 남은 에너지 + 약간의 감쇠
            base_current = residual * np.exp(-n_collisions * 0.3)
            # 가우시안 브로드닝
            current[i] = max(0, base_current)

    # 실험적 잡음 추가
    rng = np.random.default_rng(42)
    noise = rng.normal(0, 0.01, len(V))
    return np.maximum(0, current + noise)

current = frank_hertz_current(V)

fig, axes = plt.subplots(1, 2, figsize=(13, 5))

ax = axes[0]
ax.plot(V, current, color='#6366f1', lw=2)
ax.set_xlabel('가속 전압 [V]', fontsize=12)
ax.set_ylabel('수집 전류 [a.u.]', fontsize=12)
ax.set_title('프랑크-헤르츠 실험 (수은, E_exc = 4.9 eV)', fontsize=12)

# 극솟값 표시 (4.9 eV 간격)
for k in range(1, 7):
    v_dip = 1.5 + k * 4.9
    if v_dip <= 30:
        ax.axvline(v_dip, color='tomato', ls='--', alpha=0.7)
        ax.text(v_dip, max(current)*1.05, f'{v_dip:.1f}V',
                ha='center', fontsize=8, color='tomato')

ax.set_xlim(0, 30)
ax.grid(alpha=0.3)

# 실험의 물리적 해석
ax2 = axes[1]
n_photons = np.arange(1, 8)
energies_eV = n_photons * E_excitation
wavelength_nm = (6.626e-34 * 3e8) / (energies_eV * 1.602e-19) * 1e9

ax2.bar(n_photons, energies_eV, color='#6366f1', alpha=0.7, label='흡수 에너지')
ax2.axhline(E_excitation, color='tomato', ls='--',
            label=f'수은 들뜸 에너지 = {E_excitation} eV')

for i, (n, E) in enumerate(zip(n_photons, energies_eV)):
    ax2.text(n, E + 0.3, f'{E:.1f} eV', ha='center', fontsize=8)

ax2.set_xlabel('충돌 횟수', fontsize=12)
ax2.set_ylabel('총 흡수 에너지 [eV]', fontsize=12)
ax2.set_title('이산 에너지 흡수: 4.9 eV씩 계단식', fontsize=12)
ax2.legend(fontsize=10)
ax2.grid(alpha=0.3, axis='y')

plt.tight_layout()
plt.savefig('frank_hertz.png', dpi=150, bbox_inches='tight')
plt.show()

print("프랑크-헤르츠 실험 핵심:")
print(f"수은 첫 번째 들뜸 에너지: {E_excitation} eV")
print(f"대응 파장: {(6.626e-34*3e8)/(4.9*1.602e-19)*1e9:.1f} nm (자외선)")
print("\n보어 모형 예측 - 수소 계열:")
h_const = 6.626e-34
c_val = 3e8
eV_val = 1.602e-19
R_H = 1.0974e7  # 리드베리 상수
for n_f in [1, 2, 3]:
    series_name = ['라이먼', '발머', '파셴'][n_f-1]
    print(f"  {series_name} 계열 (n_f={n_f}): n_i = {n_f+1}부터 시작")
    for n_i in [n_f+1, n_f+2, n_f+3]:
        lam = 1/(R_H*(1/n_f**2 - 1/n_i**2)) * 1e9
        print(f"    n={n_i}→{n_f}: λ = {lam:.1f} nm")
```

---

## 📝 연습문제

**기초 — 보어 반지름과 에너지 준위 유도**

보어의 두 가정 (쿨롱 힘 = 구심력, $L = n\hbar$)으로부터 허용 반지름 $r_n = a_0 n^2$과 에너지 $E_n = -13.6\,\text{eV}/n^2$을 직접 유도하라. 여기서 $a_0 = 4\pi\varepsilon_0\hbar^2/(m_e e^2)$임을 보여라. 또한 $n=1$ 상태의 전자 속도 $v_1$을 계산하고, 그것이 광속의 몇 퍼센트인지 구하라 ($v_1/c = \alpha \approx 1/137$, 미세구조 상수).

<details>
<summary>해설 보기</summary>

**쿨롱 힘 = 구심력**: $\frac{e^2}{4\pi\varepsilon_0 r^2} = \frac{m_e v^2}{r}$이므로

$$m_e v^2 = \frac{e^2}{4\pi\varepsilon_0 r} \tag{1}$$

**양자 조건**: $m_e v r = n\hbar$이므로 $v = \frac{n\hbar}{m_e r}$을 (1)에 대입:

$$m_e \cdot \frac{n^2\hbar^2}{m_e^2 r^2} = \frac{e^2}{4\pi\varepsilon_0 r}$$

$$r_n = \frac{4\pi\varepsilon_0 n^2 \hbar^2}{m_e e^2} = a_0 n^2, \quad a_0 = \frac{4\pi\varepsilon_0\hbar^2}{m_e e^2} \approx 5.29\times10^{-11}\,\text{m}$$

**에너지**: $E = \frac{1}{2}m_e v^2 - \frac{e^2}{4\pi\varepsilon_0 r}$. (1)에서 $\frac{1}{2}m_e v^2 = \frac{e^2}{8\pi\varepsilon_0 r}$이므로

$$E_n = \frac{e^2}{8\pi\varepsilon_0 r_n} - \frac{e^2}{4\pi\varepsilon_0 r_n} = -\frac{e^2}{8\pi\varepsilon_0 r_n} = -\frac{m_e e^4}{2(4\pi\varepsilon_0)^2\hbar^2}\cdot\frac{1}{n^2} \approx -\frac{13.6\,\text{eV}}{n^2}$$

**$n=1$ 속도**: $v_1 = \frac{\hbar}{m_e a_0} = \frac{e^2}{4\pi\varepsilon_0\hbar} = \alpha c$, 여기서

$$\alpha = \frac{e^2}{4\pi\varepsilon_0\hbar c} \approx \frac{1}{137.036}$$

$v_1 = c/137 \approx 2.19\times10^6\,\text{m/s}$, 광속의 0.73%. 비상대론적 근사가 타당함을 확인할 수 있다.

</details>

---

**심화 — 대응원리: 큰 $n$에서 고전역학으로의 수렴**

보어 모형에서 $n \to n-1$ 전이의 주파수가 큰 $n$에서 고전적 궤도 주파수로 수렴함을 보여라 (대응원리의 정량적 검증).

즉, $\nu_\text{전이}(n \to n-1) \xrightarrow{n\to\infty} \nu_\text{궤도}(n)$임을 증명하라. 여기서 궤도 주파수는 $\nu_\text{orbit} = v_n/(2\pi r_n)$이다.

<details>
<summary>해설 보기</summary>

**전이 주파수** ($n \to n-1$):

$$h\nu_\text{전이} = E_n - E_{n-1} = -\frac{13.6}{n^2} + \frac{13.6}{(n-1)^2} = 13.6\,\text{eV}\cdot\frac{2n-1}{n^2(n-1)^2}$$

$n \gg 1$에서 $2n-1 \approx 2n$, $(n-1)^2 \approx n^2$이므로:

$$\nu_\text{전이} \approx \frac{13.6\,\text{eV}}{h}\cdot\frac{2n}{n^4} = \frac{27.2\,\text{eV}}{hn^3}$$

**궤도 주파수**: $v_n = v_1/n$, $r_n = a_0 n^2$이므로

$$\nu_\text{orbit} = \frac{v_n}{2\pi r_n} = \frac{v_1/n}{2\pi a_0 n^2} = \frac{v_1}{2\pi a_0 n^3}$$

$v_1 = \alpha c = e^2/(4\pi\varepsilon_0\hbar)$이고 $a_0 = \hbar^2/(m_e e^2/4\pi\varepsilon_0)$이므로

$$\nu_\text{orbit} = \frac{m_e e^4}{(4\pi\varepsilon_0)^2\hbar^3}\cdot\frac{1}{2\pi n^3} = \frac{13.6\,\text{eV}}{h}\cdot\frac{2}{n^3} = \frac{27.2\,\text{eV}}{hn^3}$$

$\nu_\text{전이}(n \to n-1) = \nu_\text{orbit}(n)$. 대응원리가 정량적으로 성립한다. $\square$

이것은 단순한 수치 일치가 아니다 — 보어는 이 조건에서 역으로 $E_n \propto 1/n^2$을 유도했다. 즉 대응원리가 보어 모형의 *생성 원리*였다.

</details>

---

**논문 비평 — 보어의 1913년 논문과 그 역사적 맥락**

보어의 1913년 논문 시리즈 "원자와 분자의 구조에 대하여" (Philosophical Magazine 26, 1-25)의 논증을 비평하라. 특히: (1) 보어는 어떤 기준으로 "허용 궤도"를 선택했는가 — 그의 논거는 연역인가 귀납인가? (2) 조머펠트(1916)가 보어 모형을 타원 궤도로 일반화했을 때 미세구조를 올바르게 예측했지만 이후 완전한 양자역학이 그것을 *다시* 올바르게 유도한다 — 이 사례가 "옳은 결과, 틀린 이유"의 사례로서 물리학 방법론에 대해 무엇을 말하는가?

<details>
<summary>해설 보기</summary>

**(1) 허용 궤도 선택의 논거**: 보어는 연역이 아니라 귀납(혹은 역추론)을 사용했다. 그는 발머 공식 $\nu = R_H(1/n_f^2 - 1/n_i^2)$이 이미 알려진 사실임을 알고, "에너지 차이가 두 정수의 역제곱 차이에 비례한다"는 것에서 에너지 준위가 $E_n \propto -1/n^2$임을 역추론했다. 양자 조건 $L = n\hbar$는 이 에너지 구조를 낳는 가장 단순한 규칙으로 *선택*된 것이다. 이것은 발견이라기보다는 *발명*에 가깝다.

**(2) "옳은 결과, 틀린 이유"의 방법론적 함의**: 조머펠트의 타원 궤도 모형은 상대론적 효과를 통해 미세구조 상수 $\alpha$를 포함하는 에너지 보정을 올바르게 계산했다. 하지만 그의 물리적 그림(잘 정의된 타원 궤도)은 틀렸다 — 전자는 궤도를 갖지 않는다.

이 사례는 물리학 방법론에서 **구조적 정합성**(structural coherence)의 중요성을 보여준다. 어떤 이론이 올바른 숫자를 내더라도, 그 숫자를 낳는 구조가 더 근본적인 원리에서 *유도될 수 없다면*, 그것은 임시방편이다. 보어-조머펠트 모형의 양자 조건은 슈뢰딩거 방정식의 경계조건에서야 비로소 *설명*된다. "옳은 결과"는 이론의 충분조건이 아니라 필요조건일 뿐이다.

현대 물리학의 또 다른 사례: 파인만의 경로적분(1948)은 슈뢰딩거 방정식과 동치이지만, 그 개념적 구조는 훨씬 더 풍부하고 QFT로 자연스럽게 일반화된다. "같은 결과, 다른 구조" — 어느 구조가 더 근본적인지는 일반화 가능성에서 드러난다.

</details>

---

🧩 **Principle** — 플랑크 $E=h\nu$, 아인슈타인 광자, 보어 $L=n\hbar$는 각각 독립적으로 "에너지 이산성"을 수소 스펙트럼·흑체복사·광전효과와 연결했지만, *왜* 이 규칙인지는 드브로이-슈뢰딩거에게 빚으로 남겼다.

🔬 **Boundary** — 보어 모형은 수소·수소 유사 이온에서만 정확하고, 헬륨 이상에서 실패한다. 미세구조·제만 효과·스핀은 보어 모형의 밖이다.

🪜 **Emergence** — 보어의 $n$은 완전한 이론에서 파동함수의 마디 수로 재해석되고(Ch5-06), 주기율표의 껍질 구조(Ch5-06, emergent-matter)와 레이저 원리(유도 방출)로 이어진다.

---

<div align="center">

[◀ 이전: 고전이 실패한 곳](./01-classical-collapse.md) · [🏠 README](../README.md) · [다음: 물질파 ▶](./03-matter-waves.md)

</div>

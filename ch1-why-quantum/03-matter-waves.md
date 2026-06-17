# ⚛️ 3. 물질파

1924년 루이 드브로이는 박사 논문에서 "전자도 파장을 가진다"고 제안했다. 3년 후 데이비슨과 거머는 전자빔이 니켈 결정에서 회절하는 것을 관측해 이를 확인했다. 물질이 파동이라는 사실은 보어의 임시방편적 양자 조건에 첫 번째 진짜 이유를 제공했다.

---

## 🎯 핵심 질문

드브로이의 $\lambda = h/p$는 어떤 논리에서 나왔는가? 전자가 파동이라는 주장을 어떤 실험이, 어떤 정밀도로 확인했는가? 그리고 정상파 조건 $2\pi r = n\lambda$가 보어의 양자 조건 $L = n\hbar$를 어떻게 *설명*하는가 — "가정"을 "결과"로 격하시키는 이 유도는 무엇을 의미하는가?

---

## 🌍 어디서 나타나나

- **전자 회절**: 전자빔을 얇은 결정이나 이중슬릿에 통과시키면 회절 무늬가 나타난다. 드브로이 파장이 결정 격자 간격과 비슷할 때($\sim 0.1\,\text{nm}$) 회절이 명확하다.
- **전자 현미경**: 전자의 드브로이 파장($\sim 0.004\,\text{nm}$ at 100 keV)이 가시광선($\sim 400\,\text{nm}$)보다 훨씬 짧아 원자 수준의 해상도를 가능하게 한다.
- **중성자 회절**: 중성자도 파장을 가지며, 격자 속에서 회절한다. 단백질 결정 구조 분석에 사용된다.
- **냉원자 간섭계**: 레이저로 냉각된 원자($T \sim 10^{-6}\,\text{K}$)는 드브로이 파장이 $\sim \mu\text{m}$ 수준이 되어 거시적 간섭 무늬를 만든다.
- **보어 궤도의 정당화**: 정상파 조건이 보어의 임시 양자 조건을 설명한다.

---

## 🔍 직관의 함정

**함정 1 — "빛은 파동이고 전자는 입자다"**: 뉴턴 시대부터 이어진 구분이다. 드브로이는 이 이분법을 무너뜨렸다. 더 정확한 언어는 "빛과 전자는 모두 양자 객체이며, 어떤 실험을 하느냐에 따라 파동 또는 입자처럼 행동한다"이다.

**함정 2 — "파동이면 퍼져야 하지 않나"**: 전자빔을 이중슬릿에 통과시키면 간섭 무늬가 나타나지만, 형광 스크린에서는 점으로 검출된다. 이 "파동이면서 점"이라는 역설은 Ch1-04(이중슬릿)에서 정면으로 다룬다.

**함정 3 — "드브로이 파장은 비상대론적 근사 아닌가"**: $\lambda = h/p$는 상대론적으로도 유효하다. 상대론에서 4-운동량 $p^\mu = (E/c, \vec{p})$이고 드브로이 관계는 $p^\mu = \hbar k^\mu$이다. 비상대론적 한계에서 $p = m_e v$, 상대론적으로는 $p = \gamma m_e v$.

**함정 4 — "보어 궤도의 정상파 조건은 비유일 뿐이다"**: 아니다. 드브로이의 조건 $2\pi r = n\lambda$에 $\lambda = h/p = h/(m_e v)$를 대입하면 $m_e v r = n\hbar$, 즉 보어의 양자 조건이 정확히 나온다. 비유가 아니라 수학적으로 동치다.

---

## ⚙️ 제1원리 유도

### 드브로이 관계의 유도 동기

드브로이(1924)는 아인슈타인의 빛-입자 이중성에서 역전된 논리를 적용했다.

**빛에 대한 이중성** (이미 알려진 사실):
- 파동으로서: 진동수 $\nu$, 파장 $\lambda$
- 입자로서: 에너지 $E = h\nu$, 운동량 $p = h/\lambda$

**드브로이의 역전**: "빛이 파동이면서 입자라면, 전자와 같은 물질 입자도 파동 성질을 가질 수 있지 않은가?"

물질 입자(질량 $m$, 운동량 $p$)에 대한 드브로이 가설:

$$\boxed{\lambda = \frac{h}{p}}$$

이것을 **드브로이 파장**이라 한다. 드브로이는 또한 에너지 $E$와 진동수 $\nu$의 관계

$$E = h\nu = \hbar\omega$$

도 물질에 적용될 것으로 제안했다. 현대적으로:

$$\vec{p} = \hbar\vec{k}, \quad E = \hbar\omega$$

여기서 $\vec{k}$는 파수벡터, $\omega = 2\pi\nu$는 각진동수. $\square$

---

### 상대론적 일관성 확인

아인슈타인의 에너지-운동량 관계: $E^2 = (pc)^2 + (m_0 c^2)^2$.

광자($m_0 = 0$): $E = pc$이므로 $p = E/c = h\nu/c = h/\lambda$. 일관.

전자 (정지 상태): $p = 0$이면 드브로이 파장이 정의되지 않는다. 정지 전자는 파장이 없다. 이것은 $\lambda = h/p$가 운동하는 입자에만 의미 있음을 보인다.

전자 (비상대론적, $v \ll c$): $p = m_e v$이므로 $\lambda = h/(m_e v) = h/\sqrt{2m_e K}$ (운동에너지 $K = \frac{1}{2}m_e v^2$).

수치: 가속 전압 $V$에서 전자의 운동에너지 $K = eV$이면

$$\lambda = \frac{h}{\sqrt{2m_e eV}} = \frac{1.226\,\text{nm}}{\sqrt{V[\text{V}]}}$$

$V = 100\,\text{V}$: $\lambda = 0.123\,\text{nm}$ (원자 간격과 비슷!)
$V = 100\,\text{kV}$: $\lambda = 0.00388\,\text{nm}$ (전자현미경) $\square$

---

### 정상파 조건 → 보어 양자 조건

전자가 수소 핵(양성자) 주위를 반지름 $r$의 원형 궤도로 운동한다고 하자. 드브로이에 따르면 전자는 파장 $\lambda = h/(m_e v)$의 파동이다.

**정상파 조건**: 궤도를 한 바퀴 돌았을 때 파동이 자신과 위상이 맞아야 한다 — 그렇지 않으면 파동이 상쇄 간섭으로 소멸한다. 이 조건은

$$2\pi r = n\lambda, \quad n = 1, 2, 3, \ldots$$

$\lambda = h/(m_e v)$를 대입:

$$2\pi r = n \cdot \frac{h}{m_e v}$$

$$m_e v r = \frac{nh}{2\pi} = n\hbar$$

이것이 정확히 **보어의 양자 조건** $L = n\hbar$이다. $\square$

보어가 *가정*으로 도입했던 규칙이 드브로이 파장의 정상파 조건에서 *결과*로 나온다. "가정"이 "결과"로 바뀌었다 — 이것이 물리 이론의 발전 방식이다.

물리적 해석: 허용 궤도는 전자 파동의 정상파가 형성되는 궤도다. 정수 $n$은 궤도에 맞는 파장의 수 — 즉 *마디 수*다. 고전 현의 배음 구조(L1 oscillations-waves)와 동일한 수학이다.

---

### 데이비슨-거머 실험의 정량적 분석

데이비슨과 거머(1927)는 54 eV 전자빔을 니켈 결정에 쏘아 산란 패턴을 분석했다.

브래그 조건(X선 회절과 동일): $2d\sin\theta = m\lambda$ (보강 간섭)

여기서 $d$는 결정 면간 간격, $\theta$는 입사각, $m$은 정수.

니켈의 격자 간격: $d \approx 0.091\,\text{nm}$.

54 eV 전자의 드브로이 파장: $\lambda = 1.226/\sqrt{54} \approx 0.167\,\text{nm}$.

$m=1$에서 보강 간섭 조건: $\sin\theta = \lambda/(2d) = 0.167/(2\times0.091) \approx 0.917$, $\theta \approx 66°$.

데이비슨-거머가 측정한 최강 산란 각도: 산란각 50° (입사각 65°에서 공명). 이론과 일치한다.

이것은 전자가 파장을 가진다는 최초의 직접 실험적 증거다. 독립적으로 G.P. 톰슨(J.J. 톰슨의 아들)도 같은 해 전자 회절을 확인했다. 데이비슨과 G.P. 톰슨은 1937년 노벨물리학상을 받았다. $\square$

---

## 🧪 실험·관측 증거

| 실험 | 연도 | 입자 | 드브로이 파장 | 결과 |
|------|------|------|--------------|------|
| 데이비슨-거머 | 1927 | 전자 (54 eV) | 0.167 nm | 니켈 회절 확인 |
| G.P. 톰슨 | 1927 | 전자 (수 keV) | ~0.01 nm | 금박 회절 무늬 |
| 에스터만-슈테른 | 1930 | 수소 분자 | ~0.1 nm | 분자 회절 |
| 중성자 회절 | 1946 | 중성자 | ~0.1 nm | 결정 구조 분석 |
| C$_{60}$ 분자 | 1999 | 풀러렌(60 탄소) | ~0.005 nm | 거시 분자 회절 |
| BEC 원자 간섭계 | 2000년대 | 냉원자 | ~µm | 거시적 물질파 |

특히 풀러렌(C$_{60}$, 분자량 720 amu) 회절 실험(차일링거 그룹, 1999)은 고전 입자로만 생각했던 거시 분자에서도 파동 간섭이 일어남을 보였다.

---

## 🔬 경계

- **거시 세계에서의 물질파**: 야구공($m = 0.145\,\text{kg}$, $v = 40\,\text{m/s}$)의 드브로이 파장: $\lambda = h/(mv) \approx 1.1\times10^{-34}\,\text{m}$. 이것은 관측 가능한 어떤 크기보다도 작다. 거시 물체의 파동 성질은 원리적으로 존재하지만 실험적으로는 접근 불가능하다. 이것이 고전-양자 경계의 실질적 기준 중 하나다.
- **결잃음(decoherence)**: 분자 크기가 커질수록 환경과의 상호작용이 많아져 파동 간섭이 급속히 사라진다. C$_{60}$ 실험에서 이미 분자를 주변 공기와 충돌시키면 간섭 무늬가 사라진다(Ch3-05, entanglement-measurement).
- **드브로이 파장과 파속**: 자유 입자의 드브로이 파동은 평면파이지만, 실제 전자는 파속(wave packet)이다. 파속은 위상 속도와 군 속도가 다를 수 있다 (Ch2-01).
- **상대론적 영역**: $K \sim m_e c^2$ (약 511 keV)에서 $\lambda = h/\sqrt{2m_e K}$ 대신 상대론적 운동량 $p = \gamma m_e v$를 사용해야 한다.

---

## 🧬 횡단 원리

- **정상파 = 경계조건이 허용 모드를 선택**: 현의 배음($\lambda_n = 2L/n$), 보어 궤도($2\pi r = n\lambda$), 무한 우물($\psi(0) = \psi(L) = 0$, Ch5-03) — 모두 같은 구조다. "이산성"은 경계조건이 강제한다.
- **파수벡터와 운동량**: $\vec{p} = \hbar\vec{k}$는 드브로이 관계의 파동수 언어다. 이것은 나중에 $[\hat{x}, \hat{p}] = i\hbar$의 위치-운동량 교환자(Ch4-02)와 불확정성 원리(Ch4-01)로 이어진다. 물리적 직관: 파장이 짧을수록(운동량 확정, $\Delta p$ 작음) 파속이 넓게 퍼져야 한다($\Delta x$ 큼). 이것이 $\Delta x \Delta p \geq \hbar/2$의 푸리에 기원이다(L1 oscillations-waves).
- **상태의 파동함수**: 드브로이 파동은 슈뢰딩거 방정식(Ch5-01)의 $\psi(x,t)$로 이어진다. 드브로이가 보인 것은 "입자에 파동함수를 붙일 수 있다"는 아이디어다. 슈뢰딩거가 그 파동이 만족하는 방정식을 찾았다.

---

## 🪜 창발

- **전자 현미경 (TEM/SEM)**: 100 keV 전자의 $\lambda \approx 0.004\,\text{nm}$은 X선보다 짧아 원자 해상도 이미징이 가능하다. 현대 재료과학·생물학의 핵심 도구.
- **저에너지 전자 회절 (LEED)**: 표면 구조 분석. 드브로이 파장이 표면 원자 간격($\sim 0.1\,\text{nm}$)과 일치하는 에너지를 선택.
- **원자 간섭계**: 냉원자의 드브로이 파동을 이용한 중력 측정, GPS 정밀도 보정, 관성 센서. 드브로이가 상상한 것보다 훨씬 정밀한 측정 도구.
- **물질파 → 양자장론**: 드브로이의 아이디어는 결국 "모든 입자는 장의 양자"라는 QFT의 관점으로 심화된다. 전자는 전자장의 들뜸 양자이며, 그 장이 파동 방정식을 만족한다.

---

## 📐 예측·반증

1. **브래그 조건**: 결정 격자 간격 $d$, 가속 전압 $V$로 최강 산란 각도 $\theta$를 예측. $\sin\theta = \frac{m\lambda}{2d} = \frac{m}{2d}\cdot\frac{1.226\,\text{nm}}{\sqrt{V}}$. 임의의 $V$, $d$에서 반증 가능하며, 모든 전자 회절 실험에서 확인된다.
2. **드브로이 파장 스케일**: 전자 현미경의 분해능 한계가 $\lambda$에 비례해야 한다. 100 keV TEM에서 점 분해능 $\sim 0.2\,\text{nm}$ — 이론 예측과 일치.
3. **물질파 간섭 가시성**: 파속이 슬릿 간격보다 좁으면 간섭이 사라진다. 이것은 $\Delta x \Delta p \geq \hbar/2$와 연결된 반증 가능한 예측이다.
4. **분자 회절의 질량 의존성**: $\lambda = h/p = h/\sqrt{2mK}$이므로 같은 온도($K \sim k_BT$)에서 무거운 분자일수록 파장이 짧다. C$_{60}$과 더 무거운 분자들의 간섭 무늬 간격 비교로 확인된다.

---

## 🤔 다음 질문

드브로이 파동은 *무엇의* 파동인가? 전자기파는 전기장과 자기장의 파동이다. 그렇다면 "전자의 파동"은 무엇이 진동하는가?

이 질문에 대한 보른(1926)의 답 — "$|\psi|^2$은 전자를 발견할 확률밀도다" — 은 Ch2-01(상태벡터)과 Ch3-01(보른 규칙)에서 다룬다.

그러나 그 전에 Ch1-04(이중슬릿)에서는 "단 하나의 전자"를 이중슬릿에 통과시키면 어떤 일이 일어나는지를 살핀다. 이것이 양자역학의 핵심 미스터리다.

---

### 실험 1 — 드브로이 파장 계산과 데이비슨-거머 재현

```python
import numpy as np
import matplotlib.pyplot as plt

# 물리 상수
h = 6.626e-34   # J·s
m_e = 9.109e-31 # kg (전자 질량)
m_p = 1.673e-27 # kg (양성자 질량)
m_n = 1.675e-27 # kg (중성자 질량)
eV = 1.602e-19  # J
c = 3e8         # m/s

def de_broglie_wavelength(KE_eV, mass_kg):
    """드브로이 파장 계산 (비상대론적)"""
    KE_J = KE_eV * eV
    p = np.sqrt(2 * mass_kg * KE_J)
    return h / p * 1e10  # 단위: Å (옹스트롬)

# 가속 전압 범위
V_range = np.logspace(0, 5, 500)  # 1 V ~ 100 kV

# 여러 입자의 드브로이 파장
particles = {
    '전자': m_e,
    '양성자': m_p,
    '중성자': m_n,
    '헬륨-4': 4 * m_p,
}

fig, axes = plt.subplots(1, 2, figsize=(13, 5))

ax = axes[0]
colors = ['#6366f1', '#10b981', '#f59e0b', '#ef4444']
for (name, mass), color in zip(particles.items(), colors):
    wavelengths = [de_broglie_wavelength(V, mass) for V in V_range]
    ax.loglog(V_range, wavelengths, color=color, lw=2, label=name)

# 주요 스케일 표시
ax.axhline(1.0, color='gray', ls='--', alpha=0.7, label='1 Å (원자 간격)')
ax.axhline(0.1, color='silver', ls=':', alpha=0.7, label='0.1 Å')
ax.axvline(54, color='tomato', ls='--', alpha=0.5)  # 데이비슨-거머
ax.text(54, 3, '데이비슨-거머\n(54 eV)', ha='center', fontsize=8, color='tomato')
ax.axvline(1e5, color='blue', ls='--', alpha=0.5)   # 전자현미경
ax.text(1e5, 5, 'TEM\n(100 kV)', ha='center', fontsize=8, color='blue')

ax.set_xlabel('운동에너지 [eV]', fontsize=12)
ax.set_ylabel('드브로이 파장 [Å]', fontsize=12)
ax.set_title('드브로이 파장 vs 운동에너지', fontsize=12)
ax.legend(fontsize=10)
ax.grid(True, which='both', alpha=0.3)
ax.set_ylim(1e-4, 100)

# 오른쪽: 데이비슨-거머 실험 시뮬레이션 (브래그 회절)
ax2 = axes[1]
d_Ni = 0.091e-9  # 니켈 격자 간격 [m]
KE_DG = 54  # 데이비슨-거머 실험 에너지 [eV]
lam_DG = h / np.sqrt(2 * m_e * KE_DG * eV)  # [m]
print(f"54 eV 전자 드브로이 파장: λ = {lam_DG*1e10:.3f} Å")

# 산란 각도 범위
theta_range = np.linspace(0, 90, 1000)  # 도
theta_rad = np.radians(theta_range)

# 브래그 반사 강도 (1차, m=1)
# 보강: 2d sin(theta) = lambda → 조건 접근 시 강도 증가
# 실제 데이비슨-거머는 입사각 고정, 산란각 변화 → 여기서는 산란각 변화 모델링
intensity = np.zeros_like(theta_range)
for m_order in [1, 2, 3]:
    sin_condition = m_order * lam_DG / (2 * d_Ni)
    if sin_condition <= 1:
        theta_peak = np.degrees(np.arcsin(sin_condition))
        intensity += np.exp(-((theta_range - theta_peak)/2)**2) * (1/m_order**2)
        ax2.axvline(theta_peak, color='tomato', ls='--', alpha=0.7)
        ax2.text(theta_peak, max(intensity)*1.05,
                 f'm={m_order}\nθ={theta_peak:.1f}°',
                 ha='center', fontsize=8, color='tomato')

ax2.plot(theta_range, intensity, color='#6366f1', lw=2)
ax2.set_xlabel('산란각 θ [°]', fontsize=12)
ax2.set_ylabel('산란 강도 [a.u.]', fontsize=12)
ax2.set_title(f'데이비슨-거머 실험 (54 eV 전자, λ={lam_DG*1e10:.2f} Å)', fontsize=11)
ax2.set_xlim(0, 90)
ax2.grid(alpha=0.3)

plt.tight_layout()
plt.savefig('de_broglie_davisson_germer.png', dpi=150, bbox_inches='tight')
plt.show()

print(f"\n니켈 격자 간격: d = {d_Ni*1e10:.3f} Å")
print(f"브래그 조건 (m=1): 2d sin(θ) = λ → sin(θ) = {lam_DG/(2*d_Ni):.3f} → θ = {np.degrees(np.arcsin(lam_DG/(2*d_Ni))):.1f}°")
print(f"전자현미경 (100 keV): λ = {de_broglie_wavelength(1e5, m_e):.4f} Å")
print(f"야구공 (145g, 40 m/s): λ = {h/(0.145*40):.2e} m")
```

---

### 실험 2 — 정상파 조건과 보어 궤도

```python
import numpy as np
import matplotlib.pyplot as plt

# 보어 반지름과 드브로이 정상파 조건 시각화
# n=1,2,3 궤도에서 2πr = nλ 가 어떻게 성립하는지 보인다

h = 6.626e-34
hbar = h / (2 * np.pi)
m_e = 9.109e-31
e_charge = 1.602e-19
eps0 = 8.854e-12
a0 = 4 * np.pi * eps0 * hbar**2 / (m_e * e_charge**2)  # 보어 반지름

print(f"보어 반지름: a₀ = {a0*1e10:.4f} Å")

fig, axes = plt.subplots(1, 3, figsize=(15, 5))

for idx, n in enumerate([1, 2, 3]):
    ax = axes[idx]
    
    # n 번째 보어 반지름
    r_n = a0 * n**2
    v_n = e_charge**2 / (4 * np.pi * eps0 * hbar) / n  # 전자 속도
    lam_n = h / (m_e * v_n)  # 드브로이 파장
    
    # 궤도 그리기
    theta = np.linspace(0, 2 * np.pi, 1000)
    x_orbit = r_n * np.cos(theta)
    y_orbit = r_n * np.sin(theta)
    ax.plot(x_orbit / a0, y_orbit / a0, 'gray', lw=1, alpha=0.5)
    
    # 드브로이 파동 (반지름 방향 진폭)
    amplitude = 0.3 * r_n  # 진폭 (시각화용)
    wave_n = n * theta  # 위상
    x_wave = (r_n + amplitude * np.sin(wave_n)) * np.cos(theta)
    y_wave = (r_n + amplitude * np.sin(wave_n)) * np.sin(theta)
    ax.plot(x_wave / a0, y_wave / a0, color='#6366f1', lw=2, label=f'n={n} 정상파')
    
    # 핵 표시
    ax.plot(0, 0, 'o', color='#ef4444', ms=8, zorder=5)
    
    # 정보 표시
    circumference = 2 * np.pi * r_n
    ratio = circumference / lam_n
    
    ax.set_aspect('equal')
    ax.set_xlim(-(n**2 + 1) * 1.3, (n**2 + 1) * 1.3)
    ax.set_ylim(-(n**2 + 1) * 1.3, (n**2 + 1) * 1.3)
    ax.set_title(f'n={n} 궤도: 2πr/λ = {ratio:.2f} ≈ {n}', fontsize=11)
    ax.set_xlabel('x [a₀]', fontsize=10)
    ax.set_ylabel('y [a₀]', fontsize=10)
    ax.grid(alpha=0.2)
    
    # 정량 정보
    info = (f"r_{n} = {r_n/a0:.0f} a₀\n"
            f"λ = {lam_n/a0:.2f} a₀\n"
            f"2πr_{n} = {circumference/a0:.2f} a₀\n"
            f"= {n} × λ ✓")
    ax.text(0.02, 0.98, info, transform=ax.transAxes,
            va='top', fontsize=8, family='monospace',
            bbox=dict(boxstyle='round', facecolor='lightyellow', alpha=0.8))
    
    print(f"n={n}: r_n={r_n*1e10:.3f} Å, λ={lam_n*1e10:.3f} Å, "
          f"2πr/λ = {circumference/lam_n:.4f} (should be {n})")

plt.suptitle('드브로이 정상파 조건 2πr = nλ → 보어 양자 조건 L = nℏ', 
             fontsize=13, y=1.02)
plt.tight_layout()
plt.savefig('de_broglie_standing_wave_bohr.png', dpi=150, bbox_inches='tight')
plt.show()

# 정리: 보어 조건 유도
print("\n" + "="*50)
print("드브로이 → 보어 양자 조건 유도:")
print("  2πr = nλ = n(h/m_e v)")
print("  → m_e v r = nℏ  (보어의 양자 조건 L = nℏ)")
print("  → 가정이 결과가 된다! □")
```

---

## 📝 연습문제

**기초 — 드브로이 파장과 보어 궤도 수치 계산**

수소 원자에서 $n = 1, 2, 3$ 궤도 전자의 (a) 속도, (b) 드브로이 파장, (c) 궤도 둘레를 계산하고 $2\pi r_n / \lambda_n = n$임을 수치로 확인하라. 또한 100 eV, 1 keV, 10 keV, 100 keV 전자의 드브로이 파장을 계산하고, 광학 현미경(가시광선, $\lambda \sim 500\,\text{nm}$)과 비교해 전자 현미경이 훨씬 높은 분해능을 가지는 이유를 설명하라.

<details>
<summary>해설 보기</summary>

$n$ 궤도 전자 속도: $v_n = e^2/(4\pi\varepsilon_0\hbar n) = v_1/n$, $v_1 = \alpha c \approx 2.19\times10^6\,\text{m/s}$.

드브로이 파장: $\lambda_n = h/(m_e v_n) = h/(m_e v_1) \cdot n = \lambda_1 n$.

$\lambda_1 = h/(m_e v_1) = 2\pi a_0 \approx 0.332\,\text{nm}$.

보어 반지름: $r_n = a_0 n^2$.

궤도 둘레: $C_n = 2\pi r_n = 2\pi a_0 n^2$.

$C_n / \lambda_n = 2\pi a_0 n^2 / (\lambda_1 n) = 2\pi a_0 n / (2\pi a_0) = n$. $\square$

수치: $n=1$: $v_1 \approx 2.19\times10^6$ m/s, $\lambda_1 \approx 3.32$ Å, $C_1 \approx 3.32$ Å, 비율 = 1.
$n=2$: $v_2 \approx 1.09\times10^6$ m/s, $\lambda_2 \approx 6.64$ Å, $C_2 \approx 13.3$ Å, 비율 = 2.
$n=3$: $v_3 \approx 7.3\times10^5$ m/s, $\lambda_3 \approx 9.96$ Å, $C_3 \approx 29.9$ Å, 비율 = 3.

전자 파장: 100 eV → 1.23 Å, 1 keV → 0.39 Å, 10 keV → 0.12 Å, 100 keV → 0.037 Å.
광학 현미경: $\lambda \sim 5000$ Å. 전자 현미경이 10,000배 이상 짧은 파장을 가지므로 분해능이 그만큼 높다.

</details>

---

**심화 — 3차원 정상파와 각운동량 양자수**

1차원 드브로이 정상파 조건 $2\pi r = n\lambda$는 주양자수 $n$만 준다. 실제 수소 원자에는 궤도 양자수 $\ell$와 자기 양자수 $m$도 있다. 왜 1차원 보어-드브로이 논증은 이 추가 양자수를 주지 못하는가? 슈뢰딩거 방정식(Ch5-06)에서 $\ell$과 $m$은 어디서 나오는가 — 물리적 기원을 설명하라.

<details>
<summary>해설 보기</summary>

보어-드브로이 논증은 **원형 궤도** — 즉 1차원 곡선 — 을 가정한다. 전자가 정확한 원형 궤도를 따른다고 가정하면 방위각 $\phi$ 방향의 정상파 조건만 있고, 극각 $\theta$ 방향의 정보는 없다.

실제 3차원 원자에서 슈뢰딩거 방정식을 구면좌표 $(r, \theta, \phi)$로 변수분리하면

$$\psi_{n\ell m}(r,\theta,\phi) = R_{n\ell}(r)\,Y_\ell^m(\theta,\phi)$$

$Y_\ell^m$은 구면조화함수이며, 세 양자수의 기원:
- **$n$ (주양자수)**: 동경 방정식 $R_{n\ell}(r)$의 정규화 조건 (경계조건: $r\to\infty$에서 $\psi\to0$). 마디 수 $n-\ell-1$에서 나온다.
- **$\ell$ (궤도 양자수)**: 각운동량 $\hat{L}^2$의 고유값 $\ell(\ell+1)\hbar^2$. 각운동량 연산자의 대수($[\hat{L}_i, \hat{L}_j] = i\hbar\epsilon_{ijk}\hat{L}_k$, Ch4-04)가 $\ell = 0, 1, \ldots, n-1$을 강제한다.
- **$m$ (자기 양자수)**: $\hat{L}_z$의 고유값 $m\hbar$. $\phi$ 방향 정상파 조건 $e^{im\phi}$의 단일값 조건 ($\phi \to \phi + 2\pi$에서 복귀)이 $m = -\ell, \ldots, +\ell$을 강제한다.

따라서 1차원 보어-드브로이는 $m$ 방향(방위각) 양자수만 맞추고 $\theta$ 방향의 $\ell$을 놓친다. 3차원 경계조건의 완전한 적용이 세 양자수 모두를 강제한다.

</details>

---

**논문 비평 — 드브로이의 1924년 박사 논문**

드브로이의 박사 논문 "파동과 양자에 관한 연구" (Masson, Paris, 1924)의 핵심 논증을 비평하라. 특히: (1) 드브로이가 "물질파"를 제안하면서 사용한 유추(analogy)의 논리적 구조는 무엇인가 — 귀납, 연역, 아니면 유추에 의한 추론? (2) 심사위원단에는 랑주뱅, 페랭, 부르야르가 있었는데, 아인슈타인의 의견을 구한 이유는? (3) 이 논문이 실험적 확인 없이 발표된 후 3년 만에 데이비슨-거머가 확인했다 — 이 역사가 이론물리학에서 "예측"의 역할에 대해 무엇을 시사하는가?

<details>
<summary>해설 보기</summary>

**(1) 논증의 논리적 구조 — 유추에 의한 추론(Reasoning by Analogy)**: 드브로이의 핵심 논증은 연역이 아니다. 빛이 파동-입자 이중성을 가진다면(실험적 사실), 물질도 같은 이중성을 가져야 한다 — 는 유추다. 이것은 논리적으로 필연적이지 않다. 단지 자연의 "대칭성"에 대한 미적 직관이다. 실제로 드브로이는 나중에 이 유추가 시계(위상파)와 물질 입자의 자기장 변환에 대한 상대론적 논증으로 정당화될 수 있다고 주장했다. 하지만 이 정당화는 사후적(post hoc)이다.

**(2) 아인슈타인의 역할**: 랑주뱅은 드브로이의 아이디어가 너무 급진적이어서 자신만으로는 판단하기 어렵다고 느꼈다. 아인슈타인은 당시 광자와 파동-입자 이중성의 최고 권위자였고, 이미 BEC(보스-아인슈타인 응축) 연구에서 물질파의 유사 개념을 다루고 있었다. 아인슈타인은 드브로이의 논문을 읽고 "베일을 걷었다"고 극찬했으며, 랑주뱅에게 통과시키라고 권고했다. 이 에피소드는 물리학 공동체에서 권위가 혁신적 아이디어의 수용에 어떻게 작용하는지를 보여준다.

**(3) 실험적 확인 없는 예측의 역할**: 드브로이는 1924년에 $\lambda = h/p$를 예측했고, 데이비슨-거머는 1927년에 이를 확인했다. 이 3년의 간격은 이론적 예측이 실험에 선행한 사례다 (디랙의 양전자 예측(1928)→앤더슨의 발견(1932)과 유사). 이 역사는 좋은 이론이 충족해야 할 조건을 시사한다: (a) 내부적 일관성 (상대론, 아인슈타인 이중성과 일관), (b) 예측의 구체성 (특정 파장값, 특정 각도), (c) 반증 가능성 (전자 회절 실험으로 틀릴 수 있었다). 단순한 내부 일관성이 아니라 *새로운 현상의 구체적 예측*이 이론의 힘을 결정한다.

</details>

---

🧩 **Principle** — 드브로이 $\lambda = h/p$에서 정상파 조건 $2\pi r = n\lambda$가 보어의 가정 $L = n\hbar$를 *결과*로 유도한다. 이산 에너지의 기원은 경계조건이 허용 파동 모드를 선택하는 것이다.

🔬 **Boundary** — 거시 물체($m \sim \text{kg}$)의 드브로이 파장($\sim 10^{-34}\,\text{m}$)은 측정 불가능하다. 분자 이상에서 결잃음이 간섭을 소멸시킨다. 상대론적 영역($K \gtrsim m_e c^2$)에서 $p$는 상대론적 운동량을 써야 한다.

🪜 **Emergence** — 전자 현미경(TEM/SEM)·원자 간섭계·중성자 회절·LEED 표면분석이 모두 $\lambda = h/p$의 직접 응용이다. 드브로이 파동은 슈뢰딩거 방정식(Ch5)의 $\psi$로 이어지고, 더 깊이는 양자장론의 장 방정식으로 이어진다.

---

<div align="center">

[◀ 이전: 양자화의 첫 단서](./02-first-quantization-clues.md) · [🏠 README](../README.md) · [다음: 이중슬릿 ▶](./04-double-slit.md)

</div>

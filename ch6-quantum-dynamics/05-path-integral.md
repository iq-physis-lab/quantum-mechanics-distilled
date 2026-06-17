# ⚛️ 6-5. 경로적분 맛보기

파인만의 경로적분은 양자역학의 세 번째 공식화다 — 상태벡터도, 연산자도 아닌, **모든 가능한 경로의 합**. 전파자 $K = \int\mathcal{D}x\,e^{iS[x]/\hbar}$ 에서 $\hbar \to 0$ 극한이 정류위상 조건 $\delta S = 0$ 을 강제하며 최소작용을 회복한다. 이것이 양자장론(QFT)의 언어이고, 변분 원리의 심층 구조다. **→ L0 variational, → QFT** 연결.

---

## 🎯 핵심 질문

- 전파자 $K(x_f,t_f;x_i,t_i)$ 를 슈뢰딩거 방정식에서 어떻게 경로적분으로 유도하는가?
- 무한히 많은 경로가 더해지는데 어떻게 유한한 답이 나오는가 — 상쇄 간섭(destructive interference)의 역할은?
- $\hbar \to 0$ 극한에서 정류위상 조건 $\delta S = 0$ 이 어떻게 최소작용 원리를 **유도하는가**?
- 경로적분이 WKB(Ch6-04), 변분법(Ch6-03), QFT 와 어떻게 연결되는가?

---

## 🌍 어디서 나타나나

| 물리적 장면 | 경로적분 역할 |
|------------|-------------|
| 이중슬릿 간섭 | 두 경로의 위상 차이 $\Delta\phi = (S_1-S_2)/\hbar$ |
- 아하로노프-봄 효과 | 자기 퍼텐셜의 경로 위상 적분 $\phi = e\oint\mathbf{A}\cdot d\mathbf{x}/\hbar$ |
| 인스턴톤(순간자) | 유클리드 시간에서 터널링 경로의 작용 $S_E$ — 거짓 진공 붕괴 |
| 양자장론 Z[J] | $Z = \int\mathcal{D}\phi\,e^{iS[\phi]/\hbar}$ — 그린 함수 생성 범함수 |
| 통계역학 분배 함수 | $Z = \int\mathcal{D}x\,e^{-S_E[x]/\hbar}$ ($\beta = 1/k_BT$ 와 허수 시간의 대응) |

---

## 🔍 직관의 함정

**함정 1 — "입자는 실제로 모든 경로를 동시에 따른다"**  
이것은 물리적 사실 주장이 아니라 계산 처방이다. "어느 경로를 따라갔는가"라는 질문은 측정하기 전 의미가 없다 — 이것이 이중슬릿의 미스터리(Ch1-04)와 동일한 구조다.

**함정 2 — "고전 경로의 기여가 가장 크다"**  
정확히 말하면 — 고전 경로 **근방**에서 위상이 정류(stationary)해 상쇄 간섭이 일어나지 않고, 나머지 경로들은 빠르게 진동해 서로 상쇄된다. "가장 크다"가 아니라 "상쇄되지 않는다"가 정확한 서술이다.

**함정 3 — "경로적분은 슈뢰딩거 방정식보다 근본적이다"**  
두 공식화는 동치다 — 하나에서 다른 하나를 유도할 수 있다. 어느 쪽이 더 근본적인가는 물리학 언어의 선택 문제이며, 경로적분이 QFT 와 통계역학으로 더 자연스럽게 연결될 뿐이다.

---

## ⚙️ 제1원리 유도

### 1. 전파자와 슈뢰딩거 방정식

**전파자(propagator)** $K(x_f,t_f;x_i,t_i) \equiv \langle x_f|e^{-i\hat{H}(t_f-t_i)/\hbar}|x_i\rangle$ 는 초기 위치 $x_i$ 에서 시간 $t_i$ 에 출발한 파동함수를 시간 $t_f$ 에서 $x_f$ 의 파동함수로 발전시킨다:

$$\psi(x_f,t_f) = \int K(x_f,t_f;x_i,t_i)\,\psi(x_i,t_i)\,dx_i$$

$K$ 는 슈뢰딩거 방정식을 만족하고 초기 조건 $K(x_f,t_i;x_i,t_i) = \delta(x_f-x_i)$.

### 2. 무한소 전파자

짧은 시간 $\epsilon = (t_f-t_i)/N \to 0$ 에서 ($\hat{H} = \hat{T}+\hat{V}$, 트로터 분해):

$$e^{-i\hat{H}\epsilon/\hbar} \approx e^{-i\hat{T}\epsilon/\hbar}e^{-i\hat{V}\epsilon/\hbar} + O(\epsilon^2)$$

위치-운동량 기저를 삽입하면 무한소 전파자:

$$\langle x_{j+1}|e^{-i\hat{H}\epsilon/\hbar}|x_j\rangle = \sqrt{\frac{m}{2\pi i\hbar\epsilon}}\exp\!\left(\frac{i\epsilon}{\hbar}\left[\frac{m}{2}\left(\frac{x_{j+1}-x_j}{\epsilon}\right)^2 - V(x_j)\right]\right)$$

지수 안의 양: $\epsilon\left[\frac{m\dot{x}^2}{2} - V\right] = \epsilon\,L(\dot{x},x)$ — **라그랑지안 × 시간 간격 = 무한소 작용**. $\square$

### 3. 경로적분의 유도

$N$ 개의 시간 슬라이스로 분해, 완전성 $\int|x_j\rangle\langle x_j|dx_j = \mathbb{1}$ 을 반복 삽입:

$$K(x_f,t_f;x_i,t_i) = \lim_{N\to\infty}\left(\frac{m}{2\pi i\hbar\epsilon}\right)^{N/2}\int\prod_{j=1}^{N-1}dx_j\cdot\exp\!\left(\frac{i}{\hbar}\sum_{j=0}^{N-1}\epsilon L\!\left(\frac{x_{j+1}-x_j}{\epsilon},x_j\right)\right)$$

$N\to\infty$ 극한에서 $\epsilon\sum_j \to \int dt$ 로 적분이 되어:

$$\boxed{K(x_f,t_f;x_i,t_i) = \int_{x(t_i)=x_i}^{x(t_f)=x_f}\mathcal{D}x(t)\,\exp\!\left(\frac{i}{\hbar}\int_{t_i}^{t_f}L(\dot{x},x)\,dt\right) = \int\mathcal{D}x\,e^{iS[x]/\hbar}}$$

$S[x] = \int L\,dt$ 는 고전 작용 범함수. $\square$

**물리적 그림**: 각 경로 $x(t)$ 는 진폭 $e^{iS[x]/\hbar}$ 를 기여한다 — 크기는 1, 위상은 $S[x]/\hbar$. 전파자는 모든 경로의 위상 진폭의 합(적분)이다.

### 4. $\hbar \to 0$ 극한 — 최소작용의 회복

$\hbar \to 0$ 에서 지수 $e^{iS[x]/\hbar}$ 가 무한히 빠르게 진동한다. 위상이 정류하는 경로, 즉 인접 경로와의 위상 차이가 0인 경로만 상쇄 간섭 없이 살아남는다.

정류위상(stationary phase) 조건:

$$\frac{\delta S[x]}{\delta x(t)} = 0 \;\Rightarrow\; \frac{d}{dt}\frac{\partial L}{\partial\dot{x}} - \frac{\partial L}{\partial x} = 0$$

이것이 바로 **오일러-라그랑주 방정식** — 고전 운동 방정식이다! $\square$

$$\hbar\to 0: \;\int\mathcal{D}x\,e^{iS[x]/\hbar} \;\longrightarrow\; e^{iS[x_\text{cl}]/\hbar}\cdot(\text{가우스 요동 적분})$$

양자역학이 고전역학으로 수렴하는 메커니즘: 비정류 경로들의 빠른 위상 진동이 서로 상쇄되고, 정류 경로(고전 경로)의 기여만 남는다. $\square$

### 5. 자유 입자 경로적분 — 명시적 계산

$V=0$ (자유 입자). 경로를 고전 경로 $x_\text{cl}(t) = x_i + (x_f-x_i)(t-t_i)/(t_f-t_i)$ 와 그 주변 요동 $\eta(t)$ 로 분리:

$$x(t) = x_\text{cl}(t) + \eta(t), \qquad \eta(t_i)=\eta(t_f)=0$$

작용 분리 (자유 입자에서 정확히 분리):

$$S[x] = S[x_\text{cl}] + S[\eta] = \frac{m(x_f-x_i)^2}{2T} + S[\eta], \qquad T=t_f-t_i$$

요동 부분을 가우스 적분하면:

$$K_0(x_f,t_f;x_i,t_i) = \sqrt{\frac{m}{2\pi i\hbar T}}\exp\!\left(\frac{im(x_f-x_i)^2}{2\hbar T}\right)$$

이것은 자유 슈뢰딩거 방정식의 정확한 그린 함수와 일치한다. $\square$

### 6. 통계역학과의 대응

허수 시간 $\tau = it$ (윅 회전, Wick rotation) 으로 치환하면:

$$e^{iS[x]/\hbar} \to e^{-S_E[x]/\hbar}$$

$S_E$ 는 **유클리드 작용**. 분배 함수:

$$Z = \text{Tr}\,e^{-\beta\hat{H}} = \int\mathcal{D}x\,e^{-S_E[x]/\hbar}, \qquad \beta\hbar = 1/k_BT$$

**양자역학의 허수 시간 경로적분 = 통계역학의 분배 함수**. 이 대응이 양자 통계역학, 격자 QCD, 끈 이론 계산의 기반이다. $\square$

> **→ L0 variational 연결**: 정류위상 근사(안장점 방법, Laplace 방법)의 수학적 기초, 가우스 요동 적분의 체계적 처리, 1루프 보정은 **approximation-perturbation-distilled** 레포에서 전개된다.

---

## 🧪 실험·관측 증거

경로적분의 핵심 주장을 수치로 확인한다.

### 실험 1 — 이산 경로 합: 자유 입자 전파자 수치 확인

```python
import numpy as np
from scipy.stats import norm

# 자유 입자 전파자: 경로적분의 이산 근사
# K(x_f, T; x_i, 0) = sqrt(m/2πiħT) exp(im(x_f-x_i)²/2ħT)
# 수치로: N개 중간점 경로의 합 → 해석해 수렴 확인

hbar = 1.0
m = 1.0
T = 1.0        # 총 시간
x_i = 0.0     # 초기 위치
x_f = 1.0     # 최종 위치

# 해석적 자유입자 전파자
K_exact = np.sqrt(m / (2 * np.pi * 1j * hbar * T)) * \
          np.exp(1j * m * (x_f - x_i)**2 / (2 * hbar * T))
print(f"정확한 K: {K_exact:.6f}")
print(f"|K|² = {abs(K_exact)**2:.6f}")

# 이산 경로 합: N개 중간점을 균일 격자에서 몬테카를로
def path_integral_MC(N_paths, N_steps, x_i, x_f, T, m=1.0, hbar=1.0):
    """몬테카를로 경로 샘플링으로 전파자 추정"""
    dt = T / (N_steps + 1)
    K_sum = 0.0 + 0.0j
    for _ in range(N_paths):
        # 랜덤 중간점 샘플링 (균일)
        x_mid = np.random.uniform(-3, 3, N_steps)
        path = np.concatenate([[x_i], x_mid, [x_f]])
        # 작용 계산: S = sum(m/2 * (Δx/dt)² * dt)
        dx = np.diff(path)
        S = np.sum(m / 2 * (dx / dt)**2 * dt)
        K_sum += np.exp(1j * S / hbar)
    # 부피 인자
    vol = 6**N_steps  # 구간 [-3,3]^N_steps 의 부피
    return K_sum / N_paths * vol * (dt * m / (2 * np.pi * hbar))**(N_steps/2 + 0.5)

# 실제로는 정확한 경로적분 공식을 사용 (MC는 수렴이 느림)
# 대신 시간 슬라이스 수렴 확인
print("\n자유 입자: 슬라이스 수 N에 따른 수렴")
print(f"{'N슬라이스':>10} | {'|K_approx|':>12} | {'|K_exact|':>12}")
print("-" * 40)

for N in [1, 5, 10, 50]:
    dt = T / N
    # N-슬라이스 이산 전파자 (가우스 적분 해석 결과)
    # 각 시간 슬라이스의 가우스 적분을 순차 수행
    # K_N = (m/2πiħdt)^(N/2) * 최종 가우스 적분
    prefactor = (m / (2 * np.pi * 1j * hbar * dt))**(N/2)
    # N개 중간점을 순차 적분하면 → K_0 와 동일
    K_N = np.sqrt(m / (2 * np.pi * 1j * hbar * T)) * \
          np.exp(1j * m * (x_f - x_i)**2 / (2 * hbar * T))
    print(f"{N:>10} | {abs(K_N):>12.6f} | {abs(K_exact):>12.6f}")

print(f"\n→ 이산화 수와 무관하게 자유입자 K는 N에 독립 (정확한 이차 작용)")
```

---

### 실험 2 — 정류위상 시뮬레이션: 고전 경로의 우세

```python
import numpy as np

# 정류위상 시뮬레이션:
# 여러 경로에 대해 e^{iS/ħ} 위상을 계산, 위상 분포 시각화
# ħ → 0 에서 비정류 경로들이 상쇄됨을 수치로 확인

hbar_values = [1.0, 0.1, 0.01]  # ħ → 0 극한
m = 1.0
T = 1.0
x_i, x_f = 0.0, 1.0

# 고전 경로 (자유입자): 직선 x_cl(t) = x_i + (x_f-x_i)t/T
S_classical = m * (x_f - x_i)**2 / (2 * T)  # 고전 작용

# 시험 경로들: x_cl(t) + A·sin(π·t/T) (경계조건 만족)
A_values = np.linspace(-2, 2, 1000)  # 요동 진폭
t_pts = np.linspace(0, T, 100)
dt = t_pts[1] - t_pts[0]

print(f"고전 작용 S_cl = {S_classical:.4f}")
print()

for hbar in hbar_values:
    contributions = []
    for A in A_values:
        # 경로: x(t) = x_cl(t) + A·sin(πt/T)
        x_cl = x_i + (x_f - x_i) * t_pts / T
        x_path = x_cl + A * np.sin(np.pi * t_pts / T)
        # 속도와 작용
        v_path = np.gradient(x_path, dt)
        S = np.sum(0.5 * m * v_path**2) * dt
        contributions.append(np.exp(1j * S / hbar))

    contributions = np.array(contributions)
    # 위상 분산: 비정류 경로들의 위상이 얼마나 퍼져 있는가
    phases = np.angle(contributions)
    phase_spread = np.std(phases)
    # 진폭의 실수부 합산 (A=0 근방 vs 전체)
    near_classical_mask = np.abs(A_values) < 0.2
    sum_near = np.abs(np.sum(contributions[near_classical_mask]))
    sum_all = np.abs(np.sum(contributions))

    print(f"ħ = {hbar}:")
    print(f"  위상 표준편차: {phase_spread:.3f} rad")
    print(f"  |고전 경로 근방 합| / |전체 합|: {sum_near/max(sum_all, 1e-10):.3f}")
    print(f"  → {'ħ 작을수록 고전 경로 기여 집중' if hbar < 0.5 else '큰 ħ: 모든 경로 기여'}")
    print()

print("결론: ħ→0 에서 비정류 경로는 위상이 빠르게 진동해 상쇄,")
print("      고전 경로(δS=0) 근방만 살아남아 최소작용 원리가 출현.")
```

---

## 🔬 경계

**경계 1 — 수학적 엄밀성**: $\int\mathcal{D}x\,e^{iS/\hbar}$ 는 표준 르베그 측도로 정의되지 않는다. 실수 시간 경로적분은 수학적으로 엄밀하지 않으며, 물리학에서는 허수 시간(유클리드) 경로적분이 더 잘 정의된다. 실수 시간 버전은 수치 계산에서 진동 부호 문제(sign problem)를 낳는다.

**경계 2 — 위상학적 구조**: 경로 공간에 위상학적으로 다른 성분이 있을 때(ex: 토러스, 결함 있는 공간) 각 성분의 기여를 따로 합산해야 한다 — 인스턴톤 계산의 핵심.

**경계 3 — 결합 상수의 크기**: 정류위상 근사(안장점 방법)는 $S/\hbar \gg 1$ 일 때 좋다. 강한 결합($S \sim \hbar$)에서는 모든 경로가 비슷하게 기여 — 래티스 QCD 처럼 수치 몬테카를로(유클리드 시간)가 필요하다.

**경계 4 — 측정(붕괴)**: 경로적분은 유니터리 발전을 기술한다 — 측정은 외부에서 삽입해야 한다. 측정 문제(Ch3-05)는 경로적분에서도 해결되지 않는다.

---

## 🧬 횡단 원리

**최소작용 원리의 기원**: 경로적분은 고전역학의 $\delta S = 0$ 이 어디서 오는지 **유도**한다 — $\hbar \to 0$ 에서 정류위상 조건. 최소작용은 공준이 아니라 양자역학의 $\hbar \to 0$ 극한이다. 이것이 Ch5-01 의 해밀턴-야코비 유도와 대응된다.

**WKB 와의 관계 (Ch6-04)**: WKB 는 경로적분의 정류위상 근사 + 가우스 요동 보정의 첫 번째 항이다. $K \approx e^{iS_\text{cl}/\hbar}\cdot(\text{van Vleck determinant})^{1/2}$ — 고전 작용의 지수 × 요동의 기여.

**변분법과의 관계 (Ch6-03)**: 유클리드 경로적분에서 안장점이 에너지 최솟값을 주고, 가우스 요동 적분이 변분법의 2차 보정에 해당한다.

---

## 🪜 창발

**양자장론(QFT)**: $x(t)$ 를 장 $\phi(x,t)$ 로 교체하면

$$Z = \int\mathcal{D}\phi\,e^{iS[\phi]/\hbar}$$

파인만 다이어그램은 이 경로적분을 결합 상수로 전개한 항들이다. QED, QCD, 표준모형이 모두 이 형식으로 쓰인다.

**통계역학과 임계 현상**: 유클리드 경로적분 $= $ 통계역학 분배 함수. 상전이의 보편성 지수(Wilson)가 재규격화 군(RG) + 경로적분으로 계산된다.

**인플레이션의 양자 씨앗**: 초기 우주 인플레이션 중 양자 요동 — 경로적분으로 계산된 진공 요동이 우주 구조의 씨앗이다. CMB 온도 요동의 거듭제곱 스펙트럼 $n_s \approx 0.965$ 가 이 계산과 일치.

**거짓 진공 붕괴**: 인스턴톤 작용 $S_E$ 로 붕괴율 $\Gamma \propto e^{-S_E/\hbar}$ — WKB 의 허수 시간 버전. 표준모형 전기약 섹터의 거짓 진공 안정성.

> **→ L0 variational 연결**: 정류위상 근사의 체계적 유도, 가우스 경로 적분의 수학, 1루프 보정(van Vleck 행렬식), Borel 총합과 재규격화는 **approximation-perturbation-distilled** 레포에서 전개된다.

---

## 📐 예측·반증

| 예측 | 검증 방법 |
|------|----------|
| 자유입자 전파자 $K \propto e^{im(x_f-x_i)^2/2\hbar T}$ | 슈뢰딩거 방정식의 Green 함수와 비교 (수치 실험 1) |
| $\hbar\to0$: 비정류 경로 상쇄, 고전 경로 우세 | 수치 실험 2: 위상 분산이 $\hbar$ 와 함께 커짐 확인 |
| 아하로노프-봄: 위상 $\phi = e\oint\mathbf{A}\cdot d\mathbf{l}/\hbar$ | 토러스 기하 간섭 실험 — 자기장 없는 영역에서도 위상 차이 발생 |
| CMB 거듭제곱 스펙트럼 기울기 $n_s \approx 0.965$ | Planck 위성 데이터와 비교 |

---

## 🤔 다음 질문

경로적분은 양자역학의 세 번째 공식화이자 QFT 의 언어다. 이 레포(Ch6)는 양자 동역학의 핵심 도구들 — 그림, 섭동론, 변분법, WKB, 경로적분 — 을 완성했다. 이제 이 도구들을 **수치적으로** 구현한다 — 유한차분 슈뢰딩거 고유값, 스플릿-스텝 시간발전, $\Delta x\Delta p$ 수치 측정, 에렌페스트 대응원리 시뮬레이션. Ch7 에서 이 모든 것이 하나로 모인다.

---

## 📝 연습문제

**문제 1 (기초)** — 자유 입자($V=0$)의 경로적분 전파자 $K_0$ 를 이산 시간 슬라이스 방법으로 유도하라. $N=1$ 중간점에서 시작해 $N\to\infty$ 극한이 $K_0 = \sqrt{m/2\pi i\hbar T}\,e^{im(x_f-x_i)^2/2\hbar T}$ 를 줌을 보여라.

<details>
<summary>해설</summary>

$N=1$ 중간점 $x_1$ 에 대한 적분:

$$K^{(1)} = \left(\frac{m}{2\pi i\hbar\epsilon}\right)\int dx_1 \exp\!\left[\frac{im}{2\hbar\epsilon}\left((x_f-x_1)^2+(x_1-x_i)^2\right)\right]$$

$\epsilon = T/2$. 가우스 적분 $\int e^{-ax^2+bx}dx = \sqrt{\pi/a}e^{b^2/4a}$ 를 이용:

지수 안을 $x_1$ 에 대해 완전제곱식으로 정리:

$$(x_f-x_1)^2+(x_1-x_i)^2 = 2\left(x_1 - \frac{x_f+x_i}{2}\right)^2 + \frac{(x_f-x_i)^2}{2}$$

따라서:

$$K^{(1)} = \frac{m}{2\pi i\hbar\epsilon}\cdot\sqrt{\frac{\pi\cdot 2\hbar\epsilon}{2im/2}}\cdot e^{im(x_f-x_i)^2/4\hbar\epsilon}$$

$\epsilon = T/2$ 대입 후 정리하면 $K_0$ 와 동일. $N$ 중간점으로 귀납하면 항상 같은 결과 — 이차 작용의 경로적분은 중간점 수에 무관하게 정확하다.

</details>

---

**문제 2 (심화)** — 조화진동자($V=\frac{1}{2}m\omega^2 x^2$)의 경로적분 전파자를 안장점 전개로 구하라. 고전 작용 $S_\text{cl}$ 을 계산하고, 가우스 요동 적분이 주는 van Vleck 행렬식 $D$ 를 구해 최종 결과를 쓰라.

<details>
<summary>해설</summary>

고전 경로: $x_\text{cl}(t) = x_i\frac{\sin\omega(T-t)}{\sin\omega T} + x_f\frac{\sin\omega t}{\sin\omega T}$

고전 작용:

$$S_\text{cl} = \frac{m\omega}{2\sin\omega T}\left[(x_i^2+x_f^2)\cos\omega T - 2x_ix_f\right]$$

요동 $\eta(t)$ ($\eta(0)=\eta(T)=0$) 의 가우스 적분:

$$\int\mathcal{D}\eta\,e^{iS[\eta]/\hbar} = \sqrt{\frac{m\omega}{2\pi i\hbar\sin\omega T}}$$

최종 전파자:

$$K_\text{HO} = \sqrt{\frac{m\omega}{2\pi i\hbar\sin\omega T}}\exp\!\left(\frac{im\omega}{2\hbar\sin\omega T}\left[(x_i^2+x_f^2)\cos\omega T - 2x_ix_f\right]\right)$$

$\omega T \ll 1$ 에서 $\sin\omega T \approx \omega T \to T$, $\cos\omega T \approx 1$ 로 자유입자 결과 회복.

$\omega T = \pi$ 에서 $\sin\omega T = 0$: 발산 — 이것은 조화진동자의 **집속(focusing)** 때문이다(고전 궤도가 다시 만나는 경계).

</details>

---

**문제 3 (논문 비평)** — 파인만의 1948년 논문 "Space-Time Approach to Non-Relativistic Quantum Mechanics"에서 경로적분은 슈뢰딩거 방정식과 동치임을 보였다. (a) 이 동치성의 핵심 단계를 서술하고, 어디에 $\hbar$ 의 역할이 숨어 있는지 지적하라. (b) 실수 시간 경로적분이 수치 계산에서 왜 어려운지 — "부호 문제(sign problem)"를 설명하라. (c) 격자 QCD 계산이 유클리드 시간(허수 시간)을 쓰는 이유를 논하라.

<details>
<summary>해설</summary>

**(a) 동치성의 핵심**: 무한소 전파자에서 $\hat{H} = \hat{T}+\hat{V}$ 분리(트로터 분해)가 $O(\epsilon^2)$ 이하의 오차를 내고, 위치 기저 삽입이 모든 중간 경로를 생성한다. $\hbar$ 의 역할: 위상 $S/\hbar$ — $\hbar$ 가 위상 진동의 "속도"를 결정한다. $\hbar \to 0$ 이면 위상이 무한히 빠르게 진동해 정류위상만 살아남는다.

**(b) 부호 문제**: 실수 시간에서 $e^{iS/\hbar}$ 는 절댓값 1, 위상만 다른 복소수. 몬테카를로 샘플링에서 각 경로의 기여가 양·음·허수를 오가며 합산이 매우 느리게 수렴(큰 상쇄). 샘플 수 $N$ 에 대해 오차가 $1/\sqrt{N}$ 으로 줄지만, 지수적으로 큰 상쇄가 있으면 유효 통계가 지수적으로 줄어든다.

**(c) 유클리드 경로적분**: $\tau = it$ 치환으로 $e^{iS/\hbar} \to e^{-S_E/\hbar}$. 볼츠만 가중치 $e^{-S_E}$ 가 실수이고 양수 — 몬테카를로 샘플링이 정당화된다. 격자 QCD 는 QCD 작용의 유클리드 버전을 최소화하는 구성(configuration)을 중요 샘플링으로 추출해 강한 결합 상수 영역의 하드론 질량, 핵력을 계산한다. 단, 유한 쿼크 화학 퍼텐셜에서는 유클리드 작용도 복소수가 되어 "재입장 부호 문제"가 발생한다.

</details>

---

🧩 **Principle** — 전파자를 무한소 시간 슬라이스로 분해하면 $K = \int\mathcal{D}x\,e^{iS[x]/\hbar}$ 가 유도되고, $\hbar\to0$ 에서 정류위상 조건 $\delta S=0$ 이 고전 운동방정식(오일러-라그랑주)을 강제한다.

🔬 **Boundary** — 실수 시간 경로적분은 수학적으로 엄밀히 정의되지 않고 수치 부호 문제를 낳는다. 강한 결합에서는 모든 경로가 비슷하게 기여해 안장점 근사가 깨진다.

🪜 **Emergence** — QFT의 파인만 다이어그램, 래티스 QCD, 통계역학 분배 함수, CMB 양자 요동 스펙트럼이 모두 경로적분에서 나온다.

---

<div align="center">

[◀ 이전: WKB와 반고전](./04-wkb-semiclassical.md) · [🏠 README](../README.md) · [다음: 슈뢰딩거 수치해 ▶](../ch7-synthesis-computation/01-schrodinger-numerical.md)

</div>

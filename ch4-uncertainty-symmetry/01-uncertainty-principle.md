# ⚛️ 4-1. 불확정성 원리

"측정이 입자를 교란하기 때문에 위치와 운동량을 동시에 알 수 없다" — 이 말은 반은 맞고 반은 틀렸다. 불확정성은 측정 행위에서 오는 것이 아니라 **상태 자체의 성질**이다. $[\hat{x}, \hat{p}] = i\hbar$ 라는 교환자 관계로부터 코시-슈바르츠 부등식 한 번이면, 어떤 상태에서든 — 측정하기도 전에 — $\Delta x \, \Delta p \ge \hbar/2$ 가 성립함이 강제된다. 이것은 경험 법칙이 아니라 힐베르트 공간의 선형 대수가 낳는 정리다.

---

## 🎯 핵심 질문

$\Delta x \, \Delta p \ge \hbar/2$ 는 측정 도구가 조잡해서 생기는 한계인가, 아니면 어떤 정밀한 측정 도구로도 넘을 수 없는 **상태의 구조적 성질**인가? 이 부등식은 교환자 $[\hat{x}, \hat{p}] = i\hbar$ 에서 어떻게 유도되는가? 등호는 어떤 상태에서 달성되는가?

---

## 🌍 어디서 나타나나

- **원자의 안정성**: 전자가 핵에 끌려 $x \to 0$ 으로 수렴하면 $\Delta x \to 0$ 이므로 $\Delta p \to \infty$, 운동에너지가 발산 → 고전적 "나선 추락"이 불가능. 영점 에너지 $E_0 \sim \hbar^2/(2m a_0^2)$ 가 원자를 유한 크기로 유지. 수소 원자 보어 반지름 $a_0 = 0.529$ Å 은 운동에너지와 전기적 퍼텐셜에너지의 균형에서 나오며, 불확정성이 그 균형점을 결정한다.
- **레이저 빔의 회절**: 슬릿으로 광자의 $x$-위치를 제한하면 $p_x$ 의 퍼짐이 필연적으로 증가 — 회절 각도가 $\Delta \theta \sim \lambda / d$ 로 나타남. 단일 슬릿 회절 무늬의 중앙 극대 폭이 $2\lambda/d$ 인 것은 불확정성 원리와 정확히 일치한다.
- **양자 터널링의 에너지 분포**: 알파 입자의 에너지-폭 곱 $\Delta E \, \Delta t \ge \hbar/2$ 가 핵 반응 단면적을 지배. 가모프(Gamow) 인자 $e^{-2\pi Z_1 Z_2 e^2/\hbar v}$ 는 터널링 확률과 불확정성 원리를 연결한다.
- **영점 진동**: 조화진동자의 바닥상태 에너지 $\frac{1}{2}\hbar\omega \neq 0$ — 불확정성이 0 에너지를 금지. 고체의 격자 진동이 절대영도에서도 사라지지 않는 이유이며, 액체 헬륨이 상압에서 절대영도까지 얼지 않는 이유다.
- **LED·레이저 선폭**: 광자의 수명 $\Delta t$ 가 유한하면 에너지(진동수) 불확정성 $\Delta E \ge \hbar/(2\Delta t)$ 가 발광 선폭을 결정. 레이저의 단색성은 들뜬 상태의 수명이 길어야 달성된다 — 메타안정 상태가 레이저의 핵심인 이유.
- **STM(주사 터널 현미경)**: 탐침과 시료 사이의 진공 간격(수 Å)에서 전자가 터널링한다. 불확정성이 전자의 에너지 분포를 결정하고, 그 분포가 터널링 전류를 지배 — 원자 분해능 이미징의 물리적 기반.

---

## 🔍 직관의 함정

**함정 1: "더 부드럽게 측정하면 불확정성을 줄일 수 있다"**

하이젠베르크의 원래 논문(1927)에는 '감마선 현미경' 사고실험이 있었다. 광자가 전자를 관찰할 때 충격량을 준다는 서술이다. 이 교란-교란 그림은 직관적이지만 **완전하지 않다**. 불확정성은 측정 과정이 아니라 **파동함수가 이미 갖는 분산**에서 온다. 측정하기 전 상태 $|\psi\rangle$ 에 대해 $\Delta x$ 와 $\Delta p$ 가 이미 정의되며, 그 곱은 항상 $\hbar/2$ 이상이다. 오자와(2003)는 이 두 종류의 불확정성 — 준비 불확정성과 측정-교란 불확정성 — 이 서로 다른 부등식을 만족한다는 것을 엄밀하게 보였다.

**함정 2: "위치와 운동량을 동시에 '갖지' 못한다"**

더 정확하게 말하면: 위치와 운동량을 동시에 **규정하는 상태가 존재하지 않는다**. $\hat{x}$ 와 $\hat{p}$ 의 공통 고유벡터는 없다. 이것은 측정의 한계가 아니라 힐베르트 공간의 구조적 사실이다. 고유상태 $|x_0\rangle$ (위치가 정확히 $x_0$) 는 힐베르트 공간에서 정규화 불가능한 분포이며($\langle x_0|x_0\rangle = \delta(0) = \infty$), 물리적으로 실현 가능한 상태가 아니다. 모든 물리적으로 준비 가능한 상태는 어느 정도의 위치·운동량 분산을 가진다.

**함정 3: "불확정성은 양자역학에서만 새로 나온 개념이다"**

아니다. 푸리에 쌍대성은 순수하게 고전적 수학이다. 임의의 파동 $f(x)$ 와 그 푸리에 변환 $\tilde{f}(k)$ 에 대해 $\sigma_x \sigma_k \ge 1/2$ 가 성립한다(클래식 신호처리). 양자역학은 $p = \hbar k$ 로 연결해 $\sigma_x \sigma_p \ge \hbar/2$ 를 얻었을 뿐이다. 음악의 화음 분석에서 짧은 음표(위치)는 높은 주파수 불확정성을 가지고, 긴 음표는 명확한 음높이(주파수)를 가지는 것과 동일한 수학 구조다.

**함정 4: "불확정성 원리와 측정의 역할"**

양자역학에서 측정은 파동함수를 붕괴시킨다 — 이것은 별도의 (아직 미해결인) 문제다. 불확정성 원리는 측정 붕괴와 무관하게, **측정하기 전 상태에 대해 이미 성립**한다. "측정이 교란한다"는 서술은 측정 과정의 부수 효과를 설명하지만, 그것이 불확정성 원리의 **원인**은 아니다. 원인은 $[\hat{x},\hat{p}]=i\hbar$ 의 교환 구조다.

---

## ⚙️ 제1원리 유도

### 1단계: 표준편차의 정의와 에르미트 연산자

임의의 에르미트 연산자 $\hat{A}$ 에 대해 분산을 정의한다.

$$
(\Delta A)^2 \equiv \langle (\hat{A} - \langle \hat{A} \rangle)^2 \rangle = \langle \hat{A}^2 \rangle - \langle \hat{A} \rangle^2
$$

편의를 위해 $\hat{a} \equiv \hat{A} - \langle A \rangle$, $\hat{b} \equiv \hat{B} - \langle B \rangle$ 을 정의하면 $[\hat{a}, \hat{b}] = [\hat{A}, \hat{B}]$ 이고 $(\Delta A)^2 = \langle \hat{a}^2 \rangle$, $(\Delta B)^2 = \langle \hat{b}^2 \rangle$.

### 2단계: 코시-슈바르츠 부등식 적용

힐베르트 공간에서 임의의 두 벡터 $|u\rangle = \hat{a}|\psi\rangle$, $|v\rangle = \hat{b}|\psi\rangle$ 에 대해 코시-슈바르츠 부등식은:

$$
\langle u | u \rangle \langle v | v \rangle \ge |\langle u | v \rangle|^2
$$

즉,

$$
(\Delta A)^2 (\Delta B)^2 \ge |\langle \hat{a} \hat{b} \rangle|^2
$$

### 3단계: 허수부를 교환자로 연결

$\langle \hat{a}\hat{b} \rangle$ 를 실부와 허수부로 분리한다.

$$
\langle \hat{a}\hat{b} \rangle = \frac{1}{2}\langle \hat{a}\hat{b} + \hat{b}\hat{a} \rangle + \frac{1}{2}\langle \hat{a}\hat{b} - \hat{b}\hat{a} \rangle
$$

첫 항은 반교환자 $\{\hat{a},\hat{b}\}/2$ 로 실수(에르미트 연산자의 기댓값이므로), 두 번째 항은 $\frac{1}{2}\langle [\hat{a},\hat{b}] \rangle$ 으로 순허수(반에르미트). 따라서:

$$
|\langle \hat{a}\hat{b} \rangle|^2 \ge \left|\frac{1}{2}\langle [\hat{A},\hat{B}] \rangle\right|^2
$$

(절댓값을 취하면 실부는 버려도 우변은 더 작아지므로 부등호 성립.)

### 4단계: 로버트슨 부등식

결합하면:

$$
\boxed{\Delta A \cdot \Delta B \ge \frac{1}{2}\left|\langle [\hat{A},\hat{B}] \rangle\right|}
$$

이것이 **로버트슨 일반화 불확정성 원리**다.

### 5단계: $[\hat{x}, \hat{p}] = i\hbar$ 대입

위치 연산자와 운동량 연산자의 정준 교환자 $[\hat{x}, \hat{p}] = i\hbar$ (다음 문서에서 유도) 를 대입하면:

$$
\Delta x \cdot \Delta p \ge \frac{1}{2} |i\hbar| = \frac{\hbar}{2}
$$

$$
\boxed{\Delta x \, \Delta p \ge \frac{\hbar}{2}} \qquad \square
$$

이 부등식은 **어떤 상태에서든, 어떤 측정 장치를 쓰든, 측정하기 전에 이미 성립한다.** 상태 자체의 성질이다.

### 6단계: 가우스 파속이 등호를 달성하는 이유

등호 조건은 코시-슈바르츠에서 $|u\rangle = \lambda|v\rangle$, 즉 $\hat{a}|\psi\rangle = \lambda \hat{b}|\psi\rangle$ (복소수 $\lambda$). 이것을 $(\hat{x} - x_0)|\psi\rangle = \lambda(\hat{p} - p_0)|\psi\rangle$ 로 쓰면, 위치 표현에서:

$$
(x - x_0)\psi(x) = \lambda \left(-i\hbar \frac{d}{dx} - p_0\right)\psi(x)
$$

이 미분방정식의 해는 정확히 가우스 파속:

$$
\psi(x) = \left(\frac{1}{2\pi\sigma^2}\right)^{1/4} \exp\!\left(-\frac{(x-x_0)^2}{4\sigma^2} + \frac{ip_0 x}{\hbar}\right)
$$

이 상태에서 $\Delta x = \sigma$, $\Delta p = \hbar/(2\sigma)$ 이므로 $\Delta x \, \Delta p = \hbar/2$ — **등호 달성.** 가우스는 유일한 최소 불확정성 상태다.

### 7단계: 푸리에 쌍대성 관점

위치 공간 파동함수 $\psi(x)$ 와 운동량 공간 파동함수 $\phi(p)$ 는 푸리에 변환 쌍이다:

$$
\phi(p) = \frac{1}{\sqrt{2\pi\hbar}}\int_{-\infty}^{\infty} \psi(x) e^{-ipx/\hbar} dx
$$

$\psi(x)$ 가 좁게 집중되면($\Delta x$ 작음) 그 푸리에 변환 $\phi(p)$ 는 넓게 퍼진다($\Delta p$ 큼). 이것은 신호처리의 시간-주파수 불확정성과 수학적으로 동일한 구조다. 양자역학은 $p = \hbar k$ 를 통해 이 고전적 파동 수학을 물리에 연결한다.

---

## 🧪 실험·관측 증거

### 실험 1 — 가우스 파속의 $\Delta x \cdot \Delta p$ 수치 측정

```python
import numpy as np

def measure_uncertainty(sigma, x0=0.0, p0=0.0, N=4096, L=30.0):
    """
    가우스 파속 ψ(x) = (1/(2πσ²))^(1/4) exp(-(x-x0)²/(4σ²) + ip0x/ℏ)
    에서 Δx, Δp 를 직접 계산해 Δx·Δp ≥ ℏ/2 를 검증.
    단위계: ℏ = 1.
    """
    hbar = 1.0
    x = np.linspace(-L/2, L/2, N)
    dx = x[1] - x[0]

    # 가우스 파속 구성
    psi = (1.0 / (2 * np.pi * sigma**2))**0.25 * \
          np.exp(-(x - x0)**2 / (4 * sigma**2) + 1j * p0 * x / hbar)

    # 정규화 확인
    norm = np.trapz(np.abs(psi)**2, x)

    # 위치 분산
    prob_x = np.abs(psi)**2
    x_mean = np.trapz(x * prob_x, x)
    x2_mean = np.trapz(x**2 * prob_x, x)
    delta_x = np.sqrt(x2_mean - x_mean**2)

    # 운동량 공간 (FFT)
    psi_k = np.fft.fftshift(np.fft.fft(psi)) * dx / np.sqrt(2 * np.pi)
    k = np.fft.fftshift(np.fft.fftfreq(N, d=dx)) * 2 * np.pi
    p = hbar * k
    dp_grid = p[1] - p[0]

    prob_p = np.abs(psi_k)**2
    prob_p /= np.trapz(prob_p, p)  # 정규화
    p_mean = np.trapz(p * prob_p, p)
    p2_mean = np.trapz(p**2 * prob_p, p)
    delta_p = np.sqrt(p2_mean - p_mean**2)

    product = delta_x * delta_p
    return delta_x, delta_p, product, norm

print("ℏ/2 = 0.5000")
print(f"{'σ':>6} | {'Δx':>8} | {'Δp':>8} | {'Δx·Δp':>10} | {'Δx·Δp / (ℏ/2)':>14}")
print("-" * 60)
for sigma in [0.5, 1.0, 2.0, 3.0]:
    dx_, dp_, prod, norm = measure_uncertainty(sigma)
    print(f"{sigma:>6.1f} | {dx_:>8.4f} | {dp_:>8.4f} | {prod:>10.4f} | {prod/0.5:>14.4f}")
```

**예상 출력:**
```
ℏ/2 = 0.5000
   σ |       Δx |       Δp |     Δx·Δp | Δx·Δp / (ℏ/2)
------------------------------------------------------------
   0.5 |   0.5000 |   1.0000 |     0.5000 |         1.0000
   1.0 |   1.0000 |   0.5000 |     0.5000 |         1.0000
   2.0 |   2.0000 |   0.2500 |     0.5000 |         1.0000
   3.0 |   3.0000 |   0.1667 |     0.5000 |         1.0000
```

가우스 파속은 정확히 등호를 달성한다. $\sigma$ 가 바뀌어도 $\Delta x \cdot \Delta p = \hbar/2 = 0.5$ 는 불변.

### 실험 2 — 비가우스 파속: 등호를 넘는 현실

```python
import numpy as np

def measure_uncertainty_general(psi_func, N=4096, L=30.0):
    """임의 파동함수의 Δx·Δp 측정."""
    hbar = 1.0
    x = np.linspace(-L/2, L/2, N)
    dx = x[1] - x[0]

    psi = psi_func(x)
    psi /= np.sqrt(np.trapz(np.abs(psi)**2, x))  # 정규화

    prob_x = np.abs(psi)**2
    x_mean = np.trapz(x * prob_x, x)
    delta_x = np.sqrt(np.trapz((x - x_mean)**2 * prob_x, x))

    psi_k = np.fft.fftshift(np.fft.fft(psi)) * dx / np.sqrt(2 * np.pi)
    k = np.fft.fftshift(np.fft.fftfreq(N, d=dx)) * 2 * np.pi
    p = hbar * k
    prob_p = np.abs(psi_k)**2
    prob_p /= np.trapz(prob_p, p)
    p_mean = np.trapz(p * prob_p, p)
    delta_p = np.sqrt(np.trapz((p - p_mean)**2 * prob_p, p))

    return delta_x, delta_p, delta_x * delta_p

# 가우스: 등호 달성
gauss   = lambda x: np.exp(-x**2 / 4)
# 직사각형 파속: 등호 초과
rect    = lambda x: np.where(np.abs(x) < 1.5, 1.0, 0.0).astype(complex)
# 이중봉 파속: 등호 크게 초과
double  = lambda x: np.exp(-(x-3)**2/2) + np.exp(-(x+3)**2/2)

for name, func in [("가우스    ", gauss), ("직사각형  ", rect), ("이중봉   ", double)]:
    dx_, dp_, prod = measure_uncertainty_general(func)
    print(f"{name}: Δx={dx_:.3f}, Δp={dp_:.3f}, Δx·Δp={prod:.3f}  (≥ 0.500)")
```

**결과**: 가우스만 $\Delta x \cdot \Delta p = 0.500$ (등호), 나머지는 모두 $> 0.500$.

---

## 🔬 경계

1. **에너지-시간 불확정성 $\Delta E \, \Delta t \ge \hbar/2$**: 유사한 식이지만 $t$ 는 연산자가 아니라 매개변수다. "시간 불확정성"의 의미는 상태가 측정 가능하게 변하는 데 걸리는 시간으로 조심스럽게 해석해야 한다. 수명-선폭 관계에 적용된다.

2. **각운동량 분량들의 불확정성**: $[\hat{L}_x, \hat{L}_y] = i\hbar \hat{L}_z$ 이므로 $\Delta L_x \Delta L_y \ge \frac{\hbar}{2}|\langle \hat{L}_z \rangle|$. $\langle L_z \rangle = 0$ 인 상태에서는 하한이 0이 되어 동시 측정이 원칙적으로 가능하다.

3. **고전 극한 $\hbar \to 0$**: $\Delta x \, \Delta p \ge \hbar/2 \to 0$. 거시적 물체에서 불확정성은 기술적 측정 오차보다 훨씬 작아 실질적으로 무시된다. **경계는 $\hbar/2$ 가 계의 특성 작용 $S \sim mvL$ 과 비교되는 구역**이다.

4. **결잃음과 측정**: 거시 환경과 얽히면 파동함수의 코히런스가 사라져 마치 고전적인 것처럼 보인다. 그러나 불확정성 관계 자체는 결잃음과 무관하게 성립한다.

---

## 🧬 횡단 원리

- **푸리에 쌍대성 (L1 oscillations-waves)**: 불확정성은 양자만의 것이 아니다. 신호처리에서 펄스의 지속 시간 $\Delta t$ 와 주파수 폭 $\Delta \nu$ 는 $\Delta t \, \Delta \nu \ge 1/(4\pi)$ 를 만족한다. $p = \hbar k$ 를 통해 동일한 구조가 양자역학에 편입된다.

- **대칭과 생성자 (→ 03-symmetry-conservation)**: 교환자 $[\hat{x},\hat{p}] = i\hbar$ 는 단순한 불확정성의 씨앗이 아니라 $\hat{p}$ 가 공간 병진의 생성자임을 의미한다. 불확정성은 대칭의 구조적 귀결이다.

- **정보 이론 (→ quantum-information)**: 양자 채널의 용량, 양자 오류 정정 부호, 하이젠베르크 한계는 모두 불확정성 원리의 정보론적 표현이다. 동시에 측정 가능한 정보의 양을 제한한다.

---

## 🪜 창발

- **원자 크기 (→ emergent-matter)**: 보어 반지름 $a_0 = \hbar^2/(me^2) \approx 0.529$ Å 은 운동에너지($\sim \hbar^2/2ma^2$)와 퍼텐셜에너지($\sim -e^2/a$)의 균형이 만들어낸다. 불확정성이 없으면 $a_0 \to 0$ — 원자는 존재하지 않는다.

- **반도체 소자 (→ emergent-matter, technology)**: 트랜지스터 게이트 산화막의 두께가 수 nm 이하로 줄면 전자의 터널링이 지배적이 된다. 불확정성이 소자 미세화의 물리적 하한을 설정한다.

- **QFT의 영점 진동 (→ quantum-field-theory)**: 조화진동자 각 모드의 바닥상태 에너지 $\hbar\omega/2$ 는 불확정성의 직접 결과다. 진공 에너지, 카시미르 효과, 자발 방출은 모두 이 영점 진동에서 온다.

---

## 📐 예측·반증

| 예측 | 검증 방법 | 수치 |
|------|-----------|------|
| 가우스 파속의 $\Delta x \Delta p = \hbar/2$ | FFT 기반 수치 계산 | $= 0.500$ (단위 $\hbar=1$) |
| 이중슬릿 회절각 $\Delta\theta \sim \lambda/d$ | 단일 전자 이중슬릿 실험 | 드브로이 파장으로 정확히 예측 |
| 수소 원자 바닥 에너지 $E_0 = -13.6\,\text{eV}$ | 분광 측정 | 일치 |
| $\Delta E$ 와 자연 선폭 $\Gamma = \hbar/\tau$ | 원자 방출 스펙트럼 | 수명-선폭 관계 실측 |
| 비가우스 상태: $\Delta x \Delta p > \hbar/2$ | 임의 파동함수 수치 검증 | 직사각형 파속 등 모두 등호 초과 |

반증 조건: 어떤 순수 양자상태에서 $\Delta x \, \Delta p < \hbar/2$ 가 측정된다면 힐베르트 공간 구조 자체가 틀린 것이다. 현재까지 단 한 번도 위반된 적 없다.

---

## 📝 연습문제

**문제 1 (기초)** 에너지-시간 불확정성 $\Delta E\,\Delta t \ge \hbar/2$ 에서 "시간 불확정성" $\Delta t$ 의 정의를 조작적으로 기술하라. 들뜬 상태의 수명 $\tau$ 와 방출 광자의 에너지 선폭 $\Delta E$ 사이의 관계를 도출하고, 수명이 $\tau = 10^{-8}$ s 인 원자 전이의 자연 선폭(Hz 단위)을 추정하라.

<details>
<summary>해설</summary>

**조작적 정의**: $\Delta t$ 는 상태가 측정 가능하게 달라지는 데 걸리는 시간이다. 구체적으로, 관측가능량 $\hat{A}$ 의 변화율 $d\langle\hat{A}\rangle/dt = \langle\hat{A}\rangle_{\rm change}$ 에 대해:

$$\Delta t \equiv \frac{\Delta A}{|d\langle\hat{A}\rangle/dt|}$$

이를 에너지 불확정성 $\Delta E$ 와 결합하면 $\Delta E\,\Delta t \ge \hbar/2$ 를 얻는다 (Mandelstam-Tamm 불등식).

**수명-선폭 관계**: 들뜬 상태의 확률이 $e^{-t/\tau}$ 로 감소하므로 파동함수의 시간 의존은 $e^{-t/(2\tau)}$. 푸리에 변환하면 에너지 스펙트럼의 폭:

$$\Delta E = \hbar/\tau \quad \text{(로런츠 분포의 반폭치)}$$

따라서 자연 선폭: $\Delta\nu = \Delta E/h = 1/(2\pi\tau)$.

**수치 예시**: $\tau = 10^{-8}$ s:

$$\Delta\nu = \frac{1}{2\pi \times 10^{-8}\,\text{s}} \approx 1.6 \times 10^{7}\,\text{Hz} = 16\,\text{MHz}$$

이것이 원자 스펙트럼 선의 자연 선폭이다. 도플러 선폭(열운동)이나 충돌 선폭은 이보다 훨씬 클 수 있다.

</details>

**문제 2 (심화)** 로버트슨 부등식 $\Delta A\,\Delta B \ge \frac{1}{2}|\langle[\hat{A},\hat{B}]\rangle|$ 을 코시-슈바르츠 부등식에서 완전히 유도하라. 그 후, $[\hat{L}_x,\hat{L}_y]=i\hbar\hat{L}_z$ 를 이용해 $\Delta L_x\,\Delta L_y \ge \frac{\hbar}{2}|\langle\hat{L}_z\rangle|$ 을 쓰고, $\hat{L}_z$ 의 고유상태에서 이 부등식이 어떤 값을 주는지 계산하라.

<details>
<summary>해설</summary>

**유도**: $|\hat{a}|\psi\rangle\|^2 \|\hat{b}|\psi\rangle\|^2 \ge |\langle\psi|\hat{a}\hat{b}|\psi\rangle|^2$ (코시-슈바르츠). $\hat{a}=\hat{A}-\langle A\rangle$, $\hat{b}=\hat{B}-\langle B\rangle$ 으로 놓으면 좌변은 $(\Delta A)^2(\Delta B)^2$.

$\langle\hat{a}\hat{b}\rangle = \frac{1}{2}\langle\{\hat{a},\hat{b}\}\rangle + \frac{1}{2}\langle[\hat{a},\hat{b}]\rangle$. 첫 항은 실수, 둘째 항은 순허수.

$|\langle\hat{a}\hat{b}\rangle|^2 \ge |\text{Im}\langle\hat{a}\hat{b}\rangle|^2 = \frac{1}{4}|\langle[\hat{A},\hat{B}]\rangle|^2$

$\Rightarrow$ $\Delta A\cdot\Delta B \ge \frac{1}{2}|\langle[\hat{A},\hat{B}]\rangle|$. $\square$

**각운동량 적용**: $[\hat{L}_x,\hat{L}_y]=i\hbar\hat{L}_z$ 이므로:

$$\Delta L_x\,\Delta L_y \ge \frac{\hbar}{2}|\langle\hat{L}_z\rangle|$$

$\hat{L}_z$ 의 고유상태 $|\ell,m\rangle$ 에서 $\langle\hat{L}_z\rangle = \hbar m$:

$$\Delta L_x\,\Delta L_y \ge \frac{\hbar^2|m|}{2}$$

$m=0$ 이면 하한이 0 — 이 상태에서는 원칙적으로 $\Delta L_x\to 0$, $\Delta L_y\to 0$ 이 가능하다(실제로는 $\hat{L}^2 = \hbar^2\ell(\ell+1)$ 이 분산을 제한함). $m\neq 0$ 이면 $\Delta L_x$, $\Delta L_y$ 중 적어도 하나는 $\sqrt{\hbar^2|m|/2}$ 이상이어야 한다.

</details>

**문제 3 (논문 비평)** 켄나드(Kennard, 1927)와 하이젠베르크(Heisenberg, 1927)의 원래 불확정성 논문은 서로 다른 불확정성을 기술했다. (a) 켄나드의 준비-불확정성(preparation uncertainty)과 하이젠베르크의 측정-교란 불확정성의 차이를 명확히 하라. (b) 오자와(Ozawa, 2003)가 측정-교란 관계에 대해 발표한 결과의 핵심을 설명하고, 왜 이것이 새로운가를 논하라.

<details>
<summary>해설</summary>

**(a) 두 불확정성의 구분**:

켄나드(1927)가 증명한 것: $\Delta x\,\Delta p \ge \hbar/2$ 에서 $\Delta x$, $\Delta p$ 는 **동일한 상태에 대한 앙상블 측정의 표준편차**다. 이것은 측정 전에 이미 정의된 상태의 성질 — **준비 불확정성(preparation uncertainty)**이라 부른다.

하이젠베르크(1927)가 논한 것: 위치를 정밀하게 측정하면 운동량이 교란된다 — **측정-교란(measurement-disturbance)** 관계. 하이젠베르크는 이것을 감마선 현미경 사고실험으로 논의했지만 엄밀한 수식을 제시하지 않았다.

**(b) 오자와(2003)의 결과**:

오자와는 측정 오차 $\epsilon(x)$ 와 측정 후 운동량 교란 $\eta(p)$ 에 대해:

$$\epsilon(x)\eta(p) + \epsilon(x)\Delta p + \Delta x\,\eta(p) \ge \frac{\hbar}{2}$$

이것은 하이젠베르크의 직관적 $\epsilon(x)\eta(p)\ge\hbar/2$ 보다 약한 조건 — 즉, 측정 오차와 교란의 곱이 $\hbar/2$ 보다 작아도 될 수 있다. 오자와의 부등식은 2012년 빈 그룹(Erhart et al.)의 중성자 실험으로 검증되었다. **새로운 이유**: 하이젠베르크의 측정-교란 관계는 켄나드의 준비 불확정성보다 더 약한 한계를 가지며, 고정밀 측정이 하이젠베르크의 직관적 한계를 넘을 수 있음이 실험으로 확인되었다.

</details>

---

## 🤔 다음 질문

- $[\hat{x}, \hat{p}] = i\hbar$ 는 어디서 오는가? 고전 포아송 괄호 $\{x, p\} = 1$ 과 어떤 관계인가? → **[다음: 교환자와 포아송](./02-commutators-poisson.md)**
- 교환자가 0이 아닌 두 양이 "동시에 규정될 수 없다"는 것을 어떻게 증명하는가? → Ch3-04에서 이미 다뤘고, 여기서 확장.
- 대칭 생성자와 불확정성 원리는 어떻게 연결되는가? → **[03: 대칭과 보존](./03-symmetry-conservation.md)**

---

🧩 **Principle** — $[\hat{x},\hat{p}]=i\hbar$ + 코시-슈바르츠로 $\Delta x\,\Delta p \ge \hbar/2$ 가 강제된다: 측정 교란이 아니라 힐베르트 공간에서 두 연산자가 공통 고유기저를 가질 수 없다는 구조적 사실.

🔬 **Boundary** — $\hbar \to 0$ 고전 극한에서 하한이 0으로 줄어 고전역학 회복. 에너지-시간 관계의 "시간 연산자" 부재가 해석의 주의를 요함. 결잃음은 불확정성을 제거하지 않고 측정값의 분포를 고전처럼 보이게 만들 뿐.

🪜 **Emergence** — 원자 크기·영점 진동·카시미르 효과·자발 방출·반도체 소자의 물리적 한계 모두 $\Delta x\,\Delta p \ge \hbar/2$ 가 설정하는 하한에서 출발한다.

---

<div align="center">

[◀ 이전: 측정 문제의 씨앗](../ch3-measurement-probability/05-measurement-problem-seed.md) · [🏠 README](../README.md) · [다음: 교환자와 포아송 ▶](./02-commutators-poisson.md)

</div>

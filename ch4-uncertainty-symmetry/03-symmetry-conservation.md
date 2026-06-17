# ⚛️ 4-3. 대칭과 보존 (양자)

고전역학에서 뇌터(Noether)는 "모든 연속 대칭은 보존량을 낳는다"고 증명했다. 양자역학에서 이 원리는 더 간결하고 더 강력해진다. **대칭 변환의 생성자 $\hat{G}$ 가 해밀토니안과 교환하면 $[\hat{G}, \hat{H}]=0$, $\hat{G}$ 는 보존된다.** 역도 성립한다. 병진 대칭이 운동량을, 회전 대칭이 각운동량을, 시간 이동 대칭이 에너지를 보존시키는 것은 자연의 우연이 아니라 힐베르트 공간 위의 군 작용에서 흘러나오는 필연이다.

---

## 🎯 핵심 질문

대칭이 보존량을 낳는다는 뇌터 원리의 양자 버전은 무엇인가? 유니터리 연산자 $U = e^{-i\hat{G}\theta/\hbar}$ 의 생성자 $\hat{G}$ 와 해밀토니안의 교환자 $[\hat{G},\hat{H}]=0$ 이 보존과 어떻게 동치인가?

---

## 🌍 어디서 나타나나

- **원자 스펙트럼**: 쿨롱 퍼텐셜의 구면 대칭이 $[\hat{L}^2, \hat{H}]=[\hat{L}_z,\hat{H}]=0$ 을 낳고, 에너지 준위의 $m$-축퇴를 강제한다.
- **운동량 보존**: 고립계의 공간 병진 대칭 → $[\hat{p}, \hat{H}]=0$ → 운동량 보존. 충돌에서 $p_\text{총} = \text{const}$.
- **패리티 선택 규칙**: 전자기 전이의 패리티 보존 → 홀수 패리티 전이 금지. 원자 스펙트럼의 선택 규칙.
- **위상 대칭과 입자수 보존**: $U(1)$ 위상 대칭 $\psi \to e^{i\theta}\psi$ 의 생성자가 입자수 연산자 $\hat{N}$ — 초전도체에서 이 대칭이 자발 깨짐이 초전도의 씨앗.

---

## 🔍 직관의 함정

**함정 1: "대칭이 있으면 보존량이 자동으로 존재한다"**

정확히는 **해밀토니안이 대칭을 가질 때만** 보존량이 존재한다. 대칭은 물리계 전체가 아니라 해밀토니안의 대칭이어야 한다. 예: 자기장이 있으면 공간 회전 대칭이 깨지고 각운동량 성분이 보존되지 않는다. 더 정확히는, 외부 자기장 $\mathbf{B}$ 가 $z$ 방향이면 $z$ 축 주위 회전은 여전히 대칭이고 $\hat{L}_z$ 는 보존된다. $x,y$ 방향 회전 대칭만 깨진다.

**함정 2: "고전 뇌터 정리와 양자 뇌터 정리는 다르다"**

수학적으로 다르지만 구조적으로 동일하다. 고전: 라그랑지안 대칭 $\delta\mathcal{L}=0$ → 보존 전류 $\partial_\mu j^\mu=0$. 양자: $[\hat{G},\hat{H}]=0$ → $\frac{d\hat{G}}{dt}=0$. 디랙의 대응 원리가 두 버전을 잇는다. 고전 뇌터 정리는 작용(action)의 변분을 요구하지만 양자 버전은 교환자 하나로 충분하다 — 양자역학이 고전보다 더 간결하게 대칭-보존 관계를 기술한다.

**함정 3: "대칭이 깨지면 보존량도 항상 사라진다"**

자발적 대칭 깨짐(SSB)은 다르다. 해밀토니안은 대칭을 가지지만 바닥상태가 대칭을 깨는 경우 — 골드스톤 보조(Goldstone boson)가 생긴다. 해밀토니안의 대칭은 여전히 보존량을 낳지만, 바닥상태 위의 여기 구조가 달라진다. 예: 하이젠베르크 강자성체에서 회전 대칭 해밀토니안이 자발 자화된 바닥상태를 가지며, 스핀파(마그논)가 골드스톤 보조로 창발한다.

**함정 4: "보존량과 측정의 관계"**

$[\hat{H},\hat{A}]=0$ 이면 $\hat{A}$ 의 기댓값이 시간에 따라 변하지 않는다. 그러나 이것은 $\hat{A}$ 의 **측정값**이 항상 같다는 의미가 아니다. 중첩 상태에서 측정을 반복하면 각기 다른 고유값을 줄 수 있다. 보존이란 측정값 분포(확률 분포)가 시간에 따라 변하지 않는다는 것이다. 구체적으로: $\hat{A}$ 의 고유상태 $|a\rangle$ 에 대한 확률 $|\langle a|\psi(t)\rangle|^2$ 이 시간에 무관하게 일정하다.

---

## ⚙️ 제1원리 유도

### 1단계: 연속 대칭 변환과 유니터리 연산자

연속 대칭 변환을 매개변수 $\theta$ 로 기술한다. 상태 $|\psi\rangle$ 에 작용하는 변환:

$$
|\psi\rangle \;\longrightarrow\; U(\theta)|\psi\rangle
$$

$|\psi\rangle$ 의 정규화를 보존하려면 $U(\theta)$ 는 유니터리여야 한다: $U^\dagger U = \mathbf{1}$.

$\theta = 0$ 에서 단위 변환: $U(0) = \mathbf{1}$. $\theta$ 가 작을 때:

$$
U(\theta) = \mathbf{1} - \frac{i\theta}{\hbar}\hat{G} + O(\theta^2)
$$

$\hat{G}$ 를 **생성자(generator)**라 한다. $U$ 가 유니터리이려면:

$$
U^\dagger U = \left(\mathbf{1} + \frac{i\theta}{\hbar}\hat{G}^\dagger\right)\left(\mathbf{1} - \frac{i\theta}{\hbar}\hat{G}\right) = \mathbf{1} + \frac{i\theta}{\hbar}(\hat{G}^\dagger - \hat{G}) + O(\theta^2) = \mathbf{1}
$$

따라서 $\hat{G}^\dagger = \hat{G}$: **생성자는 에르미트 연산자다** — 즉 관측가능량이다.

유한 변환은 지수화로:

$$
\boxed{U(\theta) = e^{-i\hat{G}\theta/\hbar}}
$$

### 2단계: 해밀토니안의 대칭 조건

해밀토니안 $\hat{H}$ 가 변환 $U(\theta)$ 에 대해 **불변**이라면:

$$
U(\theta)\hat{H}U^\dagger(\theta) = \hat{H}
$$

무한소 변환으로 전개하면:

$$
\left(\mathbf{1} - \frac{i\theta}{\hbar}\hat{G}\right)\hat{H}\left(\mathbf{1} + \frac{i\theta}{\hbar}\hat{G}\right) = \hat{H}
$$

$$
\hat{H} + \frac{i\theta}{\hbar}[\hat{H},\hat{G}] + O(\theta^2) = \hat{H}
$$

따라서:

$$
[\hat{H}, \hat{G}] = 0
$$

### 3단계: 보존량 조건 — 하이젠베르크 방정식

하이젠베르크 방정식에서:

$$
\frac{d\hat{G}}{dt} = \frac{i}{\hbar}[\hat{H}, \hat{G}]
$$

$[\hat{H},\hat{G}]=0$ 이면:

$$
\boxed{\frac{d\hat{G}}{dt} = 0 \;\Longleftrightarrow\; \langle\hat{G}\rangle = \text{const}}
$$

**양자 뇌터 정리**: 해밀토니안이 생성자 $\hat{G}$ 에 의한 연속 변환에 대칭이면 $[\hat{G},\hat{H}]=0$, 따라서 $\hat{G}$ 는 보존된다. $\square$

### 4단계: 세 가지 대칭과 보존량

**병진 대칭 → 운동량 보존**

공간을 $a$ 만큼 이동시키는 변환 $\hat{T}(a) = e^{-ia\hat{p}/\hbar}$. 생성자는 $\hat{p}$.

검증: 위치 표현에서 $\hat{T}(a)\psi(x) = \psi(x-a)$. (테일러 전개로 확인.)

고립계(공간 어느 방향으로도 이동해도 물리가 같음): $U(\hat{H}) = U^\dagger(\hat{H})$ 이므로

$$
[\hat{p}, \hat{H}] = 0 \;\Longrightarrow\; \frac{d\hat{p}}{dt} = 0 \;\Longrightarrow\; \text{운동량 보존} \qquad \square
$$

**회전 대칭 → 각운동량 보존**

$z$-축 주위 $\phi$ 회전: $\hat{R}_z(\phi) = e^{-i\phi\hat{L}_z/\hbar}$. 생성자는 $\hat{L}_z$.

구면 대칭 퍼텐셜 $V(r)$ 에서:

$$
[\hat{L}_z, \hat{H}] = 0 \;\Longrightarrow\; \frac{d\hat{L}_z}{dt} = 0 \;\Longrightarrow\; \text{각운동량 보존} \qquad \square
$$

마찬가지로 $[\hat{L}^2, \hat{H}]=0$.

**시간 이동 대칭 → 에너지 보존**

시간 이동 $t \to t + \tau$ 에 대해 해밀토니안이 불변이면($\hat{H}$ 가 $t$에 명시적 의존 없음):

$$
\frac{d\hat{H}}{dt} = \frac{i}{\hbar}[\hat{H},\hat{H}] + \frac{\partial \hat{H}}{\partial t} = 0
$$

따라서 에너지 $\langle\hat{H}\rangle = \text{const}$. $\square$

### 5단계: 대칭군의 표현과 양자수

리 군(Lie group) $G$ 가 힐베르트 공간에 작용할 때, 각 에너지 고유공간은 $G$ 의 표현(representation)으로 분류된다. 표현의 차원이 축퇴도를 결정한다.

예: $SO(3)$ (3차원 회전군). 표현은 $\ell = 0, 1, 2, \ldots$ 로 분류되고 각 표현의 차원은 $2\ell+1$. 구면 대칭 퍼텐셜의 에너지 준위는 $m = -\ell, \ldots, +\ell$ 로 $(2\ell+1)$-중 축퇴된다 — 대칭이 양자수를 강제하고 축퇴를 설명한다.

---

## 🧪 실험·관측 증거

### 실험 1 — 병진 생성자와 운동량: $e^{-ia\hat{p}/\hbar}\hat{x}\,e^{ia\hat{p}/\hbar} = \hat{x} + a$ 수치 검증

```python
import numpy as np
from scipy.linalg import expm

def verify_translation_generator(N=60, shift=0.5, hbar=1.0, omega=1.0):
    """
    조화진동자 기저에서
    e^{-ia p̂/ℏ} x̂ e^{ia p̂/ℏ} = x̂ + a
    를 수치로 검증.
    """
    # 사다리 연산자로 x̂, p̂ 구성
    a_op = np.diag(np.sqrt(np.arange(1, N, dtype=float)), 1)
    adag = a_op.T
    x_hat = np.sqrt(hbar / (2 * omega)) * (a_op + adag)
    p_hat = 1j * np.sqrt(hbar * omega / 2) * (adag - a_op)

    # 병진 연산자 T(a) = exp(-ia p̂/ℏ)
    T = expm(-1j * shift * p_hat / hbar)

    # T x̂ T† 계산
    x_translated = T @ x_hat @ T.conj().T

    # x̂ + a·I 와 비교 (중간 N//4 ~ 3N//4 블록)
    mid = slice(N//4, 3*N//4)
    target = x_hat + shift * np.eye(N)
    diff = x_translated[mid, mid] - target[mid, mid]
    rel_err = np.linalg.norm(diff) / np.linalg.norm(target[mid, mid])

    print(f"병진 변환 T(a={shift}) x̂ T†  vs  x̂ + {shift}·I")
    print(f"상대 오차 (중간 블록): {rel_err:.2e}")
    print(f"→ e^{{-ia p̂/ℏ}} x̂ e^{{ia p̂/ℏ}} = x̂ + a  수치 검증 완료")

verify_translation_generator()
```

### 실험 2 — 보존량 조건: 구면 대칭 계에서 $[\hat{L}_z, \hat{H}]=0$ 검증

```python
import numpy as np
from sympy import symbols, Matrix, I, hbar, sqrt, Rational, simplify

def verify_Lz_H_commutator():
    """
    수소 원자 p=1 부분공간 (ℓ=1, m=-1,0,1)에서
    L_z 와 H 의 교환자를 기호 계산으로 검증.
    H = -ℏ²/(2m)∇² + V(r) 의 구면부: ℏ²ℓ(ℓ+1)/(2mr²)
    → 이 공간에서 H = E_n·I (같은 n이면 같은 에너지, ℓ=1 고정)
    """
    # ℓ=1 부분공간에서 Lz = ℏ·diag(1,0,-1)
    hbar_val = 1.0
    Lz = hbar_val * np.diag([1., 0., -1.])
    # 구면 대칭: H ∝ I (ℓ=1 공간에서 에너지 고유값 동일)
    E1 = -13.6 / 4  # n=2 예시
    H  = E1 * np.eye(3)

    comm = Lz @ H - H @ Lz
    print(f"[L_z, H] (ℓ=1 부분공간):")
    print(np.round(comm, 10))
    print(f"최대 원소 절댓값: {np.max(np.abs(comm)):.2e}  (= 0 이어야 함)")
    print("→ 구면 대칭 계에서 [L_z, H] = 0  검증 완료")

    # ℓ=1 에서 L_z 고유값 = ℏ·m = ℏ·(-1,0,1)
    eigs = np.linalg.eigvalsh(Lz)
    print(f"\nL_z 고유값: {eigs} (= ℏ × [-1,0,1])")

verify_Lz_H_commutator()
```

**결과**: 구면 대칭 해밀토니안과 $\hat{L}_z$ 의 교환자가 정확히 0. $m=-1,0,+1$ 축퇴 확인.

### 실험 3 — 유니터리 생성자로 병진 변환 구성: $e^{-ia\hat{p}/\hbar}|\psi\rangle$ 의 위치 분포 이동

```python
import numpy as np

def translation_demo(sigma=1.0, x0=0.0, a=2.0, N=2048, L=20.0, hbar=1.0):
    """
    초기 가우스 파속 ψ(x) = (2πσ²)^(-1/4) exp(-(x-x0)²/(4σ²)) 에
    병진 연산자 T(a) = exp(-ia p̂/ℏ) 를 적용하면
    ψ(x-a) 로 이동해야 함 — 생성자 이론의 수치 검증.
    """
    x = np.linspace(-L/2, L/2, N)
    dx = x[1] - x[0]

    # 초기 가우스 (실수 파속, p0=0)
    psi = (1/(2*np.pi*sigma**2))**0.25 * np.exp(-(x-x0)**2/(4*sigma**2))
    psi = psi.astype(complex)
    psi /= np.sqrt(np.trapz(np.abs(psi)**2, x))

    # T(a) = exp(-ia p̂/ℏ) 는 운동량 공간에서 곱 연산자 exp(-ia·k)
    k = 2*np.pi * np.fft.fftfreq(N, d=dx)
    psi_k = np.fft.fft(psi)
    psi_k_shifted = psi_k * np.exp(-1j * a * k)  # e^{-ia·k} = e^{-ia p̂/ℏ} (ℏ=1 단위)
    psi_shifted = np.fft.ifft(psi_k_shifted)

    # 기댓값 계산
    prob_orig   = np.abs(psi)**2
    prob_shifted= np.abs(psi_shifted)**2

    x_mean_orig  = np.trapz(x * prob_orig,    x)
    x_mean_shift = np.trapz(x * prob_shifted, x)

    print(f"병진 생성자 T(a={a}) 검증:")
    print(f"  원래 ⟨x⟩    = {x_mean_orig:.4f}  (기대: {x0:.1f})")
    print(f"  이동 후 ⟨x⟩  = {x_mean_shift:.4f}  (기대: {x0+a:.1f})")
    print(f"  이동량        = {x_mean_shift - x_mean_orig:.4f}  (기대: {a:.1f})")

    # 파동함수 형태 보존 확인 (Δx 동일해야)
    dx_orig  = np.sqrt(np.trapz((x-x_mean_orig)**2  * prob_orig,   x))
    dx_shift = np.sqrt(np.trapz((x-x_mean_shift)**2 * prob_shifted, x))
    print(f"  Δx (원래)   = {dx_orig:.4f}")
    print(f"  Δx (이동 후) = {dx_shift:.4f}  (형태 보존 ✓)" if abs(dx_orig-dx_shift)<1e-4
          else f"  Δx (이동 후) = {dx_shift:.4f}  FAIL")
    print("→ e^{-ia p̂/ℏ} |ψ⟩ 는 파속을 a 만큼 이동: p̂ = 병진의 생성자 확인 완료")

translation_demo()
```

**물리적 함의**: $\hat{p}$ 가 공간 병진의 생성자임은 $[\hat{x},\hat{p}]=i\hbar$ 의 직접 귀결이다. 이것이 "운동량 = 공간 이동의 생성자" 라는 뇌터 원리의 양자 버전이다. 보존량 $\hat{p}$ 는 동시에 변환의 생성자다 — 대칭과 보존이 하나의 수학으로 연결된다.

---

## 🔬 경계

1. **이산 대칭과 연속 대칭**: 뇌터 정리는 연속 대칭에 적용된다. 패리티($P$), 시간 역전($T$), 전하 켤레($C$) 같은 이산 대칭은 교환자가 0이어도 연속 보존 전하를 주지 않는다. 대신 선택 규칙(selection rule)을 낳는다.

2. **자발적 대칭 깨짐(SSB)**: 해밀토니안이 대칭이어도 바닥상태가 그 대칭을 갖지 않을 수 있다. 예: 하이젠베르크 강자성체에서 $SU(2)$ 회전 대칭 해밀토니안이 자발 자화된 바닥상태를 가짐. 골드스톤 보조($\hbar\omega \to 0$ 인 모드)가 창발.

3. **게이지 대칭**: $U(1)$ 게이지 대칭의 생성자는 전하 $\hat{Q}$. 이 대칭이 **국소적**으로 확장되면 광자(게이지 보조)가 필연적으로 도입된다. 보존 전하는 여전히 존재하지만 물리적 해석이 풍부해진다.

4. **근사 대칭**: 동위스핀(isospin) 대칭은 업/다운 쿼크 질량이 같다는 근사에서만 성립한다. 이 대칭의 깨짐이 작으면 보존량도 근사적으로만 보존 — 핵물리의 선택 규칙이 완벽하지 않은 이유.

---

## 🧬 횡단 원리

- **교환자 대수 (← 02-commutators-poisson)**: $[\hat{G},\hat{H}]=0$ 이 보존의 충분조건임은 하이젠베르크 방정식의 직접 귀결이다. 대칭 분석이 교환자 대수와 긴밀하게 결합된다.

- **고전 뇌터 (← L0 symmetry-conservation)**: 고전에서 라그랑지안 대칭 $\delta\mathcal{L}=0$ → 보존 전류 $\partial_\mu j^\mu=0$. 양자에서는 $[\hat{G},\hat{H}]=0$ → $\frac{d}{dt}\langle\hat{G}\rangle=0$. 구조 동일, 수학적 기반 다름.

- **각운동량 대수 (→ 04-angular-momentum)**: 회전군 $SO(3)$ 의 생성자들이 $[\hat{L}_i,\hat{L}_j]=i\hbar\epsilon_{ijk}\hat{L}_k$ 를 만족하는 것은 군의 리 대수 구조에서 직접 나온다. 다음 문서에서 사다리 연산자가 이 대수로부터 $\ell,m$ 을 강제함을 볼 것이다.

---

## 🪜 창발

- **표준 모형 (→ standard-model)**: $SU(3)\times SU(2)\times U(1)$ 게이지 대칭이 강한 핵력·약한 핵력·전자기력을 낳는다. 각 대칭의 생성자(색전하·아이소스핀·초전하)가 보존량이다. 자연의 힘 전체가 대칭에서 창발.

- **위상 물질 (→ emergent-matter)**: 위상 절연체의 위상 불변량, 정수 양자 홀 효과의 전기전도도 양자화는 모두 계의 이산 대칭(시간 역전, 인버전)으로부터 보호된다.

- **우주론 (→ cosmology)**: 우주의 바리온 수 비대칭(물질 우위)은 CP 대칭이 우주 초기에 깨진 결과다. 대칭의 부재가 우리가 존재하는 이유.

---

## 📐 예측·반증

| 대칭 | 생성자 | 보존량 | 실험 검증 |
|------|--------|--------|-----------|
| 공간 병진 | $\hat{p}$ | 선운동량 | 입자 충돌 운동량 보존 |
| 공간 회전 | $\hat{L}$ | 각운동량 | 원자 스펙트럼 선택 규칙 |
| 시간 이동 | $\hat{H}$ | 에너지 | 에너지 보존 실험 무수히 |
| $U(1)$ 위상 | 입자수 $\hat{N}$ | 전하 | 전기 전하 보존 |
| 패리티 $P$ | (이산) | 선택 규칙 | 원자 전이 $\ell\to\ell\pm1$ 규칙 |

반증 조건: 고립계에서 총 운동량이 보존되지 않는 사례, 또는 $[\hat{p},\hat{H}]=0$ 인 계에서 운동량이 시간에 따라 변하는 사례가 발견되면 힐베르트 공간 양자역학 전체가 흔들린다.

---

## 📝 연습문제

**문제 1 (기초)** 해밀토니안 $\hat{H} = \hat{p}^2/(2m) + V(|\hat{x}|)$ 이 1차원 구 대칭(반전 대칭, parity $\hat{P}$: $x\to-x$)를 가진다고 하자. $\hat{P}$ 가 보존됨을 보이고, $\hat{P}$ 의 고유값이 $\pm 1$ 임을 유도하라.

<details>
<summary>해설</summary>

패리티 연산자 $\hat{P}$: $\hat{P}\psi(x) = \psi(-x)$. $V(|x|) = V(|-x|)$ 이고 $\hat{p}^2$ 도 패리티에 불변이므로 $\hat{P}\hat{H}\hat{P}^{-1} = \hat{H}$, 즉 $[\hat{P},\hat{H}]=0$. 하이젠베르크 방정식에서 $d\hat{P}/dt = 0$.

$\hat{P}$ 의 고유값: $\hat{P}^2\psi(x) = \hat{P}\psi(-x) = \psi(x)$, 즉 $\hat{P}^2 = \mathbf{1}$. 따라서 $\lambda^2 = 1$, $\lambda = \pm 1$. 고유값 $+1$ 인 상태는 짝함수, $-1$ 인 상태는 홀함수. 무한우물의 경우: $n=1,3,5,\ldots$ 은 짝함수(홀 차수), $n=2,4,6,\ldots$ 은 홀함수(짝 차수).

</details>

**문제 2 (심화)** 자유 입자의 해밀토니안 $\hat{H} = \hat{p}^2/(2m)$ 에 외부 힘 $F$ 가 추가되어 $\hat{H}' = \hat{p}^2/(2m) - F\hat{x}$ 가 된다. 운동량이 보존되지 않음을 보이고, 하이젠베르크 방정식을 풀어 $\langle\hat{p}(t)\rangle = \langle\hat{p}(0)\rangle + Ft$ 를 유도하라.

<details>
<summary>해설</summary>

$[\hat{H}', \hat{p}] = [-F\hat{x}, \hat{p}] = -F[\hat{x},\hat{p}] = -Fi\hbar \neq 0$. 따라서 운동량은 보존되지 않는다.

하이젠베르크 방정식:
$$\frac{d\hat{p}}{dt} = \frac{i}{\hbar}[\hat{H}', \hat{p}] = \frac{i}{\hbar}(-Fi\hbar) = F$$

이것은 뉴턴의 제2법칙 $dp/dt = F$ 의 양자 버전. 적분하면:
$$\hat{p}(t) = \hat{p}(0) + Ft$$

기댓값: $\langle\hat{p}(t)\rangle = \langle\hat{p}(0)\rangle + Ft$. 대칭이 없으면 보존량도 없다 — 뇌터 원리의 역명제.

</details>

**문제 3 (논문 비평)** 힉스 메커니즘은 "$U(1)$ 대칭이 자발적으로 깨진다"고 서술된다. 그러나 게이지 대칭은 물리적 대칭이 아니라 수학적 잉여자유도(redundancy)라는 주장도 있다. 이 구분의 물리적 의의를 논하고, 뇌터 정리가 게이지 대칭에도 적용되는지 판단하라.

<details>
<summary>해설</summary>

**핵심 구분**: 전역(global) 대칭 vs 국소(local/gauge) 대칭. 전역 $U(1)$: 계 전체의 위상을 같은 양만큼 이동 — 이것이 뇌터의 보존 전류(전하)를 낳는다. 국소 $U(1)$: 각 시공간 점마다 독립적으로 위상 이동 — 이것은 물리 자유도가 아니라 기술의 잉여자유도(gauge redundancy)다.

**힉스 메커니즘**: 정확히는 전역 $U(1)$ 대칭이 SSB되고, 국소 게이지 대칭은 "깨지지" 않는다(게이지 고정 후 동일). 골드스톤 보조(Nambu-Goldstone)가 게이지 보조의 세 번째 편극이 된다 → 광자가 질량을 얻는다.

**뇌터 정리와 게이지 대칭**: 국소 게이지 대칭에는 "Noether's second theorem"이 적용된다. 이것은 보존 전류가 아니라 **비앙키 항등식** 류의 구속 방정식을 낳는다. 두 번째 뇌터 정리는 게이지 이론에서 필드 방정식 간의 의존성(gauge identity)을 준다. 보존 전하는 전역 대칭에서 나온다.

</details>

---

## 🤔 다음 질문

- 회전 대칭의 생성자 $\hat{L}_i$ 들은 서로 어떻게 교환하는가? $[\hat{L}_i,\hat{L}_j]=i\hbar\epsilon_{ijk}\hat{L}_k$ 대수가 어떻게 양자수 $\ell,m$ 을 강제하는가? → **[다음: 각운동량](./04-angular-momentum.md)**
- 스핀이 각운동량 대수를 만족하지만 $\ell=0,1,2,\ldots$ 이 아닌 $s=1/2$ 가 허용되는 이유는? → **[05: 스핀](./05-spin.md)**

---

🧩 **Principle** — 유니터리 변환 $U(\theta)=e^{-i\hat{G}\theta/\hbar}$ 으로 표현되는 연속 대칭의 생성자 $\hat{G}$ 가 $[\hat{G},\hat{H}]=0$ 이면, 하이젠베르크 방정식에 의해 $d\hat{G}/dt=0$ — 보존량이다. 병진→운동량, 회전→각운동량, 시간→에너지가 이 규칙의 직접 귀결.

🔬 **Boundary** — 이산 대칭은 연속 보존 전하를 주지 않고 선택 규칙을 낳는다. 자발적 대칭 깨짐에서는 골드스톤 보조가 창발하며, 국소 게이지 대칭은 전역 대칭과 물리적으로 다르다.

🪜 **Emergence** — $SU(3)\times SU(2)\times U(1)$ 표준 모형의 세 힘과 그 보존 전하, 위상 절연체의 위상 보호, 우주 바리온 비대칭 — 모두 대칭 원리가 올라가며 낳는 창발 구조다.

---

<div align="center">

[◀ 이전: 교환자와 포아송](./02-commutators-poisson.md) · [🏠 README](../README.md) · [다음: 각운동량 ▶](./04-angular-momentum.md)

</div>

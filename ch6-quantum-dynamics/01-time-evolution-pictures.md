# ⚛️ 6-1. 시간발전과 그림

양자역학은 상태를 기술하는 방식에 자유가 있다. 슈뢰딩거가 파동함수를 발전시키는 것과 하이젠베르크가 연산자를 발전시키는 것 — 두 그림은 동일한 물리다. 이 동등성을 유니터리 연산자 $\hat U(t)$ 하나에서 **유도**하고, 그 사이를 잇는 상호작용 그림까지 전개한다.

---

## 🎯 핵심 질문

$|\psi(t)\rangle = e^{-i\hat{H}t/\hbar}|\psi(0)\rangle$ 에서 출발해:

- **슈뢰딩거 그림**과 **하이젠베르크 그림**이 어떻게 동일한 물리적 예측을 내는가?
- 시간발전 연산자 $\hat{U}(t)$ 의 유니터리성은 어디서 오는가 — 확률 보존과의 관계는?
- 상호작용 그림(Dirac 그림)은 왜 섭동론(Ch6-02)과 페르미 황금률의 자연스러운 틀인가?

---

## 🌍 어디서 나타나나

| 물리적 장면 | 관련 그림 |
|------------|----------|
| 원자의 자발 방출·흡수 | 상호작용 그림 — $\hat{H}_0$ (자유 해밀토니안)를 분리해 섭동 $\hat{H}'$ 만 추적 |
| NMR/MRI 스핀 세차 | 슈뢰딩거 그림 — 파울리 행렬로 스피너 발전 |
| 하이젠베르크 에르미트 연산자의 운동방정식 | 하이젠베르크 그림 — $\dot{\hat{x}}=\hat{p}/m$ 이 뉴턴 방정식 재현(에렌페스트) |
| 조화진동자 사다리 연산자 $\hat{a}(t)$ | 하이젠베르크 그림에서 $\hat{a}(t)=\hat{a}e^{-i\omega t}$ 로 가장 단순 |
| 경로적분(Ch6-05) | $\hat{U}(t)$ 의 무한소 분해 → 경로의 합 |

---

## 🔍 직관의 함정

**함정 1 — "슈뢰딩거 그림이 더 근본적이다"**  
아니다. 두 그림은 **기저 선택의 차이**일 뿐이다. 측정 가능한 기댓값 $\langle\hat{A}\rangle$ 은 어느 그림에서도 같다.

**함정 2 — "시간발전은 파동함수를 변화시킨다"**  
하이젠베르크 그림에서는 상태가 고정이고 연산자가 변한다. 파동함수의 "변화"는 그림 의존적이다.

**함정 3 — "유니터리 발전 = 정보 보존"**  
유니터리성은 확률 보존($\langle\psi|\psi\rangle = 1$)을 보장하지만, **측정**(붕괴)은 유니터리가 아니다. 이 충돌이 측정 문제(Ch3-05)의 씨앗이다.

---

## ⚙️ 제1원리 유도

### 1. 시간발전 연산자

슈뢰딩거 방정식 $i\hbar\,\partial_t|\psi\rangle = \hat{H}|\psi\rangle$ 에서 해는

$$|\psi(t)\rangle = \hat{U}(t,t_0)|\psi(t_0)\rangle$$

로 쓸 수 있다. $\hat{U}$ 가 만족해야 할 조건은 세 가지다:

1. **초기 조건** $\hat{U}(t_0,t_0) = \mathbb{1}$
2. **군 합성** $\hat{U}(t_2,t_0) = \hat{U}(t_2,t_1)\hat{U}(t_1,t_0)$
3. **확률 보존** $\langle\psi(t)|\psi(t)\rangle = 1 \;\Rightarrow\; \hat{U}^\dagger\hat{U} = \mathbb{1}$ (유니터리)

$\hat{H}$ 가 시간 독립이면 슈뢰딩거 방정식에 $\hat{U}$ 를 대입하면:

$$i\hbar\,\frac{d\hat{U}}{dt} = \hat{H}\hat{U}$$

해는

$$\boxed{\hat{U}(t) = e^{-i\hat{H}t/\hbar}}$$

$\hat{H}$ 가 에르미트이므로 $\hat{U}^\dagger = e^{i\hat{H}t/\hbar}$, 따라서 $\hat{U}^\dagger\hat{U}=\mathbb{1}$ — 유니터리성이 에르미트 해밀토니안에서 **강제**된다. $\square$

### 2. 슈뢰딩거 그림 (Schrödinger Picture)

상태가 시간과 함께 발전하고 연산자는 고정:

$$|\psi_S(t)\rangle = \hat{U}(t)|\psi_S(0)\rangle, \qquad \hat{A}_S = \text{const}$$

기댓값:

$$\langle\hat{A}\rangle = \langle\psi_S(t)|\hat{A}_S|\psi_S(t)\rangle$$

### 3. 하이젠베르크 그림 (Heisenberg Picture)

상태는 고정, 연산자가 시간발전:

$$|\psi_H\rangle \equiv |\psi_S(0)\rangle = \text{const}, \qquad \hat{A}_H(t) \equiv \hat{U}^\dagger(t)\hat{A}_S\hat{U}(t)$$

기댓값은 두 그림에서 동일:

$$\langle\hat{A}\rangle = \langle\psi_H|\hat{A}_H(t)|\psi_H\rangle = \langle\psi_S(0)|\hat{U}^\dagger\hat{A}_S\hat{U}|\psi_S(0)\rangle \quad \checkmark$$

연산자의 운동방정식:

$$\frac{d\hat{A}_H}{dt} = \frac{d}{dt}\bigl(\hat{U}^\dagger\hat{A}_S\hat{U}\bigr) = \frac{i}{\hbar}\hat{U}^\dagger[\hat{H},\hat{A}_S]\hat{U} = \frac{i}{\hbar}[\hat{H},\hat{A}_H]$$

$$\boxed{\frac{d\hat{A}_H}{dt} = \frac{i}{\hbar}[\hat{H},\hat{A}_H] + \left(\frac{\partial\hat{A}}{\partial t}\right)_H}$$

**에렌페스트 정리 도출**: $\hat{H}=\hat{p}^2/2m + V(\hat{x})$ 에서

$$\frac{d\hat{x}_H}{dt} = \frac{i}{\hbar}[\hat{H},\hat{x}_H] = \frac{\hat{p}_H}{m}$$

$$\frac{d\hat{p}_H}{dt} = \frac{i}{\hbar}[\hat{H},\hat{p}_H] = -\frac{\partial V}{\partial\hat{x}}$$

기댓값을 취하면 고전 뉴턴 방정식이 회복된다. $\square$

### 4. 두 그림의 동등성 — 엄밀한 연결

두 그림을 잇는 유니터리 변환:

$$|\psi_H\rangle = \hat{U}^\dagger(t)|\psi_S(t)\rangle, \qquad \hat{A}_H(t) = \hat{U}^\dagger(t)\hat{A}_S\hat{U}(t)$$

이것은 기저 변환(유니터리 유사 변환)이므로 고유값·측정 확률·기댓값이 **모두 불변**이다. $\square$

### 5. 상호작용 그림 (Dirac Picture)

해밀토니안을 $\hat{H} = \hat{H}_0 + \hat{H}'(t)$ 로 분리할 때 — $\hat{H}_0$ 는 정확히 풀리는 자유 부분, $\hat{H}'$ 는 작은 섭동.

$$\hat{U}_0(t) = e^{-i\hat{H}_0 t/\hbar}$$

로 정의하면 상호작용 그림의 상태와 연산자:

$$|\psi_I(t)\rangle = \hat{U}_0^\dagger(t)|\psi_S(t)\rangle$$

$$\hat{A}_I(t) = \hat{U}_0^\dagger(t)\hat{A}_S\hat{U}_0(t)$$

상호작용 그림의 운동방정식:

$$i\hbar\,\frac{d|\psi_I\rangle}{dt} = \hat{H}'_I(t)|\psi_I(t)\rangle, \qquad \hat{H}'_I(t) = \hat{U}_0^\dagger\hat{H}'\hat{U}_0$$

상태 발전은 오직 $\hat{H}'$ 에 의해서만 일어난다 — $\hat{H}_0$ 의 빠른 위상 진동을 이미 제거했기 때문이다. 이 틀이 시간 종속 섭동론(Ch6-02)의 자연스러운 출발점이 된다. $\square$

---

## 🧪 실험·관측 증거

**NMR 자유 유도 감쇠(FID)**: 스핀-$\frac{1}{2}$ 계를 $B_0$ 자기장에 놓으면 해밀토니안 $\hat{H} = -\gamma\hbar B_0\hat{S}_z$. 하이젠베르크 그림에서

$$\hat{S}_x(t) = \hat{S}_x\cos\omega_0 t - \hat{S}_y\sin\omega_0 t, \qquad \omega_0 = \gamma B_0$$

이 세차가 수신 코일에서 라모어 진동수 신호로 직접 측정된다.

**광학 블로흐 방정식**: 이중 준위 원자를 레이저로 구동할 때 상호작용 그림에서 회전파 근사(RWA)가 자연스럽게 나타난다 — $\hat{H}_0$ 의 빠른 진동을 분리했기 때문이다.

**조화진동자 결맞은 상태**: 하이젠베르크 그림에서 $\hat{a}(t) = \hat{a}e^{-i\omega t}$, $\hat{a}^\dagger(t) = \hat{a}^\dagger e^{i\omega t}$ — 고전 진동과 동일한 운동방정식이다. 결맞은 상태(coherent state)가 고전 궤도를 추적하는 이유가 여기 있다.

---

### 실험 1 — 스핀-½ 세차: 슈뢰딩거 vs 하이젠베르크 동등성 수치 검증

```python
import numpy as np

# 파울리 행렬
sx = np.array([[0, 1], [1, 0]], dtype=complex) / 2
sy = np.array([[0, -1j], [1j, 0]], dtype=complex) / 2
sz = np.array([[1, 0], [0, -1]], dtype=complex) / 2

hbar = 1.0
omega0 = 1.0  # 라모어 진동수 (자연단위)
H = omega0 * sz  # 해밀토니안 H = ω₀ Sz

# 초기 상태: |+x⟩ = (|↑⟩ + |↓⟩)/√2
psi0 = np.array([1, 1], dtype=complex) / np.sqrt(2)

dt = 0.01
T = 2 * np.pi / omega0  # 라모어 주기
t_arr = np.arange(0, 2 * T, dt)

# 슈뢰딩거 그림: |ψ(t)⟩ = U(t)|ψ(0)⟩
def U(t):
    """e^{-iHt/ħ} for H = ω₀ Sz"""
    return np.array([[np.exp(-1j * omega0 * t / 2), 0],
                     [0, np.exp(1j * omega0 * t / 2)]])

# 하이젠베르크 그림: ⟨Sx⟩_H = Tr(ρ Sx_H(t))
sx_S = []  # 슈뢰딩거
sx_H = []  # 하이젠베르크

for t in t_arr:
    Ut = U(t)
    psi_t = Ut @ psi0  # 슈뢰딩거 상태
    # 슈뢰딩거 기댓값
    ex_S = np.real(psi_t.conj() @ sx @ psi_t)
    # 하이젠베르크 연산자
    Sx_H = Ut.conj().T @ sx @ Ut
    ex_H = np.real(psi0.conj() @ Sx_H @ psi0)
    sx_S.append(ex_S)
    sx_H.append(ex_H)

sx_S = np.array(sx_S)
sx_H = np.array(sx_H)

# 두 그림의 일치 확인
max_diff = np.max(np.abs(sx_S - sx_H))
print(f"⟨Sx⟩ 최대 차이 (두 그림): {max_diff:.2e}")   # → ~1e-15 (수치 오차만)
print(f"⟨Sx⟩ 최댓값: {np.max(sx_S):.6f}")           # → 0.5 (cos 세차)
print(f"라모어 주기 T = {T:.4f} rad·s/ω₀")

# 세차 주기 확인: ⟨Sx⟩ = (1/2)cos(ω₀t)
theory = 0.5 * np.cos(omega0 * t_arr)
print(f"이론과의 최대 차이: {np.max(np.abs(sx_S - theory)):.2e}")
```

---

## 🔬 경계

**경계 1 — 시간 의존 해밀토니안**: $\hat{H}(t_1)$ 과 $\hat{H}(t_2)$ 가 교환하지 않으면 $\hat{U}(t) = e^{-i\hat{H}t/\hbar}$ 형태가 아니라 **시간 순서 적분**(Dyson 급수)이 필요하다:

$$\hat{U}(t) = \mathcal{T}\exp\!\left(-\frac{i}{\hbar}\int_0^t \hat{H}(t')\,dt'\right)$$

**경계 2 — 유니터리 vs 측정**: 유니터리 발전은 결정론적·가역적이다. 측정(붕괴)은 확률적·비가역적이다. 두 법칙의 충돌이 측정 문제(Ch3-05)이며, 이 레포에서 미해결로 표시된다.

**경계 3 — 하이젠베르크 그림의 연산자 정의역**: $e^{-i\hat{H}t/\hbar}$ 가 잘 정의되려면 $\hat{H}$ 이 자기수반(self-adjoint)이어야 한다. 일부 특이 퍼텐셜에서 에르미트이지만 자기수반이 아닌 경우가 존재한다.

---

## 🧬 횡단 원리

**대칭 → 보존 (Ch4-03)**: $[\hat{H}, \hat{A}] = 0$ 이면 하이젠베르크 방정식에서 $d\hat{A}_H/dt = 0$ — 보존량. 대칭이 보존량을 생성한다(뇌터의 양자판).

**유니터리 변환 = 기저 선택**: 두 그림의 동등성은 물리가 기저에 독립임을 보인다 — 힐베르트 공간의 표현 자유(Ch2-01).

**포아송 괄호와의 대응 (Ch4-02)**: 하이젠베르크 방정식

$$\frac{d\hat{A}}{dt} = \frac{i}{\hbar}[\hat{H},\hat{A}]$$

는 고전 해밀턴 방정식 $\dot{A} = \{H, A\}$ 의 양자 대응이다. $\{,\} \to \frac{1}{i\hbar}[,]$ 의 치환이 그대로 작동한다.

---

## 🪜 창발

**양자장론(QFT)**: 상호작용 그림은 QFT 의 기본 언어다. $S$-행렬 $S = \mathcal{T}\exp(-i\int\mathcal{H}'_I dt)$ 는 상호작용 그림에서 자연스럽게 정의된다. 파인만 다이어그램은 Dyson 급수의 항들이다.

**경로적분 (Ch6-05)**: $\hat{U}$ 를 무한소 시간 조각으로 분해하면 경로적분 표현으로 이어진다:

$$\langle x'|\hat{U}(T)|x\rangle = \int\mathcal{D}x\,e^{iS[x]/\hbar}$$

**에렌페스트 → 고전역학 (Ch7-05)**: 하이젠베르크 방정식의 기댓값이 고전 운동방정식을 재현 — 결맞은 상태에서 양자가 고전 궤도를 추적한다.

---

## 📐 예측·반증

| 예측 | 검증 방법 |
|------|----------|
| 두 그림의 기댓값 일치 | 수치 실험(실험 1): 최대 차이 $\sim 10^{-15}$ (수치 오차) |
| $[\hat{H},\hat{A}]=0 \Rightarrow \langle\hat{A}\rangle$ 보존 | 임의 에너지 고유상태에서 $\hat{A}$ 기댓값 시간 독립 확인 |
| 스핀 세차 진동수 $\omega_0 = \gamma B_0$ | NMR 공명 진동수와 이론값 일치 |
| 에렌페스트: $\frac{d\langle\hat{x}\rangle}{dt} = \frac{\langle\hat{p}\rangle}{m}$ | 가우스 파속의 중심 운동 추적 (Ch7-05) |

---

## 🤔 다음 질문

상호작용 그림을 체계적으로 전개하면 — $\hat{H}'$ 이 작을 때 $|\psi_I(t)\rangle$ 을 계통적으로 근사할 수 있다. 이것이 **시간 종속 섭동론**이고, 전이 확률의 극한에서 페르미 황금률이 나온다. 다음 문서에서 유도한다.

---

## 📝 연습문제

**문제 1 (기초)** — $\hat{H} = \hbar\omega\hat{S}_z$ (스핀-$\frac{1}{2}$) 계에서 초기 상태가 $|\psi(0)\rangle = |+x\rangle = (|\uparrow\rangle + |\downarrow\rangle)/\sqrt{2}$ 일 때, 슈뢰딩거 그림에서 $\langle\hat{S}_x(t)\rangle$ 을 구하라.

<details>
<summary>해설</summary>

$\hat{U}(t) = e^{-i\omega t\hat{S}_z/\hbar}$ 를 적용하면

$$|\psi(t)\rangle = \frac{1}{\sqrt{2}}\begin{pmatrix}e^{-i\omega t/2}\\e^{i\omega t/2}\end{pmatrix}$$

$$\langle\hat{S}_x(t)\rangle = \langle\psi(t)|\hat{S}_x|\psi(t)\rangle = \frac{\hbar}{2}\cos(\omega t)$$

라모어 세차: 스핀이 $B_0$ 방향(z축) 주위를 진동수 $\omega$ 로 돈다. NMR 신호의 기초.

</details>

---

**문제 2 (심화)** — 하이젠베르크 방정식 $\frac{d\hat{a}}{dt} = \frac{i}{\hbar}[\hat{H},\hat{a}]$ 을 조화진동자 $\hat{H} = \hbar\omega(\hat{a}^\dagger\hat{a}+\frac{1}{2})$ 에 적용해 $\hat{a}(t) = \hat{a}(0)e^{-i\omega t}$ 를 유도하라. 그리고 이로부터 $\langle\hat{x}(t)\rangle$ 이 고전 조화진동 $A\cos(\omega t+\phi)$ 를 재현함을 보여라.

<details>
<summary>해설</summary>

교환 관계 $[\hat{a},\hat{a}^\dagger]=1$ 과 $[\hat{a}^\dagger\hat{a},\hat{a}]=-\hat{a}$ 를 이용하면:

$$\frac{d\hat{a}}{dt} = \frac{i}{\hbar}\cdot\hbar\omega[\hat{a}^\dagger\hat{a},\hat{a}] = i\omega\cdot(-\hat{a}) = -i\omega\hat{a}$$

따라서 $\hat{a}(t) = \hat{a}(0)e^{-i\omega t}$, $\hat{a}^\dagger(t) = \hat{a}^\dagger(0)e^{i\omega t}$.

위치 연산자 $\hat{x} = \sqrt{\hbar/2m\omega}(\hat{a}+\hat{a}^\dagger)$ 이므로:

$$\hat{x}(t) = \sqrt{\frac{\hbar}{2m\omega}}\left(\hat{a}e^{-i\omega t} + \hat{a}^\dagger e^{i\omega t}\right)$$

결맞은 상태 $|\alpha\rangle$ (고유값 $\alpha = |\alpha|e^{i\phi}$)에서:

$$\langle\hat{x}(t)\rangle = \sqrt{\frac{2\hbar}{m\omega}}|\alpha|\cos(\omega t + \phi)$$

고전 진동 $A\cos(\omega t+\phi)$ 와 동일한 구조 — 사다리 연산자의 대수가 대응원리를 직접 구현한다.

</details>

---

**문제 3 (논문 비평)** — 상호작용 그림은 "Dyson 1949" 에서 공식화되었다. 다음 두 주장을 평가하라: (a) "상호작용 그림은 $\hat{H}_0$ 와 $\hat{H}'$ 가 교환하지 않아도 항상 유효하다." (b) "상호작용 그림의 Dyson 급수는 항상 수렴한다." 각각의 타당성과 경계 조건을 논하라.

<details>
<summary>해설</summary>

**(a) 참**: 상호작용 그림의 정의 $|\psi_I\rangle = \hat{U}_0^\dagger|\psi_S\rangle$, $\hat{H}'_I = \hat{U}_0^\dagger\hat{H}'\hat{U}_0$ 는 $[\hat{H}_0,\hat{H}']$ 의 교환 여부와 무관하게 성립한다. 다만 $[\hat{H}_0,\hat{H}']\ne0$ 이면 $\hat{H}'_I(t)$ 가 명시적 시간 의존성을 가지므로 시간 순서화($\mathcal{T}$)가 필수다.

**(b) 거짓 일반적으로**: Dyson 급수는 섭동 매개변수가 작을 때 점근 급수(asymptotic series)일 수 있다 — 즉 최적 절단 차수 이후 발산 가능. QED 에서 세밀한 구조 상수 $\alpha\approx1/137$ 이 작아 좋은 근사지만, 강한 결합($g\gtrsim1$)에서는 Dyson 급수가 무용하다. 수렴 반경이 일반적으로 0일 수 있음(Borel 총합이 대안).

</details>

---

🧩 **Principle** — 슈뢰딩거 방정식은 유니터리 시간발전 $\hat{U}=e^{-i\hat{H}t/\hbar}$ 을 강제하며, 슈뢰딩거·하이젠베르크·상호작용 그림은 동일한 기댓값을 내는 기저 선택이다.

🔬 **Boundary** — 시간 의존 비교환 해밀토니안은 Dyson 급수를 요구하고, 측정(붕괴)은 유니터리가 아니어서 두 법칙이 충돌한다 — 측정 문제(미해결).

🪜 **Emergence** — 상호작용 그림은 QFT의 S-행렬·파인만 다이어그램의 언어가 되고, $\hat{U}$ 의 무한소 분해는 경로적분으로 이어진다.

---

<div align="center">

[◀ 이전: 수소 원자](../ch5-schrodinger/06-hydrogen-atom.md) · [🏠 README](../README.md) · [다음: 섭동론(양자) ▶](./02-perturbation-theory.md)

</div>

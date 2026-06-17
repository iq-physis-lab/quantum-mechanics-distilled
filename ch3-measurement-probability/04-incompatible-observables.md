# ⚛️ 3.4. 양립불가능 관측가능량 — 교환자가 동시 측정을 금지하다

$\hat{S}_x$ 와 $\hat{S}_z$ 를 동시에 측정하는 것이 가능한가? 위치와 운동량을 동시에 정확히 알 수 있는가? 이 질문들은 "측정 기술의 한계"가 아니다. 교환자 $[\hat{A},\hat{B}] \neq 0$ 이라는 대수적 사실이 *두 관측가능량을 동시에 확정된 값으로 갖는 상태가 존재하지 않음*을 수학적으로 강제한다. 반대로 $[\hat{A},\hat{B}] = 0$ 이면 두 관측가능량을 동시에 확정하는 공통 고유기저가 반드시 존재한다. 이것이 불확정성 원리의 대수적 뿌리다.

---

## 🎯 핵심 질문

$[\hat{A},\hat{B}] = 0$ 이 공통 고유기저의 존재와 동치임을 어떻게 증명하는가? 교환하지 않는 두 연산자의 고유벡터들은 왜 서로 공통 기저를 가질 수 없는가? 이것이 불확정성 원리 $\Delta A \cdot \Delta B \geq \frac{1}{2}|\langle[\hat{A},\hat{B}]\rangle|$ 와 어떻게 연결되는가?

---

## 🌍 어디서 나타나나

양립불가능 관측가능량은 양자역학의 가장 비고전적인 특징을 만들어낸다.

- **위치-운동량**: $[\hat{x},\hat{p}] = i\hbar$ — 위치가 확정된 상태에서 운동량은 완전히 불확정하고, 역도 마찬가지. 하이젠베르크 불확정성 원리의 직접적 원인.
- **스핀 성분**: $[\hat{S}_x,\hat{S}_y] = i\hbar\hat{S}_z$ — 세 방향 스핀을 동시에 확정하는 것은 불가능.
- **에너지-시간**: $\Delta E \cdot \Delta t \gtrsim \hbar$ — 에너지가 잘 정의된 상태는 시간 구조가 없고, 수명이 짧은 상태는 에너지 선폭이 넓다.
- **각운동량 성분**: $[\hat{L}_x,\hat{L}_y] = i\hbar\hat{L}_z$ — $\hat{L}^2$ 과 $\hat{L}_z$ 는 교환하지만 $\hat{L}_x$ 와 $\hat{L}_y$ 는 교환하지 않는다. 이것이 자기 양자수 $m$ 의 기원.
- **양자 정보**: 파울리 $X$, $Z$ 게이트는 교환하지 않는다. 이것이 양자 오류 정정의 비고전적 구조를 만든다.

---

## 🔍 직관의 함정

**"교환하지 않으면 동시 측정이 어렵다"** — 아니다. "어렵다"가 아니라 "동시에 확정된 값을 갖는 상태가 존재하지 않는다." 측정 기술이 아무리 발전해도 $\Delta x \cdot \Delta p < \hbar/2$ 를 달성할 수 없다.

**"먼저 $\hat{A}$ 를 측정하고 그 후 $\hat{B}$ 를 측정하면 둘 다 알 수 있다"** — 맞다, 두 값을 *순차적으로* 측정할 수 있다. 하지만 $\hat{A}$ 를 측정하면 $[\hat{A},\hat{B}]\neq 0$ 인 경우 $\hat{B}$ 의 값이 흐트러진다. 이전 $\hat{A}$ 측정이 $\hat{B}$ 의 결과에 영향을 준다.

**"교환하는 관측가능량은 항상 같은 값을 가진다"** — 아니다. $[\hat{A},\hat{B}]=0$ 은 공통 고유기저가 *존재*한다는 것이지, 특정 상태에서 둘 다 확정됨을 보장하지 않는다. 두 관측가능량의 공통 고유상태가 아닌 상태는 여전히 각각에 대해 분산을 가질 수 있다.

**핵심 교정**: "동시 측정 가능"은 "공통 고유기저의 존재"와 동치다. 이것은 순수하게 대수적 조건이며, 실험 기술과 무관하다.

---

## ⚙️ 제1원리 유도

### 단계 1 — 교환자의 정의

두 연산자 $\hat{A}$, $\hat{B}$ 의 **교환자(commutator)**:

$$[\hat{A},\hat{B}] \equiv \hat{A}\hat{B} - \hat{B}\hat{A}$$

$[\hat{A},\hat{B}] = 0$ 이면 **교환한다(commute)**, 0이 아니면 **교환하지 않는다(non-commute)**.

### 단계 2 — $[\hat{A},\hat{B}]=0$ $\Rightarrow$ 공통 고유기저 존재 (증명)

$\hat{A}|a\rangle = a|a\rangle$ 인 고유벡터 $|a\rangle$ 가 있다고 하자.

$[\hat{A},\hat{B}] = 0$ 이므로 $\hat{A}\hat{B} = \hat{B}\hat{A}$.

$\hat{A}(\hat{B}|a\rangle) = \hat{B}(\hat{A}|a\rangle) = \hat{B}(a|a\rangle) = a(\hat{B}|a\rangle)$

따라서 $\hat{B}|a\rangle$ 도 $\hat{A}$ 의 고유값 $a$ 에 대응하는 고유벡터다.

**비축퇴 경우**: 고유값 $a$ 의 고유공간이 1차원이면, $\hat{B}|a\rangle = b|a\rangle$ 인 스칼라 $b$ 가 존재한다. 즉 $|a\rangle$ 은 $\hat{B}$ 의 고유벡터이기도 하다.

**축퇴 경우**: 고유값 $a$ 의 고유공간 $V_a$ ($\dim V_a > 1$) 에서, $\hat{B}$ 는 $V_a$ 를 $V_a$ 로 보낸다 ($\hat{B}: V_a \to V_a$). 에르미트 연산자 $\hat{B}|_{V_a}$ 는 $V_a$ 내에서 대각화 가능하므로, $V_a$ 에서 $\hat{B}$ 의 고유벡터들을 찾을 수 있다. 이 과정을 모든 $a$ 에 대해 반복하면 $\hat{A}$ 와 $\hat{B}$ 의 **공통 고유기저**를 구성할 수 있다.

$\square$

### 단계 3 — 공통 고유기저 존재 $\Rightarrow$ $[\hat{A},\hat{B}]=0$ (증명)

$\{|n\rangle\}$ 이 $\hat{A}$ 와 $\hat{B}$ 의 공통 고유기저이고 $\hat{A}|n\rangle = a_n|n\rangle$, $\hat{B}|n\rangle = b_n|n\rangle$ 이라 하자.

임의 벡터 $|\psi\rangle = \sum_n c_n|n\rangle$ 에 대해:

$$[\hat{A},\hat{B}]|\psi\rangle = \sum_n c_n[\hat{A},\hat{B}]|n\rangle = \sum_n c_n(\hat{A}\hat{B} - \hat{B}\hat{A})|n\rangle$$

$$= \sum_n c_n(a_n b_n - b_n a_n)|n\rangle = \sum_n c_n \cdot 0 \cdot |n\rangle = 0$$

$|\psi\rangle$ 이 임의적이므로 $[\hat{A},\hat{B}] = 0$. $\square$

**정리 (양립가능성 판단기준)**: 두 에르미트 연산자 $\hat{A}$, $\hat{B}$ 에 대해

$$[\hat{A},\hat{B}] = 0 \quad \Longleftrightarrow \quad \hat{A}\text{와}\hat{B}\text{의 공통 고유기저가 존재}$$

### 단계 4 — 교환하지 않으면 동시 확정 불가

$[\hat{A},\hat{B}] \neq 0$ 이라 하자. $|\psi\rangle$ 이 $\hat{A}$ 의 고유상태 $|a\rangle$ 라면, $(\Delta A)^2 = 0$.

이때 $\hat{B}$ 의 분산을 계산한다:

$$(\Delta B)^2 = \langle a|\hat{B}^2|a\rangle - \langle a|\hat{B}|a\rangle^2$$

$[\hat{A},\hat{B}]\neq 0$ 이면 일반적으로 $|a\rangle$ 은 $\hat{B}$ 의 고유상태가 아니므로 $(\Delta B)^2 > 0$.

위치-운동량의 경우 $[\hat{x},\hat{p}]=i\hbar$: $|x_0\rangle$ (위치 고유상태) 에서

$$\langle p^2\rangle = \int_{-\infty}^{\infty} p^2|\langle p|x_0\rangle|^2\,dp = \int_{-\infty}^{\infty} p^2 \cdot \frac{1}{2\pi\hbar}\,dp \to \infty$$

위치가 완전히 확정된 상태에서 운동량의 분산은 발산한다. $\square$

### 단계 5 — 일반화된 불확정성 원리 유도

임의의 두 에르미트 연산자 $\hat{A}$, $\hat{B}$ 에 대해 편차 연산자:

$$\hat{u} = (\hat{A} - \langle A\rangle)|\psi\rangle, \quad \hat{v} = (\hat{B} - \langle B\rangle)|\psi\rangle$$

코시-슈바르츠 부등식: $\langle u|u\rangle\langle v|v\rangle \geq |\langle u|v\rangle|^2$

$\langle u|u\rangle = (\Delta A)^2$, $\langle v|v\rangle = (\Delta B)^2$.

$\langle u|v\rangle = \langle\psi|(\hat{A}-\langle A\rangle)(\hat{B}-\langle B\rangle)|\psi\rangle = \langle\hat{A}\hat{B}\rangle - \langle A\rangle\langle B\rangle$

대칭 부분과 반대칭 부분으로 분해:

$$\langle u|v\rangle = \frac{1}{2}\langle\{\hat{A},\hat{B}\}\rangle - \langle A\rangle\langle B\rangle + \frac{1}{2}\langle[\hat{A},\hat{B}]\rangle$$

$|\langle u|v\rangle|^2 \geq \left|\frac{1}{2}\langle[\hat{A},\hat{B}]\rangle\right|^2 = \frac{1}{4}|\langle[\hat{A},\hat{B}]\rangle|^2$

따라서:

$$\boxed{(\Delta A)(\Delta B) \geq \frac{1}{2}\left|\langle[\hat{A},\hat{B}]\rangle\right|}$$

$[\hat{x},\hat{p}] = i\hbar$ 에 대입하면: $\Delta x \cdot \Delta p \geq \frac{\hbar}{2}$ $\square$

---

## 🧪 실험·관측 증거

**슈테른-게를라흐 비교환 측정**: SGz → SGx → SGz 연쇄 실험에서 가운데 SGx 가 Sz 정보를 파괴한다. SGx 없이 SGz → SGz 이면 100% 재현. 이것은 $[\hat{S}_z,\hat{S}_x] \neq 0$ 의 직접적 실험 증거다.

**하이젠베르크 현미경 (전자 회절)**: 전자의 위치를 짧은 파장 $\lambda$ 의 빛으로 결정하면 광자가 전달하는 운동량 킥 $\delta p \sim h/\lambda$ 가 커진다. 위치 정밀도 $\delta x \sim \lambda$ 와 운동량 교란 $\delta p \sim h/\lambda$ 의 곱 $\delta x \cdot \delta p \sim h$ — 불확정성 관계의 실험적 직관.

**양자 광학의 위상-수 불확정성**: 레이저 빛의 광자 수 $\hat{n}$ 과 위상 $\hat{\phi}$ 는 교환하지 않는다: $[\hat{n},\hat{\phi}] \approx -i$. 광자 수가 확정된 포크 상태는 위상이 완전 불확정, 결맞은 상태는 광자 수 분산이 크다.

### 실험 1 — 교환자 계산과 공통 고유기저 검증

```python
import numpy as np

# 파울리 행렬 (스핀-½, ℏ=1 단위)
Sx = 0.5 * np.array([[0, 1], [1, 0]], dtype=complex)
Sy = 0.5 * np.array([[0, -1j], [1j, 0]], dtype=complex)
Sz = 0.5 * np.array([[1, 0], [0, -1]], dtype=complex)
I2 = np.eye(2, dtype=complex)

def commutator(A, B):
    return A @ B - B @ A

# 교환자 계산
comm_xy = commutator(Sx, Sy)
comm_yz = commutator(Sy, Sz)
comm_zx = commutator(Sz, Sx)
comm_xz = commutator(Sx, Sz)

print("스핀-½ 교환자 (ℏ=1):")
print(f"[Sx, Sy] = iSz?  오차 = {np.max(np.abs(comm_xy - 1j*Sz)):.2e}")
print(f"[Sy, Sz] = iSx?  오차 = {np.max(np.abs(comm_yz - 1j*Sx)):.2e}")
print(f"[Sz, Sx] = iSy?  오차 = {np.max(np.abs(comm_zx - 1j*Sy)):.2e}")

# S² = Sx²+Sy²+Sz² 와 각 성분의 교환
S2 = Sx @ Sx + Sy @ Sy + Sz @ Sz
print(f"\n[S², Sx] = 0?  오차 = {np.max(np.abs(commutator(S2, Sx))):.2e}")
print(f"[S², Sy] = 0?  오차 = {np.max(np.abs(commutator(S2, Sy))):.2e}")
print(f"[S², Sz] = 0?  오차 = {np.max(np.abs(commutator(S2, Sz))):.2e}")

# 공통 고유기저 확인: S² 와 Sz 는 교환 → 공통 고유기저 존재
print("\nS² 고유값과 Sz 고유값:")
vals_S2, vecs_S2 = np.linalg.eigh(S2)
for i, (val, vec) in enumerate(zip(vals_S2, vecs_S2.T)):
    sz_expect = (vec.conj() @ Sz @ vec).real
    sz_var = (vec.conj() @ Sz @ Sz @ vec).real - sz_expect**2
    print(f"  S²={val:.3f}, Sz기댓값={sz_expect:+.3f}, Sz분산={sz_var:.2e}")

# Sx 고유벡터에서 Sz 분산 (교환 안 하므로 분산 > 0)
print("\nSx 고유벡터에서 Sz 분산 (비교환):")
vals_Sx, vecs_Sx = np.linalg.eigh(Sx)
for i, (val, vec) in enumerate(zip(vals_Sx, vecs_Sx.T)):
    sz_expect = (vec.conj() @ Sz @ vec).real
    sz_var = (vec.conj() @ Sz @ Sz @ vec).real - sz_expect**2
    sx_var = (vec.conj() @ Sx @ Sx @ vec).real - val**2
    print(f"  Sx={val:+.1f}: ΔSx={np.sqrt(max(sx_var,0)):.2e}, ΔSz={np.sqrt(sz_var):.4f}")
    print(f"    ΔSx·ΔSz = {np.sqrt(max(sx_var,0))*np.sqrt(sz_var):.4f} ≥ |⟨[Sx,Sz]⟩|/2 = ?")
    bound = 0.5 * abs((vec.conj() @ commutator(Sx, Sz) @ vec))
    print(f"    불확정성 하한 = {bound:.4f}  위반? {np.sqrt(max(sx_var,0))*np.sqrt(sz_var) < bound - 1e-10}")
```

### 실험 2 — 비교환 측정의 순서 의존성

```python
import numpy as np

rng = np.random.default_rng(7)

# 초기 상태: |+z⟩
plus_z  = np.array([1, 0], dtype=complex)
minus_z = np.array([0, 1], dtype=complex)
plus_x  = np.array([1, 1], dtype=complex) / np.sqrt(2)
minus_x = np.array([1,-1], dtype=complex) / np.sqrt(2)

def project(psi, basis_plus, basis_minus, rng):
    p = abs(basis_plus.conj() @ psi)**2
    if rng.random() < p:
        return '+', basis_plus.copy()
    return '-', basis_minus.copy()

N = 20_000

# 시나리오 1: Sz 먼저, Sx 나중
sz_then_sx = {'++':0,'+-':0,'-+':0,'--':0}
for _ in range(N):
    r1, s1 = project(plus_z, plus_z, minus_z, rng)
    r2, s2 = project(s1,     plus_x, minus_x, rng)
    sz_then_sx[r1+r2] += 1

# 시나리오 2: Sx 먼저, Sz 나중
sx_then_sz = {'++':0,'+-':0,'-+':0,'--':0}
for _ in range(N):
    r1, s1 = project(plus_z, plus_x, minus_x, rng)
    r2, s2 = project(s1,     plus_z, minus_z, rng)
    sx_then_sz[r1+r2] += 1

print(f"초기 상태 |+z⟩, N={N:,}")
print("\n시나리오 1 (Sz → Sx):")
for k,v in sz_then_sx.items():
    print(f"  Sz={k[0]}, Sx={k[1]}: {v:5d}/{N} = {v/N:.3f}")

print("\n시나리오 2 (Sx → Sz):")
for k,v in sx_then_sz.items():
    print(f"  Sx={k[0]}, Sz={k[1]}: {v:5d}/{N} = {v/N:.3f}")

print("\n→ 측정 순서가 달라도 각 변수의 주변 분포는 같지만,")
print("  결합 분포(joint distribution)는 측정 순서에 의존한다.")
print("  이것이 비교환 관측가능량의 핵심: 순서를 바꾸면 결과가 달라진다.")
```

---

## 🔬 경계

**완전한 양립가능성 세트**: 단일 에르미트 연산자보다 여러 개의 교환하는 연산자 세트(완전 양립 관측가능량 세트, CSCO)가 상태를 유일하게 결정한다. 수소 원자에서 $\{\hat{H}, \hat{L}^2, \hat{L}_z\}$ 가 CSCO — 세 관측가능량이 모두 교환하며 양자수 $n, \ell, m$ 을 완전히 결정한다.

**반교환자(anticommutator)**: $\{\hat{A},\hat{B}\} = \hat{A}\hat{B}+\hat{B}\hat{A}$ 가 0인 경우도 중요하다. 파울리 행렬 $\{\sigma_i,\sigma_j\} = 2\delta_{ij}$ — 이것이 디락 방정식과 페르미온 통계의 기초다.

**근사적 양립가능성**: 실제 계에서는 교환자 $[\hat{A},\hat{B}]$ 의 기댓값이 작지만 0이 아닐 수 있다. 이 경우 불확정성 하한이 매우 작아 실용적으로는 동시 측정이 가능하다. 마크로 세계에서 위치-운동량 불확정성이 무시 가능한 이유다 ($\hbar$ 가 매우 작다).

---

## 🧬 횡단 원리

**포아송 괄호의 양자판**: 고전역학에서 포아송 괄호 $\{A,B\} = \frac{\partial A}{\partial q}\frac{\partial B}{\partial p} - \frac{\partial A}{\partial p}\frac{\partial B}{\partial q}$ 는 두 관측가능량의 상호 의존성을 측정한다. 정준 양자화 $\{A,B\} \to \frac{1}{i\hbar}[\hat{A},\hat{B}]$ 는 교환자를 포아송 괄호의 양자 버전으로 만든다 (→ Ch4-02).

**대칭과 생성자**: 교환자 $[\hat{H},\hat{A}] = 0$ 은 $\hat{A}$ 가 $\hat{H}$ 와 양립가능함을 의미하고, 동시에 $\hat{A}$ 가 보존량임을 나타낸다 (에렌페스트 정리). 대칭의 생성자와 해밀토니안의 교환은 보존법칙과 동치다 (→ Ch4-03).

---

## 🪜 창발

**각운동량 대수**: $[\hat{L}_i,\hat{L}_j] = i\hbar\epsilon_{ijk}\hat{L}_k$ — 세 성분이 모두 비교환이므로 동시 확정 불가. $\hat{L}^2$ 과 $\hat{L}_z$ 만 교환 → 양자수 $\ell$, $m$ 이 동시에 확정 가능. 이것이 수소 원자의 양자수 구조와 주기율표의 씨앗이다 (→ Ch4-04).

**양자 오류 정정**: 오류 증후군 연산자들이 서로 교환해야 한다 (안정기(stabilizer) 형식). 교환하지 않는 오류 유형들을 논리적 연산자로 구분하는 것이 위상 양자 오류 정정의 기초 (→ quantum-information-distilled).

**많은 입자계의 교환 대칭**: 보존(교환 대칭) vs 페르미온(반교환 대칭) — 이것이 파울리 배타 원리와 주기율표, 금속의 전도성, 초전도성의 깊은 원인이다 (→ emergent-quantum-matter-distilled).

---

## 📐 예측·반증

| 예측 | 정량적 내용 | 반증 조건 |
|------|-------------|-----------|
| 불확정성 하한 | $\Delta A\cdot\Delta B \geq \frac{1}{2}|\langle[\hat A,\hat B]\rangle|$ | 하한 아래로 측정되면 |
| SG 순서 의존성 | SGz→SGx 와 SGx→SGz 의 결합 분포가 다름 | 순서를 바꾸어도 같으면 |
| $[\hat A,\hat B]=0$ 이면 공통 고유기저 | 수치적으로 동시 대각화 가능 | 대각화 불가능이면 |
| $[\hat S^2,\hat S_z]=0$ | $\hat S^2$ 고유상태에서 $\hat S_z$ 가 확정됨 | 분산이 있으면 |
| 각운동량 비교환 | $\Delta L_x \cdot \Delta L_y \geq \frac{\hbar}{2}|\langle\hat L_z\rangle|$ | 위반이면 |

---

## 🤔 다음 질문

교환자 $[\hat{A},\hat{B}] \neq 0$ 이 동시 확정을 금지한다는 것을 확인했다. 그런데 유니터리 발전은 완전히 결정론적이고 가역적이다. 측정은 확률적이고 비가역적이다. 이 두 법칙이 한 이론 안에 어떻게 공존하는가? 측정 장치도 양자 계라면 어디서 "붕괴"가 일어나는가? 이것이 양자역학의 가장 깊은 미해결 문제 — **측정 문제**의 씨앗이다.

→ [측정 문제의 씨앗](./05-measurement-problem-seed.md): 유니터리 발전과 붕괴의 충돌, 폰 노이만 사슬, 슈뢰딩거 고양이

---

🧩 **Principle** — $[\hat{A},\hat{B}] = 0 \Leftrightarrow$ 공통 고유기저 존재(증명). 교환하지 않으면 공통 고유상태가 존재하지 않아 동시 확정이 원리적으로 불가능하다.

🔬 **Boundary** — 교환자가 작은 경우 실용적 동시 측정이 가능하다. 거시 세계에서 $\hbar \to 0$ 극한이면 모든 관측가능량이 근사적으로 교환한다. CSCO로 상태를 유일하게 결정하는 것이 완전한 정보다.

🪜 **Emergence** — 각운동량 대수 $[\hat L_i,\hat L_j]=i\hbar\epsilon_{ijk}\hat L_k$ 가 수소 원자의 양자수 $\ell,m$ 을 강제하고, 주기율표와 원소의 화학적 성질을 결정한다. 안정기 형식의 양자 오류 정정은 교환 대칭의 응용이다.

---

<div align="center">

[◀ 이전: 기댓값과 분산](./03-expectation-variance.md) · [🏠 README](../README.md) · [다음: 측정 문제의 씨앗 ▶](./05-measurement-problem-seed.md)

</div>

---

## 📝 연습문제

**문제 1 (기초)** — 연산자 $\hat{A} = \begin{pmatrix}1&0\\0&-1\end{pmatrix}$ 와 $\hat{B} = \begin{pmatrix}0&1\\1&0\end{pmatrix}$ 에 대해 교환자 $[\hat{A},\hat{B}]$ 를 계산하고, 두 연산자가 양립가능한지 판단하라. 각 연산자의 고유기저를 구하고 공통 고유기저가 존재하는지 확인하라.

<details>
<summary>해설</summary>

$[\hat{A},\hat{B}] = \hat{A}\hat{B} - \hat{B}\hat{A} = \begin{pmatrix}0&1\\-1&0\end{pmatrix} - \begin{pmatrix}0&-1\\1&0\end{pmatrix} = \begin{pmatrix}0&2\\-2&0\end{pmatrix} \neq 0$

$\hat{A}$ 와 $\hat{B}$ 는 교환하지 않으므로 양립불가능.

$\hat{A}$ 의 고유기저: $|+\rangle = \begin{pmatrix}1\\0\end{pmatrix}$ (고유값 +1), $|-\rangle = \begin{pmatrix}0\\1\end{pmatrix}$ (고유값 -1)

$\hat{B}$ 의 고유기저: $|+x\rangle = \frac{1}{\sqrt{2}}\begin{pmatrix}1\\1\end{pmatrix}$ (고유값 +1), $|-x\rangle = \frac{1}{\sqrt{2}}\begin{pmatrix}1\\-1\end{pmatrix}$ (고유값 -1)

공통 고유기저가 없다 — 교환하지 않으므로 정리에 의해 당연하다.

</details>

---

**문제 2 (심화)** — 해밀토니안 $\hat{H}$ 와 교환하는 관측가능량 $\hat{A}$ ($[\hat{H},\hat{A}]=0$) 의 기댓값이 시간에 무관함을 에렌페스트 정리 $\frac{d}{dt}\langle\hat{A}\rangle = \frac{i}{\hbar}\langle[\hat{H},\hat{A}]\rangle$ 를 이용하여 증명하라.

<details>
<summary>해설</summary>

에렌페스트 정리: $\frac{d}{dt}\langle\hat{A}\rangle = \frac{i}{\hbar}\langle[\hat{H},\hat{A}]\rangle + \left\langle\frac{\partial\hat{A}}{\partial t}\right\rangle$

$\hat{A}$ 가 명시적 시간 의존성이 없으면 $\left\langle\frac{\partial\hat{A}}{\partial t}\right\rangle = 0$.

$[\hat{H},\hat{A}] = 0$ 이면 $\frac{i}{\hbar}\langle[\hat{H},\hat{A}]\rangle = 0$.

따라서 $\frac{d}{dt}\langle\hat{A}\rangle = 0$, 즉 $\langle\hat{A}\rangle = \text{상수}$.

이것이 보존량의 양자 버전이다 — 해밀토니안과 교환하는 관측가능량은 보존된다. $\square$

</details>

---

**문제 3 (논문 비평)** — 에드워드 넬슨(1966)의 "확률적 역학" 이론은 양자역학을 양자 포텐셜을 가진 고전 확률 과정으로 재해석하려 했다. 이 이론에서 위치와 운동량은 고전적으로 정의되므로 교환하지 않는 관측가능량이라는 개념이 필요하지 않다. 그러나 벨(1966)은 이러한 은폐 변수 이론이 비국소성을 필요로 함을 보였다. 양립불가능 관측가능량의 개념이 비국소성과 어떻게 연결되는지 논하라.

<details>
<summary>해설</summary>

넬슨의 이론은 교환 관계를 우회하려 했으나, 벨 부등식 위반이 보여주듯 어떤 국소적 은폐 변수 이론도 양자역학의 모든 예측을 재현할 수 없다.

양립불가능 관측가능량 $[\hat{A},\hat{B}]\neq 0$ 은 두 관측가능량이 동시에 확정된 값을 가지지 않는다는 것이다. 만약 어떤 은폐 변수 $\lambda$ 가 두 값을 동시에 결정한다고 가정하면 (국소적 실재론), 벨 부등식이 성립해야 한다. 하지만 실험은 벨 부등식을 위반한다.

결론: 교환하지 않는 관측가능량의 존재는 단순한 대수적 사실이 아니라, 국소적 실재론의 불가능성에 대한 심층 진술이다. 두 값이 "실제로" 동시에 존재하지 않는다는 것이 실험적으로 확립되어 있다 (아스페, 카우스, 자일링거 등 2022년 노벨상).

</details>

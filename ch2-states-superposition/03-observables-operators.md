# ⚛️ 3. 관측가능량과 연산자

물리적으로 측정 가능한 양은 **에르미트 연산자**로 표현된다 — 이 공리를 받아들이는 것이 아니라, **측정값이 실수여야 한다**는 요건에서 에르미트성이 강제됨을 제1원리로 유도한다. 스펙트럼 정리로부터 고유벡터의 정규직교 완전성을 증명하고, 이 구조가 어떻게 양자역학의 확률 해석 전체를 떠받치는지 보인다.

---

## 🎯 핵심 질문

> **왜 관측가능량은 에르미트 연산자인가 — 그리고 에르미트성이 왜 실수 고유값과 정규직교 고유벡터를 보장하는가?**

세 질문으로 분해한다:

1. 측정값이 실수이고 확률이 양수이려면 연산자가 어떤 조건을 만족해야 하는가?
2. 에르미트 연산자의 서로 다른 고유값에 대응하는 고유벡터는 왜 반드시 직교하는가?
3. 연속 스펙트럼(위치·운동량)과 이산 스펙트럼(에너지·스핀)은 어떻게 같은 틀에서 다루어지는가?

---

## 🌍 어디서 나타나나

- **에너지**: 해밀토니안 $\hat H$ — 에르미트. 에너지 고유값 $E_n$이 실수임은 에너지 보존과 직결.
- **위치**: $\hat x|\psi\rangle = \int x|x\rangle\langle x|\psi\rangle\,dx$ — 연속 스펙트럼, 고유값 $x \in \mathbb{R}$.
- **운동량**: $\hat p = -i\hbar\frac{\partial}{\partial x}$ — $\hat p^\dagger = \hat p$, 고유값 $p \in \mathbb{R}$.
- **스핀 $z$-성분**: $\hat S_z = \frac\hbar 2 \sigma_z$ — $2\times 2$ 에르미트 행렬, 고유값 $\pm\frac\hbar 2$.
- **각운동량**: $\hat L^2, \hat L_z$ — 에르미트. 고유값 $\hbar^2\ell(\ell+1)$과 $\hbar m$ (모두 실수).
- **파울리 행렬**: $\sigma_x, \sigma_y, \sigma_z$ — 에르미트이면서 유니터리. 고유값 $\pm 1$.

---

## 🔍 직관의 함정

**함정 1: "에르미트이면 충분하다"**

에르미트($\hat A = \hat A^\dagger$)가 실수 고유값을 보장하지만, 자기수반(self-adjoint, $\hat A = \hat A^\dagger$ 정의역까지 포함)과는 구별된다. 무한차원에서 에르미트이지만 자기수반이 아닌 연산자가 존재하고, 이 경우 스펙트럼 정리가 완전히 적용되지 않을 수 있다. 이 섬세함은 본 문서에서는 유한차원과 정규 연산자 수준에서만 다루고, 무한차원의 미묘함은 표시만 한다.

**함정 2: "연산자의 순서는 무관하다"**

$\hat A\hat B \ne \hat B\hat A$가 일반적이다. 교환자 $[\hat A, \hat B] = \hat A\hat B - \hat B\hat A$가 0이 아니면 두 연산자는 **동시 고유기저를 갖지 않는다** — 즉 동시에 확정된 값이 존재하지 않는다. 이것이 불확정성 원리의 대수적 뿌리 (Ch4-01, Ch4-02).

**함정 3: "모든 연산자가 에르미트일 필요는 없다"**

비-에르미트 연산자도 유용하다. 사다리 연산자 $\hat a, \hat a^\dagger$ ($\hat a \ne \hat a^\dagger$), 투사 연산자의 곱 등. 그러나 **측정값을 직접 주는** 관측가능량은 에르미트이어야 한다.

**함정 4: "고유값이 같으면 고유벡터도 같다"**

**축퇴(degeneracy)**: 다른 고유벡터들이 같은 고유값을 가질 수 있다. 이 경우 해당 고유공간 안에서 어떤 기저를 선택할지의 자유가 있으며, 고유벡터의 유일성은 보장되지 않는다 — 그러나 **직교화는 항상 가능**하다 (그람-슈미트 과정).

---

## ⚙️ 제1원리 유도

### 1단계: 에르미트 켤레 연산자의 정의

힐베르트 공간 $\mathcal{H}$ 에서 선형 연산자 $\hat A$의 **에르미트 켤레** $\hat A^\dagger$는 다음 조건으로 정의된다:

$$\langle\phi|\hat A^\dagger|\psi\rangle = \langle\psi|\hat A|\phi\rangle^* \qquad \forall\,|\phi\rangle, |\psi\rangle \in \mathcal{H}$$

동등하게: $\langle\hat A^\dagger\phi|\psi\rangle = \langle\phi|\hat A\psi\rangle$.

행렬 표현에서: $(\hat A^\dagger)_{mn} = A_{nm}^*$ — 즉 전치 후 복소켤레.

**에르미트 연산자** (자기수반): $\hat A = \hat A^\dagger$, 즉

$$\langle\phi|\hat A|\psi\rangle = \langle\psi|\hat A|\phi\rangle^* \qquad \forall\,|\phi\rangle, |\psi\rangle$$

### 2단계: 에르미트 → 실수 고유값 (증명)

**정리**: $\hat A = \hat A^\dagger$이면 모든 고유값은 실수다.

**증명**: $\hat A|a\rangle = a|a\rangle$ ($|a\rangle \ne 0$)라 하자.

$$\langle a|\hat A|a\rangle = a\langle a|a\rangle = a\|\,|a\rangle\,\|^2$$

에르미트성 적용:

$$\langle a|\hat A|a\rangle = \langle a|\hat A^\dagger|a\rangle = (\langle a|\hat A|a\rangle)^* = (a\,\|\,|a\rangle\,\|^2)^* = a^*\|\,|a\rangle\,\|^2$$

따라서:

$$a\,\|\,|a\rangle\,\|^2 = a^*\|\,|a\rangle\,\|^2$$

$\|\,|a\rangle\,\|^2 > 0$ ($|a\rangle \ne 0$)이므로:

$$\boxed{a = a^*} \qquad \Rightarrow \qquad a \in \mathbb{R}$$

$\square$

### 3단계: 다른 고유값 → 직교 고유벡터 (증명)

**정리**: $\hat A = \hat A^\dagger$이고 $\hat A|a\rangle = a|a\rangle$, $\hat A|b\rangle = b|b\rangle$ ($a \ne b$)이면 $\langle a|b\rangle = 0$.

**증명**:

**방법 1** (직접 계산):

$$\langle a|\hat A|b\rangle = b\langle a|b\rangle \quad \cdots (1)$$

에르미트성:

$$\langle a|\hat A|b\rangle = \langle a|\hat A^\dagger|b\rangle = (\langle b|\hat A|a\rangle)^* = (a\langle b|a\rangle)^* = a^*\langle a|b\rangle = a\langle a|b\rangle$$

($a$가 실수이므로 $a^* = a$.) 따라서:

$$b\langle a|b\rangle = a\langle a|b\rangle \quad \Rightarrow \quad (a-b)\langle a|b\rangle = 0$$

$a \ne b$이므로:

$$\boxed{\langle a|b\rangle = 0}$$

$\square$

**방법 2** (기하학적 해석): 에르미트 연산자의 두 다른 고유벡터는 힐베르트 공간에서 서로 **직교**한다. 이것은 대칭 행렬의 고유벡터가 직교하는 것의 양자역학적 일반화다.

### 4단계: 스펙트럼 정리 (이산 경우)

**정리 (스펙트럼 분해)**: 유한차원 힐베르트 공간(또는 적절한 조건의 무한차원)에서 에르미트 연산자 $\hat A$는 다음과 같이 스펙트럼 분해된다:

$$\hat A = \sum_n a_n |a_n\rangle\langle a_n|$$

여기서 $\{|a_n\rangle\}$은 정규직교 완전 기저, $\{a_n\}$은 대응 실수 고유값.

**증명 요약** (귀납법): $n=1$: 어떤 고유값 $a_1$, 고유벡터 $|a_1\rangle$이 존재. $|a_1\rangle$에 직교하는 부분공간에서 $\hat A$는 여전히 에르미트 (에르미트성이 직교 보수에서 상속됨). 귀납: 이 부분공간에서 같은 과정 반복. 유한차원에서는 이 과정이 유한 단계 후 완료.

**완전성 관계**:

$$\sum_n |a_n\rangle\langle a_n| = \mathbb{1}$$

이것이 **완전성 관계**이고, 임의의 상태 $|\psi\rangle$를 다음과 같이 전개하는 기반:

$$|\psi\rangle = \mathbb{1}|\psi\rangle = \sum_n |a_n\rangle\langle a_n|\psi\rangle = \sum_n c_n|a_n\rangle, \qquad c_n = \langle a_n|\psi\rangle$$

### 5단계: 연속 스펙트럼 (위치·운동량)

위치 연산자 $\hat x$는 연속 고유값을 가진다. 이 경우 합산이 적분으로 바뀐다:

$$\hat x = \int_{-\infty}^{\infty} x\,|x\rangle\langle x|\,dx$$

정규화 조건이 **디랙 델타**로 바뀐다:

$$\langle x'|x\rangle = \delta(x'-x)$$

완전성:

$$\int_{-\infty}^{\infty} |x\rangle\langle x|\,dx = \mathbb{1}$$

파동함수 $\psi(x) = \langle x|\psi\rangle$는 위치 기저에서의 "성분"이다.

운동량 연산자 $\hat p = -i\hbar\frac{\partial}{\partial x}$의 에르미트성 확인:

$$\langle\phi|\hat p|\psi\rangle = \int_{-\infty}^{\infty} \phi^*(x)\left(-i\hbar\frac{\partial}{\partial x}\right)\psi(x)\,dx$$

부분적분 ($|\phi\rangle, |\psi\rangle \in L^2$이면 경계 항 소멸):

$$= -i\hbar\left[\phi^*\psi\right]_{-\infty}^{\infty} + \int_{-\infty}^{\infty} \left(-i\hbar\frac{\partial\phi^*}{\partial x}\right)\psi\,dx = \int_{-\infty}^{\infty} \left(i\hbar\frac{\partial\phi}{\partial x}\right)^* \psi\,dx = \langle\hat p\phi|\psi\rangle$$

따라서 $\hat p = \hat p^\dagger$. $\square$

### 6단계: 측정값 = 고유값의 이유

측정 결과가 왜 반드시 고유값이어야 하는가?

보른 규칙: $|\psi\rangle = \sum_n c_n|a_n\rangle$에서 $a_n$을 얻을 확률 $P(a_n) = |c_n|^2 \ge 0$.

모든 결과의 확률 합:

$$\sum_n P(a_n) = \sum_n |c_n|^2 = \langle\psi|\left(\sum_n|a_n\rangle\langle a_n|\right)|\psi\rangle = \langle\psi|\mathbb{1}|\psi\rangle = 1$$

정규화가 자동 보장된다. 그리고 측정 후 상태는 $|a_n\rangle$으로 사영(붕괴, Ch3-02).

**기댓값**:

$$\langle\hat A\rangle = \langle\psi|\hat A|\psi\rangle = \sum_n a_n|c_n|^2 = \sum_n a_n P(a_n)$$

이것은 통계학적 기댓값의 양자역학적 공식이다. $a_n$이 실수이므로 $\langle\hat A\rangle \in \mathbb{R}$. $\square$

---

## 🧪 실험·관측 증거

**원자 스펙트럼**: 수소 원자 해밀토니안 $\hat H$의 고유값 $E_n = -13.6\,\text{eV}/n^2$. 이 이산 스펙트럼이 발머·라이먼·파셴 계열 선스펙트럼으로 직접 측정된다. **고유값 = 측정값**의 직접 검증.

**슈테른-게를라흐**: $\hat S_z$의 고유값 $\pm\hbar/2$가 자기장 속에서 정확히 두 점으로 분리. 이산 스펙트럼이 공간적으로 분리되어 직접 관측.

**조화진동자 (분자 진동)**: 이원자 분자 N₂의 진동 에너지 준위가 $E_n = (n+\frac{1}{2})\hbar\omega$로 이산화되어 있음을 적외선 흡수 스펙트럼으로 확인.

---

## 🔬 경계

**경계 1: 자기수반과 에르미트의 구별**

무한차원에서 연산자의 정의역이 중요하다. $\hat p = -i\hbar d/dx$를 $[0, L]$에서 정의할 때, 경계조건에 따라 에르미트이지만 자기수반이 아닐 수 있다. 예: 한쪽 벽($x=0$)만 있는 반직선에서 $\hat p$는 자기수반 연산자를 구성하기 어렵다. 폰 노이만의 결손 부분공간 이론이 이 미묘함을 다룬다.

**경계 2: 비정규 연산자와 POVM**

실제 측정은 항상 이상적인 사영 측정이 아니다. **POVM (Positive Operator-Valued Measure)**: 에르미트일 필요도 없는 연산자 집합 $\{E_m\}$이 $\sum_m E_m = \mathbb{1}$, $E_m \ge 0$를 만족하면 일반적인 양자 측정을 기술할 수 있다. 약한 측정, 근사 측정, 열린 계의 측정이 이 틀에서 기술된다.

**경계 3: 연속 스펙트럼의 수학적 섬세함**

위치 고유상태 $|x\rangle$은 엄밀히 $L^2(\mathbb{R})$ 안에 있지 않다 ($\delta(x'-x) \notin L^2$). 이것을 엄밀하게 다루려면 **리깅 힐베르트 공간(rigged Hilbert space, Gel'fand 삼중체)**의 틀이 필요하다. 물리에서는 이 섬세함을 디랙의 기호법으로 흡수하여 사용한다.

**경계 4: 측정의 반복 재현성**

고유상태로 사영된 후 같은 관측가능량을 다시 측정하면 같은 값이 나온다 (재현성). 그러나 다른 관측가능량을 측정하면 상태가 바뀐다 — "연속 측정의 순서"가 결과를 바꾸는 양자역학의 비교환성.

---

## 🧬 횡단 원리

**에르미트 연산자와 뇌터 정리**: 에르미트 연산자 $\hat G$가 유니터리 변환 $e^{i\theta\hat G}$의 생성자일 때, $[\hat G, \hat H] = 0$이면 $\hat G$는 보존량이다 (Ch4-03). 해밀토니안이 에르미트 → 실수 에너지 → 에너지 보존. 운동량 연산자 $\hat p$가 에르미트 → 실수 운동량 → 운동량 보존.

**스펙트럼과 군 표현**: 에르미트 연산자의 스펙트럼은 해당 대칭군의 표현과 연결된다. $\hat L^2, \hat L_z$의 고유값 $\hbar^2\ell(\ell+1), \hbar m$은 $SO(3)/SU(2)$ 대칭군의 표현 (Ch4-04).

**고전역학과의 대응**: 고전 역학의 위상공간 함수 $f(q,p)$가 양자에서 연산자 $\hat f(\hat q, \hat p)$로 승격된다 (정준 양자화). 에르미트 켤레 조건이 이 승격의 자연스러운 요건 — 고전 실수 함수 → 에르미트 연산자 (Ch4-02).

---

## 🪜 창발

**양자장론의 연산자 구조**: 양자장 $\hat\phi(x)$는 $x$-좌표에 파라미터화된 연산자 집합. 생성/소멸 연산자 $\hat a_k^\dagger, \hat a_k$ (비에르미트)로 에르미트 해밀토니안 $\hat H = \sum_k \hbar\omega_k \hat a_k^\dagger \hat a_k$가 구성된다. 이 구조가 L3 양자장론의 기반.

**응집물리의 그린함수**: 비평형 다체 이론에서 자기에너지(self-energy)는 비에르미트가 될 수 있어 준입자의 유한 수명(허수 고유값)을 기술한다. 에르미트 한계에서 무한 수명의 안정한 준입자가 창발.

**양자 정보의 밀도행렬 토모그래피**: 상태 재구성을 위해 에르미트 연산자의 완전 집합(완전 관측가능량 집합)을 측정해야 한다. $n$-큐비트에서 $4^n - 1$개의 독립 에르미트 연산자가 필요.

---

## 📐 예측·반증

**예측 1**: 에르미트 연산자 $\hat A$의 분산 $(\Delta A)^2 = \langle\hat A^2\rangle - \langle\hat A\rangle^2 \ge 0$. 이것은 에르미트성에서 자동으로 만족된다 ($\hat A^2$도 에르미트이고, $\langle\hat A^2\rangle = \sum_n a_n^2 P(a_n) \ge (\sum_n a_n P(a_n))^2 = \langle\hat A\rangle^2$, Jensen 부등식).

**예측 2**: $[\hat A, \hat B] = 0$이면 $\hat A$와 $\hat B$의 공통 고유기저가 존재하고 동시 측정이 가능하다. $[\hat H, \hat L^2] = [\hat H, \hat L_z] = 0$이 수소 원자에서 $(n, \ell, m)$ 양자수의 동시 측정을 허용.

**반증 시도**: 만약 에르미트가 아닌 연산자 $\hat A$($\hat A \ne \hat A^\dagger$)가 관측가능량이라면, 고유값이 복소수일 수 있다. 이것은 측정 결과가 복소수라는 것인데, **측정값은 항상 실수** — 이 사실이 에르미트성의 실험적 "반증 기준"이다. 비에르미트 해밀토니안($\mathcal{PT}$-대칭 양자역학)에서도 실수 스펙트럼이 나올 수 있지만 이는 특수한 경우이고, 일반 관측가능량은 에르미트.

---

## 🤔 다음 질문

에르미트 연산자와 스펙트럼 정리를 이해했다. 그런데 $\langle a|\psi\rangle$라는 내적을 계산하면 확률진폭이 된다고 했는데 — 브라-켓 표기의 수학적 구조는 정확히 어떻게 작동하는가? "브라"는 무엇이고, $\sum_n|n\rangle\langle n| = \mathbb{1}$이라는 완전성은 어디서 오는가?

**다음 문서 [04. 브라-켓과 내적](./04-bra-ket-inner-product.md)** 에서 디랙 표기의 수학적 구조를 완전히 해부한다.

---

🧩 **Principle** — 측정값이 실수라는 요건이 에르미트성을 강제하고, 에르미트성이 실수 고유값과 고유벡터의 정규직교 완전성(스펙트럼 정리)을 보장한다.

🔬 **Boundary** — 무한차원에서 에르미트와 자기수반이 구별되고, 실제 측정은 사영 측정이 아닌 POVM으로 기술되며, 연속 스펙트럼의 엄밀한 처리는 리깅 힐베르트 공간을 요구한다.

🪜 **Emergence** — 에르미트 연산자의 대수 구조가 뇌터의 보존량을 낳고, 양자장론의 생성/소멸 연산자로 승격되며, 응집물리에서 비에르미트 자기에너지가 준입자 수명을 기술한다.

---

### 실험 1 — 에르미트 연산자: 고유값과 직교성 수치 검증

```python
"""
실험 1: 에르미트 연산자의 실수 고유값과 고유벡터 직교성 검증
임의의 에르미트 행렬 생성 → 고유값·고유벡터 계산 → 직교성 확인
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy.linalg import eigh

np.random.seed(42)

def make_hermitian(n):
    """n×n 임의 에르미트 행렬"""
    A = np.random.randn(n, n) + 1j * np.random.randn(n, n)
    return (A + A.conj().T) / 2

def make_non_hermitian(n):
    """n×n 임의 비-에르미트 행렬"""
    return np.random.randn(n, n) + 1j * np.random.randn(n, n)

sizes = [2, 3, 4, 5, 6, 8, 10, 15, 20, 30, 50]
max_imag_hermitian   = []
max_imag_nonhermitian = []
max_offdiag_hermitian = []  # 고유벡터 직교성

for n in sizes:
    H = make_hermitian(n)
    NH = make_non_hermitian(n)
    
    # 에르미트 고유값
    eigvals_H, eigvecs_H = eigh(H)
    max_imag_hermitian.append(np.max(np.abs(eigvals_H.imag)))
    
    # 고유벡터 직교성: |⟨v_i|v_j⟩|, i≠j
    gram = eigvecs_H.conj().T @ eigvecs_H
    off_diag = gram - np.eye(n)
    max_offdiag_hermitian.append(np.max(np.abs(off_diag)))
    
    # 비-에르미트 고유값
    eigvals_NH = np.linalg.eigvals(NH)
    max_imag_nonhermitian.append(np.max(np.abs(eigvals_NH.imag)))

# ---- 구체적 예: 스핀-1 연산자 Sz ----
hbar = 1.0
Sz_spin1 = hbar * np.array([[1, 0, 0],
                              [0, 0, 0],
                              [0, 0, -1]], dtype=complex)

eigvals, eigvecs = eigh(Sz_spin1)

print("=== 스핀-1 Sz 연산자 ===")
print(f"에르미트: {np.allclose(Sz_spin1, Sz_spin1.conj().T)}")
print(f"고유값: {eigvals}")  # 기댓값: -1, 0, +1
print(f"고유값 허수부 최대: {np.max(np.abs(eigvals.imag)):.2e}  (→ 0)")
print("\n고유벡터 직교성 행렬 |⟨i|j⟩|:")
gram = eigvecs.conj().T @ eigvecs
print(np.round(np.abs(gram), 6))
print(f"\n오프-대각 최대: {np.max(np.abs(gram - np.eye(3))):.2e}  (→ 0)")

# 파울리 행렬 검증
sx = np.array([[0,1],[1,0]], dtype=complex)
sy = np.array([[0,-1j],[1j,0]], dtype=complex)
sz = np.array([[1,0],[0,-1]], dtype=complex)

print("\n=== 파울리 행렬 에르미트성 ===")
for name, S in [('σx', sx), ('σy', sy), ('σz', sz)]:
    is_hermitian = np.allclose(S, S.conj().T)
    evals = np.linalg.eigvalsh(S)
    print(f"{name}: 에르미트={is_hermitian}, 고유값={evals}")

# ---- 시각화 ----
fig, axes = plt.subplots(1, 3, figsize=(15, 5))
fig.suptitle("에르미트 연산자: 실수 고유값과 직교 고유벡터", fontsize=13, fontweight='bold')

ax = axes[0]
ax.semilogy(sizes, max_imag_hermitian, 'bo-', lw=2, label='에르미트 (허수부)')
ax.semilogy(sizes, max_imag_nonhermitian, 'rs-', lw=2, label='비-에르미트 (허수부)')
ax.set_xlabel('행렬 크기 n')
ax.set_ylabel('고유값 최대 허수부 |Im(λ)|')
ax.set_title('고유값의 실수성')
ax.legend()
ax.grid(alpha=0.3, which='both')
ax.set_ylim(1e-16, 1e2)

ax = axes[1]
ax.semilogy(sizes, max_offdiag_hermitian, 'go-', lw=2)
ax.set_xlabel('행렬 크기 n')
ax.set_ylabel('오프-대각 최대 |⟨i|j⟩|, i≠j')
ax.set_title('고유벡터 직교성 (수치 오차 수준)')
ax.grid(alpha=0.3, which='both')
ax.axhline(1e-14, color='gray', ls='--', lw=1, label='float64 정밀도')
ax.legend()

# 스핀-1 Sz 고유벡터 시각화
ax = axes[2]
labels = ['$m=-1$', '$m=0$', '$m=+1$']
colors = ['#e74c3c', '#3498db', '#2ecc71']
for i, (label, color) in enumerate(zip(labels, colors)):
    ax.bar(np.arange(3) + i*0.28, np.abs(eigvecs[:, i])**2,
           width=0.25, label=f'$|{label}\\rangle$', color=color, alpha=0.8)
ax.set_xticks([0.28, 1.28, 2.28])
ax.set_xticklabels(['성분1', '성분2', '성분3'])
ax.set_ylabel('$|c_k|^2$')
ax.set_title('스핀-1 $\\hat{S}_z$ 고유벡터\n(각 고유상태는 단일 성분)')
ax.legend(fontsize=9)
ax.grid(axis='y', alpha=0.3)

plt.tight_layout()
plt.savefig('ch2_03_hermitian_eigenvalues.png', dpi=150, bbox_inches='tight')
plt.show()
```

### 실험 2 — 스펙트럼 분해: 임의 상태의 기저 전개와 확률

```python
"""
실험 2: 스펙트럼 분해 — 임의 상태를 에르미트 연산자의 고유기저로 전개
완전성 관계 ∑|n⟩⟨n| = 1 검증
측정 확률 P(a_n) = |⟨a_n|ψ⟩|² 및 기댓값 ⟨A⟩ 계산
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy.linalg import eigh

np.random.seed(7)

# ---- 임의 에르미트 연산자 생성 (5차원) ----
n = 5
A_raw = np.random.randn(n, n) + 1j * np.random.randn(n, n)
A = (A_raw + A_raw.conj().T) / 2

# 스펙트럼 분해
eigvals, eigvecs = eigh(A)  # eigvecs[:,k]가 k번째 고유벡터

print("=== 스펙트럼 분해 ===")
print(f"고유값: {np.round(eigvals, 4)}")
print(f"고유값 허수부 최대: {max(abs(eigvals.imag)):.2e}")

# 완전성 관계 검증: ∑|aₙ⟩⟨aₙ| = I
completeness = sum(np.outer(eigvecs[:,k], eigvecs[:,k].conj()) for k in range(n))
print(f"\n완전성 관계 최대 오차: {np.max(np.abs(completeness - np.eye(n))):.2e}")

# 스펙트럼 분해 재구성: A = ∑ aₙ |aₙ⟩⟨aₙ|
A_reconstructed = sum(eigvals[k] * np.outer(eigvecs[:,k], eigvecs[:,k].conj()) for k in range(n))
print(f"스펙트럼 분해 재구성 오차: {np.max(np.abs(A - A_reconstructed)):.2e}")

# ---- 임의 상태 ψ 생성 및 전개 ----
psi_raw = np.random.randn(n) + 1j * np.random.randn(n)
psi = psi_raw / np.linalg.norm(psi_raw)  # 정규화

# 전개 계수 cₙ = ⟨aₙ|ψ⟩
coeffs = eigvecs.conj().T @ psi  # c[k] = ⟨a_k|ψ⟩

# 확률 P(aₙ) = |cₙ|²
probs = np.abs(coeffs)**2

print(f"\n=== 상태 |ψ⟩의 스펙트럼 전개 ===")
print(f"정규화 확인: ⟨ψ|ψ⟩ = {np.vdot(psi, psi).real:.8f}")
print(f"확률 합: ∑P(aₙ) = {probs.sum():.8f}  (→ 1)")
print(f"\n고유값   확률     :")
for k in range(n):
    print(f"  a_{k+1}={eigvals[k]:+.4f}  P={probs[k]:.6f}")

# 기댓값 두 가지 방법
Evalue_direct  = np.vdot(psi, A @ psi).real          # ⟨ψ|A|ψ⟩
Evalue_spectral = np.sum(eigvals * probs)             # ∑ aₙ P(aₙ)
print(f"\n기댓값 ⟨A⟩:")
print(f"  직접 계산 ⟨ψ|A|ψ⟩ = {Evalue_direct:.8f}")
print(f"  스펙트럼  ∑aₙP(aₙ) = {Evalue_spectral:.8f}")
print(f"  일치도: {abs(Evalue_direct - Evalue_spectral):.2e}")

# 분산 (ΔA)² = ⟨A²⟩ - ⟨A⟩²
A2 = A @ A
var_direct  = np.vdot(psi, A2 @ psi).real - Evalue_direct**2
var_spectral = np.sum(eigvals**2 * probs) - Evalue_spectral**2
print(f"\n분산 (ΔA)²:")
print(f"  직접 계산 = {var_direct:.8f}  (≥0: {var_direct >= -1e-10})")
print(f"  스펙트럼  = {var_spectral:.8f}")

# ---- 시각화 ----
fig, axes = plt.subplots(1, 2, figsize=(12, 5))
fig.suptitle("스펙트럼 분해: 측정 확률과 기댓값", fontsize=13, fontweight='bold')

ax = axes[0]
bars = ax.bar(range(n), probs, color='steelblue', alpha=0.8, edgecolor='navy')
ax.axhline(1/n, color='gray', ls='--', lw=1, alpha=0.7, label=f'균일 (1/n={1/n:.2f})')
ax.set_xlabel('고유상태 index n')
ax.set_ylabel('측정 확률 P(aₙ)')
ax.set_title(f'측정 확률 분포\n∑P(aₙ) = {probs.sum():.6f}')
ax.set_xticks(range(n))
ax.set_xticklabels([f'$a_{k+1}$\n({eigvals[k]:+.2f})' for k in range(n)], fontsize=9)
ax.legend()
ax.grid(axis='y', alpha=0.3)
# 기댓값 표시
ax.axvline(Evalue_spectral, color='red', ls=':', lw=2, label=f'⟨A⟩={Evalue_spectral:.3f}')
for bar, p in zip(bars, probs):
    ax.text(bar.get_x() + bar.get_width()/2, p + 0.005, f'{p:.3f}', ha='center', fontsize=9)

# 완전성 관계 히트맵
ax = axes[1]
im = ax.imshow(np.abs(completeness), cmap='Blues')
ax.set_title('완전성 관계 |∑|aₙ⟩⟨aₙ| - I|\n(대각=1, 오프대각≈0)')
ax.set_xlabel('열 index')
ax.set_ylabel('행 index')
plt.colorbar(im, ax=ax)
for i in range(n):
    for j in range(n):
        val = abs(completeness[i,j])
        ax.text(j, i, f'{val:.2f}', ha='center', va='center', fontsize=8,
                color='white' if val > 0.6 else 'black')

plt.tight_layout()
plt.savefig('ch2_03_spectral_decomposition.png', dpi=150, bbox_inches='tight')
plt.show()
```

---

## 📝 연습문제

---

**문제 1 (기초)** — 파울리 행렬의 에르미트성과 고유값

파울리 행렬 $\sigma_x = \begin{pmatrix}0&1\\1&0\end{pmatrix}$, $\sigma_y = \begin{pmatrix}0&-i\\i&0\end{pmatrix}$, $\sigma_z = \begin{pmatrix}1&0\\0&-1\end{pmatrix}$에 대해: (a) 각각이 에르미트임을 직접 보여라. (b) 각각의 고유값과 정규화된 고유벡터를 직접 계산하라. (c) $\sigma_x$와 $\sigma_y$의 고유벡터가 서로 직교함을 내적으로 확인하라.

<details>
<summary>해설 펼치기</summary>

(a) $\sigma_x^\dagger = (\sigma_x^T)^* = \sigma_x^T = \sigma_x$ (실수 대칭). $\sigma_y^\dagger = (\sigma_y^T)^* = \begin{pmatrix}0&-i\\i&0\end{pmatrix}^* = \begin{pmatrix}0&i\\-i&0\end{pmatrix}$... 잠깐. $\sigma_y = \begin{pmatrix}0&-i\\i&0\end{pmatrix}$이므로 $\sigma_y^T = \begin{pmatrix}0&i\\-i&0\end{pmatrix}$, $(\sigma_y^T)^* = \begin{pmatrix}0&-i\\i&0\end{pmatrix} = \sigma_y$. ✓ $\sigma_z$는 실수 대각 → 에르미트.

(b) $\sigma_x$ 특성방정식: $\lambda^2 - 1 = 0$, $\lambda = \pm 1$.
- $\lambda=+1$: $(0-1)x_2 = -x_1 \Rightarrow x_1 = x_2$. 정규화: $|+x\rangle = \frac{1}{\sqrt 2}(1,1)^T$.
- $\lambda=-1$: $x_1 = -x_2$. $|-x\rangle = \frac{1}{\sqrt 2}(1,-1)^T$.

$\sigma_y$ 특성방정식: $\lambda^2-1=0$, $\lambda=\pm 1$.
- $\lambda=+1$: $-ix_2 = -x_1 \Rightarrow x_1 = ix_2$. $|+y\rangle = \frac{1}{\sqrt 2}(1,i)^T$ (또는 $(i,1)^T$까지 위상 자유).
- $\lambda=-1$: $|{-y}\rangle = \frac{1}{\sqrt 2}(1,-i)^T$.

$\sigma_z$: 대각행렬, 고유값 $\pm 1$, 고유벡터 $(1,0)^T$와 $(0,1)^T$.

(c) $\sigma_x$의 $|+x\rangle$과 $\sigma_y$의 $|+y\rangle$의 내적: $\langle+x|+y\rangle = \frac{1}{\sqrt 2}(1,1)^* \cdot \frac{1}{\sqrt 2}(1,i)^T = \frac{1}{2}(1\cdot 1 + 1\cdot i) = \frac{1+i}{2}$, $|\langle+x|+y\rangle|^2 = \frac{1}{2} \ne 0$. **서로 다른 연산자의 고유벡터는 직교할 필요가 없다** — 같은 연산자의 다른 고유값의 고유벡터만 직교한다. $\langle+x|-x\rangle = \frac{1}{2}(1\cdot 1 + 1\cdot(-1)) = 0$. ✓
</details>

---

**문제 2 (심화)** — 에르미트 연산자의 함수

에르미트 연산자 $\hat A$가 스펙트럼 분해 $\hat A = \sum_n a_n|a_n\rangle\langle a_n|$을 가질 때, (a) $f(\hat A) = \sum_n f(a_n)|a_n\rangle\langle a_n|$으로 정의함이 자연스러운 이유를 서술하라. (b) $e^{i\hat A}$이 유니터리임을 ($e^{i\hat A}(e^{i\hat A})^\dagger = \mathbb{1}$) 스펙트럼 분해를 써서 증명하라. (c) 스핀-½에서 $e^{i\theta\sigma_z/2} = \cos(\theta/2)\mathbb{1} + i\sin(\theta/2)\sigma_z$임을 유도하라 (오일러 공식의 행렬 버전).

<details>
<summary>해설 펼치기</summary>

(a) 고유기저에서 $\hat A$는 대각 — $\hat A|a_n\rangle = a_n|a_n\rangle$. 함수 $f$를 "각 고유값에 $f$를 적용"으로 정의하면 $f(\hat A)|a_n\rangle = f(a_n)|a_n\rangle$. 이는 다항식 $f$에 대해 $f(\hat A) = \sum_k c_k\hat A^k$와 일치하고, 테일러 급수로 확장 가능.

(b) $(e^{i\hat A})^\dagger = e^{-i\hat A^\dagger} = e^{-i\hat A}$ (에르미트이므로 $\hat A^\dagger = \hat A$).

$e^{i\hat A}e^{-i\hat A} = \sum_n e^{ia_n}|a_n\rangle\langle a_n| \cdot \sum_m e^{-ia_m}|a_m\rangle\langle a_m|$
$= \sum_{n,m} e^{i(a_n-a_m)}\delta_{nm}|a_n\rangle\langle a_m| = \sum_n |a_n\rangle\langle a_n| = \mathbb{1}$. ✓

(c) $\sigma_z$의 스펙트럼: $a_1=+1, |a_1\rangle=(1,0)^T$; $a_2=-1, |a_2\rangle=(0,1)^T$.

$e^{i\theta\sigma_z/2} = e^{i\theta/2}|{+z}\rangle\langle{+z}| + e^{-i\theta/2}|{-z}\rangle\langle{-z}|$

$= e^{i\theta/2}\begin{pmatrix}1&0\\0&0\end{pmatrix} + e^{-i\theta/2}\begin{pmatrix}0&0\\0&1\end{pmatrix} = \begin{pmatrix}e^{i\theta/2}&0\\0&e^{-i\theta/2}\end{pmatrix}$

$= \cos(\theta/2)\mathbb{1} + i\sin(\theta/2)\sigma_z$. $\square$

이것이 스핀-½의 회전 연산자. $\theta=2\pi$에서 $-\mathbb{1}$ (부호 반전, $4\pi$에서 복귀) — 스피너의 특성.
</details>

---

**문제 3 (논문 비평)** — POVM과 이상적 측정의 한계

실제 실험에서 사영 측정(PVM)은 이상화다. (a) POVM의 정의 $\{E_m\}$: $E_m \ge 0$ (양반정치), $\sum_m E_m = \mathbb{1}$. 사영 측정과 다른 점을 두 가지 서술하라. (b) "비동일 기저의 두 비직교 상태 구별" 문제에서 왜 PVM으로는 완벽한 구별이 불가능하고 POVM으로는 일부 경우에 확실한 구별이 가능한지 설명하라 (Ivanovic-Dieks-Peres 최적 POVM). (c) Wiseman & Milburn, *Quantum Measurement and Control* (Cambridge, 2009)의 논의를 바탕으로, 연속 측정(continuous measurement)이 Kraus 연산자와 어떻게 연결되는지 개략적으로 서술하라.

<details>
<summary>해설 펼치기</summary>

(a) PVM과 POVM의 차이: ① PVM의 원소 $\hat P_m$은 $\hat P_m^2 = \hat P_m$ (사영자)이지만, POVM의 $E_m$은 이 조건이 없다. ② PVM의 원소는 서로 직교하는 부분공간으로 힐베르트 공간을 분해하지만, POVM은 원소 수가 힐베르트 공간 차원보다 많을 수 있다 (overcomplete). 이로 인해 POVM은 더 "미세한" 정보를 추출할 수 있다.

(b) 비직교 상태 $|\psi_1\rangle, |\psi_2\rangle$ ($\langle\psi_1|\psi_2\rangle = c \ne 0$): PVM으로는 "절대로 틀리지 않는 구별"이 불가능 — 어떤 사영 기저를 택해도 두 상태가 같은 결과를 줄 확률이 있다. 그러나 POVM으로는 세 번째 원소 $E_? = \mathbb{1} - E_1 - E_2$를 추가하여 "?" 결과를 허용하면, $E_1$이 나왔을 때는 반드시 $|\psi_1\rangle$, $E_2$가 나왔을 때는 반드시 $|\psi_2\rangle$임을 보장하는 측정이 가능하다 (Ivanovic-Dieks-Peres). 성공 확률은 $1-|\langle\psi_1|\psi_2\rangle|$에 비례.

(c) 연속 측정은 계가 측정 장치와 지속적으로 약하게 상호작용하는 상황. 짧은 시간 $dt$ 동안의 상태 변화는 Kraus 연산자 $\{K_m\}$ ($\sum_m K_m^\dagger K_m = \mathbb{1}$)으로 기술된다. 결과 $m$을 관측했을 때 $|\psi\rangle \to K_m|\psi\rangle/\|K_m|\psi\rangle\|$. 확률적 슈뢰딩거 방정식(stochastic Schrödinger equation)은 이 과정의 연속 극한이며, 앙상블 평균이 Lindblad 마스터 방정식으로 귀결된다.
</details>

---

<div align="center">

[◀ 이전: 중첩의 진짜 의미](./02-meaning-of-superposition.md) · [🏠 README](../README.md) · [다음: 브라-켓과 내적 ▶](./04-bra-ket-inner-product.md)

</div>

# ⚛️ 4. 브라-켓과 내적

디랙의 브라-켓 표기는 단순한 기호 약정이 아니다 — 힐베르트 공간과 그 쌍대 공간의 구조를 하나의 표기법으로 인코딩하여, **표기 자체가 계산**이 되도록 설계된 언어다. 이 문서는 브라 $\langle\phi|$의 수학적 정체(리즈 표현 정리), 내적 $\langle\phi|\psi\rangle$의 확률진폭으로서의 역할, 완전성 관계 $\sum_n|n\rangle\langle n|=\mathbb{1}$의 유도, 그리고 임의 상태의 기저 전개가 이 틀에서 어떻게 자연스럽게 작동하는지를 제1원리에서 보인다.

---

## 🎯 핵심 질문

> **브라 $\langle\phi|$는 무엇이고, 내적 $\langle\phi|\psi\rangle$이 어떻게 확률진폭이 되는가 — 그리고 완전성 $\sum_n|n\rangle\langle n|=\mathbb{1}$은 어디서 오는가?**

세 질문으로 분해한다:

1. 켓 $|\psi\rangle \in \mathcal{H}$에 대응하는 브라 $\langle\psi| \in \mathcal{H}^*$는 정확히 무엇인가?
2. $\langle\phi|\psi\rangle$가 확률진폭이고 $|\langle\phi|\psi\rangle|^2$이 확률인 이유는?
3. 완전성 관계를 삽입하면 왜 자동으로 기저 전개와 확률진폭이 나오는가?

---

## 🌍 어디서 나타나나

- **파동함수 계산**: $\langle x|\psi\rangle = \psi(x)$ — 위치 기저에서의 확률진폭. $\int|\psi(x)|^2 dx = \langle\psi|\psi\rangle = 1$.
- **전이 진폭**: 원자가 상태 $|i\rangle$에서 $|f\rangle$로 전이할 확률진폭 $\langle f|e^{-i\hat H t/\hbar}|i\rangle$이 스펙트럼, 수명, 선폭을 결정한다.
- **행렬 원소**: $\langle m|\hat A|n\rangle = A_{mn}$ — 연산자의 기저 표현. 모든 수치 계산의 기반.
- **투사 연산자**: $|n\rangle\langle n|$이 $|n\rangle$ 방향으로의 투사 — 측정 후 붕괴의 수학적 기술.
- **전파자(Propagator)**: $K(x',t';x,t) = \langle x'|e^{-i\hat H(t'-t)/\hbar}|x\rangle$ — 경로적분의 언어 (Ch6-05).
- **산란 행렬**: $\langle f|S|i\rangle$ — 입자 충돌에서의 전이 확률진폭 (양자장론).

---

## 🔍 직관의 함정

**함정 1: "브라는 그냥 켓의 켤레 복소수다"**

브라 $\langle\psi|$는 단순히 $|\psi\rangle$의 성분들을 켤레 복소수로 바꾼 행벡터가 아니라, 힐베르트 공간의 **쌍대 공간** $\mathcal{H}^*$의 원소다. $\mathcal{H}^*$는 $\mathcal{H} \to \mathbb{C}$인 선형 범함수들의 공간. 리즈(Riesz) 표현 정리가 $\mathcal{H}$와 $\mathcal{H}^*$를 (반선형) 동형으로 연결한다.

**함정 2: "$\langle\phi|\psi\rangle$는 항상 실수다"**

$\langle\phi|\psi\rangle \in \mathbb{C}$ — 일반적으로 복소수다. $\langle\psi|\phi\rangle = \langle\phi|\psi\rangle^*$ (켤레 대칭). 확률은 $|\langle\phi|\psi\rangle|^2 \in \mathbb{R}$이지만, **진폭** 자체는 복소수이고 그 위상이 간섭을 결정한다. "진폭의 복소수성"을 버리면 간섭 현상을 기술할 수 없다.

**함정 3: "완전성은 자명하다"**

$\sum_n|n\rangle\langle n| = \mathbb{1}$은 **임의** 기저에 대해 성립하는 것이 아니라, **정규직교 완전** 기저에 대해서만 성립한다. 기저가 완전하지 않으면 이 식은 $\mathbb{1}$보다 작은 투사 연산자가 된다.

**함정 4: "행렬 원소 $A_{mn} = \langle m|\hat A|n\rangle$에서 순서가 무관하다"**

$\langle m|\hat A|n\rangle \ne \langle n|\hat A|m\rangle$ 일반적으로. $A_{mn} = (A_{nm})^*$는 **에르미트** 연산자의 경우에만 성립. 비에르미트 연산자에서는 $A_{mn} \ne A_{nm}^*$.

---

## ⚙️ 제1원리 유도

### 1단계: 쌍대 공간과 리즈 표현 정리

힐베르트 공간 $\mathcal{H}$의 **쌍대 공간** $\mathcal{H}^*$는 연속 선형 범함수 $f: \mathcal{H} \to \mathbb{C}$들의 공간이다.

**리즈 표현 정리**: 완비 내적공간(힐베르트 공간) $\mathcal{H}$의 모든 연속 선형 범함수 $f \in \mathcal{H}^*$에 대해, 유일한 $|\phi\rangle \in \mathcal{H}$가 존재하여

$$f(|\psi\rangle) = \langle\phi|\psi\rangle \qquad \forall\,|\psi\rangle \in \mathcal{H}$$

이 대응이 **반선형** 동형 $\mathcal{H} \cong \mathcal{H}^*$ (켤레-선형: $|\phi\rangle \mapsto \langle\phi|$, $|\alpha\phi\rangle \mapsto \langle\phi|\alpha^* = \alpha^*\langle\phi|$).

**디랙의 정의**: $|\phi\rangle \in \mathcal{H}$에 대응하는 브라를 $\langle\phi| \in \mathcal{H}^*$라 정의하면:

$$\langle\phi|: |\psi\rangle \mapsto \langle\phi|\psi\rangle$$

브라켓(bracket) = 브라(bra) + 켓(ket): $\langle\phi| \cdot |\psi\rangle = \langle\phi|\psi\rangle$.

### 2단계: 내적의 성질 재정리

디랙 표기에서 내적의 성질:

| 성질 | 브라-켓 표기 | 비고 |
|------|-------------|------|
| 반선형성 (첫 번째 인자) | $\langle\alpha\phi+\beta\chi|\psi\rangle = \alpha^*\langle\phi|\psi\rangle + \beta^*\langle\chi|\psi\rangle$ | 브라는 반선형 |
| 선형성 (두 번째 인자) | $\langle\phi|\alpha\psi_1+\beta\psi_2\rangle = \alpha\langle\phi|\psi_1\rangle + \beta\langle\phi|\psi_2\rangle$ | 켓은 선형 |
| 켤레 대칭 | $\langle\phi|\psi\rangle = \langle\psi|\phi\rangle^*$ | — |
| 양정치 | $\langle\psi|\psi\rangle \ge 0$, 등호는 $|\psi\rangle=0$일 때 | 확률의 정의 |

내적으로 노름 정의: $\|\,|\psi\rangle\,\| = \sqrt{\langle\psi|\psi\rangle}$.

### 3단계: 확률진폭의 정의와 보른 규칙으로의 연결

상태 $|\psi\rangle$에서 $\hat A$를 측정하여 고유값 $a_n$을 얻을 **확률진폭**:

$$\mathcal{A}(a_n) = \langle a_n|\psi\rangle$$

이것이 복소수임에 유의. 보른 규칙:

$$P(a_n) = |\mathcal{A}(a_n)|^2 = |\langle a_n|\psi\rangle|^2$$

왜 $|\langle a_n|\psi\rangle|^2$인가 (Ch3-01에서 상세히): 간략히 말하면 이 양이

1. 비음수: $|\langle a_n|\psi\rangle|^2 \ge 0$ ✓
2. 정규화가 가능: $\sum_n|\langle a_n|\psi\rangle|^2 = 1$ (완전성에서, 아래 유도) ✓  
3. 기저 변환에 불변: $\hat U$를 유니터리 변환이라 하면 $|\langle a_n|\hat U^\dagger \hat U|\psi\rangle|^2 = |\langle a_n|\psi\rangle|^2$ ✓
4. 선형성과 간섭: $|\langle a|(\alpha|\psi_1\rangle+\beta|\psi_2\rangle)|^2 = |\alpha\langle a|\psi_1\rangle+\beta\langle a|\psi_2\rangle|^2$ — 진폭 중첩 ✓

### 4단계: 투사 연산자와 완전성 관계

**정의**: 정규화된 상태 $|n\rangle$에 대한 **투사 연산자**:

$$\hat P_n = |n\rangle\langle n|$$

작용: 임의의 $|\psi\rangle$에 대해

$$\hat P_n|\psi\rangle = |n\rangle\langle n|\psi\rangle = c_n|n\rangle$$

즉 $\hat P_n$은 $|\psi\rangle$에서 $|n\rangle$ 방향 성분을 추출한다.

투사 연산자의 성질:

$$\hat P_n^2 = |n\rangle\langle n|n\rangle\langle n| = |n\rangle\langle n| = \hat P_n \qquad \text{(멱등성)}$$

$$\hat P_n^\dagger = (|n\rangle\langle n|)^\dagger = |n\rangle\langle n| = \hat P_n \qquad \text{(에르미트)}$$

$$\hat P_n\hat P_m = |n\rangle\langle n|m\rangle\langle m| = \delta_{nm}\hat P_n \qquad \text{(직교성)}$$

**완전성 관계 유도**:

$\{|n\rangle\}$이 정규직교 완전 기저라면, 임의의 $|\psi\rangle$를 전개할 수 있다:

$$|\psi\rangle = \sum_n c_n|n\rangle, \qquad c_n = \langle n|\psi\rangle$$

이를 다시 쓰면:

$$|\psi\rangle = \sum_n \langle n|\psi\rangle|n\rangle = \sum_n |n\rangle\langle n|\psi\rangle = \left(\sum_n |n\rangle\langle n|\right)|\psi\rangle$$

모든 $|\psi\rangle$에 대해 이 등식이 성립하므로:

$$\boxed{\sum_n |n\rangle\langle n| = \mathbb{1}}$$

$\square$

역으로, $\sum_n|n\rangle\langle n| = \mathbb{1}$이 성립하면 $\{|n\rangle\}$은 완전 정규직교 기저다. **완전성 관계는 기저의 완전성의 표현이다.**

### 5단계: 완전성 삽입 — 계산의 엔진

완전성 관계를 임의의 수식에 삽입하면 자동으로 기저 전개가 일어난다. 이것이 브라-켓 표기의 핵심 계산 도구다.

**예 1**: 연산자의 행렬 원소

$$\hat A = \mathbb{1}\hat A\mathbb{1} = \left(\sum_m|m\rangle\langle m|\right)\hat A\left(\sum_n|n\rangle\langle n|\right) = \sum_{m,n}|m\rangle\underbrace{\langle m|\hat A|n\rangle}_{A_{mn}}\langle n|$$

$A_{mn} = \langle m|\hat A|n\rangle$이 연산자의 **행렬 표현**.

**예 2**: 기저 변환 (표현 바꾸기)

위치 기저 $\{|x\rangle\}$에서 운동량 기저 $\{|p\rangle\}$로:

$$\langle p|\psi\rangle = \langle p|\mathbb{1}|\psi\rangle = \int_{-\infty}^{\infty} \langle p|x\rangle\langle x|\psi\rangle\,dx = \int_{-\infty}^{\infty} \langle p|x\rangle\psi(x)\,dx$$

$\langle p|x\rangle = \frac{1}{\sqrt{2\pi\hbar}}e^{-ipx/\hbar}$ (다음 절에서 유도)이므로:

$$\phi(p) = \langle p|\psi\rangle = \frac{1}{\sqrt{2\pi\hbar}}\int_{-\infty}^{\infty} e^{-ipx/\hbar}\psi(x)\,dx$$

이것이 정확히 **푸리에 변환**이다. 완전성 삽입이 자동으로 푸리에 변환을 준다. $\square$

**예 3**: 확률 보존

$$\langle\psi|\psi\rangle = \langle\psi|\mathbb{1}|\psi\rangle = \sum_n \langle\psi|n\rangle\langle n|\psi\rangle = \sum_n |\langle n|\psi\rangle|^2 = \sum_n P(a_n) = 1$$

$\square$

### 6단계: 위치-운동량 기저 전환의 구체 유도

$[\hat x, \hat p] = i\hbar$ (Ch4-02)에서 $\hat p$의 위치 기저 표현을 구하자.

$\hat p|p\rangle = p|p\rangle$에서 위치 기저 원소 $|x\rangle$에 작용:

$$\langle x|\hat p|\psi\rangle = \int dp\,\langle x|\hat p|p\rangle\langle p|\psi\rangle = \int dp\,p\langle x|p\rangle\phi(p)$$

한편 $\langle x|p\rangle$를 결정하기 위해 교환자 관계를 사용:

$$\langle x|[\hat x,\hat p]|\psi\rangle = i\hbar\langle x|\psi\rangle = i\hbar\psi(x)$$

좌변: $\langle x|\hat x\hat p|\psi\rangle - \langle x|\hat p\hat x|\psi\rangle = x\langle x|\hat p|\psi\rangle - \langle x|\hat p(x|\psi\rangle)$

이 등식이 $\langle x|\hat p|\psi\rangle = -i\hbar\frac{\partial}{\partial x}\psi(x)$를 강제한다.

따라서 $\langle x|p\rangle = \frac{1}{\sqrt{2\pi\hbar}}e^{ipx/\hbar}$ — 운동량 고유함수가 평면파 $e^{ipx/\hbar}$임이 교환자에서 유도된다. $\square$

---

## 🧪 실험·관측 증거

**중성자 간섭계**: $\langle\text{detector}|\hat U_{\text{path A}} + \hat U_{\text{path B}}|\text{source}\rangle$의 제곱이 검출 확률. 두 경로의 진폭을 직접 더하는 이 계산이 정확한 간섭 패턴을 예측 — 실험과 1% 이내 일치.

**NMR(핵자기공명)**: 두 스핀 상태의 전이 확률이 $|\langle\downarrow|\hat H_{RF}|\uparrow\rangle|^2 \propto \sin^2(\Omega t/2)$ (라비 진동). 이 행렬 원소가 MRI 이미징의 신호 강도를 결정.

**레이저 물리의 전이율**: 아인슈타인 A 계수 $A_{21} \propto |\langle 1|\hat d|2\rangle|^2$ — 전기쌍극자 행렬 원소의 제곱. 원자 수명의 예측이 실험과 부합.

---

## 🔬 경계

**경계 1: 연속 기저에서의 델타 정규화**

$\langle x|x'\rangle = \delta(x-x')$는 $L^2(\mathbb{R})$의 내적이 아니다 ($|x\rangle \notin L^2$). 이를 엄밀히 다루려면 Gel'fand 삼중체 $\Phi \subset L^2 \subset \Phi^*$ (리깅 힐베르트 공간)가 필요. 물리에서는 "유한 박스 정규화"로 이산화하거나 파속으로 근사하여 사용한다.

**경계 2: 비정규직교 기저**

쌍직교 기저(biorthogonal basis): $\hat A$가 비-에르미트일 때 우고유벡터 $|R_n\rangle$과 좌고유벡터 $\langle L_n|$이 $\langle L_m|R_n\rangle = \delta_{mn}$를 만족하고, 완전성은 $\sum_n|R_n\rangle\langle L_n| = \mathbb{1}$. 열린 양자계, $\mathcal{PT}$-대칭 해밀토니안에서 나타난다.

**경계 3: 테크니컬 도메인 이슈**

$\hat x$와 $\hat p$의 도메인: $L^2(\mathbb{R})$에서 $\hat p = -i\hbar d/dx$는 모든 $L^2$ 함수에 정의되지 않는다 (미분가능하지 않은 함수 존재). 스톤-폰 노이만 정리는 교환자 $[\hat x, \hat p] = i\hbar$의 표현이 (기술적 조건 하에) 본질적으로 유일함을 보장한다 — 이것이 양자역학의 정준 양자화의 수학적 기반.

---

## 🧬 횡단 원리

**선형대수의 완전한 언어**: 브라-켓 표기는 추상 선형대수(내적 공간, 선형 변환, 기저 전환)를 물리적 직관과 직접 연결하는 언어. 완전성 삽입 $\mathbb{1} = \sum_n|n\rangle\langle n|$은 행렬 대수의 항등원 삽입에 해당하며, 이것이 모든 계산의 기본 도구가 된다.

**푸리에 변환의 재해석**: 위치-운동량 완전성 삽입이 푸리에 변환을 유도하는 것은 우연이 아니다. 힐베르트 공간에서 기저 전환 = 유니터리 변환 = (연속 경우) 적분 변환. L1 파동역학에서의 푸리에가 양자역학에서 기저 변환으로 재해석된다.

**정보 이론**: $P(a_n) = |\langle a_n|\psi\rangle|^2$의 섀넌 엔트로피 $H = -\sum_n P(a_n)\log P(a_n)$이 "측정 불확실성"의 정보 이론적 척도. 폰 노이만 엔트로피 $S = -\text{Tr}[\hat\rho\log\hat\rho]$가 이의 양자 버전.

---

## 🪜 창발

**경로적분**: 전파자 $K(x',t';x,t) = \langle x'|e^{-i\hat Ht/\hbar}|x\rangle$에 무한히 많은 완전성을 삽입하면

$$K = \int\cdots\int dx_1\cdots dx_{N-1}\,\langle x'|x_{N-1}\rangle\langle x_{N-1}|\cdots|x_1\rangle\langle x_1|x\rangle$$

이것이 경로적분 $\int\mathcal{D}x\,e^{iS[x]/\hbar}$의 기원 (Ch6-05).

**양자장론의 상관함수**: $\langle\Omega|T\{\hat\phi(x_1)\cdots\hat\phi(x_n)\}|\Omega\rangle$ — 진공 기댓값과 시간 순서 곱. 브라-켓 표기의 직접 확장.

**양자 정보의 충실도**: 두 상태 $|\psi\rangle, |\phi\rangle$의 충실도 $F = |\langle\phi|\psi\rangle|^2$. 양자 오류 정정에서 정보 보존의 척도.

---

## 📐 예측·반증

**예측 1**: 임의의 정규화된 상태 $|\psi\rangle$와 정규직교 완전 기저 $\{|n\rangle\}$에 대해 $\sum_n |\langle n|\psi\rangle|^2 = 1$. 이것은 모든 양자 측정의 확률 보존이고, 위반은 양자역학의 붕괴를 뜻한다 — 지금까지 실험적으로 위반이 관측된 적 없다.

**예측 2**: 전기쌍극자 전이에서 특정 선택 규칙 ($\Delta\ell = \pm 1$, $\Delta m = 0, \pm 1$)이 행렬 원소 $\langle n',\ell',m'|\hat d|n,\ell,m\rangle$의 대칭 논리에서 자동으로 나온다. 이 선택 규칙이 위반되는 전이선은 수소 스펙트럼에 나타나지 않는다 — 검증된 예측.

**예측 3**: 코시-슈바르츠 부등식 $|\langle\phi|\psi\rangle|^2 \le \langle\phi|\phi\rangle\langle\psi|\psi\rangle$. 등호 $|\langle\phi|\psi\rangle| = 1$ (정규화된 경우)은 $|\phi\rangle = e^{i\theta}|\psi\rangle$일 때만, 즉 같은 물리적 상태일 때만. 이것이 불확정성 원리의 수학적 뿌리 (Ch4-01).

---

## 🤔 다음 질문

브라-켓 표기와 내적의 구조를 완전히 이해했다. 이제 실험으로 눈을 돌린다 — 이 수학적 구조가 거시적 대상(SQUID, C₆₀ 분자)에서도 중첩으로 실현되는가? 그리고 계가 커질수록 중첩이 어떻게 소멸하는가?

**다음 문서 [05. 양자 중첩의 실험](./05-superposition-experiments.md)** 에서 SQUID의 전류 중첩과 C₆₀의 분자 간섭을 분석하고, 결잃음 시간의 스케일링을 정량적으로 다룬다.

---

🧩 **Principle** — 리즈 표현 정리가 $\mathcal{H}$와 $\mathcal{H}^*$를 동형으로 연결하여 브라-켓을 정의하고, 완전성 $\sum_n|n\rangle\langle n|=\mathbb{1}$ 삽입이 기저 전개·확률·기저 전환을 자동으로 수행하는 계산 엔진이 된다.

🔬 **Boundary** — 연속 기저의 델타 정규화는 $L^2$ 밖의 수학이고, 비-에르미트 계의 쌍직교 기저는 완전성의 비대칭 형태를 요구하며, 도메인 이슈는 무한차원에서 자기수반 구별을 강제한다.

🪜 **Emergence** — 완전성의 반복 삽입이 경로적분을 낳고, 행렬 원소 $\langle f|\hat O|i\rangle$가 양자장론의 상관함수와 산란 진폭으로 확장된다.

---

### 실험 1 — 완전성 관계와 기저 전환 수치 검증

```python
"""
실험 1: 완전성 관계 ∑|n⟩⟨n| = I 검증 및 기저 전환
임의 정규직교 기저에서 완전성 삽입이 기저 전환과 동일함을 수치로 확인
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy.linalg import eigh

np.random.seed(42)

def random_unitary(n):
    """n×n 임의 유니터리 행렬 (QR 분해 이용)"""
    A = np.random.randn(n, n) + 1j * np.random.randn(n, n)
    Q, _ = np.linalg.qr(A)
    return Q

# ---- 완전성 관계 검증 (여러 차원) ----
dims = [2, 3, 4, 5, 8, 10, 20, 50]
errors = []

for n in dims:
    # 임의 정규직교 완전 기저 (유니터리의 열벡터)
    U = random_unitary(n)
    basis = [U[:, k] for k in range(n)]  # |n_k⟩
    
    # ∑|n⟩⟨n| 계산
    completeness = sum(np.outer(v, v.conj()) for v in basis)
    error = np.max(np.abs(completeness - np.eye(n)))
    errors.append(error)

print("=== 완전성 관계 ∑|n⟩⟨n| = I ===")
for n, err in zip(dims, errors):
    print(f"  dim={n:3d}: 최대 오차 = {err:.2e}")

# ---- 기저 전환: z-기저 → x-기저 (스핀-½) ----
# z-기저
up_z   = np.array([1.0, 0.0], dtype=complex)
down_z = np.array([0.0, 1.0], dtype=complex)
# x-기저
up_x   = np.array([1.0, 1.0], dtype=complex) / np.sqrt(2)
down_x = np.array([1.0, -1.0], dtype=complex) / np.sqrt(2)

# 임의 상태
psi = np.array([1.0 + 2j, 3.0 - 1j], dtype=complex)
psi /= np.linalg.norm(psi)

# z-기저 성분: cₙ = ⟨n|ψ⟩
c_up_z   = np.vdot(up_z, psi)
c_down_z = np.vdot(down_z, psi)

# x-기저 성분
c_up_x   = np.vdot(up_x, psi)
c_down_x = np.vdot(down_x, psi)

print("\n=== 스핀-½ 기저 전환 ===")
print(f"|ψ⟩ = {c_up_z:.4f}|↑z⟩ + {c_down_z:.4f}|↓z⟩")
print(f"|ψ⟩ = {c_up_x:.4f}|↑x⟩ + {c_down_x:.4f}|↓x⟩")

# 재구성 검증
psi_from_z = c_up_z * up_z + c_down_z * down_z
psi_from_x = c_up_x * up_x + c_down_x * down_x
print(f"\n재구성 오차 (z-기저): {np.max(np.abs(psi - psi_from_z)):.2e}")
print(f"재구성 오차 (x-기저): {np.max(np.abs(psi - psi_from_x)):.2e}")

print("\n측정 확률:")
print(f"  P(↑z) = {abs(c_up_z)**2:.6f}, P(↓z) = {abs(c_down_z)**2:.6f}, 합 = {abs(c_up_z)**2 + abs(c_down_z)**2:.6f}")
print(f"  P(↑x) = {abs(c_up_x)**2:.6f}, P(↓x) = {abs(c_down_x)**2:.6f}, 합 = {abs(c_up_x)**2 + abs(c_down_x)**2:.6f}")

# ---- 연속 기저: 위치 → 운동량 (이산 근사) ----
N = 512
L = 10.0
x = np.linspace(-L/2, L/2, N, endpoint=False)
dx = x[1] - x[0]

# 가우스 파속
x0, p0, sigma = 0.0, 2.0, 1.0
hbar = 1.0
psi_x = np.exp(-(x - x0)**2 / (4 * sigma**2)) * np.exp(1j * p0 * x / hbar)
psi_x /= np.sqrt(np.sum(np.abs(psi_x)**2) * dx)

# FFT로 운동량 기저 전환 (완전성 삽입의 이산 버전)
k = 2 * np.pi * np.fft.fftfreq(N, d=dx)
p = hbar * k
phi_p = np.fft.fft(psi_x) * dx / np.sqrt(2 * np.pi * hbar)

# 확률 분포
prob_x = np.abs(psi_x)**2 * dx
prob_p = np.abs(phi_p)**2 * (np.abs(k[1] - k[0]))

print(f"\n=== 연속 기저: 위치 → 운동량 (FFT ≈ 완전성 삽입) ===")
print(f"∫|ψ(x)|²dx = {np.sum(prob_x):.8f}  (→ 1)")
print(f"∫|φ(p)|²dp ≈ {np.sum(prob_p):.8f}  (→ 1)")

# ---- 시각화 ----
fig, axes = plt.subplots(2, 2, figsize=(13, 9))
fig.suptitle("브라-켓과 내적: 완전성 관계 및 기저 전환", fontsize=13, fontweight='bold')

# 완전성 오차
ax = axes[0, 0]
ax.semilogy(dims, errors, 'bo-', lw=2)
ax.set_xlabel('힐베르트 공간 차원 n')
ax.set_ylabel('완전성 오차 max|∑|n⟩⟨n| - I|')
ax.set_title('완전성 관계 수치 정밀도\n(float64 머신 정밀도 수준)')
ax.axhline(2.2e-16, color='gray', ls='--', lw=1, label='float64 ε')
ax.legend()
ax.grid(alpha=0.3, which='both')

# 기저 전환 (z ↔ x)
ax = axes[0, 1]
bases = ['|↑z⟩', '|↓z⟩', '|↑x⟩', '|↓x⟩']
probs = [abs(c_up_z)**2, abs(c_down_z)**2, abs(c_up_x)**2, abs(c_down_x)**2]
colors_b = ['#3498db', '#3498db', '#e74c3c', '#e74c3c']
bars = ax.bar(bases, probs, color=colors_b, alpha=0.8, edgecolor='gray')
ax.set_ylabel('측정 확률')
ax.set_title('기저 전환: 같은 상태의 두 기저 표현')
ax.axhline(1.0, color='gray', ls=':', lw=1)
for bar, p in zip(bars, probs):
    ax.text(bar.get_x() + bar.get_width()/2, p + 0.01, f'{p:.4f}', ha='center', fontsize=10)
ax.grid(axis='y', alpha=0.3)
ax.set_ylim(0, 1.2)

# 위치 기저 확률 분포
ax = axes[1, 0]
ax.plot(x, np.abs(psi_x)**2, 'b-', lw=2, label='$|\\psi(x)|^2$ (위치 기저)')
ax.fill_between(x, 0, np.abs(psi_x)**2, alpha=0.3)
ax.set_xlabel('위치 x')
ax.set_ylabel('확률밀도')
ax.set_title(f'위치 기저: $\\langle x|\\psi\\rangle = \\psi(x)$\n가우스 파속 ($x_0={x0}, p_0={p0}, \\sigma={sigma}$)')
ax.legend()
ax.grid(alpha=0.3)

# 운동량 기저 확률 분포
ax = axes[1, 1]
p_sorted = np.fft.fftshift(p)
phi_sorted = np.fft.fftshift(phi_p)
ax.plot(p_sorted, np.abs(phi_sorted)**2, 'r-', lw=2, label='$|\\phi(p)|^2$ (운동량 기저)')
ax.fill_between(p_sorted, 0, np.abs(phi_sorted)**2, alpha=0.3, color='red')
ax.axvline(p0, color='gray', ls='--', lw=1, label=f'$p_0={p0}$')
ax.set_xlabel('운동량 p')
ax.set_ylabel('확률밀도')
ax.set_title('운동량 기저: $\\langle p|\\psi\\rangle = \\phi(p)$\n완전성 삽입 = FFT')
ax.legend()
ax.grid(alpha=0.3)
ax.set_xlim(-8, 12)

plt.tight_layout()
plt.savefig('ch2_04_bra_ket.png', dpi=150, bbox_inches='tight')
plt.show()
```

### 실험 2 — 행렬 원소와 투사 연산자

```python
"""
실험 2: 투사 연산자와 행렬 원소 계산
|n⟩⟨n| 의 멱등성, 에르미트성, 직교성 검증
연산자 A 의 스펙트럼 분해 재구성
"""
import numpy as np
import matplotlib.pyplot as plt

np.random.seed(99)

# ---- 스핀-1 예시 (3차원) ----
hbar = 1.0
# Sz, Sx, Sy (스핀-1 행렬)
Sz = hbar * np.diag([1.0, 0.0, -1.0])
Sx = hbar / np.sqrt(2) * np.array([[0, 1, 0],
                                     [1, 0, 1],
                                     [0, 1, 0]], dtype=complex)
Sy = hbar / np.sqrt(2) * np.array([[0, -1j, 0],
                                     [1j, 0, -1j],
                                     [0, 1j, 0]], dtype=complex)

# Sz 의 고유기저
eigvals_z, eigvecs_z = np.linalg.eigh(Sz)
# 고유벡터 정렬
order = np.argsort(eigvals_z)
eigvals_z = eigvals_z[order]
eigvecs_z = eigvecs_z[:, order]

print("=== 스핀-1 Sz 고유기저 ===")
for k in range(3):
    v = eigvecs_z[:, k]
    print(f"|m={int(eigvals_z[k])+0}⟩ = {np.round(v, 4)}")

# 투사 연산자 P_m = |m⟩⟨m|
P = [np.outer(eigvecs_z[:, k], eigvecs_z[:, k].conj()) for k in range(3)]

print("\n=== 투사 연산자 성질 ===")
for k in range(3):
    Pk = P[k]
    print(f"\nP_m={int(eigvals_z[k])}:")
    print(f"  멱등성 P²=P: {np.allclose(Pk @ Pk, Pk)}")
    print(f"  에르미트성: {np.allclose(Pk, Pk.conj().T)}")
    print(f"  Tr[P] = {np.trace(Pk).real:.6f}  (= 1)")

# 직교성
print("\n직교성 Tr[P_m P_m']:")
for i in range(3):
    for j in range(3):
        val = np.trace(P[i] @ P[j]).real
        print(f"  Tr[P_{int(eigvals_z[i])} P_{int(eigvals_z[j])}] = {val:.6f}", end='')
    print()

# 완전성
complete = sum(P)
print(f"\n완전성 ∑P_m 최대 오차: {np.max(np.abs(complete - np.eye(3))):.2e}")

# Sx 의 Sz 기저 행렬 원소
print("\n=== Sx 의 Sz 기저 행렬 원소 ⟨m|Sx|m'⟩ ===")
Sx_matrix = eigvecs_z.conj().T @ Sx @ eigvecs_z
print(np.round(Sx_matrix, 4))
print("(에르미트: ", np.allclose(Sx_matrix, Sx_matrix.conj().T), ")")

# ---- 임의 상태의 투사 분해 시각화 ----
# 임의 상태 (스핀-1)
psi_raw = np.random.randn(3) + 1j * np.random.randn(3)
psi = psi_raw / np.linalg.norm(psi_raw)

# 성분 추출
c = eigvecs_z.conj().T @ psi  # c[k] = ⟨m_k|ψ⟩
probs = np.abs(c)**2

# 기댓값
Sz_expect = np.vdot(psi, Sz @ psi).real
Sz_spectral = np.sum(eigvals_z * probs)

print(f"\n=== 임의 상태 |ψ⟩ ===")
print(f"|ψ⟩ = {np.round(psi, 4)}")
print(f"\n성분 c_m = ⟨m|ψ⟩:")
for k in range(3):
    print(f"  c_{int(eigvals_z[k])} = {c[k]:.4f}, P = {probs[k]:.6f}")
print(f"확률 합: {probs.sum():.8f}")
print(f"\n⟨Sz⟩ = {Sz_expect:.8f}  (직접)")
print(f"⟨Sz⟩ = {Sz_spectral:.8f}  (스펙트럼)")

# 시각화
fig, axes = plt.subplots(1, 3, figsize=(15, 5))
fig.suptitle("투사 연산자와 행렬 원소", fontsize=13, fontweight='bold')

# 투사 연산자 히트맵
labels = ['$m=-1$', '$m=0$', '$m=+1$']
for k, (ax_idx, label) in enumerate(zip([0, 1, 2], labels)):
    ax = axes[k]
    im = ax.imshow(np.abs(P[k]), cmap='Blues', vmin=0, vmax=1)
    ax.set_title(f'|$P_{{{label}}}$| = |$|m\\rangle\\langle m|$|')
    ax.set_xticks(range(3))
    ax.set_yticks(range(3))
    for i in range(3):
        for j in range(3):
            ax.text(j, i, f'{abs(P[k][i,j]):.3f}', ha='center', va='center', fontsize=12)
    plt.colorbar(im, ax=ax)

plt.tight_layout()
plt.savefig('ch2_04_projection.png', dpi=150, bbox_inches='tight')
plt.show()

print("\n핵심 검증 완료:")
print("  ✓ 멱등성 P²=P")
print("  ✓ 에르미트성 P=P†")
print("  ✓ 직교성 P_m P_m' = δ_{mm'} P_m")
print("  ✓ 완전성 ∑P_m = I")
print("  ✓ 기댓값 = 스펙트럼 가중합")
```

---

## 📝 연습문제

---

**문제 1 (기초)** — 완전성 삽입과 행렬 표현

두 기저 $\{|0\rangle, |1\rangle\}$ (z-기저)와 $\{|+\rangle, |-\rangle\}$ (x-기저) 사이의 변환을 완전성 삽입으로 계산하라. (a) $\langle+|0\rangle$, $\langle+|1\rangle$, $\langle-|0\rangle$, $\langle-|1\rangle$을 계산하라. (b) z-기저에서 정의된 $\hat\sigma_z = |0\rangle\langle0| - |1\rangle\langle1|$의 x-기저 행렬 표현 $(\sigma_z)_{x} = \begin{pmatrix}\langle+|\sigma_z|+\rangle & \langle+|\sigma_z|-\rangle \\ \langle-|\sigma_z|+\rangle & \langle-|\sigma_z|-\rangle\end{pmatrix}$를 완전성 삽입을 두 번 써서 계산하라.

<details>
<summary>해설 펼치기</summary>

(a) $|+\rangle = \frac{1}{\sqrt 2}(|0\rangle + |1\rangle)$이므로 $\langle+| = \frac{1}{\sqrt 2}(\langle0| + \langle1|)$.

$\langle+|0\rangle = \frac{1}{\sqrt 2}$, $\langle+|1\rangle = \frac{1}{\sqrt 2}$.

$|-\rangle = \frac{1}{\sqrt 2}(|0\rangle - |1\rangle)$이므로 $\langle-|0\rangle = \frac{1}{\sqrt 2}$, $\langle-|1\rangle = -\frac{1}{\sqrt 2}$.

(b) $\langle+|\hat\sigma_z|+\rangle$을 계산. 완전성 삽입 $\mathbb{1} = |0\rangle\langle0| + |1\rangle\langle1|$를 두 번:

$\hat\sigma_z|+\rangle = (|0\rangle\langle0| - |1\rangle\langle1|)|+\rangle = \frac{1}{\sqrt 2}|0\rangle - \frac{1}{\sqrt 2}|1\rangle = \frac{1}{\sqrt 2}(|0\rangle - |1\rangle) = |-\rangle$

따라서: $\langle+|\hat\sigma_z|+\rangle = \langle+|-\rangle = \frac{1}{\sqrt 2}\cdot\frac{1}{\sqrt 2} + \frac{1}{\sqrt 2}\cdot\frac{-1}{\sqrt 2} = 0$.

$\langle-|\hat\sigma_z|+\rangle = \langle-|-\rangle = 1$. $\langle+|\hat\sigma_z|-\rangle = \langle+|+\rangle = 1$ (위와 대칭). $\langle-|\hat\sigma_z|-\rangle = 0$.

x-기저에서 $\hat\sigma_z$의 행렬: $\begin{pmatrix}0&1\\1&0\end{pmatrix} = \hat\sigma_x$ (x-기저에서 z는 x로 변환). 이것은 기저 변환의 결과가 연산자의 행렬 표현을 바꾸는 것의 구체적 예시다.
</details>

---

**문제 2 (심화)** — 코시-슈바르츠 부등식과 불확정성의 씨앗

힐베르트 공간에서 코시-슈바르츠 부등식: $|\langle\phi|\psi\rangle|^2 \le \langle\phi|\phi\rangle\cdot\langle\psi|\psi\rangle$를 내적의 공리만으로 유도하라. 단계: (a) 임의의 $\lambda \in \mathbb{C}$에 대해 $\langle\psi + \lambda\phi|\psi + \lambda\phi\rangle \ge 0$. (b) $\lambda = -\langle\phi|\psi\rangle/\langle\phi|\phi\rangle$로 최적화하라. (c) 이 부등식이 Ch4-01에서 $\Delta A\,\Delta B \ge \frac{1}{2}|\langle[\hat A,\hat B]\rangle|$의 유도로 어떻게 이어지는지 한 문단으로 예고하라.

<details>
<summary>해설 펼치기</summary>

(a) 임의 $\lambda \in \mathbb{C}$에 대해:

$0 \le \langle\psi + \lambda\phi|\psi+\lambda\phi\rangle = \langle\psi|\psi\rangle + \lambda\langle\phi|\psi\rangle + \lambda^*\langle\psi|\phi\rangle + |\lambda|^2\langle\phi|\phi\rangle$

(b) $\lambda = -\langle\phi|\psi\rangle/\langle\phi|\phi\rangle$를 대입 ($\langle\phi|\phi\rangle > 0$ 가정):

$0 \le \langle\psi|\psi\rangle - \frac{|\langle\phi|\psi\rangle|^2}{\langle\phi|\phi\rangle}$

$\therefore |\langle\phi|\psi\rangle|^2 \le \langle\psi|\psi\rangle\langle\phi|\phi\rangle$. $\square$

등호: $|\psi\rangle = -\lambda|\phi\rangle$, 즉 두 벡터가 선형 종속일 때.

(c) Ch4-01에서 $\Delta A$와 $\Delta B$를 각각 $|\phi\rangle = (\hat A - \langle\hat A\rangle)|\psi\rangle$, $|\chi\rangle = (\hat B - \langle\hat B\rangle)|\psi\rangle$로 정의하면, $\langle\phi|\phi\rangle = (\Delta A)^2$, $\langle\chi|\chi\rangle = (\Delta B)^2$. 코시-슈바르츠: $|\langle\phi|\chi\rangle|^2 \le (\Delta A)^2(\Delta B)^2$. 한편 $\langle\phi|\chi\rangle$의 허수부가 $\frac{1}{2i}\langle[\hat A,\hat B]\rangle$이므로, $|\langle\phi|\chi\rangle| \ge |\text{Im}\langle\phi|\chi\rangle| = \frac{1}{2}|\langle[\hat A,\hat B]\rangle|$. 합쳐서 $\Delta A\,\Delta B \ge \frac{1}{2}|\langle[\hat A,\hat B]\rangle|$.
</details>

---

**문제 3 (논문 비평)** — 스톤-폰 노이만 정리

J. von Neumann, *Mathematische Grundlagen der Quantenmechanik* (1932) 및 Stone-von Neumann 정리에 대해: (a) 정리의 진술 — $[\hat q, \hat p] = i\hbar\mathbb{1}$을 만족하는 (기술적 조건 하의) 불가약 표현은 본질적으로 유일하다는 것의 물리적 의미를 서술하라. (b) 이것이 "위치 표현"과 "운동량 표현"이 동등함을 어떻게 보장하는가? (c) 정리가 무한차원에서 성립하지 않는 반례 (예: 격자계의 Weyl 대수)를 한 가지 제시하고, 이것이 양자장론이나 고체물리에서 어떤 함의를 갖는지 서술하라.

<details>
<summary>해설 펼치기</summary>

(a) 스톤-폰 노이만 정리: $[\hat q, \hat p] = i\hbar$를 만족하는 자기수반 연산자 쌍의 불가약 유니터리 표현은 유니터리 동등(unitary equivalent) — 즉 물리적으로 동일하다. 이것은 "어떤 힐베르트 공간에서 양자역학을 하든, 교환자 관계를 만족하면 같은 물리를 기술한다"는 뜻이다.

(b) 위치 표현 $\psi(x) = \langle x|\psi\rangle$과 운동량 표현 $\phi(p) = \langle p|\psi\rangle$은 둘 다 $[\hat q,\hat p]=i\hbar$의 불가약 표현이므로, 유니터리 변환(푸리에 변환)으로 연결된다. 즉 어느 표현을 쓰든 물리 예측이 같다.

(c) 무한차원 반례: 결합 $[0,1]$의 격자에서 정의된 Weyl 대수나, QFT의 진공이 다른 섹터들 — 예를 들어 $\phi^4$ 이론에서 $m^2 < 0$ (자발적 대칭 깨짐)의 두 진공 $\langle\phi\rangle = \pm v$. 이 두 진공 상태로 만들어진 힐베르트 공간들은 유니터리 동등이 아니다 (서로 다른 "섹터"). 고체물리에서도: 열역학적 한계에서 상전이의 두 상이 유니터리 동등이 아닌 표현으로 기술된다. 이것이 양자장론에서 표현 이론의 복잡성의 기원이다.
</details>

---

<div align="center">

[◀ 이전: 관측가능량과 연산자](./03-observables-operators.md) · [🏠 README](../README.md) · [다음: 양자 중첩의 실험 ▶](./05-superposition-experiments.md)

</div>

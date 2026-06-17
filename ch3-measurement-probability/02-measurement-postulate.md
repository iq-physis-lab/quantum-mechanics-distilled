# ⚛️ 3.2. 측정 공준 — 붕괴, 사영, 그리고 재현성

보른 규칙은 확률을 준다. 하지만 측정 후 계는 어디에 있는가? 스핀을 $z$ 방향으로 측정하여 $+\hbar/2$ 를 얻었다면, 그 순간 이후 계의 상태는 무엇인가? **측정 공준**은 이렇게 답한다: 측정 결과 $a_n$ 이 나왔다면 계는 즉시 $|a_n\rangle$ 으로 이행한다. 이것이 **파동함수 붕괴**다. 이 공준의 수학적 구조(사영 연산자), 반복 측정의 재현성, 그리고 이 공준이 잠정적임을 정직하게 살펴본다.

---

## 🎯 핵심 질문

측정 공준은 어떤 수학 연산을 기술하는가? 사영 연산자 $\hat{P}_a = |a\rangle\langle a|$ 가 왜 측정을 표현하는가? 같은 관측가능량을 즉시 재측정하면 왜 항상 같은 결과가 나오는가(재현성)? 그리고 이 공준 자체는 어디서 오는가, 유도될 수 있는가?

---

## 🌍 어디서 나타나나

측정 공준과 붕괴는 양자역학의 실용적 예측 모두에 등장한다.

- **연쇄 스핀 측정**: 슈테른-게를라흐에서 $z$-업 빔을 선택하고 다시 $z$ 방향으로 측정하면 100% $z$-업 — 붕괴 후 상태가 확정됨.
- **양자 지우개**: 측정으로 경로 정보를 얻으면 간섭 무늬가 사라진다. 경로 정보를 지우면 무늬가 복원된다 — 붕괴와 재결맞음의 조작.
- **양자 비파괴 측정(QND)**: 광자 수를 광자를 흡수하지 않고 측정하는 실험 — 사영 측정의 정밀한 실현.
- **양자 컴퓨팅의 측정 게이트**: 큐비트 측정은 계산 기저로의 사영. 측정 후 상태가 다음 연산의 입력이 된다.
- **의료 MRI**: 핵 스핀의 측정과 붕괴가 영상 정보를 만든다. 반복 측정 시 초기화(재설정)가 필요하다.

---

## 🔍 직관의 함정

**"붕괴는 물리적 과정이다"** — 이것은 과도한 해석이다. 측정 공준은 수학적 규칙이지, 계가 물리적으로 "수축한다"는 주장이 아니다. 붕괴가 물리적 현상인지 계산상의 업데이트인지는 해석의 문제다.

**"붕괴는 즉각적이다"** — 공준은 "즉각적"이라고 명시하지 않는다. 측정의 시간적 구조는 실제로 복잡하며, 상호작용의 지속 시간, 측정 장치의 시간 상수가 관여한다.

**"관측하지 않으면 붕괴하지 않는다"** — "관측"이 의식을 의미하는가, 환경과의 상호작용을 의미하는가? 공준 자체는 "관측"을 정의하지 않는다. 이것이 측정 문제의 씨앗이다 (→ Ch3-05).

**핵심 교정**: 측정 공준은 측정 *결과*가 주어졌을 때 상태를 어떻게 업데이트하는지를 알려주는 규칙이다. 그것이 왜 성립하는지, 어떤 물리적 과정으로 이루어지는지는 공준 자체의 영역 밖이다.

---

## ⚙️ 제1원리 유도

### 단계 1 — 사영 연산자의 정의

관측가능량 $\hat{A}$ 의 고유값 $a_n$ 에 대응하는 **사영 연산자**:

$$\hat{P}_n = |a_n\rangle\langle a_n|$$

사영 연산자의 핵심 성질:

**에르미트성**: $\hat{P}_n^\dagger = (|a_n\rangle\langle a_n|)^\dagger = |a_n\rangle\langle a_n| = \hat{P}_n$

**멱등성(idempotency)**:
$$\hat{P}_n^2 = |a_n\rangle\langle a_n|a_n\rangle\langle a_n| = |a_n\rangle\cdot 1\cdot\langle a_n| = \hat{P}_n$$

이 성질이 핵심이다. 한번 사영된 상태를 다시 사영해도 변화가 없다.

**직교성**: $\hat{P}_m\hat{P}_n = |a_m\rangle\langle a_m|a_n\rangle\langle a_n| = \delta_{mn}\hat{P}_n$

**완전성**: $\sum_n \hat{P}_n = \sum_n |a_n\rangle\langle a_n| = \hat{\mathbb{1}}$ (완전성 관계)

### 단계 2 — 측정 공준의 수학적 표현

**측정 전**: 계는 $|\psi\rangle = \sum_n c_n|a_n\rangle$ 에 있다.

**측정**: 관측가능량 $\hat{A}$ 를 측정한다.

**결과**: 값 $a_n$ 이 확률 $P(a_n) = |c_n|^2 = \|\hat{P}_n|\psi\rangle\|^2$ 로 나온다.

**붕괴 후 상태**:

$$|\psi\rangle \xrightarrow{\text{측정 결과 } a_n} |\psi'\rangle = \frac{\hat{P}_n|\psi\rangle}{\|\hat{P}_n|\psi\rangle\|} = \frac{c_n|a_n\rangle}{|c_n|} = e^{i\phi_n}|a_n\rangle$$

(위상 $e^{i\phi_n}$ 은 물리적으로 무의미하므로 $|\psi'\rangle = |a_n\rangle$ 으로 쓴다.)

### 단계 3 — 재현성의 유도

같은 관측가능량 $\hat{A}$ 를 즉시 재측정한다고 하자. 붕괴 후 상태는 $|a_n\rangle$.

재측정에서 $a_n$ 을 얻을 확률:

$$P(a_n\,|\,\text{재측정}) = |\langle a_n|a_n\rangle|^2 = 1^2 = 1$$

다른 결과 $a_m \neq a_n$ 을 얻을 확률:

$$P(a_m\,|\,\text{재측정}) = |\langle a_m|a_n\rangle|^2 = \delta_{mn}^2 = 0$$

**재현성 정리**: 관측가능량 $\hat{A}$ 의 측정에서 $a_n$ 을 얻은 직후 같은 관측가능량을 재측정하면 항상 $a_n$ 이 나온다.

이것은 사영 연산자의 **멱등성** $\hat{P}_n^2 = \hat{P}_n$ 의 직접적인 결과다. $\square$

### 단계 4 — 붕괴 후 기댓값 변화

붕괴 전 $|\psi\rangle = \sum_n c_n|a_n\rangle$ 에서 관측가능량 $\hat{B}$ (일반적으로 $[\hat{A},\hat{B}]\neq 0$) 의 기댓값:

$$\langle\hat{B}\rangle_\text{전} = \langle\psi|\hat{B}|\psi\rangle = \sum_{m,n} c_m^* c_n \langle a_m|\hat{B}|a_n\rangle$$

측정 후 $|a_n\rangle$ 에서:

$$\langle\hat{B}\rangle_\text{후} = \langle a_n|\hat{B}|a_n\rangle$$

일반적으로 $\langle\hat{B}\rangle_\text{전} \neq \langle\hat{B}\rangle_\text{후}$. 측정은 다른 관측가능량의 기댓값을 바꾼다 — 교환하지 않는 관측가능량들 사이의 상관관계가 측정으로 파괴된다.

### 단계 5 — 퇴화(축퇴) 고유값의 경우

고유값 $a_n$ 이 $g_n$-겹 축퇴되어 있다면, 사영 연산자는:

$$\hat{P}_n = \sum_{k=1}^{g_n} |a_n^{(k)}\rangle\langle a_n^{(k)}|$$

측정 결과 $a_n$ 을 얻으면 계는 $g_n$-차원 부분공간으로 사영된다:

$$|\psi\rangle \to \frac{\hat{P}_n|\psi\rangle}{\|\hat{P}_n|\psi\rangle\|}$$

이 경우 결과가 하나의 벡터로 완전히 결정되지 않는다. $g_n$ 개의 상태 사이에서는 여전히 중첩이 있다.

$\square$

---

## 🧪 실험·관측 증거

**슈테른-게를라흐 연쇄 측정**: 은 원자빔을 $z$-방향 SG 장치에 통과시켜 $+z$ 빔을 선택 → 다시 $z$-방향 SG에 통과 → 100% $+z$ 결과. 재현성의 직접 증명. 그러나 $x$-방향 SG를 중간에 삽입하면 $z$-방향 정보가 파괴된다 — 비교환 관측가능량의 충돌.

**양자 비파괴(QND) 측정**: Haroche 그룹(파리 고등사범학교, 2012 노벨상)은 단일 광자를 흡수하지 않고 반복 측정하여 광자 수가 측정마다 같은 값으로 재현됨을 확인. 사영 측정의 재현성을 단일 광자 수준에서 입증.

**약한 측정(weak measurement)**: 계와 측정 장치의 결합을 약하게 하면 부분적 붕괴가 일어난다. 아하로노프 그룹은 약한 측정으로 "약한 값"(weak value)을 정의했으며, 이는 완전한 사영에서는 볼 수 없는 정보를 드러낸다 — 사영 공준의 이상화를 확인하는 간접 증거.

### 실험 1 — 사영 연산자와 재현성 수치 확인

```python
import numpy as np

# 스핀-½ 기저: |+z⟩ = [1,0], |-z⟩ = [0,1]
plus_z  = np.array([1, 0], dtype=complex)
minus_z = np.array([0, 1], dtype=complex)

# 사영 연산자 구성
P_plus  = np.outer(plus_z, plus_z.conj())   # |+z⟩⟨+z|
P_minus = np.outer(minus_z, minus_z.conj()) # |-z⟩⟨-z|

print("사영 연산자 P_+z:")
print(P_plus)
print(f"\n멱등성 검증: P² = P?  오차 = {np.max(np.abs(P_plus @ P_plus - P_plus)):.2e}")
print(f"에르미트성 검증:       오차 = {np.max(np.abs(P_plus - P_plus.conj().T)):.2e}")
print(f"완전성 P+z + P-z = I? 오차 = {np.max(np.abs(P_plus + P_minus - np.eye(2))):.2e}")

# 임의 상태에서 측정 시뮬레이션
theta, phi = np.pi/3, np.pi/4
psi = np.array([np.cos(theta/2),
                np.sin(theta/2)*np.exp(1j*phi)], dtype=complex)
print(f"\n초기 상태 |ψ⟩ = cos(θ/2)|+z⟩ + sin(θ/2)e^iφ|-z⟩  (θ=π/3, φ=π/4)")

# 보른 규칙
p_plus_pred  = abs(plus_z.conj() @ psi)**2
p_minus_pred = abs(minus_z.conj() @ psi)**2
print(f"P(+z) = {p_plus_pred:.4f},  P(-z) = {p_minus_pred:.4f}")

# 붕괴 후 상태 (결과: +z)
projected = P_plus @ psi
norm = np.linalg.norm(projected)
psi_after = projected / norm
print(f"\n측정 결과 +z → 붕괴 후 상태: {psi_after}")
print(f"  이론값 |+z⟩:              {plus_z}")
print(f"  일치 오차: {np.max(np.abs(np.abs(psi_after) - np.abs(plus_z))):.2e}")

# 재현성: 붕괴 후 재측정
p_retest = abs(plus_z.conj() @ psi_after)**2
print(f"\n재측정 P(+z|붕괴후+z) = {p_retest:.6f}  (반드시 1.0)")
p_retest_m = abs(minus_z.conj() @ psi_after)**2
print(f"재측정 P(-z|붕괴후+z) = {p_retest_m:.6f}  (반드시 0.0)")

# 비교환 관측가능량에 대한 붕괴 영향
Sx = 0.5 * np.array([[0,1],[1,0]], dtype=complex)  # ℏ=1 단위
print(f"\n붕괴 전 ⟨Sx⟩ = {(psi.conj() @ Sx @ psi).real:.4f}")
print(f"붕괴 후 ⟨Sx⟩ = {(psi_after.conj() @ Sx @ psi_after).real:.4f}")
print("→ Sz 측정이 ⟨Sx⟩를 변화시킴 (교환하지 않으므로)")
```

### 실험 2 — 연쇄 SG 측정: SGz → SGx → SGz

```python
import numpy as np

rng = np.random.default_rng(0)

# 기저 벡터
plus_z  = np.array([1, 0], dtype=complex)
minus_z = np.array([0, 1], dtype=complex)
plus_x  = np.array([1, 1], dtype=complex) / np.sqrt(2)
minus_x = np.array([1, -1], dtype=complex) / np.sqrt(2)

def measure(psi, basis_plus, basis_minus, rng):
    """보른 규칙으로 측정 결과와 붕괴 후 상태를 반환"""
    p_plus = abs(basis_plus.conj() @ psi)**2
    if rng.random() < p_plus:
        return '+', basis_plus
    else:
        return '-', basis_minus

N = 50_000
results = {'++': 0, '+-': 0, '-+': 0, '--': 0}

for _ in range(N):
    psi0 = plus_z.copy()                     # SGz → +z 선택

    res_z1, psi1 = measure(psi0, plus_z, minus_z, rng)
    if res_z1 != '+':
        continue                              # +z 빔만 선택

    res_x, psi2 = measure(psi1, plus_x, minus_x, rng)

    res_z2, psi3 = measure(psi2, plus_z, minus_z, rng)

    key = res_x + res_z2
    results[key] += 1

total = sum(results.values())
print("SGz(+선택) → SGx → SGz 실험:")
print(f"  SGx=+ 후 SGz=+: {results['++']:5d}/{total} = {results['++']/total:.3f}  (예측: 0.25)")
print(f"  SGx=+ 후 SGz=-: {results['+-']:5d}/{total} = {results['+-']/total:.3f}  (예측: 0.25)")
print(f"  SGx=- 후 SGz=+: {results['-+']:5d}/{total} = {results['-+']/total:.3f}  (예측: 0.25)")
print(f"  SGx=- 후 SGz=-: {results['--']:5d}/{total} = {results['--']/total:.3f}  (예측: 0.25)")
print(f"\n→ SGx 측정이 Sz 정보를 파괴: SGz 재측정에서 50:50")
print(f"  만약 SGx 가 없었다면: SGz 재측정은 항상 +z (재현성)")
```

---

## 🔬 경계

**공준의 이상화**: 실제 측정은 유한한 시간 동안 일어나고, 계와 장치의 결합이 점진적으로 작동한다. "즉각적 붕괴"는 이상화다. 약한 측정 이론은 이 중간 영역을 다룬다.

**연속 스펙트럼**: 위치 $\hat{x}$ 의 측정에서 정확한 위치로의 붕괴 $|\psi\rangle \to |x_0\rangle$ 는 수학적으로 문제가 있다 ($|x_0\rangle$ 는 힐베르트 공간의 원소가 아니다 — 비정규화 상태). 실제로는 유한 정밀도 $[x_0 - \epsilon, x_0 + \epsilon]$ 구간으로의 사영이다.

**누가 측정하는가**: 공준은 "측정"을 외부에서 주어진 것으로 취급한다. 하지만 측정 장치도 양자 계라면? 장치를 포함한 더 큰 계는 유니터리로 발전해야 한다 — 여기서 측정 문제가 등장한다 (→ Ch3-05).

**공준의 잠정성**: 측정 공준은 경험적으로 매우 잘 작동한다. 하지만 그것이 근본 법칙인지, 유니터리 발전으로부터 유도될 수 있는지(많은 세계 해석, 결잃음 이론), 아니면 새로운 물리가 필요한지는 열린 문제다.

---

## 🧬 횡단 원리

**사영과 대칭**: 사영 연산자 $\hat{P}_n = |a_n\rangle\langle a_n|$ 는 힐베르트 공간을 고유 부분공간으로 분해한다. 이것은 군론의 기약 표현 분해와 같은 구조다 — 대칭이 힐베르트 공간을 조각내고, 측정은 그 조각 중 하나를 선택한다.

**정보 이론**: 측정 공준은 새로운 정보를 얻는 과정을 기술한다. 측정 전 엔트로피 $S(\rho) = -\text{tr}(\hat{\rho}\ln\hat{\rho})$ 가 측정 후 감소한다(순수 상태로의 붕괴). 정보 취득과 결잃음의 관계 (→ quantum-information-distilled).

**변분 원리**: 사영이 기댓값을 최소화한다는 의미에서 측정은 힐베르트 공간에서 가장 가까운 고유상태를 선택하는 최적화다.

---

## 🪜 창발

**양자 컴퓨팅의 측정 게이트**: 측정 게이트는 사영 공준의 직접적 구현. 측정에 기반한 양자 계산(measurement-based quantum computation)은 얽힘 클러스터 상태에서 국소 측정만으로 보편 양자 계산을 수행한다 (→ quantum-information-distilled).

**결잃음 이론**: 계가 환경과 얽히면 환경의 자유도를 추적소거(trace out)했을 때 계의 밀도행렬이 대각화된다. 이것이 "자발적 붕괴" 처럼 보이는 메커니즘이다 — 환경이 측정 역할을 한다는 관점 (→ entanglement-measurement-distilled).

**양자 오류 정정**: 큐비트의 오류를 감지하고 수정하는 과정이 사영 측정의 연속이다. 오류 증후군 측정은 큐비트 상태를 파괴하지 않고 오류를 진단한다 — 공준의 정교한 응용.

---

## 📐 예측·반증

| 예측 | 정량적 내용 | 반증 조건 |
|------|-------------|-----------|
| 재현성 | 즉각적 재측정 결과 항상 같음 ($P = 1$) | 재측정에서 다른 결과가 나오면 |
| SGz→SGx→SGz | 최종 SGz에서 +/-가 50:50 | SGx 삽입 후에도 항상 +z 이면 붕괴가 없음을 의미 |
| 측정 후 ⟨B⟩ 변화 | $[\hat{A},\hat{B}]\neq 0$ 이면 $\hat{A}$ 측정이 $\langle\hat{B}\rangle$ 를 바꿈 | 바뀌지 않으면 |
| QND 재현성 | 광자 수 연속 측정에서 같은 값 반복 | 값이 무작위로 변하면 |
| 약한 측정 연속 극한 | 강한 사영으로 수렴 | 수렴하지 않으면 |

---

## 🤔 다음 질문

측정 공준은 결과가 나왔을 때 상태를 업데이트하는 규칙을 준다. 이제 많은 측정의 통계는? 관측가능량 $\hat{A}$ 를 동일한 상태 $|\psi\rangle$ 에 매우 많이 반복하면 어떤 분포가 나오는가? 그 분포의 평균(기댓값)과 퍼짐(분산)을 힐베르트 공간에서 어떻게 계산하는가? — **기댓값과 분산**으로 이어진다.

→ [기댓값과 분산](./03-expectation-variance.md): 앙상블 통계가 어떻게 연산자 대수에서 계산되는가

---

🧩 **Principle** — 측정 결과 $a_n$ 이 나오면 계는 사영 연산자 $\hat{P}_n = |a_n\rangle\langle a_n|$ 에 의해 $|a_n\rangle$ 으로 이행한다. 멱등성 $\hat{P}_n^2 = \hat{P}_n$ 이 재현성을 강제한다.

🔬 **Boundary** — 공준은 즉각적 붕괴를 이상화하며, "측정"을 외부에서 주어진 것으로 취급한다. 장치도 양자계라면 유니터리 발전과 충돌하고 측정 문제가 생긴다.

🪜 **Emergence** — 사영 공준은 양자 컴퓨팅의 측정 게이트, 결잃음 이론의 환경에 의한 자발적 붕괴, 양자 오류 정정의 기반이 된다.

---

<div align="center">

[◀ 이전: 보른 규칙](./01-born-rule.md) · [🏠 README](../README.md) · [다음: 기댓값과 분산 ▶](./03-expectation-variance.md)

</div>

---

## 📝 연습문제

**문제 1 (기초)** — 상태 $|\psi\rangle = \frac{\sqrt{3}}{2}|+z\rangle + \frac{1}{2}|-z\rangle$ 에서 $\hat{S}_z$ 를 측정하여 $-\hbar/2$ 를 얻었다. 붕괴 후 상태를 구하고, 즉시 $\hat{S}_x$ 를 측정할 때 $+\hbar/2$ 를 얻을 확률을 구하라.

<details>
<summary>해설</summary>

$\hat{S}_z$ 측정 결과 $-\hbar/2$: 붕괴 후 상태 = $|-z\rangle = \begin{pmatrix}0\\1\end{pmatrix}$

$|+x\rangle = \frac{1}{\sqrt{2}}\begin{pmatrix}1\\1\end{pmatrix}$

$P(+x\,|\,-z) = |\langle+x|-z\rangle|^2 = \left|\frac{1}{\sqrt{2}}(0\cdot 1^* + 1\cdot 1^*)\right|^2 = \left|\frac{1}{\sqrt{2}}\right|^2 = \frac{1}{2}$

</details>

---

**문제 2 (심화)** — 사영 연산자 $\hat{P}_n = |a_n\rangle\langle a_n|$ 에 대해 다음을 증명하라: (a) 고유값은 0과 1뿐이다. (b) $\text{tr}(\hat{P}_n) = 1$ (비축퇴 경우). (c) $\hat{P}_n$ 은 양반한정(positive semi-definite)이다.

<details>
<summary>해설</summary>

**(a)** 멱등성 $\hat{P}^2 = \hat{P}$ 에서, $\hat{P}|\lambda\rangle = \lambda|\lambda\rangle$ 이면 $\hat{P}^2|\lambda\rangle = \lambda^2|\lambda\rangle = \hat{P}|\lambda\rangle = \lambda|\lambda\rangle$. 따라서 $\lambda^2 = \lambda$, 즉 $\lambda = 0$ 또는 $\lambda = 1$.

**(b)** $\text{tr}(\hat{P}_n) = \text{tr}(|a_n\rangle\langle a_n|) = \langle a_n|a_n\rangle = 1$.

**(c)** 임의 벡터 $|\phi\rangle$ 에 대해 $\langle\phi|\hat{P}_n|\phi\rangle = \langle\phi|a_n\rangle\langle a_n|\phi\rangle = |\langle a_n|\phi\rangle|^2 \geq 0$.

</details>

---

**문제 3 (논문 비평)** — 아하로노프, 알버트, 바이드만(1988)의 "약한 값" 논문은 측정 이후 상태 정보를 포함하는 "선택 후" 통계를 도입했다. 약한 값 $\langle\hat{A}\rangle_w = \frac{\langle f|\hat{A}|i\rangle}{\langle f|i\rangle}$ 는 복소수이며, 때로 고유값의 범위를 벗어난다. 이것이 표준 측정 공준과 모순되는지, 그리고 약한 측정이 새로운 물리를 드러내는지 논하라.

<details>
<summary>해설</summary>

약한 값은 모순이 아니다. 표준 측정 공준은 강한 측정(계와 장치의 강한 결합)을 기술한다. 약한 측정은 계와 장치의 결합이 극도로 작아 상태를 거의 교란하지 않는 극한이며, 측정 후 선택(post-selection)을 통해 특정 결과가 나온 앙상블의 사전 정보를 추출한다.

약한 값이 고유값 범위를 벗어나는 것은 수학적으로 허용된다 — 이것은 조건부 기댓값이며 확률이 아니다. 물리적으로는 간섭 효과로 해석된다.

새로운 물리의 문제: 약한 측정은 새로운 법칙이 아니라 표준 양자역학의 예측이다. 그러나 완전한 사영에서는 볼 수 없는 정보(사전·사후 조건 기댓값)를 드러낸다는 점에서 측정 공준의 이상화를 넘어서는 실용적 도구다. 이것이 표준 공준을 대체하지는 않는다.

</details>

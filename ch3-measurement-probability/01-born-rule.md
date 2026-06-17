# ⚛️ 3.1. 보른 규칙 — 왜 확률은 진폭의 제곱인가

양자역학의 가장 수수께끼 같은 다리가 여기 있다. 힐베르트 공간의 벡터 $|\psi\rangle$ 는 복소수 진폭을 가지고 있고, 실험실의 측정 결과는 실수 확률로 드러난다. **보른 규칙** $P(a) = |\langle a|\psi\rangle|^2$ 은 그 다리다. 하지만 왜 하필 *제곱*인가? 선형, 네제곱, 지수가 아닌 이유는 무엇인가? 이 질문에 답하는 것이 이 문서의 목표다. 확률 보존, 유니터리 발전, 기저 독립성 — 이 세 조건이 논리적으로 제곱을 *강제*함을 유도한다.

---

## 🎯 핵심 질문

$|\langle a|\psi\rangle|^2$ 에서 왜 지수가 정확히 2인가? 진폭에서 확률로 가는 함수 $f(|\langle a|\psi\rangle|)$ 의 형태를 어떤 물리적 조건이 유일하게 결정하는가? 그리고 보른 규칙은 공준인가, 아니면 더 깊은 원리에서 유도될 수 있는가?

---

## 🌍 어디서 나타나나

보른 규칙은 양자역학의 모든 예측이 나오는 원천이다.

- **이중슬릿**: 슬릿 1과 슬릿 2를 통과하는 진폭의 합 $\langle x|\psi\rangle = \langle x|1\rangle\langle 1|\psi\rangle + \langle x|2\rangle\langle 2|\psi\rangle$ 에 제곱을 취하면 간섭항이 등장한다. 확률의 합이었다면 간섭은 없었다.
- **광자 편광**: 수직 편광 광자가 각도 $\theta$ 편광판을 통과할 확률 $\cos^2\theta$ (말뤼스 법칙) — 보른 규칙의 직접적 표현.
- **스핀 측정**: $z$ 방향 스핀-업 상태 $|+z\rangle$ 를 $x$ 방향으로 측정할 때 업/다운 확률 각 $\frac{1}{2}$ — $|\langle +x|+z\rangle|^2 = \frac{1}{2}$.
- **원자 전이율**: 원자가 특정 에너지 상태로 붕괴할 확률 진폭의 제곱이 스펙트럼 선 강도를 결정한다.
- **양자 암호**: BB84 프로토콜에서 도청자가 기저를 잘못 선택하면 오류가 생기는 것은 보른 규칙의 결과다.

---

## 🔍 직관의 함정

**"확률이니까 제곱일 것이다"** — 이것은 설명이 아니다. 복소수의 크기를 실수로 만드는 가장 간단한 방법이 제곱이라는 것은 사후 합리화다.

**"$|\psi|^2$ 은 파동의 세기다"** — 고전 파동의 에너지가 진폭 제곱에 비례한다는 유추다. 하지만 양자 파동함수는 고전 파동이 아니다. 이 유추는 올바른 방향을 가리키지만 논증이 아니다.

**"확률이 음수가 되면 안 되니까"** — 이것도 제곱을 정당화하지 않는다. $|\langle a|\psi\rangle|^4$ 도 항상 비음수다. 더 강한 조건이 필요하다.

**핵심 교정**: 제곱을 강제하는 것은 개별 측정 결과의 비음성이 아니라, **모든 가능한 측정 결과의 확률이 합산되어 1이 되어야 한다**는 조건 — 즉 확률 보존 — 과 **힐베르트 공간의 유니터리 구조**다.

---

## ⚙️ 제1원리 유도

### 단계 1 — 기본 설정

관측가능량 $\hat{A}$ 의 고유값 방정식:

$$\hat{A}|a_n\rangle = a_n|a_n\rangle, \quad \langle a_m|a_n\rangle = \delta_{mn}$$

상태 $|\psi\rangle$ 를 이 고유기저로 전개:

$$|\psi\rangle = \sum_n c_n|a_n\rangle, \quad c_n = \langle a_n|\psi\rangle$$

정규화: $\langle\psi|\psi\rangle = \sum_n |c_n|^2 = 1$.

### 단계 2 — 제약 조건 정리

측정 결과 $a_n$ 의 확률 $P(a_n)$ 은 세 조건을 만족해야 한다:

1. **비음성**: $P(a_n) \geq 0$
2. **완전합산**: $\sum_n P(a_n) = 1$ (어떤 결과든 반드시 하나가 나온다)
3. **기저 독립성**: 확률은 물리적 결과이므로 어떤 정규직교 기저를 사용해도 같아야 한다

진폭 $c_n = \langle a_n|\psi\rangle$ 에서 확률으로 가는 함수를 $P(a_n) = f(|c_n|)$ 로 놓자 (위상은 측정 불가이므로 $|c_n|$ 에만 의존).

### 단계 3 — 유니터리 불변성이 제곱을 강제

유니터리 변환 $\hat{U}$ 는 힐베르트 공간의 내적을 보존한다: $\langle\hat{U}\phi|\hat{U}\psi\rangle = \langle\phi|\psi\rangle$.

물리적 확률은 기저 선택에 무관하므로, 유니터리 변환으로 관련된 두 기저에서 $f$ 가 동일한 확률을 주어야 한다.

임의의 2차원 부분공간에서 생각하자. $|c_1|^2 + |c_2|^2 = 1$ 인 두 진폭이 있을 때, 유니터리 변환

$$|a_1'\rangle = \cos\theta|a_1\rangle + \sin\theta|a_2\rangle, \quad |a_2'\rangle = -\sin\theta|a_1\rangle + \cos\theta|a_2\rangle$$

로 새 기저를 만들면 $c_1' = \cos\theta\, c_1 + \sin\theta\, c_2$.

완전합산 조건:

$$f(|c_1|) + f(|c_2|) = 1 = f(|c_1'|) + f(|c_2'|)$$

### 단계 4 — 함수형 방정식의 해

$f$ 가 연속이고 $r = |c|$ 에 대한 단조 함수라 하면, 위 조건은

$$f(r_1) + f(r_2) = f(r_1') + f(r_2')$$

을 $r_1^2 + r_2^2 = 1$ 인 모든 $(r_1, r_2)$ 에 대해 성립시켜야 한다.

$r_1 = \cos\alpha$, $r_2 = \sin\alpha$ 로 매개변수화하고, 임의 회전에 대해 위 등식이 성립하려면 $f(r) = r^p$ 형태이어야 한다 (합을 보존하는 거듭제곱 함수).

완전합산 조건 $r_1^p + r_2^p = 1$ 이 $r_1^2 + r_2^2 = 1$ 인 *모든* $(r_1, r_2)$ 에 대해 성립하는 것은 $p = 2$ 일 때만 가능하다. ($p = 1$ 이면 $r_1 + r_2 = 1$ 이 되어야 하는데 $r_1 = r_2 = 1/\sqrt{2}$ 일 때 $\sqrt{2} \neq 1$. $p = 4$ 이면 $r_1 = 1, r_2 = 0$ 에서는 성립하나 $r_1 = r_2 = 1/\sqrt{2}$ 이면 $1/2 \neq 1$.)

따라서:

$$\boxed{P(a_n) = |c_n|^2 = |\langle a_n|\psi\rangle|^2}$$

### 단계 5 — 글리슨 정리 직관

글리슨 정리(1957)는 이 논증을 엄밀하게 완성한다. **차원이 3 이상인 힐베르트 공간**에서, 정규직교 기저의 원소들에 확률을 할당하는 모든 함수(측도 함수)는 반드시

$$P(a_n) = \text{tr}(\hat{\rho}|a_n\rangle\langle a_n|)$$

형태여야 한다 ($\hat{\rho}$ 는 밀도 연산자). 순수 상태 $\hat{\rho} = |\psi\rangle\langle\psi|$ 에 대입하면:

$$P(a_n) = \text{tr}(|\psi\rangle\langle\psi|\cdot|a_n\rangle\langle a_n|) = |\langle a_n|\psi\rangle|^2$$

글리슨 정리는 힐베르트 공간의 기하학 자체가 보른 규칙을 *강제*한다는 것을 보인다. 제곱은 가정이 아니라 내적 구조의 귀결이다.

$\square$

---

## 🧪 실험·관측 증거

**광자 편광 실험**: 편광각 $\theta$ 로 편광된 광자가 각도 0인 편광판을 통과할 확률 $\cos^2\theta$ — 보른 규칙의 직접 검증. 말뤼스의 법칙과 완전히 일치하며, 수백만 개의 광자로 통계적으로 확인된다.

**슈테른-게를라흐 연쇄 실험**: $z$ 방향으로 스핀-업 $|+z\rangle$ 을 선택한 후 $x$ 방향으로 재측정하면 $|+x\rangle$, $|-x\rangle$ 각각 50%가 나온다. $|\langle+x|+z\rangle|^2 = |\frac{1}{\sqrt{2}}|^2 = \frac{1}{2}$. 이를 다시 $z$ 방향으로 측정하면 다시 50:50. 보른 규칙의 반복적 확인.

**이중슬릿 간섭 패턴**: 확률 진폭의 간섭 $P(x) = |\langle x|1\rangle + \langle x|2\rangle|^2 = |\psi_1|^2 + |\psi_2|^2 + 2\text{Re}(\psi_1^*\psi_2)$ — 간섭항이 실험으로 정밀하게 확인된다. 확률을 더했다면 (간섭항 없이) $|\psi_1|^2 + |\psi_2|^2$ 가 나와 무늬가 없어야 한다.

**원자 스펙트럼 선 강도**: 전이 확률 $P_{i\to f} = |\langle f|\hat{H}'|i\rangle|^2 \cdot (\text{상태 밀도})$ 가 실험 스펙트럼 강도와 정확히 일치.

### 실험 1 — 보른 규칙: 스핀-½ 측정 통계

```python
import numpy as np
from scipy.stats import binom

rng = np.random.default_rng(42)

# 상태 설정: |+z⟩ = [1, 0], 측정 기저: |+x⟩ = [1,1]/√2, |-x⟩ = [1,-1]/√2
psi = np.array([1.0, 0.0], dtype=complex)       # |+z⟩

plus_x  = np.array([1, 1], dtype=complex) / np.sqrt(2)
minus_x = np.array([1, -1], dtype=complex) / np.sqrt(2)

# 보른 규칙 예측
p_plus  = abs(plus_x.conj() @ psi)**2   # |⟨+x|+z⟩|²
p_minus = abs(minus_x.conj() @ psi)**2  # |⟨-x|+z⟩|²
print(f"보른 규칙 예측: P(+x) = {p_plus:.4f},  P(-x) = {p_minus:.4f}")
print(f"합산 검증:      P(+x) + P(-x) = {p_plus + p_minus:.6f}  (반드시 1)")

# 앙상블 시뮬레이션: N회 측정
N = 100_000
outcomes = rng.random(N) < p_plus          # True = +x 결과
freq_plus  = outcomes.mean()
freq_minus = 1 - freq_plus

print(f"\n측정 {N:,}회 실험:")
print(f"  +x 빈도 = {freq_plus:.4f}  (예측: {p_plus:.4f})")
print(f"  -x 빈도 = {freq_minus:.4f}  (예측: {p_minus:.4f})")

# 95% 신뢰구간 (이항 분포)
ci_lo, ci_hi = binom.interval(0.95, N, p_plus)
print(f"  95% CI: [{ci_lo/N:.4f}, {ci_hi/N:.4f}]  ← 관측값 {freq_plus:.4f} 포함: "
      f"{ci_lo/N <= freq_plus <= ci_hi/N}")

# 일반화: 임의 각도 θ에 대한 P(+n) 검증
print("\n임의 회전 방향 n̂(θ) 측정:")
for theta in [0, np.pi/6, np.pi/4, np.pi/3, np.pi/2]:
    n_plus = np.array([np.cos(theta/2), np.sin(theta/2)], dtype=complex)
    p_pred = abs(n_plus.conj() @ psi)**2
    outcomes_th = rng.random(10_000) < p_pred
    p_obs = outcomes_th.mean()
    print(f"  θ={np.degrees(theta):5.1f}°: 예측={p_pred:.4f}, 관측={p_obs:.4f}, "
          f"cos²(θ/2)={np.cos(theta/2)**2:.4f}")
```

### 실험 2 — 이중슬릿 간섭: 확률 진폭 합산 vs 확률 합산

```python
import numpy as np

# 슬릿 설정
x = np.linspace(-5, 5, 2000)
d = 1.0    # 슬릿 간격
lam = 0.5  # 파장 (드브로이 λ = h/p)
sigma = 0.3  # 슬릿 폭

# 두 슬릿의 진폭 (가우스 근사)
psi1 = np.exp(-(x - d/2)**2 / (2*sigma**2)) * np.exp(1j * 2*np.pi*x / lam)
psi2 = np.exp(-(x + d/2)**2 / (2*sigma**2)) * np.exp(1j * 2*np.pi*x / lam)

# 보른 규칙: 진폭을 합산한 후 제곱
P_quantum    = np.abs(psi1 + psi2)**2   # |ψ₁ + ψ₂|² — 간섭 포함
# 고전 가정: 확률을 합산 (간섭 없음)
P_classical  = np.abs(psi1)**2 + np.abs(psi2)**2  # |ψ₁|² + |ψ₂|² — 간섭 없음

# 정규화
dx = x[1] - x[0]
P_quantum   /= P_quantum.sum() * dx
P_classical /= P_classical.sum() * dx

# 간섭항 추출
interference = P_quantum - P_classical
print(f"간섭항 최댓값: {interference.max():.4f}")
print(f"간섭항 최솟값: {interference.min():.4f}")
print(f"간섭항 적분  : {interference.sum()*dx:.6f}  (0이어야 함 — 에너지 보존)")

# 가시도(visibility) = 간섭 명암비
V = (P_quantum.max() - P_quantum.min()) / (P_quantum.max() + P_quantum.min())
print(f"간섭 가시도   : {V:.4f}  (1=완전 간섭, 0=간섭 없음)")

# 보른 규칙 확률 보존 검증
print(f"\n보른 규칙 적분: {P_quantum.sum()*dx:.6f}  (=1 이어야 함)")
print(f"고전 확률 적분: {P_classical.sum()*dx:.6f}  (=1 이어야 함)")
print("→ 두 경우 모두 확률이 보존되지만, 양자(간섭)만 실험 무늬를 재현")
```

---

## 🔬 경계

**글리슨 정리의 차원 제한**: 글리슨 정리는 차원 $\geq 3$ 에서만 성립한다. 2차원 힐베르트 공간(스핀-½ 단독)에서는 이론적으로 보른 규칙과 다른 확률 할당이 가능하다. 2차원에서의 정당화는 추가 논증이 필요하다.

**단일 사건과 앙상블**: 보른 규칙은 동일한 준비 과정을 반복한 앙상블의 *빈도*로 검증된다. 단일 측정 결과 자체는 확률적이다. 단일 사건에 대한 확률의 의미(빈도론 vs 베이즈론)는 해석 논쟁의 영역이다.

**연속 스펙트럼**: 위치 $\hat{x}$ 처럼 연속 고유값을 가지는 경우, 확률은 확률 밀도 $P(x) = |\psi(x)|^2$ 로 수정된다. 유한 구간의 확률은 $\int_a^b |\psi(x)|^2 dx$. 수학적으로는 리스 표현 정리로 처리된다.

**측정 문제와의 접촉**: 보른 규칙은 "측정이 일어났을 때" 확률을 준다. 하지만 측정이 언제 일어나는지, 유니터리 발전이 어떻게 확률적 결과로 이어지는지는 미해결이다 (→ Ch3-05).

---

## 🧬 횡단 원리

**최소 정보 원리**: 보른 규칙은 힐베르트 공간의 내적 구조에서 *필연적으로* 나온다. 이것은 대칭에서 보존량이 나오는 뇌터 정리와 같은 구조다 — 공간(힐베르트 공간)의 기하학이 물리 법칙(확률 규칙)을 강제한다.

**정보 이론**: 보른 규칙의 확률은 섀넌 엔트로피 $S = -\sum_n P(a_n)\ln P(a_n)$ 의 최솟값(순수 상태)과 최댓값(최대 혼합 상태)을 정의한다. 양자 정보론의 기초.

**경로적분과의 연결**: 파인만의 경로적분 $K = \int \mathcal{D}x\, e^{iS[x]/\hbar}$ 에서 전이 진폭을 계산하고 제곱을 취하면 전이 확률이 된다 — 보른 규칙은 경로적분의 해석에서도 필수다 (→ Ch6-05).

---

## 🪜 창발

**양자 광학**: 레이저 광자의 코히런트 상태에서 포크 상태로의 사영 — 광자 수 측정 확률이 푸아송 분포를 따르는 것이 보른 규칙의 직접적 결과.

**양자 컴퓨팅**: 큐비트 $|\psi\rangle = \alpha|0\rangle + \beta|1\rangle$ 를 측정하면 $|0\rangle$ 이 확률 $|\alpha|^2$, $|1\rangle$ 이 확률 $|\beta|^2$ 로 나온다. 쇼어 알고리즘, 그로버 알고리즘의 확률 증폭이 보른 규칙 위에 세워진다 (→ quantum-information-distilled).

**밀도 행렬과 개방 계**: 보른 규칙은 혼합 상태 $\hat{\rho} = \sum_i p_i|\psi_i\rangle\langle\psi_i|$ 로 일반화된다: $P(a_n) = \text{tr}(\hat{\rho}|a_n\rangle\langle a_n|)$. 결잃음과 개방 양자 계 이론의 토대 (→ entanglement-measurement-distilled).

**장론**: 양자장론에서 S행렬 원소의 절댓값 제곱이 산란 단면적을 준다 — 보른 규칙이 입자물리학의 실험 예측으로 이어진다 (→ quantum-field-theory-distilled).

---

## 📐 예측·반증

| 예측 | 정량적 값 | 반증 조건 |
|------|-----------|-----------|
| 스핀-½ 측정 통계 | $P(\pm x\,|\,+z) = \frac{1}{2}$ | 통계적으로 $\frac{1}{2}$ 에서 유의미하게 벗어나면 |
| 말뤼스 법칙 | $P(\theta) = \cos^2\theta$ | $P \neq \cos^2\theta$ 이면 |
| 이중슬릿 간섭 무늬 가시도 | $V = 1$ (완전 가간섭) | 가시도가 이론보다 낮으면 (결잃음의 증거) |
| 글리슨: 3차원 이상에서 유일성 | $P = |\langle\cdot|\psi\rangle|^2$ 만 허용 | 다른 확률 할당이 실험으로 확인되면 |
| 간섭항의 에너지 보존 | $\int (P_q - P_c)\,dx = 0$ | 적분이 0이 아니면 |

---

## 🤔 다음 질문

보른 규칙은 측정 *결과*의 확률을 준다. 하지만 측정이 일어나면 상태는 어떻게 되는가? 결과 $a_n$ 을 얻은 후 계는 $|a_n\rangle$ 에 있다 — 이것이 **붕괴**다. 이 붕괴는 어떤 수학적 연산인가, 반복 측정에서 무슨 일이 일어나는가, 그리고 이것이 공준인가 아니면 더 깊은 것에서 나오는가 — 다음 문서에서 **측정 공준**과 **사영 연산자**를 살펴본다.

→ [측정 공준](./02-measurement-postulate.md): 사영·붕괴의 수학적 구조와 반복 측정의 재현성

---

🧩 **Principle** — 힐베르트 공간의 내적 구조와 확률 보존(유니터리 불변성)이 $P(a) = |\langle a|\psi\rangle|^2$ — 제곱을 유일하게 강제한다(글리슨 정리).

🔬 **Boundary** — 2차원에서는 글리슨 정리가 성립하지 않으며, 단일 사건의 확률 해석(빈도론 vs 베이즈론)과 측정이 언제 일어나는지는 미해결이다.

🪜 **Emergence** — 보른 규칙은 큐비트 측정(양자 컴퓨팅), 광자 검출(양자 광학), S행렬 산란 단면적(양자장론), 밀도행렬(결잃음 이론)로 확장되며 실험의 모든 예측을 떠받친다.

---

<div align="center">

[◀ 이전: 양자 중첩의 실험](../ch2-states-superposition/05-superposition-experiments.md) · [🏠 README](../README.md) · [다음: 측정 공준 ▶](./02-measurement-postulate.md)

</div>

---

## 📝 연습문제

**문제 1 (기초)** — 상태 $|\psi\rangle = \frac{1}{\sqrt{3}}|+z\rangle + \sqrt{\frac{2}{3}}|-z\rangle$ 에서 $z$ 방향 스핀을 측정할 때 $+\hbar/2$ 를 얻을 확률을 구하고, 정규화를 확인하라.

<details>
<summary>해설</summary>

$P(+z) = |\langle+z|\psi\rangle|^2 = \left|\frac{1}{\sqrt{3}}\right|^2 = \frac{1}{3}$

$P(-z) = |\langle-z|\psi\rangle|^2 = \left|\sqrt{\frac{2}{3}}\right|^2 = \frac{2}{3}$

완전합산: $P(+z) + P(-z) = \frac{1}{3} + \frac{2}{3} = 1$ $\checkmark$

정규화: $\langle\psi|\psi\rangle = \frac{1}{3} + \frac{2}{3} = 1$ $\checkmark$

</details>

---

**문제 2 (심화)** — $f(|c_n|) = |c_n|^p$ 라 할 때, 완전합산 $\sum_n |c_n|^p = 1$ 이 $\sum_n |c_n|^2 = 1$ 을 만족하는 모든 $(c_n)$ 에 대해 성립하려면 $p = 2$ 임을 증명하라.

<details>
<summary>해설</summary>

2차원 경우: $|c_1|^2 + |c_2|^2 = 1$ 로 $c_1 = \cos\theta$, $c_2 = \sin\theta$ (실수로 WLOG).

조건: $\cos^p\theta + \sin^p\theta = 1$ 이 모든 $\theta \in [0, \pi/2]$ 에 대해 성립.

$\theta = \pi/4$ 대입: $2 \cdot (1/\sqrt{2})^p = 1 \Rightarrow 2^{1-p/2} = 1 \Rightarrow p = 2$.

역으로 $p = 2$ 이면 $\cos^2\theta + \sin^2\theta = 1$ (피타고라스) — 모든 $\theta$ 에 성립. $\square$

$p \neq 2$ 이면 일반 $\theta$ 에서 조건이 깨진다 (예: $p = 1$, $\theta = \pi/4$: $\sqrt{2} \neq 1$).

</details>

---

**문제 3 (논문 비평)** — 글리슨(1957)의 원 논문은 3차원 이상의 힐베르트 공간에서 프레임 함수(frame function)가 보른 규칙을 강제함을 증명했다. 하지만 케이브스, 후크, 샤크(2004)는 "글리슨 정리는 이미 확률론적 프레임을 가정한다"고 비판한다. 이 비판이 타당한지, 그리고 보른 규칙을 순수하게 유도할 수 있는지 서술하라.

<details>
<summary>해설</summary>

케이브스 등의 비판 핵심: 글리슨 정리는 "프레임 함수" — 즉 정규직교 기저에 실수를 할당하는 함수가 합산 조건을 만족한다는 것 — 를 전제한다. 이 전제 자체가 이미 확률론적 구조를 암묵적으로 가정하므로 순환 논증의 위험이 있다.

반론: 글리슨 정리의 전제는 "어떤 값을 할당한다"는 것이지 "그것이 확률이다"가 아니다. 힐베르트 공간의 기하학이 그 할당을 $\text{tr}(\hat{\rho}P)$ 형태로 *강제*하는 것이 정리의 내용이다. 물리적 가정은 최소화되어 있다.

결론: 보른 규칙은 완전히 "가정 없이" 유도될 수 없다 — 힐베르트 공간을 쓰기로 결정한 순간 이미 구조적 전제가 있다. 하지만 글리슨 정리는 그 전제에서 보른 규칙이 *유일하게* 나온다는 것을 보이며, 이것은 물리학에서 가장 강력한 형태의 "강제"다. "이 규칙이 왜 제곱인가"에 대한 현재 가장 깊은 답이다.

</details>

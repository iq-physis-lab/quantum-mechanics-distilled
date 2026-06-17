# ⚛️ 5. 양자역학의 충격

양자역학은 물리적 세계에 대한 이전의 모든 가정에 도전한다. 결정론, 실재론, 국소성 — 뉴턴 이후 물리학이 당연시해온 세 가지 철학적 기둥 중 적어도 하나는 포기해야 한다. 이것은 단순히 새로운 방정식을 배우는 문제가 아니라, 세계를 이해하는 방식 자체를 바꾸는 것이다.

---

## 🎯 핵심 질문

양자역학이 강제하는 세계관의 변화는 무엇인가? 결정론·실재론·국소성 중 무엇을 포기하면 양자역학과 일관된 세계 그림을 가질 수 있는가? 벨 부등식은 이 선택을 어떻게 실험 가능한 질문으로 만들었는가? 그리고 이 레포 전체에서 다루는 양자역학의 구조적 지도는 무엇인가?

---

## 🌍 어디서 나타나나

- **EPR 역설 (1935)**: 아인슈타인-포돌스키-로젠이 제안한 사고 실험. 멀리 떨어진 두 입자의 측정이 즉각 상관되는 것은 "국소적 숨은 변수"가 없으면 불가능하다고 주장.
- **벨 부등식 (1964)**: 존 벨이 EPR를 실험 가능한 형태로 만들었다. 국소 실재론이 맞다면 측정 상관관계가 특정 부등식을 만족해야 한다.
- **아스페 실험 (1982)**: 광자 쌍으로 벨 부등식이 깨짐을 처음 실험적으로 확인. 이후 더 엄밀한 실험들(루프홀 자유, 2015~)이 결론을 확정.
- **슈뢰딩거의 고양이 (1935)**: 거시 물체가 "살아있음 + 죽어있음"의 중첩에 있다는 역설. 측정 문제의 직관적 형식화.
- **코펜하겐 vs 다세계 vs 봄-드브로이**: 양자역학의 수학에는 합의가 있지만, 그 해석에는 여전히 논쟁이 있다.

---

## 🔍 직관의 함정

**함정 1 — "양자역학은 아직 완성되지 않았다"**: 양자역학의 수학적 구조(슈뢰딩거 방정식, 보른 규칙, 힐베르트 공간)는 지난 100년간 단 한 번도 실험적으로 반증되지 않았다. "완성되지 않았다"는 것은 수학이 틀렸다는 게 아니라 *해석*이 미해결이라는 뜻이다.

**함정 2 — "아인슈타인이 틀렸고 보어가 옳았다"**: 이것은 단순화다. 아인슈타인은 양자역학의 *수학적 예측*이 틀렸다고 주장한 것이 아니라, 그것이 *완전한 기술*이 아니라고 주장했다. 벨 부등식이 깨졌다는 것은 "국소 숨은 변수 이론"이 틀렸다는 것이지, 아인슈타인의 모든 직관이 틀렸다는 것은 아니다.

**함정 3 — "벨 부등식이 깨졌으므로 비국소성이 증명됐다"**: 더 정확하게는: 국소 실재론이 틀렸다. 그러나 비국소성(신호의 초광속 전달)은 여전히 없다 — 벨 상관관계는 정보를 더 빠르게 전달하는 데 사용할 수 없다(no-signaling theorem).

**함정 4 — "측정이 파동함수를 붕괴시킨다는 것이 증명됐다"**: 붕괴는 하나의 *해석*이다. 다세계 해석에서는 붕괴가 일어나지 않고, 관측자가 포함된 전체 시스템이 유니터리하게 발전한다. 어느 쪽이 "실제로" 일어나는지는 현재 물리학의 미해결 문제다.

---

## ⚙️ 제1원리 유도

### 벨 부등식의 유도

두 입자가 반대 방향으로 날아가 각각 앨리스(A)와 밥(B)에게 간다. 각 측정자는 스핀을 임의의 방향으로 측정할 수 있고 결과는 $\pm 1$이다.

**국소 숨은 변수 가설**: 측정 전에 각 입자는 숨은 변수 $\lambda$에 의해 완전히 결정되어 있다. 앨리스가 방향 $\hat{a}$로 측정하면 결과 $A(\hat{a}, \lambda) = \pm 1$, 밥이 $\hat{b}$로 측정하면 $B(\hat{b}, \lambda) = \pm 1$. 결과는 서로의 측정 설정에 의존하지 않는다 (국소성).

측정 상관관계:

$$E(\hat{a}, \hat{b}) = \int \rho(\lambda)\, A(\hat{a}, \lambda)\, B(\hat{b}, \lambda)\, d\lambda$$

세 방향 $\hat{a}, \hat{b}, \hat{c}$에 대해, CHSH 부등식(Clauser, Horne, Shimony, Holt, 1969):

$$S = |E(\hat{a}, \hat{b}) - E(\hat{a}, \hat{b}') + E(\hat{a}', \hat{b}) + E(\hat{a}', \hat{b}')| \leq 2$$

이것이 **CHSH 부등식**이다. $\square$ (국소 숨은 변수 이론의 예측)

**양자역학의 예측**: 얽힌 싱글릿 상태 $|\Phi^-\rangle = \frac{1}{\sqrt{2}}(|01\rangle - |10\rangle)$에서

$$E(\hat{a}, \hat{b}) = -\hat{a}\cdot\hat{b} = -\cos\theta_{ab}$$

최적의 측정 방향 선택(각도 45° 간격)으로

$$S_\text{QM} = 2\sqrt{2} \approx 2.828$$

이것은 고전 한계 $S \leq 2$를 명확히 위반한다. **틴지어트-치레오손 한계**: $S_\text{QM} \leq 2\sqrt{2}$. $\square$

아스페 실험(1982)과 이후의 루프홀-자유 실험들(Hensen et al. 2015, Giustina et al. 2015, Shalm et al. 2015)은 모두 $S > 2$를 측정했으며, 이는 국소 숨은 변수 이론이 자연을 올바르게 기술하지 못함을 보인다.

---

### 결정론·실재론·국소성: 무엇을 포기해야 하는가

EPR 논증의 구조:

**전제 1 (국소성)**: 공간적으로 분리된 시스템에서의 측정은 서로에게 즉각적인 물리적 영향을 주지 않는다.

**전제 2 (실재론)**: 측정 전에 물리량은 객관적으로 정해진 값을 가진다.

**전제 3 (완전성)**: 양자역학이 물리적 실재를 완전하게 기술한다.

EPR: 전제 1과 2에서 출발하면 어떤 "완전한 이론"은 양자역학보다 더 많은 것(숨은 변수)을 기술해야 한다 → 양자역학은 불완전하다.

벨: EPR의 숨은 변수 이론이 만족해야 할 조건(벨 부등식)이 있으며, 양자역학은 이를 위반한다.

실험: 벨 부등식이 실제로 위반됨 → 국소 숨은 변수 이론은 틀렸다.

결론 — 세 가지 선택:

| 포기할 것 | 해석 | 결과 |
|----------|------|------|
| **결정론** | 코펜하겐(표준) | 미래는 원리적으로 예측 불가. 확률이 근본. |
| **실재론** | 코펜하겐(강한 버전) | 측정 전 물리량은 "값이 없다". 관측이 실재를 창조한다. |
| **국소성** | 드브로이-봄 | 비국소 파일럿 파가 입자를 인도. 결정론적이나 비국소적. |
| **없음** | 다세계 | 모든 결과가 실현된다. 분기하는 세계들. 완전한 실재론+결정론+유니터리. |

어느 것도 완전히 만족스럽지 않다 — 이것이 양자역학의 진정한 충격이다. $\square$

---

### 유니터리 발전 vs 측정 붕괴: 두 법칙의 충돌

양자역학은 두 가지 발전 법칙을 가진다:

**법칙 1 — 유니터리 발전**: 측정이 없을 때, 상태는 슈뢰딩거 방정식을 따라 유니터리하게 발전한다:

$$i\hbar\frac{\partial}{\partial t}|\psi\rangle = \hat{H}|\psi\rangle$$

이 발전은 **결정론적**, **가역적**, **선형적**이다.

**법칙 2 — 측정 붕괴**: 측정이 일어나면, 상태 $|\psi\rangle = \sum_n c_n |a_n\rangle$이 고유값 $a_n$을 가진 고유상태 $|a_n\rangle$으로 확률 $|c_n|^2$으로 "붕괴"한다.

이 과정은 **확률론적**, **비가역적**, **비선형적**이다.

이 두 법칙의 충돌이 **측정 문제**다. "측정"은 어떻게 정의되는가? 어디서 유니터리 발전이 끝나고 붕괴가 시작되는가? 이 경계가 어디에 있는가?

$$|\psi_\text{시스템}\rangle \otimes |\text{준비}\rangle_\text{측정장치} \xrightarrow{\hat{H}_\text{상호작용}} \sum_n c_n |a_n\rangle \otimes |M_n\rangle_\text{측정장치}$$

이것은 *얽힌 상태*이며, 유니터리 발전은 이것을 하나의 결과로 붕괴시키지 않는다 — 모든 가능성이 중첩으로 남는다. 이 역설이 **폰 노이만 사슬**이다.

**결잃음(decoherence)**: 측정 장치가 환경(수많은 자유도)과 얽히면, 계산 가능한 관측량에서 간섭항이 급속히 사라진다. 결잃음은 측정 문제를 "해결"하지는 않지만 — 순수 상태가 혼합 상태로 보이게 한다 — 왜 거시 세계가 고전적으로 보이는지를 설명한다. $\square$

---

### 레포 전체 로드맵

Chapter 1에서 우리는 고전물리학의 네 균열(흑체·광전·원자·비열)에서 출발해 플랑크·아인슈타인·보어의 첫 답, 드브로이 물질파, 이중슬릿의 핵심 미스터리까지 왔다.

이제 더 깊은 구조가 필요하다:

**Chapter 2 (상태와 중첩)**: 양자 상태는 힐베르트 공간의 벡터다. 중첩은 "동시에 둘"이 아니라 *측정 전 무규정*이다. 에르미트 연산자가 측정가능량을 기술한다.

**Chapter 3 (측정과 확률)**: 보른 규칙 $P(a) = |\langle a|\psi\rangle|^2$는 왜 진폭의 제곱인가? 사영 측정, 기댓값, 분산. 측정 문제의 씨앗.

**Chapter 4 (불확정성과 대칭)**: $[\hat{x}, \hat{p}] = i\hbar$ → $\Delta x \Delta p \geq \hbar/2$. 이것은 측정 교란이 아니라 상태의 성질이다. 포아송 괄호의 양자 승격. 뇌터의 양자판.

**Chapter 5 (슈뢰딩거 방정식)**: 어디서 오는가? 해밀턴-야코비의 양자 확장. 경계조건이 이산 에너지를 강제한다 — 이것이 양자화의 진짜 이유다.

**Chapter 6 (동역학과 근사)**: 시간발전, 섭동론, 변분법, WKB, 경로적분.

**Chapter 7 (종합)**: 수치 실험으로 모든 것을 확인. 에렌페스트로 고전 극한. 해석의 지형도. 다음 레이어로의 발사대.

---

## 🧪 실험·관측 증거

**벨 부등식 실험의 역사**:

| 실험 | 연도 | $S$ 측정값 | 고전 한계 | 루프홀 |
|------|------|-----------|----------|--------|
| 프리드먼-클라우저 | 1972 | $S > 2$ | 닫히지 않음 | 검출 효율, 국소성 |
| 아스페 등 | 1982 | $S = 2.697 \pm 0.015$ | 위반 | 국소성 루프홀 |
| 바이스 등 (원거리) | 1998 | $S > 2$ | 위반 | 검출 효율 |
| Hensen 등 (NV 센터) | 2015 | $S = 2.42 \pm 0.20$ | 위반 | 루프홀-자유 |
| Giustina 등 | 2015 | $S > 2$ | 위반 | 루프홀-자유 |
| Shalm 등 | 2015 | $S > 2$ | 위반 | 루프홀-자유 |

2022년 노벨물리학상은 아스페, 클라우저, 차일링거에게 수여됐다 — 벨 부등식 위반 실험과 양자 정보 연구에서의 공로로.

**슈뢰딩거 고양이의 실험적 근사**: SQUID(초전도 양자 간섭 소자)에서 수십억 개의 전자가 동시에 시계 방향과 반시계 방향으로 흐르는 중첩 상태를 실현했다(Friedman et al., 2000). 물론 결잃음 때문에 수명이 매우 짧다.

---

## 🔬 경계

- **벨 부등식 위반 후의 선택**: 국소 숨은 변수 이론은 불가능하지만, "숨은 변수 이론"이 모두 불가능한 것은 아니다. 드브로이-봄 이론은 비국소 숨은 변수 이론이며 모든 양자역학적 예측을 재현한다.
- **"신호 없는 비국소성"의 한계**: 얽힘이 즉각적인 상관을 낳지만, 이것을 이용해 초광속으로 정보를 전달할 수 없다. "비국소성"과 "비국소적 신호 전달"은 다르다.
- **측정 문제의 현재**: 결잃음이 많은 것을 설명하지만, "어떤 결과가 실현되는가"의 선택은 여전히 설명하지 못한다. 이것이 진정한 미해결 문제다.
- **양자역학과 중력**: 일반상대성이론(중력)과 양자역학을 통합하는 완전한 이론(양자중력)은 아직 없다. 플랑크 스케일($10^{-35}$ m, $10^{-43}$ s)에서 두 이론이 충돌한다.

---

## 🧬 횡단 원리

- **비국소성과 상대성**: 벨 상관관계는 빛보다 빠르게 작동하는 것처럼 보이지만, 정보는 초광속으로 전달되지 않는다. 양자역학과 특수상대성의 화해는 양자장론에서 이루어진다(QFT).
- **얽힘과 정보**: EPR 상관관계는 "얽힌" 두 입자 사이의 비고전적 상관이다. 이것이 양자 정보(quantum information-distilled)의 핵심 자원이 된다 — 양자 암호, 양자 순간이동, 양자 컴퓨팅.
- **대칭과 보존**: 벨 부등식 위반 양은 정확히 코사인 함수 $\cos\theta$로 기술된다 — 이것은 회전 대칭(SU(2))의 직접적 귀결이다. 대칭이 예측을 결정한다(Ch4-03~05).

---

## 🪜 창발

- **양자정보 → 양자 컴퓨팅**: 벨 부등식의 위반이 보여주는 얽힘의 비고전적 특성은 쇼어 알고리즘(소인수분해), 그로버 알고리즘(검색)에서 사용된다. 얽힘은 고전 컴퓨터가 흉내낼 수 없는 계산 자원이다.
- **결잃음 → 고전 세계**: 왜 우리의 일상 세계는 고전적으로 보이는가? 결잃음이 답의 일부다. 환경과의 얽힘이 간섭항을 소멸시켜 상태가 "효과적으로" 고전적 혼합으로 보이게 한다(entanglement-measurement-distilled).
- **측정 문제 → 의식과 물리학**: 측정에서 "관측자"의 역할은 무엇인가? 이것은 물리학과 철학의 경계에 있는 질문이다. 많은 물리학자들이 의식이 물리적 붕괴를 유발한다는 주장을 거부하지만, 측정의 정확한 정의는 여전히 논쟁 중이다.
- **양자중력**: 플랑크 스케일에서 공간-시간 자체가 양자적일 수 있다. 블랙홀 정보 역설(호킹 복사가 정보를 보존하는가?)은 양자역학과 중력의 경계에서 나타나는 미해결 문제다(L4 astrophysics).

---

## 📐 예측·반증

1. **CHSH 부등식**: 국소 실재론 → $S \leq 2$. 양자역학 → $S \leq 2\sqrt{2} \approx 2.828$. 이미 실험적으로 국소 실재론이 반증됨.
2. **no-signaling theorem**: 벨 상관관계는 초광속 신호 전달에 사용될 수 없다 → 측정 결과의 통계가 상대방의 선택에 의존하지 않는다. 반증 가능하며, 지금까지 반증되지 않았다.
3. **결잃음 시간 스케일**: 물체의 크기가 클수록 결잃음이 빠르다. $\tau_D \sim \tau_\text{therm} (x_\text{therm}/\Delta x)^2$ (슐로스하우어의 공식). 원리적으로 검증 가능.
4. **슈뢰딩거 방정식의 선형성**: 비선형 수정이 있다면 EPR 상관관계가 달라질 것이다. 지금까지 어떤 비선형성도 발견되지 않았다.

---

## 🤔 다음 질문

Chapter 1이 "고전이 실패한 곳"을 가르쳐 주었다면, Chapter 2부터는 *대안적 이론*의 구조를 쌓는다. 양자 상태는 무엇인가? 힐베르트 공간, 상태벡터, 중첩, 에르미트 연산자 — 이것들이 어떻게 새로운 물리적 언어를 형성하는가?

그리고 이 레포 전체를 관통하는 질문이 남는다: **세계는 왜 이산적인가?** — 에너지의 이산성은 고전 실패에서 시작해 드브로이 물질파를 거쳐 경계조건이 강제하는 이산 모드(Ch5)에서 그 진짜 이유를 찾는다.

그리고 더 깊은 질문: **붕괴는 법칙인가 근사인가?** — 이것은 Ch3-05, Ch7-06, 그리고 entanglement-measurement-distilled로 이어지는 물리학 최대의 미해결 문제다.

---

### 실험 1 — 벨 부등식 시뮬레이션: 국소 실재론 vs 양자역학

```python
import numpy as np
import matplotlib.pyplot as plt

rng = np.random.default_rng(42)

def quantum_correlation(theta_a, theta_b, n_trials=100000):
    """
    싱글릿 상태 |Φ⁻⟩의 스핀 상관: E(a,b) = -cos(θ_a - θ_b)
    """
    angle_diff = theta_a - theta_b
    return -np.cos(angle_diff)

def local_hidden_variable_correlation(theta_a, theta_b, n_trials=100000):
    """
    국소 숨은 변수 모형 시뮬레이션
    각 입자가 숨은 방향 λ를 공유한다고 가정
    결과: A(a,λ) = sign(cos(a-λ)), B(b,λ) = -sign(cos(b-λ))
    """
    lam = rng.uniform(0, 2*np.pi, n_trials)
    A = np.sign(np.cos(theta_a - lam))
    B = -np.sign(np.cos(theta_b - lam))
    return np.mean(A * B)

# CHSH 실험 설정
# 각도: a=0, a'=π/4, b=π/8, b'=3π/8
a, a2 = 0, np.pi/4
b, b2 = np.pi/8, 3*np.pi/8

# 양자역학 상관
E_QM_ab = quantum_correlation(a, b)
E_QM_ab2 = quantum_correlation(a, b2)
E_QM_a2b = quantum_correlation(a2, b)
E_QM_a2b2 = quantum_correlation(a2, b2)
S_QM = abs(E_QM_ab - E_QM_ab2 + E_QM_a2b + E_QM_a2b2)

# 국소 숨은 변수
E_LHV_ab = local_hidden_variable_correlation(a, b)
E_LHV_ab2 = local_hidden_variable_correlation(a, b2)
E_LHV_a2b = local_hidden_variable_correlation(a2, b)
E_LHV_a2b2 = local_hidden_variable_correlation(a2, b2)
S_LHV = abs(E_LHV_ab - E_LHV_ab2 + E_LHV_a2b + E_LHV_a2b2)

print(f"CHSH 부등식 (S ≤ 2):")
print(f"  국소 숨은 변수: S = {S_LHV:.3f} ≤ 2")
print(f"  양자역학:       S = {S_QM:.3f} > 2 (티치렐슨 한계: 2√2 = {2*np.sqrt(2):.3f})")

fig, axes = plt.subplots(1, 3, figsize=(16, 5))

# 왼쪽: 상관관계 vs 각도
ax = axes[0]
angle_diff = np.linspace(0, 2*np.pi, 300)
E_QM = -np.cos(angle_diff)
# LHV 모형 시뮬레이션
E_LHV_curve = np.array([local_hidden_variable_correlation(0, phi, 50000)
                          for phi in angle_diff])

ax.plot(np.degrees(angle_diff), E_QM, '#6366f1', lw=2.5, label='양자역학')
ax.plot(np.degrees(angle_diff), E_LHV_curve, 'tomato', lw=2, ls='--',
        label='국소 숨은 변수 (삼각파)')
ax.set_xlabel('측정 각도차 (°)', fontsize=11)
ax.set_ylabel('스핀 상관 E(θ)', fontsize=11)
ax.set_title('싱글릿 상태 스핀 상관관계', fontsize=11)
ax.legend(fontsize=10)
ax.grid(alpha=0.3)
ax.axhline(0, color='black', lw=0.8)

# 중앙: CHSH 최적 각도에서 S값 비교
ax2 = axes[1]

categories = ['E(a,b)', 'E(a,b\')', 'E(a\',b)', 'E(a\',b\')']
E_QM_vals = [E_QM_ab, E_QM_ab2, E_QM_a2b, E_QM_a2b2]
E_LHV_vals = [E_LHV_ab, E_LHV_ab2, E_LHV_a2b, E_LHV_a2b2]

x_pos = np.arange(len(categories))
w = 0.35
bars1 = ax2.bar(x_pos - w/2, E_QM_vals, w, color='#6366f1', alpha=0.8, label='양자역학')
bars2 = ax2.bar(x_pos + w/2, E_LHV_vals, w, color='tomato', alpha=0.8, label='국소 숨은 변수')
ax2.set_xticks(x_pos)
ax2.set_xticklabels(categories, fontsize=10)
ax2.set_ylabel('상관 E', fontsize=11)
ax2.set_title('CHSH 각 항목 상관', fontsize=11)
ax2.legend(fontsize=10)
ax2.set_ylim(-1.2, 1.2)
ax2.axhline(0, color='black', lw=0.8)
ax2.grid(alpha=0.3, axis='y')

# 오른쪽: S값 비교
ax3 = axes[2]
S_values = {'국소 실재론\n한계 (S=2)': 2.0,
            '국소 숨은 변수\n모형': S_LHV,
            '양자역학\n(이론)': S_QM,
            '티치렐슨\n한계 (2√2)': 2*np.sqrt(2),
            '아스페 실험\n(1982)': 2.697}
colors_s = ['gray', 'tomato', '#6366f1', '#10b981', '#f59e0b']

bars = ax3.bar(range(len(S_values)), list(S_values.values()),
               color=colors_s, alpha=0.8)
ax3.axhline(2.0, color='red', lw=2, ls='--', label='고전 한계 S=2')
ax3.axhline(2*np.sqrt(2), color='green', lw=2, ls=':', label=f'티치렐슨 S=2√2={2*np.sqrt(2):.3f}')
ax3.set_xticks(range(len(S_values)))
ax3.set_xticklabels(list(S_values.keys()), fontsize=8)
ax3.set_ylabel('CHSH 값 S', fontsize=11)
ax3.set_title('CHSH 부등식: 고전 한계 위반', fontsize=11)
ax3.legend(fontsize=9)
ax3.set_ylim(0, 3)
ax3.grid(alpha=0.3, axis='y')

for bar, val in zip(bars, S_values.values()):
    ax3.text(bar.get_x() + bar.get_width()/2., val + 0.03,
             f'{val:.2f}', ha='center', va='bottom', fontsize=9)

plt.tight_layout()
plt.savefig('bell_inequality.png', dpi=150, bbox_inches='tight')
plt.show()
```

---

### 실험 2 — 결잃음 시뮬레이션: 왜 거시 세계는 고전적인가

```python
import numpy as np
import matplotlib.pyplot as plt

# 결잃음 시뮬레이션
# 큐비트가 환경(n_env 자유도)과 얽힐 때 코히런스가 감쇠하는 과정

def decoherence_simulation(n_env_list, n_steps=200, coupling=0.1):
    """
    큐비트-환경 결합 시뮬레이션
    초기 상태: |+⟩ = (|0⟩+|1⟩)/√2 (최대 코히런스)
    환경 자유도 증가에 따른 코히런스 소멸 시뮬레이션
    """
    results = {}
    t = np.linspace(0, 10, n_steps)

    for n_env in n_env_list:
        # 결잃음 시간 스케일 (환경 자유도에 반비례)
        gamma = coupling * n_env  # 결잃음률
        # 밀도 행렬 비대각 원소 (코히런스): ρ₀₁(t) = ρ₀₁(0) exp(-γt)
        coherence = 0.5 * np.exp(-gamma * t)
        results[n_env] = (t, coherence)

    return results

n_env_list = [1, 3, 10, 100, 1000]
results = decoherence_simulation(n_env_list)

fig, axes = plt.subplots(1, 2, figsize=(13, 5))

# 왼쪽: 코히런스 감쇠 (여러 환경 크기)
ax = axes[0]
colors = plt.cm.viridis(np.linspace(0, 1, len(n_env_list)))
for (n_env, (t, coh)), color in zip(results.items(), colors):
    ax.plot(t, coh, color=color, lw=2, label=f'환경 자유도 N={n_env}')

ax.set_xlabel('시간 [γ_0 × t]', fontsize=11)
ax.set_ylabel('코히런스 |ρ₀₁(t)|', fontsize=11)
ax.set_title('결잃음: 환경 크기에 따른 코히런스 감쇠', fontsize=11)
ax.legend(fontsize=9)
ax.axhline(0, color='black', lw=0.8)
ax.set_xlim(0, 10)
ax.set_ylim(0, 0.55)
ax.grid(alpha=0.3)
ax.text(5, 0.45, '코히런스 = 양자성의 척도\n0이면 완전한 고전 혼합 상태',
        fontsize=9, ha='center', style='italic',
        bbox=dict(boxstyle='round', facecolor='lightyellow', alpha=0.8))

# 오른쪽: 결잃음 시간 vs 물체 크기 (스케일 추정)
ax2 = axes[1]
# 현실적 결잃음 시간 스케일 (대략적 추정)
# 열 드브로이 파장λ_th = ℏ/√(2mkT)
# 결잃음 시간 τ_D ~ (λ_th/Δx)^2 × τ_therm

# 예시 물체들의 크기와 결잃음 시간 (상온, 공기)
objects = {
            '전자\n(원자 속)': (1e-10, 1e-15),      # 10^-10 m, ~fs
            '원자\n(진공)': (1e-10, 1e-13),
            '분자\n(C60, 진공)': (1e-9, 1e-10),
            '먼지\n(10 μm)': (1e-5, 1e-30),         # 매우 짧음
            '야구공\n(10 cm)': (0.1, 1e-40),
            }

sizes = [1e-10, 1e-9, 1e-7, 1e-5, 1e-3, 0.1, 1]
# 결잃음 시간 스케일 (상온, 공기 분자 충돌, 대략): τ_D ~ 1/(σ_th × n × v)
# 더 단순화: 크기에 따라 결잃음 시간이 기하급수적으로 감소
tau_D = 1e-10 * (1e-10 / np.array(sizes))**2  # 매우 대략적

ax2.loglog(np.array(sizes) * 100, np.maximum(tau_D, 1e-44),
           '#6366f1', lw=2.5, marker='o', ms=6)

# 주요 물리적 시간 스케일 표시
for label, size, tau in [('원자 (0.1 nm)', 1e-10, 1e-10),
                           ('나노입자 (10 nm)', 1e-8, 1e-14),
                           ('먼지 (1 μm)', 1e-6, 1e-22)]:
    pass

ax2.axhline(1e-15, color='blue', ls='--', alpha=0.5)
ax2.text(1e-12, 5e-15, 'fs (레이저 펄스)', fontsize=8, color='blue')
ax2.axhline(1e-9, color='green', ls='--', alpha=0.5)
ax2.text(1e-12, 5e-9, 'ns', fontsize=8, color='green')
ax2.axhline(1, color='orange', ls='--', alpha=0.5)
ax2.text(1e-12, 5, '1 초', fontsize=8, color='orange')

ax2.set_xlabel('물체 크기 [cm]', fontsize=11)
ax2.set_ylabel('결잃음 시간 τ_D [s]', fontsize=11)
ax2.set_title('결잃음 시간 vs 물체 크기\n(상온, 공기 - 대략적 추정)', fontsize=11)
ax2.grid(True, which='both', alpha=0.3)
ax2.text(1e-8, 1e-35,
         '거시 물체는\n결잃음이 즉각적\n→ 고전적으로 보임',
         fontsize=9, ha='center',
         bbox=dict(boxstyle='round', facecolor='lightyellow', alpha=0.8))

plt.tight_layout()
plt.savefig('decoherence_simulation.png', dpi=150, bbox_inches='tight')
plt.show()

print("결잃음의 핵심:")
print("  - 환경 자유도 N↑ → 결잃음 시간 τ_D ∝ 1/N")
print("  - 거시 물체 (N~10²³) → τ_D ~ 10⁻³⁸ s (사실상 즉각적)")
print("  - 이것이 왜 거시 세계는 고전적으로 보이는지의 실질적 이유")
print(f"\n벨 부등식:")
print(f"  고전 한계: S ≤ 2")
print(f"  양자역학 (이론): S = 2√2 ≈ {2*np.sqrt(2):.4f}")
print(f"  아스페 실험 (1982): S = 2.697 ± 0.015")
print(f"  Hensen et al. (2015, 루프홀-자유): S = 2.42 ± 0.20")
```

---

## 📝 연습문제

**기초 — CHSH 부등식의 수학적 유도**

국소 숨은 변수 이론에서 CHSH 부등식 $|E(a,b) - E(a,b') + E(a',b) + E(a',b')| \leq 2$를 유도하라. 각 측정 결과 $A = \pm 1$, $B = \pm 1$로 놓고, $A(\hat{a},\lambda)B(\hat{b},\lambda) - A(\hat{a},\lambda)B(\hat{b}',\lambda) + A(\hat{a}',\lambda)B(\hat{b},\lambda) + A(\hat{a}',\lambda)B(\hat{b}',\lambda)$의 가능한 값이 항상 $\pm 2$임을 대수적으로 보여라.

<details>
<summary>해설 보기</summary>

$A = A(\hat{a},\lambda) = \pm 1$, $A' = A(\hat{a}',\lambda) = \pm 1$, $B = B(\hat{b},\lambda) = \pm 1$, $B' = B(\hat{b}',\lambda) = \pm 1$로 놓자.

$$AB - AB' + A'B + A'B' = A(B-B') + A'(B+B')$$

$B, B' \in \{+1, -1\}$이므로:
- $B = B'$이면: $B-B' = 0$, $B+B' = \pm 2$. 따라서 $AB - AB' + A'B + A'B' = 0 + A'(\pm 2) = \pm 2$.
- $B = -B'$이면: $B-B' = \pm 2$, $B+B' = 0$. 따라서 $AB - AB' + A'B + A'B' = A(\pm 2) + 0 = \pm 2$.

모든 경우에 $AB - AB' + A'B + A'B' = \pm 2$.

따라서 확률 분포 $\rho(\lambda)$로 평균하면:

$$|E(a,b) - E(a,b') + E(a',b) + E(a',b')| = \left|\int \rho(\lambda)(AB - AB' + A'B + A'B')\,d\lambda\right|$$
$$\leq \int \rho(\lambda)|AB - AB' + A'B + A'B'|\,d\lambda = \int \rho(\lambda) \cdot 2\,d\lambda = 2 \quad \square$$

양자역학에서 싱글릿 상태의 상관 $E = -\cos\theta$를 최적 각도에서 대입하면:

$E(a,b) = -\cos(45°) = -1/\sqrt{2}$, $E(a,b') = -\cos(135°) = +1/\sqrt{2}$,
$E(a',b) = -\cos(-45°) = -1/\sqrt{2}$ (또는 설정에 따라 다름),
$E(a',b') = -\cos(45°) = -1/\sqrt{2}$.

최적: $S = |(-1/\sqrt{2}) - (1/\sqrt{2}) + (-1/\sqrt{2}) + (-1/\sqrt{2})| = 4/\sqrt{2} = 2\sqrt{2} > 2$. $\square$

</details>

---

**심화 — 결잃음과 "선호 기저" 문제**

결잃음(decoherence) 이론에서 환경 선택(environment-induced superselection, einselection)이 어떻게 "선호 기저"를 결정하는지 설명하라. 구체적으로: 큐비트와 환경의 해밀토니안이 $\hat{H}_\text{int} = g\hat{A}\otimes\hat{E}$로 주어질 때 ($\hat{A}$는 시스템, $\hat{E}$는 환경 연산자), 어떤 기저가 선호 기저가 되는가? 그리고 이것이 왜 우리가 보통 위치 기저에서 물체를 보게 되는지와 관련이 있는지 설명하라.

<details>
<summary>해설 보기</summary>

**선호 기저의 결정**: 상호작용 해밀토니안 $\hat{H}_\text{int} = g\hat{A}\otimes\hat{E}$가 지배적일 때, $\hat{A}$의 고유상태들이 선호 기저가 된다.

이유: $\hat{A}$의 고유상태 $|a_i\rangle$에서 시스템이 시작하면, 시스템-환경 복합 상태는

$$|a_i\rangle \otimes |E_0\rangle \xrightarrow{U_t} |a_i\rangle \otimes |E_i(t)\rangle$$

즉 시스템 상태가 변하지 않으면서 환경만 변한다. 반면 $|a_i\rangle$의 중첩 상태 $(\alpha|a_1\rangle + \beta|a_2\rangle)\otimes|E_0\rangle$는

$$\xrightarrow{U_t} \alpha|a_1\rangle|E_1(t)\rangle + \beta|a_2\rangle|E_2(t)\rangle$$

$|E_1\rangle$과 $|E_2\rangle$가 시간이 지나면 직교하게 되어($\langle E_1|E_2\rangle \to 0$) 간섭이 사라진다.

**위치 기저가 선호되는 이유**: 거시 물체와 환경(공기 분자, 광자 등)의 상호작용은 대부분 위치에 의존한다 — 공기 분자가 물체 표면과 충돌할 때 충돌 위치가 중요하다. 따라서 $\hat{A} = \hat{x}$(위치)가 선호 기저를 결정하고, 우리는 고양이를 "여기 있거나 저기 있는" 것으로 경험한다.

이것이 선택(einselection)이다: 환경이 어떤 물리량이 "고전적"으로 규정된 양인지를 선택한다. 위치가 선호 기저인 이유는 물리 법칙이 아니라 지구 환경의 성질이다.

**한계**: einselection은 고전적 "상태"가 어떤 것인지 설명하지만, 특정 시행에서 왜 하나의 결과가 실현되는지(단순히 혼합 상태로 기술될 뿐)는 여전히 설명하지 못한다. 이것이 "측정 문제의 남은 부분"이다.

</details>

---

**논문 비평 — 아인슈타인-포돌스키-로젠 논문 (1935)**

EPR 논문 "양자역학적 기술은 완전한가?"(Physical Review 47, 777)의 논증 구조를 분석하라. (1) EPR의 "실재의 기준"(원소 실재의 충분 조건: 시스템을 교란하지 않고 물리량의 값을 확실히 예측할 수 있다면...)이 어떻게 정의되는가? (2) 보어의 응답(1935)은 EPR의 어떤 가정을 공격했는가? (3) 벨(1964)이 EPR 논쟁을 "경험과학의 영역"으로 끌어내린 방법은?

<details>
<summary>해설 보기</summary>

**(1) EPR의 실재 기준**: "시스템에 어떠한 교란도 주지 않고 물리량의 값을 확실히(확률 1로) 예측할 수 있다면, 그 물리량에 대응하는 물리적 실재의 원소가 존재한다." EPR은 얽힌 입자 쌍에서: (a) 입자 A의 위치를 측정해 입자 B의 위치를 예측할 수 있다. (b) 입자 A의 운동량을 측정해 입자 B의 운동량을 예측할 수 있다. 국소성 가정에 의해 A의 측정이 B를 교란하지 않으므로, B의 위치와 운동량이 "동시에" 실재의 원소를 가진다. 따라서 양자역학이 이 두 양을 동시에 기술하지 못한다면 불완전하다.

**(2) 보어의 응답**: 보어는 EPR의 논증이 "교란"의 의미를 잘못 사용한다고 주장했다. 측정이 시스템의 물리적 상태는 교란하지 않더라도, 물리량이 "잘 정의된" 의미에서 적용될 수 있는 *조건*을 변화시킨다. 즉 EPR가 사용하는 "교란 없이"라는 개념이 양자역학의 틀 안에서 명확하지 않다. 보어의 응답은 설득력이 불분명했고 (보어 자신도 이것을 여러 번 재서술했다), 많은 물리학자들이 이해하기 어려워했다.

**(3) 벨의 기여**: 벨은 EPR 논쟁을 순수 철학적 논쟁에서 실험 가능한 물리학으로 전환했다. 국소 실재론(EPR의 두 가정: 국소성 + 실재론)이 참이라면 모든 측정 상관관계가 만족해야 할 *수학적 부등식*(벨 부등식)을 유도했다. 이것은 철학적 논쟁을 끝내고 실험으로 결정할 수 있게 했다. 아스페 등의 실험이 부등식 위반을 보임으로써 — 국소 실재론은 단순히 철학적으로 불필요한 것이 아니라 *실험적으로 틀린 것*이 되었다. 이것이 "경험과학으로 끌어내림"의 의미다.

**역설적 교훈**: 아인슈타인의 EPR 논문은 양자역학의 불완전성을 주장하기 위해 쓰였지만, 벨에 의해 양자역학의 *비고전성을 증명하는 도구*로 변환되었다. 틀린 주장이 옳은 과학의 씨앗이 될 수 있다.

</details>

---

🧩 **Principle** — 양자역학은 결정론·실재론·국소성 중 적어도 하나의 포기를 강제한다. 벨 부등식 $S \leq 2$를 실험이 $S \approx 2.83$으로 위반하는 것이 이를 실험 사실로 확정했다.

🔬 **Boundary** — 측정 붕괴가 법칙인지 근사인지는 미해결이다. 결잃음이 고전성을 설명하지만 "왜 이 결과인가"는 남는다. 양자역학과 중력의 통합은 미완성이다.

🪜 **Emergence** — 벨 얽힘은 양자 암호·양자 컴퓨팅(L3 quantum-information)의 핵심 자원이다. 결잃음 이론은 양자-고전 경계(L3 entanglement-measurement)로, 측정 문제는 의식과 물리학의 접경으로 이어진다.

---

<div align="center">

[◀ 이전: 이중슬릿](./04-double-slit.md) · [🏠 README](../README.md) · [다음: 상태벡터와 힐베르트 공간 ▶](../ch2-states-superposition/01-state-vector-hilbert.md)

</div>

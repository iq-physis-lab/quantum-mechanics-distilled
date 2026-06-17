# ⚛️ 6-2. 섭동론(양자)

정확한 해가 없는 해밀토니안은 어떻게 다루는가? 작은 교란 $\hat{H}'$ 을 도입해 에너지와 상태를 체계적으로 보정하는 섭동론 — 시간 독립 섭동론이 $E_n^{(1)}, E_n^{(2)}$ 를, 시간 종속 섭동론이 전이 확률과 **페르미 황금률**을 유도한다. 이 결과들은 **L0 approximation-perturbation** 레포와의 다리다.

---

## 🎯 핵심 질문

$\hat{H} = \hat{H}_0 + \lambda\hat{H}'$ ($\lambda \ll 1$) 로 분해할 때:

- 에너지 1차 보정 $E_n^{(1)} = \langle n|\hat{H}'|n\rangle$ 은 어떻게 유도되는가?
- 2차 보정 $E_n^{(2)} = \sum_{m\ne n}\frac{|\langle m|\hat{H}'|n\rangle|^2}{E_n^{(0)}-E_m^{(0)}}$ 의 부호는 왜 항상 바닥상태를 낮추는가?
- 시간 종속 섭동에서 전이 확률이 어떻게 나오고, 극한에서 **페르미 황금률** $\Gamma = \frac{2\pi}{\hbar}|\langle f|\hat{H}'|i\rangle|^2\rho(E_f)$ 가 어떻게 강제되는가?

---

## 🌍 어디서 나타나나

| 물리적 장면 | 섭동 적용 |
|------------|----------|
| 수소 원자 미세 구조 (스핀-궤도 결합) | 시간 독립, 상대론적 보정 $\hat{H}'$ |
| 슈타르크 효과 (외부 전기장) | 시간 독립, $\hat{H}' = -e\mathbf{E}\cdot\hat{\mathbf{r}}$ |
| 원자의 자발 방출 (광자 방출) | 시간 종속, 복사장과의 결합 → 페르미 황금률 |
| 핵의 알파 붕괴 수명 | 페르미 황금률 + WKB 터널링 진폭 |
| 반도체 광흡수 | 페르미 황금률로 흡수 스펙트럼 계산 |

---

## 🔍 직관의 함정

**함정 1 — "섭동이 작으면 항상 수렴한다"**  
아니다. 섭동 급수는 일반적으로 점근 급수다 — 초기 항은 빠르게 수렴하지만 고차에서 발산할 수 있다. QED 는 $\alpha\approx1/137$ 덕에 좋지만, 강한 결합 영역에서는 무용하다.

**함정 2 — "縮退(degenerate) 에너지 준위에 바로 섭동론을 쓰면 된다"**  
틀렸다. 縮退가 있으면 $E_n^{(1)}-E_m^{(1)}$ 분모가 0이 되어 1차 보정이 발산한다. **좋은 양자수**를 먼저 찾아 縮退를 푸는 올바른 기저를 잡아야 한다.

**함정 3 — "페르미 황금률은 $t\to\infty$ 극한에서 정확하다"**  
정확히는: 충분히 긴 시간($t \gg \hbar/\Delta E$)에서 에너지 보존 $\delta(E_f-E_i)$ 가 출현한다. 매우 짧은 시간에는 $\sin^2(\Delta E\,t/2\hbar)$ 구조가 남는다.

---

## ⚙️ 제1원리 유도

### 1. 시간 독립 섭동론 — 설정

비섭동 해밀토니안 $\hat{H}_0|n^{(0)}\rangle = E_n^{(0)}|n^{(0)}\rangle$ 이 알려져 있고, 섭동 후 해밀토니안:

$$\hat{H} = \hat{H}_0 + \lambda\hat{H}', \qquad 0 < \lambda \ll 1$$

에너지와 상태를 $\lambda$ 의 거듭제곱으로 전개:

$$E_n = E_n^{(0)} + \lambda E_n^{(1)} + \lambda^2 E_n^{(2)} + \cdots$$

$$|n\rangle = |n^{(0)}\rangle + \lambda|n^{(1)}\rangle + \lambda^2|n^{(2)}\rangle + \cdots$$

### 2. 1차 에너지 보정

슈뢰딩거 방정식 $\hat{H}|n\rangle = E_n|n\rangle$ 에서 $\lambda^1$ 계수를 모으면:

$$\hat{H}_0|n^{(1)}\rangle + \hat{H}'|n^{(0)}\rangle = E_n^{(0)}|n^{(1)}\rangle + E_n^{(1)}|n^{(0)}\rangle$$

좌측에 $\langle n^{(0)}|$ 를 곱하면 — $\langle n^{(0)}|\hat{H}_0 = E_n^{(0)}\langle n^{(0)}|$ 를 이용:

$$\langle n^{(0)}|\hat{H}'|n^{(0)}\rangle = E_n^{(1)}$$

$$\boxed{E_n^{(1)} = \langle n|\hat{H}'|n\rangle}$$

(비섭동 상태에서의 $\hat{H}'$ 기댓값). $\square$

### 3. 1차 상태 보정

$m\ne n$ 인 상태 $\langle m^{(0)}|$ 를 $\lambda^1$ 방정식에 곱하면:

$$(E_n^{(0)} - E_m^{(0)})\langle m^{(0)}|n^{(1)}\rangle = -\langle m^{(0)}|\hat{H}'|n^{(0)}\rangle$$

따라서:

$$|n^{(1)}\rangle = \sum_{m\ne n}\frac{\langle m^{(0)}|\hat{H}'|n^{(0)}\rangle}{E_n^{(0)}-E_m^{(0)}}|m^{(0)}\rangle$$

### 4. 2차 에너지 보정

$\lambda^2$ 계수를 모아 $\langle n^{(0)}|$ 를 곱하면:

$$\boxed{E_n^{(2)} = \sum_{m\ne n}\frac{|\langle m|\hat{H}'|n\rangle|^2}{E_n^{(0)}-E_m^{(0)}}}$$

**부호**: 바닥상태($n=0$)에서 $E_0^{(0)}-E_m^{(0)} < 0$ (분모 음수) — 따라서 $E_0^{(2)} \le 0$. 2차 보정은 **항상 바닥상태 에너지를 낮춘다**. 변분법(Ch6-03)의 상한 원리와 일관적이다. $\square$

### 5. 시간 종속 섭동론 — 전이 확률

상호작용 그림(Ch6-01)에서 $\hat{H}'(t)$ 이 $t=0$ 에 갑자기 켜지는 경우. 상태를 비섭동 기저로 전개:

$$|\psi_I(t)\rangle = \sum_n c_n(t)e^{iE_n^{(0)}t/\hbar}|n^{(0)}\rangle$$

슈뢰딩거 방정식을 대입해 계수의 운동방정식:

$$i\hbar\,\dot{c}_f(t) = \sum_n c_n(t)\langle f|\hat{H}'(t)|n\rangle e^{i(E_f-E_n)t/\hbar}$$

초기 조건 $c_i(0)=1$, $c_{f\ne i}(0)=0$ 에서 1차:

$$c_f^{(1)}(t) = \frac{-i}{\hbar}\int_0^t \langle f|\hat{H}'(t')|i\rangle e^{i\omega_{fi}t'}\,dt', \qquad \omega_{fi} = \frac{E_f-E_i}{\hbar}$$

단색 섭동 $\hat{H}' = \hat{V}e^{-i\omega t} + \hat{V}^\dagger e^{i\omega t}$ (주파수 $\omega$ 의 복사장)을 고려하면, 공명 근처 ($\omega \approx \omega_{fi}$) 에서:

$$|c_f^{(1)}(t)|^2 = \frac{|\langle f|\hat{V}|i\rangle|^2}{\hbar^2}\cdot\frac{4\sin^2[(\omega_{fi}-\omega)t/2]}{(\omega_{fi}-\omega)^2}$$

### 6. 페르미 황금률

연속 종 스펙트럼이 있어 에너지 밀도 $\rho(E_f)$ 가 존재하면, $t \gg \hbar/\delta E$ (충분히 긴 시간) 극한에서:

$$\frac{\sin^2(x t)}{\pi t\,x^2} \xrightarrow{t\to\infty} \delta(x)$$

를 이용해 에너지 보존 조건을 추출하면:

$$\Gamma_{i\to f} \equiv \frac{d}{dt}P_{i\to f} = \frac{2\pi}{\hbar}\int\frac{d\sin^2[\cdots]}{dt}\cdots$$

$$\boxed{\Gamma = \frac{2\pi}{\hbar}|\langle f|\hat{H}'|i\rangle|^2\rho(E_f)}$$

이것이 **페르미 황금률**(Fermi's Golden Rule)이다. $\square$

페르미 황금률은 다음을 말한다:
- **전이율은 행렬 요소의 제곱에 비례** — 섭동이 두 상태를 결합하는 정도
- **최종 상태의 상태밀도에 비례** — 에너지 보존을 만족하는 가능 상태가 많을수록 빠름
- **에너지 보존 $E_f = E_i$** — $\delta(E_f-E_i)$ 에 내장

> **→ L0 approximation 연결**: 페르미 황금률의 행렬 요소 계산 방법, 비비례 섭동, 급수의 수렴 조건은 **approximation-perturbation-distilled** 레포에서 심층 전개된다.

---

## 🧪 실험·관측 증거

섭동론의 예측을 수치로 검증한다.

### 실험 1 — 수소 원자 1차 슈타르크 효과 수치 계산

```python
import numpy as np
from scipy.linalg import eigh

# 수소 원자 n=2 縮退 준위에서의 선형 슈타르크 효과
# 외부 전기장 E 방향 z, H' = -eEz = eE·r·cos(θ)
# |n=2, l=0, m=0⟩, |n=2, l=1, m=-1⟩, |n=2, l=1, m=0⟩, |n=2, l=1, m=1⟩
# 비영(non-zero) 행렬 요소: ⟨2,1,0|z|2,0,0⟩ = -3a₀ (원자단위)

a0 = 1.0  # 보어 반지름 (원자단위)
# 행렬 요소 ⟨210|r·cosθ|200⟩ = -3a₀ (해석해)
z_matrix_elem = -3.0 * a0

# 4×4 섭동 행렬 (H' = eE·z, 원자단위로 eE=F)
# 기저: |200⟩, |210⟩, |211⟩, |21-1⟩
# 비영 요소는 ⟨200|z|210⟩ = ⟨210|z|200⟩ = -3a₀
F_values = np.linspace(0, 0.05, 100)  # 전기장 세기 (원자단위)

energies = np.zeros((len(F_values), 4))

for i, F in enumerate(F_values):
    H_prime = np.zeros((4, 4))
    # 슈타르크 행렬 요소 (선형 슈타르크 효과)
    H_prime[0, 1] = F * z_matrix_elem   # ⟨200|H'|210⟩
    H_prime[1, 0] = F * z_matrix_elem   # ⟨210|H'|200⟩
    # H_0 에너지: n=2 모두 -13.6/4 = -3.4 eV (縮退)
    E0 = np.zeros(4)  # 相對 에너지 0 으로 설정
    H = np.diag(E0) + H_prime
    E = np.linalg.eigvalsh(H)
    energies[i] = E

print("F=0 에서 에너지 (縮退):", np.round(energies[0], 6))
print("F=0.05 에서 에너지 분리:", np.round(energies[-1], 4))

# 선형 슈타르크: 분리는 ±3F·a₀ 에 비례
F_test = 0.01
dE_theory = 3.0 * a0 * F_test
dE_numerical = energies[int(len(F_values)*F_test/0.05), -1]
print(f"\n이론 에너지 분리: ±{dE_theory:.4f} (원자단위)")
print(f"수치 최대 에너지: {dE_numerical:.4f}")
```

---

### 실험 2 — 페르미 황금률: 전이율과 시간의 관계

```python
import numpy as np

# 시간 종속 섭동: 전이 확률 P(t) vs 페르미 황금률 Γ·t
hbar = 1.0
omega_fi = 1.0   # 전이 진동수 (자연단위)
V_fi = 0.1       # 행렬 요소 |⟨f|H'|i⟩|
omega = omega_fi  # 공명 조건

t_arr = np.linspace(0.1, 50, 500)

# 정확한 1차 전이 확률 (공명, ω=ω_fi)
# P(t) = |V_fi|² t² / ħ² (단파수 공명)
# 실제는: sin²[(ω_fi - ω)t/2] / [(ω_fi-ω)/2]² → t²/4 at resonance
P_exact = (V_fi / hbar)**2 * t_arr**2  # 공명에서 이차 증가

# 페르미 황금률: P(t) = Γ·t (선형 증가, 충분히 큰 t)
# 상태밀도 ρ를 1로 단순화 (단일 최종상태)
# Γ = 2π/ħ |⟨f|H'|i⟩|² ρ(E_f)
rho = 1.0 / (2 * np.pi * hbar)  # 단위 에너지간격당 상태수 (toy)
Gamma = (2 * np.pi / hbar) * V_fi**2 * rho
P_golden = Gamma * t_arr

print(f"페르미 황금률 Γ = {Gamma:.4f}")
print(f"\nt = 1.0 에서:")
print(f"  정확한 P(t) = {(V_fi/hbar)**2 * 1.0**2:.4f}")
print(f"  황금률 P(t) = {Gamma * 1.0:.4f}")

# 오프-공명: 에너지 보존 위반 시 억제
delta_arr = np.array([0, 0.1, 0.5, 1.0, 2.0])  # 이탈 ω-ω_fi
t_fixed = 20.0
for delta in delta_arr:
    P_offresonance = (V_fi/hbar)**2 * (
        4 * np.sin((omega_fi - omega - delta) * t_fixed / 2)**2 /
        max((omega_fi - omega - delta)**2, 1e-10)
    )
    print(f"  Δω={delta:.1f}: P({t_fixed}) ≈ {P_offresonance:.4f}")
```

---

## 🔬 경계

**경계 1 — 준위 縮退**: 비섭동 에너지 준위가 겹치면 분모 $E_n^{(0)}-E_m^{(0)} \to 0$ 으로 1차 보정이 발산한다. 해결: 縮退 부분 공간 안에서 $\hat{H}'$ 를 대각화해 **좋은 양자수**를 먼저 정한다 — 각운동량 $m_l$ 이 전기장에서 좋은 양자수임을 슈타르크 효과가 보여준다.

**경계 2 — 강한 섭동**: $|\langle m|\hat{H}'|n\rangle| \sim |E_n^{(0)}-E_m^{(0)}|$ 이면 섭동 전개가 의미 없다. 수치 대각화(Ch7-01)가 필요하다.

**경계 3 — 연속 스펙트럼과 페르미 황금률**: 페르미 황금률은 **연속 최종 상태 스펙트럼**을 전제한다. 속박 상태 사이의 전이에는 $\rho$ 가 개별 준위의 $\delta$ 함수이므로 취급이 다르다.

**경계 4 — 짧은 시간 영역**: 페르미 황금률은 $t \gg \hbar/\delta E$ 에서만 유효하다. 매우 짧은 시간에는 $P \propto t^2$ (이차 증가) — 양자 제논 효과(Zeno effect)가 이 영역에서 나타난다.

---

## 🧬 횡단 원리

**최소작용 / 행렬 요소**: 전이 행렬 요소 $\langle f|\hat{H}'|i\rangle$ 은 두 상태의 "겹침"을 측정한다 — 섭동이 얼마나 초기 상태를 최종 상태와 결합하는지. 이것은 경로적분(Ch6-05)의 진폭과 동일한 구조다.

**대칭과 선택 규칙**: $[\hat{H}', \hat{L}_z] = 0$ 이면 $\Delta m = 0$ — 전이 행렬 요소가 자동으로 0. 대칭이 허용·금지 전이를 강제한다(뇌터의 양자판, Ch4-03).

**변분법과의 연결**: 2차 보정 $E_n^{(2)} \le 0$ 은 바닥상태가 섭동에 의해 항상 낮아짐을 의미 — 이것은 변분 원리(Ch6-03)의 상한과 정합적이다.

---

## 🪜 창발

**원자 스펙트럼**: 자발 방출률 $A_{fi} = \frac{e^2\omega_{fi}^3}{3\pi\epsilon_0\hbar c^3}|\langle f|\hat{\mathbf{r}}|i\rangle|^2$ 은 페르미 황금률에서 전자기 진공을 최종 상태로 취급해 유도된다. 아인슈타인 A계수의 기원.

**고체물리 — 광흡수와 반도체**: 반도체 광흡수 계수 $\alpha(\omega)$ 는 페르미 황금률로 계산된다 — 가전자대→전도대 전이율. 태양전지 효율의 기초.

**핵물리 — 알파 붕괴 수명**: $\Gamma_\alpha = \frac{2\pi}{\hbar}|T_\alpha|^2\rho_f$, 터널링 진폭 $T_\alpha$ 는 WKB(Ch6-04)로 계산. 가이거-너털 법칙의 기원.

> **→ L0 approximation 연결**: 섭동 급수의 수렴성 분석, 비선형 섭동, 단열 근사 등은 **approximation-perturbation-distilled** 레포에서 전개된다. 이 문서는 그 레포의 "양자 동역학" 출발점이다.

---

## 📐 예측·반증

| 예측 | 검증 방법 |
|------|----------|
| 수소 $n=2$ 선형 슈타르크 분리 $\Delta E = 3eEa_0$ | 실험실 전기장 스펙트럼 — 측정 가능 |
| 자발 방출률 $A_{fi} \propto \omega^3|\langle f|\mathbf{r}|i\rangle|^2$ | 원자 라이프타임 측정 (ps~ns 스케일) |
| 금지 전이($\Delta l = 0$) 행렬 요소 = 0 | 선택 규칙 위반 전이의 극단적 억제 확인 |
| 2차 에너지 보정의 부호: 바닥상태는 항상 낮아짐 | 정전기 분극률 $\alpha > 0$ — 전기장에서 에너지 감소 |

---

## 🤔 다음 질문

섭동론은 에너지 상한을 주는가 하한을 주는가? — 1차 보정은 상하 모두 가능하지만, 2차는 바닥상태를 **항상 낮춘다**. 이는 변분법의 상한 원리와 무엇이 다른가? 다음 문서에서 변분 원리 $E[\psi_\alpha] \ge E_0$ 를 유도하고, 섭동론과의 관계를 명확히 한다.

---

## 📝 연습문제

**문제 1 (기초)** — 1D 조화진동자 $\hat{H}_0 = \frac{\hat{p}^2}{2m} + \frac{1}{2}m\omega^2\hat{x}^2$ 에 섭동 $\hat{H}' = \epsilon\hat{x}^3$ 을 추가할 때, 바닥상태 에너지의 1차 보정 $E_0^{(1)}$ 을 구하라.

<details>
<summary>해설</summary>

1차 보정 $E_0^{(1)} = \langle 0|\hat{H}'|0\rangle = \epsilon\langle 0|\hat{x}^3|0\rangle$.

$\hat{x} = \sqrt{\hbar/2m\omega}(\hat{a}+\hat{a}^\dagger)$ 를 이용해 $\hat{x}^3$ 전개:

$$\hat{x}^3 = \left(\frac{\hbar}{2m\omega}\right)^{3/2}(\hat{a}+\hat{a}^\dagger)^3$$

$(\hat{a}+\hat{a}^\dagger)^3 = \hat{a}^3 + 3\hat{a}^\dagger\hat{a}^2 + 3(\hat{a}^\dagger)^2\hat{a} + (\hat{a}^\dagger)^3 + 3\hat{a} + 3\hat{a}^\dagger$

(교환 관계 정리 후)

$\langle 0|(\hat{a}+\hat{a}^\dagger)^3|0\rangle = 0$ — 모든 항이 상태수를 바꾸므로 $\langle 0|\cdot|0\rangle = 0$.

따라서 $\boxed{E_0^{(1)} = 0}$.

$\hat{x}^3$ 이 홀함수이고 바닥 파동함수가 우함수이므로 적분이 0 — 기저 변환 없이 대칭성에서 직접 알 수 있다. 비영 보정은 2차에서 나타난다.

</details>

---

**문제 2 (심화)** — 페르미 황금률 유도 과정에서 등장하는 $\lim_{t\to\infty}\frac{\sin^2(xt)}{x^2\pi t} = \delta(x)$ 를 증명하고, 이것이 에너지 보존 조건 $E_f = E_i$ 를 어떻게 부과하는지 설명하라.

<details>
<summary>해설</summary>

$f_t(x) = \frac{\sin^2(xt)}{\pi t x^2}$ 에 대해:

**(1) 면적 보존**: $\int_{-\infty}^{\infty} f_t(x)\,dx = \frac{1}{\pi t}\int\frac{\sin^2(xt)}{x^2}dx = \frac{t}{\pi}\int\frac{\sin^2 u}{u^2}du/t = 1$ (치환 $u=xt$).

**(2) 폭 감소**: 주 피크의 폭 $\sim 1/t \to 0$.

따라서 면적 1, 폭 0 → 디랙 $\delta$ 함수. 더 엄밀하게는 임의의 연속 함수 $g(x)$ 에 대해:

$$\lim_{t\to\infty}\int g(x)\frac{\sin^2(xt)}{\pi t x^2}dx = g(0)$$

리만-르베그 보조정리로 증명된다.

전이 확률에서 $x = (E_f-E_i)/2\hbar$, 따라서 $\delta(x) \propto \delta(E_f-E_i)$ — 에너지 보존 조건이 충분히 긴 시간 극한에서 **자동으로** 출현한다. 짧은 시간에는 에너지 보존이 시간-에너지 불확정성 $\Delta E\,\Delta t \ge \hbar/2$ 만큼 "흐릿"하다.

</details>

---

**문제 3 (논문 비평)** — 수소 원자의 스핀-궤도 결합에 의한 미세 구조 분리는 1차 섭동으로 계산된다. 그런데 슈타르크 효과에서 $n=1$ 바닥상태는 1차 슈타르크 효과가 0이고, 2차 효과만 나타난다. 이 차이의 근본 원인은 무엇인가? 그리고 2차 슈타르크 효과의 부호가 의미하는 바를 분극률 $\alpha_{\text{pol}}$ 와 연결해 논하라.

<details>
<summary>해설</summary>

**차이의 원인**: $n=1$ 바닥상태는 비縮退 — $l=0, m=0$ 하나뿐. 홀성(parity) $(-1)^l = +1$. 전기 쌍극자 섭동 $\hat{H}' = eEz \propto r Y_1^0$ 은 홀함수 — $\langle 1s|z|1s\rangle = 0$ (선택 규칙 $\Delta l = \pm1$). 따라서 1차 보정은 정확히 0.

$n=2$ 에서는 $l=0, l=1$ 이 縮退 — $|200\rangle$ 과 $|210\rangle$ 이 $\langle 200|z|210\rangle \ne 0$ 으로 결합되어 **선형** 슈타르크 효과가 나타난다.

**2차 슈타르크 부호**: $E_0^{(2)} = \sum_{m\ne0}\frac{|\langle m|eEz|0\rangle|^2}{E_0-E_m} < 0$ (분모가 항상 음수 — 바닥상태가 가장 낮으니).

에너지 감소 = 전기장에서 안정화 — 이것이 분극률의 정의:

$$E_0^{(2)} = -\frac{1}{2}\alpha_{\text{pol}}E^2, \qquad \alpha_{\text{pol}} > 0$$

수소 바닥상태 $\alpha_{\text{pol}} = \frac{9}{2}a_0^3$ (원자단위) — 이론과 실험이 일치하며, 반데르발스 상호작용의 기원이기도 하다.

</details>

---

🧩 **Principle** — 슈뢰딩거 방정식을 $\lambda$ 의 거듭제곱으로 전개하면 에너지 1차 보정은 비섭동 기댓값이고, 시간 종속 섭동의 충분히 긴 시간 극한에서 에너지 보존 $\delta(E_f-E_i)$ 가 출현해 페르미 황금률을 강제한다.

🔬 **Boundary** — 縮退가 있으면 좋은 양자수 기저가 선행 필요하고, 섭동 급수는 점근 급수이므로 강한 결합에서 무용하며, 페르미 황금률은 연속 스펙트럼과 충분히 긴 시간을 전제한다.

🪜 **Emergence** — 아인슈타인 A계수(자발 방출), 가이거-너털 알파 붕괴 수명, 반도체 광흡수 스펙트럼이 모두 페르미 황금률에서 나온다.

---

<div align="center">

[◀ 이전: 시간발전과 그림](./01-time-evolution-pictures.md) · [🏠 README](../README.md) · [다음: 변분법(양자) ▶](./03-variational-method.md)

</div>

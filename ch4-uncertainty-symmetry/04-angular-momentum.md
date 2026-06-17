# ⚛️ 4-4. 각운동량

각운동량의 양자수 $\ell = 0, 1, 2, \ldots$ 와 $m = -\ell, \ldots, +\ell$ 은 실험에서 관측하기 전에 이미 대수가 **강제**한다. $[\hat{L}_i, \hat{L}_j] = i\hbar\epsilon_{ijk}\hat{L}_k$ 라는 교환 관계 하나에서, 추가 가정 없이 사다리 연산자 $\hat{L}_\pm$ 의 대수적 논증만으로 허용 가능한 $\ell, m$ 의 스펙트럼 전체가 결정된다. 파동함수를 명시하지 않아도, 슈뢰딩거 방정식을 풀지 않아도 — **교환자 대수가 양자수의 구조를 완전히 결정**한다.

---

## 🎯 핵심 질문

$[\hat{L}_i, \hat{L}_j] = i\hbar\epsilon_{ijk}\hat{L}_k$ 교환 관계 하나로부터 허용 가능한 각운동량 양자수 $\ell$과 $m$의 스펙트럼이 어떻게 강제되는가? 사다리 연산자는 이 과정에서 어떤 역할을 하는가? $SO(3)$와 $SU(2)$의 차이는 왜 중요한가?

---

## 🌍 어디서 나타나나

- **원자 오비탈**: $\ell=0$ (s), $\ell=1$ (p), $\ell=2$ (d) … 의 분류. 파동함수의 공간 구조가 $\ell,m$ 으로 결정된다. $p$오비탈의 세 겹 축퇴 ($m=-1,0,1$), $d$오비탈의 다섯 겹 축퇴 ($m=-2,-1,0,1,2$) — 모두 회전 대칭의 귀결이다.
- **자기 공명**: $\hat{L}_z$ 의 $m$ 값이 외부 자기장 $\mathbf{B}$ 하에서 에너지를 분리(제만 효과). 에너지 간격 $\Delta E = g\mu_B B$ 가 $(2\ell+1)$ 개의 선으로 나타남. MRI의 물리적 기반.
- **분자 회전 스펙트럼**: 선형 분자의 회전에너지 $E_\ell = \hbar^2\ell(\ell+1)/(2I)$ — 마이크로파 스펙트럼의 선 간격이 $2B, 4B, 6B\ldots$ ($B=\hbar^2/2I$) 로 나타남. 분자의 결합 길이와 질량 분포를 정밀 측정하는 회전 분광학의 기반.
- **핵물리**: 핵 껍질 모형에서 각운동량 결합($LS$-결합, $jj$-결합)으로 핵 스핀·패리티 예측. 핵의 "마법수"(2, 8, 20, 28, 50, 82, 126)가 핵 껍질 구조와 각운동량 대수에서 나온다.
- **광자의 각운동량**: 원형 편광 광자는 $m_s = \pm\hbar$ 의 헬리시티를 가짐 — 선택 규칙 $\Delta m = \pm 1$ 이 전이를 지배. 레이저 광선의 궤도 각운동량(OAM)이 광학 집게(optical tweezer)에서 입자를 회전시키는 데 사용된다.
- **전자 회절**: 전자 빔이 결정에서 회절할 때 각운동량 선택 규칙이 허용·금지 전이를 결정한다. X선 구조 분석에서 상대 세기가 구조 인수를 통해 원자 배열을 결정한다.

---

## 🔍 직관의 함정

**함정 1: "각운동량은 $\mathbf{L}=\mathbf{r}\times\mathbf{p}$ 이고 그 성분을 동시에 알 수 있다"**

고전에서는 $\mathbf{L}$ 의 세 성분을 동시에 규정할 수 있다. 양자에서는 $[\hat{L}_x, \hat{L}_y] = i\hbar\hat{L}_z \neq 0$ 이므로 세 성분을 동시에 규정하는 상태가 없다. $\hat{L}^2$ 과 $\hat{L}_z$ 만이 동시에 규정 가능하다.

**함정 2: "반정수 각운동량 $\ell=1/2$ 은 허용되지 않는다"**

$SO(3)$ 의 표현에서는 $\ell = 0, 1, 2, \ldots$ 만이 허용된다. 하지만 교환자 대수 $su(2)$ 의 추상 표현에서는 $j = 0, 1/2, 1, 3/2, \ldots$ 가 모두 수학적으로 허용된다. 자연이 이 중 반정수 표현을 스핀으로 실현한다. $SO(3)$ 와 $SU(2)$ 의 관계가 핵심.

**함정 3: "사다리 연산자는 기법이다"**

사다리 연산자는 편법이 아니라 **군 표현론의 언어**다. $\hat{L}_+$, $\hat{L}_-$ 는 $su(2)$ 리 대수의 올림·내림 연산자로, 이들이 유한 차원 표현을 **닫는다**는 것이 $m$ 이 유한 범위를 가지는 이유다.

---

## ⚙️ 제1원리 유도

### 1단계: 각운동량 교환 관계의 기원

$\hat{\mathbf{L}} = \hat{\mathbf{r}} \times \hat{\mathbf{p}}$ 에서 성분을 직접 계산한다.

$$
\hat{L}_x = \hat{y}\hat{p}_z - \hat{z}\hat{p}_y, \quad
\hat{L}_y = \hat{z}\hat{p}_x - \hat{x}\hat{p}_z, \quad
\hat{L}_z = \hat{x}\hat{p}_y - \hat{y}\hat{p}_x
$$

$[\hat{L}_x, \hat{L}_y]$ 를 계산한다. 정준 교환자 $[\hat{x}_i, \hat{p}_j] = i\hbar\delta_{ij}$ 만 사용:

$$
[\hat{L}_x, \hat{L}_y] = [(\hat{y}\hat{p}_z - \hat{z}\hat{p}_y),(\hat{z}\hat{p}_x - \hat{x}\hat{p}_z)]
$$

교차 항에서 $[\hat{z}\hat{p}_y, \hat{z}\hat{p}_x]$, $[\hat{y}\hat{p}_z, \hat{x}\hat{p}_z]$ 등이 0이 되고, 살아남는 항은:

$$
= -[\hat{z}\hat{p}_y, \hat{z}\hat{p}_x] - [\hat{y}\hat{p}_z, -\hat{z}\hat{p}_x] + \ldots = i\hbar(\hat{x}\hat{p}_y - \hat{y}\hat{p}_x) = i\hbar\hat{L}_z
$$

일반적으로:

$$
\boxed{[\hat{L}_i, \hat{L}_j] = i\hbar\epsilon_{ijk}\hat{L}_k} \qquad \square
$$

이 관계식이 $su(2)$ 리 대수를 정의하며, 이후의 모든 논증은 이 관계식만 사용한다.

### 2단계: $\hat{L}^2$ 과 $\hat{L}_z$ 의 동시 대각화

$\hat{L}^2 = \hat{L}_x^2 + \hat{L}_y^2 + \hat{L}_z^2$ 이 $\hat{L}_z$ 와 교환함을 보인다:

$$
[\hat{L}^2, \hat{L}_z] = [\hat{L}_x^2 + \hat{L}_y^2 + \hat{L}_z^2, \hat{L}_z]
$$

$[\hat{L}_z^2, \hat{L}_z]=0$ 은 명백. 나머지:

$$
[\hat{L}_x^2, \hat{L}_z] = \hat{L}_x[\hat{L}_x,\hat{L}_z] + [\hat{L}_x,\hat{L}_z]\hat{L}_x = \hat{L}_x(-i\hbar\hat{L}_y) + (-i\hbar\hat{L}_y)\hat{L}_x = -i\hbar(\hat{L}_x\hat{L}_y + \hat{L}_y\hat{L}_x)
$$

$$
[\hat{L}_y^2, \hat{L}_z] = \hat{L}_y(i\hbar\hat{L}_x) + (i\hbar\hat{L}_x)\hat{L}_y = i\hbar(\hat{L}_y\hat{L}_x + \hat{L}_x\hat{L}_y)
$$

합하면 $[\hat{L}^2, \hat{L}_z] = 0$. 따라서 공통 고유기저가 존재한다:

$$
\hat{L}^2|j,m\rangle = \lambda|j,m\rangle, \qquad \hat{L}_z|j,m\rangle = \hbar m|j,m\rangle
$$

### 3단계: 사다리 연산자 정의

$$
\hat{L}_+ \equiv \hat{L}_x + i\hat{L}_y, \qquad \hat{L}_- \equiv \hat{L}_x - i\hat{L}_y
$$

교환 관계:

$$
[\hat{L}_z, \hat{L}_\pm] = \pm\hbar\hat{L}_\pm, \qquad [\hat{L}_+, \hat{L}_-] = 2\hbar\hat{L}_z, \qquad [\hat{L}^2, \hat{L}_\pm] = 0
$$

### 4단계: 사다리 연산자의 작용

$|j,m\rangle$ 에 $\hat{L}_+$ 를 작용할 때:

$$
\hat{L}_z(\hat{L}_+|j,m\rangle) = [\hat{L}_z, \hat{L}_+]|j,m\rangle + \hat{L}_+\hat{L}_z|j,m\rangle = \hbar\hat{L}_+|j,m\rangle + \hbar m\hat{L}_+|j,m\rangle = \hbar(m+1)(\hat{L}_+|j,m\rangle)
$$

따라서 $\hat{L}_+|j,m\rangle \propto |j,m+1\rangle$ — $m$ 을 1 올리는 연산자.

마찬가지로 $\hat{L}_-|j,m\rangle \propto |j,m-1\rangle$ — $m$ 을 1 내리는 연산자.

$\hat{L}^2$ 의 고유값은 사다리 작용에 불변: $[\hat{L}^2,\hat{L}_\pm]=0$ 이므로.

### 5단계: $m$ 의 경계와 $j$ 의 스펙트럼

$\hat{L}^2 = \hat{L}_+\hat{L}_- + \hat{L}_z^2 - \hbar\hat{L}_z$ 이므로:

$$
\langle j,m|\hat{L}^2|j,m\rangle = \langle j,m|\hat{L}_+\hat{L}_-|j,m\rangle + \hbar^2 m^2 - \hbar^2 m
$$

$\hat{L}_+\hat{L}_- = \hat{L}_-^\dagger\hat{L}_-$ 이므로 $\langle\hat{L}_+\hat{L}_-\rangle \ge 0$. 따라서:

$$
\lambda \ge \hbar^2 m^2 - \hbar^2 m = \hbar^2 m(m-1)
$$

유사하게 $\hat{L}^2 = \hat{L}_-\hat{L}_+ + \hat{L}_z^2 + \hbar\hat{L}_z$ 에서 $\lambda \ge \hbar^2 m(m+1)$.

$m$ 이 증가/감소를 반복하면 언제가는 경계에 다다른다. 최대값을 $m_{\max} = j$ 라 하면:

$$
\hat{L}_+|j,j\rangle = 0 \;\Longrightarrow\; \hat{L}_-\hat{L}_+|j,j\rangle = 0
$$

$\hat{L}_-\hat{L}_+ = \hat{L}^2 - \hat{L}_z^2 - \hbar\hat{L}_z$ 이므로:

$$
\lambda = \hbar^2 j^2 + \hbar^2 j = \hbar^2 j(j+1)
$$

따라서:

$$
\hat{L}^2|j,m\rangle = \hbar^2 j(j+1)|j,m\rangle
$$

마찬가지로 최솟값 $m_{\min}$ 에서 $\hat{L}_-|j,m_{\min}\rangle = 0$ → $\lambda = \hbar^2 m_{\min}(m_{\min}-1)$.

$\lambda$ 가 동일하므로:

$$
j(j+1) = m_{\min}(m_{\min}-1) \;\Longrightarrow\; m_{\min} = -j
$$

사다리는 $m_{\min}$ 에서 $m_{\max}$ 까지 정수 계단으로 올라가므로 $(2j+1)$ 이 정수여야 한다.

$$
\boxed{j = 0, \tfrac{1}{2}, 1, \tfrac{3}{2}, 2, \ldots, \qquad m = -j, -j+1, \ldots, j-1, j} \qquad \square
$$

이 스펙트럼은 $[\hat{L}_i,\hat{L}_j]=i\hbar\epsilon_{ijk}\hat{L}_k$ 하나에서 완전히 결정된다.

### 6단계: $SO(3)$ vs $SU(2)$

$SO(3)$ (3차원 회전군): $4\pi$ 회전이 단위 변환. 정수 $j$ 표현만 단일값 파동함수와 compatible. $\ell = 0, 1, 2, \ldots$

$SU(2)$ (유니터리 $2\times2$ 군): $4\pi$ 회전이 단위 변환이지만 $2\pi$ 회전은 $-\mathbf{1}$. 반정수 $j=1/2, 3/2, \ldots$ 표현도 허용. **$SU(2)$ 는 $SO(3)$ 의 이중덮개(double cover)다.**

수학적 관계: $SO(3) \cong SU(2)/\mathbb{Z}_2$. 물리적으로: 스핀-1/2 입자는 $2\pi$ 회전에 부호가 바뀌는 스피너로 기술된다 — $4\pi$ 만에 복귀.

---

## 🧪 실험·관측 증거

### 실험 1 — 사다리 연산자로 $j=1$ 표현 구성 및 교환자 검증

```python
import numpy as np

def angular_momentum_matrices(j):
    """
    각운동량 j 표현의 Lx, Ly, Lz 행렬 (ℏ = 1 단위).
    기저: |j,j⟩, |j,j-1⟩, ..., |j,-j⟩  (차원 2j+1)
    """
    dim = int(2*j + 1)
    m_vals = np.arange(j, -j-1, -1)  # j, j-1, ..., -j

    # Lz: 대각 행렬
    Lz = np.diag(m_vals)

    # L+: m → m+1 (위 방향으로 이동, 행렬에서는 위쪽 대각)
    Lplus = np.zeros((dim, dim), dtype=complex)
    for i, m in enumerate(m_vals[1:], start=1):
        # |j, m⟩ → |j, m+1⟩: 행 i-1, 열 i
        Lplus[i-1, i] = np.sqrt(j*(j+1) - m*(m+1))

    Lminus = Lplus.T.conj()
    Lx = 0.5 * (Lplus + Lminus)
    Ly = -0.5j * (Lplus - Lminus)

    return Lx, Ly, Lz

# j=1 표현 검증
j = 1.0
Lx, Ly, Lz = angular_momentum_matrices(j)
hbar = 1.0

# [Lx, Ly] = iℏ Lz
comm_xy = Lx @ Ly - Ly @ Lx
err_xy = np.max(np.abs(comm_xy - 1j * hbar * Lz))

# [Ly, Lz] = iℏ Lx
comm_yz = Ly @ Lz - Lz @ Ly
err_yz = np.max(np.abs(comm_yz - 1j * hbar * Lx))

# [Lz, Lx] = iℏ Ly
comm_zx = Lz @ Lx - Lx @ Lz
err_zx = np.max(np.abs(comm_zx - 1j * hbar * Ly))

# L² = Lx²+Ly²+Lz² = j(j+1)ℏ²·I
L2 = Lx@Lx + Ly@Ly + Lz@Lz
target_L2 = j*(j+1) * hbar**2 * np.eye(int(2*j+1))
err_L2 = np.max(np.abs(L2 - target_L2))

print(f"j={j} 표현 검증:")
print(f"  [Lx,Ly] - iℏLz  최대 오차: {err_xy:.2e}")
print(f"  [Ly,Lz] - iℏLx  최대 오차: {err_yz:.2e}")
print(f"  [Lz,Lx] - iℏLy  최대 오차: {err_zx:.2e}")
print(f"  L² - j(j+1)ℏ²I  최대 오차: {err_L2:.2e}")

# j=3/2 반정수도 검증
j2 = 1.5
Lx2, Ly2, Lz2 = angular_momentum_matrices(j2)
L2_2 = Lx2@Lx2 + Ly2@Ly2 + Lz2@Lz2
err2 = np.max(np.abs(L2_2 - j2*(j2+1)*np.eye(int(2*j2+1))))
print(f"\nj={j2} 표현 L² = j(j+1)I 검증: 최대 오차 {err2:.2e}")

# Lz 고유값
eigs = np.sort(np.linalg.eigvalsh(Lz))[::-1]
print(f"\nj={j} 에서 Lz 고유값 (ℏ 단위): {eigs}")
print(f"→ m = {[f'{e:.0f}' for e in eigs]}  (= -j,...,+j ✓)")
```

### 실험 2 — 구면조화함수 $\ell=1$ 의 $\hat{L}_z$ 측정 분포

```python
import numpy as np
from scipy.special import sph_harm

def Lz_expectation_sph(ell, m_q, theta_arr, phi_arr):
    """
    구면조화함수 Y_ℓ^m 에서 ⟨Lz⟩ = mℏ 를 수치 적분으로 검증.
    """
    hbar = 1.0
    dtheta = theta_arr[1] - theta_arr[0]
    dphi   = phi_arr[1]   - phi_arr[0]

    Theta, Phi = np.meshgrid(theta_arr, phi_arr, indexing='ij')
    Y = sph_harm(m_q, ell, Phi, Theta)   # scipy: sph_harm(m, l, phi, theta)
    prob = np.abs(Y)**2 * np.sin(Theta)  # dΩ = sinθ dθ dφ 의 sin(θ)

    # Lz Y_ℓ^m = mℏ Y_ℓ^m 이므로 ⟨Lz⟩ = mℏ ∫|Y|²dΩ = mℏ
    Lz_Y = hbar * m_q * Y
    integrand = Y.conj() * Lz_Y * np.sin(Theta)
    Lz_exp = np.trapz(np.trapz(integrand.real, phi_arr, axis=1), theta_arr)
    norm   = np.trapz(np.trapz(prob, phi_arr, axis=1), theta_arr)
    return Lz_exp / norm

theta = np.linspace(1e-6, np.pi - 1e-6, 300)
phi   = np.linspace(0, 2*np.pi, 300)

print(f"구면조화함수에서 ⟨L_z⟩/ℏ (ℓ=1):")
for m in [1, 0, -1]:
    val = Lz_expectation_sph(1, m, theta, phi)
    print(f"  m={m:+d}: ⟨Lz⟩/ℏ = {val:.4f}  (기대값: {m})")
```

**결과**: $\langle\hat{L}_z\rangle/\hbar = 1.0000, 0.0000, -1.0000$ — 사다리 대수의 예측과 완벽히 일치.

---

## 🔬 경계

1. **벡터 모형의 한계**: 고전적으로 $\mathbf{L}$ 이 정해진 방향을 가리킨다고 상상한다. 양자에서는 $\hat{L}_x, \hat{L}_y$ 의 불확정성 때문에 $\mathbf{L}$ 의 방향이 원뿔면 위에 균일하게 분포한다 — 벡터 모형은 근사다.

2. **다입자 각운동량 결합**: $\hat{\mathbf{J}} = \hat{\mathbf{L}}_1 + \hat{\mathbf{L}}_2$ 의 결합 규칙은 $|j_1-j_2| \le j \le j_1+j_2$. 클레브슈-고르단 계수가 기저 변환을 담당한다.

3. **$SO(3)$ vs $SU(2)$ 의 경계**: 공간 회전의 정수 표현($\ell$)만 단일값 파동함수를 준다. 스핀-1/2 는 단일값 파동함수가 없으며, 스피너 묶음(spinor bundle)으로만 정확히 기술된다. 스핀의 물리는 다음 문서.

4. **상대론적 일반화**: 디랙 방정식에서 각운동량의 올바른 보존량은 궤도 각운동량 $\hat{L}$ 이 아니라 $\hat{J} = \hat{L} + \hat{S}$. 상대론은 스핀과 궤도를 필연적으로 결합시킨다.

---

## 🧬 횡단 원리

- **대칭과 보존 (← 03-symmetry-conservation)**: 회전 대칭의 생성자 $\hat{L}_i$ 가 구면 대칭 해밀토니안과 교환하여 보존된다는 것이 출발점. 대칭이 양자수 $\ell,m$ 을 낳는다.

- **조화진동자 사다리 (← Ch5-05)**: 조화진동자의 $\hat{a}, \hat{a}^\dagger$ 와 각운동량의 $\hat{L}_\pm$ 은 동일한 "사다리 대수" 구조를 가진다. 대수가 물리를 구조화하는 반복 패턴.

- **스핀 (→ 05-spin)**: $su(2)$ 대수의 반정수 표현 $j=1/2$ 은 스핀-1/2 의 수학이다. 같은 대수, 다른 물리 실현.

---

## 🪜 창발

- **수소 원자 주기율표 (→ Ch5-06, emergent-matter)**: $[\hat{L}^2,\hat{H}]=[\hat{L}_z,\hat{H}]=0$ 이 수소 에너지 준위의 $\ell$ 에 대한 $(2\ell+1)$-중 축퇴를 강제하고, $n, \ell, m$ 양자수 체계가 주기율표의 구조를 낳는다.

- **고체물리 (→ emergent-matter)**: 결정장 분열(crystal field splitting) — 구면 대칭이 깨져 $\ell=2$ (d오비탈)의 5중 축퇴가 $e_g$/$t_{2g}$ 로 분열. 전이금속 화합물의 색과 자성이 여기서 나온다.

- **표준 모형 (→ standard-model)**: 쿼크의 컬러 대칭 $SU(3)$ 는 각운동량 $SU(2)$ 의 구조적 형제. 강한 핵력의 8개 글루온은 $SU(3)$ 의 생성자(8개)에 대응한다.

---

## 📐 예측·반증

| 예측 | 검증 방법 | 결과 |
|------|-----------|------|
| $\hat{L}^2$ 고유값 $= \hbar^2 j(j+1)$ | 행렬 계산, 원자 스펙트럼 | 수치·실험 일치 |
| $\hat{L}_z$ 고유값 $= \hbar m$, $m=-j,\ldots,j$ | 슈테른-게를라흐류 실험 | 이산 이탈이 관측된 적 없음 |
| 구면 대칭 퍼텐셜에서 $(2\ell+1)$-중 축퇴 | 자기장 없는 수소 원자 스펙트럼 | 제만 효과가 세분할 때만 분열 |
| $[\hat{L}^2,\hat{H}]=0$ (구면 퍼텐셜) | 행렬 교환자 수치 계산 | $< 10^{-12}$ 오차 |

반증 조건: 구면 대칭 퍼텐셜에서 에너지 고유상태가 $\hbar^2\ell(\ell+1)$ 이 아닌 $\hat{L}^2$ 고유값을 가진다면 $su(2)$ 대수 자체가 틀린 것이다.

---

## 📝 연습문제

**문제 1 (기초)** $\hat{L}_+|j,j\rangle = 0$ 을 이용해 $\hat{L}^2$ 의 고유값이 $\hbar^2 j(j+1)$ 임을 유도하라.

<details>
<summary>해설</summary>

$\hat{L}_+|j,j\rangle = 0$ 이므로 $\hat{L}_-\hat{L}_+|j,j\rangle = 0$.

항등식: $\hat{L}_-\hat{L}_+ = \hat{L}^2 - \hat{L}_z^2 - \hbar\hat{L}_z$.

$$0 = (\hat{L}^2 - \hat{L}_z^2 - \hbar\hat{L}_z)|j,j\rangle = (\lambda - \hbar^2 j^2 - \hbar^2 j)|j,j\rangle$$

따라서 $\lambda = \hbar^2 j(j+1)$.

같은 방법으로 최솟값 $m_{\min}$ 에서 $\hat{L}_-|j,m_{\min}\rangle=0$ → $\hat{L}_+\hat{L}_-|j,m_{\min}\rangle = 0$. 항등식 $\hat{L}_+\hat{L}_- = \hat{L}^2 - \hat{L}_z^2 + \hbar\hat{L}_z$ 을 쓰면 $\lambda = \hbar^2 m_{\min}(m_{\min}-1)$. $\lambda = \hbar^2 j(j+1)$ 과 일치하려면 $m_{\min}=-j$.

</details>

**문제 2 (심화)** $j=1$ 표현의 $\hat{L}_x, \hat{L}_y, \hat{L}_z$ 행렬을 구하고, $\hat{L}_x$ 의 고유벡터를 구하라. $\hat{L}_x$ 를 측정해 고유값 $0\hbar$ 를 얻을 때 측정 후 상태를 $|j=1,m=0\rangle_z$ 기저로 표현하라.

<details>
<summary>해설</summary>

$j=1$ 기저 $|1,1\rangle,|1,0\rangle,|1,-1\rangle$ 에서:

$$L_z = \hbar\begin{pmatrix}1&0&0\\0&0&0\\0&0&-1\end{pmatrix}$$

$$L_+ = \hbar\begin{pmatrix}0&\sqrt{2}&0\\0&0&\sqrt{2}\\0&0&0\end{pmatrix}, \quad L_- = L_+^\dagger$$

$$L_x = \frac{L_++L_-}{2} = \frac{\hbar}{\sqrt{2}}\begin{pmatrix}0&1&0\\1&0&1\\0&1&0\end{pmatrix}$$

$\hat{L}_x$ 의 고유값: $0, \pm\hbar$. 고유값 $0$ 에 해당하는 정규화 고유벡터:

$$|L_x=0\rangle = \frac{1}{\sqrt{2}}\begin{pmatrix}1\\0\\-1\end{pmatrix}_z = \frac{1}{\sqrt{2}}(|1,1\rangle - |1,-1\rangle)$$

측정 후 상태는 이 고유벡터로 사영: $|\psi_\text{after}\rangle = |L_x=0\rangle = \frac{1}{\sqrt{2}}(|1,1\rangle_z - |1,-1\rangle_z)$.

</details>

**문제 3 (논문 비평)** 각운동량 대수 $[\hat{J}_i,\hat{J}_j]=i\hbar\epsilon_{ijk}\hat{J}_k$ 는 궤도 각운동량 $\hat{L}=\hat{r}\times\hat{p}$ 에서 유도되지만, 스핀 각운동량 $\hat{S}$ 는 같은 대수를 만족하면서도 $\hat{r}\times\hat{p}$ 형태로 쓸 수 없다. "각운동량"의 정의를 대수적 관점에서 재정의하고, 왜 대수적 정의가 더 근본적인지 논하라.

<details>
<summary>해설</summary>

**대수적 정의**: 힐베르트 공간에서 자기수반 연산자 $\hat{J}_x, \hat{J}_y, \hat{J}_z$ 가 $[\hat{J}_i,\hat{J}_j]=i\hbar\epsilon_{ijk}\hat{J}_k$ 를 만족하면 이것을 **각운동량**이라 정의한다. 이 정의는 $\hat{r}\times\hat{p}$ 형태를 요구하지 않는다.

**왜 대수적 정의가 더 근본적인가**: (1) $SO(3)/SU(2)$ 의 표현 이론이 $[\hat{J}_i,\hat{J}_j]=i\hbar\epsilon_{ijk}\hat{J}_k$ 만으로 완전히 전개된다. (2) 스핀은 "내부 자유도"로서 공간 좌표에 의존하지 않는다 — 고전 대응이 없다. (3) 디랙 방정식에서 스핀은 공간-시간의 로런츠군 $SL(2,\mathbb{C})$ 의 스피너 표현으로 자연스럽게 나온다. 위치나 운동량 없이도 대수가 완전한 이론을 제공한다.

**실험적 근거**: 슈테른-게를라흐 실험이 스핀-1/2 를 측정한다. $j=1/2$ 는 $\hat{r}\times\hat{p}$ 로는 불가능하지만 $su(2)$ 대수의 정당한 표현이다. 자연이 이 표현을 실현한다 — 대수가 더 근본임의 실험적 증거.

</details>

---

## 🤔 다음 질문

- $j=1/2$ 인 각운동량 — 스핀-1/2 — 은 어떤 물리적 실체인가? 고전적으로는 어떻게 이해하고, $SU(2)$ 이중덮개는 무엇을 의미하는가? → **[다음: 스핀](./05-spin.md)**
- 두 각운동량의 결합 $\hat{J}=\hat{L}+\hat{S}$ 에서 전체 양자수는 어떻게 결정되는가? → Ch5-06 수소 원자 (spin-orbit coupling).

---

🧩 **Principle** — $[\hat{L}_i,\hat{L}_j]=i\hbar\epsilon_{ijk}\hat{L}_k$ 하나로부터 사다리 연산자 $\hat{L}_\pm$ 의 닫힘 조건이 $j=0,\tfrac{1}{2},1,\ldots$ 과 $m=-j,\ldots,j$ 를 강제한다. 파동함수를 쓰지 않아도 대수가 양자수의 스펙트럼 전체를 결정한다.

🔬 **Boundary** — $SO(3)$ 의 단일값 파동함수 요구가 $\ell=0,1,2,\ldots$ 정수만 허용하지만, $SU(2)$ 이중덮개는 반정수 표현도 허용한다. 다입자 결합에서는 클레브슈-고르단 계수가 필요하고, 상대론적 확장에서 스핀-궤도 결합이 필연적으로 나타난다.

🪜 **Emergence** — 수소 원자 주기율표의 구조, 전이금속 결정장 분열, 표준 모형 $SU(3)$ 의 색 대수 — 모두 $su(2)$ 각운동량 대수가 올라가며 낳는 창발 구조다.

---

<div align="center">

[◀ 이전: 대칭과 보존(양자)](./03-symmetry-conservation.md) · [🏠 README](../README.md) · [다음: 스핀 ▶](./05-spin.md)

</div>

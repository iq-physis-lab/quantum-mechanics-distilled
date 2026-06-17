# ⚛️ 4-5. 스핀

1922년 슈테른-게를라흐 실험은 은 원자 빔이 자기장 속에서 **정확히 두 점**으로 나뉘는 것을 보았다. 고전적으로 회전하는 구를 상상했다면 연속적인 선이어야 했다. 그 두 점은 고전적 대응이 없는 자유도 — **스핀** — 의 존재를 선언했다. 스핀은 동일한 교환자 대수 $[\hat{S}_i,\hat{S}_j]=i\hbar\epsilon_{ijk}\hat{S}_k$ 를 만족하지만 $\hat{\mathbf{r}}\times\hat{\mathbf{p}}$ 로 표현되지 않는다. $2\pi$ 회전에 부호가 바뀌는 스피너, $SU(2)$ 의 이중덮개 — 이것은 양자역학이 자연에 강제한 고전 너머의 구조다.

---

## 🎯 핵심 질문

슈테른-게를라흐가 관찰한 두 점은 무엇을 의미하는가? 스핀-1/2 는 $su(2)$ 대수의 어느 표현이고, 파울리 행렬은 어디서 오는가? 스피너가 $4\pi$ 만에 복귀하는 이유는 무엇이고, $SU(2)$ 이중덮개란 정확히 무슨 뜻인가?

---

## 🌍 어디서 나타나나

- **슈테른-게를라흐(1922)**: 은 원자(바깥 전자 $s=1/2$)가 불균일 자기장에서 두 점으로 분리. $4s^1$ 전자의 고전 궤도 각운동량은 0이지만 두 점이 나타남 — 스핀의 첫 발견. 세 점도 아니고 연속도 아닌 정확히 두 점이 $j=1/2$ 임을 증명한다.
- **전자 스핀 공명(ESR) · 핵자기 공명(NMR, MRI)**: $\hat{S}_z$ 의 두 상태 $|\uparrow\rangle$, $|\downarrow\rangle$ 사이의 전이를 전파로 조종. 라모어 진동수 $\omega_L = g\mu_B B/\hbar$ 에서 공명. MRI 는 양성자 스핀의 NMR 신호로 신체 내부를 이미징한다.
- **파울리 배타 원리**: 두 전자가 동일한 양자 상태를 점유하지 못한다. 스핀-통계 정리로 페르미온($s=1/2$)은 반대칭 파동함수 — 원자 껍질 구조, 화학 주기율, 금속의 전기 전도, 백색왜성의 축퇴압, 중성자별의 안정성의 기반.
- **자발 자화(강자성)**: 스핀들의 쌍 사이 교환 상호작용이 스핀 정렬을 일으킨다. 하이젠베르크 모형 $\hat{H} = -J\sum_{i,j}\hat{\mathbf{S}}_i\cdot\hat{\mathbf{S}}_j$. $J>0$ 이면 강자성, $J<0$ 이면 반강자성. 영구자석의 물리적 기원.
- **위상 양자 컴퓨터**: 스핀-1/2 큐비트가 블로흐 구 위에서 단위 벡터로 기술된다. 단일 큐비트 게이트는 $SU(2)$ 회전으로 구현 — Hadamard 게이트는 $(\hat{x}+\hat{z})/\sqrt{2}$ 축 주위 $\pi$ 회전, Pauli-X 게이트는 $\hat{x}$ 축 주위 $\pi$ 회전이다.
- **스핀-궤도 결합**: 원자핵 주위를 도는 전자가 핵 전기장을 유효 자기장으로 경험 — 스핀과 궤도의 상호작용 $\hat{H}_{SO} \propto \hat{\mathbf{L}}\cdot\hat{\mathbf{S}}$. 수소 미세구조, 전이금속 산화물의 물성, 위상 절연체의 보호 표면 상태가 여기서 나온다.

---

## 🔍 직관의 함정

**함정 1: "스핀은 전자가 자전하기 때문이다"**

전자가 고전적으로 자전한다면 적도면 속도가 빛보다 훨씬 빠야 한다(전자 반지름 $r_e \approx 10^{-15}$ m). 스핀은 고전적 자전 운동의 양자화가 아니다. $\hat{\mathbf{r}}\times\hat{\mathbf{p}}$ 형태가 아닌, 독립적 내부 자유도다.

**함정 2: "스핀-1/2 는 $\ell=1/2$ 각운동량이다"**

궤도 각운동량 $\hat{L}$ 은 $\ell = 0, 1, 2, \ldots$ (정수만). 스핀은 동일한 $su(2)$ 대수를 만족하지만 $j=1/2$ 의 반정수 표현이다. $SO(3)$ 의 단일값 파동함수를 요구하면 $\ell$ 은 정수이어야 하지만, 스핀은 파동함수가 아닌 스피너(2-component column vector)로 기술되므로 $s=1/2$ 이 허용된다.

**함정 3: "$2\pi$ 회전이면 원래 상태로 돌아온다"**

보통 물리 대상은 $2\pi$ 회전에 불변이지만 스피너는 **$2\pi$ 회전에 부호가 반전**된다. $4\pi$ 만에 복귀. 이것은 수학적 기이함이 아니라 중성자 간섭 실험(Rauch et al., 1975)으로 실측된 사실이다.

---

## ⚙️ 제1원리 유도

### 1단계: $j=1/2$ 표현의 필연성

각운동량 대수 $[\hat{J}_i,\hat{J}_j]=i\hbar\epsilon_{ijk}\hat{J}_k$ 에서 허용 가능한 $j$ 는 $0, 1/2, 1, 3/2, \ldots$ 임을 이전 문서에서 유도했다. $j=1/2$ 표현의 차원은 $2j+1 = 2$. 기저: $|1/2, +1/2\rangle \equiv |\uparrow\rangle$, $|1/2, -1/2\rangle \equiv |\downarrow\rangle$.

### 2단계: 파울리 행렬의 유도

$j=1/2$ 에서 사다리 연산자의 작용:

$$
\hat{J}_+|\downarrow\rangle = \hbar\sqrt{j(j+1)-m(m+1)}\bigg|_{m=-1/2}|\uparrow\rangle = \hbar\cdot 1 \cdot |\uparrow\rangle
$$

$$
\hat{J}_-|\uparrow\rangle = \hbar\sqrt{j(j+1)-m(m-1)}\bigg|_{m=+1/2}|\downarrow\rangle = \hbar\cdot 1\cdot |\downarrow\rangle
$$

$\hat{S}_z$, $\hat{S}_x = (\hat{S}_+ + \hat{S}_-)/2$, $\hat{S}_y = (\hat{S}_+ - \hat{S}_-)/(2i)$ 를 $\{|\uparrow\rangle, |\downarrow\rangle\}$ 기저의 $2\times2$ 행렬로:

$$
\hat{S}_z = \frac{\hbar}{2}\begin{pmatrix}1&0\\0&-1\end{pmatrix}, \quad
\hat{S}_x = \frac{\hbar}{2}\begin{pmatrix}0&1\\1&0\end{pmatrix}, \quad
\hat{S}_y = \frac{\hbar}{2}\begin{pmatrix}0&-i\\i&0\end{pmatrix}
$$

**파울리 행렬** $\sigma_i = 2\hat{S}_i/\hbar$:

$$
\boxed{\sigma_x = \begin{pmatrix}0&1\\1&0\end{pmatrix}, \quad \sigma_y = \begin{pmatrix}0&-i\\i&0\end{pmatrix}, \quad \sigma_z = \begin{pmatrix}1&0\\0&-1\end{pmatrix}}
$$

이들은 $su(2)$ 리 대수의 생성자다.

### 3단계: 파울리 행렬의 대수적 성질

$$
[\sigma_i, \sigma_j] = 2i\epsilon_{ijk}\sigma_k, \qquad \{\sigma_i, \sigma_j\} = 2\delta_{ij}\mathbf{1}
$$

특히:

$$
\sigma_i^2 = \mathbf{1}, \quad \sigma_x\sigma_y = i\sigma_z, \quad \sigma_x\sigma_y\sigma_z = i\mathbf{1}
$$

축약 공식: $(\boldsymbol{\sigma}\cdot\mathbf{a})(\boldsymbol{\sigma}\cdot\mathbf{b}) = (\mathbf{a}\cdot\mathbf{b})\mathbf{1} + i\boldsymbol{\sigma}\cdot(\mathbf{a}\times\mathbf{b})$.

### 4단계: 회전 연산자와 $4\pi$ 주기성

임의의 축 $\hat{n}$ 주위 각도 $\phi$ 회전의 스핀-1/2 표현:

$$
U_n(\phi) = e^{-i\phi\hat{\mathbf{n}}\cdot\hat{\mathbf{S}}/\hbar} = e^{-i\phi(\hat{n}\cdot\boldsymbol{\sigma})/2}
$$

$\sigma_i^2=\mathbf{1}$ 을 이용해 지수 함수를 전개:

$$
e^{-i\phi\hat{n}\cdot\boldsymbol{\sigma}/2} = \cos\!\frac{\phi}{2}\mathbf{1} - i\sin\!\frac{\phi}{2}(\hat{n}\cdot\boldsymbol{\sigma})
$$

$\phi = 2\pi$ (한 바퀴):

$$
U_n(2\pi) = \cos\pi\,\mathbf{1} - i\sin\pi\,(\hat{n}\cdot\boldsymbol{\sigma}) = -\mathbf{1}
$$

스피너에 $-\mathbf{1}$ 이 작용 — **부호 반전**. $\phi = 4\pi$ 에서만 $U_n(4\pi) = +\mathbf{1}$.

$$
\boxed{|\psi\rangle \;\xrightarrow{2\pi \text{ 회전}}\; -|\psi\rangle, \qquad |\psi\rangle \;\xrightarrow{4\pi \text{ 회전}}\; +|\psi\rangle} \qquad \square
$$

### 5단계: $SU(2)$ 이중덮개

$SU(2)$: $2\times2$ 유니터리 행렬 $U$ 중 $\det(U)=1$ 인 군.

$$
U = \begin{pmatrix}\alpha & -\beta^* \\ \beta & \alpha^*\end{pmatrix}, \qquad |\alpha|^2+|\beta|^2=1
$$

위상공간으로서 $SU(2) \cong S^3$ (4차원 구면). 이에 비해 $SO(3) \cong \mathbb{RP}^3$(실 사영공간). 이 두 군의 관계:

$$
SO(3) \cong SU(2)/\mathbb{Z}_2
$$

준동형사상 $\Pi: SU(2)\to SO(3)$: $U \mapsto R$ ($U$ 가 $\mathbf{r}$ 에 작용해 회전 $R$). **$U$ 와 $-U$ 가 같은 $R$ 을 준다** — 2:1 대응. $SU(2)$ 가 $SO(3)$ 의 이중덮개다.

물리적 의미: 스피너는 $SO(3)$ 의 표현이 아니라 $SU(2)$ 의 표현이다. 공간에서 $2\pi$ 회전 = $SO(3)$ 에서의 항등이지만, $SU(2)$ 에서는 $-\mathbf{1}$ — 스피너가 부호를 바꾼다.

### 6단계: 스피너의 블로흐 구 표현

일반적인 스핀-1/2 상태:

$$
|\psi\rangle = \cos\frac{\theta}{2}|\uparrow\rangle + e^{i\varphi}\sin\frac{\theta}{2}|\downarrow\rangle
$$

매개변수 $(\theta, \varphi)$ 는 **블로흐 구**(Bloch sphere) 위의 점을 결정한다. 블로흐 벡터:

$$
\mathbf{n} = (\sin\theta\cos\varphi, \sin\theta\sin\varphi, \cos\theta) = (\langle\hat{\sigma}_x\rangle, \langle\hat{\sigma}_y\rangle, \langle\hat{\sigma}_z\rangle)
$$

북극 $\theta=0$: $|\uparrow\rangle$. 남극 $\theta=\pi$: $|\downarrow\rangle$. 적도: $\hat{x}$ 고유상태 $|+\rangle=(|\uparrow\rangle+|\downarrow\rangle)/\sqrt{2}$ 등.

---

## 🧪 실험·관측 증거

### 실험 1 — 파울리 행렬 교환자 검증 및 스핀 기댓값 계산

```python
import numpy as np

# 파울리 행렬
sx = np.array([[0, 1], [1, 0]], dtype=complex)
sy = np.array([[0, -1j], [1j, 0]], dtype=complex)
sz = np.array([[1, 0], [0, -1]], dtype=complex)
I2 = np.eye(2, dtype=complex)
hbar = 1.0

S = [hbar/2 * sx, hbar/2 * sy, hbar/2 * sz]
sigma = [sx, sy, sz]
names = ['x', 'y', 'z']

# 교환자 [Si, Sj] = iℏ ε_ijk Sk
eps = np.zeros((3,3,3))
eps[0,1,2] = eps[1,2,0] = eps[2,0,1] = 1
eps[0,2,1] = eps[2,1,0] = eps[1,0,2] = -1

print("파울리 행렬 교환자 검증: [Si, Sj] = iℏ ε_ijk Sk")
for i in range(3):
    for j in range(3):
        comm = S[i] @ S[j] - S[j] @ S[i]
        expected = sum(1j*hbar * eps[i,j,k] * S[k] for k in range(3))
        err = np.max(np.abs(comm - expected))
        if err > 1e-14:
            print(f"  [S{names[i]}, S{names[j]}]: 오차 {err:.2e}  FAIL")
        else:
            print(f"  [S{names[i]}, S{names[j]}] = iℏε S_k ✓  (오차 {err:.2e})")

# 반교환자 {σi, σj} = 2δij·I
print("\n반교환자 검증: {σi, σj} = 2δij·I")
for i in range(3):
    for j in range(3):
        anticomm = sigma[i] @ sigma[j] + sigma[j] @ sigma[i]
        expected = 2 * (1 if i==j else 0) * I2
        err = np.max(np.abs(anticomm - expected))
        print(f"  {{σ{names[i]}, σ{names[j]}}}: 오차 {err:.2e}  {'✓' if err<1e-14 else 'FAIL'}")

# 블로흐 벡터에서 기댓값
def bloch_expectations(theta, phi):
    """(θ,φ) 블로흐 벡터 상태에서 ⟨Sx⟩, ⟨Sy⟩, ⟨Sz⟩"""
    psi = np.array([np.cos(theta/2),
                    np.exp(1j*phi)*np.sin(theta/2)])
    return tuple((psi.conj() @ (hbar/2*s) @ psi).real for s in [sx, sy, sz])

print("\n블로흐 구 상태의 기댓값:")
for name, th, ph in [("↑ (북극)    ", 0,       0),
                      ("↓ (남극)    ", np.pi,   0),
                      ("|+x⟩ (적도) ", np.pi/2, 0),
                      ("|+y⟩ (적도) ", np.pi/2, np.pi/2)]:
    ex, ey, ez = bloch_expectations(th, ph)
    print(f"  {name}: ⟨Sx⟩={ex:.3f}, ⟨Sy⟩={ey:.3f}, ⟨Sz⟩={ez:.3f}  (ℏ/2 단위)")
```

### 실험 2 — $2\pi$ 회전에서의 부호 반전: 스피너의 $4\pi$ 주기

```python
import numpy as np

def spin_rotation(nx, ny, nz, phi, hbar=1.0):
    """
    스핀-1/2: n̂ 축 주위 φ 회전
    U(φ) = cos(φ/2)·I - i sin(φ/2) (n·σ)
    """
    sx_ = np.array([[0,1],[1,0]], dtype=complex)
    sy_ = np.array([[0,-1j],[1j,0]], dtype=complex)
    sz_ = np.array([[1,0],[0,-1]], dtype=complex)
    n_dot_sigma = nx*sx_ + ny*sy_ + nz*sz_
    return np.cos(phi/2)*np.eye(2) - 1j*np.sin(phi/2)*n_dot_sigma

# 초기 상태 |↑⟩
psi0 = np.array([1.0, 0.0], dtype=complex)

print("스핀-1/2 z축 회전에서의 부호 변화:")
for angle, label in [(np.pi, "π"), (2*np.pi, "2π"), (4*np.pi, "4π")]:
    U = spin_rotation(0, 0, 1, angle)
    psi_rot = U @ psi0
    phase = psi_rot[0] / psi0[0] if abs(psi0[0]) > 1e-10 else psi_rot[1]/psi0[1]
    print(f"  {label} 회전: U|↑⟩ = {psi_rot[0]:.4f}|↑⟩ + {psi_rot[1]:.4f}|↓⟩  "
          f"(위상인자 ≈ {phase:.4f})")

# 정수 스핀 j=1 과의 비교
sx1 = np.array([[0,1,0],[1,0,1],[0,1,0]], dtype=complex) / np.sqrt(2)
sz1 = np.diag([1., 0., -1.])
def spin1_rotation(phi):
    """j=1, z축 회전"""
    n_dot_J = sz1  # z축
    from scipy.linalg import expm
    return expm(-1j * phi * n_dot_J)

print("\n정수 스핀 j=1 z축 회전 대각원소 (2π vs 4π):")
psi1 = np.array([1., 0., 0.], dtype=complex)  # |j=1,m=1⟩
from scipy.linalg import expm
for angle, label in [(2*np.pi, "2π"), (4*np.pi, "4π")]:
    U1 = expm(-1j * angle * sz1)
    psi1_rot = U1 @ psi1
    print(f"  {label}: U₁|1,1⟩ = {psi1_rot[0]:.4f}|1,1⟩  (위상인자 ≈ {psi1_rot[0]:.4f})")

print("\n→ 스핀-1/2: 2π에서 -1 (부호 반전), 4π에서 +1 (복귀)")
print("→ 정수 스핀: 2π에서 +1 (이미 복귀)")
print("→ SU(2)의 이중덮개 구조 수치 확인 완료")
```

**결과**:
- 스핀-1/2: $2\pi$ 회전 → 부호 $-1$, $4\pi$ 회전 → $+1$
- 정수 스핀($j=1$): $2\pi$ 회전 → $+1$ (즉시 복귀)

$SU(2)$ 이중덮개 구조의 수치 확인. Rauch(1975)의 중성자 간섭 실험은 이것을 실측으로 확인했다.

---

## 🔬 경계

1. **스핀-통계 정리**: 정수 스핀 입자(보존) — 대칭 다체 파동함수, 보스-아인슈타인 통계. 반정수 스핀(페르미온) — 반대칭 파동함수, 페르미-디랙 통계. 이 연결은 상대론적 양자장론에서 처음으로 **엄밀하게 증명**된다(파울리, 1940). 비상대론적 양자역학에서는 별도의 공준으로 도입해야 한다.

2. **스핀과 상대론**: 디랙 방정식은 $j=1/2$ 스핀을 시공간 대칭 $SL(2,\mathbb{C})$ 의 스피너 표현으로 **자동**으로 도출한다. 스핀은 비상대론적 양자역학에서는 추가 공준이지만, 상대론적 장론에서는 필연이다.

3. **스핀 측정의 기저 의존**: $\hat{S}_z$ 의 $|\uparrow\rangle, |\downarrow\rangle$ 은 고정된 실체가 아니라 측정 축(자기장 방향)에 의존한다. 블로흐 구에서 측정 축을 바꾸면 고유기저가 바뀐다. 벨 부등식 위반이 이 기저 의존성의 비국소적 귀결이다.

4. **$g$-인자와 이상 자기 모멘트**: 전자 스핀의 자기 모멘트 $\mu_e = -g_e\mu_B\hat{S}/\hbar$. 고전 예상 $g=1$ 대신 $g_e \approx 2$ (디랙 방정식의 예측). 실제로는 $g_e = 2.00231930436\ldots$ — 양자전기역학(QED) 루프 보정. QED 의 가장 정밀한 검증.

---

## 🧬 횡단 원리

- **각운동량 대수 (← 04-angular-momentum)**: 스핀은 같은 $su(2)$ 대수의 $j=1/2$ 표현. 사다리 연산자, 공통 고유기저, 불확정성 관계가 동일하게 적용된다.

- **이중슬릿 (← Ch1-04)**: 스피너의 $4\pi$ 주기성은 중성자 간섭계로 실측된다. 경로에 따른 위상 차이가 스핀 회전에서 온다 — 파동-입자 이중성의 스핀 버전.

- **큐비트 (→ quantum-information)**: 스핀-1/2 는 양자 컴퓨터의 기본 단위 큐비트다. 블로흐 구 위의 점 = 큐비트 상태. $SU(2)$ 회전 = 단일 큐비트 게이트. 파울리 행렬이 양자 컴퓨팅의 기본 언어.

---

## 🪜 창발

- **파울리 배타 원리와 물질의 안정성 (→ emergent-matter)**: 전자는 페르미온이므로 같은 양자 상태를 두 전자가 점유할 수 없다. 원자의 전자 껍질 구조, 화학 주기성, 고체의 전기 전도성 — 모두 스핀-1/2 페르미온 본성에서 창발.

- **자성과 교환 상호작용 (→ emergent-matter)**: 하이젠베르크 모형 $\hat{H}=-J\sum\hat{\mathbf{S}}_i\cdot\hat{\mathbf{S}}_j$. 강자성/반강자성의 선택은 교환 적분 $J$ 의 부호. 자발 자화는 스핀 자유도의 집단적 창발.

- **표준 모형의 페르미온 (→ standard-model)**: 쿼크와 렙톤은 모두 $s=1/2$ 스피너. 디랙 방정식이 이들의 동역학을 기술. 힉스 메커니즘이 이들에게 질량을 준다. 물질 입자의 스핀 구조가 자연의 모든 물질 존재의 기반.

- **위상 절연체 (→ emergent-matter)**: 시간 역전 대칭과 스핀-궤도 결합이 위상적으로 보호된 표면 상태를 낳는다. 전자 스핀의 헬리칼 구조가 위상 보호의 핵심.

---

## 📐 예측·반증

| 예측 | 검증 방법 | 결과 |
|------|-----------|------|
| 슈테른-게를라흐: 정확히 두 점 | 실험 | 1922년 확인 |
| $[\hat{S}_i,\hat{S}_j]=i\hbar\epsilon_{ijk}\hat{S}_k$ | 파울리 행렬 교환자 | 수치 오차 $<10^{-14}$ |
| $2\pi$ 회전에 부호 반전 | 중성자 간섭계 (Rauch 1975) | 실측 확인 |
| 스핀-1/2 측정: $\pm\hbar/2$ 만 | 모든 ESR/NMR 실험 | 이외의 결과 없음 |
| $g_e \approx 2.00231930\ldots$ | QED 계산 + 펜닝 트랩 | $10^{-12}$ 정밀도 일치 |

반증 조건: 스핀-1/2 계에서 세 점(또는 그 이상)의 슈테른-게를라흐 결과가 나온다면 $su(2)$ 대수 자체가 틀린 것이다.

---

## 📝 연습문제

**문제 1 (기초)** 스핀-1/2 입자가 상태 $|\psi\rangle = \frac{1}{\sqrt{3}}|\uparrow\rangle + \sqrt{\frac{2}{3}}|\downarrow\rangle$ 에 있다. (a) $\hat{S}_z$ 를 측정할 때 각 결과의 확률을 구하라. (b) $\langle\hat{S}_z\rangle$ 를 계산하라. (c) $(\Delta S_z)^2$ 를 구하라.

<details>
<summary>해설</summary>

**(a)** 확률:
$$P(+\hbar/2) = |1/\sqrt{3}|^2 = 1/3, \qquad P(-\hbar/2) = |\sqrt{2/3}|^2 = 2/3$$

**(b)** 기댓값:
$$\langle\hat{S}_z\rangle = \frac{1}{3}\cdot\frac{\hbar}{2} + \frac{2}{3}\cdot\left(-\frac{\hbar}{2}\right) = \frac{\hbar}{6} - \frac{\hbar}{3} = -\frac{\hbar}{6}$$

**(c)** 분산:
$$\langle\hat{S}_z^2\rangle = \frac{1}{3}\cdot\frac{\hbar^2}{4} + \frac{2}{3}\cdot\frac{\hbar^2}{4} = \frac{\hbar^2}{4}$$

$$(\Delta S_z)^2 = \langle\hat{S}_z^2\rangle - \langle\hat{S}_z\rangle^2 = \frac{\hbar^2}{4} - \frac{\hbar^2}{36} = \frac{8\hbar^2}{36} = \frac{2\hbar^2}{9}$$

$\Delta S_z = \hbar\sqrt{2}/3$.

</details>

**문제 2 (심화)** $\hat{S}_x = +\hbar/2$ 의 고유상태 $|+x\rangle$ 를 구하고, 이 상태에서 $\hat{S}_y$ 를 측정할 때 결과가 $+\hbar/2$ 일 확률을 구하라. 불확정성 $\Delta S_x \Delta S_y \ge \frac{\hbar}{2}|\langle\hat{S}_z\rangle|$ 을 검증하라.

<details>
<summary>해설</summary>

$\hat{S}_x$ 의 고유값 방정식: $\frac{\hbar}{2}\begin{pmatrix}0&1\\1&0\end{pmatrix}\begin{pmatrix}\alpha\\\beta\end{pmatrix} = \frac{\hbar}{2}\begin{pmatrix}\alpha\\\beta\end{pmatrix}$, 즉 $\alpha=\beta$.

$$|+x\rangle = \frac{1}{\sqrt{2}}\begin{pmatrix}1\\1\end{pmatrix} = \frac{1}{\sqrt{2}}(|\uparrow\rangle + |\downarrow\rangle)$$

$\hat{S}_y$ 고유상태: $|+y\rangle = \frac{1}{\sqrt{2}}\begin{pmatrix}1\\i\end{pmatrix}$.

$$P(+\hbar/2 \text{ for } S_y) = |\langle+y|+x\rangle|^2 = \left|\frac{1}{\sqrt{2}}\begin{pmatrix}1&-i\end{pmatrix}\cdot\frac{1}{\sqrt{2}}\begin{pmatrix}1\\1\end{pmatrix}\right|^2 = \left|\frac{1-i}{2}\right|^2 = \frac{1}{2}$$

불확정성 검증: $|+x\rangle$ 에서 $\langle\hat{S}_x\rangle = +\hbar/2$ 이므로 $\Delta S_x = 0$? 아니다:

$$\langle\hat{S}_x^2\rangle = \hbar^2/4, \quad \langle\hat{S}_x\rangle^2 = \hbar^2/4 \implies \Delta S_x = 0$$

이것은 $|+x\rangle$ 가 $\hat{S}_x$ 의 고유상태이므로 당연. $\langle\hat{S}_z\rangle_{|+x\rangle} = 0$. 불확정성 하한 $= 0$, $\Delta S_x \cdot \Delta S_y = 0 \cdot (\hbar/2) = 0 \ge 0$ 으로 성립.

더 흥미로운 경우: 균등 중첩 $|\psi\rangle=|\uparrow\rangle$ 에서 $\langle\hat{S}_z\rangle=\hbar/2$, 불확정성 하한 $=\hbar^2/4$, $\Delta S_x\Delta S_y = (\hbar/2)(\hbar/2) = \hbar^2/4$ — 등호!

</details>

**문제 3 (논문 비평)** Rauch et al. (1975)의 중성자 간섭계 실험은 스피너의 $4\pi$ 주기성을 처음으로 직접 측정했다. 이 실험의 설계 원리, 측정 결과의 의미, 그리고 "부호 반전이 물리적으로 관측 가능한가?"라는 질문에 대한 답을 논하라.

<details>
<summary>해설</summary>

**실험 설계**: 단결정 실리콘 완벽 결정 간섭계를 사용. 중성자 빔을 둘로 나누어 한 경로에만 자기장을 걸어 스핀 회전. 두 경로를 재결합하면 간섭 무늬가 생긴다. 자기장 강도(= 회전각)를 변화시키면 간섭 무늬가 이동.

**측정 결과**: 회전각 $\phi=4\pi$ 에서 간섭 무늬가 $2\pi$ 에서보다 다르게 나타난다. 구체적으로 $4\pi$ 주기의 간섭 패턴이 관측됨. 이것은 스피너가 $2\pi$ 에서 부호를 바꾸고 $4\pi$ 에서 복귀한다는 예측과 정확히 일치한다.

**"물리적 관측 가능한가?"**: 부호 반전 자체 — $|\psi\rangle \to -|\psi\rangle$ — 는 모든 물리적 관측가능량 $\langle\hat{A}\rangle = \langle\psi|\hat{A}|\psi\rangle$ 에서 부호가 제곱으로 상쇄되어 **직접 측정 불가능**하다. 그러나 **두 경로의 간섭**에서는 상대 위상이 측정된다. 이 실험은 "스피너의 부호"를 직접 측정하는 것이 아니라, 한 경로만 $2\pi$ 회전시킬 때 생기는 상대 위상 $e^{i\pi} = -1$ 이 간섭 무늬에 나타남을 보인다. 부호 반전은 절대적으로가 아니라 **상대적으로** 물리적 결과를 낳는다.

</details>

---

## 🤔 다음 질문

- 스핀과 궤도 각운동량이 결합한 계($\hat{\mathbf{J}}=\hat{\mathbf{L}}+\hat{\mathbf{S}}$)에서 수소 원자의 정밀 스펙트럼은 어떻게 수정되는가? → Ch5-06 수소 원자 (스핀-궤도 결합, 미세구조).
- 두 스핀-1/2 의 얽힘은 무엇이고, 벨 부등식과 어떻게 연결되는가? → entanglement-measurement-distilled.
- 슈뢰딩거 방정식은 어디서 오는가 — 해밀턴-야코비와의 연결은? → **[다음: 슈뢰딩거 방정식 ▶](../ch5-schrodinger/01-schrodinger-equation.md)**

---

🧩 **Principle** — 스핀은 $su(2)$ 교환자 대수의 반정수 표현 $j=1/2$ 로, 고전 대응 없는 내부 자유도다. 파울리 행렬 $[\hat{S}_i,\hat{S}_j]=i\hbar\epsilon_{ijk}\hat{S}_k$ 로부터 $\hat{S}_z=\pm\hbar/2$ 의 이산 스펙트럼, $4\pi$ 주기의 스피너, $SU(2)$ 의 이중덮개 구조가 필연으로 따라온다.

🔬 **Boundary** — 스핀-통계 정리(페르미온의 반대칭)는 상대론적 장론에서만 엄밀하게 증명된다. 이상 자기 모멘트 $g_e\approx 2.00232$ 는 QED 보정이 없으면 설명되지 않는다. $2\pi$ 부호 반전은 직접 측정 불가지만 간섭계에서 상대적으로 관측된다.

🪜 **Emergence** — 파울리 배타 원리가 원자 껍질·화학·금속을 만들고, 하이젠베르크 교환 상호작용이 자성을 낳으며, 디랙 방정식의 스피너 구조가 표준 모형 페르미온 전체의 뼈대가 된다.

---

<div align="center">

[◀ 이전: 각운동량](./04-angular-momentum.md) · [🏠 README](../README.md) · [다음: 슈뢰딩거 방정식 ▶](../ch5-schrodinger/01-schrodinger-equation.md)

</div>

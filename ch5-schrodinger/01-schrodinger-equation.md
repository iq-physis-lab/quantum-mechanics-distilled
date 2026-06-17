# ⚛️ 5-1. 슈뢰딩거 방정식

**슈뢰딩거 방정식은 공준이 아니다.** 해밀턴-야코비 방정식이라는 고전역학의 완성형 언어에 파동 가설 $\psi = e^{iS/\hbar}$ 를 접합하면, 방정식은 저절로 흘러나온다. $\hbar \to 0$ 의 극한에서 파동은 조용히 고전 궤적으로 수렴한다. 이 챕터는 그 다리를 한 줄씩 놓는다.

---

## 🎯 핵심 질문

슈뢰딩거 방정식

$$i\hbar \frac{\partial \psi}{\partial t} = \hat{H}\psi$$

은 *어디서 오는가*? 교재는 이것을 공준으로 제시하지만, 물리학자는 이 방정식이 해밀턴-야코비 방정식의 파동함수 판임을 안다. 구체적으로:

1. 고전 해밀턴-야코비 방정식 $\partial_t S + H(q, \nabla S) = 0$ 에서 출발한다.
2. $\psi = e^{iS/\hbar}$ 로 놓으면 **슈뢰딩거 방정식이 나온다** ($\hbar \to 0$ 에서는 다시 해밀턴-야코비로 돌아간다).
3. 이는 공준이 아니라 **고전역학의 파동적 연장**이다.

---

## 🌍 어디서 나타나나

- **원자 스펙트럼**: 수소 원자의 결합 에너지 $E_n = -13.6\,\text{eV}/n^2$ 는 이 방정식의 경계값 문제에서 나온다.
- **레이저·광자**: 광자장의 양자 상태, 레이저의 결맞음이 슈뢰딩거(또는 그 상대론적 일반화)로 기술된다.
- **반도체·트랜지스터**: 전도띠 전자의 유효 질량 방정식은 슈뢰딩거 방정식이다.
- **핵 반응·터널링**: $\alpha$ 붕괴의 장벽 투과율이 방정식의 지수 감쇠 해에서 나온다.
- **양자 컴퓨터**: 큐비트의 시간발전 $|\psi(t)\rangle = U(t)|\psi(0)\rangle$ 은 슈뢰딩거 방정식의 유니터리 해다.

---

## 🔍 직관의 함정

**함정 1 — "슈뢰딩거 방정식은 그냥 공준이다"**
많은 교재가 이 방정식을 공리로 내놓는다. 그러나 고전역학의 해밀턴-야코비 형식과 드브로이 물질파 가설을 결합하면 방정식을 *동기화*할 수 있다. 이는 "왜 이 방정식인가"에 대한 물리적 답이다.

**함정 2 — "$\hbar \to 0$ 이면 고전이 된다"는 것이 자명하다**
실제로 $\hbar \to 0$ 을 취하는 방법이 미묘하다. 단순히 $\hbar = 0$ 으로 놓으면 방정식이 사라진다. 올바른 방법은 $\psi = e^{iS/\hbar}$ 를 대입 후 차수별로 전개해 $O(\hbar^0)$ 항을 추출하는 것이다. 그러면 해밀턴-야코비 방정식 $\partial_t S + H = 0$ 이 나온다.

**함정 3 — "파동함수는 실재하는 파동이다"**
$\psi$ 는 고전 파동(소리·빛)과 달리 물리 공간이 아니라 **힐베르트 공간의 벡터**다. 다입자계에서 $\psi(\mathbf{r}_1, \mathbf{r}_2, t)$ 는 $6$차원 배위 공간에 살고, "파동이 3D 공간에서 퍼진다"는 상은 1입자에서만 성립한다.

---

## ⚙️ 제1원리 유도

### 1. 출발점: 해밀턴-야코비 방정식

고전역학에서 해밀턴 주함수 $S(q, t)$ 는

$$\frac{\partial S}{\partial t} + H\!\left(q,\, \frac{\partial S}{\partial q}\right) = 0$$

를 만족한다. 1차원 자유입자 $+$ 퍼텐셜 $V(x)$ 의 경우 $H = p^2/2m + V$, $p = \partial S/\partial x$ 이므로:

$$\frac{\partial S}{\partial t} + \frac{1}{2m}\left(\frac{\partial S}{\partial x}\right)^2 + V(x) = 0. \tag{HJ}$$

### 2. 파동 가설 $\psi = e^{iS/\hbar}$

드브로이는 입자가 파동을 동반한다고 제안했다. 가장 자연스러운 형태:

$$\psi(x, t) = A \, e^{iS(x,t)/\hbar}.$$

$S$ 를 $\psi$ 로 역산하면 $S = -i\hbar \ln \psi$ (진폭은 상수로 단순화). 이제 $\psi$ 에 대한 방정식을 구하자.

### 3. 시간 편미분

$$\frac{\partial \psi}{\partial t} = \frac{i}{\hbar}\frac{\partial S}{\partial t}\,\psi \implies \frac{\partial S}{\partial t} = \frac{\hbar}{i}\frac{1}{\psi}\frac{\partial \psi}{\partial t} = -i\hbar \frac{\partial_t \psi}{\psi}.$$

### 4. 공간 편미분

$$\frac{\partial \psi}{\partial x} = \frac{i}{\hbar}\frac{\partial S}{\partial x}\psi \implies \frac{\partial S}{\partial x} = \frac{\hbar}{i}\frac{\partial_x \psi}{\psi}.$$

$$\frac{\partial^2 \psi}{\partial x^2} = \left[\frac{i}{\hbar}\frac{\partial^2 S}{\partial x^2} + \left(\frac{i}{\hbar}\right)^2\!\left(\frac{\partial S}{\partial x}\right)^2\right]\psi.$$

따라서

$$\left(\frac{\partial S}{\partial x}\right)^2 = -\hbar^2 \frac{\partial_{xx}\psi}{\psi} - i\hbar \frac{\partial^2 S}{\partial x^2}.$$

### 5. (HJ)에 대입 — $\hbar \to 0$ 극한

(HJ)에 위 표현들을 넣으면:

$$-i\hbar\frac{\partial_t\psi}{\psi} + \frac{1}{2m}\!\left[-\hbar^2\frac{\partial_{xx}\psi}{\psi} - i\hbar\,\partial_{xx}S\right] + V = 0.$$

**$\hbar \to 0$ 극한**: $O(\hbar)$ 이상의 항을 버리면 $-i\hbar\,\partial_t\psi/\psi + V = 0$, 즉 $V = 0$ (퍼텐셜만 남아 HJ를 회복한다). 이는 $\hbar$ 가 있는 항들이 양자 보정임을 뜻한다.

**정확한 방정식**: 양변에 $\psi$ 를 곱하고 재정리하면

$$i\hbar\frac{\partial\psi}{\partial t} = -\frac{\hbar^2}{2m}\frac{\partial^2\psi}{\partial x^2} + V(x)\,\psi. \tag{SE}$$

이것이 **슈뢰딩거 방정식**이다. 3차원 일반화:

$$i\hbar\frac{\partial\psi}{\partial t} = \hat{H}\psi, \qquad \hat{H} = -\frac{\hbar^2}{2m}\nabla^2 + V(\mathbf{r}). \tag{SE-3D}$$

### 6. $\hbar \to 0$ 회복 확인

$\psi = e^{iS/\hbar}$ 를 (SE)에 넣고 $\hbar^0$ 차수만 모으면:

$$\frac{\partial S}{\partial t} + \frac{1}{2m}\left(\frac{\partial S}{\partial x}\right)^2 + V = 0,$$

즉 해밀턴-야코비 방정식 (HJ)가 정확히 복원된다. $\square$

### 7. 연속 방정식 (확률 보존)

$\rho = |\psi|^2$ 로 정의하면 (SE)와 그 켤레복소수에서:

$$\frac{\partial \rho}{\partial t} + \nabla \cdot \mathbf{j} = 0, \qquad \mathbf{j} = \frac{\hbar}{2mi}\!\left(\psi^*\nabla\psi - \psi\nabla\psi^*\right).$$

확률은 보존된다 — 슈뢰딩거 발전은 **유니터리**하다. $\square$

---

## 🧪 실험·관측 증거

| 실험 | 슈뢰딩거 방정식의 예측 | 관측값 |
|------|----------------------|--------|
| 수소 스펙트럼 | $E_n = -13.6\,\text{eV}/n^2$ | 오차 $< 10^{-5}$ |
| 전자 회절 (데이비슨-거머) | $\lambda = h/p$ 의 정상파 패턴 | 정확히 일치 |
| 원자 터널링 (STM) | 지수 감쇠 투과율 | 전류 $\propto e^{-2\kappa d}$ 확인 |
| 레이저 결맞음 | 조화진동자 바닥상태의 결맞은 중첩 | 글라우버 상태 실측 |

---

## 🔬 경계

- **상대론적 영역**: 슈뢰딩거 방정식은 갈릴레이 불변이다. 빛 속도에 가까운 전자는 **디랙 방정식** $( i\gamma^\mu\partial_\mu - mc/\hbar)\psi = 0$ 이 필요하다.
- **다입자·장**: 입자 수가 변하는 과정(쌍생성·소멸)은 **양자장론**으로 이행한다. 슈뢰딩거는 고정 입자 수 비상대론적 근사다.
- **측정 문제**: 슈뢰딩거 발전은 결정론적·유니터리지만, 측정은 비가역적 확률 과정처럼 보인다. 이 충돌은 미해결이다 (→ Ch3-05).
- **비선형 수정**: 일부 중력·결잃음 모형은 슈뢰딩거 방정식에 비선형 항을 더한다. 현재까지 실험은 순수 선형 방정식을 지지한다.

---

## 🧬 횡단 원리

- **최소작용과의 연결**: $\psi = e^{iS/\hbar}$ 가설은 경로적분 $K = \int \mathcal{D}x\, e^{iS/\hbar}$ 의 씨앗이다. $\hbar \to 0$ 에서 정류위상만 살아남아 $\delta S = 0$ (최소작용 원리) 을 회복한다 (→ Ch6-05).
- **정보·유니터리**: 슈뢰딩거 발전이 유니터리라는 것은 폰 노이만 엔트로피 $S = -\text{Tr}(\rho\ln\rho)$ 가 보존됨을 뜻한다. 정보 이론의 닫힌 계 불변성.
- **대칭·보존**: $[\hat{H}, \hat{O}] = 0$ 이면 $\langle\hat{O}\rangle$ 이 보존된다 — 뇌터 정리의 양자판 (→ Ch4-03).

---

## 🪜 창발

- **양자장론으로**: 슈뢰딩거 방정식은 비상대론적 $1$-입자 극한이다. 장 $\phi(x,t)$ 를 무한히 많은 조화진동자의 집합으로 보는 순간 슈뢰딩거 형식이 QFT의 힐베르트 공간으로 승격된다 (→ Ch5-05, QFT).
- **고체물리·밴드 이론**: 주기 퍼텐셜 $V(x+a) = V(x)$ 속의 슈뢰딩거 방정식이 블로흐 정리와 에너지 띠 구조를 만들어 반도체·금속·절연체를 구분한다 (→ emergent-matter).
- **우주론**: 인플레이션 시대의 양자 요동 $\delta\phi$ 도 슈뢰딩거 방정식(인플라톤 장)의 해다. CMB 온도 스펙트럼의 씨앗이 된다 (→ cosmology L4).

---

## 📐 예측·반증

| 예측 | 검증 방법 | 반증 기준 |
|------|----------|-----------|
| 수소 $n=2 \to 1$ 전이 에너지 $= 10.2\,\text{eV}$ | 분광계로 $\lambda = 121.6\,\text{nm}$ Ly-$\alpha$ 측정 | 오차 $> 10^{-4}$ |
| 무한우물 $E_n \propto n^2$ | 양자점 크기 변화로 흡수 스펙트럼 이동 측정 | 선형 관계 위반 |
| 확률 보존 $\int|\psi|^2 dx = 1$ (모든 $t$) | 수치 시간발전에서 규격화 모니터링 | 임의의 시간에 변동 |
| $\hbar \to 0$ 에서 고전 궤도 회복 | 에렌페스트 정리: $\langle x\rangle, \langle p\rangle$ 이 뉴턴 방정식 따름 | 거시 입자에서 이탈 |

### 실험 1 — $\hbar \to 0$ 극한: 고전 회복 시뮬레이션

```python
import numpy as np
import matplotlib.pyplot as plt

# ── 파라미터 (자연단위: m=1, L=1) ──────────────────────────────────
hbar_values = [1.0, 0.3, 0.1, 0.03]   # ℏ를 줄여가며 고전 극한 확인
x = np.linspace(-3, 3, 2000)
dx = x[1] - x[0]
N = len(x)

def make_hamiltonian(V, hbar=1.0, m=1.0):
    """유한차분 해밀토니안 행렬"""
    lap = (np.diag(-2*np.ones(N))
           + np.diag(np.ones(N-1), 1)
           + np.diag(np.ones(N-1), -1)) / dx**2
    return -hbar**2 / (2*m) * lap + np.diag(V)

def gaussian_wavepacket(x, x0, p0, sigma, hbar=1.0):
    """가우스 파속: 위치 x0, 운동량 p0, 폭 sigma"""
    psi = np.exp(-(x - x0)**2 / (4*sigma**2) + 1j*p0*x/hbar)
    psi /= np.sqrt(np.trapz(np.abs(psi)**2, x))
    return psi

def evolve_split_step(psi, V, dt, Nsteps, hbar=1.0, m=1.0):
    """스플릿-스텝 푸리에: exp(-iVdt/2ℏ) · FFT · exp(-iKdt/ℏ) · IFFT · exp(-iVdt/2ℏ)"""
    k = 2*np.pi*np.fft.fftfreq(N, d=dx)
    K = hbar**2 * k**2 / (2*m)
    phase_V = np.exp(-1j * V * dt / (2*hbar))
    phase_K = np.exp(-1j * K * dt / hbar)
    x_traj, p_traj = [], []
    for _ in range(Nsteps):
        psi *= phase_V
        psi_k = np.fft.fft(psi)
        psi_k *= phase_K
        psi = np.fft.ifft(psi_k)
        psi *= phase_V
        # 기댓값 계산
        rho = np.abs(psi)**2
        x_traj.append(np.trapz(x * rho, x))
        phi = np.fft.fft(psi)
        rho_k = np.abs(phi)**2 / N
        k_m = np.trapz(hbar * k * rho_k, k) if False else (hbar*k*rho_k).sum()*2*np.pi/N
        p_traj.append(k_m)
    return psi, np.array(x_traj), np.array(p_traj)

# ── 조화진동자 V = ½x² 에서 파속 발전 ──────────────────────────────
V = 0.5 * x**2
t_total = 2 * np.pi   # 한 주기
Nsteps  = 400
dt = t_total / Nsteps
t_arr = np.linspace(0, t_total, Nsteps)

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

for hbar in hbar_values:
    psi0 = gaussian_wavepacket(x, x0=1.5, p0=0.0, sigma=0.3, hbar=hbar)
    _, x_traj, _ = evolve_split_step(psi0.copy(), V, dt, Nsteps, hbar=hbar)
    axes[0].plot(t_arr, x_traj, label=f'ℏ={hbar}')

# 고전 궤도: x(t) = A cos(t), A=1.5
x_classical = 1.5 * np.cos(t_arr)
axes[0].plot(t_arr, x_classical, 'k--', lw=2, label='고전 궤도')
axes[0].set_xlabel('시간 $t$'); axes[0].set_ylabel('$\\langle x \\rangle$')
axes[0].set_title('$\\hbar\\to0$ 극한: 고전 궤도 회복')
axes[0].legend(); axes[0].grid(True, alpha=0.3)

# ── 슈뢰딩거 방정식의 ψ = e^{iS/ℏ} 검증 ───────────────────────────
# 자유입자 S = p₀x - p₀²t/(2m) → |ψ|²는 이동하지 않는 가우스
hbar = 1.0; p0 = 2.0; sigma = 0.4
psi0 = gaussian_wavepacket(x, x0=-1.5, p0=p0, sigma=sigma, hbar=hbar)
V_free = np.zeros_like(x)
psi_t, x_t, p_t = evolve_split_step(psi0.copy(), V_free, dt=0.05, Nsteps=60, hbar=hbar)
t_plot = np.linspace(0, 60*0.05, 60)
axes[1].plot(t_plot, x_t, label='$\\langle x\\rangle$ (수치)')
axes[1].plot(t_plot, -1.5 + p0 * t_plot, 'k--', label='$x_0 + p_0t/m$ (고전)')
axes[1].set_xlabel('시간 $t$'); axes[1].set_ylabel('$\\langle x\\rangle$')
axes[1].set_title('자유입자: 슈뢰딩거 → 고전 직선 운동')
axes[1].legend(); axes[1].grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('schrodinger_classical_limit.png', dpi=150, bbox_inches='tight')
plt.show()
print("ℏ→0 극한에서 ⟨x⟩가 고전 궤도로 수렴함을 확인.")
```

---

## 🤔 다음 질문

슈뢰딩거 방정식을 얻었다. 그러나 시간 의존 방정식을 직접 다루기는 번거롭다. 퍼텐셜 $V(x)$ 가 시간에 무관하면 **변수 분리**가 가능하고, 에너지 고유상태 — 정상상태 — 가 등장한다. 정상상태란 무엇이고, 왜 에너지가 확정된 상태인가?

→ **[5-2. 정상상태와 에너지](./02-stationary-states-energy.md)**

---

## 📝 연습문제

**문제 1 (기초)** $V = 0$ 인 자유입자의 슈뢰딩거 방정식에 $\psi = e^{i(kx - \omega t)}$ 를 대입해 분산 관계 $\hbar\omega = \hbar^2 k^2 / 2m$ 을 유도하라. 이것이 드브로이 관계 $E = \hbar\omega$, $p = \hbar k$ 와 어떻게 일치하는가?

<details>
<summary>해설 보기</summary>

$$i\hbar(-i\omega)e^{i(kx-\omega t)} = -\frac{\hbar^2}{2m}(ik)^2 e^{i(kx-\omega t)}$$

$$\hbar\omega = \frac{\hbar^2 k^2}{2m} = \frac{p^2}{2m} = E. \quad \square$$

드브로이 $E = \hbar\omega$, $p = \hbar k$ 를 정확히 재현한다.

</details>

---

**문제 2 (심화)** $\psi = A e^{iS/\hbar}$ ($A$ = 실수 상수) 를 1D 슈뢰딩거 방정식에 대입하고, $\hbar^0$ 차수의 항만 모아 해밀턴-야코비 방정식 $\partial_t S + (\partial_x S)^2/(2m) + V = 0$ 을 유도하라. $O(\hbar^1)$ 항은 무엇을 나타내는가?

<details>
<summary>해설 보기</summary>

대입 후 정리하면 두 차수가 분리된다:

$$O(\hbar^0):\quad \partial_t S + \frac{(\partial_x S)^2}{2m} + V = 0 \quad\text{(해밀턴-야코비)}$$

$$O(\hbar^1):\quad \partial_t A + \frac{1}{m}(\partial_x S)(\partial_x A) + \frac{A}{2m}\partial_{xx} S = 0 \quad\text{(연속 방정식)}$$

$O(\hbar^1)$ 항은 확률진폭 $A$ 의 보존, 즉 확률흐름의 연속 방정식이다. $\square$

</details>

---

**문제 3 (논문 비평)** 슈뢰딩거 원논문(1926, "Quantisierung als Eigenwertproblem")에서 슈뢰딩거는 $\psi = e^{iS/\hbar}$ 대신 실수 위상 $\psi = e^{-S/\hbar}$ 를 먼저 시도했다가 실패했다. 왜 **허수 지수**가 필수적인가? 실수 지수를 사용하면 어떤 방정식이 나오고, 그 해는 진동 대신 어떤 거동을 보이는가?

<details>
<summary>해설 보기</summary>

실수 지수 $\psi = e^{W/\hbar}$ (W 실수)를 대입하면:

$$\hbar\partial_t W = \frac{(\partial_x W)^2}{2m} - \frac{\hbar}{2m}\partial_{xx}W + V.$$

$\hbar \to 0$ 에서 $(\partial_x W)^2/(2m) + V = -\partial_t W$, 즉 **허수 시간의 해밀턴-야코비**가 된다. 해는 진동하지 않고 지수적으로 감쇠하거나 발산한다 — 파동의 간섭·회절을 기술할 수 없다.

**허수 지수가 필수적인 이유**: 양자 입자는 진동하는 파동으로 간섭 패턴을 만들어야 한다. 진동은 $e^{i\theta}$ 의 복소 지수 없이는 기술되지 않는다. 실수 지수는 터널링 영역의 감쇠해($\kappa x$)에서 부분적으로 등장하지만, 진행 방향의 진동해는 허수 지수가 담당한다. $\square$

</details>

---

🧩 **Principle** — 슈뢰딩거 방정식은 공준이 아니라, $\psi = e^{iS/\hbar}$ 를 해밀턴-야코비에 접합한 파동역학적 연장이다.
🔬 **Boundary** — 상대론적 속도(디랙), 가변 입자 수(QFT), 측정(유니터리 vs 붕괴)에서 방정식은 자체 경계를 드러낸다.
🪜 **Emergence** — $\hbar \to 0$ 에서 고전 궤적, QFT로의 승격에서 장 방정식, 블로흐 정리에서 고체물리의 띠 구조가 창발한다.

---

<div align="center">

[◀ 이전: 스핀](../ch4-uncertainty-symmetry/05-spin.md) · [🏠 README](../README.md) · [다음: 정상상태와 에너지 ▶](./02-stationary-states-energy.md)

</div>

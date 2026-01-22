# ADALM-PLUTO 디지털 빔포밍 및 모노펄스 레이더 시스템 분석 보고서

## 1. 개요
본 보고서는 ADALM-PLUTO SDR(Software Defined Radio)을 활용한 디지털 빔포밍(Digital Beamforming) 및 모노펄스 추적(Monopulse Tracking) 시스템의 소스 코드를 분석한 결과입니다. 이 시스템은 2개의 수신(Rx) 안테나와 1개의 송신(Tx) 안테나를 사용하여 신호의 도래각(DOA, Direction of Arrival)을 추정하고, 대상을 추적하는 기능을 수행합니다.

## 2. 파일별 상세 분석

분석 대상 파일들은 각각 특정 기능을 시연하거나 실험하기 위해 작성되었습니다.

### 2.1. `Pluto_beamformer_MonopulseTracking_youtube.py`
- **기능**: 실시간 모노펄스 추적 시스템 구현.
- **동작**:
    1. 초기에 `scan_for_DOA()`를 통해 신호가 가장 강한 방향(DOA)을 찾습니다.
    2. 이후 `Tracking()` 함수를 루프(Timer)로 실행하여 대상의 움직임을 실시간으로 추적합니다.
    3. `pyqtgraph`를 사용하여 추적 각도의 변화를 실시간 그래프로 시각화합니다.
- **특징**: 합(Sum)과 차(Delta) 신호의 상관관계(Correlation)를 이용해 각도 오차를 계산하고, 이를 기반으로 빔의 조향 각도를 업데이트합니다.

### 2.2. `Pluto_beamformer_Monopulse_youtube.py`
- **기능**: 모노펄스 원리 시각화 (정적 스캔).
- **동작**:
    1. -180도에서 +180도까지 위상을 스캔합니다.
    2. 각 위상 지연에 대해 합(Sum) 패턴과 차(Delta) 패턴을 계산하고 그래프로 그립니다.
    3. 모노펄스 위상(Error signal의 부호)이 0을 교차하는 지점이 목표물의 위치임을 보여줍니다.
- **특징**: 추적 루프 없이, 위상 변화에 따른 Sum/Delta 신호의 거동을 분석하는 데 적합합니다.

### 2.3. `Pluto_beamformer_PlotPeaks_youtube.py`
- **기능**: 빔포밍(Beam Steering) 및 DOA 추정.
- **동작**:
    1. 위상을 스캔하며 두 수신 신호를 합산(Beamforming)합니다.
    2. 합산 신호의 최대 진폭(Peak)이 발생하는 위상을 찾습니다.
    3. 해당 위상을 각도(Angle)로 변환하여 도래각을 추정합니다.
- **특징**: 직교 좌표계(X-Y plot) 또는 극좌표계(Compass view)로 결과를 시각화할 수 있습니다.

### 2.4. `Pluto_beamformer_PlotFFT_youtube.py`
- **기능**: 위상 지연에 따른 주파수 스펙트럼(FFT) 변화 관찰.
- **동작**:
    1. 수신된 신호에 다양한 위상 지연을 적용합니다.
    2. 각 지연에 대해 합산 신호의 FFT 결과를 플롯팅합니다.
- **특징**: 빔포밍이 주파수 도메인에서 신호의 세기(dBFS)에 어떤 영향을 미치는지 직관적으로 보여줍니다.

### 2.5. `Pluto_beamformer_TimeDelay_*.py` (2p3GHz, 300MHz)
- **기능**: 위상 지연(Phase Delay)과 시간 지연(Time Delay) 빔포밍 기법 비교.
- **동작**:
    1. **Phase Delay**: 단순히 복소수 회전(Complex Exponential)을 통해 위상을 조절합니다. (협대역 가정)
    2. **Time Delay**: Sinc 보간 필터(Fractional Delay Filter)를 사용하여 실제 시간 지연을 구현합니다. (광대역 적합)
    3. 두 방식의 결과(Beamforming Peak)를 비교하여 그래프로 출력합니다.
- **특징**: 주파수(2.3GHz vs 300MHz)에 따라, 그리고 신호 대역폭에 따라 두 방식의 차이를 실험할 수 있습니다.

---

## 3. 전체 시스템 동작 원리

### 3.1. 하드웨어 구성
- **SDR**: ADALM-PLUTO (Rev. C 권장)
- **Antenna**: 2 Rx (수신), 1 Tx (송신)
- **Geometry**: 두 수신 안테나 사이의 거리는 파장의 절반($d = \lambda/2$)으로 설정합니다.

### 3.2. 송수신 루프
1. **Tx (송신)**: `fc0`(예: 200kHz) 주파수의 톤(Tone) 신호를 생성하여 송신합니다. 이는 반송파(Carrier) 중심 주파수에서 `fc0`만큼 떨어진 파일럿 신호 역할을 합니다.
2. **Rx (수신)**: 두 안테나(Rx0, Rx1)로 신호를 수신합니다. 수신된 신호는 IQ 데이터(복소수) 형태입니다.
3. **Signal Processing**: 수집된 데이터는 파이썬 스크립트에서 디지털 신호 처리를 거쳐 빔포밍 및 각도 추정에 사용됩니다.

---

## 4. 상세 신호 처리 알고리즘

### 4.1. 디지털 빔포밍 (Digital Beamforming)
두 안테나에 도달하는 신호의 경로차로 인해 위상차($\Delta\phi$)가 발생합니다. 디지털 빔포밍은 이 위상차를 보상하여 신호를 동위상(In-phase)으로 만들어 더하는 기술입니다.

- **위상차와 도래각의 관계**:
  $$ \Delta\phi = \frac{2\pi d \sin(\theta)}{\lambda} $$
  ($d$: 안테나 간격, $\theta$: 도래각, $\lambda$: 파장)

- **역산 (Angle Calculation)**:
  코드의 `calcTheta` 함수는 위 식을 역산하여 위상차로부터 각도를 구합니다.
  $$ \theta = \arcsin\left( \frac{\Delta\phi \cdot \lambda}{2\pi d} \right) $$

### 4.2. 모노펄스 (Monopulse) 기법
목표물의 각도를 정밀하게 추적하기 위해 **합(Sum)** 패턴과 **차(Delta)** 패턴을 사용합니다.

- **합 패턴 ($\Sigma$)**: 두 신호를 동위상으로 합친 것. (Main Beam)
  $$ \Sigma = Rx_0 + Rx_1 \cdot e^{j\phi_{scan}} $$
- **차 패턴 ($\Delta$)**: 두 신호를 역위상으로 합친 것 (또는 뺀 것). (Null at boresight)
  $$ \Delta = Rx_0 - Rx_1 \cdot e^{j\phi_{scan}} $$
- **오차 신호 (Error Signal)**:
  코드의 `monopulse_angle` 함수는 Sum과 Delta 신호의 상관관계(Correlation)를 통해 오차를 계산합니다.
  $$ \text{Angle Diff} = \text{Angle}(\text{Corr}(\Sigma, \Delta)) $$
  이 오차 신호의 부호(+/-)를 통해 빔을 왼쪽으로 돌릴지 오른쪽으로 돌릴지 결정하여 대상을 추적합니다.

### 4.3. True Time Delay (TTD) 및 분수 지연 필터
광대역 신호나 낮은 주파수에서는 단순 위상 이동(Phase Shift)만으로는 정확한 빔포밍이 어려울 수 있습니다. 이를 위해 실제 시간 지연을 구현합니다.

- **원리**: 샘플링된 이산 신호에서 샘플 간격보다 작은 시간 지연(Fractional Delay)을 주기 위해 **Sinc 보간법(Sinc Interpolation)**을 사용합니다.
- **필터 설계 (`time_delayer` 함수)**:
  1. 지연 시간($\tau$)에 해당하는 샘플 수(`delay`)를 계산합니다.
  2. Sinc 함수 기반의 필터 탭(Tap)을 생성합니다.
     $$ h[n] = \text{sinc}(n - \text{delay}) $$
  3. 해밍 윈도우(Hamming Window)를 적용하여 필터의 부작용(Side lobe)을 줄입니다.
  4. 원래 신호와 필터를 컨볼루션(Convolution)하여 시간 지연된 신호를 얻습니다.

### 4.4. FFT 및 dBFS 변환
수신된 시간 도메인 IQ 신호를 주파수 도메인으로 변환하여 신호 강도를 분석합니다.

- **FFT**: `np.fft.fft`를 사용하여 주파수 스펙트럼을 구합니다.
- **dBFS (Decibels relative to Full Scale)**:
  Pluto SDR은 12-bit ADC를 사용하므로, $2^{11}$(2048)을 기준으로 정규화하여 dB 스케일로 변환합니다.
  $$ \text{dBFS} = 20 \log_{10}\left( \frac{|FFT|}{2^{11}} \right) $$
  해밍 윈도우를 적용하여 스펙트럼 누설(Spectral Leakage)을 방지합니다.

## 5. 결론
이 소프트웨어 패키지는 ADALM-PLUTO를 활용하여 고가의 위상 배열 레이더 시스템의 핵심 원리를 교육적이고 실용적으로 구현했습니다. 단순한 위상 빔포밍부터 정밀한 모노펄스 추적, 그리고 광대역 처리를 위한 시간 지연 기법까지 단계적으로 학습할 수 있도록 구성되어 있습니다.

# 챕터 6: Feature Descriptors

---

## 1. Feature Descriptor란?

* **정의:**
  이미지 내에서 검출된 keypoint(interest point)의 ‘로컬 주변’을 수치화한 벡터(=피처 벡터, feature vector)
  → 이미지의 지문(fingerprint)처럼 ‘서로 다른 이미지’의 대응점 매칭/인식에 사용

* **왜 필요한가?**

  * 같은 객체라도 촬영 환경(조명, 위치, 크기, 각도 등)이 다르면 keypoint 좌표만으로는 대응 불가
  * **Descriptor**는 keypoint 주변 정보를 압축, 고차원 벡터로 변환
  * 여러 이미지에서 동일한 특징을 ‘정량적으로 비교’ 가능하게 만듦

---

## 2. Local Feature Descriptor의 **요구사항**

* **반복성(Repetitive):**
  서로 다른 이미지에서 같은 포인트를 독립적으로 찾아야 함
* **불변성(Invariance):**
  Translation, Rotation, Scale, Affine, Noise, Blur 변화에 강해야 함
* **Locality:**
  가림(occlusion), 배경 잡음(clutter), 조명 변화에 로컬하게 강해야 함
* **Distinctiveness:**
  주변 구조가 충분히 구별 가능해야 함 (비슷비슷한 곳은 구분 못함)
* **Quantity:**
  충분히 많은 포인트가 검출되어야 이미지 전체를 잘 대표함
* **Efficiency:**
  연산량과 저장공간 면에서 효율적이어야 함
  → 시험에 자주 나옴! (요구조건 전부 쓰기 문제 주의)

---

## 3. 주요 Feature Descriptor **종류 및 원리**

### 1) **LBP (Local Binary Patterns)**

* **작동 원리:**

  1. 3x3 윈도우를 픽셀 위에 놓고, 중심 픽셀과 8개 이웃 픽셀 값 비교
  2. 이웃이 중심 이상이면 1, 아니면 0 → 8자리 이진수 → 10진수 변환
  3. 결과값을 중심 위치에 저장
* **유니폼 LBP:**

  * 0↔1의 전이가 2번 이하인 패턴만 ‘유니폼’으로 구분
  * 예: 00000000, 11111111 (유니폼), 01010101 (비유니폼)
* **장점:** 계산 빠르고 단순, 회전/조명 약간의 변화에 강함
* **단점:** 큰 스케일 변화나, 고급 변형에는 약함

### 2) **SIFT (Scale-Invariant Feature Transform)**

* **핵심:**

  * 스케일·회전 불변!
  * Keypoint 검출 + 디스크립터 생성(128차원)
* **과정:**

  1. Scale space 극값 검출 (Difference of Gaussian)
  2. Keypoint localization
  3. Orientation 할당
  4. Descriptor: 4x4 그리드 내 8방향 히스토그램(총 128차원)
* **장점:** 견고함, 다양한 변화에 강함
* **단점:** 계산 복잡, 특허 문제로 OpenCV에선 SURF, ORB 등으로 대체

### 3) **그 외 주요 Descriptor**

* **GLOH (Gradient Location Orientation Histogram):**
  SIFT 확장, 더 긴 벡터
* **SURF (Speeded Up Robust Features):**
  SIFT와 유사, 더 빠름
* **DAISY, BRISK, LATCH, LIFT 등:**
  속도·강인성·러닝기반 등 다양한 특징을 가짐

---

## 4. 활용 예시

* **이미지 매칭, 파노라마 스티칭, 3D 모델링, 이미지 검색, 객체 검출** 등
* **응용문제/사례형 문제**에 자주 등장함

---

## 5. 요약 정리표 (암기용)

| Descriptor             | 주요 특징           | 장점            | 단점        |
| ---------------------- | --------------- | ------------- | --------- |
| LBP                    | 3x3 패턴 이진화      | 빠름, 단순        | 스케일 변화 약함 |
| SIFT                   | 스케일/회전 불변, 128D | 변화에 강함        | 느림, 특허    |
| SURF                   | SIFT 유사, 빠름     | 속도            | 특허        |
| BRISK/DAISY/LATCH/LIFT | 다양한 목적          | 속도, 강인성, 러닝기반 | 구현 복잡     |

---

## 6. 수업 세부 포인트/팁

* Descriptor는 “고차원 피처 벡터로 정보 압축”
* SIFT의 128D, LBP의 유니폼 패턴 등 **구체적 수치** 시험에 자주 나옴
* “핸드크래프트 방식과 러닝기반 방식의 장단점”도 주관식 대비 필요
* **Descriptor의 요구사항**(반복성, 불변성 등) 암기 필수!

---

### \[암기·메모용 키워드]

* Feature Descriptor = “이미지의 지문”, Keypoint 주변 정보 → 벡터
* LBP, SIFT, SURF, DAISY, BRISK, LATCH, LIFT
* Repetitive, Invariance, Locality, Distinctiveness, Quantity, Efficiency
* 윈도우 기반 이진화, 히스토그램 기반, 신경망 기반
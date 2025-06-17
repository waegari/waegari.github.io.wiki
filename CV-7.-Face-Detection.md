# 챕터 7: Face Detection (얼굴 검출)

---

## 1. **얼굴 검출이란?**

* **정의**:
  이미지(또는 비디오) 내에서 “사람의 얼굴이 어디에 있는지” 찾아 사각형(box) 등으로 위치를 지정하는 문제
* **중요성**:
  얼굴 인식, 감시, 접근제어, 스마트폰, CCTV 등 다양한 분야의 ‘출발점’
* **응용 예시**:
  출입문 제어, 감시 시스템, 신분증/여권, 범죄 수사, 사용자 인증 등

---

## 2. **얼굴 검출의 도전과제(실전 난이도)**

* **변화 요인**:

  * Out-of-plane rotation(프론탈/측면/프로파일 등 다양한 각도)
  * In-plane rotation(이미지 내에서의 회전)
  * 표정, 얼굴 부위 가림(안경/마스크/머리카락/손 등)
  * 조명 변화, 배경 복잡도(Background Clutter)
  * 나이(aging), 인종/성별 차이
  * 복수 얼굴, 저해상도 등
    → **시험에서는 “얼굴 검출의 난점/실전 문제점”을 구체적으로 묻기도 함**

---

## 3. **얼굴 검출 주요 방법론(분류)**

### 1) **Knowledge-based(지식기반)**

* 인류학적/의학적 규칙(예: 두 눈 사이 거리, 눈·코·입 상대 위치) 활용

### 2) **Color-based(색상 기반)**

* 피부색(Skin color) 모델(RGB, HSV 등)로 후보 영역 추출

### 3) **Template-based(템플릿 매칭)**

* ‘얼굴 형태 템플릿’(예: 평균 얼굴, 눈/코/입 위치 패턴 등)과 매칭

### 4) **Feature-based(특징 기반)**

* 경계(edge), 눈/코/입 등 부분 특징 추출해 후보 선정

---

## 4. **Viola-Jones Face Detector (비올라-존스 얼굴 검출기)**

### **(1) 핵심 원리**

* **Haar-like Feature**
  : 밝은/어두운 영역의 직사각형 패턴 차이를 계산
* **Integral Image**
  : 직사각형 영역 내 픽셀 합을 매우 빠르게 구하는 누적합 이미지
* **AdaBoost**
  : 많은 약한 분류기(Weak Classifier, 단순 분류기)를 조합하여 강한 분류기(Strong Classifier)로 만듦
* **Cascade 구조**
  : 여러 단계 분류기를 직렬로 연결 → 앞단에서 “얼굴이 아닌 것”을 빠르게 제거, 뒤로 갈수록 점점 더 정밀하게 검증

### **(2) 구체 구현**

* 수천\~수만 개의 Haar-like feature → AdaBoost로 최적의 조합/가중치 산출
* Cascade 구조:

  * 각 단계(layer)마다 수십\~수백 개 Weak Classifier
  * 전체적으로 수천\~수만 개 Weak Classifier 활용
* **속도와 정확도**:

  * 대부분의 non-face(얼굴 아님) 이미지는 앞단에서 걸러져 속도 향상
  * 실제 얼굴은 여러 단계 모두 통과해야 최종 검출

### **(3) 장점/한계**

* 장점: 실시간 검출 가능, CPU에서도 동작, 초기 얼굴 검출의 표준
* 한계:

  * Rotation(특히 in-plane), Scale 변화에 부분적 약점
  * 복잡한 배경, 가림, 비정상적 얼굴엔 성능 저하
  * 최근에는 딥러닝 기반 방법에 비해 성능 열세

---

## 5. **Edge Orientation Histogram (EOH) 기반 검출**

* **핵심 원리**:

  * 이미지 내 엣지(edge) 방향성을 히스토그램으로 표현
  * 얼굴의 전체/부분적 윤곽 패턴(방향성 구조)을 활용해 검출
* **장점**:

  * Haar-like feature보다 더 작은 데이터셋, 다양한 변형에도 Robust
  * 저장 공간도 적게 요구

---

## 6. **성능 평가/지표**

* **Precision-Recall Curve**
* **ROC/DET Curve**: True Positive Rate, False Positive Rate 등
* **Operating Point**: 실제 시스템에서의 Threshold(임계값) 선택 의미

---

## 7. **최근 트렌드**

* **딥러닝 전/후의 차이**

  * Viola-Jones: 딥러닝 등장 이전(2000년대\~2010년대 초)까지 얼굴 검출의 표준
  * 최근: CNN 기반 Tiny Face Detector 등 딥러닝 모델이 압도적 성능

---

## 8. **시험에 자주 나오는 세부 포인트**

* **Integral Image, Haar-like feature의 수식, 누적합 원리**
* **AdaBoost의 Weak/Strong Classifier, Cascade 구조의 단계적 작동 방식**
* **EOH와 Haar-like feature의 차이/장단점**
* **얼굴 검출 과정(Flowchart)**: 입력→피처 추출→분류→최종 위치 결정
* **Cascade 구조에서 각 단계별 역할**
* **실전 난이도(포즈, 표정, 가림 등) 구체 예시**

---

## \[암기/메모용 키워드]

* Face Detection = “이미지 내 얼굴 위치 찾기”
* Haar-like Feature, Integral Image, AdaBoost, Cascade
* Knowledge-based, Color-based, Template-based, Feature-based
* Edge Orientation Histogram(EOH)
* Precision-Recall, ROC, DET Curve
* 실시간, Weak/Strong Classifier, Threshold, Operating Point
* 딥러닝 전/후 비교

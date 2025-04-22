# 컬러 이미지 프로세싱 기초 모의고사

## 1부: 문제

### 객관식 문제 (20문항)

1. 다음 중 이미지 표현 방식으로 가장 일반적인 것은?
  - a) Bitmap 표현
  - b) Vector 표현
  - c) Matrix 표현
  - d) Array 표현

2. 컬러 이미지를 나타내는 RGB 컬러 모델에서 R, G, B는 무엇을 의미하는가?
  - a) Red, Green, Blue
  - b) Rose, Gray, Black
  - c) Ruby, Gold, Bronze
  - d) Range, Gamma, Brightness

3. 풀컬러(full-color) 이미지의 픽셀 깊이(pixel depth)는 일반적으로 몇 비트인가?
  - a) 8비트
  - b) 16비트
  - c) 24비트
  - d) 32비트

4. 다음 중 색상의 물리적 속성에 해당하지 않는 것은?
  - a) Radiance
  - b) Luminance
  - c) Resolution
  - d) Brightness

5. RGB 컬러 모델에서 빨간색(Red)과 녹색(Green)을 합치면 어떤 색이 되는가?
  - a) 파란색(Blue)
  - b) 마젠타(Magenta)
  - c) 노란색(Yellow)
  - d) 시안(Cyan)

6. 컬러 이미지에서 각 픽셀은 무엇으로 표현되는가?
  - a) 단일 값
  - b) 벡터 값
  - c) 행렬 값
  - d) 텐서 값

7. 다음 중 CMY 컬러 모델에 대한 설명으로 **맞는 것을 모두 고르시오**.
  - a) 프린터에서 주로 사용한다.
  - b) Cyan, Magenta, Yellow의 약자이다.
  - c) RGB 모델과 직접적인 관련이 없다.
  - d) 가산혼합(additive) 방식이다.

8. HSI 컬러 모델에서 'H'는 무엇을 나타내는가?
  - a) Height
  - b) Hue
  - c) Highlight
  - d) Harmony

9. 다음 중 색상(Hue)에 대한 설명으로 **맞는 것을 모두 고르시오**.
  - a) 색상의 기본 속성을 나타낸다.
  - b) 일반적으로 0°에서 360° 사이의 각도로 표현된다.
  - c) 0°는 빨간색(Red)에 해당한다.
  - d) 채도(Saturation)와 동일한 개념이다.

10. RGB 컬러 모델에서 (0,0,0)은 어떤 색을 나타내는가?
  - a) 빨간색(Red)
  - b) 흰색(White)
  - c) 검은색(Black)
  - d) 회색(Gray)

11. 인간의 눈에 있는 원뿔세포(cone)는 약 몇 개인가?
  - a) 약 1백만 개
  - b) 약 6~7백만 개
  - c) 약 2천만 개
  - d) 약 1억 개

12. 다음 중 vector 표현에 대한 설명으로 **맞는 것을 모두 고르시오**.
  - a) 확대해도 품질 손실이 없다.
  - b) CAD와 같은 단순한 선 그림에 적합하다.
  - c) 사진과 같은 복잡한 이미지에 적합하다.
  - d) bitmap 표현보다 구현이 더 어렵다.

13. 다음 중 RGB 컬러 모델에서 (1,1,1)이 나타내는 색상은?
  - a) 빨간색(Red)
  - b) 녹색(Green)
  - c) 파란색(Blue)
  - d) 흰색(White)

14. CMYK 모델에서 K는 무엇을 나타내는가?
  - a) Khaki
  - b) Key
  - c) Kelvin
  - d) Kinetic

15. HSI 컬러 모델에서 'S'는 무엇을 나타내는가?
  - a) Size
  - b) Shade
  - c) Saturation
  - d) Spectrum

16. 다음 중 이미지 처리 과정의 순서로 **맞는 것은**?
  - a) 분할(segmentation) → 획득(acquisition) → 향상(enhancement)
  - b) 획득(acquisition) → 향상(enhancement) → 분할(segmentation)
  - c) 향상(enhancement) → 획득(acquisition) → 분할(segmentation)
  - d) 향상(enhancement) → 분할(segmentation) → 획득(acquisition)

17. Safe RGB 색상은 몇 가지 색상으로 구성되는가?
  - a) 64가지
  - b) 128가지
  - c) 216가지
  - d) 256가지

18. 다음 중 이미지 향상(enhancement)의 예로 **틀린 것은**?
  - a) 노이즈 제거
  - b) 대비(contrast) 향상
  - c) 이미지 분할
  - d) 선명도 향상

19. CIE XYZ 모델은 언제 정의되었는가?
  - a) 1911년
  - b) 1931년
  - c) 1951년
  - d) 1971년

20. 다음 중 Intensity Slicing(명도 슬라이싱)의 주요 용도로 **맞는 것을 모두 고르시오**.
  - a) 특정 명도 범위의 강조
  - b) 이미지 압축
  - c) 의학 영상 분석
  - d) 벡터 그래픽 생성

### 주관식 단답형 문제 (5문항)

1. RGB 컬러 모델에서 Red와 Blue를 혼합하면 어떤 색상이 되는가?

2. 컬러 이미지에서 색상을 표현하는 비트 수를 무엇이라고 하는가?

3. HSI 컬러 모델에서 'I'는 무엇을 나타내는가?

4. RGB 컬러 모델에서 (R,G,B) = (1,1,0)은 어떤 색상을 나타내는가?

5. 웹페이지에서 안정적으로 표시할 수 있는 216가지 색상을 무엇이라고 하는가?

## 2부: 정답

### 객관식 문제 정답

1. a
2. a
3. c
4. c
5. c
6. b
7. a, b
8. b
9. a, b, c
10. c
11. b
12. a, b, d
13. d
14. b
15. c
16. b
17. c
18. c
19. b
20. a, c

### 주관식 단답형 문제 정답

1. Magenta(마젠타)
2. Pixel depth(픽셀 깊이)
3. Intensity(명도)
4. Yellow(노란색)
5. Safe RGB colors(안전 RGB 색상) 또는 Web-safe colors(웹 안전 색상)

## 3부: 해설

### 객관식 문제 해설

1. 이미지 표현 방식으로 가장 일반적인 것은 bitmap 표현이다. 이는 픽셀 단위로 이미지를 그리드 형태로 나타낸다.

2. RGB 컬러 모델에서 R, G, B는 각각 Red(빨강), Green(초록), Blue(파랑)를 의미한다.

3. 풀컬러 이미지의 픽셀 깊이는 일반적으로 24비트(8비트x3채널)이다.

4. Resolution(해상도)은 이미지의 물리적 속성이 아니라 표시 특성이다. Radiance(복사량), Luminance(휘도), Brightness(밝기)는 모두 색상의 물리적 속성이다.

5. RGB 모델에서 빨간색(R)과 녹색(G)을 합치면 노란색(Yellow)이 된다.

6. 컬러 이미지에서 각 픽셀은 벡터 값(예: RGB에서 [R,G,B])으로 표현된다.

7. CMY 컬러 모델은 프린터에서 주로 사용하며(a), Cyan, Magenta, Yellow의 약자이다(b). RGB와 반대되는 감산혼합 방식이다.

8. HSI 컬러 모델에서 'H'는 Hue(색상)를 나타낸다.

9. 색상(Hue)은 색상의 기본 속성을 나타내며(a), 0°에서 360° 사이의 각도로 표현되고(b), 0°는 빨간색(Red)에 해당한다(c). 채도와는 다른 개념이다.

10. RGB 컬러 모델에서 (0,0,0)은 검은색(Black)을 나타낸다.

11. 인간의 눈에는 약 6~7백만 개의 원뿔세포(cone)가 있다.

12. Vector 표현은 확대해도 품질 손실이 없고(a), CAD와 같은 단순한 선 그림에 적합하며(b), bitmap 표현보다 구현이 더 어렵다(d).

13. RGB 컬러 모델에서 (1,1,1)은 흰색(White)을 나타낸다.

14. CMYK 모델에서 K는 Key(검정)를 나타낸다.

15. HSI 컬러 모델에서 'S'는 Saturation(채도)을 나타낸다.

16. 이미지 처리 과정의 올바른 순서는 획득(acquisition) → 향상(enhancement) → 분할(segmentation)이다.

17. Safe RGB 색상은 216가지(6³)로 구성된다.

18. 이미지 분할(segmentation)은 이미지 향상(enhancement)이 아니라 분석 과정이다.

19. CIE XYZ 모델은 1931년에 정의되었다.

20. Intensity Slicing은 특정 명도 범위를 강조하고(a), 의학 영상 분석에 활용된다(c). 이미지 압축이나 벡터 그래픽 생성과는 관련이 없다.

### 주관식 단답형 문제 해설

1. RGB 모델에서 Red(빨강)와 Blue(파랑)를 혼합하면 Magenta(마젠타) 색상이 된다.

2. 컬러 이미지에서 색상을 표현하는 비트 수는 Pixel depth(픽셀 깊이)라고 한다.

3. HSI 컬러 모델에서 'I'는 Intensity(명도)를 나타낸다.

4. RGB 컬러 모델에서 (R,G,B) = (1,1,0)은 Yellow(노란색)을 나타낸다.

5. 웹페이지에서 안정적으로 표시할 수 있는 216가지 색상은 Safe RGB colors(안전 RGB 색상) 또는 Web-safe colors(웹 안전 색상)라고 한다.
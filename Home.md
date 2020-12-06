Welcome to the Object-Action-Detection-Tracking wiki!

# 참여기관
### 서울대학교 인지지능연구실 ([Perception and Intelligence Laboratory](http://pil.snu.ac.kr/index.do "인지지능연구실 홈페이지"))
* [✉️](mailto:jychoi@snu.ac.kr) __최진영__ 교수 (Jin Young Choi)
* [✉️](mailto:kyuewang5056@gmail.com) __이규왕__ 석박통합과정 (Kyuewang Lee) 
* [✉️](mailto:umdaeho1@gmail.com) __엄대호__ 석박통합과정 (Daeho Um) 
### 서울대학교 컴퓨터지능 및 패턴인식 연구실 ([Machine Intelligence & Pattern Recognition Laboratory](http://mipal.snu.ac.kr/index.php/Main_Page "컴퓨터지능 및 패턴인식 연구실 홈페이지"))
* [✉️](mailto:nojunk@snu.ac.kr) __곽노준__ 교수 (Nojun Kwak) 
* [✉️](mailto:hojun815@snu.ac.kr) __이호준__ 석박통합과정 (Hojun Lee) 
* [✉️](mailto:yoojy31@snu.ac.kr) __유재영__ 석박통합과정 (Jaeyoung Yoo)


# 연구개발 기술
## 정량적 평가 목표 기술
|__연구기술__|__평가 데이터셋__|__기술내용__|
|:---:|:---:|:---------:|
|__전경분리__|[CDNet](http://www.changedetection.net/ "CDNet 데이터셋 홈페이지")|입력 영상을 전경과 배경으로 분류하는 기술|
|__객체검출__|[KITTI](http://www.cvlibs.net/datasets/kitti/ "KITTI 데이터셋 홈페이지")(주간)<br>[MPD]("링크추가예정")(주간/야간)|입력 영상에서 관심 객체의 경계 박스(bounding box)를 추정하는 기술|
|__객체추적__|[OTB-100](http://cvlab.hanyang.ac.kr/tracker_benchmark/datasets.html "OTB-100 데이터셋 홈페이지")|입력 영상에서 단일한 객체의 위치와 경계 박스를 추적하는 기술|
|__행동분류__|[UCF-11](https://www.crcv.ucf.edu/data/UCF_YouTube_Action.php "UCF-11 데이터셋 홈페이지")|입력 영상에서 사람의 행동을 분류하는 기술|

### 정량적 평가 목표 기술 설명
- __4차년도(2020년)__
  - 전경분리
    - DeepLab v3+에서 사용되는 ResNet Backbone 네트워크를 사용
    - Backbone 후반부 layer에 Atrous Convolutional Layer를 사용함으로써 성능 향상
    - 일부 CNN을 Depth-wise Separable Convolution으로 변경함으로써 속도 향상
  - 객체검출
    - 데이터 전처리 방법의 다각화를 통한 성능 향상
    - 최신 목적함수 통합 적용을 통한 성능 향상
    - 멀티모달 attention 네트워크를 이용 (RGB, Infrared, 전경분리 결과)
  - 객체추적
    - 설명3
  - 행동분류
    - 설명4

- __5차년도(2021년)__
  - 전경분리
    - TBA
  - 객체검출
    - TBA
  - 객체추적
    - TBA
  - 행동분류
    - TBA

## 실외 무인경비로봇 객체인식 통합모듈 (_a.k.a._ '서울대모듈')
|기술 모듈|담당자|개발 모듈 버전|기타 사항|
|:------:|:----:|:-----------:|:-------:|
|전경분리\+객체검출|이호준\(4차년도\)|4\.5 \([모듈링크](https://github.com/lge-robot-navi/Object-Action-Detection-Tracking/blob/master/3_Code/SNU_v3/src/snu_module/scripts4/module_lib/v4_5/DET.py "통합모듈(검출) Source 페이지")\)|전경분리 모듈은 객체검출 모듈 내부에 구현되어 있음.|
|객체추적|이규왕\(4차년도\)|4\.5 \([모듈링크](https://github.com/lge-robot-navi/Object-Action-Detection-Tracking/blob/master/3_Code/SNU_v3/src/snu_module/scripts4/module_lib/v4_5/TRK.py "통합모듈(추적) Source 페이지")\)|-|
|행동분류|엄대호\(4차년도\)|4\.5 \([모듈링크](https://github.com/lge-robot-navi/Object-Action-Detection-Tracking/blob/master/3_Code/SNU_v3/src/snu_module/scripts4/module_lib/v4_5/ACL.py "통합모듈(행동분류) Source 페이지")\)|-|

### 통합모듈 세부 기술 설명
- 전경분리
  - __*Dev-4.5*__
    - 설명1
- 객체검출
  - __*Dev-4.5*__
    - 설명2
- 객체추적
  - __*Dev-4.5*__
    - 설명3
- 행동분류
  - __*Dev-4.5*__
    - 설명4




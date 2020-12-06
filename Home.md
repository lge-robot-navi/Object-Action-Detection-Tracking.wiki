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
### 정량적 평가 목표 기술
|__연구기술__|__평가 데이터셋__|__기술내용__|
|:---:|:---:|:---------:|
|__전경분리__|[CDNet](http://www.changedetection.net/ "CDNet 데이터셋 홈페이지")|입력 영상을 전경과 배경으로 분류하는 기술|
|__객체검출__|[KITTI](http://www.cvlibs.net/datasets/kitti/ "KITTI 데이터셋 홈페이지")(주간)<br>[MPD]("링크추가예정")(주간/야간)|입력 영상에서 관심 객체의 경계 박스(bounding box)를 추정하는 기술|
|__객체추적__|[OTB-100](http://cvlab.hanyang.ac.kr/tracker_benchmark/datasets.html "OTB-100 데이터셋 홈페이지")|입력 영상에서 단일한 객체의 위치와 경계 박스를 추적하는 기술|
|__행동분류__|[UCF-11](https://www.crcv.ucf.edu/data/UCF_YouTube_Action.php "UCF-11 데이터셋 홈페이지")|입력 영상에서 사람의 행동을 분류하는 기술|

### 실외 무인경비로봇 객체인식 통합모듈 (_a.k.a._ '서울대모듈')




* 멀티모달 전경분리
  * 1
* 멀티모달 객체검출
* 멀티모달 객체추적
* 멀티모달 행동분류

# 목표
### 객체 검출 정밀도
* 정지 및 이동 시점, 주/야간 환경 변화, 흔들림에 강인함
* F-score 90%(주간), 65%(야간)
### 객체 추적 정밀도
* 외형변화,가려짐, 흔들림, 배경간섭등에 강인한 성능 (95% 이상, OTB-100 기준)

# 과제
* 멀티모달 전/배경 분리
* 멀티모달 객체 검출
* 멀티모달 객체 추적
* 멀티모달 사람행동 분류



















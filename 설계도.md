# 상위 설계도 (High Level Design)


# 상세 설계도 (Low Level Design)
### mot_module과 mot_multimodal의 역할 재점검 필요 
* -> 현상 : snu_module_realsense(_zotac)에서 mot_multimodal을 사용하지만 동시에 mot_module도 사용하므로
* -> 방안 : snu_module_realsense(_zotac)에서 mot_module 직접 사용보다는 mot_multimodal만 사용하도록 변경 (향후 재사용성 향상을 위해)
![](https://github.com/lge-robot-navi/Object-Action-Detection-Tracking/blob/master/2_SW_architeture/HLD_SNU_2019_05_22.png)

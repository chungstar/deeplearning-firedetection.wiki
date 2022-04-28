Welcome to the deeplearning-firedetection wiki!

졸업프로젝트

# 6주차
### 프로젝트 진행 상황
* yolov5 설치 및 커스텀 트레이닝
* 트레이닝에는 colab을 활용 <br>
![image](https://user-images.githubusercontent.com/58381211/162053101-ae7299be-0820-466c-9fc0-f952e9d09505.png)
* colab 주소
> https://colab.research.google.com/drive/1zhVfIz68cwyLKCizHS3kZcWpKraCDfvq#scrollTo=g1dpIm0dzs8s
* 사용 데이터셋
> https://github.com/spacewalk01/yolov5-fire-detection/tree/main/datasets

### 문제점 및 해결책
* colab을 통해서 트레이닝한 모델을 실제 프로젝트에 적용시킬려고 했으나 웹캠에 접근하기 어려운 문제가 발생
> colab에서 트레이닝만 시키고 이를 다운로드해서 사용하는 것으로 해결하고자 한다.
* colab을 통해서 트레이닝하는데 속도가 생각보다 느린 문제. 한 epoch당 거의 2시간이라는 시간이 걸린다.
![속도가 너무 느리다](https://user-images.githubusercontent.com/58381211/162066766-7bbd9cb0-8174-4728-88b1-29b695c73d45.png)
> 다른 방향으로 가거나 epoch수를 줄이는 방향으로 가야할 것 같다.

### reference
* https://github.com/spacewalk01/yolov5-fire-detection/tree/main/datasets
* https://www.youtube.com/watch?v=T0DO1C8uYP8&t=612s
* https://github.com/ultralytics/yolov5

# 7주차
### 프로젝트 진행 상황
* 코랩을 통한 커스텀 트레이닝 완료

![image](https://user-images.githubusercontent.com/58381211/163353027-6f82799f-bce5-455a-a9b0-0596870c2608.png)
> https://colab.research.google.com/drive/1zhVfIz68cwyLKCizHS3kZcWpKraCDfvq#scrollTo=g1dpIm0dzs8s

* 실제 작동

![gif](https://user-images.githubusercontent.com/58381211/163347036-d9b8c386-1a87-4578-b2d9-93a3ff870c52.gif)
> https://drive.google.com/file/d/1TN07wjCxQHbt847N1DPO0Jqpo9ENrd6f/view?usp=sharing

### 라벨링과 예측 비교
<figure class="half">
    <img src="https://user-images.githubusercontent.com/58381211/163315868-055b4a51-3aec-4cb4-995d-2560dada9363.jpg" width="45%">
    <img src="https://user-images.githubusercontent.com/58381211/163315870-f6416331-e20a-43e4-a8ee-30725d2c19ef.jpg" width="45%">
</figure>

<figure class="half">
    <img src="https://user-images.githubusercontent.com/58381211/163315995-39186a04-920e-48f4-be63-e2c200ab4263.jpg" width="45%">
    <img src="https://user-images.githubusercontent.com/58381211/163315999-f35956fd-7c96-4120-b905-6d7fb4557b93.jpg" width="45%">
</figure>

### P_curve, PR_curve, R_curve
<figure class="third">
   <img src="https://user-images.githubusercontent.com/58381211/163316106-520b39a2-d271-4baa-8bbf-466ce4ccb882.png" width="33%">
   <img src="https://user-images.githubusercontent.com/58381211/163316101-74ae14a3-05bc-41a1-9e9b-9fdf82e9767e.png" width="33%">
   <img src="https://user-images.githubusercontent.com/58381211/163316104-687a0781-4a2f-464c-b574-c7fadcb574dd.png" width="33%">
</figure>

### 트레이닝된 모델 링크
https://drive.google.com/file/d/1DeeM1V9M7CQx7iZ8WjmKl0IKPo6ItLUv/view?usp=sharing


### reference
* pc에 yolov5 설치
> https://ropiens.tistory.com/44

# 8주차 

## 중간 발표

# 9주차
중간고사 기간 이후 firebase와 안드로이드 앱에 대해서 더 공부하고 프로젝트에 적용시킬 예정입니다
## Firebase

![image](https://user-images.githubusercontent.com/58381211/165730634-a1279e69-b9a5-40e0-b9e0-217534855ae4.png)

https://firebase.google.com/docs/reference/admin/python/firebase_admin?hl=ko

### firebase가 좋은점
<iframe width="100%" height="600" src="https://www.youtube.com/watch?v=cQimgQdTpeQ" frameborder="0" allowfullscreen></iframe>

https://youtu.be/cQimgQdTpeQ
## 안드로이드 앱
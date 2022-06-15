Welcome to the deeplearning-firedetection wiki!

졸업프로젝트

* 시연 영상

[정현규] [오전 5:31] https://youtu.be/Ofo64-esJ1k

* 원페이지 기획서
> ![원페이지](https://user-images.githubusercontent.com/58381211/173804309-c5c8da6b-5efc-4689-bac6-962934319a22.jpg)

***


* colab 주소
> https://colab.research.google.com/drive/1zhVfIz68cwyLKCizHS3kZcWpKraCDfvq#scrollTo=g1dpIm0dzs8s

* firedetect yolov5
> https://drive.google.com/drive/folders/1DtLqMpSnTkVEkH7Uvb-6zTFw5mtV_2_R?usp=sharing

* 화재 감지
> https://drive.google.com/file/d/11u6ccNVLJIyXq2zUTmueHQAWwAphhqVs/view?usp=sharing

* 파이어베이스 업로드
> https://drive.google.com/file/d/1Ai1lHlyiMne1QvozocTemhqyhYYi0bat/view?usp=sharing

* 푸시 알림
> https://drive.google.com/file/d/1KRJxcz1rynWumdg-gH6fMemd305m9V10/view?usp=sharing

***

yolov5 설치 및 실행

1. 아나콘다 설치
> https://www.anaconda.com/

2. 구글 클라우드에서 다운로드 후 yolov5 폴더를 `C:\Users\사용자이름\`에 붙여넣는다.
> https://drive.google.com/drive/folders/1DtLqMpSnTkVEkH7Uvb-6zTFw5mtV_2_R?usp=sharing

3. 아나콘다(anaconda prompt) 실행<br>

+ 3-1. 아나콘다 환경 생성
```
conda create -n yolov5 python=3.8
```
+ 3-2 yolov5 켜기
```
conda activate yolov5
```

4. yolov5로 디렉토리를 바꾸기, 필수요소 설치 및 실행
```
cd yolov5
```
```
pip install -r requirements.txt
```

```
python detect.py --source 0 --weights best.pt --conf 0.3 --save-crop
```
결과물은
` C:\Users\사용자이름\yolov5\runs\detect\`에 저장되며 `ctrl + c`를 통해 종료 시킬 수 있다.
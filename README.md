# Travel Recommendation System using Public Data

> 공공데이터를 활용하여 수도권 뚜벅이 여행자를 위한 맞춤형 여행 추천 시스템을 구축한 5인 팀 프로젝트
> **담당 역할 : 관광지수(Tourism Index) 및 체험 다양성 지수(Experience Diversity Index) 설계·구현**

---

# Project Overview

본 프로젝트는 수도권을 여행하는 뚜벅이 여행자를 대상으로, 관광 데이터와 대중교통, 리뷰, 혼잡도 데이터를 통합하여 맞춤형 여행 경로를 추천하는 시스템을 구축하는 것을 목표로 하였다.

단순히 인기 관광지를 추천하는 것이 아니라 관광 콘텐츠의 다양성, 지역 특성, 이동 편의성, 혼잡도를 함께 고려하여 사용자 맞춤형 추천 경로를 생성하였다.

---

# Project Objectives

* 공공데이터 기반 관광 추천 시스템 구축
* 관광 유형을 정량화한 관광지수 산출
* 관광 콘텐츠 다양성 분석
* 관광지, 인기도, 혼잡도, 대중교통 데이터를 통합한 추천 로직 구현

---

# Project Architecture

```
Tour API
        │
Review Data
        │
Transportation Data
        │
Congestion Data
        ▼
Data Preprocessing
        ▼
Tourism Index
Popularity Index
Congestion Index
Transportation Index
        ▼
Integrated Recommendation Score
        ▼
Travel Route Recommendation
```

---

# Tech Stack

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* Folium
* Jupyter Notebook

---

# Dataset

* 한국관광공사 Tour API
* 카카오맵 리뷰 데이터
* 수도권 버스 및 지하철 위치 데이터
* 교통카드 빅데이터 이용객 데이터

---

# Team Roles

본 프로젝트는 **5인 팀 프로젝트**로 진행되었다.

| Module                               | 담당   |
| ------------------------------------ | ---- |
| Tourism Index & Experience Diversity | ? 담당 |
| Popularity Index                     | Team |
| Congestion Index                     | Team |
| Transportation Index                 | Team |
| Recommendation Logic                 | Team |

---

# My Contribution

## Tourism Index

관광 유형(문화, 음식, 쇼핑, 액티비티, 힐링)을 기준으로 행정동 단위 관광 특성을 정량화하였다.

주요 수행 내용

* Tour API 데이터 수집 및 전처리
* 관광 유형 분류
* 관광지수 설계 및 산출
* 지도 기반 시각화

---

## Experience Diversity Index

관광 콘텐츠의 다양성을 수치화하기 위해 엔트로피와 표준편차를 활용한 지표를 설계하였다.

주요 수행 내용

* Entropy 기반 체험 다양성 지수
* 표준편차 기반 체험 집중도 지수
* 관광 자원 균형성 분석

---

## Spatial Analysis

공간적 인접성을 고려하기 위해 Haversine Distance 기반 공간가중행렬을 적용하였다.

주요 수행 내용

* 행정동 간 거리 계산
* 공간가중행렬 생성
* 거리 기반 관광지수 보정

---

## Exploratory Data Analysis

관광 특성을 분석하기 위해 다양한 통계 및 시각화 기법을 적용하였다.

* 관광 유형별 분포 분석
* 관광 유형 상관관계 분석
* PCA
* K-Means Clustering
* Factor Analysis

---

# Results

* 관광 유형별 지역 특성 정량화
* 체험 다양성이 높은 지역 도출
* 관광 특성 기반 군집 분석
* 추천 시스템에 활용 가능한 관광지수 구축

---

# Lessons Learned

이번 프로젝트를 통해 다양한 공공데이터를 통합하고 관광 특성을 정량화하는 과정을 경험하였다.

특히 관광 데이터를 단순히 수집하는 것이 아니라,

* 관광 유형 분류
* Feature Engineering
* 공간 데이터 처리
* 통계 기반 지표 설계

과정을 통해 추천 시스템에서 활용 가능한 관광지수를 설계하는 경험을 쌓을 수 있었다.

---

# Future Improvements

* 실시간 관광 데이터 반영
* 사용자 선호도 기반 개인화 추천
* 실시간 혼잡도 연동
* 지도 기반 웹 서비스 구현

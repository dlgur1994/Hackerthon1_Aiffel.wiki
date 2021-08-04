## Plan

- preprocess
    - 하나의 파일로 만들기
        - submission.csv에는 air id가 있기 때문에 데이터의 기준은 air
        - hpg 이름을 air로 바꾸기 (store_id_relation.csv 이용)
        - 하나의 csv 파일로 바꾸기 (air의 reserve visitor를 float값으로 변경)
        - 요일, holiday flag column 추가
        - 식당 genre, area column 추가 
        - air_visit_data 이용해서 워크인 count

    - feature 찾기
        - one-hot encoding (요일, 식당 genre, area)
        - 분포 확인 (로그 변환 사용)
        - 상관도 검색

- train
    - train : val = 8 : 2
    - 여러 모델 테스트 (앙상블 사용 예상)
    - 하이퍼 파라미터 조정
    - RMSLE 값 기준

- test
    - 케글측에서 일부러 연휴 기간을 포함, 식당이 열지 않은 날도 있지만 최종 점수에 포함 안됨
    - submission 파일 복사 후 날짜 분리, 사용할 feature append
    - 예측
    - submission 파일에 예측값 append
    - 제출
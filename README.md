# 한국어 유해 표현 연구 리소스

## 초록

이 저장소는 한국어 욕설, 비속어, 혐오 표현, 공격 언어 및 위협 표현을 분석하기 위한 공개 리소스의 목록이다. 문장·댓글 데이터셋, 어휘 목록, 소프트웨어 및 모델을 구분하여 소개하며, 인접 과제인 감성 분석 자료도 별도로 수록한다. 연구자는 각 자료의 원문에서 수집 범위, 주석 체계와 이용 조건을 확인한 후 과제에 적합한 자료를 선택해야 한다.

**핵심어:** 한국어 자연어 처리, 욕설 탐지, 혐오 표현, 공격 언어, 콘텐츠 조정

## 1. 범위와 용어

이 목록은 한국어를 주된 대상으로 하거나 한국어를 포함하는 자료를 다룬다. 욕설과 비속어는 표현의 어휘적 특성과 관련되며, 혐오 표현은 대상 집단과 발화 맥락을 고려해야 한다. 공격 언어와 위협 표현 역시 각각의 정의와 주석 기준에 따라 판단해야 한다. 이 범주들은 중첩될 수 있지만 서로 동의어는 아니다.

문장·댓글 데이터셋은 주어진 맥락에서 분류 모델을 학습하거나 평가하는 데 사용될 수 있다. 반면 어휘 목록은 표현의 집합이므로 그 자체로 문장 수준의 정답 라벨이나 비유해 사례를 제공하지 않는다. 감성 분석 자료는 유해 표현 탐지 데이터의 대체재로 간주해서는 안 된다.

## 2. 리소스 목록

다음 표의 외부 자료 건수와 라이선스는 기존 목록의 기재값이며 독립적으로 검증된 최신 정보가 아니다. 건수의 단위, 데이터 분할 및 버전에 따라 실제 값이 다를 수 있다. `확인 필요`는 정보가 불확실하다는 뜻이며 이용 허가를 의미하지 않는다. 링크는 자료의 원문 또는 제공처를 가리킨다.

### 2.1 문장·댓글 데이터셋

| 리소스 | 주요 내용 | 기존 기재 건수 | 기존 기재 라이선스 |
| --- | --- | ---: | --- |
| [한국어 악성댓글 데이터셋](https://github.com/ZIZUN/korean-malicious-comments-dataset) | 한국어 악성 댓글 | 10,000 | MIT |
| [Curse-detection-data](https://github.com/2runo/Curse-detection-data) | 커뮤니티 댓글의 욕설 여부 분류 | 5,825 | MIT |
| [kmhas_korean_hate_speech](https://huggingface.co/datasets/jeanlee/kmhas_korean_hate_speech) | 뉴스 댓글의 혐오 표현 분류 | 78,978 | CC BY-SA 4.0 |
| [Womad Hate Speech Data](https://www.kaggle.com/datasets/captainnemo9292/korean-extremist-website-womad-hate-speech-data/data) | 워마드 기반 혐오 표현 데이터 | 2,081 | 확인 필요 |
| [LGBT-targeted HateSpeech](https://www.kaggle.com/datasets/junbumlee/lgbt-hatespeech-comments-at-naver-news-korean) | 성소수자 관련 네이버 뉴스 댓글 | 8,837 | CC BY-NC-SA 4.0 |
| [korean-hate-chat-data](https://www.kaggle.com/datasets/tanat05/korean-hate-chat-data/versions/7) | 온라인 대화 문장; korcen 1차 라벨링 및 검수 | 14,879,962 | CC BY-NC-SA 4.0 |
| [korean-hate-speech (BEEP!)](https://github.com/kocohub/korean-hate-speech) | 연예 뉴스 댓글 기반 혐오 표현 데이터 | 9,381 | CC BY-SA 4.0 |
| [korean_unsmile_dataset](https://github.com/smilegate-ai/korean_unsmile_dataset) | 한국어 혐오 표현 데이터 | 18,742 | CC BY-NC-ND 4.0 |
| [한국어 혐오표현 분류 데이터셋](https://open.selectstar.ai/ko/tunib) | 혐오 발화 분류 데이터 | 100,000 | CC BY-SA 3.0 |
| [텍스트 윤리검증 데이터](https://aihub.or.kr/aihubdata/data/view.do?currMenu=115&topMenu=100&aihubDataSe=realm&dataSetSn=558) | 텍스트 윤리 검증용 데이터 | 453,340 | AI Hub 이용 조건 확인 |
| [APEACH](https://github.com/jason9693/APEACH) | 크라우드 생성 혐오 발언 탐지 데이터 | 3,844 | CC BY-SA 4.0 |
| [K-MHaS](https://github.com/adlnlp/K-MHaS) | 다중 라벨 혐오 발언 탐지 데이터 | 109,692 | CC BY-SA 4.0 |
| [DKTC](https://github.com/tunib-ai/DKTC) | 협박, 갈취, 괴롭힘 등 위협 대화 데이터 | 4,450 | CC BY-NC-SA 4.0 |
| [KOLD](https://github.com/boychaboy/KOLD) | 한국어 공격 언어 데이터 | 40,429 | 확인 필요 |
| [HateScore](https://github.com/sgunderscore/hatescore-korean-hate-speech) | 위키백과의 혐오 이슈 관련 댓글 | 약 11,000 | Apache 2.0 |

동일하거나 관련된 원천에서 파생된 자료는 서로 중복될 수 있다. 이름이나 출처가 유사한 자료를 함께 사용하는 경우 원문과 실제 레코드를 비교하여 데이터 누출 여부를 확인한다.

### 2.2 어휘 목록 및 참고 문서

| 리소스 | 자료 형태 | 건수 | 기존 기재 라이선스 |
| --- | --- | ---: | --- |
| [bad_word_list](https://github.com/hlog2e/bad_word_list) | 욕설·비속어 JSON 배열 | 1,143 | 확인 필요 |
| [LDNOOBW (Korean)](https://github.com/LDNOOBW/List-of-Dirty-Naughty-Obscene-and-Otherwise-Bad-Words) | 다국어 비속어 목록의 한국어 부분 | 미기재 | CC BY 4.0 |
| [f-word 어휘 목록](https://github.com/theeluwin/f-word/blob/master/f_word/data/bad_words.json) | f-word에 포함된 비속어 목록 | 약 400 | MIT |
| [korean-bad-words](https://github.com/mogong2/korean-bad-words) | 한국어 비속어 JSON 목록 | 약 100 | 확인 필요 |
| [나무위키 한국어 욕설 문서](https://namu.wiki/w/%EC%9A%95%EC%84%A4/%ED%95%9C%EA%B5%AD%EC%96%B4) | 욕설 설명과 목록; 구조화된 데이터셋이 아님 | 미기재 | CC BY-NC-SA 2.0 |
| [LoL 필터링 리스트 2020](./%EB%A6%AC%EA%B7%B8%EC%98%A4%EB%B8%8C%EB%A0%88%EC%A0%84%EB%93%9C_%ED%95%84%ED%84%B0%EB%A7%81%EB%A6%AC%EC%8A%A4%ED%8A%B8_2020.txt) | 이 저장소에 포함된 어휘 목록 | 3,272행 | 출처 및 라이선스 확인 필요 |
| [slang.csv](./slang.csv) | 이 저장소에 포함된 어휘 목록 | 4,314레코드 | 출처 및 라이선스 확인 필요 |

로컬 파일의 건수는 파일을 직접 확인한 값이다. 파일 구조와 중복에 관한 설명은 [3절](#3-로컬-데이터)을 참고한다.

### 2.3 관련 과제: 감성 분석

| 리소스 | 주요 내용 | 기존 기재 건수 | 기존 기재 라이선스 |
| --- | --- | ---: | --- |
| [Naver sentiment movie corpus](https://github.com/e9t/nsmc) | 한국어 영화 리뷰 감성 분석 | 200,000 | CC0 1.0 |
| [속성기반 감정분석 데이터](https://aihub.or.kr/aihubdata/data/view.do?currMenu=115&topMenu=100&aihubDataSe=data&dataSetSn=71603) | 상품 리뷰의 속성 기반 감성 분석 | 250,312 | AI Hub 이용 조건 확인 |

## 3. 로컬 데이터

| 파일 | 인코딩 및 구조 | 주의 사항 |
| --- | --- | --- |
| `slang.csv` | UTF-8 BOM, CSV 헤더 `slang,`; 첫 번째 열이 표현, 두 번째 열은 빈 값 | 헤더를 제외한 4,314개 레코드. 출처와 이용 조건 미확인 |
| `리그오브레전드_필터링리스트_2020.txt` | UTF-8, 한 줄에 표현 하나 | 3,272개 행, 중복 3개 행 포함. 출처와 이용 조건 미확인 |

두 파일은 라벨이 없는 어휘 목록이다. 파일명이나 목록에 포함되어 있다는 사실만으로 공식 제공 여부, 수집 방법, 대표성 또는 이용 권한이 보장되지는 않는다. 학습 및 평가에 사용하기 전에 출처와 권한을 확인해야 한다. 원본은 그대로 보존하고, 중복 제거 및 정규화는 목적에 따라 별도로 수행한다.

다음 예제는 표준 라이브러리로 원본 순서와 중복을 유지하여 파일을 읽는다.

```python
import csv
from pathlib import Path

with Path("slang.csv").open(encoding="utf-8-sig", newline="") as file:
    slang = [row["slang"] for row in csv.DictReader(file)]

filter_words = Path(
    "리그오브레전드_필터링리스트_2020.txt"
).read_text(encoding="utf-8").splitlines()
```

## 4. 소프트웨어와 모델

다음 라이선스는 기존 목록의 기재값이다. 코드, 모델 가중치, 내장 데이터 및 외부 서비스에 서로 다른 조건이 적용될 수 있으므로 각각 확인한다.

### 4.1 라이브러리

| 리소스 | 언어 | 기능 | 기존 기재 라이선스 |
| --- | --- | --- | --- |
| [korcen](https://github.com/Tanat05/korcen) | Python | 키워드 기반 비속어 판별 | Apache 2.0 |
| [badword_check](https://github.com/Nam-SW/badword_check) | Python | 한국어 욕설 판별 | 확인 필요 |
| [CurseDetector](https://github.com/mangto/CurseDetector) | Python | 한글 및 발음 유사도 기반 필터링 | 확인 필요 |
| [f-word](https://github.com/theeluwin/f-word) | Python | 비속어 필터링 | MIT |
| [badwordDetection2](https://github.com/0-inf/badwordDetection2) | Python | 욕설 탐지 | MIT |
| [BadWordFiltering](https://github.com/VaneProject/bad-word-filtering) | Java | 비속어 필터링 | MIT |
| [bad-word-filtering](https://github.com/Ghosttrio/bad-word-filtering) | Java | 비속어 필터링 | 확인 필요 |
| [Cenkor](https://github.com/sh9351/cenkor) | JavaScript | korcen 데이터를 이용한 필터링 | Apache 2.0 |
| [korean-badwords-filter](https://github.com/Eunmo/korean-badwords-filter) | JavaScript | 키워드 일치 기반 필터링 | MIT |
| [korcen.ts](https://github.com/Tanat05/korcen.ts) | TypeScript | korcen 포팅 | Apache 2.0 |
| [korean_profanity_filter](https://github.com/Xim-ya/korean_profanity_filter) | Dart | 정규식 기반 욕설 필터링 | MIT |
| [korcen-go](https://github.com/fluffy-melli/korcen-go) | Go | korcen 포팅 | Apache 2.0 |

### 4.2 API 및 모델

| 리소스 | 유형 | 기능 | 기존 기재 라이선스 |
| --- | --- | --- | --- |
| [profanity-filter-api](https://github.com/Whale0928/profanity-filter-api) | API | KISO 이용자 보호 시스템 연동 | GPL-3.0 |
| [do-not-say-profanity](https://github.com/shinwonse/do-not-say-profanity) | API | Google Perspective API를 이용한 비속어 검사 | MIT |
| [korcen-api](https://github.com/fluffy-melli/korcen-api) | API | korcen-go 기반 REST API | Apache 2.0 |
| [korcen-ml](https://github.com/Tanat05/korcen-ml) | 모델 | 채팅 데이터 기반 한국어 비속어 탐지 | 확인 필요 |
| [badword_check](https://github.com/Nam-SW/badword_check) | 모델·라이브러리 | 한국어 욕설 판별 | 확인 필요 |
| [multilingual-sentiment](https://huggingface.co/tabularisai/multilingual-sentiment-analysis) | 모델 | 한국어를 포함하는 다국어 감성 분석; 유해 표현 전용이 아님 | 확인 필요 |

## 5. 연구 및 모델 개발 시 고려사항

1. **과제와 라벨 정의:** 탐지 대상, 주석 단위, 대상 집단 및 라벨의 의미를 명시한다. 자료마다 분류 기준이 다르므로 라벨을 통합할 때 대응 관계와 제외 기준을 기록한다.
2. **데이터 분할과 중복:** 원천 문서, 대화 또는 사용자 등 이용 가능한 단위를 고려하여 학습·검증·평가 데이터를 분리하고, 자료 간 중복과 파생 관계를 확인한다.
3. **전처리와 재현성:** 띄어쓰기, 자모 분리, 변형 표기 및 문자 정규화의 처리 방법을 기록한다. 자료의 버전, 접근일, 분할 기준과 실행 설정을 함께 보존한다.
4. **성능 평가:** 정확도만으로 판단하지 말고 과제에 맞는 정밀도, 재현율, F1 및 클래스별 성능을 검토한다. 실제 적용 도메인과 집단별 오탐·미탐도 가능한 범위에서 평가한다.
5. **적용 한계:** 어휘 일치만으로는 인용, 반어, 맥락과 대상 집단을 충분히 판별하기 어렵다. 자동 판정은 사용 목적과 위험 수준에 맞는 검토 절차와 함께 사용한다.

## 6. 이용 조건과 윤리

외부 자료의 라이선스, 서비스 약관, 접근 제한 및 원문에 명시된 인용 요건을 각각 확인한다. 코드에 적용되는 라이선스가 함께 제공되는 데이터나 외부 API에도 동일하게 적용된다고 가정해서는 안 된다. 상업적 이용, 수정, 재배포 및 파생물의 허용 범위는 해당 자료의 실제 조건에 따른다. 이 문서는 법률 자문이 아니다.

자료에는 공격적 표현이나 민감한 내용이 포함될 수 있다. 개인정보, 수집 및 이용 권한, 잠재적 편향, 유해 콘텐츠 노출과 자동 판정의 영향을 검토하고 불필요한 원문 공개를 피한다.

## 7. 기여

리소스 추가 또는 수정은 풀 리퀘스트로 제안한다. 자료명, 원문 링크, 유형, 건수의 단위와 기준, 라이선스 및 확인 가능한 출처를 함께 기재한다. 외부 데이터의 변경 사항을 반영할 때는 확인한 버전과 접근일을 명시한다. 출처나 이용 권한이 불명확한 데이터 파일은 추가하지 않는다.

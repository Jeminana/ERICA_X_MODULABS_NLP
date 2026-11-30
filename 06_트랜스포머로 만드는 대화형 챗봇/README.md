# 트랜스포머로 만드는 한국어 챗봇

## 프로젝트 요약

송영숙님의 한국어 질문·답변 데이터로 트랜스포머 챗봇을 학습했습니다. 공백과 특수문자를 정리하고, 데이터를 학습용 10,577쌍과 검증용 1,172쌍으로 나눈 뒤 학습 데이터로 SentencePiece 토크나이저를 만들었습니다. 챗봇은 비슷한 질문을 찾으면 트랜스포머로 답변 후보의 순위를 매기고, 비슷한 질문이 없으면 답변을 생성합니다.

25번의 학습 동안 검증 손실이 5.225에서 3.136으로 감소했습니다. “오늘 너무 피곤해”라는 질문에는 “푹 쉬세요.”라고 답했습니다. 일부 검증 질문에서는 맥락에 맞지 않는 답변도 나왔습니다.

## English Summary

This project trained a Transformer chatbot on Korean question-and-answer data shared by Songys. After cleaning spaces and special characters, the notebook split the data into 10,577 training pairs and 1,172 validation pairs. It trained a SentencePiece tokenizer on the training data. The chatbot uses the Transformer to rank possible replies when it finds a similar question. Otherwise, it generates a reply.

Validation loss fell from 5.225 to 3.136 over 25 epochs. For “I’m so tired today,” the bot replied, “Get some rest.” Some replies to validation questions missed the context.

[프로젝트 노트북 / Project notebook](8_%E1%84%90%E1%85%B3%E1%84%85%E1%85%A2%E1%86%AB%E1%84%89%E1%85%B3%E1%84%91%E1%85%A9%E1%84%86%E1%85%A5%E1%84%85%E1%85%A9_%E1%84%86%E1%85%A1%E1%86%AB%E1%84%83%E1%85%B3%E1%84%82%E1%85%B3%E1%86%AB_%E1%84%83%E1%85%A2%E1%84%92%E1%85%AA%E1%84%92%E1%85%A7%E1%86%BC_%E1%84%8E%E1%85%A2%E1%86%BA%E1%84%87%E1%85%A9%E1%86%BA.ipynb)

# Peer Review Templete
- 코더 : 나즈미.
- 리뷰어 : 리뷰어의 이름을 작성하세요.


# PRT(Peer Review Template)
- [ ]  **1. 주어진 문제를 해결하는 완성된 코드가 제출되었나요?**
    - 문제에서 요구하는 최종 결과물이 첨부되었는지 확인
        - 중요! 해당 조건을 만족하는 부분을 캡쳐해 근거로 첨부
    
- [ ]  **2. 전체 코드에서 가장 핵심적이거나 가장 복잡하고 이해하기 어려운 부분에 작성된 
주석 또는 doc string을 보고 해당 코드가 잘 이해되었나요?**
    - 해당 코드 블럭을 왜 핵심적이라고 생각하는지 확인
    - 해당 코드 블럭에 doc string/annotation이 달려 있는지 확인
    - 해당 코드의 기능, 존재 이유, 작동 원리 등을 기술했는지 확인
    - 주석을 보고 코드 이해가 잘 되었는지 확인
        - 중요! 잘 작성되었다고 생각되는 부분을 캡쳐해 근거로 첨부
        
- [ ]  **3. 에러가 난 부분을 디버깅하여 문제를 해결한 기록을 남겼거나
새로운 시도 또는 추가 실험을 수행해보았나요?**
    - 문제 원인 및 해결 과정을 잘 기록하였는지 확인
    - 프로젝트 평가 기준에 더해 추가적으로 수행한 나만의 시도, 
    실험이 기록되어 있는지 확인
        - 중요! 잘 작성되었다고 생각되는 부분을 캡쳐해 근거로 첨부
        
- [ ]  **4. 회고를 잘 작성했나요?**
    - 주어진 문제를 해결하는 완성된 코드 내지 프로젝트 결과물에 대해
    배운점과 아쉬운점, 느낀점 등이 기록되어 있는지 확인
    - 전체 코드 실행 플로우를 그래프로 그려서 이해를 돕고 있는지 확인
        - 중요! 잘 작성되었다고 생각되는 부분을 캡쳐해 근거로 첨부
        
- [ ]  **5. 코드가 간결하고 효율적인가요?**
    - 파이썬 스타일 가이드 (PEP8) 를 준수하였는지 확인
    - 코드 중복을 최소화하고 범용적으로 사용할 수 있도록 함수화/모듈화했는지 확인
        - 중요! 잘 작성되었다고 생각되는 부분을 캡쳐해 근거로 첨부


# 리뷰어 회고(참고 링크 및 코드 개선 제안)
    # 리뷰어의 회고를 작성합니다.
    # 코드 리뷰 시 참고한 링크가 있다면 링크와 간략한 설명을 첨부합니다.
    # 코드 리뷰를 통해 개선한 코드가 있다면 코드와 간략한 설명을 첨부합니다.
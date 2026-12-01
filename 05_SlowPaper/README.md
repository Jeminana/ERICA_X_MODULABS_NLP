# DeepSeek 논문 읽기 / DeepSeek Paper Review

## 논문 정보 / Paper Information

- **논문 제목:** DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model
- **저자:** DeepSeek-AI (2024)
- **주요 주제:** 다중 헤드 잠재 어텐션 (MLA, Multi-head Latent Attention)과 혼합 전문가 구조 (DeepSeekMoE, Mixture of Experts)
- **논문 링크:** [DeepSeek-V2 (arXiv)](https://arxiv.org/abs/2405.04434v5)

폴더에 있는 [DeepSeek-V2 PDF](2405.04434v5.pdf)를 중심으로 읽었다. V2의 Figure 3은 네 가지 어텐션 구조를 비교한다. DSA의 추론 비용은 [DeepSeek-V3.2의 Figure 3](https://arxiv.org/html/2512.02556v1#S2.F3), R1-Zero의 학습 추이는 [DeepSeek-R1의 Figure 2](https://arxiv.org/html/2501.12948v1#S2.F2)와 [Figure 3](https://arxiv.org/html/2501.12948v1#S2.F3)을 참고했다.

*English: The local DeepSeek-V2 paper is the main reading. Its Figure 3 compares four attention designs. The DSA cost chart comes from DeepSeek-V3.2, and the R1-Zero training charts come from DeepSeek-R1.*

## 논문 개요 / Paper Overview

### 1. 왜 이 논문을 선택했는가? / Why choose this paper?

긴 문맥을 처리할 때 언어 모델이 GPU 메모리를 많이 쓰는 이유와 그 사용량을 줄이는 방법을 이해하기 위해 DeepSeek-V2를 선택했다. 이 논문은 여러 어텐션 구조를 비교하고, MLA를 적용한 모델의 캐시 크기와 생성 처리량을 함께 보고한다.

*English: I chose DeepSeek-V2 to understand why long contexts use so much GPU memory and how to reduce that use. The paper compares attention designs and reports both cache size and generation speed.* [DeepSeek-V2, §§2.1, 3.2.3](https://arxiv.org/html/2405.04434v5#S2.SS1)

### 2. 어떤 연구 분야인가? / What is the research field?

자연어 처리(NLP)에서 대규모 언어 모델(LLM)의 구조와 학습·추론 효율을 연구하는 분야다. V2는 어텐션의 캐시를 줄이는 MLA와 토큰마다 일부 전문가만 사용하는 혼합 전문가 구조(MoE)를 다룬다.

*English: This is natural language processing research on making large language models more efficient to train and run. DeepSeek-V2 uses MLA to shrink the attention cache and a mixture of experts to run only some experts for each token.* [DeepSeek-V2, §2](https://arxiv.org/html/2405.04434v5#S2)

### 3. 어떤 문제가 있었는가? / What was the problem?

표준 MHA는 토큰마다 모든 어텐션 헤드의 키(K)와 값(V)을 캐시에 저장한다. 문맥이 길어질수록 이 캐시가 커져 GPU 메모리를 많이 차지하고, 동시에 처리할 요청 수와 최대 문맥 길이를 제한한다. 모델 규모를 키우면 학습에 필요한 연산량도 늘어난다.

*English: Standard MHA stores a key and a value for every head and token. Long contexts make this cache large, so the GPU can handle fewer requests at once or shorter contexts. Larger models also need more computation to train.* [DeepSeek-V2, §§1, 2.1](https://arxiv.org/html/2405.04434v5#S2.SS1)

### 4. 그 문제를 어떻게 해결하면 좋을까? / How can we solve it?

MLA로 토큰마다 K와 V의 내용 정보를 하나의 작은 잠재 벡터로 압축하고, 위치 정보를 담은 공유 키와 함께 캐시에 저장한다. 피드포워드 층에는 DeepSeekMoE를 적용해 토큰마다 공유 전문가와 선택된 라우팅 전문가만 실행한다. 두 방법은 각각 추론 시 캐시 사용량과 토큰당 연산량을 줄인다.

*English: MLA compresses each token's key and value information into one small vector and stores it with a shared position key. DeepSeekMoE runs the shared experts and only the selected routed experts for each token. These changes reduce cache use and computation.* [DeepSeek-V2, §2](https://arxiv.org/html/2405.04434v5#S2)

### 5. 시도한 결과는 어떠한가? / What were the results?

논문에서 DeepSeek-V2는 DeepSeek 67B 대비 학습 비용을 42.5%, KV 캐시 크기를 93.3% 줄였고, 최대 생성 처리량은 5.76배가 됐다. 전체 2,360억 개 파라미터 중 토큰당 210억 개를 활성화하며 최대 128K 토큰의 문맥을 지원했다.

*English: Compared with DeepSeek 67B, DeepSeek-V2 cut training cost by 42.5% and KV cache size by 93.3%. Its maximum generation throughput was 5.76 times as high. It activated 21 billion of its 236 billion parameters per token and supported contexts up to 128K tokens.* [DeepSeek-V2, 초록 및 Figure 1](https://arxiv.org/html/2405.04434v5#S1)

## DSA / DeepSeek Sparse Attention

### 1. MHA·MQA·GQA·MLA는 K와 V를 어떻게 구성하고 공유하는가? / How do they build and share keys and values?

| 방식 | K·V 구성과 공유 방식 | Simple English |
| --- | --- | --- |
| MHA (Multi-Head Attention) | 각 Q 헤드에 독립적인 K·V 쌍을 둔다. 토큰마다 모든 헤드의 K·V를 캐시에 저장하므로 캐시가 크다. | Each query head has its own key and value. The cache stores all of them. |
| MQA (Multi-Query Attention) | 모든 Q 헤드가 토큰당 하나의 K·V 쌍을 공유한다. 같은 헤드 차원을 기준으로 MHA보다 캐시가 작다. | All query heads share one key and one value per token, which makes the cache smaller. |
| GQA (Grouped-Query Attention) | Q 헤드를 여러 그룹으로 나누고, 같은 그룹의 헤드끼리 K·V 한 쌍을 공유한다. 캐시 크기는 보통 MHA와 MQA 사이다. | Each group of query heads shares a key and a value. Its cache is usually between MHA and MQA in size. |
| MLA (Multi-head Latent Attention) | 토큰의 K·V 내용 정보를 저차원 잠재 벡터 하나로 공동 압축한다. 헤드별 내용 K와 V는 이 벡터에 서로 다른 투영을 적용해 얻을 수 있다. 캐시에는 공유 잠재 벡터와 별도의 공유 RoPE 키를 저장한다. | All heads share a small compressed vector. Each head can use it to form its own content key and value. The cache also stores a shared RoPE key for position. |

[DeepSeek-V2, §2.1, Figure 3 및 Table 1](https://arxiv.org/html/2405.04434v5#S2.SS1)

### 2. MLA에서 DSA로 구조가 어떻게 바뀌었고, 왜 필요한가? / What changed from MLA to DSA, and why?

기존의 밀집 MLA에서 각 쿼리는 압축된 KV 캐시를 사용해 현재 위치까지의 모든 토큰에 어텐션을 수행한다. DSA는 MLA의 압축 표현을 유지하면서 가벼운 점수 계산 모듈인 *lightning indexer*를 추가한다. 인덱서가 쿼리마다 참조 가능한 토큰의 관련도 점수를 매기면, 본 어텐션은 점수가 높은 최대 2,048개 위치의 KV 항목만 읽는다. 선택된 위치는 그 쿼리의 모든 헤드가 공유한다.

문맥이 길어지면 MLA로 토큰당 캐시 크기를 줄여도 전체 토큰을 비교하는 비용은 커진다. 길이가 `L`인 시퀀스에서 DSA는 본 어텐션의 연산량을 `O(L²)`에서 `O(Lk)`로 줄인다. `k`는 선택하는 토큰 수다. 인덱서는 여전히 모든 후보의 점수를 계산해 전체 복잡도가 `O(L²)`이지만, 토큰 쌍마다 수행하는 계산은 훨씬 가볍다.

*English: Dense MLA uses a compressed KV cache and attends to every token it can see. DSA keeps the compressed cache and adds a small scorer. For each query, the main attention reads only the top-scoring tokens, up to 2,048. All heads for that query share the selected positions. This cuts the work of the main attention on long contexts. The scorer still checks all candidates, but each check is much cheaper.* [DeepSeek-V3.2, §§2.1, 2.3](https://arxiv.org/html/2512.02556v1#S2)

### 3. Figure 3의 prefill과 decoding 비용 차이는 어떻게 변하는가? / How does the cost gap change in Figure 3?

Figure 3은 H800 GPU에서 추정한 **백만 토큰당 비용**을 토큰 위치에 따라 보여준다. 두 모델의 비용 차이는 문맥이 짧을 때 작고, 토큰 위치가 뒤로 갈수록 커진다.

- **Prefill(입력 처리)**에서 DeepSeek-V3.1-Terminus의 비용은 뒤쪽 토큰일수록 더 빠르게 오른다. 각 입력 토큰이 앞선 토큰을 모두 참조하기 때문이다. DeepSeek-V3.2는 본 어텐션이 읽는 토큰 수를 제한하므로 비용이 더 완만하게 오른다.
- **Decoding(출력 생성)**에서도 DeepSeek-V3.1-Terminus는 토큰을 하나 생성할 때마다 길어진 문맥의 KV 항목을 읽어 비용이 크게 오른다. DeepSeek-V3.2는 긴 문맥에서도 본 어텐션이 읽는 KV 항목 수가 제한돼 비용 증가가 훨씬 작다. 긴 문맥에서 두 모델의 절대 비용 차이는 prefill보다 decoding에서 더 크다.

*English: The chart shows estimated cost per million tokens on H800 GPUs. The two models are close at short contexts, and the gap grows at later positions. During prefill, dense attention does more work for each later input token. During decoding, it reads more cached entries for every new token. DeepSeek-V3.2 limits how many entries its main attention reads, so its cost grows more slowly in both stages. The dollar gap is larger in decoding at long contexts.* [DeepSeek-V3.2, §2.3 및 Figure 3](https://arxiv.org/html/2512.02556v1#S2.F3)

## GRPO / Group Relative Policy Optimization

### 1. 왜 같은 문제에 대해 답변을 여러 번 생성하는가? / Why sample several answers to the same question?

같은 문제에서 나온 여러 답변의 보상을 비교해 어느 답변이 상대적으로 좋은지 학습하기 위해서다. GRPO는 각 답변의 보상에서 그룹 평균을 빼고 그룹 표준편차로 나눠 상대적 이점(advantage)을 계산한다. 평균보다 보상이 높은 답변은 더 자주 생성하도록, 낮은 답변은 덜 생성하도록 모델을 업데이트한다. 그룹의 보상을 기준으로 삼으므로 별도의 가치 추정 모델(critic)이 필요 없다.

*English: GRPO scores several answers to the same question and compares each score with the group average. It uses the group's standard deviation to scale the difference. The model learns to produce higher-scoring answers more often. The group provides a baseline, so a separate critic model is unnecessary.* [DeepSeek-V2, §4.2](https://arxiv.org/html/2405.04434v5#S4.SS2) · [DeepSeek-R1, §2.2.1](https://arxiv.org/html/2501.12948v1#S2.SS2.SSS1)

### 2. DeepSeek-R1-Zero는 보상을 어떻게 설계했고, 왜 그 방식을 선택했는가? / How and why did DeepSeek-R1-Zero design its rewards?

- **정확도 보상**은 수학 문제의 최종 답을 정답과 비교하거나, 코드를 실행해 정해진 테스트를 통과하는지 확인한다.
- **형식 보상**은 추론 과정이 `<think>`와 `</think>` 사이에 있는지 검사한다. 출력 구조를 확인하면서 모델이 풀이 전략을 탐색할 수 있게 했다.

수학과 코딩에서는 이런 규칙으로 결과를 직접 검증할 수 있다. 연구진은 대규모 강화학습에서 모델이 신경망 채점기의 허점을 이용해 보상만 높이는 현상(reward hacking)을 우려했다. 채점기를 다시 학습하면 자원과 절차도 추가되므로 규칙 기반 보상을 선택했다.

*English: An accuracy reward checks the final math answer or runs code tests. A format reward checks that the reasoning is inside the think tags. These rules make the results easy to verify and leave the solving strategy open. The researchers wanted to reduce the risk of the model gaming a learned scorer and avoid the cost of retraining it.* [DeepSeek-R1, §§2.2.2–2.2.3](https://arxiv.org/html/2501.12948v1#S2.SS2.SSS2)

### 3. Figure 2와 Figure 3에서 정답률과 응답 길이는 어떻게 변했는가? / How did accuracy and response length change?

- **Figure 2의 정답률**은 강화학습이 진행되면서 전반적으로 상승했다. AIME 2024의 단일 응답 정답률(pass@1)은 15.6%에서 71.0%로 올랐다. 모델이 풀이 예시로 지도 미세조정(SFT)을 먼저 거치지 않고도 강화학습으로 수학 문제를 더 잘 풀게 됐음을 보여 준다.
- **Figure 3의 응답 길이**는 학습 데이터에서 평균적으로 수백 토큰 수준에서 수천 토큰 수준으로 늘었다. 모델이 답을 내기 전에 더 많은 토큰을 써서 풀이를 전개했다는 뜻이다. 논문은 풀이를 다시 점검하거나 다른 접근을 시도하는 사례도 보고했다.

*English: In Figure 2, single-answer accuracy on AIME 2024 rose from 15.6% to 71.0%. Reinforcement learning improved math performance without a supervised fine-tuning step first. In Figure 3, average training response length grew from hundreds to thousands of tokens. The model used more tokens to work through problems, and the paper reports examples of checking earlier steps and trying other approaches.* [DeepSeek-R1, §2.2.4, Figures 2–3](https://arxiv.org/html/2501.12948v1#S2.SS2.SSS4)

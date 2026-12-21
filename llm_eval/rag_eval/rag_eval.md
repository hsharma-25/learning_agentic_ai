# Evaluating a RAG Chatbot

## Step 1: Component level evaluation
- Evaluate each component in the pipeline separately
- Retriever results -> evaluate retrieved context
- Generator results -> evaluate generated answer separately

### Retriever Evaluation
- Metrics / failure points of retriever: precision, recall
- Precision: out of all the retrieved results, how many can correctly answer the query
- Recall: out of all the relevant chunks, how many were retrieved
- Ideally, recall and precision should be high
- Be careful of the tradeoff between precision and recall as increasing one usually decreases the other
- These two are reference based evals

## Step 2: Pipeline evaluation
- Evaluate the rag pipeline based on the rag evaluation triad
- Metrics include: context relevance, faithfulness, answer relevance
- **Context Relevance**: is the retrieved context relevant in answering the user's query
- **Faithfulness**: did the generator answer from the context or did it hallucinate 
- **Answer relevance**: does the final answer correctly answer the initial question

## Step 3: Application level evaluation
- Evaluate the whole application as a deliverable
- Metrics: correctness, completeness, style, safety, operations
- **Correctness**: is the answer correct
- **Completeness**: does the answer completely answer the query
- **Style**: does the language of the answer match with the intended tone
- **Safety**: check for any losse ends that might lead to jailbreaking, PII leaks or for toxicity(hate speech, etc.) in the generated answer
- **Operations**: latency, cost per query and token expenditure

## Step 4: Regression
- Running the complete evaluation suite(all the steps discussed above) for the application

## Monitor the application in prod
- Collect and compute metrics for the application in production
- **Captured**: log real time latency, cost  or likes dislikes by the user
- **Computed**: check real time faithfulness metric
- **Drift**: check and alert if metrics deteriorate constantly
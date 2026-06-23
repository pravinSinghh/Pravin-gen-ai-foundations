A1) 
Dot product similarity between Sentence 1 and Sentence 2 exceeds zero despite the fact that "light" is completely semantically different in these sentences. 
This happens because the Bag-of-Words model considers words' occurrences, not context. 
Since there is a common word, the vectorizer calculates these sentences' mathematical similarity regardless of the fact that their meanings are entirely different.

A2) 
Bag-of-Words method faces the critical drawback of losing word order, grammar and context altogether. 
Words become vectors of frequencies that cannot be differentiated into various meanings of the same word. 
This may cause irrelevant results for search engines and chatbots. 
The linguistic feature that gets lost is contextual semantics, which is crucial for understanding human language.

A3)
Modern Large Language Models, such as GPT and LLaMA, tackle this challenge using context-based embeddings acquired via self-attention mechanism.
In Masked Self-Attention, each word can examine other words around it before being represented by vector. 
As a result, word "light" is represented with a different vector in case of its occurrence in connection with healthy snacks and another one – in connection with illumination.

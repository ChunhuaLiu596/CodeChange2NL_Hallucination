Here is the annotated samples for two datasets. 
- codereviewer-test-263-annotated.xlsx for code reviewer dataset 
- commitbench-test-268-annotated.xlsx for commitbench dataset

The `msg_generated (M)` is the model generation that we evaluate on. 

The `msg_generator_model` is our fine-tuned model (Qwen2.5 Qwen2.5-7B-Instruct,  LLaMA3.1-8B-Instruct, or CCT5) that we used to generate the messages. 

The hallu_label column is the label: 
- 1: halluciation
- 0: no halluciation
- 2: unsure 


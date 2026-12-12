# CS5090Project2
Repo for Project of CS5090
note: data file two big to upload via normal means

requiremnts:
torch
langchain_community 
tiktoken 
langchainhub 
chromadb 
langchain 
langgraph
langchain-text-splitters
langchain-huggingface
loguru
pydantic

Steps to Reproduce
1. Create folder in Google Drive with below structure
Project2(folder)
  data(folder)
  example_data(folder, from github)
  prompts(folder, content from github

2. Download dataset used from: https://github.com/facebookresearch/CRAG/blob/main/docs/dataset.md
   2a. click on Task #1 under "Download CRAG Data"
3. Run the model notebooks in Google Colab with L4 GPU from start to finish
4. run the evaluation model notebook in Google Colab(preferebly gpu)
5. bring the evaluations CVSs to a sheets environment or somewhere you can edit them
6. Adjust scores that have no value in accordance with to the template.py in prompt folder
7. tally up values(used AI to not have to parse score column)
8. Done

Note: just realized I had not changed what the embedding models takes as an input, it currently takes page_snippet which is a summary of the page and not the full page
This was used for testing and I had forgot to change it to grab the full page using the page_url key, this is an oversight and may well have affected the results of the models, mainly the Self RAG and proposed model

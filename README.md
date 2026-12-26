
image(20261226-100659).webp
LeetCode 160 – Intersection of Two Linked Lists
Easy Two Pointers

Python Solution

class Solution:
    def getIntersectionNode(self, headA: ListNode, headB: ListNode) -> Optional[ListNode]:
        a = headA
        b = headB

        while a != b:
            a = a.next if a else headB
            b = b.next if b else headA

        return a

Explanation
Initialize two pointers, a and b, at the beginning of each linked list.

Move both pointers one node at a time.

When a pointer reaches the end, redirect it to the other linked list's head.

If the lists intersect, both pointers eventually meet at the intersection node.

If they do not intersect, both become None.

Example
List A: 4 → 1 → 8 → 4 → 5
List B: 5 → 6 → 1 → 8 → 4 → 5

Intersection: Node 8
Complexity Analysis
Complexity

Value

Time

O(m + n)

Space

O(1)

Interview Concepts
Linked Lists

Two Pointers

Pointer Switching

Reference Comparison

Important: Compare nodes using a == b, not their values. The intersection means both pointers reference the exact same node.

# 💫 About Me

## 👨‍💻 About Me

**🔭 I’m currently building Machine Learning and Generative AI applications**<br>
**🌱 I’m currently exploring Deep Learning, NLP, Computer Vision, and LLMs**<br>
**👯 I’m interested in collaborating on ML/AI projects**<br>
**💬 Ask me about Python, Machine Learning, and Generative AI**<br>
**💼 AI/ML Training & Internship Experience at iHub-Data | IIIT Hyderabad**<br>
**🎓 B.Tech in Electronics & Communication Engineering**<br>
**⚡ I enjoy building practical AI solutions and intelligent systems**


## 🌐 Socials:
[![Facebook](https://img.shields.io/badge/Facebook-%231877F2.svg?logo=Facebook&logoColor=white)](https://facebook.com/Mymudh Shaik) [![Instagram](https://img.shields.io/badge/Instagram-%23E4405F.svg?logo=Instagram&logoColor=white)](https://instagram.com/_mymudhh_) [![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://linkedin.com/in/https://www.linkedin.com/in/mymudh-shaik-9b8726353/) [![Codepen](https://img.shields.io/badge/Codepen-000000?logo=codepen&logoColor=white)](https://codepen.io/500100) [![email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:mymudhh@gmail.com) 

# 🧰 Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=matplotlib&logoColor=white) ![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge) ![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white) ![Keras](https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white) ![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white) ![Dlib](https://img.shields.io/badge/Dlib-008000?style=for-the-badge) ![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white) ![Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white) ![Anthropic](https://img.shields.io/badge/Anthropic-191919?style=for-the-badge) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white) ![LlamaIndex](https://img.shields.io/badge/LlamaIndex-7B61FF?style=for-the-badge) ![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=for-the-badge) ![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6B35?style=for-the-badge) ![RAG](https://img.shields.io/badge/RAG-6C5CE7?style=for-the-badge) ![Embeddings](https://img.shields.io/badge/Embeddings-6366F1?style=for-the-badge) ![AI Agents](https://img.shields.io/badge/AI%20Agents-7C3AED?style=for-the-badge) ![Tool Calling](https://img.shields.io/badge/Tool%20Calling-2563EB?style=for-the-badge) ![Prompt Engineering](https://img.shields.io/badge/Prompt%20Engineering-9333EA?style=for-the-badge) ![Fine Tuning](https://img.shields.io/badge/Fine--Tuning-E11D48?style=for-the-badge) ![PEFT](https://img.shields.io/badge/PEFT-0891B2?style=for-the-badge) ![LoRA](https://img.shields.io/badge/LoRA-0F766E?style=for-the-badge) ![QLoRA](https://img.shields.io/badge/QLoRA-15803D?style=for-the-badge) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white) ![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white) ![Dash](https://img.shields.io/badge/Dash-008DE4?style=for-the-badge&logo=plotly&logoColor=white) ![REST API](https://img.shields.io/badge/REST%20API-009688?style=for-the-badge) ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=black) ![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white) ![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=black) ![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge&logo=visual-studio-code&logoColor=white) ![PyCharm](https://img.shields.io/badge/PyCharm-000000?style=for-the-badge&logo=pycharm&logoColor=white) ![Anaconda](https://img.shields.io/badge/Anaconda-44A833?style=for-the-badge&logo=anaconda&logoColor=white)

---
[![](https://visitcount.itsvg.in/api?id=Mymudh&icon=0&color=0)](https://visitcount.itsvg.in)

<!-- Proudly created with GPRM ( https://gprm.itsvg.in ) -->



GIVE ME THE SUM PROFESIONAL AND ADVANCED
I recommend a clean, professional, advanced AI/ML Engineer GitHub profile with a concise About Me section and categorized technical skills. This version removes unnecessary repetition while retaining your important advanced technologies.

Updated GitHub Profile README























My recommendation
Your GitHub profile should communicate three major strengths:

AI/ML Engineering – Machine Learning, Deep Learning, NLP and Computer Vision.

Generative AI Engineering – LLMs, RAG, AI Agents, Fine-Tuning and Agentic AI.

Deployment & Backend – FastAPI, Django, Docker, AWS and REST APIs.

This positioning is stronger for AI Engineer, ML Engineer and Generative AI Engineer internship applications.





⋮⋮⋮⋮

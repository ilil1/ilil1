![AI Engineer · Backend / Infra](https://raw.githubusercontent.com/ilil1/ilil1/01849ddf3b9729d020372eec0b274278f27296a4/assets/ai-engineer-banner.svg)

#  Kim geon woo

5년 차 소프트웨어 엔지니어로 보안 가드레일이 내재화된 AI Agent 와 지속적인 성능 개선을 위한 LLMOps 구축까지 AI 서비스를 설계·개발했습니다.  
Evals로 LLM의 응답 품질 평가, Observability 로써 Tracing 및 Monitoring을 하는 Closed-loop LLMOps를 설계 및 구현했습니다.  
AWS EKS 클러스터와 노드·네트워크 구성, Kustomize·Helm·Argo CD·Argo Rollouts 을 활용한 GitOps·Canary 운영 자동화를 구축했습니다.    
데이터 특성에 맞는 DB 선정·스키마 설계, 확장 가능한 프론트·백엔드 어플리케이션 아키텍처 설계 역량을 갖추고 있습니다.  
EDA부터 ML/DL 모델 학습, LoRA 기반 LLM 파인튜닝까지 개인 프로젝트와 공부로 경험하며 AI 모델 개발에 대한 역량을 넓히고 있습니다.  
최근에는 개인 프로젝트에서 MLOps를 학습하며 머신러닝·딥러닝 모델의 배포·운영 인프라를 구축하고 있습니다.   

# Project

### 1. AI Agent 를 활용한 **정부지원사업 탐색·신청 관리 플랫폼 고도화**

(2026.9.20 ~ 2026.10.15)

- **프로젝트 원본 링크 :** [https://github.com/ilil1/SKN34-4th-1Team](https://github.com/ilil1/SKN34-4th-1Team)  
- 마이크로서비스(MSA) 기반 시스템 아키텍처 및 프로젝트 디렉터리 구조 설계·구현.
- Kubernetes 리소스 설계, HPA·Cluster Autoscaler 기반 Pod·노드 자동 확장 및 영속 스토리지 구성.
- AWS EKS 클러스터·노드 구축 및 VPC·서브넷·NAT Gateway 등 네트워크와 IAM 역할·권한 구성.
- GitHub Actions 기반 CI 및 Argo CD 기반 GitOps 배포 자동화와 Helm·Kustomize를 활용한 Kubernetes 배포 구성 관리.
- Argo Rollouts·Prometheus·Grafana 기반 Canary 배포 및 서비스 품질 모니터링과 장애 복구 자동화 구축   
- NeMo Guardrails로 다양한 보안 정책을 통합 관리, 직·간접 프롬프트 인젝션 방어, Agent 도구 호출·응답 및 LLM 입출력 검증 구현.
- Presidio 기반 개인정보 탐지·마스킹 통합 관리 및 한국어 AI 모델(KoMask)을 활용한 이름·상세 주소·계좌번호 탐지와 오탐 개선.   
- LLM Evaluation Engine 구현 및 Prefect 기반 Evaluation Pipeline·Runner 구축.    
- Ops-service 운영 API와 Langfuse·Prefect·DeepEval를 연동해 LLM 응답 품질 평가·추적·관리 체계인 LLMOps를 구축.  
- 사용자 의도를 분석해 업무 기능을 연결하는 LLM 기반 라우팅과 Human-in-the-loop를 설계·구현.  

#### 사용 기술

- **AI 에이전트:** LangChain, LangGraph, MCP, Presidio, NeMo Guardrails, OpenAI API
- **검색:** Elasticsearch(Nori/BM25), Qdrant
- **LLMOps:** Langfuse, Prefect, DeepEval, OpenTelemetry
- **Infra & Cloud:** AWS (EKS, ECR, EC2, EBS), Terraform, Docker, Kubernetes, Helm, Kustomize

<details>
<summary>전체 사용 기술 보기</summary>

| 영역 | 적용 기술 |
|---|---|
| AI 에이전트 | LangChain, LangGraph, MCP, Presidio, NeMo Guardrails, OpenAI API |
| LLMOps | Langfuse, Prefect, DeepEval, OpenTelemetry |
| Infra & Cloud | AWS (EKS, ECR, EC2, EBS), Terraform, Docker, Kubernetes, Helm, Kustomize |
| CI/CD | GitHub Actions, Argo CD, Argo Rollouts, AWS (CodeBuild) |
| 백엔드 | FastAPI, Django, Spring Boot, Mybatis, Flyway |
| 데이터 저장·검색 | MySQL, Elasticsearch(Nori/BM25), Qdrant |
| 캐시·비동기 처리 | Redis, RabbitMQ |
| 프론트엔드 | React, Redux, React Hooks, Zod, Tailwind, React Router |
| 모바일 | React Native, Firebase App Distribution |

</details>

### 2. AI Agent 를 활용한 **정부지원사업 탐색·신청 관리 플랫폼**

(2026.9.2 ~ 2026.9.17)

- **프로젝트 원본 링크 :** [https://github.com/ilil1/SKN34-3rd-1Team](https://github.com/ilil1/SKN34-3rd-1Team)  
- Elasticsearch(Nori·BM25)와 Qdrant(vector DB) hybrid 검색에 RRF와 LLM Reranking을 적용한 맞춤 공고 검색 기능 구현.
- Qdrant(Vector DB) 기반 원문 청크 검색과 인용 검증을 적용한 공고 상세 질문 RAG 응답 기능 구현.
- LangGraph 기반 ReAct 스타일의 Planning·Tool Calling Loop와 대화 Context·요청 단위 Memory를 활용한 Agent 구현.
- 시스템 아키텍처 및 디렉토리 구조와 백엔드의 레이어드 아키텍처와 프론트엔드의 클린아키텍처와 MVVM / Flux 패턴 설계.  
- Vercel 기반 Web 및 AWS CodeBuild·ECR·SSM 기반 백엔드 CD 파이프라인 구축.
- AWS EC2·RDS의 프라이빗 서브넷 배치 및 CloudFront·Nginx 라우팅·NAT Gateway 외부 통신 구성.

#### 사용 기술

- **AI 에이전트:** LangChain, LangGraph, MCP, OpenAI API
- **검색:** Elasticsearch(Nori/BM25), Qdrant
- **Infra & Cloud:** AWS (EC2, RDS, ECR), Docker, Docker Compose

<details>
<summary>전체 사용 기술 보기</summary>

| 영역 | 적용 기술 |
|---|---|
| AI 에이전트 | LangChain, LangGraph, MCP, OpenAI API |
| Infra & Cloud | AWS (EC2, RDS, ECR), Docker, Docker Compose |
| CI/CD | GitHub Actions, AWS (CodeBuild) |
| 백엔드 | FastAPI, Spring Boot, Mybatis, Flyway |
| 데이터 저장·검색 | MySQL, Elasticsearch(Nori/BM25), Qdrant |
| 캐시·비동기 처리 | Redis, RabbitMQ |
| 프론트엔드 | React, Redux, React Hooks, Zod, Tailwind, React Router |

</details>

# Tech Stack

| 영역 | 적용 기술 |
|---|---|
| Language | Python, Kotlin, Java, Dart, Swift, JavaScript  |
| AI 에이전트 | LangChain, LangGraph, MCP, Presidio, NeMo Guardrails |
| AI 평가·모니터링 | Langfuse, Langsmith, DeepEval, OpenTelemetry Wandb, MLflow, Prometheus, Grafana |
| 워크플로 오케스트레이션 | Apache Airflow, Prefect |
| ML/DL 및 Model | Scikit_Learn, PyTorch, Fine-tuning, Huggingface, Dvc |
| Data Analytics | NumPy, Pandas, Matplotlib, Seaborn, Kaggle |
| 백엔드 | FastAPI, Spring Boot, Laravel, Django |
| Infra & Cloud | AWS (EKS, EC2, Lambda, S3, RDS), Terraform, Runpod, Docker, Docker-Compose, Kubernetes, Helm, Kustomize |
| CI/CD | GitHub Actions, CircleCI, Fastlane, Argo CD, Argo Rollouts |
| 데이터 저장·검색 | MySQL, Elasticsearch(Nori/BM25), Qdrant, neo4j, BigQuery |
| 캐시·비동기 처리 | Redis, RabbitMQ |
| 프론트엔드 | React, Vue.js |
| 모바일 | Android, iOS, Flutter |
| Firebase Service | Firebase App Distribution, Firebase Cloud Messaging (FCM), Firebase Analytics, Firebase Crashlytics |




# SNS

<a href="https://velog.io/@ilil1"><img src="https://img.shields.io/badge/Tech%20Blog-11B48A?style=flat-square&logo=Vimeo&logoColor=white&link=https://velog.io/@ilil1"/></a>

<!--
**ilil1/ilil1** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->

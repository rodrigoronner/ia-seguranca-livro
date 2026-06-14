# AI Applied to Information Security
# Inteligência Artificial Aplicada à Segurança da Informação

**Author / Autor:** Rodrigo Tertulino | **Publisher / Editora:** Amazon KDP

---

**Read in:** [English](#english) | [Português](#português)

---

## English

### About

This repository contains the practical materials for the book *AI Applied to Information Security*: lab notebooks ready to run on Google Colab and the datasets required for Lab 1.

### Repository Structure

```
├── data/                                          # Shared datasets (both editions)
│   ├── ddos.csv                                   # Balanced CICIDS-2017 sample — DDoS + BENIGN
│   └── scan.csv                                   # Balanced CICIDS-2017 sample — PortScan + BENIGN
│
├── en/                                            # English edition
│   └── labs/
│       ├── Lab1_Network_Classifier.ipynb          # Network traffic classifier — Random Forest + SHAP
│       ├── Lab3_IOC_Triage.ipynb                  # Automated IOC triage via VirusTotal API
│       ├── Lab4_Ethics_Assessment.ipynb           # Ethics assessment model report (reference)
│       └── Lab4_Ethics_Assessment.docx            # Same report in Word format
│
└── pt-br/                                         # Portuguese edition
    └── laboratorios/
        ├── Lab1_Classificador_Rede.ipynb
        ├── Lab3_Triagem_IOCs.ipynb
        ├── Lab4_Avaliacao_Etica.ipynb
        └── Lab4_Avaliacao_Etica.docx
```

### Labs

#### Lab 1 — Network Traffic Classifier (Chapter 10)
Builds a complete Machine Learning pipeline for network traffic classification using the CIC-IDS-2017 dataset. Covers preprocessing, Random Forest training, confusion matrix evaluation, and prediction interpretation with SHAP values.

**Tools:** Google Colab, scikit-learn, SHAP
**Dataset:** `data/ddos.csv` and `data/scan.csv` (balanced samples of 10,000 records each)

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rodrigoronner/ia-seguranca-livro/blob/main/en/labs/Lab1_Network_Classifier.ipynb)

---

#### Lab 2 — Malware Analysis with MalwareBazaar and Any.Run (Chapter 10)
Static and dynamic analysis of a real Emotet malware sample. Conducted entirely in the browser with no coding: the reader uses MalwareBazaar to examine metadata and Any.Run to run the sample in a sandbox and map behaviors to MITRE ATT&CK techniques.

**Tools:** MalwareBazaar, Any.Run (free accounts)
**Notebook:** not applicable — web platform activity

---

#### Lab 3 — Automated IOC Triage via VirusTotal API (Chapter 10)
Builds a Python script that receives a list of hashes, IPs, and suspicious domains, queries the public VirusTotal API for each, and produces a report classifying each IOC as CRITICAL, MALICIOUS, SUSPICIOUS, or CLEAN.

**Tools:** Google Colab, VirusTotal API (free account — 500 req/day)
**Prerequisite:** VirusTotal API key (free at [virustotal.com](https://www.virustotal.com))

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rodrigoronner/ia-seguranca-livro/blob/main/en/labs/Lab3_IOC_Triage.ipynb)

---

#### Lab 4 — Ethics and Compliance Assessment (Chapter 10)
The reader writes an ethics and compliance assessment report covering the three systems built in Labs 1, 2, and 3, applying the Chapter 9 criteria (ethical risks, responsible AI principles, data protection laws, AI Act, and governance). This repository provides a **completed model report** as a reference — consult it only after finishing your own assessment.

**Available formats:** `.ipynb` and `.docx`

---

### Dataset (Lab 1)

The files `data/ddos.csv` and `data/scan.csv` are balanced samples extracted from the **CIC-IDS-2017** (Canadian Institute for Cybersecurity), containing 10,000 records each (5,000 BENIGN + 5,000 attack). The full dataset (>400 MB) is available at [unb.ca/cic/datasets/ids-2017.html](https://www.unb.ca/cic/datasets/ids-2017.html).

### How to Use the Notebooks

1. Go to [colab.research.google.com](https://colab.research.google.com)
2. Click **File > Open notebook > GitHub**
3. Paste this repository URL
4. Select the desired notebook

Or click the **Open in Colab** buttons above.

### Book Chapters

| Ch. | Title |
|-----|-------|
| 1 | Foundations of Artificial Intelligence for Security Professionals |
| 2 | Machine Learning in Network Threat Detection |
| 3 | Offensive AI: How Adversaries Use Artificial Intelligence |
| 4 | AI-Assisted Malware Analysis |
| 5 | Cloud Threat Detection with AI |
| 6 | The Modern AI-Powered SOC |
| 7 | Network Anomaly Detection with Machine Learning |
| 8 | Adaptive Defense and Automated Incident Response |
| 9 | Ethics, Risks, and Regulation of AI in Security |
| 10 | Practical Cases and Labs |

### License

The notebooks and materials in this repository are made available for educational use accompanying the book. Commercial redistribution is not permitted.

---

## Português

### Sobre

Este repositório contém os materiais práticos do livro *Inteligência Artificial Aplicada à Segurança da Informação*: notebooks dos laboratórios prontos para execução no Google Colab e os datasets necessários para o Lab 1.

### Estrutura do Repositório

```
├── data/                                          # Datasets compartilhados (ambas as edições)
│   ├── ddos.csv                                   # Amostra balanceada CICIDS-2017 — DDoS + BENIGN
│   └── scan.csv                                   # Amostra balanceada CICIDS-2017 — PortScan + BENIGN
│
├── en/                                            # Edição em inglês
│   └── labs/
│       ├── Lab1_Network_Classifier.ipynb
│       ├── Lab3_IOC_Triage.ipynb
│       ├── Lab4_Ethics_Assessment.ipynb
│       └── Lab4_Ethics_Assessment.docx
│
└── pt-br/                                         # Edição em português
    └── laboratorios/
        ├── Lab1_Classificador_Rede.ipynb          # Classificador de tráfego — Random Forest + SHAP
        ├── Lab3_Triagem_IOCs.ipynb                # Triagem automatizada de IOCs via VirusTotal API
        ├── Lab4_Avaliacao_Etica.ipynb             # Relatório modelo de avaliação ética (referência)
        └── Lab4_Avaliacao_Etica.docx              # Mesmo relatório em formato Word
```

### Laboratórios

#### Lab 1 — Classificador de Tráfego de Rede (Capítulo 10)
Constrói um pipeline completo de Machine Learning para classificação de tráfego de rede usando o dataset CIC-IDS-2017. Cobre pré-processamento, treinamento com Random Forest, avaliação por matriz de confusão e interpretação das predições com SHAP values.

**Ferramentas:** Google Colab, scikit-learn, SHAP
**Dataset:** `data/ddos.csv` e `data/scan.csv` (amostras balanceadas de 10.000 registros cada)

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rodrigoronner/ia-seguranca-livro/blob/main/pt-br/laboratorios/Lab1_Classificador_Rede.ipynb)

---

#### Lab 2 — Análise de Malware com MalwareBazaar e Any.Run (Capítulo 10)
Análise estática e dinâmica de uma amostra real de malware da família Emotet. Conduzido inteiramente no navegador, sem código: o leitor usa o MalwareBazaar para examinar metadados e o Any.Run para executar a amostra em sandbox e mapear os comportamentos para as técnicas do MITRE ATT&CK.

**Ferramentas:** MalwareBazaar, Any.Run (contas gratuitas)
**Notebook:** não se aplica — atividade baseada em plataformas web

---

#### Lab 3 — Triagem Automatizada de IOCs via VirusTotal API (Capítulo 10)
Constrói um script Python que recebe uma lista de hashes, IPs e domínios suspeitos, consulta a API pública do VirusTotal para cada um e produz um relatório classificando cada IOC como CRITICO, MALICIOSO, SUSPEITO ou LIMPO.

**Ferramentas:** Google Colab, VirusTotal API (conta gratuita — 500 req/dia)
**Pré-requisito:** chave de API do VirusTotal (gratuita em [virustotal.com](https://www.virustotal.com))

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rodrigoronner/ia-seguranca-livro/blob/main/pt-br/laboratorios/Lab3_Triagem_IOCs.ipynb)

---

#### Lab 4 — Avaliação Ética e de Conformidade (Capítulo 10)
O leitor redige um relatório de avaliação ética e de conformidade cobrindo os três sistemas construídos nos Labs 1, 2 e 3, aplicando os critérios do Capítulo 9 (riscos éticos, princípios de IA responsável, LGPD/GDPR/AI Act e governança). Este repositório disponibiliza um **relatório modelo preenchido** como referência — consulte-o somente após concluir sua própria avaliação.

**Formatos disponíveis:** `.ipynb` e `.docx`

---

### Dataset (Lab 1)

Os arquivos `data/ddos.csv` e `data/scan.csv` são amostras balanceadas extraídas do **CIC-IDS-2017** (Canadian Institute for Cybersecurity), contendo 10.000 registros cada (5.000 BENIGN + 5.000 de ataque). O dataset completo (>400 MB) está disponível em [unb.ca/cic/datasets/ids-2017.html](https://www.unb.ca/cic/datasets/ids-2017.html).

### Como Usar os Notebooks

1. Acesse [colab.research.google.com](https://colab.research.google.com)
2. Clique em **Arquivo > Abrir notebook > GitHub**
3. Cole o endereço deste repositório
4. Selecione o notebook desejado

Ou clique diretamente nos botões **Abrir no Colab** acima.

### Capítulos do Livro

| Cap. | Título |
|------|--------|
| 1 | Fundamentos de Inteligência Artificial para Profissionais de Segurança |
| 2 | Machine Learning na Detecção de Ameaças em Redes |
| 3 | IA Ofensiva: Como Adversários Utilizam Inteligência Artificial |
| 4 | Análise de Malware Assistida por Inteligência Artificial |
| 5 | Detecção de Ameaças em Ambientes de Nuvem com IA |
| 6 | O SOC Moderno Potencializado por Inteligência Artificial |
| 7 | Detecção de Anomalias em Redes com Machine Learning |
| 8 | Defesa Adaptativa e Resposta Automatizada a Incidentes |
| 9 | Ética, Riscos e Regulação de Inteligência Artificial em Segurança |
| 10 | Casos Práticos e Laboratórios |

### Licença

Os notebooks e materiais deste repositório são disponibilizados para uso educacional, acompanhando o livro. Redistribuição comercial não é permitida.

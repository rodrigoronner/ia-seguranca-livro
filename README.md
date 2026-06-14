# Inteligência Artificial Aplicada à Segurança da Informação

**Autor:** Rodrigo Tertulino  
**Publicado via:** Amazon KDP

Este repositório contém os materiais práticos do livro *Inteligência Artificial Aplicada à Segurança da Informação*: notebooks dos laboratórios prontos para execução no Google Colab e os datasets necessários para o Lab 1.

---

## Estrutura do Repositório

```
├── laboratorios/
│   ├── Lab1_Classificador_Rede.ipynb     # Classificador de tráfego com Random Forest e SHAP
│   ├── Lab3_Triagem_IOCs.ipynb           # Triagem automatizada de IOCs via VirusTotal API
│   ├── Lab4_Avaliacao_Etica.ipynb        # Relatório modelo de avaliação ética (referência)
│   └── Lab4_Avaliacao_Etica.docx         # Mesmo relatório em formato Word
└── data/
    ├── ddos.csv                           # Amostra balanceada do CICIDS-2017 — tráfego DDoS e BENIGN
    └── scan.csv                           # Amostra balanceada do CICIDS-2017 — tráfego PortScan e BENIGN
```

---

## Laboratórios

### Lab 1 — Classificador de Tráfego de Rede (Capítulo 10)
Constrói um pipeline completo de Machine Learning para classificação de tráfego de rede usando o dataset CIC-IDS-2017. O notebook cobre pré-processamento, treinamento com Random Forest, avaliação por matriz de confusão e interpretação das predições com SHAP values.

**Ferramentas:** Google Colab, scikit-learn, SHAP  
**Dataset:** `data/ddos.csv` e `data/scan.csv` (amostras balanceadas de 10.000 registros cada)

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rodrigoronner/ia-seguranca-livro/blob/main/laboratorios/Lab1_Classificador_Rede.ipynb)

---

### Lab 2 — Análise de Malware com MalwareBazaar e Any.Run (Capítulo 10)
Análise estática e dinâmica de uma amostra real de malware da família Emotet. O laboratório é conduzido inteiramente no navegador, sem código: o leitor usa o MalwareBazaar para examinar metadados e o Any.Run para executar a amostra em sandbox e mapear os comportamentos observados para as técnicas do MITRE ATT&CK.

**Ferramentas:** MalwareBazaar, Any.Run (contas gratuitas)  
**Notebook:** não se aplica — atividade baseada em plataformas web

---

### Lab 3 — Triagem Automatizada de IOCs via VirusTotal API (Capítulo 10)
Constrói um script Python que recebe uma lista de hashes, IPs e domínios suspeitos, consulta a API pública do VirusTotal para cada um e produz um relatório classificando cada IOC como CRITICO, MALICIOSO, SUSPEITO ou LIMPO. O hash SHA256 obtido no Lab 2 é reutilizado como um dos IOCs consultados.

**Ferramentas:** Google Colab, VirusTotal API (conta gratuita — 500 req/dia)  
**Pré-requisito:** chave de API do VirusTotal (gratuita em [virustotal.com](https://www.virustotal.com))

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rodrigoronner/ia-seguranca-livro/blob/main/laboratorios/Lab3_Triagem_IOCs.ipynb)

---

### Lab 4 — Avaliação Ética e de Conformidade (Capítulo 10)
O leitor redige um relatório de avaliação ética e de conformidade cobrindo os três sistemas construídos nos Labs 1, 2 e 3, aplicando os critérios do Capítulo 9 (riscos éticos, princípios de IA responsável, LGPD/GDPR/AI Act e governança). Este repositório disponibiliza um **relatório modelo preenchido** como referência — consulte-o somente após concluir sua própria avaliação.

**Formato disponível:** `.ipynb` e `.docx`

---

## Sobre o Dataset (Lab 1)

Os arquivos `data/ddos.csv` e `data/scan.csv` são amostras balanceadas extraídas do **CIC-IDS-2017** (Canadian Institute for Cybersecurity), contendo 10.000 registros cada (5.000 BENIGN + 5.000 de ataque). O dataset completo (>400 MB) está disponível em [unb.ca/cic/datasets/ids-2017.html](https://www.unb.ca/cic/datasets/ids-2017.html).

---

## Como Usar os Notebooks

1. Acesse [colab.research.google.com](https://colab.research.google.com)
2. Clique em **Arquivo > Abrir notebook > GitHub**
3. Cole o endereço deste repositório
4. Selecione o notebook desejado

Ou clique diretamente nos botões **Abrir no Colab** acima.

---

## Capítulos do Livro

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

---

## Licença

Os notebooks e materiais deste repositório são disponibilizados para uso educacional, acompanhando o livro. Redistribuição comercial não é permitida.

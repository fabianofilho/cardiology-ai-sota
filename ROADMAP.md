# Roadmap: Evolucao da IA em Cardiologia (2019-2026)

Este documento registra a cronologia dos principais marcos em inteligencia artificial aplicada a cardiologia, com benchmarks comparativos por dominio.

---

## Linha do Tempo Completa

| Data | Modelo / Marco | Instituicao | Publicacao | Destaque Tecnico |
| :--- | :--- | :--- | :--- | :--- |
| **Jan 2019** | AI-ECG FA (ritmo sinusal) | Mayo Clinic | Nature Medicine | AUC 0.87, FA por ECG em ritmo sinusal |
| **Nov 2019** | Apple Heart Study | Stanford / Apple | NEJM | 419k usuarios, PPG + FA, VPP 84% |
| **Nov 2019** | HeartFlow FDA clearance | HeartFlow | Multiplos ECTs | FFR-CT vs FFR invasivo, AUC 0.90 |
| **Jan 2020** | EchoNet-Dynamic | Stanford AIMI | Nature | FEVE por video eco, AUC 0.97 DVSE |
| **Ago 2020** | AI-ECG Hipokalemia | Mayo Clinic | Nature Comm | K+ < 3,5 mEq/L por ECG, AUC 0.87 |
| **Fev 2021** | AI-ECG LVSD | Mayo Clinic | NEJM / Nat Med | FEVE < 35% por ECG (AUC 0.93) |
| **Jun 2021** | EchoNet-Pediatric | Stanford AIMI | Nature Biomed Eng | FEVE pediatrica por eco |
| **Jan 2022** | EchoNet-LVH | Stanford AIMI | Nature Comms | HVE por eco (HCM vs HVE hipertensiva) |
| **Set 2022** | KardiaMobile 6L AI | AliveCor / FDA | FDA clearance | ECG domiciliar, 6 derivacoes, FA+arritmias |
| **Mar 2023** | RETFound | UCL / Moorfields | Nature | Modelo fundacional retinal + predicao CV |
| **Mai 2023** | Med-PaLM 2 | Google DeepMind | NEJM AI | Nivel especialista em QA medico |
| **Jul 2023** | MERL | Microsoft Research | Preprint | ECG + texto, aprendizado contrastivo |
| **Out 2023** | CMRxRecon | King's / UCL / UCSF | Challenge | Aceleracao de CMR com IA |
| **Jan 2024** | EchoCLIP | U. Toronto / UCSF | Preprint | Echo foundation model, 1.2M pares |
| **Abr 2024** | ECG-Chat | Multi-institucional | Preprint | LLM + ECG encoder, interpretacao conversacional |
| **Jun 2024** | Samsung Galaxy Watch FDA | Samsung / FDA | FDA De Novo | FA por ECG + PPG em wearable |
| **Jan 2025** | **ECGFounder** | Multi-institucional | Preprint/Nature | **SOTA ECG, 10M registros, zero-shot** |
| **Mar 2025** | MedGemma | Google DeepMind | Google I/O | VLM multimodal, inclui cardiologia |
| **2026** | CardioFoundation (em emergencia) | Varios | - | Modelos integrados ECG+eco+CMR+texto |

---

## Analise por Era

### Era 1: Modelos Supervisionados de Alta Acuracia (2019-2021)

**Caracteristica dominante**: Redes neurais profundas treinadas em grandes datasets proprietarios institucionais, com tarefas clinicas bem definidas e rotulos de especialistas.

**Marcos**:
- Mayo Clinic estabelece o portfolio AI-ECG com publicacoes em NEJM, Nature Medicine e Lancet
- Stanford publica EchoNet-Dynamic, o primeiro modelo de alto impacto para ecocardiografia
- HeartFlow FFRCT ganha clearance FDA e comeca implantacao clinica ampla

**Limitacoes da era**: Modelos nao generalizavam bem entre instituicoes sem retreinamento. Cada modelo resolvia uma tarefa especifica. Exigia grandes volumes de dados rotulados por especialistas.

---

### Era 2: Aprendizado Contrastivo e Modelos Multimodais (2022-2023)

**Caracteristica dominante**: Adocao de paradigmas de pre-treinamento auto-supervisionado e contrastivo (CLIP, MAE), reduzindo dependencia de rotulos.

**Marcos**:
- RETFound demonstra que modelos fundacionais em imagem medica generalizam para tarefas downstream com poucos exemplos
- MERL alinha ECG com texto clinico usando perda contrastiva
- Med-PaLM 2 alcanca desempenho de nível especialista em perguntas de cardiologia clinica

**Impacto**: Reducao em 60-80% do volume de dados rotulados necessarios para novos modelos especificos. Abertura para colaboracao entre instituicoes sem compartilhamento de dados sensiveis (aprendizado federado).

---

### Era 3: Foundation Models para Cardiologia (2024-2025)

**Caracteristica dominante**: Modelos treinados em dezenas de milhoes de registros, com capacidade zero-shot e few-shot cross-tarefa.

**Marcos**:
- EchoCLIP: primeiro modelo fundacional de alta acuracia especifico para ecocardiografia
- ECGFounder: pre-treinamento em 10M+ ECGs, zero-shot supera modelos supervisionados em 7/9 tarefas
- MedGemma integra ECG, imagem cardiaca e texto em um unico modelo multimodal

**Impacto**: Democratizacao do desenvolvimento de modelos clinicos especificos. Instituicoes menores podem fazer fine-tuning de foundation models com apenas 500-2.000 ECGs rotulados.

---

### Era 4: Integracao Clinica e Medicina Preventiva Digital (2025-2026)

**Caracteristica dominante**: Transicao de ferramentas de pesquisa para sistemas clinicos integrados, monitoramento continuo e prevencao cardiovascular em escala populacional.

**Tendencias**:
- IA em wearables para monitoramento continuo de FA, insuficiencia cardiaca subclínica e risco de MACE
- Modelos CardioFoundation integrando ECG + ecocardiografia + CMR + dados clinicos
- Aprovacao regulatoria crescente: mais de 40 dispositivos FDA com componentes de IA em cardiologia ate 2025
- Integracao com prontuarios eletronicos (FHIR) para alertas automatizados e triagem de risco

---

## Benchmarks Head-to-Head por Dominio

### ECG: Deteccao de Fibrilacao Atrial (AUC)

| Rank | Modelo | AUC | Dataset | Tipo |
| :---: | :--- | :---: | :--- | :--- |
| **1** | **ECGFounder** | **0.91** | Multi-institucional | Zero-shot |
| 2 | KardiaMobile AI | 0.95* | AliveCor (1 derivacao) | Supervisionado |
| 3 | AI-ECG FA Mayo | 0.87 | Mayo Clinic | Supervisionado |
| 4 | Apple Watch PPG | 0.84 VPP | 419k usuarios | PPG (nao ECG) |

*Nota: KardiaMobile usa ECG de derivacao unica capturado durante sintoma, diferente dos modelos de ritmo sinusal de repouso.

### Ecocardiografia: Estimativa de FEVE (RMSE%)

| Rank | Modelo | RMSE% | Dataset | AUC DVSE |
| :---: | :--- | :---: | :--- | :---: |
| **1** | **EchoNet-Dynamic** | **4.1%** | Stanford 10k | 0.97 |
| 2 | EchoCLIP (zero-shot) | 5.8% | Multi-centro | 0.94 |
| Referencia | Concordancia inter-humana | 5.6% | - | - |

### CCTA: Avaliacao Funcional de Estenoses (vs FFR invasivo)

| Rank | Metodo | AUC | Sensibilidade | Especificidade |
| :---: | :--- | :---: | :---: | :---: |
| **1** | **HeartFlow FFRCT** | **0.90** | 86% | 79% |
| 2 | Cintilografia miocardica | 0.75 | 73% | 62% |
| 3 | CCTA visual (>50%) | 0.64 | 94% | 34% |

### CMR: Segmentacao Biventricular (Dice Score)

| Rank | Modelo | Dice VE | Dice VD | Dataset |
| :---: | :--- | :---: | :---: | :--- |
| **1** | **nnU-Net (UK Biobank)** | **0.96** | **0.94** | UK Biobank 100k |
| 2 | Swin-UNETR | 0.95 | 0.93 | ACDC + Multi |
| 3 | U-Net Padrao | 0.93 | 0.90 | ACDC |

---

## Marcos Regulatorios em IA para Cardiologia (FDA)

| Ano | Produto | Empresa | Clearance | Indicacao |
| :---: | :--- | :--- | :--- | :--- |
| 2014 | HeartFlow FFRCT | HeartFlow | 510(k) | FFR-CT para estenoses coronarianas |
| 2018 | Apple Watch ECG | Apple | De Novo | Deteccao de FA (derivacao I) |
| 2021 | KardiaMobile 6L | AliveCor | 510(k) | ECG 6 derivacoes domiciliar |
| 2022 | Fitbit Sense ECG | Google/Fitbit | De Novo | FA por PPG |
| 2023 | Samsung Galaxy Watch | Samsung | De Novo | FA por ECG + PPG |
| 2024+ | Multiplos modelos | Varios | Em andamento | Triagem de FA, IC, DVSE |

---

*Documento parte do repositorio [cardiology-ai-sota](https://github.com/fabianofilho/cardiology-ai-sota). Ultima atualizacao: Maio 2026.*

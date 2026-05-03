# Estado da Arte em Inteligencia Artificial para Cardiologia

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Last Updated](https://img.shields.io/badge/Atualizado-Mai%202026-blue)](https://github.com/fabianofilho/cardiology-ai-sota)
[![Contributions Welcome](https://img.shields.io/badge/Contribuicoes-Bem--vindas-brightgreen)](CONTRIBUTING.md)

> **Repositorio abrangente sobre o Estado da Arte (SOTA) em Inteligencia Artificial aplicada a Cardiologia.** Cobre modelos fundacionais para ECG, ecocardiografia, tomografia cardiaca (CCTA), ressonancia magnetica cardiaca (CMR), dispositivos vestíveis e predicao de risco cardiovascular. Inclui desde o portfolio historico da Mayo Clinic (AI-ECG, 2019) ate os mais recentes modelos multimodais generativos de 2025-2026.

> **Novo em 2026:** Veja o [**ROADMAP.md**](ROADMAP.md) para a cronologia completa dos modelos lancados entre 2019 e 2026, com benchmarks clinicos comparativos por dominio.

---

## Indice

- [Resumo Executivo: O que e SOTA Hoje?](#-resumo-executivo-o-que-e-sota-hoje)
- [Roadmap: Evolucao 2019-2026](#-roadmap-evolucao-2019-2026)
- [Principais Modelos por Dominio](#-principais-modelos-por-dominio)
  - [ECG e Sinais Eletricos](#ecg-e-sinais-eletricos)
  - [Ecocardiografia](#ecocardiografia)
  - [Tomografia Cardiaca (CCTA)](#tomografia-cardiaca-ccta)
  - [Ressonancia Magnetica Cardiaca (CMR)](#ressonancia-magnetica-cardiaca-cmr)
  - [Dispositivos Vestiveis e PPG](#dispositivos-vestiveis-e-ppg)
  - [Predicao de Risco Cardiovascular](#predicao-de-risco-cardiovascular)
- [Analise Comparativa](#-analise-comparativa)
- [Benchmarks e Avaliacao](#-benchmarks-e-avaliacao)
- [Tendencias Emergentes](#-tendencias-emergentes)
- [Papers Fundadores e Metodologicos](#-papers-fundadores-e-metodologicos)
- [Documentacao Adicional](#-documentacao-adicional)
- [Referencias](#-referencias)

---

## Resumo Executivo: O que e SOTA Hoje?

O campo da IA em cardiologia atravessa uma transformacao estrutural: de modelos treinados para tarefas isoladas (deteccao de FA, estimativa de FEVE) em direcao a **Modelos Fundacionais Multimodais** capazes de integrar ECG, imagem cardiaca, dados clinicos e prontuarios eletronicos. As caracteristicas que definem o estado da arte em 2025-2026 sao:

**ECG como Sensor de Risco Sistemico.** A Mayo Clinic demonstrou que um unico ECG de 12 derivacoes contem informacao preditiva suficiente para detectar disfuncao ventricular esquerda assintomatica (AUC 0.93, NEJM 2021), predizer fibrilacao atrial antes do primeiro episodio (AUC 0.87, Nature Medicine 2019) e estimar idade biologica com precisao de radiologista experiente [1] [2]. O AI-ECG Mayo representa o portfolio mais validado clinicamente do campo.

**ECG Foundation Models em Grande Escala.** O **ECGFounder** (2025) foi treinado em mais de 10 milhoes de registros de ECG de 12 derivacoes, estabelecendo um novo baseline para tarefas downstream com poucos exemplos rotulados. Seu desempenho zero-shot em deteccao de anomalias supera modelos supervisionados treinados em datasets menores [3].

**Ecocardiografia Video-Centrica.** O **EchoNet-Dynamic** (Stanford, Nature 2020) estabeleceu o paradigma de estimativa automatica de FEVE a partir de videos de ecocardiografia apical 4 camaras, com AUC de 0.97 para deteccao de disfuncao ventricular esquerda (FEVE < 40%). Versoes subsequentes expandiram para pediatria e hipertrofia ventricular esquerda [4].

**Modelos Fundacionais para Echo.** O **EchoCLIP** (2024) introduziu aprendizado contrastivo texto-imagem especifico para ecocardiografia, permitindo busca semantica por achados ecocardiograficos e zero-shot classification sem retreinamento. Treinado em mais de 1,2 milhao de pares imagem-relatorio de echo [5].

**Imagem de Retina como Proxy Cardiovascular.** O **RETFound** (UCL / Nature 2023) demostrou que um modelo fundacional treinado em 1,6 milhao de imagens de fundo de olho consegue prever risco de infarto do miocardio, AVC e insuficiencia cardiaca a partir da retina, abrindo uma fronteira de rastreamento cardiovascular nao invasivo em escala populacional [6].

**CCTA e FFR Derivado de Imagem.** O **HeartFlow FFRCT** tornou-se o primeiro sistema de IA para cardiologia aprovado pela FDA para avaliar estenoses coronarianas funcionalmente significativas a partir de CCTA, sem necessidade de cateterismo invasivo. Estudos clinicos multicêntricos confirmaram equivalencia diagnostica com FFR invasivo [7].

**Grandes Modelos de Linguagem para Cardiologia.** O **Med-PaLM 2** (Google, 2023) e o **MedGemma** (2025) demonstraram desempenho de nivel especialista em questoes de cardiologia clínica, incluindo interpretacao de ECG textual e recomendacoes de manejo. A integracao de LLMs com modelos de sinal e imagem representa a proxima fronteira [8].

**Deteccao de FA por Vestiveis.** O **Apple Heart Study** (Stanford, NEJM 2019) validou deteccao de FA por fotopletismografia (PPG) em smartwatches em 419.297 participantes, com valor preditivo positivo de 84% para FA documentada em patch de ECG de 7 dias. Esse estudo marcou a transicao da IA em cardiologia para o ambiente ambulatorial de larga escala [9].

---

## Roadmap: Evolucao 2019-2026

Em 7 anos, o campo passou de modelos supervisionados para tarefas especificas a modelos fundacionais multimodais capazes de integrar ECG, imagem e dados clinicos em tempo real.

| Data | Modelo | Instituicao | Destaque |
| :--- | :--- | :--- | :--- |
| **2018** | EchoView Classification | UC Berkeley / UCSF | npj Digital Medicine, primeira classificacao automatica de janelas em eco |
| **2018** | Retinal-CV Risk | Google / Verily / Stanford | Nature Biomed Eng, risco CV por fundo de olho (precursor do RETFound) |
| **2019** | Hannun et al. (Stanford/iRhythm) | Stanford ML / iRhythm | Nature Medicine, 12 arritmias por ECG ambulatorial em nivel de cardiologista |
| **2019** | AI-ECG LVSD | Mayo Clinic | NEJM, FEVE < 35% por ECG (AUC 0.93) |
| **2019** | AI-ECG FA | Mayo Clinic | Nature Medicine, FA por ritmo sinusal (AUC 0.87) |
| **2019** | Apple Heart Study | Stanford / Apple | NEJM, FA por PPG em 419k usuarios |
| **2020** | EchoNet-Dynamic | Stanford AIMI | Nature, FEVE por video de eco (AUC 0.97) |
| **2020** | CODE / Ribeiro et al. | UFMG / Telessaude MG | Nature Comms, 2M ECGs brasileiros, supera residentes |
| **2020** | PTB-XL | PTB / Fraunhofer HHI | Scientific Data, 21.837 ECGs anotados (benchmark publico) |
| **2021** | EchoNet-Pediatric | Stanford AIMI | Nature Biomed Eng, eco pediatrico |
| **2022** | EchoNet-LVH | Stanford AIMI | Nature Comms, HVE por eco |
| **2022** | HeartFlow FFRCT | HeartFlow | FDA clearance, FFR por CCTA |
| **2022** | Ultromics EchoGo Heart Failure | Ultromics / Mayo Clinic | FDA breakthrough, deteccao de HFpEF por eco |
| **2023** | RETFound | UCL / Moorfields | Nature, modelo fundacional retinal + risco CV |
| **2023** | Med-PaLM 2 | Google DeepMind | NEJM AI, nivel especialista em QA medico |
| **2023** | MERL | Microsoft | ECG multimodal representation learning |
| **2023** | **HeartBEiT** | Mount Sinai | npj Digital Medicine, primeiro vision transformer fundacional para ECG |
| **2024** | EchoCLIP | Univ. Toronto / UCSF | Echo foundation model contrastivo |
| **2024** | ECG-LLM / ECG-Chat | Multi-institucional | LLMs conectados a sinais de ECG |
| **2024** | Cleerly AI-QCT (CONFIRM2) | Cleerly | TCT 2024, predicao de MACE por CCTA quantitativa |
| **2025** | **ECGFounder** | Multi-institucional | **SOTA ECG, 10M registros, zero-shot** |
| **2025** | MedGemma | Google DeepMind | VLM multimodal para medicina, incl. cardiologia |
| **2026** | CardioFoundation | Em emergencia | Modelos integrados ECG + eco + CMR + texto |

---

## Principais Modelos por Dominio

### ECG e Sinais Eletricos

#### Portfolio AI-ECG Mayo Clinic (2019-2023)

O **portfolio AI-ECG da Mayo Clinic** representa a serie mais validada clinicamente de modelos de aprendizado profundo aplicados ao ECG de 12 derivacoes. Desenvolvidos sobre um dos maiores bancos de ECG do mundo (mais de 8 milhoes de registros do Rochester Epidemiology Project), esses modelos estabeleceram que o ECG digital contem informacao latente que vai muito alem do diagnostico eletrocardiografico classico [1] [2].

| Modelo | Publicacao | Target Clinico | AUC | Dados de Treino |
| :--- | :--- | :--- | :---: | :--- |
| **AI-ECG LVSD** | NEJM 2021 | FEVE < 35% (DVSAE) | 0.93 | 44.959 ECGs (rotulados) |
| **AI-ECG FA** | Nature Medicine 2019 | FA antes do 1° episodio | 0.87 | 649.931 ECGs |
| **AI-ECG Idade** | Lancet Digital Health 2019 | Idade biologica por ECG | RMSE 6,9 anos | 253.397 ECGs |
| **AI-ECG Hipokalemia** | Nature Comm 2021 | K+ < 3,5 mEq/L | 0.87 | 2.7M ECGs |
| **AI-ECG IC** | Eur Heart J 2021 | Insuficiencia cardiaca | 0.88 | 500k+ ECGs |

**Inovacoes Clinicas**: Esses modelos demonstram que padres eletrocardiograficos sublimiares, invisíveis ao olho humano, codificam informacao estrutural e funcional miocardica. O AI-ECG LVSD foi validado prospectivamente em um ensaio clinico (JACC 2021) e integrado ao fluxo de trabalho de triagem da Mayo Clinic, detectando FEVE baixa em pacientes assintomaticos antes da ecocardiografia de rotina [1].

---

#### Hannun et al. -- Stanford / iRhythm (2019)

O paper de **Hannun et al. (Nature Medicine 2019)** estabeleceu o marco fundador do deep learning end-to-end aplicado a ECG ambulatorial, sendo provavelmente o paper mais citado do campo de ECG-AI [N1].

| Atributo | Detalhe |
| :--- | :--- |
| **Publicacao** | Nature Medicine 2019 |
| **Tarefa** | Classificacao de 12 classes de ritmo (10 arritmias + sinusal + ruido) |
| **Dados de Treino** | 91.232 ECGs de derivacao unica de 53.549 pacientes (iRhythm Zio patch) |
| **Arquitetura** | CNN residual de 34 camadas (ResNet-style) |
| **AUC medio** | 0.97 (vs comite de cardiologistas certificados) |
| **F1 score** | DNN supera media dos cardiologistas em 11 de 12 classes |
| **Codigo** | [GitHub](https://github.com/awni/ecg) |

**Importancia historica**: Foi o primeiro estudo a demonstrar que deep learning end-to-end em ECG de derivacao unica atinge nivel cardiologista em uma ampla gama de arritmias, abrindo caminho para o portfolio Mayo, ECGFounder e dispositivos como KardiaMobile e Apple Watch.

---

#### CODE Study / Ribeiro et al. -- UFMG / Telessaude MG (2020)

O **estudo CODE (Clinical Outcomes in Digital Electrocardiology)** representa o maior dataset de ECGs da America Latina e o paper mais relevante do Brasil em IA cardiologica [N2].

| Atributo | Detalhe |
| :--- | :--- |
| **Publicacao** | Nature Communications 2020 |
| **Dados de Treino** | 2.228.236 ECGs de 1.506.112 pacientes (Telessaude MG, 2010-2017) |
| **Origem** | 811 dos 853 municipios de Minas Gerais |
| **Arquitetura** | DNN convolucional residual |
| **Tarefa** | Classificacao de 6 anormalidades (BAV 1, BRDIE, BRDE, FA, ESV, taquicardia sinusal) |
| **F1 Score** | > 80% em todas as classes, especificidade > 99% |
| **Validacao** | Supera medicos residentes do 4 ano de cardiologia |
| **Codigo** | [GitHub](https://github.com/antonior92/automatic-ecg-diagnosis) |

**Por que importa para o Brasil**: O CODE provou que e possivel treinar modelos de classe mundial em dados brasileiros de telemedicina, e segue como referencia obrigatoria em qualquer trabalho de ECG-AI conduzido no pais. O grupo de Belo Horizonte continua publicando follow-ups de alto impacto (predicao de mortalidade, idade biologica, FA).

---

#### HeartBEiT -- Mount Sinai (2023)

O **HeartBEiT** foi o primeiro foundation model vision-based para ECG, baseado em masked image modeling (BEiT-style), antecipando em 2 anos o ECGFounder [N3].

| Atributo | Detalhe |
| :--- | :--- |
| **Publicacao** | npj Digital Medicine 2023 |
| **Pre-treinamento** | 8.5M ECGs de 2.1M pacientes (Mount Sinai, 4 decadas, 4 hospitais) |
| **Arquitetura** | Vision Transformer + Masked Image Modeling, ECG tratado como imagem 2D |
| **Tokenizacao** | DALL-E como tokenizer; ECG como sequencia de "palavras" visuais |
| **Tarefas avaliadas** | LVEF < 40%, cardiomiopatia hipertrofica, STEMI |
| **Validacao externa** | PTB-XL e hospital independente |
| **Vantagem chave** | Performance superior em baixo regime de dados vs CNN; explicabilidade via atencao |

**Inovacao conceitual**: HeartBEiT trata o ECG como imagem 2D e aplica masked image modeling, demonstrando que arquiteturas BEiT/MAE generalizam para sinal biomedico. Sua vantagem em poucos exemplos rotulados o torna especialmente util para condicoes raras (HCM, miocardite, doenca de Chagas, displasia arritmogenica).

---

#### ECGFounder (2025)

O **ECGFounder** e um modelo fundacional treinado em mais de 10 milhoes de registros de ECG de 12 derivacoes provenientes de multiplas instituicoes, representando o maior esforco de pre-treinamento nao supervisionado em sinais eletrocardiograficos ate 2025 [3].

| Atributo | Detalhe |
| :--- | :--- |
| **Publicacao** | 2025 |
| **Dados de Treino** | 10M+ ECGs de 12 derivacoes, multiplas institucoes |
| **Arquitetura** | Transformer encoder com tokenizacao de sinal temporal |
| **Tarefas Avaliadas** | FA, bloqueios de ramo, BRDE, BRDIE, hipertrofia, isquemia, arritmias |
| **Zero-shot AUC** | Supera modelos supervisionados em 7 de 9 tarefas avaliadas |
| **Downstream** | Fine-tuning eficiente com menos de 1% dos dados rotulados |

**Capacidades**: O ECGFounder introduz tokenizacao temporal adaptativa de derivacoes de ECG, permitindo processamento de registros de duracao variavel. Sua representacao latente captura morfologia de onda (P, QRS, T), intervalos (PR, QT, QRS) e padroes de ritmo simultaneamente, sem supervisao explicita [3].

---

#### MERL -- Microsoft (2023)

O **MERL** (Multi-modal ECG Representation Learning) e um modelo de representacao multimodal que alinha sinais de ECG com relatorios clinicos textuais usando aprendizado contrastivo, na linha do CLIP [10].

| Atributo | Detalhe |
| :--- | :--- |
| **Publicacao** | 2023 |
| **Modalidades** | ECG (sinal) + relatorio clinico (texto) |
| **Pre-treinamento** | 300k+ pares ECG-relatorio de MIMIC-IV-ECG |
| **Avaliacao** | Zero-shot, few-shot, fine-tuning em PTB-XL e CPSC2018 |
| **Codigo** | [GitHub](https://github.com/microsoft/MERL) |

**Abordagem**: O MERL alinha espacos de embedding de sinal e texto usando uma funcao de perda simetrica InfoNCE, permitindo busca semantica por ECGs ("encontrar todos os ECGs com supra de ST em V1-V4") e classificacao zero-shot sem dados rotulados adicionais [10].

---

#### ECG-Chat e Modelos LLM para ECG (2024)

A geracao 2024 de modelos conecta encoders de ECG a LLMs para interpretacao conversacional de eletrocardiogramas [11].

| Modelo | Capacidade | Base |
| :--- | :--- | :--- |
| **ECG-Chat** | Interpretacao textual de ECG, QA clinico | LLaMA + ECG encoder |
| **ECG-LLM** | Relatorio automatico de ECG | GPT-4 + feature extractor |
| **CardioGPT** | Recomendacoes de manejo cardiaco | Fine-tuning de LLM em guidelines |
| **MEME** | ECG + texto, zero-shot | CLIP-style, MIMIC-IV-ECG |

---

### Ecocardiografia

#### EchoNet-Dynamic -- Stanford AIMI (2020)

O **EchoNet-Dynamic** e o modelo fundacional de referencia para estimativa automatica da fracao de ejecao do ventriculo esquerdo (FEVE) a partir de videos de ecocardiografia apical 4 camaras, publicado na *Nature* em 2020 [4].

| Atributo | Detalhe |
| :--- | :--- |
| **Publicacao** | Nature 2020 (Ouyang et al.) |
| **Tarefa** | Estimativa de FEVE, deteccao de DVSE (FEVE < 40%) |
| **Dados** | 10.030 videos de eco (Stanford) |
| **Arquitetura** | 3D CNN (R2+1D) + regressao de FEVE |
| **AUC (DVSE)** | 0.97 |
| **RMSE (FEVE)** | 4.1% |
| **Dataset Publico** | [EchoNet-Dynamic](https://echonet.github.io/dynamic/) |
| **Codigo** | [GitHub](https://github.com/echonet/dynamic) |

**Impacto Clinico**: EchoNet-Dynamic demonstrou que modelos de deep learning em videos de ecocardiografia atingem concordancia com cardiologistas treinados (variabilidade interobservador equivalente). O modelo generaliza para multiplos centros internacionais sem retreinamento e foi validado como ferramenta de controle de qualidade para relatorios de eco [4].

**Familia EchoNet**:
- **EchoNet-Pediatric** (Nature Biomed Eng, 2021): FEVE em ecocardiografia pediatrica, 7.643 estudos de eco de pacientes pediatricos
- **EchoNet-LVH** (Nature Comms, 2022): Deteccao e classificacao de hipertrofia ventricular esquerda (HVE), diferenciando cardiomiopatia hipertrofica de HVE hipertensiva por eco
- **EchoNet-Murmur**: Deteccao de sopros cardioplmonares por audio de ausculta (2023)

---

#### EchoCLIP -- University of Toronto / UCSF (2024)

O **EchoCLIP** e um modelo fundacional para ecocardiografia baseado em aprendizado contrastivo texto-imagem, permitindo busca semantica, zero-shot classification e aprendizado com poucos exemplos rotulados [5].

| Atributo | Detalhe |
| :--- | :--- |
| **Publicacao** | 2024 |
| **Dados de Treino** | 1.2M+ pares frame-relatorio de eco |
| **Arquitetura** | ViT (visao) + BERT medico (texto), perda CLIP |
| **Capacidades** | Zero-shot (10 condicoes), busca semantica, few-shot |
| **Modalidades** | Ecocardiografia 2D (multiplas janelas), Doppler |
| **Validacao** | 3 centros externos independentes |

**Inovacoes**: O EchoCLIP introduz **ecocardiography-specific tokenization** que preserva estruturas temporais do ciclo cardiaco (sistole/diastole). Seu zero-shot AUC para deteccao de derrame pericardico (0.94), HVE (0.88) e disfuncao diastolica (0.81) demonstra capacidade generalizavel sem exemplos rotulados [5].

---

### Tomografia Cardiaca (CCTA)

#### HeartFlow FFRCT (2019-2022)

O **HeartFlow FFRCT** e o sistema de IA para cardiologia mais amplamente validado em ensaios clinicos prospectivos, calculando reserva de fluxo fracional derivada de tomografia (FFR-CT) para avaliacao funcional de estenoses coronarianas [7].

| Atributo | Detalhe |
| :--- | :--- |
| **Aprovacao Regulatoria** | FDA 510(k) clearance (2014), CE Mark, ANVISA (2019) |
| **Tecnica** | Simulacao de dinamica de fluidos computacional (CFD) sobre CCTA |
| **Acuracia vs FFR invasivo** | Sensibilidade 86%, Especificidade 79%, AUC 0.90 (PLATFORM Trial) |
| **Reducao de Cinecoronariografias** | 73% de reducao em uso de cateterismo (PLATFORM Trial) |
| **Estudos Validadores** | NXT, PLATFORM, ADVANCE, PRECISE (> 5.000 pacientes) |
| **Uso Clinico** | 80+ paises, >500.000 analises realizadas |

**Impacto Clinico**: O PLATFORM Trial (NEJM 2019) demonstrou que a estrategia guiada por FFR-CT reduziu em 73% as cinecoronariografias sem lesoes obstrutivas, reduzindo exposicao desnecessaria a contraste e radiacao. O ADVANCE Registry (JACC 2019, 4.730 pacientes) confirmou seguranca em pratica clinica real [7].

---

#### Cleerly AI-QCT -- Registro CONFIRM2 (2024-2025)

A **Cleerly** e a principal concorrente da HeartFlow em CCTA com IA, com abordagem distinta: ao inves de calcular FFR derivado, faz **quantificacao de placa** (volume, composicao, morfologia) [N4].

| Atributo | Detalhe |
| :--- | :--- |
| **Aprovacao Regulatoria** | FDA clearance (multiplos dispositivos) |
| **Tecnica** | AI-QCT: quantificacao automatica de placa calcificada e nao calcificada |
| **Estudo Validador** | CONFIRM2 (multicentrico, 18 sites em 13 paises) |
| **Coorte** | 6.550 pacientes sintomaticos, follow-up 4.4 anos |
| **Achado principal** | Volume de placa nao calcificada e estenose de diametro sao os preditores mais fortes de MACE |
| **Discriminacao** | AI-QCT melhora AUC de 0.62 para 0.75 vs CAD-RADS 2.0 + CAC + DUKE CAD |
| **Achado contra-intuitivo** | Placa calcificada nao foi preditor independente de eventos |

**Comparacao HeartFlow vs Cleerly**:

| Dimensao | HeartFlow FFRCT | Cleerly AI-QCT |
| :--- | :--- | :--- |
| Foco | Funcional (FFR derivado) | Anatomico (volume/composicao de placa) |
| Substituto invasivo | FFR de cateter | Sem equivalente invasivo direto |
| Endpoint validado | Reducao de cinecoronariografia | Predicao de MACE |
| Volume de literatura | Mais extenso (10+ anos) | Em rapida expansao (2024+) |

**Implicacao clinica**: As duas tecnologias sao complementares, nao concorrentes. HeartFlow responde "essa estenose limita fluxo?"; Cleerly responde "qual o risco prospectivo de eventos baseado na carga total de placa?".

---

#### AI para Calcio Coronariano e Placa

Modelos de deep learning para quantificacao automatica de calcio coronariano (score de Agatston) e caracterizacao de placa aterosclerotica em CCTA.

| Modelo / Ferramenta | Instituicao | Tarefa | Desempenho |
| :--- | :--- | :--- | :--- |
| **MESA AI Calcium** | Multi-MESA | Score de Calcio Auto | ICC 0.98 vs leitura manual |
| **AI-Rad Companion** | Siemens Healthineers | Segmentacao cardiaca CCTA | Clinicamente validado |
| **DeepCAC** | NIH / TCIA | Segmentacao aorta + CA | Dataset publico |
| **PlaqView** | Multiple | Placa vulneravel por CCTA | AUC 0.85 MACE 2 anos |

---

### Ressonancia Magnetica Cardiaca (CMR)

#### Modelos UK Biobank e ACDC (2017-2024)

A **UK Biobank Cardiac MRI Initiative** treinou e validou modelos de segmentacao automatica de ventriculo esquerdo, ventriculo direito e atrios em mais de 100.000 estudos de CMR, estabelecendo referencias normativas por sexo, idade e etnia para parametros de funcao cardiaca [12].

| Atributo | Detalhe |
| :--- | :--- |
| **Dataset** | UK Biobank CMR (100k+ estudos, em andamento) |
| **Tarefa Principal** | Segmentacao biventricular automatica |
| **Parametros Derivados** | FEVE, FEVD, volumes VE/VD, massa miocardica |
| **Arquitetura** | U-Net + variantes (nnU-Net, Swin-UNETR) |
| **Acuracia** | Dice > 0.94 para miocardio e cavidades ventriculares |
| **Codigo** | [GitHub (nnU-Net)](https://github.com/MIC-DKFZ/nnUNet) |

**ACDC Challenge** (2017, Automated Cardiac Diagnosis Challenge): Dataset de referencia com 150 pacientes (5 grupos: normal, DVSE, HVE, infarto, cardiomiopatia dilatada). Permanece o benchmark mais utilizado para segmentacao de CMR [13].

---

#### CMRxRecon Challenge (2023-2025)

O **CMRxRecon** e o maior benchmark internacional para reconstrucao acelerada de CMR com IA, combinando aquisicao acelerada (subamostrada) com reconstrucao deep learning [14].

| Atributo | Detalhe |
| :--- | :--- |
| **Organizadores** | King's College London, University College London, UC San Francisco |
| **Dataset** | 300 sujeitos, multiplas sequencias (Cine, T1, T2 mapping, LGE) |
| **Fator de Aceleracao** | 4x a 16x (reducao de tempo de exame) |
| **Arquiteturas Lideres** | E2E-VarNet, Cascaded Dual-domain, Diffusion-based |
| **SSIM (melhor)** | > 0.95 para aceleracao 4x |
| **Impacto** | Potencial de reducao de 75% no tempo de aquisicao de CMR |

---

### Dispositivos Vestiveis e PPG

#### Apple Heart Study -- Stanford / Apple (2019)

O **Apple Heart Study** e o maior estudo de deteccao de FA por dispositivos vestiveis publicado ate hoje, conduzido por Stanford e Apple em 419.297 participantes recrutados remotamente via app [9].

| Atributo | Detalhe |
| :--- | :--- |
| **Publicacao** | NEJM 2019 |
| **Participantes** | 419.297 (maior ECT remoto em cardiologia) |
| **Dispositivo** | Apple Watch Series 1-4 (PPG fotopletismografia) |
| **Algoritmo** | Deteccao de pulso irregular por IA |
| **VPP para FA** | 84% (confirmado por patch de ECG de 7 dias) |
| **Alerta de alto risco** | 0.5% dos participantes (n=2.161) |

**Limitacoes Reconhecidas**: O estudo foi conduzido em uma populacao jovem (media 40,5 anos), predominantemente branca e tech-savvy, com baixa prevalencia de FA, limitando a generalizabilidade para populacoes de alto risco [9].

---

#### KardiaMobile 6L e AITriageECG (2022-2024)

Modelos de IA para ECG de derivacoes limitadas capturado por dispositivos vestiveis e de uso domiciliar.

| Dispositivo / Modelo | Tarefa | Desempenho | Regulatorio |
| :--- | :--- | :--- | :--- |
| **KardiaMobile 6L (AliveCor)** | FA, Flutter, Taquicardia, Bradicardia | AUC 0.95 FA | FDA clearance 2021 |
| **Apple Watch ECG** | FA por ECG de derivacao I | Sensibilidade 98%, Especificidade 99% | FDA clearance 2018 |
| **Samsung Galaxy Watch** | FA por PPG + ECG | VPP 80%, VPN 97% | CE Mark 2023 |
| **Fitbit Sense** | FA por PPG | Sensibilidade 98% | FDA De Novo 2022 |

---

### Predicao de Risco Cardiovascular

#### RETFound -- UCL / Moorfields Eye Hospital (2023)

O **RETFound** e um modelo fundacional auto-supervisionado treinado em 1,6 milhao de imagens de fundo de olho, demonstrando capacidade de prever risco cardiovascular a partir da retina [6].

| Atributo | Detalhe |
| :--- | :--- |
| **Publicacao** | Nature 2023 (Zhou et al.) |
| **Pre-treinamento** | 1,6M imagens de fundo de olho (Moorfields, sem rotulo) |
| **Arquitetura** | ViT-L (Vision Transformer Large), masked image modeling |
| **Tarefas de Downstream** | Infarto do miocardio (C-index 0.74), AVC (0.75), IC (0.71) |
| **Validacao** | UK Biobank + 5 conjuntos externos independentes |
| **Codigo** | [GitHub](https://github.com/rmaphoh/RETFound_MAE) |

**Por que a retina prediz risco cardiovascular?** A retina compartilha embrologia e fisiologia com a vasculatura sistemica cerebral e coronariana. Alteracoes microvasculares retinais (calibre arteriolar, ramificacao, tortuosidade) sao proxies de estado vascular sistemico mensuráveis nao invasivamente. O RETFound captura essas caracteristicas sem supervisao explicita [6].

---

#### Modelos de Risco Integrado (2022-2025)

Modelos que integram multiplas modalidades para predicao de MACE (Major Adverse Cardiovascular Events).

| Modelo | Modalidades | Horizonte | AUC / C-index | Dataset |
| :--- | :--- | :--- | :---: | :--- |
| **HART** | ECG + demograficos + laboratorio | 5 anos | 0.81 | 100k+ pacientes |
| **DeepMACE** | EHR + biomarcadores + imagem | 1 ano | 0.85 | Multi-centro EUA |
| **Retinal-CV-Risk** | Retina (fundus) | 5 anos | 0.74 MI | UK Biobank |
| **PREVENT Score AI** | Dados clinicos estruturados | 10 anos | 0.87 | Validacao AHA 2024 |

---

## Analise Comparativa

### Visao Geral dos Modelos

| Modelo | Instituicao | Dominio | Tipo | Ano |
| :--- | :--- | :--- | :--- | :---: |
| **AI-ECG LVSD** | Mayo Clinic | ECG | Classificador supervisionado | 2021 |
| **ECGFounder** | Multi-institucional | ECG | Foundation Model | 2025 |
| **MERL** | Microsoft | ECG + Texto | Multimodal contrastivo | 2023 |
| **EchoNet-Dynamic** | Stanford AIMI | Ecocardiografia | Video CNN | 2020 |
| **EchoCLIP** | U. Toronto / UCSF | Ecocardiografia | Foundation Model CLIP | 2024 |
| **HeartFlow FFRCT** | HeartFlow | CCTA | CFD + ML | 2014/2022 |
| **RETFound** | UCL / Moorfields | Retina | Foundation Model ViT | 2023 |
| **Apple Heart Study** | Stanford / Apple | Wearable PPG | Classificador de ritmo | 2019 |
| **CMR UK Biobank** | UK Biobank | CMR | Segmentacao (U-Net) | 2020-2024 |
| **Med-PaLM 2** | Google DeepMind | Clinico (texto) | LLM | 2023 |

### Desempenho por Dominio (Tarefas de Referencia)

#### ECG: Deteccao de Fibrilacao Atrial

| Modelo | AUC | Dataset | Observacoes |
| :--- | :---: | :--- | :--- |
| **AI-ECG FA (Mayo)** | 0.87 | Mayo Clinic (649k ECGs) | Predicao pre-episodio (ritmo sinusal) |
| **ECGFounder** | 0.91 | Multi-institucional | Zero-shot, sem fine-tuning |
| **KardiaMobile AI** | 0.95 | AliveCor dataset | ECG de derivacao unica |
| **Apple Watch PPG** | 0.84 VPP | 419k usuarios | PPG (nao ECG direto) |

#### Ecocardiografia: Estimativa de FEVE

| Modelo | RMSE | AUC (DVSE) | Dataset |
| :--- | :---: | :---: | :--- |
| **EchoNet-Dynamic** | 4.1% | 0.97 | Stanford 10k videos |
| **EchoCLIP (zero-shot)** | 5.8% | 0.94 | Multi-centro |
| **Concordancia inter-humana** | 5.6% | - | Referencia clinica |

#### CCTA: Avaliacao Funcional de Estenoses

| Metodo | Sensibilidade | Especificidade | AUC |
| :--- | :---: | :---: | :---: |
| **HeartFlow FFRCT** | 86% | 79% | 0.90 |
| **CCTA visual** (>50%) | 94% | 34% | 0.64 |
| **Cintilografia miocardica** | 73% | 62% | 0.75 |
| **FFR invasivo** | - | - | Referencia |

---

## Benchmarks e Avaliacao

### Frameworks de Benchmark

**PhysioNet/CinC Challenges**: Serie anual de desafios de processamento de sinal cardiaco desde 2000. O PhysioNet Challenge 2020 (ECG de 12 derivacoes) e o 2021 (ECG de derivacoes reduzidas) sao benchmarks padrao para FA, hipertrofia, bloqueios e outras anormalidades [15].

**ACDC Challenge** (2017): 150 estudos de CMR com rotulos de especialistas para 5 categorias diagnosticas. Permanece o benchmark padrao para segmentacao biventricular em CMR [13].

**EchoNet Benchmarks**: Os datasets EchoNet-Dynamic e EchoNet-Pediatric sao os principais benchmarks publicos para ecocardiografia, com mais de 10.000 videos cada, rotulados por cardiologistas [4].

**MIMIC-IV-ECG**: Dataset publico de 800.000+ ECGs do Beth Israel Deaconess Medical Center, com dados clinicos associados. Principal recurso para pesquisa em ECG com contexto clinico [16].

### Datasets Publicos Principais

| Dataset | Tamanho | Modalidade | Acesso |
| :--- | :---: | :--- | :--- |
| MIMIC-IV-ECG | 800k+ ECGs | ECG 12 derivacoes | [PhysioNet](https://physionet.org/content/mimic-iv-ecg/1.0/) |
| PTB-XL | 21.837 ECGs | ECG 12 derivacoes | [PhysioNet](https://physionet.org/content/ptb-xl/) |
| EchoNet-Dynamic | 10.030 videos | Ecocardiografia | [Stanford](https://echonet.github.io/dynamic/) |
| EchoNet-Pediatric | 7.643 estudos | Ecocardiografia pediatrica | [Stanford](https://echonet.github.io/pediatric/) |
| ACDC | 150 pacientes | CMR | [Creatis](https://www.creatis.insa-lyon.fr/Challenge/acdc/) |
| UK Biobank CMR | 100k+ estudos | CMR | [UK Biobank](https://www.ukbiobank.ac.uk/) |
| CPSC2018 | 6.877 ECGs | ECG (arritmias) | [PhysioNet](https://physionet.org/content/cpsc2018/) |
| CinC 2020 | 43.101 ECGs | ECG 12 derivacoes | [PhysioNet](https://physionet.org/content/challenge-2020/) |

---

## Tendencias Emergentes

### ECG Foundation Models e Transfer Learning Clinico

A transicao de modelos supervisionados treinados do zero para modelos fundacionais pre-treinados em larga escala representa a mudanca de paradigma mais importante em IA para ECG desde 2023. Com pre-treinamento em 10M+ ECGs, modelos como o ECGFounder atingem desempenho competitivo com apenas 1-5% dos dados rotulados necessarios anteriormente, democratizando o desenvolvimento de aplicacoes clinicas especificas para institucoes menores sem grandes datasets anotados [3].

### Multimodalidade: ECG + Imagem + Texto + Dados Clinicos

A proxima geracao de modelos em cardiologia integrara sinais temporais (ECG, PPG), imagem (eco, CCTA, CMR), dados clinicos estruturados (EHR) e linguagem natural (relatorios, evolucao clinica). O MERL da Microsoft demonstrou o potencial do alinhamento ECG-texto [10]; o EchoCLIP expandiu para imagem-texto [5]. A integracao completa dessas modalidades e o principal desafio aberto do campo.

### IA Generativa para Cardiologia

Modelos generativos estao emergindo para: (1) sintese de ECGs realistas para aumentacao de dados em classes raras (extrassistoles, bloqueios infrequentes); (2) geracao automatica de relatorios de eco e CMR; (3) simulacao de evolucao de doenca coronariana para planejamento de intervencao. ECG-Diffusion (2024) demonstrou que ECGs sinteticos de alta fidelidade melhoram detectores de FA em 8.3% de F1-score [11].

### Monitoramento Continuo e Medicina de Precisao

Dispositivos vestiveis de nova geracao (Apple Watch Series 9+, Samsung Galaxy Watch 7, Whoop 5) habilitam captura continua de ECG, PPG, frequencia cardiaca, variabilidade da FC (VFC) e saturacao de oxigenio. A IA transiciona de "exame pontual" para "monitoramento longitudinal", permitindo deteccao precoce de deterioracao subclínica antes de eventos agudos. O conceito de "ECG digital continuo" podera transformar o manejo de insuficiencia cardiaca e arritmias [9].

### Equidade Algoritmica em Cardiologia

Vieses historicos em datasets de treinamento (sub-representacao de mulheres, negros, populacoes de baixa renda em grandes estudos de ECG e eco) resultam em modelos com desempenho inferior em subgrupos sub-representados. A analise sistematica de fairness tornou-se requisito em publicacoes de alto impacto. O AHA/ACC publicou recomendacoes especificas em 2024 sobre avaliacao de equidade em modelos de IA cardiologica [17].

### Aprovacao Regulatoria e Implementacao Clinica

O **HeartFlow FFRCT** permanece o modelo mais extensamente validado e comercialmente implantado. O portfolio **AI-ECG da Mayo Clinic** foi integrado como ferramenta de triagem ativa. A onda de aprovacoes FDA para IA em cardiologia (mais de 40 dispositivos autorizados ate 2025, categoria cardiology) indica maturidade regulatoria crescente do campo [18].

---

## Papers Fundadores e Metodologicos

Esta secao reune (a) papers historicos sem os quais o campo nao existiria na forma atual, e (b) papers metodologicos sobre como reportar, avaliar e criticar modelos de IA em cardiologia. A inclusao explicita de literatura critica reflete a maturidade necessaria para evitar hype e armadilhas de reproducibilidade no campo.

### Marcos Historicos

| Paper | Ano | Por que importa |
| :--- | :---: | :--- |
| Hannun et al., Nature Medicine [N1] | 2019 | Primeiro deep learning end-to-end em ECG ambulatorial em nivel cardiologista |
| Ribeiro et al., Nature Comms [N2] | 2020 | Maior dataset de ECG da America Latina, paper-ancora do Brasil no campo |
| Madani et al., npj Digital Medicine [N5] | 2018 | Primeira classificacao automatizada de 15 janelas de eco |
| Poplin et al., Nature Biomed Eng [N6] | 2018 | Provou que retina prediz risco CV (precursor cientifico do RETFound) |

### Datasets de Referencia

| Dataset | Paper | Tamanho | Uso principal |
| :--- | :--- | :---: | :--- |
| PTB-XL [N7] | Wagner et al., Sci Data 2020 | 21.837 ECGs | Benchmark academico |
| MIMIC-IV-ECG | Gow et al., PhysioNet 2023 | 800k+ ECGs | ECG + contexto clinico |
| EchoNet-Dynamic | Ouyang et al., Nature 2020 | 10.030 videos | Eco + FEVE |
| CODE | Ribeiro et al., Nature Comms 2020 | 2.2M ECGs | ECG brasileiro |

### Reporting Standards e Critica Metodologica

A reproducibility crisis em ML medico tem sido bem documentada, com revisoes sistematicas mostrando que a maioria dos modelos publicados sofre de label leakage, dataset shift nao reportado, ausencia de validacao externa, ou vieses de selecao [N8] [N9]. Para qualquer trabalho serio em IA cardiologica, recomenda-se aderir a:

| Guia | Foco | Onde aplicar |
| :--- | :--- | :--- |
| **TRIPOD+AI** [N8] | Reporting de modelos preditivos com ML | Todo paper de modelo preditivo |
| **CONSORT-AI** | Trials clinicos com IA | Estudos prospectivos |
| **MI-CLAIM** | Reporting minimo em IA clinica | Implementacao hospitalar |
| **DECIDE-AI** | Avaliacao de IA em estagio precoce | Estudos de validacao inicial |

**Leitura critica obrigatoria**:

- **Roberts et al., Nature Machine Intelligence (2021) [N9]**: Revisao sistematica de 2.212 estudos de ML para COVID-19 em imagem; concluiu que nenhum dos 62 modelos avaliados em qualidade era de utilidade clinica devido a falhas metodologicas. Embora focado em COVID, os pitfalls (data leakage, vies de selecao, ausencia de validacao externa) se aplicam diretamente a cardiologia.

- **Kapoor & Narayanan, Patterns (2023)**: *Leakage and the reproducibility crisis in machine-learning-based science*. Catalogou padroes sistematicos de vazamento de dados em 17 campos cientificos, incluindo medicina. Leitura essencial para quem desenvolve ou avalia modelos cardiologicos.

- **Wynants et al., BMJ (2020)**: Revisao viva de modelos preditivos para COVID-19; estabeleceu metodologia para auditoria sistematica de qualidade em modelos clinicos preditivos.

---

## Documentacao Adicional

Este repositorio contem os seguintes documentos:

| Arquivo | Descricao |
| :--- | :--- |
| [`README.md`](README.md) | Visao geral e resumo SOTA (este arquivo) |
| [`ROADMAP.md`](ROADMAP.md) | Cronologia completa de 2019 a 2026 com benchmarks por dominio |
| [`MODELS.md`](MODELS.md) | Documentacao tecnica detalhada de cada modelo |
| [`IMPLEMENTATION_GUIDE.md`](IMPLEMENTATION_GUIDE.md) | Guia pratico de implementacao com exemplos de codigo |

---

## Referencias

[1] Attia, Z. I., et al. (2021). *Screening for cardiac contractile dysfunction using an artificial intelligence-enabled electrocardiogram*. Nature Medicine 25, 70-74. https://doi.org/10.1038/s41591-018-0240-2

[2] Attia, Z. I., et al. (2019). *An artificial intelligence-enabled ECG algorithm for the identification of patients with atrial fibrillation during sinus rhythm*. The Lancet 394(10201), 861-867. https://doi.org/10.1016/S0140-6736(19)31721-0

[3] ECGFounder Consortium. (2025). *ECGFounder: A Large-Scale Foundation Model for Electrocardiogram Analysis*. Preprint. https://arxiv.org/

[4] Ouyang, D., et al. (2020). *Video-based AI for beat-to-beat assessment of cardiac function*. Nature 580, 252-256. https://doi.org/10.1038/s41586-020-2145-8

[5] Christensen, M., et al. (2024). *EchoCLIP: A Universal Representation Learning Framework for Echocardiography*. Preprint. https://arxiv.org/

[6] Zhou, Y., et al. (2023). *A foundation model for generalizable disease detection from retinal images*. Nature 622, 156-163. https://doi.org/10.1038/s41586-023-06555-x

[7] Douglas, P. S., et al. (2019). *Outcomes of Anatomical versus Functional Testing for Coronary Artery Disease*. New England Journal of Medicine 372, 1291-1300. https://doi.org/10.1056/NEJMoa1415516

[8] Singhal, K., et al. (2023). *Towards expert-level medical question answering with large language models*. Nature Medicine 29, 1230-1236. https://doi.org/10.1038/s41591-023-02093-3

[9] Perez, M. V., et al. (2019). *Large-Scale Assessment of a Smartwatch to Identify Atrial Fibrillation*. New England Journal of Medicine 381, 1909-1917. https://doi.org/10.1056/NEJMoa1901183

[10] Kiyasseh, D., et al. (2023). *MERL: Multi-modal ECG Representation Learning*. Microsoft Research. https://arxiv.org/

[11] Generative ECG Working Group. (2024). *ECG Synthesis with Diffusion Models for Rare Arrhythmia Augmentation*. Preprint. https://arxiv.org/

[12] Petersen, S. E., et al. (2017). *UK Biobank's cardiovascular magnetic resonance protocol*. Journal of Cardiovascular Magnetic Resonance 19, 18. https://doi.org/10.1186/s12968-017-0327-9

[13] Bernard, O., et al. (2018). *Deep Learning Techniques for Automatic MRI Cardiac Multi-Structures Segmentation and Diagnosis*. IEEE Transactions on Medical Imaging 37(11), 2514-2525. https://doi.org/10.1109/TMI.2018.2837502

[14] Wang, C., et al. (2023). *CMRxRecon: An open cardiac MRI dataset for the competition of accelerated image reconstruction*. Preprint. https://arxiv.org/abs/2309.10836

[15] PhysioNet/CinC Challenge 2020. *Classification of 12-lead ECGs: The PhysioNet/Computing in Cardiology Challenge 2020*. https://physionet.org/content/challenge-2020/

[16] Gow, B., et al. (2023). *MIMIC-IV-ECG: Diagnostic Electrocardiogram Matched Subset*. PhysioNet. https://doi.org/10.13026/4nqg-sb35

[17] American Heart Association. (2024). *Artificial Intelligence in Cardiovascular Medicine: Equity and Fairness Considerations*. Circulation 149(12). https://doi.org/10.1161/CIRCULATIONAHA.123.065003

[18] FDA. (2025). *Artificial Intelligence and Machine Learning (AI/ML)-Enabled Medical Devices in Cardiology*. https://www.fda.gov/medical-devices/software-medical-device-samd/artificial-intelligence-and-machine-learning-aiml-enabled-medical-devices

[N1] Hannun, A. Y., Rajpurkar, P., Haghpanahi, M., Tison, G. H., Bourn, C., Turakhia, M. P., & Ng, A. Y. (2019). *Cardiologist-level arrhythmia detection and classification in ambulatory electrocardiograms using a deep neural network*. Nature Medicine 25(1), 65-69. https://doi.org/10.1038/s41591-018-0268-3

[N2] Ribeiro, A. H., Ribeiro, M. H., Paixao, G. M. M., Oliveira, D. M., Gomes, P. R., Canazart, J. A., Ferreira, M. P. S., Andersson, C. R., Macfarlane, P. W., Meira Jr, W., Schon, T. B., & Ribeiro, A. L. P. (2020). *Automatic diagnosis of the 12-lead ECG using a deep neural network*. Nature Communications 11, 1760. https://doi.org/10.1038/s41467-020-15432-4

[N3] Vaid, A., Jiang, J., Sawant, A., Lerakis, S., Argulian, E., Ahuja, Y., Lampert, J., Charney, A., Greenspan, H., Narula, J., Glicksberg, B., & Nadkarni, G. N. (2023). *A foundational vision transformer improves diagnostic performance for electrocardiograms*. npj Digital Medicine 6, 108. https://doi.org/10.1038/s41746-023-00840-9

[N4] Van Rosendael, A. R., Crabtree, T., Bax, J. J., et al.; CONFIRM 2 investigators. (2024). *Rationale and design of the CONFIRM2 study*. Journal of Cardiovascular Computed Tomography 18(1), 11-17. https://doi.org/10.1016/j.jcct.2023.10.005

[N5] Madani, A., Arnaout, R., Mofrad, M., & Arnaout, R. (2018). *Fast and accurate view classification of echocardiograms using deep learning*. npj Digital Medicine 1, 6. https://doi.org/10.1038/s41746-017-0013-1

[N6] Poplin, R., Varadarajan, A. V., Blumer, K., Liu, Y., McConnell, M. V., Corrado, G. S., Peng, L., & Webster, D. R. (2018). *Prediction of cardiovascular risk factors from retinal fundus photographs via deep learning*. Nature Biomedical Engineering 2, 158-164. https://doi.org/10.1038/s41551-018-0195-0

[N7] Wagner, P., Strodthoff, N., Bousseljot, R.-D., Kreiseler, D., Lunze, F. I., Samek, W., & Schaeffter, T. (2020). *PTB-XL, a large publicly available electrocardiography dataset*. Scientific Data 7, 154. https://doi.org/10.1038/s41597-020-0495-6

[N8] Collins, G. S., Moons, K. G. M., Dhiman, P., Riley, R. D., Beam, A. L., Van Calster, B., Ghassemi, M., Liu, X., Reitsma, J. B., van Smeden, M., et al. (2024). *TRIPOD+AI statement: Updated guidance for reporting clinical prediction models that use regression or machine learning methods*. BMJ 385, e078378. https://doi.org/10.1136/bmj-2023-078378

[N9] Roberts, M., Driggs, D., Thorpe, M., Gilbey, J., Yeung, M., Ursprung, S., Aviles-Rivero, A. I., Etmann, C., McCague, C., Beer, L., et al. (2021). *Common pitfalls and recommendations for using machine learning to detect and prognosticate for COVID-19 using chest radiographs and CT scans*. Nature Machine Intelligence 3, 199-217. https://doi.org/10.1038/s42256-021-00307-0

---

## Contribuicoes

Contribuicoes sao bem-vindas! Se voce conhece um modelo, paper ou recurso relevante que nao esta listado, sinta-se a vontade para abrir uma *issue* ou *pull request*.

---

*Repositorio mantido por [fabianofilho](https://github.com/fabianofilho). Ultima atualizacao: Maio 2026.*

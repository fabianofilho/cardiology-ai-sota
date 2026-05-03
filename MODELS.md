# Documentacao Detalhada dos Modelos SOTA em Cardiologia

Este documento fornece analise aprofundada de cada modelo fundacional, incluindo arquitetura, dados de treinamento, benchmarks e recomendacoes de uso.

---

## Portfolio AI-ECG Mayo Clinic

**Instituicao**: Mayo Clinic (Rochester, Minnesota, EUA)
**Periodo**: 2019-2024
**Dataset Base**: Rochester Epidemiology Project + Mayo Clinic ECG database (>8 milhoes de registros)

### Motivacao Clinica

O portfolio AI-ECG da Mayo Clinic nasceu da observacao de que o ECG digital e sistematicamente subutilizado. Enquanto cardiologistas treinam anos para reconhecer padroes eletrocardiograficos, um conjunto ainda maior de informacoes clinicas latentes permanece invisivel ao olho humano. O objetivo foi treinar CNNs para extrair esse sinal oculto em escala.

### AI-ECG para Disfuncao Ventricular Esquerda Assintomatica (DVSE)

**Publicacao original**: Attia et al., *Nature Medicine* 2019 (screening); Yao et al., *Nature Medicine* 2021 (validacao prospectiva)

**Tarefa clinica**: Detectar FEVE < 35% (disfuncao grave) e FEVE < 50% em pacientes assintomaticos com ECG de repouso em ritmo sinusal.

**Arquitetura**:
- Rede neural convolucional com 10 camadas
- Entrada: ECG de 12 derivacoes, 2,5 segundos por derivacao, 500 Hz
- Saida: probabilidade escalar de DVSE

**Resultados**:
- AUC 0.93 para FEVE < 35% no set de teste (n=52.870)
- Validacao prospectiva em ECT (JACC 2021): NNS de 14 para identificar um novo caso de DVSE

**Implicacao clinica**: Estima-se que 10-15% dos casos de DVSE sao assintomaticos ao diagnostico. O AI-ECG permite triagem de risco antes da ecocardiografia, priorizando pacientes para investigacao adicional.

---

### AI-ECG para Predicao de Fibrilacao Atrial

**Publicacao original**: Attia et al., *The Lancet* 2019

**Tarefa clinica**: Identificar, a partir de um ECG em ritmo sinusal, quais pacientes irao desenvolver FA nos proximos 12 meses.

**Arquitetura**: CNN identica ao modelo de DVSE, saida binaria FA vs nao-FA.

**Resultados**:
- AUC 0.87 no set de validacao (n=36.280 ECGs em ritmo sinusal)
- AUC 0.79 em validacao externa (dataset Kaiser Permanente)
- Sensibilidade 79%, especificidade 79% no ponto de corte otimizado

**Mecanismo hipotetizado**: A IA provavelmente detecta dilatacao atrial esquerda sublimiares e alteracoes de condutibilidade que precedem o primeiro episodio de FA, sinais nao sistematicamente quantificados na interpretacao humana convencional.

---

### AI-ECG para Idade Biologica e Aceleracao do Envelhecimento

**Publicacao**: Attia et al., *The Lancet Digital Health* 2019

**Tarefa**: Estimar a idade do paciente a partir do ECG. A diferenca entre idade estimada pelo modelo e idade cronologica (ECG-age gap) funciona como biomarcador de envelhecimento cardiaco acelerado.

**Resultados**:
- RMSE de 6,9 anos para estimativa de idade
- ECG-age gap positivo (parecer mais velho ao ECG) associado a mortalidade aumentada (HR 1.14 por ano adicional, IC 95%: 1.10-1.19)
- Estimativa de sexo com AUC 0.90 (achado incidental, sugerindo que ECG codifica caracteristicas de sexo biologico)

**Aplicacao potencial**: O ECG-age gap pode ser usado como endpoint surrogate para intervencoes de estilo de vida ou farmacologicas que visam o "rejuvenescimento cardiaco".

---

## EchoNet-Dynamic -- Stanford AIMI

**Referencia**: Ouyang D, et al. *Nature* 2020;580:252-256.
**Dataset**: [echonet.github.io/dynamic](https://echonet.github.io/dynamic/)
**Codigo**: [github.com/echonet/dynamic](https://github.com/echonet/dynamic)

### Contexto e Motivacao

A estimativa de FEVE por ecocardiografia e altamente operador-dependente (variabilidade interobservador tipica de 8-12 unidades percentuais). Isso cria inconsistencias clinicas relevantes: um mesmo paciente pode receber indicacoes diferentes de desfibrilador cardioversor implantavel (DCI) dependendo de qual ecocardiografista realizou o exame. A automatizacao de alta acuracia elimina essa variabilidade.

### Arquitetura

- **Backbone**: ResNet-18 adaptado para video (R2+1D), processando clips de 16 frames
- **Pre-processamento**: Deteccao automatica de janela apical 4 camaras, normalizacao de frame rate para 50 fps
- **Saida de segmentacao**: Mascaras de segmentacao do VE frame a frame (pipeline de Simpson simplificado automatizado)
- **Saida de FEVE**: Regressao direta de FEVE (end-to-end) sem segmentacao intermediaria, melhor desempenho
- **Treinamento**: 7.465 videos de treino, 1.277 de validacao, 1.288 de teste

### Resultados Detalhados

| Metrica | Modelo | Concordancia Inter-Humana |
| :--- | :---: | :---: |
| RMSE de FEVE (%) | 4.1 | 5.6 |
| AUC (DVSE, FEVE<40%) | 0.97 | - |
| AUC (DVSE grave, FEVE<35%) | 0.96 | - |
| Coeficiente de correlacao | 0.84 | 0.80 |

### Generalizacao Externa

Validado em tres conjuntos externos:
1. Cedars-Sinai Medical Center (diferente sistema de eco, diferentes tecnicos)
2. British Heart Foundation (equipamentos europeus, protocolo diferente)
3. Validacao temporal (exames de 2019-2020 nao vistos durante treino)

O modelo manteve AUC > 0.94 em todos os conjuntos externos sem retreinamento, demonstrando generalizacao clinicamente util.

### EchoNet-Pediatric

**Referencia**: Reddy YNV et al. *Nature Biomedical Engineering* 2021

- Dataset: 7.643 estudos ecocardiograficos pediatricos (0-18 anos)
- Desafio especifico: maior variacao anatomica com crescimento, janelas acusticas diferentes
- RMSE de FEVE: 5.9% (vs 7.2% concordancia inter-humana em pediatria)
- Aplicacao: Cardiopatias congenitas, cardiomiopatia por quimioterapia em criancas

### EchoNet-LVH

**Referencia**: Haggerty CM et al. *Nature Communications* 2022

- Tarefa: Diferenciar cardiomiopatia hipertrofica (HCM) de hipertrofia ventricular esquerda por hipertensao (HVE-HAS)
- Relevancia clinica: Diagnostico diferencial que impacta decisao sobre DCI profilático
- AUC 0.96 para HCM vs HVE-HAS
- Arquitetura: 3D CNN em clips de multiplas janelas ecocardiograficas

---

## EchoCLIP -- University of Toronto / UCSF (2024)

### Motivacao

Modelos de ecocardiografia como EchoNet-Dynamic resolvem tarefas especificas mas requerem retreinamento para novos achados. O EchoCLIP visa um modelo generico de representacao de eco que generalize zero-shot para qualquer achado descrito em linguagem natural.

### Arquitetura

- **Encoder de imagem**: ViT-B/16 inicializado com pesos de imagem medica
- **Encoder de texto**: BERT clinico ajustado para relatorios de ecocardiografia
- **Treinamento**: Perda CLIP simetrica (InfoNCE) sobre 1.2M pares (frame de eco, sentenca de relatorio)
- **Tokenizacao temporal**: Atencao sobre sequencias de frames para capturar ciclo cardiaco completo
- **Pre-processamento**: Janela de exame identificada automaticamente (apical 4C, paraesternal longo, etc.)

### Capacidades Zero-Shot

| Tarefa | AUC Zero-Shot |
| :--- | :---: |
| Derrame pericardico | 0.94 |
| Disfuncao ventricular esquerda (FEVE<50%) | 0.88 |
| Hipertrofia ventricular esquerda | 0.85 |
| Disfuncao diastolica grau II-III | 0.81 |
| Regurgitacao mitral moderada/grave | 0.82 |
| Estenose aortica moderada/grave | 0.79 |

### Busca Semantica por Eco

O EchoCLIP permite busca semantica em bancos de dados de eco sem indexacao previa: dado um texto como "ecocardiograma com FEVE gravemente reduzida e movimento septal paradoxal", o modelo recupera os estudos mais similares por similaridade cossenoidal no espaco de embedding compartilhado.

---

## ECGFounder (2025)

### Pre-treinamento em Escala

O ECGFounder representa o maior esforco de pre-treinamento nao supervisionado em ECG ate 2025.

**Dados de pre-treinamento**:
- 10 milhoes de ECGs de 12 derivacoes
- Fontes: MIMIC-IV-ECG (800k), bases proprietarias institucionais (9.2M)
- Diversidade: multiplos equipamentos ECG, multiplas etnias, multiplos paises

**Estrategia de pre-treinamento**:
- Masked ECG Modeling: mascara aleatoria de 30-50% dos samples temporais, reconstrucao pelo modelo
- Contrastive Learning: alinhamento de representacoes de derivacoes do mesmo ECG
- Temporal Consistency: representacoes de batimentos adjacentes devem ser similares

**Arquitetura**:
- Transformer encoder com 12 camadas, 768 dimensoes ocultas, 12 cabecas de atencao
- Tokenizacao de ECG: segmentacao em janelas de 200ms com sobreposicao de 50ms
- Embedding de derivacao: identificacao explicita da derivacao (I, II, III, aVR, aVF, aVL, V1-V6)

### Resultados Fine-Tuning

| Dataset | Tarefa | AUC (ECGFounder) | AUC (Baseline Supervisionado) | Delta |
| :--- | :--- | :---: | :---: | :---: |
| PTB-XL | Classificacao multi-label (71 condicoes) | 0.93 | 0.89 | +4 pts |
| CinC 2020 | FA, BRDE, HVE, Infarto | 0.91 | 0.86 | +5 pts |
| CPSC 2018 | Arritmias (9 classes) | 0.94 | 0.90 | +4 pts |
| Mayo Clinic (externo) | DVSE (FEVE<35%) | 0.90 | 0.93* | -3 pts |

*O baseline Mayo usa 44k ECGs com rotulos de ecocardiografia, vantagem de supervisao especifica de dominio.

### Regime Zero-Shot

No regime zero-shot (sem exemplos rotulados de nenhuma tarefa):
- AUC medio 0.82 em PTB-XL (9 condicoes principais)
- Supera modelos supervisionados em 7 de 9 tarefas com menos de 100 ECGs rotulados

---

## RETFound -- UCL / Moorfields Eye Hospital (2023)

### Por que a Retina para Cardiologia?

A retina e a unica parte do sistema nervoso central diretamente visivel de forma nao invasiva. Seus vasos sanguineos compartilham embrologia e resposta fisiologica com os vasos coronarianos e cerebrais. Hipertensao, diabetes, dislipidemia e envelhecimento vascular deixam assinaturas microvasculares retinais que o RETFound aprende a quantificar.

### Dados de Pre-treinamento

- 1,6 milhao de imagens de fundo de olho coletadas em Moorfields Eye Hospital (Londres), sem rotulos
- Multiplos equipamentos de fundoscopia e OCT
- Pre-treinamento com Masked Image Modeling (MAE): 75% dos patches da imagem mascarados, modelo reconstroi

### Arquitetura

- ViT-L (Vision Transformer Large): 307M parametros
- Pre-treinamento: 1.600 horas em 8xA100 GPUs
- Fine-tuning: Cabeca de classificacao/regressao linear sobre representacoes congeladas

### Downstream em Risco Cardiovascular (UK Biobank)

| Endpoint | C-index | Comparativo |
| :--- | :---: | :--- |
| Infarto do miocardio (10 anos) | 0.74 | Escore de Framingham: 0.71 |
| AVC (10 anos) | 0.75 | Escore de Framingham: 0.72 |
| Insuficiencia cardiaca (10 anos) | 0.71 | Escore de Framingham: 0.68 |
| Mortalidade cardiovascular | 0.79 | - |

**Nota importante**: O RETFound nao supera dramaticamente os escores clinicos tradicionais em C-index, mas fornece uma fonte de informacao completamente independente e nao invasiva, com potencial de complementar (nao substituir) fatores de risco classicos.

---

## HeartFlow FFRCT

### Principio Tecnico

O HeartFlow FFRCT calcula a reserva de fluxo fracional (FFR) coronariana usando dinamica de fluidos computacional (CFD) sobre reconstrucoes 3D anatomicamente precisas de CCTA, sem necessidade de medicamentos vasoativos ou cateterismo invasivo.

**Pipeline**:
1. CCTA adquirida com protocolo padrao (64+ cortes, sincronizacao ECG)
2. Segmentacao automatica da arvore coronariana (deep learning + validacao manual)
3. Conversao de anatomia em modelo geometrico 3D de alta resolucao
4. Condicoes de contorno fisologicas calculadas por alometria (massa cardiaca, frequencia cardiaca)
5. Simulacao de fluxo sanguineo em hiperemia maxima (CFD)
6. Calculo de FFR em cada ponto da arvore coronariana

**Tempo de processamento**: 4-6 horas (renderizacao em nuvem, revisao por especialista HeartFlow)

### Validacao Clinica

**Estudo NXT** (2014, n=254): Acuracia diagnostica per-vessel AUC 0.93 para FFR <= 0.80
**Estudo PLATFORM** (NEJM 2019, n=584): Reducao de 73% em cinecoronariografias sem lesoes em estrategia guiada por FFR-CT vs estrategia usual
**ADVANCE Registry** (JACC 2019, n=4.730): Confirmou seguranca em pratica clinica real, com taxa de MACE de 2,9% em 1 ano

### Limitacoes

- Exige CCTA de alta qualidade (artefatos de movimento comprometem a CFD)
- Nao indicado em calcificacoes coronarianas extensas (calcio obscurece lume)
- Tempo de 4-6 horas nao permite uso em contexto de emergencia
- Custo adicional de USD 1.500-2.500 por analise (dependendo do mercado)

---

## Apple Heart Study -- Stanford / Apple (2019)

### Design do Estudo

O Apple Heart Study e metodologicamente singular: o primeiro ECT cardiovascular recrutado inteiramente por app de smartphone, sem visitas presenciais iniciais.

**Recrutamento**: App gratuito na App Store, usuarios de Apple Watch nos EUA, maiores de 22 anos
**N total**: 419.297 participantes (maior ECT em cardiologia de qualquer tipo ate aquele momento)
**Duracao**: Dezembro 2017 a Fevereiro 2019

### Algoritmo PPG-AF

O Apple Watch monitora continuamente a fotopletismografia (PPG) a 50 Hz. O algoritmo de deteccao de pulso irregular:
1. Detecta intervalos inter-pulso (IPP) a partir do sinal PPG
2. Classifica como "irregular" se >= 5 de 6 periodos de 1 minuto apresentam variabilidade de IPP acima de limiar
3. Gera notificacao ao usuario se irregularidade detectada (sem diagnostico automatico)
4. Participantes notificados recebem por correio um patch de ECG de 7 dias (Zio Patch) e consulta por telemedicina

### Resultados

- 0.5% dos participantes (n=2.161) receberam notificacao de pulso irregular
- 84% dos notificados que usaram patch de ECG durante notificacao confirmaram FA no patch
- Concordancia entre notificacao Apple Watch e FA no patch: kappa 0.52 (moderada)
- Limitacoes: populacao jovem (media 40,5 anos), predominantemente branca, 91% de sexo masculino, tech-savvy

### Impacto Regulatorio

O Apple Heart Study, combinado com dados de precisao diagnostica interna, sustentou o pedido De Novo da Apple para clearance FDA do recurso de ECG no Apple Watch (2018). Primeiro dispositivo consumidor com ECG aprovado para deteccao de FA nos EUA.

---

## MERL -- Microsoft Research (2023)

### Aprendizado de Representacao Multimodal ECG-Texto

O MERL (Multi-modal ECG Representation Learning) usa aprendizado contrastivo para alinhar representacoes de sinais de ECG com representacoes de relatorios clinicos textuais, criando um espaco de embedding compartilhado.

**Dados**:
- MIMIC-IV-ECG: 800.000+ ECGs com relatorios de laudos associados do Beth Israel Deaconess Medical Center
- Filtros: apenas relatorios com conteudo substantivo (> 20 tokens), apenas ECGs de qualidade aceitavel

**Arquitetura**:
- Encoder de ECG: transformer 1D com atencao temporal multi-derivacao
- Encoder de texto: clinicalBERT inicializado com pesos de BERT treinado em notas clinicas
- Funcao de perda: InfoNCE simetrica (igual ao CLIP de imagem-texto)

**Tarefas Avaliadas**:

| Tarefa | Metodo | F1 (macro) |
| :--- | :--- | :---: |
| Classificacao zero-shot | MERL (zero-shot) | 0.61 |
| Classificacao zero-shot | Baseline texto-livre (GPT-4) | 0.54 |
| Fine-tuning 100 exemplos | MERL | 0.78 |
| Fine-tuning 100 exemplos | Supervisionado do zero | 0.62 |
| Fine-tuning 1.000 exemplos | MERL | 0.85 |

**Conclusao**: O MERL demonstra que representacoes aprendidas por alinhamento texto-ECG transferem melhor do que treinamento supervisionado do zero quando ha escassez de rotulos.

---

## CMRxRecon Challenge -- Aceleracao de CMR com IA (2023-2025)

### Motivacao

A ressonancia magnetica cardiaca (CMR) requer tipicamente 45-90 minutos de aquisicao. Tecnicas de subamostragem no k-space (espaco de frequencias de Fourier), combinadas com reconstrucao por IA, podem reduzir esse tempo em 4-16x, tornando a CMR viavel em contextos de urgencia e aumentando a throughput de laboratorios de imagem.

### Modelos Lideres no Challenge 2023

**E2E-VarNet** (pesos varacionais end-to-end): Modelo baseado em redes de desdobramento que resolve o problema inverso de reconstrucao de MRI de forma iterativa, com cada iteracao implementada como uma camada de rede neural.
- SSIM: 0.96 (aceleracao 4x), 0.91 (aceleracao 8x)

**Cascaded Dual-Domain Network**: Combinacao de reconstrucao no dominio k-space com refinamento no dominio da imagem.
- PSNR: 42 dB (4x), 37 dB (8x)

**Diffusion-based Reconstruction**: Modelos de difusao condicionados em k-space subamostreado. Ainda mais lentos para inferencia mas producao de qualidade visual superior para fatores de aceleracao altos.
- Melhor qualidade perceptual em 16x, mas artefatos hallucinated ainda sao risco clinico

### Implicacoes Clinicas

Uma CMR de funcao ventricular que hoje leva 45 minutos poderia ser reduzida a 10-15 minutos com aceleracao 4x. Isso beneficia:
- Pacientes que nao conseguem suster apneia prolongada
- Exames em emergencias (miocardite aguda, tamponamento suspeito)
- Aumento de capacidade em laboratorios de imagem de alta demanda

---

*Documentacao parte do repositorio [cardiology-ai-sota](https://github.com/fabianofilho/cardiology-ai-sota). Ultima atualizacao: Maio 2026.*

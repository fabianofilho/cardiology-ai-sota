# Guia de Implementacao: IA para Cardiologia

Este guia fornece exemplos praticos de codigo para as principais tarefas de IA em cardiologia, usando modelos open-source e datasets publicos.

---

## Pre-requisitos

```bash
pip install torch torchvision torchaudio
pip install transformers datasets
pip install wfdb  # para leitura de ECG em formato PhysioNet
pip install neurokit2  # processamento de ECG
pip install ecgmentations  # aumentacao de ECG
pip install pydicom  # para imagens DICOM (eco, CCTA, CMR)
pip install opencv-python
pip install scikit-learn matplotlib seaborn
```

---

## 1. Classificacao de ECG com PTB-XL

O PTB-XL e o maior dataset publico de ECG de 12 derivacoes rotulado por especialistas (21.837 ECGs, 71 condicoes). E o benchmark padrao para comparacao de modelos de ECG.

### Download e Pre-processamento

```python
import wfdb
import numpy as np
import pandas as pd
from pathlib import Path

# Download do PTB-XL via PhysioNet
# wget -r -N -c -np https://physionet.org/files/ptb-xl/1.0.3/
PTB_XL_PATH = Path("ptb-xl/")

def load_ptbxl(ptbxl_path, sampling_rate=100):
    """Carrega o dataset PTB-XL completo."""
    Y = pd.read_csv(ptbxl_path / "ptbxl_database.csv", index_col="ecg_id")
    Y.scp_codes = Y.scp_codes.apply(lambda x: ast.literal_eval(x))
    
    X = load_raw_data(Y, sampling_rate, ptbxl_path)
    return X, Y

def load_raw_data(df, sampling_rate, path):
    """Carrega dados brutos de ECG."""
    if sampling_rate == 100:
        data = [wfdb.rdsamp(path / f) for f in df.filename_lr]
    else:
        data = [wfdb.rdsamp(path / f) for f in df.filename_hr]
    data = np.array([signal for signal, meta in data])
    return data

import ast

X, Y = load_ptbxl(PTB_XL_PATH, sampling_rate=100)
# X.shape: (21837, 1000, 12)  -> 10 seg x 100 Hz x 12 derivacoes
# Y: DataFrame com metadados e rotulos SCP

# Mapeamento de condicoes principais
scp_statements = pd.read_csv(PTB_XL_PATH / "scp_statements.csv", index_col=0)

def aggregate_diagnostic(y_dict, agg_df):
    """Agrega codigos SCP em categorias diagnosticas."""
    tmp = []
    for key in y_dict.keys():
        if key in agg_df.index:
            c = agg_df.loc[key].diagnostic_class
            if str(c) != "nan":
                tmp.append(c)
    return list(set(tmp))

Y["diagnostic_superclass"] = Y.scp_codes.apply(
    aggregate_diagnostic, agg_df=scp_statements
)

print(Y.diagnostic_superclass.value_counts())
# NORM     9514  (Normal)
# CD       4907  (Conduction Disturbance)
# HYP      2649  (Hypertrophy)
# MI       2473  (Myocardial Infarction)
# STTC     5237  (ST/T Change)
```

### Modelo Baseline: CNN 1D para Classificacao de ECG

```python
import torch
import torch.nn as nn
from torch.utils.data import Dataset, DataLoader

class ECGDataset(Dataset):
    def __init__(self, X, y, augment=False):
        self.X = torch.FloatTensor(X).permute(0, 2, 1)  # (N, 12, 1000)
        self.y = torch.FloatTensor(y)
        self.augment = augment
    
    def __len__(self):
        return len(self.X)
    
    def __getitem__(self, idx):
        x = self.X[idx]
        if self.augment:
            # Aumentacao: adicionar ruido gaussiano leve
            x = x + 0.01 * torch.randn_like(x)
        return x, self.y[idx]

class ECGClassifier(nn.Module):
    """CNN 1D para classificacao de ECG de 12 derivacoes."""
    
    def __init__(self, num_classes=5, num_leads=12):
        super().__init__()
        
        self.conv_blocks = nn.Sequential(
            self._make_block(num_leads, 64, kernel_size=15, stride=2),
            self._make_block(64, 128, kernel_size=11, stride=2),
            self._make_block(128, 256, kernel_size=9, stride=2),
            self._make_block(256, 512, kernel_size=7, stride=2),
        )
        
        self.global_avg_pool = nn.AdaptiveAvgPool1d(1)
        self.classifier = nn.Sequential(
            nn.Linear(512, 256),
            nn.ReLU(),
            nn.Dropout(0.3),
            nn.Linear(256, num_classes),
        )
    
    def _make_block(self, in_ch, out_ch, kernel_size, stride):
        return nn.Sequential(
            nn.Conv1d(in_ch, out_ch, kernel_size, stride=stride, padding=kernel_size//2),
            nn.BatchNorm1d(out_ch),
            nn.ReLU(),
            nn.MaxPool1d(2),
        )
    
    def forward(self, x):
        x = self.conv_blocks(x)
        x = self.global_avg_pool(x).squeeze(-1)
        return self.classifier(x)

# Treinamento
model = ECGClassifier(num_classes=5)
optimizer = torch.optim.Adam(model.parameters(), lr=1e-3, weight_decay=1e-4)
criterion = nn.BCEWithLogitsLoss()

def train_epoch(model, loader, optimizer, criterion, device):
    model.train()
    total_loss = 0
    for X_batch, y_batch in loader:
        X_batch, y_batch = X_batch.to(device), y_batch.to(device)
        optimizer.zero_grad()
        logits = model(X_batch)
        loss = criterion(logits, y_batch)
        loss.backward()
        optimizer.step()
        total_loss += loss.item()
    return total_loss / len(loader)
```

---

## 2. EchoNet-Dynamic: Estimativa de FEVE

### Inferencia com Modelo Pre-Treinado

```python
import torch
import torchvision
import cv2
import numpy as np

def load_echo_video(video_path, target_size=(112, 112), target_frames=16):
    """Carrega e pre-processa video de ecocardiografia."""
    cap = cv2.VideoCapture(video_path)
    frames = []
    
    while cap.isOpened():
        ret, frame = cap.read()
        if not ret:
            break
        # Converter para grayscale (eco e preto e branco)
        frame = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
        frame = cv2.resize(frame, target_size)
        frames.append(frame)
    
    cap.release()
    
    # Subsamplar para target_frames frames igualmente espacados
    indices = np.linspace(0, len(frames) - 1, target_frames, dtype=int)
    frames = np.array([frames[i] for i in indices])
    
    # Normalizar e adicionar dimensao de canal
    frames = frames.astype(np.float32) / 255.0
    frames = np.expand_dims(frames, axis=0)  # (1, T, H, W)
    
    return torch.FloatTensor(frames)

class EchoNetEF(nn.Module):
    """Versao simplificada do EchoNet-Dynamic para estimativa de FEVE."""
    
    def __init__(self):
        super().__init__()
        # Usar R3D_18 pre-treinado como backbone
        self.backbone = torchvision.models.video.r3d_18(pretrained=False)
        # Adaptar primeira camada para 1 canal (eco grayscale)
        self.backbone.stem[0] = nn.Conv3d(
            1, 64, kernel_size=(3, 7, 7), stride=(1, 2, 2), padding=(1, 3, 3), bias=False
        )
        # Substituir cabeca de classificacao por regressao
        self.backbone.fc = nn.Linear(512, 1)
    
    def forward(self, x):
        # x: (batch, channel=1, T, H, W)
        x = x.unsqueeze(1)  # adicionar dimensao de canal
        x = x.permute(0, 1, 2, 3, 4)  # (B, C, T, H, W)
        return self.backbone(x).squeeze(-1)

# Carregar pesos pre-treinados (disponivel em echonet.github.io)
model = EchoNetEF()
# model.load_state_dict(torch.load("echonet_ef_weights.pt"))

def predict_ef(video_path, model, device="cpu"):
    """Prediz FEVE a partir de video de ecocardiografia."""
    model.eval()
    video = load_echo_video(video_path).to(device)
    
    with torch.no_grad():
        ef_pred = model(video.unsqueeze(0)).item()
    
    return ef_pred

# Exemplo de uso
ef = predict_ef("eco_apical_4c.avi", model)
print(f"FEVE estimada: {ef:.1f}%")
print(f"Classificacao: {'Disfuncao grave' if ef < 35 else 'Disfuncao moderada' if ef < 50 else 'Preservada'}")
```

---

## 3. Analise de CMR com Segmentacao Biventricular

### Segmentacao com nnU-Net

```bash
# Instalacao do nnU-Net
pip install nnunetv2

# Download de modelo pre-treinado para ACDC (CMR segmentacao)
nnUNetv2_download_pretrained_model_by_url \
  https://zenodo.org/record/7782313/files/Dataset027_ACDC.zip
```

```python
import SimpleITK as sitk
import numpy as np

def load_cmr_volume(dicom_folder):
    """Carrega volume de CMR a partir de pasta DICOM."""
    reader = sitk.ImageSeriesReader()
    dicom_names = reader.GetGDCMSeriesFileNames(dicom_folder)
    reader.SetFileNames(dicom_names)
    image = reader.Execute()
    return image

def calculate_cardiac_volumes(segmentation, spacing_mm3):
    """Calcula volumes ventriculares a partir da segmentacao.
    
    Convencao de rotulos (ACDC):
    0 = background
    1 = ventriculo direito (VD)
    2 = miocardio do ventriculo esquerdo (MIO)
    3 = ventriculo esquerdo (VE)
    """
    voxel_vol_ml = np.prod(spacing_mm3) / 1000.0  # mm3 para ml
    
    seg_array = sitk.GetArrayFromImage(segmentation)
    
    lv_vol = np.sum(seg_array == 3) * voxel_vol_ml
    rv_vol = np.sum(seg_array == 1) * voxel_vol_ml
    myo_mass = np.sum(seg_array == 2) * voxel_vol_ml * 1.05  # densidade miocardica
    
    return {
        "LV_volume_ml": lv_vol,
        "RV_volume_ml": rv_vol,
        "myocardial_mass_g": myo_mass,
    }

def calculate_lvef(ed_volume_ml, es_volume_ml):
    """Calcula FEVE a partir de volumes em diastole e sistole."""
    sv = ed_volume_ml - es_volume_ml
    ef = (sv / ed_volume_ml) * 100
    return ef, sv

# Pipeline completo
cmr_ed = load_cmr_volume("patient_001/ED/")  # Diastole final
cmr_es = load_cmr_volume("patient_001/ES/")  # Sistole final

# Rodar nnU-Net para segmentacao (via CLI)
# nnUNetv2_predict -i input_folder -o output_folder -d 027 -c 2d

# Calcular volumes
spacing = cmr_ed.GetSpacing()  # (x_mm, y_mm, z_mm)
ed_vols = calculate_cardiac_volumes(seg_ed, spacing)
es_vols = calculate_cardiac_volumes(seg_es, spacing)

ef, sv = calculate_lvef(ed_vols["LV_volume_ml"], es_vols["LV_volume_ml"])
print(f"EDVI: {ed_vols['LV_volume_ml']:.0f} ml")
print(f"ESVI: {es_vols['LV_volume_ml']:.0f} ml")
print(f"Volume sistolico: {sv:.0f} ml")
print(f"FEVE: {ef:.1f}%")
print(f"Massa miocardica: {ed_vols['myocardial_mass_g']:.0f} g")
```

---

## 4. Deteccao de FA por PPG (Wearable)

### Pre-processamento de Sinal PPG

```python
import neurokit2 as nk
import numpy as np
from scipy.signal import find_peaks

def process_ppg_for_af(ppg_signal, sampling_rate=50):
    """
    Processa sinal PPG de wearable para deteccao de FA.
    
    Entrada: sinal PPG bruto (numpy array) em sampling_rate Hz
    Saida: features de variabilidade de ritmo + classificacao
    """
    # Limpar e normalizar sinal PPG
    ppg_cleaned = nk.ppg_clean(ppg_signal, sampling_rate=sampling_rate)
    
    # Detectar picos sistolicos (equivalente ao pico R no ECG)
    peaks, _ = nk.ppg_findpeaks(ppg_cleaned, sampling_rate=sampling_rate)
    peak_indices = peaks["PPG_Peaks"]
    
    # Calcular intervalos inter-pulso (IPI) em ms
    ipi_ms = np.diff(peak_indices) * (1000 / sampling_rate)
    
    if len(ipi_ms) < 10:
        return None, "Sinal insuficiente"
    
    # Features de variabilidade de ritmo (HRV)
    features = extract_hrv_features(ipi_ms)
    
    # Classificar FA vs ritmo sinusal
    af_probability = classify_af(features)
    
    return af_probability, features

def extract_hrv_features(ipi_ms):
    """Extrai features de HRV no dominio do tempo."""
    return {
        "mean_ipi": np.mean(ipi_ms),
        "sdnn": np.std(ipi_ms),              # desvio padrao de todos os IPI
        "rmssd": np.sqrt(np.mean(np.diff(ipi_ms)**2)),  # RMSSD
        "pnn50": np.sum(np.abs(np.diff(ipi_ms)) > 50) / len(ipi_ms),  # pNN50
        "cv_ipi": np.std(ipi_ms) / np.mean(ipi_ms),    # coeficiente de variacao
        # Features especificas para FA: irregularidade absoluta
        "mean_abs_diff": np.mean(np.abs(np.diff(ipi_ms))),
        "irregularity_index": np.sum(np.abs(np.diff(ipi_ms)) > 20) / len(ipi_ms),
    }

def classify_af(features):
    """
    Classificador simples baseado em limiares (para fins didaticos).
    Em producao, usar modelo treinado (XGBoost, LSTM, etc.)
    """
    # Ritmo sinusal tipico: RMSSD baixo, SDNN moderado, irregularidade baixa
    # FA tipica: SDNN alto (>100ms), irregularidade alta, sem onda P
    
    af_score = 0
    if features["sdnn"] > 100:
        af_score += 0.3
    if features["irregularity_index"] > 0.4:
        af_score += 0.4
    if features["mean_abs_diff"] > 50:
        af_score += 0.3
    
    return min(af_score, 1.0)

# Exemplo de uso
import numpy as np

# Simular sinal PPG (em producao, viria do Apple Watch/Fitbit via API)
t = np.linspace(0, 60, 60 * 50)  # 60 segundos a 50 Hz
ppg_simulated = np.sin(2 * np.pi * 1.2 * t) + 0.1 * np.random.randn(len(t))

af_prob, features = process_ppg_for_af(ppg_simulated, sampling_rate=50)
print(f"Probabilidade de FA: {af_prob:.1%}")
print(f"SDNN: {features['sdnn']:.1f} ms")
print(f"RMSSD: {features['rmssd']:.1f} ms")
```

---

## 5. Predicao de Risco Cardiovascular Multimodal

### Pipeline de Risco Integrado (ECG + Dados Clinicos)

```python
import torch
import torch.nn as nn
import pandas as pd
import numpy as np
from sklearn.preprocessing import StandardScaler

class CardiovascularRiskModel(nn.Module):
    """
    Modelo multimodal para predicao de MACE em 5 anos.
    Integra: ECG (embedding) + features clinicas estruturadas.
    """
    
    def __init__(self, ecg_dim=512, clinical_dim=20, hidden_dim=256):
        super().__init__()
        
        # Encoder de ECG (pre-treinado, congelado inicialmente)
        self.ecg_encoder = ECGEncoder(output_dim=ecg_dim)
        
        # Encoder de features clinicas
        self.clinical_encoder = nn.Sequential(
            nn.Linear(clinical_dim, 128),
            nn.ReLU(),
            nn.Dropout(0.2),
            nn.Linear(128, 128),
            nn.ReLU(),
        )
        
        # Fusao multimodal (concatenacao + atencao)
        self.fusion = nn.Sequential(
            nn.Linear(ecg_dim + 128, hidden_dim),
            nn.ReLU(),
            nn.Dropout(0.3),
            nn.Linear(hidden_dim, 64),
            nn.ReLU(),
        )
        
        # Cabeca de predicao (probabilidade de MACE em 5 anos)
        self.predictor = nn.Linear(64, 1)
    
    def forward(self, ecg, clinical_features):
        ecg_emb = self.ecg_encoder(ecg)
        clinical_emb = self.clinical_encoder(clinical_features)
        
        fused = torch.cat([ecg_emb, clinical_emb], dim=-1)
        fused = self.fusion(fused)
        
        return torch.sigmoid(self.predictor(fused)).squeeze(-1)

def prepare_clinical_features(df):
    """
    Pre-processa features clinicas para o modelo de risco.
    
    Features incluidas (seguindo escore de Framingham + extensoes):
    - Idade, sexo biologico
    - PAS, PAD
    - Colesterol total, HDL, LDL
    - Glicemia de jejum / HbA1c
    - Tabagismo (pack-years)
    - IMC
    - Historia familiar de DCV precoce
    - Uso de estatina, anti-hipertensivo, AAS
    - Creatinina / TFG estimada
    - PCR ultrassensivel
    - BNP / NT-proBNP
    """
    feature_cols = [
        "age", "sex_male", "sbp", "dbp",
        "total_chol", "hdl", "ldl",
        "fasting_glucose", "hba1c",
        "pack_years_smoking", "current_smoker",
        "bmi",
        "family_history_premature_cvd",
        "on_statin", "on_antihypertensive", "on_aspirin",
        "creatinine", "egfr",
        "hsCRP", "nt_probnp",
    ]
    
    X = df[feature_cols].copy()
    
    # Imputacao por mediana (em producao usar imputer treinado)
    X = X.fillna(X.median())
    
    scaler = StandardScaler()
    X_scaled = scaler.fit_transform(X)
    
    return torch.FloatTensor(X_scaled), scaler

# Interpretabilidade com SHAP
def explain_risk_prediction(model, ecg, clinical_features, feature_names):
    """Gera explicacao SHAP para uma predicao de risco individual."""
    import shap
    
    # Usar KernelExplainer para modelo de caixa-preta
    def predict_fn(clinical_array):
        clinical_tensor = torch.FloatTensor(clinical_array)
        with torch.no_grad():
            return model(ecg.repeat(len(clinical_array), 1), clinical_tensor).numpy()
    
    background = clinical_features[:100]  # amostra de referencia
    explainer = shap.KernelExplainer(predict_fn, background)
    shap_values = explainer.shap_values(clinical_features[:1])
    
    shap.waterfall_plot(
        shap.Explanation(
            values=shap_values[0],
            base_values=explainer.expected_value,
            feature_names=feature_names,
        )
    )
```

---

## 6. Benchmarking e Avaliacao Clinica

### Curvas ROC e Calibracao para Modelos de Cardiologia

```python
import numpy as np
from sklearn.metrics import roc_auc_score, average_precision_score
from sklearn.calibration import calibration_curve
import matplotlib.pyplot as plt

def evaluate_cardiac_model(y_true, y_pred_prob, model_name, positive_label="FA"):
    """
    Avaliacao padrao para modelos de classificacao em cardiologia.
    Inclui AUC-ROC, AUC-PR, calibracao e metricas clinicas.
    """
    
    # Metricas de discriminacao
    auroc = roc_auc_score(y_true, y_pred_prob)
    auprc = average_precision_score(y_true, y_pred_prob)
    
    # Ponto de operacao: Youden index (maximiza sensibilidade + especificidade)
    from sklearn.metrics import roc_curve
    fpr, tpr, thresholds = roc_curve(y_true, y_pred_prob)
    youden_idx = np.argmax(tpr - fpr)
    optimal_threshold = thresholds[youden_idx]
    
    y_pred = (y_pred_prob >= optimal_threshold).astype(int)
    
    from sklearn.metrics import classification_report, confusion_matrix
    cm = confusion_matrix(y_true, y_pred)
    tn, fp, fn, tp = cm.ravel()
    
    sensitivity = tp / (tp + fn)
    specificity = tn / (tn + fp)
    ppv = tp / (tp + fp)
    npv = tn / (tn + fn)
    
    # NNS: numero necessario para triar
    prevalence = y_true.mean()
    nns = 1 / (sensitivity * prevalence) if sensitivity > 0 else float("inf")
    
    print(f"\n=== Avaliacao: {model_name} (target: {positive_label}) ===")
    print(f"AUC-ROC:       {auroc:.3f}")
    print(f"AUC-PR:        {auprc:.3f}")
    print(f"Threshold:     {optimal_threshold:.3f} (Youden)")
    print(f"Sensibilidade: {sensitivity:.1%}")
    print(f"Especificidade:{specificity:.1%}")
    print(f"VPP:           {ppv:.1%}")
    print(f"VPN:           {npv:.1%}")
    print(f"NNS:           {nns:.0f} pacientes/caso detectado")
    
    # Plot calibracao
    prob_true, prob_pred = calibration_curve(y_true, y_pred_prob, n_bins=10)
    
    fig, axes = plt.subplots(1, 2, figsize=(12, 5))
    
    # Curva ROC
    axes[0].plot(fpr, tpr, label=f"AUC = {auroc:.3f}")
    axes[0].plot([0, 1], [0, 1], "k--", alpha=0.5)
    axes[0].scatter(fpr[youden_idx], tpr[youden_idx], c="red", s=100, zorder=5,
                    label=f"Threshold otimo = {optimal_threshold:.2f}")
    axes[0].set_xlabel("1 - Especificidade (FPR)")
    axes[0].set_ylabel("Sensibilidade (TPR)")
    axes[0].set_title(f"Curva ROC: {model_name}")
    axes[0].legend()
    
    # Curva de calibracao
    axes[1].plot(prob_pred, prob_true, "s-", label=model_name)
    axes[1].plot([0, 1], [0, 1], "k--", alpha=0.5, label="Calibracao perfeita")
    axes[1].set_xlabel("Probabilidade predita")
    axes[1].set_ylabel("Fracao de positivos reais")
    axes[1].set_title("Calibracao do Modelo")
    axes[1].legend()
    
    plt.tight_layout()
    plt.savefig(f"avaliacao_{model_name.replace(' ', '_')}.png", dpi=150)
    plt.show()
    
    return {
        "auroc": auroc,
        "auprc": auprc,
        "sensitivity": sensitivity,
        "specificity": specificity,
        "ppv": ppv,
        "npv": npv,
        "nns": nns,
    }

# Analise de equidade (fairness)
def fairness_analysis(y_true, y_pred_prob, subgroups_df, subgroup_col):
    """Compara AUC-ROC entre subgrupos demograficos."""
    results = {}
    
    for group in subgroups_df[subgroup_col].unique():
        mask = subgroups_df[subgroup_col] == group
        if mask.sum() < 30:
            continue
        
        auc = roc_auc_score(y_true[mask], y_pred_prob[mask])
        results[group] = {"auc": auc, "n": mask.sum()}
    
    print(f"\n=== Analise de Equidade por {subgroup_col} ===")
    for group, metrics in results.items():
        print(f"  {group}: AUC = {metrics['auc']:.3f} (n={metrics['n']})")
    
    aucs = [v["auc"] for v in results.values()]
    print(f"  Amplitude max-min: {max(aucs) - min(aucs):.3f}")
    print(f"  Alertar se > 0.05 de diferenca entre grupos")
    
    return results
```

---

## 7. Recursos e Datasets Publicos

### Datasets de ECG

| Dataset | Acesso | Tamanho | Licenca |
| :--- | :--- | :--- | :--- |
| PTB-XL | [physionet.org/ptb-xl](https://physionet.org/content/ptb-xl/) | 21.837 ECGs | CC-BY 4.0 |
| MIMIC-IV-ECG | [physionet.org/mimic-iv-ecg](https://physionet.org/content/mimic-iv-ecg/) | 800k+ ECGs | PhysioNet Credentialed |
| CinC 2020 | [physionet.org/challenge-2020](https://physionet.org/content/challenge-2020/) | 43.101 ECGs | CC-BY 4.0 |
| CPSC 2018 | [physionet.org/cpsc2018](https://physionet.org/content/cpsc2018/) | 6.877 ECGs | CC-BY 4.0 |

### Datasets de Ecocardiografia

| Dataset | Acesso | Tamanho | Licenca |
| :--- | :--- | :--- | :--- |
| EchoNet-Dynamic | [echonet.github.io/dynamic](https://echonet.github.io/dynamic/) | 10.030 videos | CC-BY 4.0 |
| EchoNet-Pediatric | [echonet.github.io/pediatric](https://echonet.github.io/pediatric/) | 7.643 estudos | CC-BY 4.0 |

### Datasets de CMR

| Dataset | Acesso | Tamanho | Licenca |
| :--- | :--- | :--- | :--- |
| ACDC Challenge | [creatis.insa-lyon.fr/acdc](https://www.creatis.insa-lyon.fr/Challenge/acdc/) | 150 pacientes | CC-BY 4.0 |
| CMRxRecon | [cmrxrecon.github.io](https://cmrxrecon.github.io/) | 300 sujeitos | CC-BY-NC 4.0 |

---

*Guia parte do repositorio [cardiology-ai-sota](https://github.com/fabianofilho/cardiology-ai-sota). Ultima atualizacao: Maio 2026.*

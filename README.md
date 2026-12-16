# Cyber-Forensics Studio — Deepfake Verification Web App (Phase 8)

Authenticated, chain-of-custody compliant Streamlit workbench for cybersecurity and digital forensic investigators powered by the **5-Domain Xception + DAFG Gated Fusion + Dual-Level SHAP & Verdict-Gated MDCM** pipeline.

---

## Security & Forensic Architecture
* **Authenticated Investigator Access:** PBKDF2-HMAC-SHA256 password hashing (260,000 iterations + per-user CSPRNG salt), NIST-aligned password strength validation, 5-attempt brute-force lockout, role-based access (`Lead Auditor / Admin`, `Senior Forensic Analyst`, `Cyber Investigator`), and 30-minute idle workstation lock.
* **First-Time Setup Wizard:** Zero hardcoded default passwords — on first launch, initialize your Lead Auditor account securely on screen.
* **ISO/IEC 27037 Evidence Integrity:** Computes dual **SHA-256 / SHA-512** hashes on upload, guards against decompression-bomb and spoofed payloads, extracts EXIF software/camera clues, and stores uploads in an immutable `evidence_vault/`.
* **Tamper-Evident Audit Chain:** 7-table SQLite chain-of-custody database (`INVESTIGATOR`, `FORENSIC_CASE`, `EVIDENCE_IMAGE`, `BRANCH_ANALYSIS`, `FUSION_VERDICT`, `XAI_ARTIFACT`, `AUDIT_CERTIFICATE`) plus hash-chained `SECURITY_AUDIT_LOG` verifiable in the Admin tab.

---

## Setup & Running Locally

### 1. Place Trained Model Artifacts in `web_app/models/`
Copy your trained Phase 1–6 outputs from Kaggle into `web_app/models/`:
* `xception_original_299_best.keras`
* `xception_ela_299_best.keras`
* `xception_noise_299_best.keras`
* `xception_fft_299_best.keras`
* `xception_chroma_299_best.keras`
* `dafg_fusion_model_299.keras`
* `lr_meta_fusion_299.joblib`
* `gb_meta_fusion_299.joblib`
* `dafg_quality_scaler.joblib`
* `fusion_299_metrics.json` *(optional, defaults to `0.54` threshold)*

### 2. Install Dependencies & Launch
```bash
cd web_app
pip install -r requirements.txt
streamlit run app.py
```

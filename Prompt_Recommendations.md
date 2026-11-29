# Prompt Recommendations from the Expert System

Generated automatically on 29 November 2026, 14:09.

Each prompt below has already been filled with real facts from this analysis session and can be copied directly into any chat service.


## 1. Design a procedure for separating a lot mixed by type

- Code: `RP01`
- Priority: **high** | Category: perbaikan_model | Source: aturan_sistem
- Reason recommended: Derived from automatic finding KASUS_A_CAMPURAN_VARIETAS: Case A (Harvest/Seed Mixed by Type or Variety) has critical status: Predicted lot purity is 20.0% (dominant class Class_C_Compacta); safe threshold >= 95%, critical < 85%.
- Expected output: A staged sorting procedure + purity indicators to monitor.

```text
[Design a procedure for separating a lot mixed by type]

Role: you are an expert-system analyst based on IF-THEN rules for shape classification.

Task:
The automatic check finding coded KASUS_A_CAMPURAN_VARIETAS (high level) reads: "Case A (Harvest/Seed Mixed by Type or Variety) has critical status: Predicted lot purity is 20.0% (dominant class Class_C_Compacta); safe threshold >= 95%, critical < 85%."
Initial system suggestion: Separate the seeds by their shape characteristics. Type Class_A_Rondala: short axis (minor axis) length is relatively low; shape elongation (eccentricity) is relatively low. Type Class_B_Ovalis: long axis (major axis) length is relatively high; shape elongation (eccentricity) is relatively high. Type Class_C_Compacta: roundness is relatively high; area size is relatively high. Type Class_D_Elongata: short axis (minor axis) length is relatively low; shape elongation (eccentricity) is relatively high. Sort in stages: for small quantities, sort by hand on a contrasting-colored surface; for large quantities, use sieves or a sorting machine. Repeat until each group looks uniform.

1. Explain the most likely cause of this finding based on the numbers in the fact block.
2. Propose 3 concrete follow-up steps, ordered from the cheapest and fastest in impact.
3. State which metrics must be monitored to make sure those steps succeed.

Expected output: A staged sorting procedure + purity indicators to monitor.

Ground rules: use ONLY the numbers in the fact block below. Do not invent numbers, class names, or new feature names. If some information is not available, state that the data is not available.

=== FACT BLOCK ===
{
  "skenario_pertanian": {
    "sumber_lot": "internal test data (simulation of a single harvest lot)",
    "n_sampel_lot": 1250,
    "n_tak_terklasifikasi": 0,
    "persen_tak_terklasifikasi": 0.0,
    "n_tak_pasti": 0,
    "persen_tak_pasti": 0.0,
    "ringkasan_status": {
      "A": "kritis",
      "B": "aman",
      "C": "aman"
    },
    "jumlah_kasus_perlu_tindakan": 1,
    "kasus": [
      {
        "kode": "A",
        "kunci": "campuran_varietas",
        "judul": "Harvest/Seed Mixed by Type or Variety",
        "status": "kritis",
        "status_label_petani": "IMMEDIATE ACTION NEEDED",
        "angka": {
          "n_terklasifikasi": 1250,
          "kelas_dominan": "Class_C_Compacta",
          "kemurnian_persen": 20.0,
          "campuran_persen": 80.0,
          "komposisi_persen": {
            "Class_C_Compacta": 20.0,
            "Class_E_Silindris": 20.0,
            "Class_A_Rondala": 20.0,
            "Class_B_Ovalis": 20.0,
            "Class_D_Elongata": 20.0
          },
          "ciri_pembeda_per_kelas": {
            "Class_A_Rondala": "short axis (minor axis) length is relatively low; shape elongation (eccentricity) is relatively low",
            "Class_B_Ovalis": "long axis (major axis) length is relatively high; shape elongation (eccentricity) is relatively high",
            "Class_C_Compacta": "roundness is relatively high; area size is relatively high",
            "Class_D_Elongata": "short axis (minor axis) length is relatively low; shape elongation (eccentricity) is relatively high",
            "Class_E_Silindris": "long axis (major axis) length is relatively high; shape elongation (eccentricity) is relatively low"
          }
        },
        "temuan_teknis": "Predicted lot purity is 20.0% (dominant class Class_C_Compacta); safe threshold >= 95%, critical < 85%.",
        "narasi_petani": "This sample is quite heavily mixed: Class_C_Compacta is only 20.0% while the rest is Class_E_Silindris 20.0%, Class_A_Rondala 20.0%, Class_B_Ovalis 20.0%, Class_D_Elongata 20.0%. A lot like this is not yet fit to be sold as a single type or used as seed before it is separated.",
        "langkah_prioritas": [
          "Separate the seeds by their shape characteristics. Type Class_A_Rondala: short axis (minor axis) length is relatively low; shape elongation (eccentricity) is relatively low. Type Class_B_Ovalis: long axis (major axis) length is relatively high; shape elongation (eccentricity) is relatively high. Type Class_C_Compacta: roundness is relatively high; area size is relatively high. Type Class_D_Elongata: short axis (minor axis) length is relatively low; shape elongation (eccentricity) is relatively high.",
          "Sort in stages: for small quantities, sort by hand on a contrasting-colored surface; for large quantities, use sieves or a sorting machine. Repeat until each group looks uniform.",
          "Store each group in a separate sack/container and label it (type, harvest date, plot of origin)."
        ],
        "kapan_ahli": "Contact the PPL or BPSB if the lot will be sold/planted as seed, or if the mix is still large after re-sorting."
      },
      {
        "kode": "B",
        "kunci": "biji_abnormal",
        "judul": "Damaged, Defective, or Abnormally Shaped Seeds",
        "status": "aman",
        "status_label_petani": "SAFE",
        "angka": {
          "n_dicek": 1250,
          "n_abnormal": 0
... (truncated; full details are in the report)
```

## 2. Strengthen the rules for class Class_B_Ovalis

- Code: `RP02`
- Priority: **high** | Category: perbaikan_model | Source: aturan_sistem
- Reason recommended: The number of rules for class Class_B_Ovalis (4) is below the average (6.2).
- Expected output: A list of candidate new rules + their validation plan.

```text
[Strengthen the rules for class Class_B_Ovalis]

Role: you are an expert-system analyst based on IF-THEN rules for shape classification.

Task:
Class Class_B_Ovalis is explained by only 4 rules, while the per-class average is 6.2 rules.

1. Compare the characteristics of class Class_B_Ovalis with the other classes using the feature statistics in the fact block.
2. Propose the most promising combinations of features and threshold directions (greater / smaller) for separating this class.
3. For each proposal, explain how to validate it against the real data (confidence, support, and K-Fold stability).

Expected output: A list of candidate new rules + their validation plan.

Ground rules: use ONLY the numbers in the fact block below. Do not invent numbers, class names, or new feature names. If some information is not available, state that the data is not available.

=== FACT BLOCK ===
{
  "dataset": {
    "n_sampel": 5000,
    "n_fitur": 12,
    "daftar_fitur": [
      "Area",
      "Perimeter",
      "Major_Axis_Length",
      "Minor_Axis_Length",
      "Convex_Area",
      "Equiv_Diameter",
      "Eccentricity",
      "Solidity",
      "Extent",
      "Roundness",
      "Aspect_Ratio",
      "Compactness"
    ],
    "n_kelas": 5,
    "daftar_kelas": [
      "Class_A_Rondala",
      "Class_B_Ovalis",
      "Class_C_Compacta",
      "Class_D_Elongata",
      "Class_E_Silindris"
    ],
    "distribusi_kelas": {
      "Class_B_Ovalis": 1000,
      "Class_C_Compacta": 1000,
      "Class_A_Rondala": 1000,
      "Class_D_Elongata": 1000,
      "Class_E_Silindris": 1000
    },
    "rasio_ketidakseimbangan": 1.0,
    "statistik_fitur": {
      "Area": {
        "min": 8958.0,
        "max": 54637.0,
        "mean": 32416.609,
        "std": 11591.2267
      },
      "Perimeter": {
        "min": 324.33,
        "max": 1026.04,
        "mean": 692.6812,
        "std": 197.6145
      },
      "Major_Axis_Length": {
        "min": 131.9,
        "max": 377.83,
        "mean": 260.2689,
        "std": 67.5495
      },
      "Minor_Axis_Length": {
        "min": 70.22,
        "max": 262.87,
        "mean": 179.7768,
        "std": 51.4431
      },
      "Convex_Area": {
        "min": 7814.0,
        "max": 56220.0,
        "mean": 33047.4756,
        "std": 12088.939
      },
      "Equiv_Diameter": {
        "min": 110.33,
        "max": 261.43,
        "mean": 183.2714,
        "std": 36.1138
      },
      "Eccentricity": {
        "min": 0.2071,
        "max": 0.99,
        "mean": 0.6653,
        "std": 0.2271
      },
      "Solidity": {
        "min": 0.9276,
        "max": 0.999,
        "mean": 0.9869,
        "std": 0.0158
      },
      "Extent": {
        "min": 0.4,
        "max": 0.95,
        "mean": 0.7553,
        "std": 0.21
      },
      "Roundness": {
        "min": 0.3552,
        "max": 0.98,
        "mean": 0.7476,
        "std": 0.2008
      },
      "Aspect_Ratio": {
        "min": 1.0,
        "max": 2.6623,
        "mean": 1.5,
        "std": 0.54
      },
      "Compactness": {
        "min": 1.0,
        "max": 1.2403,
        "mean": 1.0171,
        "std": 0.0385
      }
    }
  },
  "basis_aturan": {
    "n_rule": 31,
    "distribusi_sumber": {
      "surrogate_forest": 10,
      "interaksi_pasangan": 9,
      "statistik_persentil": 12
    },
    "n_rule_per_kelas": {
      "Class_A_Rondala": 9,
      "Class_B_Ovalis": 4,
      "Class_C_Compacta": 7,
      "Class_D_Elongata": 5,
      "Class_E_Silindris": 6
    },
    "kelas_punya_rule": [
      "Class_A_Rondala",
      "Class_B_Ovalis",
      "Class_C_Compacta",
      "Class_D_Elongata",
      "Class_E_Silindris"
    ],
    "rata2_confidence_persen": 99.49,
    "rata2_support_persen": 13.15,
    "rata2_stabilitas_kfold_persen": 99.48,
    "jumlah_rule_stabilitas_rendah": 0,
    "daftar_rule_stabilitas_rendah": [],
    "fitur_terpenting_forest": [
      {
        "fitur": "Extent",
        "importance": 0.1323
      },
      {
        "fitur": "Perimeter",
        "importance": 0.1169
      },
      {
        "fitur": "Roundness",
        "importance": 0.112
      },
      {
        "fitur": "Minor_Axis_Length",
        "importance": 0.109
      },
      {
        "fitur": "Major_Axis_Length",
        "importance": 0.1
      }
    ],
    "daftar_rule": [
      {
        "kondisi": "Minor_Axis_Length <= 169.485 AND Eccentricity <= 0.843",
       
... (truncated; full details are in the report)
```

## 3. Design an RASC evaluation protocol for when the LLM is enabled

- Code: `RP03`
- Priority: **high** | Category: validasi | Source: aturan_sistem
- Reason recommended: Anti-hallucination metrics have not been measured at all in this session.
- Expected output: A complete RASC evaluation protocol with pass thresholds.

```text
[Design an RASC evaluation protocol for when the LLM is enabled]

Role: you are an expert-system analyst based on IF-THEN rules for shape classification.

Task:
RASC evaluation has not been run in this session because the language model is disabled.

1. Design the RASC evaluation protocol: how many samples, how many sampling runs, what temperature, and which metrics are recorded.
2. Set pass thresholds for self-consistency, fact adherence, and conclusion match.
3. Explain the action taken if any threshold is not met.

Expected output: A complete RASC evaluation protocol with pass thresholds.

Ground rules: use ONLY the numbers in the fact block below. Do not invent numbers, class names, or new feature names. If some information is not available, state that the data is not available.

=== FACT BLOCK ===
{
  "konfigurasi": {
    "model_llm": "openai/gpt-oss-120b",
    "min_confidence_persen": 85.0,
    "min_support_persen": 0.5,
    "n_estimators": 60,
    "max_depth_forest": 4,
    "n_splits_stabilitas": 5,
    "n_sample_rasc": 5,
    "temperature_rasc": 0.7
  },
  "basis_aturan": {
    "n_rule": 31,
    "distribusi_sumber": {
      "surrogate_forest": 10,
      "interaksi_pasangan": 9,
      "statistik_persentil": 12
    },
    "n_rule_per_kelas": {
      "Class_A_Rondala": 9,
      "Class_B_Ovalis": 4,
      "Class_C_Compacta": 7,
      "Class_D_Elongata": 5,
      "Class_E_Silindris": 6
    },
    "kelas_punya_rule": [
      "Class_A_Rondala",
      "Class_B_Ovalis",
      "Class_C_Compacta",
      "Class_D_Elongata",
      "Class_E_Silindris"
    ],
    "rata2_confidence_persen": 99.49,
    "rata2_support_persen": 13.15,
    "rata2_stabilitas_kfold_persen": 99.48,
    "jumlah_rule_stabilitas_rendah": 0,
    "daftar_rule_stabilitas_rendah": [],
    "fitur_terpenting_forest": [
      {
        "fitur": "Extent",
        "importance": 0.1323
      },
      {
        "fitur": "Perimeter",
        "importance": 0.1169
      },
      {
        "fitur": "Roundness",
        "importance": 0.112
      },
      {
        "fitur": "Minor_Axis_Length",
        "importance": 0.109
      },
      {
        "fitur": "Major_Axis_Length",
        "importance": 0.1
      }
    ],
    "daftar_rule": [
      {
        "kondisi": "Minor_Axis_Length <= 169.485 AND Eccentricity <= 0.843",
        "kesimpulan": "Class_A_Rondala",
        "sumber": "surrogate_forest",
        "confidence_persen": 100.0,
        "support_persen": 20.0,
        "n_sampel_cocok": 750,
        "konsensus_tree": 2,
        "stabilitas_kfold_persen": 100.0
      },
      {
        "kondisi": "Major_Axis_Length <= 234.290 AND Extent <= 0.767",
        "kesimpulan": "Class_A_Rondala",
        "sumber": "surrogate_forest",
        "confidence_persen": 100.0,
        "support_persen": 20.0,
        "n_sampel_cocok": 750,
        "konsensus_tree": 1,
        "stabilitas_kfold_persen": 100.0
      },
      {
        "kondisi": "Extent <= 0.737 AND Perimeter <= 713.020",
        "kesimpulan": "Class_A_Rondala",
        "sumber": "interaksi_pasangan",
        "confidence_persen": 100.0,
        "support_persen": 20.0,
        "n_sampel_cocok": 750,
        "konsensus_tree": 1,
        "stabilitas_kfold_persen": 100.0
      },
      {
        "kondisi": "Roundness > 0.865 AND Extent <= 0.767",
        "kesimpulan": "Class_A_Rondala",
        "sumber": "interaksi_pasangan",
        "confidence_persen": 100.0,
        "support_persen": 20.0,
        "n_sampel_cocok": 750,
        "konsensus_tree": 1,
        "stabilitas_kfold_persen": 100.0
      },
      {
        "kondisi": "Major_Axis_Length <= 234.290 AND Extent <= 0.767",
        "kesimpulan": "Class_A_Rondala",
        "sumber": "interaksi_pasangan",
        "confidence_persen": 100.0,
        "support_persen": 20.0,
        "n_sampel_cocok": 750,
        "konsensus_tree": 1,
        "stabilitas_kfold_persen": 100.0
      },
      {
        "kondisi": "Roundness > 0.865 AND Perimeter <= 617.880",
        "kesimpulan": "Class_A_Rondala",
        "sumber": "interaksi_pasangan",
        "confidence_persen": 100.0,
        "support_persen": 19.95,
        "n_sampel_cocok": 748,
        "konsensus_tree": 1,
        "stabilitas_kfold_persen": 100.0
      },
      {
        "kondisi": "Minor_Axis_Length <= 169.485 AND Minor_Axis_Length > 12
... (truncated; full details are in the report)
```

## 4. Translate the most important features into morphological meaning

- Code: `RP04`
- Priority: **medium** | Category: interpretasi | Source: aturan_sistem
- Reason recommended: The features Extent, Perimeter, and Roundness dominate the model's decisions.
- Expected output: A morphological explanation + a practical rule of thumb per class.

```text
[Translate the most important features into morphological meaning]

Role: you are an expert-system analyst based on IF-THEN rules for shape classification.

Task:
The three features that matter most according to the model are: Extent, Perimeter, Roundness.

1. Explain the physical meaning of each feature for the shape of an object, in language a non-technical reader can understand.
2. Link the high and low values of each feature to the classes in the fact block.
3. Write one 'rule of thumb' sentence per class that a person can use to recognize that class visually.

Expected output: A morphological explanation + a practical rule of thumb per class.

Ground rules: use ONLY the numbers in the fact block below. Do not invent numbers, class names, or new feature names. If some information is not available, state that the data is not available.

=== FACT BLOCK ===
{
  "dataset": {
    "n_sampel": 5000,
    "n_fitur": 12,
    "daftar_fitur": [
      "Area",
      "Perimeter",
      "Major_Axis_Length",
      "Minor_Axis_Length",
      "Convex_Area",
      "Equiv_Diameter",
      "Eccentricity",
      "Solidity",
      "Extent",
      "Roundness",
      "Aspect_Ratio",
      "Compactness"
    ],
    "n_kelas": 5,
    "daftar_kelas": [
      "Class_A_Rondala",
      "Class_B_Ovalis",
      "Class_C_Compacta",
      "Class_D_Elongata",
      "Class_E_Silindris"
    ],
    "distribusi_kelas": {
      "Class_B_Ovalis": 1000,
      "Class_C_Compacta": 1000,
      "Class_A_Rondala": 1000,
      "Class_D_Elongata": 1000,
      "Class_E_Silindris": 1000
    },
    "rasio_ketidakseimbangan": 1.0,
    "statistik_fitur": {
      "Area": {
        "min": 8958.0,
        "max": 54637.0,
        "mean": 32416.609,
        "std": 11591.2267
      },
      "Perimeter": {
        "min": 324.33,
        "max": 1026.04,
        "mean": 692.6812,
        "std": 197.6145
      },
      "Major_Axis_Length": {
        "min": 131.9,
        "max": 377.83,
        "mean": 260.2689,
        "std": 67.5495
      },
      "Minor_Axis_Length": {
        "min": 70.22,
        "max": 262.87,
        "mean": 179.7768,
        "std": 51.4431
      },
      "Convex_Area": {
        "min": 7814.0,
        "max": 56220.0,
        "mean": 33047.4756,
        "std": 12088.939
      },
      "Equiv_Diameter": {
        "min": 110.33,
        "max": 261.43,
        "mean": 183.2714,
        "std": 36.1138
      },
      "Eccentricity": {
        "min": 0.2071,
        "max": 0.99,
        "mean": 0.6653,
        "std": 0.2271
      },
      "Solidity": {
        "min": 0.9276,
        "max": 0.999,
        "mean": 0.9869,
        "std": 0.0158
      },
      "Extent": {
        "min": 0.4,
        "max": 0.95,
        "mean": 0.7553,
        "std": 0.21
      },
      "Roundness": {
        "min": 0.3552,
        "max": 0.98,
        "mean": 0.7476,
        "std": 0.2008
      },
      "Aspect_Ratio": {
        "min": 1.0,
        "max": 2.6623,
        "mean": 1.5,
        "std": 0.54
      },
      "Compactness": {
        "min": 1.0,
        "max": 1.2403,
        "mean": 1.0171,
        "std": 0.0385
      }
    }
  },
  "basis_aturan": {
    "n_rule": 31,
    "distribusi_sumber": {
      "surrogate_forest": 10,
      "interaksi_pasangan": 9,
      "statistik_persentil": 12
    },
    "n_rule_per_kelas": {
      "Class_A_Rondala": 9,
      "Class_B_Ovalis": 4,
      "Class_C_Compacta": 7,
      "Class_D_Elongata": 5,
      "Class_E_Silindris": 6
    },
    "kelas_punya_rule": [
      "Class_A_Rondala",
      "Class_B_Ovalis",
      "Class_C_Compacta",
      "Class_D_Elongata",
      "Class_E_Silindris"
    ],
    "rata2_confidence_persen": 99.49,
    "rata2_support_persen": 13.15,
    "rata2_stabilitas_kfold_persen": 99.48,
    "jumlah_rule_stabilitas_rendah": 0,
    "daftar_rule_stabilitas_rendah": [],
    "fitur_terpenting_forest": [
      {
        "fitur": "Extent",
        "importance": 0.1323
      },
      {
        "fitur": "Perimeter",
        "importance": 0.1169
      },
      {
        "fitur": "Roundness",
        "importance": 0.112
      },
      {
        "fitur": "Minor_Axis_Length",
        "importance": 0.109
      },
      {
        "fitur": "Major_Axis_Length",
        "importance": 0.1
      }
    ],
    "daftar_rule": [
      {
        "kondisi": "Minor_Axis_Length <= 169.485 AND Eccentricity <= 0.843",
       
... (truncated; full details are in the report)
```

## 5. Audit the rules with the lowest confidence

- Code: `RP05`
- Priority: **medium** | Category: validasi | Source: aturan_sistem
- Reason recommended: There is 1 rule with confidence below the audit threshold.
- Expected output: A decision per rule: keep / revise / discard.

```text
[Audit the rules with the lowest confidence]

Role: you are an expert-system analyst based on IF-THEN rules for shape classification.

Task:
The following rule has confidence below 90%: Eccentricity <= 0.352 -> Class_C_Compacta (confidence 87.2%)

1. For each rule, explain which other classes are most likely to be caught by that condition.
2. Propose additional conditions that could narrow that rule without drastically dropping its support.
3. Decide whether the rule is worth keeping, revising, or discarding.

Expected output: A decision per rule: keep / revise / discard.

Ground rules: use ONLY the numbers in the fact block below. Do not invent numbers, class names, or new feature names. If some information is not available, state that the data is not available.

=== FACT BLOCK ===
{
  "basis_aturan": {
    "n_rule": 31,
    "distribusi_sumber": {
      "surrogate_forest": 10,
      "interaksi_pasangan": 9,
      "statistik_persentil": 12
    },
    "n_rule_per_kelas": {
      "Class_A_Rondala": 9,
      "Class_B_Ovalis": 4,
      "Class_C_Compacta": 7,
      "Class_D_Elongata": 5,
      "Class_E_Silindris": 6
    },
    "kelas_punya_rule": [
      "Class_A_Rondala",
      "Class_B_Ovalis",
      "Class_C_Compacta",
      "Class_D_Elongata",
      "Class_E_Silindris"
    ],
    "rata2_confidence_persen": 99.49,
    "rata2_support_persen": 13.15,
    "rata2_stabilitas_kfold_persen": 99.48,
    "jumlah_rule_stabilitas_rendah": 0,
    "daftar_rule_stabilitas_rendah": [],
    "fitur_terpenting_forest": [
      {
        "fitur": "Extent",
        "importance": 0.1323
      },
      {
        "fitur": "Perimeter",
        "importance": 0.1169
      },
      {
        "fitur": "Roundness",
        "importance": 0.112
      },
      {
        "fitur": "Minor_Axis_Length",
        "importance": 0.109
      },
      {
        "fitur": "Major_Axis_Length",
        "importance": 0.1
      }
    ],
    "daftar_rule": [
      {
        "kondisi": "Minor_Axis_Length <= 169.485 AND Eccentricity <= 0.843",
        "kesimpulan": "Class_A_Rondala",
        "sumber": "surrogate_forest",
        "confidence_persen": 100.0,
        "support_persen": 20.0,
        "n_sampel_cocok": 750,
        "konsensus_tree": 2,
        "stabilitas_kfold_persen": 100.0
      },
      {
        "kondisi": "Major_Axis_Length <= 234.290 AND Extent <= 0.767",
        "kesimpulan": "Class_A_Rondala",
        "sumber": "surrogate_forest",
        "confidence_persen": 100.0,
        "support_persen": 20.0,
        "n_sampel_cocok": 750,
        "konsensus_tree": 1,
        "stabilitas_kfold_persen": 100.0
      },
      {
        "kondisi": "Extent <= 0.737 AND Perimeter <= 713.020",
        "kesimpulan": "Class_A_Rondala",
        "sumber": "interaksi_pasangan",
        "confidence_persen": 100.0,
        "support_persen": 20.0,
        "n_sampel_cocok": 750,
        "konsensus_tree": 1,
        "stabilitas_kfold_persen": 100.0
      },
      {
        "kondisi": "Roundness > 0.865 AND Extent <= 0.767",
        "kesimpulan": "Class_A_Rondala",
        "sumber": "interaksi_pasangan",
        "confidence_persen": 100.0,
        "support_persen": 20.0,
        "n_sampel_cocok": 750,
        "konsensus_tree": 1,
        "stabilitas_kfold_persen": 100.0
      },
      {
        "kondisi": "Major_Axis_Length <= 234.290 AND Extent <= 0.767",
        "kesimpulan": "Class_A_Rondala",
        "sumber": "interaksi_pasangan",
        "confidence_persen": 100.0,
        "support_persen": 20.0,
        "n_sampel_cocok": 750,
        "konsensus_tree": 1,
        "stabilitas_kfold_persen": 100.0
      },
      {
        "kondisi": "Roundness > 0.865 AND Perimeter <= 617.880",
        "kesimpulan": "Class_A_Rondala",
        "sumber": "interaksi_pasangan",
        "confidence_persen": 100.0,
        "support_persen": 19.95,
        "n_sampel_cocok": 748,
        "konsensus_tree": 1,
        "stabilitas_kfold_persen": 100.0
      },
      {
        "kondisi": "Minor_Axis_Length <= 169.485 AND Minor_Axis_Length > 120.405",
        "kesimpulan": "Class_A_Rondala",
        "sumber": "interaksi_pasangan",
        "confidence_persen": 99.3,
        "support_persen": 19.92,
        "n_sampel_cocok": 747,
        "konsensus_tree": 1,
        "stabilitas_kfold_persen": 99.3
      
... (truncated; full details are in the report)
```

## 6. Test the sensitivity of the min_confidence and min_support thresholds

- Code: `RP06`
- Priority: **medium** | Category: diagnostik | Source: aturan_sistem
- Reason recommended: The elicitation thresholds directly determine the number and quality of the rules formed.
- Expected output: A threshold-tuning experiment plan + success criteria.

```text
[Test the sensitivity of the min_confidence and min_support thresholds]

Role: you are an expert-system analyst based on IF-THEN rules for shape classification.

Task:
Currently the system uses min_confidence 85.0% and min_support 0.5%, producing 31 rules.

1. Explain the expected impact on the number of rules, coverage, and overfitting risk if both thresholds are raised, and if they are lowered.
2. Propose three threshold-value combinations to test, along with the reasons.
3. Determine the success criteria for choosing the best combination.

Expected output: A threshold-tuning experiment plan + success criteria.

Ground rules: use ONLY the numbers in the fact block below. Do not invent numbers, class names, or new feature names. If some information is not available, state that the data is not available.

=== FACT BLOCK ===
{
  "konfigurasi": {
    "model_llm": "openai/gpt-oss-120b",
    "min_confidence_persen": 85.0,
    "min_support_persen": 0.5,
    "n_estimators": 60,
    "max_depth_forest": 4,
    "n_splits_stabilitas": 5,
    "n_sample_rasc": 5,
    "temperature_rasc": 0.7
  },
  "basis_aturan": {
    "n_rule": 31,
    "distribusi_sumber": {
      "surrogate_forest": 10,
      "interaksi_pasangan": 9,
      "statistik_persentil": 12
    },
    "n_rule_per_kelas": {
      "Class_A_Rondala": 9,
      "Class_B_Ovalis": 4,
      "Class_C_Compacta": 7,
      "Class_D_Elongata": 5,
      "Class_E_Silindris": 6
    },
    "kelas_punya_rule": [
      "Class_A_Rondala",
      "Class_B_Ovalis",
      "Class_C_Compacta",
      "Class_D_Elongata",
      "Class_E_Silindris"
    ],
    "rata2_confidence_persen": 99.49,
    "rata2_support_persen": 13.15,
    "rata2_stabilitas_kfold_persen": 99.48,
    "jumlah_rule_stabilitas_rendah": 0,
    "daftar_rule_stabilitas_rendah": [],
    "fitur_terpenting_forest": [
      {
        "fitur": "Extent",
        "importance": 0.1323
      },
      {
        "fitur": "Perimeter",
        "importance": 0.1169
      },
      {
        "fitur": "Roundness",
        "importance": 0.112
      },
      {
        "fitur": "Minor_Axis_Length",
        "importance": 0.109
      },
      {
        "fitur": "Major_Axis_Length",
        "importance": 0.1
      }
    ],
    "daftar_rule": [
      {
        "kondisi": "Minor_Axis_Length <= 169.485 AND Eccentricity <= 0.843",
        "kesimpulan": "Class_A_Rondala",
        "sumber": "surrogate_forest",
        "confidence_persen": 100.0,
        "support_persen": 20.0,
        "n_sampel_cocok": 750,
        "konsensus_tree": 2,
        "stabilitas_kfold_persen": 100.0
      },
      {
        "kondisi": "Major_Axis_Length <= 234.290 AND Extent <= 0.767",
        "kesimpulan": "Class_A_Rondala",
        "sumber": "surrogate_forest",
        "confidence_persen": 100.0,
        "support_persen": 20.0,
        "n_sampel_cocok": 750,
        "konsensus_tree": 1,
        "stabilitas_kfold_persen": 100.0
      },
      {
        "kondisi": "Extent <= 0.737 AND Perimeter <= 713.020",
        "kesimpulan": "Class_A_Rondala",
        "sumber": "interaksi_pasangan",
        "confidence_persen": 100.0,
        "support_persen": 20.0,
        "n_sampel_cocok": 750,
        "konsensus_tree": 1,
        "stabilitas_kfold_persen": 100.0
      },
      {
        "kondisi": "Roundness > 0.865 AND Extent <= 0.767",
        "kesimpulan": "Class_A_Rondala",
        "sumber": "interaksi_pasangan",
        "confidence_persen": 100.0,
        "support_persen": 20.0,
        "n_sampel_cocok": 750,
        "konsensus_tree": 1,
        "stabilitas_kfold_persen": 100.0
      },
      {
        "kondisi": "Major_Axis_Length <= 234.290 AND Extent <= 0.767",
        "kesimpulan": "Class_A_Rondala",
        "sumber": "interaksi_pasangan",
        "confidence_persen": 100.0,
        "support_persen": 20.0,
        "n_sampel_cocok": 750,
        "konsensus_tree": 1,
        "stabilitas_kfold_persen": 100.0
      },
      {
        "kondisi": "Roundness > 0.865 AND Perimeter <= 617.880",
        "kesimpulan": "Class_A_Rondala",
        "sumber": "interaksi_pasangan",
        "confidence_persen": 100.0,
        "support_persen": 19.95,
        "n_sampel_cocok": 748,
        "konsensus_tree": 1,
        "stabilitas_kfold_persen": 100.0
      },
      {
        "kondisi": "Minor_Axis_Length <= 169.485 AND Minor_Axis_Length > 12
... (truncated; full details are in the report)
```

## 7. Compose a results summary for non-technical readers

- Code: `RP07`
- Priority: **medium** | Category: pelaporan | Source: aturan_sistem
- Reason recommended: Technical results need to be translated so they can be used for decision-making.
- Expected output: A one-page summary + three decisions that need to be made.

```text
[Compose a results summary for non-technical readers]

Role: you are an expert-system analyst based on IF-THEN rules for shape classification.

Task:
Write a one-page summary for non-technical readers (managers or clients) about what this system does, how far its results can be trusted, and what still needs to be done.

1. Start from its practical benefits, not from its method.
2. State the key coverage and accuracy figures as they are, including their limitations.
3. Close with three decisions the reader needs to make.

Expected output: A one-page summary + three decisions that need to be made.

Ground rules: use ONLY the numbers in the fact block below. Do not invent numbers, class names, or new feature names. If some information is not available, state that the data is not available.

=== FACT BLOCK ===
{
  "dataset": {
    "n_sampel": 5000,
    "n_fitur": 12,
    "daftar_fitur": [
      "Area",
      "Perimeter",
      "Major_Axis_Length",
      "Minor_Axis_Length",
      "Convex_Area",
      "Equiv_Diameter",
      "Eccentricity",
      "Solidity",
      "Extent",
      "Roundness",
      "Aspect_Ratio",
      "Compactness"
    ],
    "n_kelas": 5,
    "daftar_kelas": [
      "Class_A_Rondala",
      "Class_B_Ovalis",
      "Class_C_Compacta",
      "Class_D_Elongata",
      "Class_E_Silindris"
    ],
    "distribusi_kelas": {
      "Class_B_Ovalis": 1000,
      "Class_C_Compacta": 1000,
      "Class_A_Rondala": 1000,
      "Class_D_Elongata": 1000,
      "Class_E_Silindris": 1000
    },
    "rasio_ketidakseimbangan": 1.0,
    "statistik_fitur": {
      "Area": {
        "min": 8958.0,
        "max": 54637.0,
        "mean": 32416.609,
        "std": 11591.2267
      },
      "Perimeter": {
        "min": 324.33,
        "max": 1026.04,
        "mean": 692.6812,
        "std": 197.6145
      },
      "Major_Axis_Length": {
        "min": 131.9,
        "max": 377.83,
        "mean": 260.2689,
        "std": 67.5495
      },
      "Minor_Axis_Length": {
        "min": 70.22,
        "max": 262.87,
        "mean": 179.7768,
        "std": 51.4431
      },
      "Convex_Area": {
        "min": 7814.0,
        "max": 56220.0,
        "mean": 33047.4756,
        "std": 12088.939
      },
      "Equiv_Diameter": {
        "min": 110.33,
        "max": 261.43,
        "mean": 183.2714,
        "std": 36.1138
      },
      "Eccentricity": {
        "min": 0.2071,
        "max": 0.99,
        "mean": 0.6653,
        "std": 0.2271
      },
      "Solidity": {
        "min": 0.9276,
        "max": 0.999,
        "mean": 0.9869,
        "std": 0.0158
      },
      "Extent": {
        "min": 0.4,
        "max": 0.95,
        "mean": 0.7553,
        "std": 0.21
      },
      "Roundness": {
        "min": 0.3552,
        "max": 0.98,
        "mean": 0.7476,
        "std": 0.2008
      },
      "Aspect_Ratio": {
        "min": 1.0,
        "max": 2.6623,
        "mean": 1.5,
        "std": 0.54
      },
      "Compactness": {
        "min": 1.0,
        "max": 1.2403,
        "mean": 1.0171,
        "std": 0.0385
      }
    }
  },
  "basis_aturan": {
    "n_rule": 31,
    "distribusi_sumber": {
      "surrogate_forest": 10,
      "interaksi_pasangan": 9,
      "statistik_persentil": 12
    },
    "n_rule_per_kelas": {
      "Class_A_Rondala": 9,
      "Class_B_Ovalis": 4,
      "Class_C_Compacta": 7,
      "Class_D_Elongata": 5,
      "Class_E_Silindris": 6
    },
    "kelas_punya_rule": [
      "Class_A_Rondala",
      "Class_B_Ovalis",
      "Class_C_Compacta",
      "Class_D_Elongata",
      "Class_E_Silindris"
    ],
    "rata2_confidence_persen": 99.49,
    "rata2_support_persen": 13.15,
    "rata2_stabilitas_kfold_persen": 99.48,
    "jumlah_rule_stabilitas_rendah": 0,
    "daftar_rule_stabilitas_rendah": [],
    "fitur_terpenting_forest": [
      {
        "fitur": "Extent",
        "importance": 0.1323
      },
      {
        "fitur": "Perimeter",
        "importance": 0.1169
      },
      {
        "fitur": "Roundness",
        "importance": 0.112
      },
      {
        "fitur": "Minor_Axis_Length",
        "importance": 0.109
      },
      {
        "fitur": "Major_Axis_Length",
        "importance": 0.1
      }
    ],
    "daftar_rule": [
      {
        "kondisi": "Minor_Axis_Length <= 169.485 AND Eccentricity <= 0.843",
       
... (truncated; full details are in the report)
```

## 8. Create a report summary for farmers/lay users

- Code: `RP08`
- Priority: **medium** | Category: pelaporan | Source: aturan_sistem
- Reason recommended: The current technical report is only suitable for developers/analysts, not for end users such as farmers.
- Expected output: A plain-language summary document for lay users, in a folder separate from the developer report.

```text
[Create a report summary for farmers/lay users]

Role: you are an expert-system analyst based on IF-THEN rules for shape classification.

Task:
The detailed report above is intended for developers/analysts (many technical terms: confidence, support, K-Fold stability, etc.). For lay users (e.g. farmers), a separate, simpler, action-focused version should be made, saved in an output folder that is DIFFERENT from the developer report so they do not get mixed up.

If you run this system interactively, type 'laporan petani' (farmer report) to generate that summary document automatically from the facts of this session, saved in the subfolder 'laporan_petani' (separate from the 'laporan_developer' subfolder that belongs to the developer report).

Expected output: A plain-language summary document for lay users, in a folder separate from the developer report.

Ground rules: use ONLY the numbers in the fact block below. Do not invent numbers, class names, or new feature names. If some information is not available, state that the data is not available.

=== FACT BLOCK ===
{
  "dataset": {
    "n_sampel": 5000,
    "n_fitur": 12,
    "daftar_fitur": [
      "Area",
      "Perimeter",
      "Major_Axis_Length",
      "Minor_Axis_Length",
      "Convex_Area",
      "Equiv_Diameter",
      "Eccentricity",
      "Solidity",
      "Extent",
      "Roundness",
      "Aspect_Ratio",
      "Compactness"
    ],
    "n_kelas": 5,
    "daftar_kelas": [
      "Class_A_Rondala",
      "Class_B_Ovalis",
      "Class_C_Compacta",
      "Class_D_Elongata",
      "Class_E_Silindris"
    ],
    "distribusi_kelas": {
      "Class_B_Ovalis": 1000,
      "Class_C_Compacta": 1000,
      "Class_A_Rondala": 1000,
      "Class_D_Elongata": 1000,
      "Class_E_Silindris": 1000
    },
    "rasio_ketidakseimbangan": 1.0,
    "statistik_fitur": {
      "Area": {
        "min": 8958.0,
        "max": 54637.0,
        "mean": 32416.609,
        "std": 11591.2267
      },
      "Perimeter": {
        "min": 324.33,
        "max": 1026.04,
        "mean": 692.6812,
        "std": 197.6145
      },
      "Major_Axis_Length": {
        "min": 131.9,
        "max": 377.83,
        "mean": 260.2689,
        "std": 67.5495
      },
      "Minor_Axis_Length": {
        "min": 70.22,
        "max": 262.87,
        "mean": 179.7768,
        "std": 51.4431
      },
      "Convex_Area": {
        "min": 7814.0,
        "max": 56220.0,
        "mean": 33047.4756,
        "std": 12088.939
      },
      "Equiv_Diameter": {
        "min": 110.33,
        "max": 261.43,
        "mean": 183.2714,
        "std": 36.1138
      },
      "Eccentricity": {
        "min": 0.2071,
        "max": 0.99,
        "mean": 0.6653,
        "std": 0.2271
      },
      "Solidity": {
        "min": 0.9276,
        "max": 0.999,
        "mean": 0.9869,
        "std": 0.0158
      },
      "Extent": {
        "min": 0.4,
        "max": 0.95,
        "mean": 0.7553,
        "std": 0.21
      },
      "Roundness": {
        "min": 0.3552,
        "max": 0.98,
        "mean": 0.7476,
        "std": 0.2008
      },
      "Aspect_Ratio": {
        "min": 1.0,
        "max": 2.6623,
        "mean": 1.5,
        "std": 0.54
      },
      "Compactness": {
        "min": 1.0,
        "max": 1.2403,
        "mean": 1.0171,
        "std": 0.0385
      }
    }
  },
  "evaluasi_model": {
    "n_sampel_uji": 1250,
    "n_tercakup_rule": 1250,
    "coverage_persen": 100.0,
    "akurasi_pada_tercakup_persen": 100.0,
    "akurasi_keseluruhan_persen": 100.0,
    "akurasi_forest_pembanding_persen": 100.0,
    "kesalahan_per_kelas": {},
    "tidak_tercakup_per_kelas": {}
  },
  "temuan_otomatis": [
    {
      "kode": "KASUS_A_CAMPURAN_VARIETAS",
      "tingkat": "tinggi",
      "ringkas": "Case A (Harvest/Seed Mixed by Type or Variety) has critical status: Predicted lot purity is 20.0% (dominant class Class_C_Compacta); safe threshold >= 95%, critical < 85%.",
      "angka_pendukung": {
        "n_terklasifikasi": 1250,
        "kelas_dominan": "Class_C_Compacta",
        "kemurnian_persen": 20.0,
        "campuran_persen": 80.0,
        "komposisi_persen": {
          "Class_C_Compacta": 20.0,
          "Class_E_Silindris": 20.0,
          "Class_A_Rondala": 20.0,
          "Class_B_Ovalis": 20.0,
          "Class_D_Elongata": 20.0
        },
        "ciri_pembeda_per_kelas": {
          "Class_A_Rondala": "short axis (minor axis) length is relatively low; shape elongation (eccentricity) is relatively low",
          "Class_B_Ovalis": "panjang sumbu utama (major axis) relati
... (truncated; full details are in the report)
```

## 9. Compose a field SOP for the three priority agricultural cases

- Code: `RP09`
- Priority: **medium** | Category: pelaporan | Source: aturan_sistem
- Reason recommended: The solution for each case needs to be turned into a work procedure that can be repeated every season.
- Expected output: A field SOP per case + recording indicators.

```text
[Compose a field SOP for the three priority agricultural cases]

Role: you are an expert-system analyst based on IF-THEN rules for shape classification.

Task:
The system checks the three priority agricultural cases in the fact block (mixed types, damaged/abnormal seeds, uneven size).

1. For each case with warning or critical status, compose a one-page SOP: trigger, sequential steps, tools needed, and who is responsible.
2. Determine the indicators farmers record at every harvest so that the trend of each case can be monitored across seasons.
3. Determine the limits that require the farmer to contact the extension officer/BPSB.

Expected output: A field SOP per case + recording indicators.

Ground rules: use ONLY the numbers in the fact block below. Do not invent numbers, class names, or new feature names. If some information is not available, state that the data is not available.

=== FACT BLOCK ===
{
  "skenario_pertanian": {
    "sumber_lot": "internal test data (simulation of a single harvest lot)",
    "n_sampel_lot": 1250,
    "n_tak_terklasifikasi": 0,
    "persen_tak_terklasifikasi": 0.0,
    "n_tak_pasti": 0,
    "persen_tak_pasti": 0.0,
    "ringkasan_status": {
      "A": "kritis",
      "B": "aman",
      "C": "aman"
    },
    "jumlah_kasus_perlu_tindakan": 1,
    "kasus": [
      {
        "kode": "A",
        "kunci": "campuran_varietas",
        "judul": "Harvest/Seed Mixed by Type or Variety",
        "status": "kritis",
        "status_label_petani": "IMMEDIATE ACTION NEEDED",
        "angka": {
          "n_terklasifikasi": 1250,
          "kelas_dominan": "Class_C_Compacta",
          "kemurnian_persen": 20.0,
          "campuran_persen": 80.0,
          "komposisi_persen": {
            "Class_C_Compacta": 20.0,
            "Class_E_Silindris": 20.0,
            "Class_A_Rondala": 20.0,
            "Class_B_Ovalis": 20.0,
            "Class_D_Elongata": 20.0
          },
          "ciri_pembeda_per_kelas": {
            "Class_A_Rondala": "short axis (minor axis) length is relatively low; shape elongation (eccentricity) is relatively low",
            "Class_B_Ovalis": "long axis (major axis) length is relatively high; shape elongation (eccentricity) is relatively high",
            "Class_C_Compacta": "roundness is relatively high; area size is relatively high",
            "Class_D_Elongata": "short axis (minor axis) length is relatively low; shape elongation (eccentricity) is relatively high",
            "Class_E_Silindris": "long axis (major axis) length is relatively high; shape elongation (eccentricity) is relatively low"
          }
        },
        "temuan_teknis": "Predicted lot purity is 20.0% (dominant class Class_C_Compacta); safe threshold >= 95%, critical < 85%.",
        "narasi_petani": "This sample is quite heavily mixed: Class_C_Compacta is only 20.0% while the rest is Class_E_Silindris 20.0%, Class_A_Rondala 20.0%, Class_B_Ovalis 20.0%, Class_D_Elongata 20.0%. A lot like this is not yet fit to be sold as a single type or used as seed before it is separated.",
        "langkah_prioritas": [
          "Separate the seeds by their shape characteristics. Type Class_A_Rondala: short axis (minor axis) length is relatively low; shape elongation (eccentricity) is relatively low. Type Class_B_Ovalis: long axis (major axis) length is relatively high; shape elongation (eccentricity) is relatively high. Type Class_C_Compacta: roundness is relatively high; area size is relatively high. Type Class_D_Elongata: short axis (minor axis) length is relatively low; shape elongation (eccentricity) is relatively high.",
          "Sort in stages: for small quantities, sort by hand on a contrasting-colored surface; for large quantities, use sieves or a sorting machine. Repeat until each group looks uniform.",
          "Store each group in a separate sack/container and label it (type, harvest date, plot of origin)."
        ],
        "kapan_ahli": "Contact the PPL or BPSB if the lot will be sold/planted as seed, or if the mix is still large after re-sorting."
      },
      {
        "kode": "B",
        "kunci": "biji_abnormal",
        "judul": "Damaged, Defective, or Abnormally Shaped Seeds",
        "status": "aman",
        "status_label_petani": "SAFE",
        "angka": {
          "n_dicek": 1250,
          "n_abnormal": 0
... (truncated; full details are in the report)
```

## 10. Design system testing on data outside this dataset

- Code: `RP10`
- Priority: **low** | Category: diagnostik | Source: aturan_sistem
- Reason recommended: High internal accuracy does not yet guarantee performance on data from other sources.
- Expected output: An external test protocol + re-elicitation criteria.

```text
[Design system testing on data outside this dataset]

Role: you are an expert-system analyst based on IF-THEN rules for shape classification.

Task:
The system was trained and tested on 5000 samples with 5 classes, and reached an overall accuracy of 100.0% on the internal test data.

1. Explain the main risks when these rules are used on data from other sources.
2. Design the external test protocol: minimum number of samples, how they are collected, and acceptance metrics.
3. Determine the signs that the rules need to be re-elicited from scratch.

Expected output: An external test protocol + re-elicitation criteria.

Ground rules: use ONLY the numbers in the fact block below. Do not invent numbers, class names, or new feature names. If some information is not available, state that the data is not available.

=== FACT BLOCK ===
{
  "dataset": {
    "n_sampel": 5000,
    "n_fitur": 12,
    "daftar_fitur": [
      "Area",
      "Perimeter",
      "Major_Axis_Length",
      "Minor_Axis_Length",
      "Convex_Area",
      "Equiv_Diameter",
      "Eccentricity",
      "Solidity",
      "Extent",
      "Roundness",
      "Aspect_Ratio",
      "Compactness"
    ],
    "n_kelas": 5,
    "daftar_kelas": [
      "Class_A_Rondala",
      "Class_B_Ovalis",
      "Class_C_Compacta",
      "Class_D_Elongata",
      "Class_E_Silindris"
    ],
    "distribusi_kelas": {
      "Class_B_Ovalis": 1000,
      "Class_C_Compacta": 1000,
      "Class_A_Rondala": 1000,
      "Class_D_Elongata": 1000,
      "Class_E_Silindris": 1000
    },
    "rasio_ketidakseimbangan": 1.0,
    "statistik_fitur": {
      "Area": {
        "min": 8958.0,
        "max": 54637.0,
        "mean": 32416.609,
        "std": 11591.2267
      },
      "Perimeter": {
        "min": 324.33,
        "max": 1026.04,
        "mean": 692.6812,
        "std": 197.6145
      },
      "Major_Axis_Length": {
        "min": 131.9,
        "max": 377.83,
        "mean": 260.2689,
        "std": 67.5495
      },
      "Minor_Axis_Length": {
        "min": 70.22,
        "max": 262.87,
        "mean": 179.7768,
        "std": 51.4431
      },
      "Convex_Area": {
        "min": 7814.0,
        "max": 56220.0,
        "mean": 33047.4756,
        "std": 12088.939
      },
      "Equiv_Diameter": {
        "min": 110.33,
        "max": 261.43,
        "mean": 183.2714,
        "std": 36.1138
      },
      "Eccentricity": {
        "min": 0.2071,
        "max": 0.99,
        "mean": 0.6653,
        "std": 0.2271
      },
      "Solidity": {
        "min": 0.9276,
        "max": 0.999,
        "mean": 0.9869,
        "std": 0.0158
      },
      "Extent": {
        "min": 0.4,
        "max": 0.95,
        "mean": 0.7553,
        "std": 0.21
      },
      "Roundness": {
        "min": 0.3552,
        "max": 0.98,
        "mean": 0.7476,
        "std": 0.2008
      },
      "Aspect_Ratio": {
        "min": 1.0,
        "max": 2.6623,
        "mean": 1.5,
        "std": 0.54
      },
      "Compactness": {
        "min": 1.0,
        "max": 1.2403,
        "mean": 1.0171,
        "std": 0.0385
      }
    }
  },
  "evaluasi_model": {
    "n_sampel_uji": 1250,
    "n_tercakup_rule": 1250,
    "coverage_persen": 100.0,
    "akurasi_pada_tercakup_persen": 100.0,
    "akurasi_keseluruhan_persen": 100.0,
    "akurasi_forest_pembanding_persen": 100.0,
    "kesalahan_per_kelas": {},
    "tidak_tercakup_per_kelas": {}
  },
  "basis_aturan": {
    "n_rule": 31,
    "distribusi_sumber": {
      "surrogate_forest": 10,
      "interaksi_pasangan": 9,
      "statistik_persentil": 12
    },
    "n_rule_per_kelas": {
      "Class_A_Rondala": 9,
      "Class_B_Ovalis": 4,
      "Class_C_Compacta": 7,
      "Class_D_Elongata": 5,
      "Class_E_Silindris": 6
    },
    "kelas_punya_rule": [
      "Class_A_Rondala",
      "Class_B_Ovalis",
      "Class_C_Compacta",
      "Class_D_Elongata",
      "Class_E_Silindris"
    ],
    "rata2_confidence_persen": 99.49,
    "rata2_support_persen": 13.15,
    "rata2_stabilitas_kfold_persen": 99.48,
    "jumlah_rule_stabilitas_rendah": 0,
    "daftar_rule_stabilitas_rendah": [],
    "fitur_terpenting_forest": [
      {
        "fitur": "Extent",
        "importance": 0.1323
      },
      {
        "fitur": "Perimeter",
        "importance": 0.1169
      },
      {
        "fitur": "Roundness",
        "im
... (truncated; full details are in the report)
```
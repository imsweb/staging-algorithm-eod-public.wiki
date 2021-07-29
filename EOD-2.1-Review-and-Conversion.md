# EOD v2.1 Review and Conversion

## Histologies where AJCC eligibility has changed within a Schema:

    A) Schema ID/Histology combinations are now eligible for AJCC staging, manually review:
    Schema ID [3800] = 00150 (Cutaneous Squamous Cell Carcinoma of the Head and Neck) and Histology ICDO3 [522] = 8402
    Schema ID [3800] = 00170, 00180 (Stomach, Small Intestine) and Histology ICDO3 [522] = 8213
    Schema ID [3800] = 00180 (Small Intestine) and Histology ICDO3 [522] = 8144
    Schema ID [3800] = 00190, 00200, 00210 (Appendix, Colon and Rectum, Anus) and Histology ICDO3 [522] = 8033
    Schema ID [3800] = 00200 (Colon and Rectum) and Histology ICDO3 [522] = 8262
    Schema ID [3800] = 00400, 00410, 00421, 00422, 00440, 00450 (Soft Tissue Head and Neck, Soft Tissue Trunk and Extremities, Soft Tissue Abdomen and Thoracic, Heart, Mediastinum and Pleura, Retroperitoneum, Soft Tissue Rare) and Histology ICDO3 [522] = 9222
    Schema ID [3800] = 09520 (Cervix Version 9) and Histology ICDO3 [522] = 8045, 8054, 8085-8086, 8154, 8246, 8430, 8483-8484
    Schema ID [3800] = 00530 (Corpus Carcinoma and Carcinosarcoma) and Histology ICDO3 [522] = 8441 and Behavior ICDO3 [523] = 2
    Schema ID [3800] = 00790 (Lymphoma) and Histology ICD-O-3 [522] = 9715
    * Recalculate AJCC ID [995]
    * Recalculate TNM Edition Number [1060] (will go to 08; except for Schema ID = 09520 which will go to 09)
    * Manually review AJCC TNM fields [1001-1004, 1011-1014, 1021-1024, 1031-1036, 1062-1067] (if required by your standard setter – at a minimum, blank out the AJCC TNM fields)
    - - - (These can always be applied. These histologies in the stated schemas are now eligible for AJCC staging.)

    B) Schema/Histology/Behavior combination is now eligible for AJCC staging, defaults provided:
    Schema ID [3800] = 00480 (Breast) and Histology ICDO3 [522] = 8509 and Behavior ICDO3 [523] = 2
    * Recalculate AJCC ID [995] (will go to 48.1)
    * Recalculate TNM Edition Number [1060] (will go to 08)
    * If TNM is required, set defaults:
    * * If RX Summ—Surgery Prim Site [1290] = 20-45
    * * * Set AJCC TNM Path T [1011] = pTis(DCIS)
    * * * Set AJCC TNM Path N [1012] = cN0
    * * * Set AJCC TNM Path M [1013] = cM0
    * * * Set AJCC TNM Path Stage Group [1014] = 0
    * * Else
    * * * Set AJCC TNM Path T [1011] = blank
    * * * Set AJCC TNM Path N [1012] = blank
    * * * Set AJCC TNM Path M [1013] = blank
    * * * Set AJCC TNM Path Stage Group [1014] = 99
    * * Set AJCC TNM Clin T [1001] = cTis(DCIS)
    * * Set AJCC TNM Clin N [1002] = cN0
    * * Set AJCC TNM Clin M [1003] = cM0
    * * Set AJCC TNM Clin Stage Group [1004] = 0
    * * Blank out all AJCC TNM Post Therapy Path [1021-1024] and AJCC TNM Post Therapy Clin [1062-1067] fields and all Suffix [1031-1036] fields
    - - - (This can always be applied. 8509/2 is now eligible for AJCC staging. No review necessary)

    C) Schema/Histology combinations are no longer eligible for AJCC staging:
    Schema ID [3800] = 00150 (Cutaneous Squamous Cell Carcinoma of the Head and Neck) and Histology ICDO3 [522] = 8400
    Schema ID [3800] = 09520 (Cervix Version 9) and Histology ICDO3 [522] = 8200, 8720
    * Recalculate AJCC ID [995] (will go to XX)
    * Recalculate TNM Edition Number [1060] (will go to 88)
    * Set AJCC TNM Clin T [1001] = blank or 88
    * Set AJCC TNM Clin N [1002] = blank or 88
    * Set AJCC TNM Clin M [1003] = blank or 88
    * Set AJCC TNM Clin Stage Group [1004] = 88
    * Set AJCC TNM Path T [1011] = blank or 88
    * Set AJCC TNM Path N [1012] = blank or 88
    * Set AJCC TNM Path M [1013] = blank or 88
    * Set AJCC TNM Path Stage Group [1014] = 88
    * Blank out all AJCC TNM Post Therapy Path [1021-1024] and AJCC TNM Post Therapy Clin [1062-1067] fields and all Suffix [1031-1036] fields
    - - - (These can always be applied. These histologies are no longer eligible for AJCC staging. No review necessary)

### If Schema ID [3800] = 00421 (Soft Tissue Abdomen & Thoracic) and Primary Site [400] = C474 and Date of Diagnosis [390] is 2018-2020,

    * Recalculate Schema ID [3800] (will be changed to 00410)
    * Recalculate AJCC ID [995]
    * Manually review, as these have changed schemas
    - - - (This can always be applied. C474 is changing schemas for 2018-2020)

### Soft Tissue Rare and Soft Tissue Other: (Schema split and name modified)

    A) If Schema ID [3800] = 00450 and AJCC ID [995] = XX,
    * Set Schema ID [3800] = 00459 (Soft Tissue Other - new)
    - - - (This can always be applied. The schema as split into Soft Tissue Other, containing the non-AJCC eligible combinations and Soft Tissue Rare, which matches Chapter 45. All field definitions within Soft Tissue Rare and Soft Tissue Other are the same. No review necessary)

    B) If Schema ID [3800] = 00450 and one of the following combinations:
    Primary Site [400] = C473, C475, C493-C495, Histology ICDO3 [522] = 8901, 8910-8920, 9120, 9133, 9180 and Schema Discriminator 2 [3927] = 9
    Primary Site [400] = C481-C488, Histology ICDO3 [522] = 8806, 8930-8931 and Sex [220] = 4
    Primary Site [400] = C696, C698 and Histology ICDO3 [522] = 8930-8931, 8991, 9020, 9180, 9231
    * Set Schema ID [3800] = 00459 (Soft Tissue Other - new)
    * Set AJCC ID [995] = XX
    - - - (These can always be applied. These histologies are not eligible for AJCC staging. Since Soft Tissue Rare did not have T, N, M or Stage Group defined, there is no need to adjust those field values. No review necessary)

    C) If Schema ID [3800] = 00700 (Orbital Sarcoma) and Histology ICDO3 [522] = 9222
    * If Primary Site [400] = C690-C695, C699, C723
    * * Set Schema ID [3800] = 00450 (Soft Tissue Rare)
    * * Set AJCC ID [995] = 45
    * If Primary Site [400] = C696, C698
    * * Set Schema ID [3800] = 00459 (Soft Tissue Other - new)
    * Manually review all cases, as these have changed schemas
    - - - (These can always be applied. 9222 is a (relatively) new histology and is now part of chapter 45.)

### If Primary Site [400] = C530-C539 and Histology ICDO3 [522] = 8815, 8901, 8912, 8920, 9120, 9133, 9180, 9222, 9581 and Date of Diagnosis Year [390] >= 2021

    * Recalculate Schema ID [3800] (00450 – Soft Tissue Rare)
    * Recalculate AJCC ID [995] (45)
    * Recalculate TNM Edition Number [1060] (88)

    * Set AJCC TNM Clin T [1001] = blank or 88
    * Set AJCC TNM Clin N [1002] = blank or 88
    * Set AJCC TNM Clin M [1003] = blank or 88
    * Set AJCC TNM Clin Stage Group [1004] = 88
    * Set AJCC TNM Path T [1011] = blank or 88
    * Set AJCC TNM Path N [1012] = blank or 88
    * Set AJCC TNM Path M [1013] = blank or 88
    * Set AJCC TNM Path Stage Group [1014] = 88
    * Blank out all AJCC TNM Post Therapy Path [1021-1024] and AJCC TNM Post Therapy Clin [1062-1067] fields and all Suffix [1031-1036] fields
    * Manually review, as these have changed schemas

    - - - (This can always be applied. These histologies have moved to Soft Tissue Rare for 2021 and later)

### If Primary Site [400] = C530-C539 and Histology ICDO3 [522] = 8710-8714, 8800-8803, 8805, 8810-8814, 8816-8858, 8860-8900, 8902-8910, 8921-8941, 8951-8976, 8981-8990, 8992-9016, 9030-9043, 9045-9105, 9111, 9121-9132, 9135-9138, 9141-9175, 9181-9221, 9230, 9240-9365, 9370-9580, 9582 and Date of Diagnosis Year [390] >= 2021

    * Recalculate Schema ID (00528 - Cervix Sarcoma)
    * Recalculate AJCC ID [995]
    * Recalculate TNM Edition Number [1060]
    * Blank out all existing SSDIs [may include 3815, 3836, 3865, 3871-3875, 3884]
    * Manually review, as these have changed schemas
    - - - (This can always be applied. Cervix Sarcoma is a new Schema and histologies used to be in several different schemas including Cervix V9, GIST, Soft Tissue Abdomen and Thoracic, Soft Tissue Rare and Soft Tissue Other. If you do this AFTER the Lymph Node Status recode (8), those fields would be correctly recoded)

### If Schema ID [3800] = 00280 (Pancreas)

    * If you derived the EOD based T, N, M and Stage Group, re-calculate these values
    - - - (This can always be applied. One of the calculation tables was updated. No review necessary)

### If Schema ID [3800] = 00370 (Pleural Mesothelioma)

    * If EOD Mets [776] = 00 and Pleural Effusion [3913] = 2 (Pleural effusion present, malignant), set EOD Mets = 05
    - - - (This can always be applied. EOD Mets value of 05 is new. No review necessary)

### If Schema ID [3800] = 09520 (Cervix V9), 00520 (Cervix 8th), 00510 (Vagina), 00500 (Vulva)

    - Lymph Node Status: Femoral-Inguinal, Para-aortic and Pelvic [3884] is being split into one item per node type.
    - - - LN Status Femoral-Inguinal [3959]: (Vagina, Vulva)
    - - - LN Status Para-aortic [3958]: (Cervix and Vagina)
    - - - LN Status Pelvic [3957]: (Cervix, Vagina and Vulva)
    - LN Assessment Method Femoral-Inguinal [3871] is being removed from Cervix
    - LN Assessment Method Para-Aortic [3872] is being removed from Vulva

    * If Lymph Node Status: Femoral-Inguinal, Para-aortic and Pelvic is 0, 8 or 9, set the new fields for the schema to the same value (0, 8 or 9 respectively)
    * Else
    * * If Lymph Node Status: Femoral-Inguinal, Para-aortic and Pelvic = 1, 4, 5, 7 and Schema ID = 00500, 00510, set LN Status Femoral-Inguinal = 1, else set LN Status Femoral-Inguinal = 0
    * * If Lymph Node Status: Femoral-Inguinal, Para-aortic and Pelvic = 2, 4, 6, 7 and Schema ID = 00510, 00520, 09520, set LN Status Para-aortic = 1, else set LN Status Para-aortic = 0
    * * If Lymph Node Status: Femoral-Inguinal, Para-aortic and Pelvic = 3, 5, 6, 7 and Schema ID = 00500, 00510, 00520, 09520, set LN Status Pelvic = 1, else set LN Status Pelvic = 0
    - - - (These can always be applied. Lymph Node Status: Femoral-Inguinal, Para-aortic and Pelvic will not be reused. This data item will be retired in the future. No review necessary)

    * If Schema ID = 00520, 09520, set LN Assessment Method Femoral-Inguinal [3871] to blank
    * If Schema ID = 00500, set LN Assessment Method Para-Aortic [3872] to blank
    - - - (These can always be applied. LN Assessment for the specific nodes is being removed from the indicated schemas. No review necessary)

### If Schema ID [3800] = 00530 (Corpus Carcinoma and Carcinosarcoma) and EOD Primary Tumor [772] = 070, 080

    * Set EOD Primary Tumor = 050
    - - - (This can always be applied. These codes are being removed. No review necessary)

### If Schema ID [3800] = 09520 (Cervix Version 9) and Date of Diagnosis Year [390] >= 2021

    * Manually review to set p16 [3956] if required by your standard setter

### If Schema ID [3800] = 00795 (Lymphoma-CLL/SLL) and Primary Site [400] is NOT C421

    * Set Lymphocytosis [3885] = 5
    * Set Adenopathy [3804] = 5
    * Set Organomegaly [3907] = 5
    * Set Anemia [3811] = 5
    * Set Thrombocytopenia [3933] = 5
    - - - (This can always be applied. 5 is a new code for these fields. These will cause Derived Rai Stage [3955] to be set to 8. No review necessary)

    If Schema ID [3800] = 00795 (Lymphoma-CLL/SLL)
    * Calculate Derived Rai Stage [3955]
    - - - (This can always be applied. No review necessary)

### If Schema ID [3800] = 00821 (Plasma Cell Myeloma) and Schema Discriminator 1 [3926] = 1 or 9,

    * Set Serum Beta-2 Microglobulin Pretreatment Level [3931] = 5
    * Set Serum Albumin Pretreatment Level [3930] = 5
    * Set High Risk Cytogenetics [3857] = 5
    * Set LDH Level [3869] = 5
    - - - (This can always be applied. 5 is a new code for these fields. No review necessary)

## AFTER the updated version (SEER Staging API version 2.1) has been run across the database:

### If Schema ID [3800] = 00811 (Mycosis Fungoides) and Primary Site [400] is not C000-C002, C006, C440-C449, C510-C512, C518-C519, C600-C602, C608-C609, C632)

    * Set EOD Primary Tumor [772] = 999
    * Set EOD Regional Nodes [774] = 999
    * Set EOD Mets [776] = 99
    * Set Summary Stage 2018 [764] = 9
    * Set Grade Clinical [3843] = 8
    * Set Grade Pathological [3844] = 8
    * Set Peripheral Blood Involv [3910] = 9
    - - - (This should only happen as part of the v2.1 update. Many Site codes were moved into the Mycosis Fungoides schema. With the defaults, no review is necessary.)
    - - - Alternately: If Schema ID [3800] is NOT 00811 and Histology ICD-O-3 [522] = 9700-9701, Recalculate and then set the defaults as described.

### If Schema ID [3800] = 99999 (Ill-Defined Other) and Primary Site [400] = C760

    * Set Schema Discriminator 1 [3926] = blank
    * Set EOD Primary Tumor [772] = 888
    * Set EOD Regional Nodes [774] = 888
    * Set EOD Mets [776] = 88
    * Set Summary Stage 2018 [764] = 9
    * Set Grade Clinical [3843] = 9
    * Set Grade Pathological [3844] = 9
    - - - (This should only happen as part of the v2.1 update. Histologies that are not eligible for AJCC Staging in Schema ID = 00060 (Cervical Lymph Nodes, Unknown Primary of Head and Neck) were moved into the Ill-Defined schema. With the defaults, no review is necessary.)
    - - - Alternately: If Schema ID [3800] = 00060 and Histology ICD-O-3 [522] is not 8010, 8046, 8051-8052, 8070-8074, 8082-8084, 8121, 8140, 8147, 8200, 8310, 8430, 8450, 8480, 8525, 8550, 8562, 8941, 9700, 9701, Recalculate and then set the defaults as described

### If AJCC ID [995] is NOT XX and TNM Edition Number [1060] = 88

    * Set TNM Edition Number = 08
    - - - (This was a misunderstanding about site/hist combinations that are part of a chapter which does not have T, N, M or Stage Group defined should be handled. This affects Brain, CNS Other, HemeRetic, Intracranial Gland, Kaposi Sarcoma, Plasma Cell Disorders, Plasma Cell Myeloma, and Soft Tissue Rare schemas. No review is necessary.)
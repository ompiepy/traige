# Short Literature Review: Ip et al. (2024)

Core paper: Ip W, Xenochristou M, Sui E, et al. (2024). "Hospitalization prediction from the emergency department using computer vision AI with short patient video clips." _npj Digital Medicine_, 7, Article 371. https://doi.org/10.1038/s41746-024-01375-3

## What

Ip et al. studied whether short patient videos can help predict hospital admission from the emergency department. The idea is based on clinical gestalt: clinicians often judge illness severity from a brief visual observation of the patient, including appearance, breathing, movement, distress, and orientation.

## How

The study enrolled 723 adult emergency department patients. Each patient had an approximately 5-minute mobile-phone video recorded from the base of the bed, without using audio in the model. The model used video data plus limited triage data: age, sex, vital signs, pain level, and chief complaint. ImageBind was used to process video and text features, and random forest models were combined using late fusion.

## Results

The video-only model predicted hospital admission with AUROC 0.693. The triage-data-only model achieved AUROC 0.678. The combined video plus triage-data model performed best, with AUROC 0.714. These results suggest that patient appearance in short videos contains useful information beyond routine triage variables.

## Limitations

The study was conducted at a single academic emergency department, so generalizability is limited. The dataset was relatively small for AI training, and most patients were higher acuity. Some patient groups were excluded, including patients unable to consent, psychiatric emergencies, major trauma, altered mental status, immediate deterioration, and hallway patients. The outcome was physician admission decision, which can vary by clinician, hospital practice, and available resources. The model also did not use audio or detailed historical EHR data.

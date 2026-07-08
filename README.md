# Video-Based Triaging of Patients Visiting the Emergency Department at Tertiary Hospital, Nepal

## Best Starting Paper

**Ip W, Xenochristou M, Sui E, et al. (2024). "Hospitalization prediction from the emergency department using computer vision AI with short patient video clips." _npj Digital Medicine_, 7, Article 371. https://doi.org/10.1038/s41746-024-01375-3**

This is the closest published paper to this project. It tested whether short mobile-phone videos of adult emergency department patients could help predict hospital admission/disposition. The study reported that a video-only model achieved AUROC 0.693, a triage-clinical-data model achieved AUROC 0.678, and the combined video + triage-data model achieved AUROC 0.714. This makes it a strong technical and clinical reference for video-based emergency triage, while also showing that current performance still needs prospective local validation before clinical use.

## Current Literature Review Snapshot

The field is promising but not yet mature enough for unsupervised clinical deployment. The latest broad scoping review found that AI models for emergency department triage often outperform conventional triage approaches in predictive accuracy, but the evidence remains heterogeneous, exploratory, and limited by weak external validation, population-specific testing, workflow-integration gaps, and reliability concerns.

For this project, the main research gap is not only model accuracy. The stronger contribution would be a Nepal-specific prospective dataset and validation study that combines video features with standard triage variables, then evaluates safety, fairness, privacy, clinical workflow fit, and usefulness in a tertiary-hospital emergency department.

## Key Papers To Read

1. **Closest match to this project:** Ip W, Xenochristou M, Sui E, et al. (2024). "Hospitalization prediction from the emergency department using computer vision AI with short patient video clips." _npj Digital Medicine_, 7, Article 371. https://doi.org/10.1038/s41746-024-01375-3

2. **Latest broad status of AI triage:** Souza LL, de Oliveira YCN, Campos da Costa LC, et al. (2026). "Artificial Intelligence in emergency department triage: A scoping review." _PLOS One_. https://doi.org/10.1371/journal.pone.0352338

3. **Video/live-streaming triage evidence:** Marjanovic N, Michaud-Monvoisin S, Dubocage M, et al. (2026). "Image transmission and video live-streaming in emergency medical communication centre: a narrative review of its feasability, use, and impact." _Scandinavian Journal of Trauma, Resuscitation and Emergency Medicine_, 34, Article 33. https://doi.org/10.1186/s13049-026-01552-1

4. **Nepal triage context:** Shrestha L, Adhikari B, Bajracharya M, et al. (2024). "Triage processes in primary, secondary, and tertiary health care facilities in the Kathmandu Valley, Nepal: a mixed-methods study." _BMC Emergency Medicine_, 24. https://doi.org/10.1186/s12873-024-01139-y

5. **Tertiary hospital triage context in Nepal:** Adhikari B, Shrestha L, Bajracharya M, et al. (2024). "Triage practices for emergency care delivery: a qualitative study among febrile patients and healthcare workers in a tertiary care hospital in Nepal." _BMC Health Services Research_, 24, Article 180. https://doi.org/10.1186/s12913-024-10663-3

## Practical Research Direction

- Build a local emergency department video dataset with consent, privacy controls, and clear inclusion/exclusion criteria.
- Label each case with triage category, vital signs, presenting complaint, disposition, admission/ICU outcome, and time-to-care outcomes where available.
- Compare video-only models against baseline triage variables, then test whether video + clinical data improves prediction.
- Validate across lighting, camera type, age, sex, skin tone, patient mobility, crowding, and disease categories.
- Treat the system as decision support for triage staff, not as an autonomous triage replacement.

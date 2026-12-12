# Diagnostic resume suite

Synthetic resumes used to check the ATS-readiness scorer. Files `01` to `14` each plant one main flaw, `15` to `17` combine several, `18` to `20` are clean controls, and the `test_resume*` files are extra mixed samples. All names, emails and phone numbers are made up.

Results from `ml/ats_scorer.py` (score out of 100, and checks marked as failed):

| File | Score | Failed checks |
|---|---|---|
| `01_missing_email.txt` | 88 | contact_info, length, professional_email |
| `02_missing_phone.txt` | 89 | contact_info, length |
| `03_missing_linkedin_github.txt` | 89 | contact_info, length |
| `04_missing_sections.txt` | 50 | sections, length, education_detail, skills_detail |
| `05_weak_verbs.txt` | 88 | action_verbs, quantification, length |
| `06_no_quantification.txt` | 93 | quantification, length |
| `07_too_short.txt` | 80 | action_verbs, quantification, length |
| `08_too_long.txt` | 96 | none |
| `09_unprofessional_email.txt` | 92 | length, professional_email |
| `10_vague_dates.txt` | 89 | length, date_format |
| `11_too_many_buzzwords.txt` | 93 | length, buzzwords |
| `12_vague_education.txt` | 87 | length, education_detail |
| `13_no_skills.txt` | 61 | sections, length, skills_detail |
| `14_sparse_skills.txt` | 74 | length, skills_detail |
| `15_critical_combo.txt` | 84 | contact_info, quantification, length, professional_email, buzzwords |
| `16_quality_combo.txt` | 77 | action_verbs, quantification, length, professional_email |
| `17_disaster.txt` | 39 | contact_info, sections, action_verbs, quantification, length, professional_email, date_format, buzzwords, education_detail, skills_detail |
| `18_clean_strong.txt` | 98 | none |
| `19_clean_average.txt` | 90 | quantification, length |
| `20_perfect.txt` | 98 | none |
| `test_resume.txt` | 76 | contact_info, action_verbs, quantification, length, professional_email |
| `test_resume3.txt` | 87 | contact_info, action_verbs, quantification |
| `test_resume4.txt` | 50 | contact_info, action_verbs, quantification, length, professional_email, date_format, skills_detail |
| `test_resume5.txt` | 56 | contact_info, action_verbs, quantification, length, date_format, buzzwords, education_detail |

Notes:

- Most samples also fail `length`, because the synthetic files are shorter than the 475 to 600 word target.
- `08_too_long.txt` (846 words) loses 4 of 10 length points but is not marked failed: the scorer only marks length as failed above 900 words.

Run any file through the scorer with:

```bash
cd backend/ml
python ats_scorer.py ../data/raw/18_clean_strong.txt
```

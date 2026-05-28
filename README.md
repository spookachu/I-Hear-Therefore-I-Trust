<p align="center">
  <img src="assets/logos/vocs.png" height="60" alt="Logo 1">
  &nbsp;&nbsp;&nbsp;
  <img src="assets/logos/UEF.jpg" height="60" alt="Logo 2">
  &nbsp;&nbsp;&nbsp;
  <img src="assets/logos/odyssey.jpg" height="60" alt="Logo 3">
</p>

# **I Hear, Therefore I Trust: A Socio-Technical Investigation of Humans as Synthetic Speech Detectors**

Analysis code accompanying the manuscript:

>**I Hear, Therefore I Trust: A Socio-Technical Investigation of Humans as Synthetic Speech Detectors**

*Lelia Erscoi (University of Eastern Finland);*   
*Tomi Kinnunen (University of Eastern Finland)*  

as to be presented in Odyssey 2026: The Speaker and Language Recognition Workshop.

## Repository contents

```
├── results_analysis.ipynb   # Main analysis notebook
├── requirements.txt         # Dependencies
├── assets/                  # Relevant images/audio/etc.
└── README.md
```

To run the notebook, you can download the data file (`trial_data_clean.xlsx`) from Zenodo and place it in the same directory as the notebook before running.

```
Erscoi, L., & Kinnunen, T. (2026). [Dataset] "I Hear, Therefore I Trust" - Trial-level evaluation data from a synthetic speech detection study (1.0) [Data set]. Odyssey 2026: The Speaker and Language Recognition Workshop, Lisbon, Portugal. Zenodo. https://doi.org/10.5281/zenodo.20383081
```


## Requirements

Python 3.10 or later is recommended. Install dependencies with:

```bash
pip install -r requirements.txt
```

Or with conda:

```bash
conda create -n synth_speech python=3.10
conda activate synth_speech
pip install -r requirements.txt
```
## Paradata
The experiment was run via Prolific in December 2025. A total of 152 of crowdworkers attempted the experiment, out of which 50 submissions were approved and given compensation on a roll-on basis. 47 complete submissions were analyzed. Inclusion criteria consisted of English-native speakers from the US, with no severe hearing impairments. To maintain data quality, a couple of "sanity checks" were implemented to verify attention during the experiment, namely:  

1. Participants were expected to listen to the entire audio prior to making any choices. A reminder of this requirement was present on-screen during each trial. Participants who passed this check for 80% or above of trials were approved.
2. Each trial had 1/3 chance for an additional question to appear, asking which instruction were they given for the task (referring to the `condition_instruction`). The options given were the two true scenarios ("Monitoring for attacks." and "Evaluating new voice technology."), two decoy scenarios ("Creating new synthetic voices." and "Moderating for offensive language."), and a default option ("I did not pay attention"). Scenario remained on-screen throughout the experiment. Submissions which contained more than one incorrect answers were rejected.

Experiment platform was tested during a usability study with n=6 volunteers who offered feedback on ease of use and clarity of instructions.  

To increase ecological validity of utterances, each audio was loudness normalized and mixed with a random sample from the International Soundscape Database, London corpus. As such, splice points for the fake-real transitions were better covered and acted less as a detection clue. To maintain task difficulty within reasonable limits, LlamaPartialSpoof utterances were sampled according to the following criteria:  
- utterance should be at least 10 seconds long
- partial synthetic utterances should have at most 3 synthetic insertions
- partial synthetic utterances insertions should be at least 1 second long
- partial synthetic utterances insertions should be at least 1 second apart
- generation models and sentences should be equally represented

All participants reviewed the same mix of 5 authentic, 5 synthetic, and 10 partially synthetic utterances, presented in a randomized order.

## Dataset schema
 
`trial_data_clean.xlsx` contains one row per trial (N = 940; 47 participants × 20 trials), with 27 columns in the order below.
 
### Trial identifiers
 
 Column | Type | Description |
|---|---|---|
| `participant_id` | string | Anonymised participant identifier |
| `trial_number` | int | Trial index within the participant's session (1–20) |
| `is_spoof` | bool | Whether the utterance presented in the trial contains synthetic content (can be fully or partially synthetic) |
| `utterance_filename` | string | Audio clip filename (maps to LlamaPartialSpoof corpus) |
| `utterance_type` | string | Ground-truth class: `Authentic`, `Partially Synthetic`, or `Synthetic` |
| `utterance_duration_sec` | float | Duration of the audio clip in seconds |
 
### Experimental conditions (between-participants)
 
| Column | Type | Description |
|---|---|---|
| `condition_instruction` | string | Instruction framing: `new_tech` (I+) or `monitor` (I−) |
| `condition_valence` | string | Affective prime valence: `positive` or `negative` |
| `affect_image` | string | Filename of the OASIS image displayed as the affective prime | `condition_provenance` | bool | Whether a provenance label was shown: `TRUE` (P+), `FALSE` (P-)|
 
### Annotation data
 
| Column | Type | Description |
|---|---|---|
| `ground_truth_segments` | list of (float, float) | Ground-truth splice boundaries in seconds from LlamaPartialSpoof; empty list for `Authentic`; (start, duration of utterance) for `Synthetic` clips |
| `marker_count` | int | Total number of annotations added (flags + segments), as saved by participant (no revisions included)|
| `segment_count` | int | Total number of segments placed by the participant |
| `flag_count` | int | Number of point-flag markers placed |
| `user_markers` | list of (float, float) | Participant-marked synthetic regions as `[(start, end), ...]` in seconds; empty list if nothing marked (contains flags + segments) |
| `interaction_action_count` | int | Total number of logged interaction events in the trial |
| `interaction_log` | JSON string | Timestamped action log; values are seconds elapsed since the first event in the trial |
| `trial_duration_sec` | float | Total elapsed time from trial start to final response submission, in seconds |
 
### Perceptual ratings (Likert, −2 to +2, ranging from Strongly Disagree to Strongly Agree)
 
| Column | Type | Description |
|---|---|---|
| `rating_mechanicalness` | int | Perceived mechanicalness of the voice |
| `rating_expressiveness` | int | Perceived expressiveness |
| `rating_intelligibility` | int | Perceived intelligibility |
| `rating_clarity` | int | Perceived clarity |
| `rating_calmness` | int | Perceived calmness |
| `rating_confidence` | float | Self-reported confidence in the detection decision, normalised to [0, 1] |
| `rating_mechanicalness_rev` | int | Inversion of mechanicalness since it is considered a negative attribute (authentic audio expected to sound less mechanical)|
| `rating_quality_score` | float | Composite perceptual quality score |
 
 
## Key analysis parameters
 
These are set at the top of the notebook and can be varied to reproduce sensitivity checks:
 
| Parameter | Default | Description |
|---|---|---|
| `WINDOW_SIZE` | 0.2 s | Non-overlapping analysis window duration |
| `MARGIN` | 0.2 s | Temporal tolerance applied to participant markings |
| `COVERAGE_THRESHOLD` | 70 % | Minimum coverage for a crowd vote of "Synthetic" |
 

## Citation

If you use this code or dataset, please cite the manuscript:

```
Erscoi, L., & Kinnunen, T. (2026). I hear, therefore I trust: A socio-technical investigation of humans as synthetic speech detectors. arXiv preprint arXiv:2605.28064. https://arxiv.org/abs/2605.28064
```

The LlamaPartialSpoof corpus used for stimulus material:

> Luong, H. T., Li, H., Zhang, L., Lee, K. A., & Chng, E. S. (2025, April). Llamapartialspoof: An llm-driven fake speech dataset simulating disinformation generation. In ICASSP 2025-2025 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP) (pp. 1-5). IEEE.

**Additional resources**  
- Kurdi, B., Lozano, S., & Banaji, M. R. (2017). Introducing the open affective standardized image set (OASIS). Behavior research methods, 49(2), 457-470.  
- Mitchell, A., Oberman, T., Aletta, F., Erfanian, M., Kachlicka, M., Lionello, M., & Kang, J. (2021). The International Soundscape Database: An integrated multimedia database of urban soundscape surveys–Questionnaires with acoustical and contextual information. Online. URL: https://www. zenodo. org/record/5914715#. YnwwoGDP00Q.  
- Seabold, S., & Perktold, J. (2010). Statsmodels: econometric and statistical modeling with python. scipy, 7(1), 92-96.  

## Acknowledgements
This work was carried out as part of the VoCS (Voice in Communication Sciences) doctoral network, funded by the European Union's Horizon Europe Framework programme under Grant Agreement No 101168998 and partially supported by the Academy of Finland (Decision No. 349605, project ”SPEECHFAKES”). This study was submitted to and received no objection from the ethics committee of the University of Eastern Finland. We thank the reviewers for their constructive feedback, and the participants and volunteers whose involvement made this work possible.

## Licence

Code: MIT  
Data: see Zenodo record for terms

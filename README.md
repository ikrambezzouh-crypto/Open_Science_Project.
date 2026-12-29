ASTER Project – Reproducibility Crisis

Independent Analysis of EpCAM Expression in Colorectal Cancer

Module: Open Science & Free Software

Academic Year: 2026–2027

Master: M1 Sciences Pharmacologiques

Case: CASE 3

Group: 18

⸻

Introduction

Reproducibility is a principle of scientific research. I am writing this report to describe how my group examined the reproducibility of results that were previously obtained by two laboratories in the ASTER program.

The Northbridge Institute for Experimental Pharmacology and the Westhaven Centre for Scientific Reproducibility both studied colorectal cancer (CRC) images that focused on EpCAM expression.

Our group reanalyzed the images using Fiji/ImageJ. Python to see whether the reported measurements were consistent.

All of the images and experimental conditions are simulations; they do not reflect independent biological experiments.

Scientific Objective

The main objective of my work was to evaluate the measurements and conclusions that were reported by both laboratories.

I focused on:

* EpCAM- staining area measured by immunohistochemistry (IHC).

* Red fluorescence intensity measured by immunofluorescence (IF).

* Counts of dead cells before and after treatment.

* Differences between the laboratory measurements and my independent results.

I wanted to determine which scientific conclusions are supported by the data.

Team Contributions

The project was completed through work.

* Member 1: Selmane meriem imane

* Member 2: Ayoune bouchra 

* Member 3: Bzzouh ikram

* Member 4: Abidi melissa lydia

The team contributed to image analysis, data processing, statistical comparisons, graphical representation and scientific documentation.

Fiji/ImageJ Methodology

Fiji/ImageJ was used to analyze the experimental images.

Immunohistochemistry (IHC)

Nine images were analyzed: three controls, three positive samples and three treated samples.

The percentage of DAB- area (dab_area_pct) was measured for each image.

Immunofluorescence (IF)

Three images representing positive and treated conditions were analyzed.

The mean red-channel intensity (mean_red) was measured to evaluate the EpCAM fluorescence signal.

Live/Dead Cell Counting

The BEFORE. After images were analyzed by counting green living cells and red dead cells separately.

The measurements were recorded as live_count and dead_count.

Apparent viability was calculated using:

viability (%) = [Live cells / ( cells + Dead cells)] × 100

Data Cleaning and Quality Control

The original measurements_raw.csv file was preserved as the raw dataset.

Python and Pandas were used to organize and inspect the measurements.

The quality-control inspection identified the issues:

* A missing value for the Northbridge IHC_NEG_02 measurement.

* A duplicated Northbridge IHC_NEG_01 measurement, with the value 0.138 appearing

* A Westhaven treated IHC value of 140 %, which's outside the valid 0–100 % range for a percentage of positive area.

* Differences between measurements reported by the two laboratories.

The supplied measurements_clean.csv file still contains these quality-control issues. Therefore, it should be considered a working dataset than a fully validated cleaned dataset.

The missing value was not invented, the duplicated observation was. The suspicious value of 140 % was not silently corrected.

These issues must be. Handled using explicit and justified rules before the dataset can be considered fully cleaned.

Results

6.1 IHC Results

The independent Fiji analysis produced the following mean DAB- area measurements:

| Condition | Independent mean (%)

|-----------|----------------------|

| Negative | 0.0013 |

| Positive | 53.5670 |

| Treated | 30.4387 |

Positive samples showed higher staining than negative controls. Treated samples showed a staining level.

6.2 Immunofluorescence Results

| Condition | Independent mean red intensity |

|-----------|------------------------------|

| Negative | 1.578 |

| Positive | 64.045

| Treated | 28.813 |

The fluorescence measurements showed the signal in positive samples, followed by treated samples and negative controls.

6.3 Cell Viability Results

Apparent viability was calculated separately for BEFORE and AFTER conditions.

Before treatment:

* cells = 72

* Dead cells = 5

* Total cells = 77

Viability = (72 / 77) × 100 = 93.51 %

After treatment:

* Live cells = 29

* Dead cells = 27

* Total cells = 56

Viability = (29 / 56) × 100 = 51.79 %

| Condition Live cells | Dead cells | cells | Apparent viability |

|----------|------------|------------|------------|---------------------|

| Before | 72 | 5 77 | 93.51 %

| After | 29 | 27 | 56 | 51.79 % |

The independent analysis revealed that apparent viability fell by forty-one point seven two percentage points after the treatment.

These counts are image-based observations. Do not represent independent biological replicates.

Comparison Between Laboratories

7.1 IHC Comparison

Condition\tNorthbridge (%)\tWesthaven (%)\tIndependent (%)

Negative\t0.0693\t0.0012\t0.0013

Positive\t66.6064\t55.5091\t53.5670

Treated\t47.9796\t52.4770*\t30.4387

The Westhaven treated mean contains a reported value of one hundred forty percent. Because this value lies outside the range for an area percentage, the mean must be interpreted with caution and must not be regarded as a validated estimate.

7.2 IF Comparison

Condition\tNorthbridge\tWesthaven\tIndependent

Negative\t1.5784\t0.0000\t1.578

Positive\t64.0450\t135.5730\t64.045

Treated\t28.8132\t42.1931\t28.813

The IF measurements show differences between laboratories, for positive samples and treated samples.

7.3 Viability Comparison

Apparent viability was calculated by using the dead cell counts reported by each laboratory and by the independent analysis.

Laboratory\tBefore treatment\tAfter treatment

Northbridge\t86.05%\t50.00%

Westhaven\t91.23%\t50.91%

analysis\t93.51%\t51.79%

The calculations were:

Northbridge BEFORE: (37 / (37 + 6)) × 100 = 86.05%

Northbridge AFTER: (29 / (29 + 29)) × 100 = 50.00%

Westhaven BEFORE: (52 / (52 + 5)) × 100 = 91.23%

Westhaven AFTER: (28 / (28 + 27)) × 100 = 50.91%

Independent BEFORE: (72 / (72 + 5)) × 100 = 93.51%

Independent AFTER: (29 / (29 + 27)) × 100 = 51.79%

All three analyses show that apparent viability decreased after the treatment.

Overall, the results show agreement in some trends but differences in the quantitative measurements.

Graphical Representation

Two graphs were generated using Python:

IHC comparison: results/figures/ihc_comparison.png

Viability comparison: results/figures/viability_comparison.png

The graphs illustrate the differences between laboratory measurements and the independent results across conditions.

FAIR Evaluation

The project was evaluated according to the FAIR principles:

Findable: Project files are organized in a repository.

Accessible: Project resources are intended to be accessible through GitHub. Repository visibility must be checked.

Interoperable: Standard formats such as CSV, TIFF and Jupyter Notebook are used.

Reusable: Documented methods, datasets, scripts and results support verification.

However, incomplete metadata and differences in measurement documentation may limit reproducibility.

Scientific Verdict

The independent analysis supports the presence of EpCAM staining levels between negative samples and positive samples.

Treated samples showed IHC and fluorescence measurements. Apparent viability also decreased after the treatment, from ninety-three point five one percent before the treatment to fifty-one point eight nine percent after the treatment.

However, differences between laboratories, missing data, a duplicated measurement and a questionable reported value prevent me from claiming reproducibility.

The available evidence supports some experimental trends but does not establish that all laboratory measurements or conclusions are reliable.

Limitations

Several limitations must be considered:

The imagesre simulated educational materials.

The dataset contains a number of images.

Image processing and threshold selection may influence measurements.

Manual cell counting can introduce error.

Some laboratory measurements contain inconsistencies.

The images are not biological replicates.

Some acquisition and measurement parameters may not be fully documented.

Standardized analyses and independent biological experiments would be required to strengthen the conclusions.

Reproducibility

The project workflow was organized using open-source tools:

Fiji/ImageJ: Used for image quantification and measurement exports.

. Pandas: Used for data inspection organization and comparison.

Jupyter Notebook / Google Colab: Used for the workflow.

GitHub: Used to organize and share project files.

The project repository. Should include the following resources:

Original educational images.

Measurements_raw.csv

fiji_results.csv

measurements_clean.csv

comparison_all.csv

ihc_summary.csv

viability_summary.csv

IHC and viability comparison graphs.

Fiji measurement. Threshold images.

Analysis notebook.

The Fiji exports are organized into IHC, IF and viability results.

The processed CSV files and graphs are stored in the results directory.

For reproducibility, the notebook must be. Run in sequence, with its outputs saved. All file names and paths must be checked before submission.

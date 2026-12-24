# Phantom-based characterization of fluorescence imaging for DIEP-flap perfusion assessment
Analysis code supporting the manuscript:

**Phantom-based characterization of open-field indocyanine green fluorescence imaging for deep inferior epigastric perforator flap perfusion assessment**
The analyses characterize five commercially available systems at manufacturer-recommended and DIEP-relevant working distances. They cover field-of-view uniformity, spatial distortion, concentration and depth sensitivity, ambient-light sensitivity, spatial resolution, depth of field, and radiometric emitter target response.

## Repository status
This GitHub repository provides access to the code during manuscript review. The code is being prepared for release, and files and documentation will be added as they are finalized.

The final code and accompanying metadata will be deposited in **DataverseNL**
The DataverseNL dataset is currently a draft.

## Code structure
Codes are organized by analysis. Individual scripts process each measurement, while overall scripts combine the results into tables and figures. Shared image-processing functions are defined in `image_processing.py`.

Input paths and analysis settings are specified in the relevant analysis script. Each script briefly describes its purpose, use and output.

Selected analyses use code from [QUEL-QAL](https://github.com/QUEL-Imaging/quel-qal). Supplied QUEL files retain their original code and are identified by the `qal_` prefix, with the source and download date recorded.

## Author
Olivier Paping  
St. Antonius Hospital and Amsterdam UMC

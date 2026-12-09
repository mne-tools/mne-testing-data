# DICOM EEG test files

Four small DICOM EEG files (synthetic signals, no data of any person), for `mne/io/dicom/tests/test_dicom.py`.
**License: CC0 1.0** (public domain dedication).

| File | Content | DICOM object |
|---|---|---|
| `synthetic_routine_scalp_eeg.dcm` (744 KiB) | 22 EEG + 3 EOG, 250 Hz, 30 s, 8 annotations (7 with an extra value) | Routine Scalp EEG |
| `synthetic_highdensity_sleep_eeg.dcm` (709 KiB) | 70 EEG, 250 Hz, 10 s, 1 annotation | Sleep EEG (> 64 channels: 2 multiplex groups) |
| `synthetic_polysomnography_sleep_eeg.dcm` (193 KiB) | 2 bipolar EEG, 1 EOG, 1 EMG (bad) at 100 Hz + respiration and temperature at 1 Hz, 2 min, 4 sleep stages | Sleep EEG (2 multiplex groups at their own rates) |
| `dicomwf_0.3.0.dcm` (41 KiB) | 5 channels written by [dicomwf](https://gitlab.inria.fr/openvibe/dicomwf) 0.3.0 (Inria) from a synthetic MNE `RawArray`: 64-bit samples, no units | Routine Scalp EEG |

The first three were generated with a converter written by the author, independent of the reader, and pass
dicom-validator (DICOM 2026d); the last one is a file of another writer, not conformant (missing units, 64-bit
samples), read with a warning.

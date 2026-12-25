# References — LAB 23 Biomedical Engineering & Bioinstrumentation Lab

Developer: MURTAZA — المطور مرتضى / Developer Mortada · MURTAZA ENGINEERING & TECHNOLOGY LABS

Educational lab only: no medical diagnosis, no clinical measurement, and no
claim of conformity with any medical-device standard.

## Core textbooks
- Webster, J. G. (ed.), *Medical Instrumentation: Application and Design*, Wiley. Bioelectric amplifiers, electrode–amplifier interface, CMRR, pulse oximetry, blood-pressure and flow measurement, respiratory measurement, defibrillator discharge circuits.
- Bronzino, J. D. & Peterson, D. R. (eds.), *Biomedical Engineering Fundamentals* (The Biomedical Engineering Handbook), CRC Press. Bioinstrumentation, biosignal processing, HRV, ultrasound and Doppler principles.
- Guyton, A. C. & Hall, J. E., *Textbook of Medical Physiology*, Elsevier. Cardiac output, vascular resistance, alveolar gas exchange, respiratory mechanics and compliance (physiological background for the educational models).
- Enderle, J. D. & Bronzino, J. D., *Introduction to Biomedical Engineering*, Academic Press. Hemodynamics, Poiseuille flow, Reynolds number, wall shear stress, ultrasound impedance and attenuation.

## Primary / classic sources
- Bazett, H. C. (1920), "An analysis of the time-relations of electrocardiograms", *Heart* 7:353–370. QTc = QT/√RR correction formula.
- Fridericia, L. S. (1920), "Die Systolendauer im Elektrokardiogramm bei normalen Menschen und bei Herzkranken", *Acta Medica Scandinavica* 53:469–486. QTc = QT/∛RR correction formula.
- Poiseuille, J. L. M. (1840–1846), experimental work on liquid flow in narrow tubes; resistance R = 8µL/(πr⁴) for steady laminar Newtonian flow in a rigid circular tube.
- Beer, A. (1852), "Bestimmung der Absorption des rothen Lichts in farbigen Flüssigkeiten", *Annalen der Physik* 162:78–88; Lambert, J. H. (1760), *Photometria*. Beer–Lambert absorbance A = εcl.
- Johnson, J. B. (1928), "Thermal agitation of electricity in conductors", *Physical Review* 32:97–109; Nyquist, H. (1928), "Thermal agitation of electric charge in conductors", *Physical Review* 32:110–113. Johnson–Nyquist noise √(4kTRB).
- Task Force of the European Society of Cardiology and the North American Society of Pacing and Electrophysiology (1996), "Heart rate variability: standards of measurement, physiological interpretation, and clinical use", *Circulation* 93:1043–1065. SDNN, RMSSD and pNN50 definitions (this lab labels its sample-standard-deviation SDNN explicitly).

## General standards references (no conformity claimed)
- AAMI (Association for the Advancement of Medical Instrumentation) and IEC (International Electrotechnical Commission) medical electrical equipment and pulse-oximeter standards are cited only as general background references for how real devices are specified and tested. This educational lab implements no standard, claims no conformity, and must not be used as a medical device.

## Constants used
Exact SI: k = 1.380649×10⁻²³ J/K (Johnson noise). Conventional: saturated water-vapour pressure at 37 °C PH2O = 47 mmHg in the labelled simplified alveolar-gas equation; 1 Wood unit = 80 dyn·s·cm⁻⁵; 1 mmHg = 133.322 Pa.

## Model-labelling note
Simplified/approximate relations in this lab (Johnson-noise-only SNR as an optimistic bound with a labelled single-pole amplifier response; sample-standard-deviation SDNN and Bazett/Fridericia QTc correction formulas; empirical linear SpO2 calibration 110−25R clipped to 70–100%; one-third MAP approximation and Newtonian rigid-wall Poiseuille flow; simplified alveolar-gas equation and saturation-only shunt fraction; constant sound speed, normal-incidence acoustic reflection, linear attenuation and approximate axial resolution; truncated-exponential RC discharge energy for educational physics only; threshold-plus-minimum-distance CSV peak detection and uniform-sampling DFT) are labelled as such in the page, with limits documented in the theory section. They are educational models, not diagnostic, clinical-measurement, design or regulatory values.

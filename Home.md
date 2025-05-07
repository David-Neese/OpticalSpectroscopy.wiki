Welcome to the OpticalSpectroscopy wiki!
![Visible_spectrum_of_hydrogen](https://github.com/user-attachments/assets/1bde9d46-8b6e-4e2a-a63f-54bd0c73cdf1)

# Introduction
The group sought to experimentally determine the Rydberg constant for hydrogen and compare the results to experimentally obtained spectroscopic data for helium.

# Methods
## Equipment
* Griffin Spectrometer XFT-600-S
* Spectrum Tube Power Supply Model SP200
* 600 lines/mm Diffraction Grating
* Hydrogen Gas and Helium Spectrum Tubes

## Experimental Setup
A spectrum tube is placed in the power supply and excited to emit visible light. The emission is passed through the collimator side of the spectrometer which then passes through the diffraction grating and is observed through the telescope. The angles are measured using the scale on the spectrometer table.<br/>
![Screenshot 2025-04-30 at 17-27-23 Mail - Neese David Henry Christopher - Outlook](https://github.com/user-attachments/assets/f03a23a8-a73c-4623-9d56-380f2346c21a)<br/>
The figure above is an example of the experimental setup. The data are observed through the telescope, closest to the camera, after passing through the collimator, further from the camera. The black box in the background is the power supply for the spectrum tubes. In the middle of the spectrometer, on the table, is the diffraction grating.

## Rydberg Constant
The group measured the wavelengths of the visible emission spectra of hydrogen gas. Using the calculated wavelengths, the group could experimentally ascertain the Rydberg constant for hydrogen. Wavelength was calculated using the following formula:<br/>
![Screenshot 2025-04-30 at 17-49-27 PHY277 - Spring 2025 - PASCO_Student-Spectrometer-Manual-SP-9268A pdf - All Documents](https://github.com/user-attachments/assets/13a06d78-a60a-4602-b27f-00ad8d607417)<br/>
Where a, the distance between lines on the diffraction grating, is 1.66*10^-3 mm, assuming the diffraction grating's 600 lines/mm reading is accurate. θ is the angle of the spectrum line as measured on the spectrometer and n is the order of diffraction.<br/>

The measured wavelengths are substituted into the Rydberg formula:<br/>
![Screenshot 2025-04-30 at 17-54-32 Rydberg formula - Wikipedia](https://github.com/user-attachments/assets/117bf984-16a6-4c63-8cd9-86219e3c2464)<br/>
Where R is the Rydberg constant, Z is the number of protons, the atomic number, and n1 and n2 are principle quantum numbers. 

## Zero-Point Calculation
To measure the angle of diffraction, θ, the group had to obtain a Vernier scale reading for the undeflected beam, the zero-point reading. The angle of diffraction = |θ - θ0| where θ is the measured angle and θ0 is the zero-point.

In order to ensure accurate readings, the group tested the angle of the diffraction grating. This was done by observing the angle of the same spectral band on each side of the spectrometer's scale, ensuring that the angle was the same on both sides.

Trial 1:
θ0 = 56.1    Left Side = 23.1    Right Side = 23.3
Trial 2:
θ0 = 56.0    Left Side = 23.2    Right Side = 23.2

# Results
The tables below show the data obtained with the spectrometer. The angle is reported after being adjusted to the scale of the spectrometer. The value, n, is the index of refraction, λ, the wavelength, n2, the principle quantum number, and R, the calculated Rydberg constant. For each value, the Balmer series is used, both in hydrogen and helium. The Error propagation was computed using a python script: [ErrorAnalysis.py](https://github.com/David-Neese/OpticalSpectroscopy/blob/main/AnalysisCode/ErrorAnalysis.py)<br/>
This script used the uncertainties and statistics libraries to compute the uncertainties for each data point as well as the mean, standard deviation, and standard error.
## Hydrogen Data
| Angle (Degrees)	| Index of Refraction		| λ (nm)			| n2	| R(m^-1)				|
|-------------------|-------|-------------------|-------|-----------------------|
| 14.6				| 1		| 420.200 ± 1.408	| 6		| 10709195.8 ± 35878.1 	|
| 15.1				| 1		| 434.261 ± 1.405	| 5		| 10965535.9 ± 35465.2	|
| 17.0				| 1		| 487.384 ± 1.391	| 4		| 10942783.0 ± 31234.6	|
| 23.2				| 1		| 656.701 ± 1.337	| 3		| 10963891.0 ± 22323.3	|
| 31.2				| 2		| 431.776 ± 0.622	| 6		| 10422082.5 ± 15017.6	|
| 33.5				| 2		| 460.039 ± 0.607	| 5		| 10351078.5 ± 13647.4	|
| 35.5				| 2		| 484.016 ± 0.592	| 4		| 11018921.5 ± 13480.9	|
| 51.3				| 2		| 650.489 ± 0.455	| 3		| 11068600.4 ± 7738.5	|
| 59.8				| 3		| 480.249 ± 0.244	| 4		| 11105357.2 ± 5640.4	|

---Mean---<br/>
10838605.1

---Standard Deviation---<br/>
279988.7

---Standard Error---<br/>
93329.6

## Helium Data
| Angle (Degrees)	| Index of Refraction		| λ (nm)			| n2	| R(m^-1)				|
|-------------------|-------|-------------------|-------|-----------------------|
| 13.6				| 1		| 391.982 ± 1.414	| 8	    | 43539425.0+/-157053.8	|
| 14.0				| 1		| 403.284 ± 1.412	| 5	    | 47231302.2+/-165312.7	|
| 14.5				| 1		| 417.383 ± 1.408	| 6	    | 43125809.8+/-145521.3	|
| 15.3 				| 1		| 439.876 ± 1.403	| 5	    | 43302209.8+/-138130.8	|
| 15.6				| 1		| 448.289 ± 1.401	| 4	    | 47588312.7+/-148738.9	|
| 16.5				| 1		| 473.454 ± 1.395	| 4	    | 45058975.7+/-132746.7	|
| 17.2				| 1		| 492.945 ± 1.390	| 4	    | 43277281.5+/-122004.0	|
| 17.6				| 1		| 504.051 ± 1.387	| 4	    | 42323792.5+/-116432.2	|
| 17.7				| 1		| 506.823 ± 1.386	| 4	    | 42092266.1+/-115097.9	|
| 20.7				| 1		| 589.243 ± 1.361	| 3	    | 48876306.2+/-112876.9	|
| 23.7				| 1		| 670.047 ± 1.332	| 3	    | 42982063.1+/-85447.7	|
| 25.2				| 1		| 709.774 ± 1.316	| 3	    | 40576291.6+/-75249.0	|
| 32.0				| 2		| 441.688 ± 0.617	| 5	    | 43124630.3+/-60225.9	|
| 32.7				| 2		| 450.290 ± 0.612	| 4	    | 47376843.3+/-64400.0  |
| 34.8				| 2		| 475.690 ± 0.597	| 4	    | 44847157.1+/-56310.1	|
| 36.5				| 2		| 495.785 ± 0.585	| 4	    | 43029422.5+/-50746.3	|
| 37.4				| 2		| 506.248 ± 0.578	| 4	    | 42140104.0+/-48098.6	|
| 37.7				| 2		| 509.708 ± 0.576	| 4	    | 41854046.3+/-47257.2	|
| 45.4				| 2		| 593.474 ± 0.511	| 3	    | 48527844.7+/-41761.3	|
| 45.6				| 2		| 595.513 ± 0.509	| 3	    | 48361666.4+/-41328.7	|
| 54.7				| 3		| 453.500 ± 0.280	| 4	    | 47041481.7+/-29066.0  |
| 54.9				| 3		| 454.619 ± 0.279	| 4	    | 46925789.6+/-28780.5  |

---Mean---<br/>
44691046.5

---Standard Deviation---<br/>
2564719.4

---Standard Error---<br/>
546800.0

# Discussion
The [NIST Atomic Spectra Database](https://physics.nist.gov/cgi-bin/ASD/lines1.plspectra=He+I&output_type=0&low_w=388&upp_w=710&unit=1&de=0&plot_out=0&I_scale_type=1&format=0&line_out=0&en_unit=0&output=0&page_size=15&show_obs_wl=1&unc_out=1&order_out=0&max_low_enrg=&show_av=2&max_upp_enrg=&tsb_value=0&min_str=&A_out=0&intens_out=on&max_str=&allowed_out=1&forbid_out=1&min_accur=&min_intens=&conf_out=on&term_out=on&enrg_out=on&J_out=on&submit=Retrieve+Data) was used to supply information about the principle quantum numbers for the helium data above. The group evaluated the known visible wavelengths for specific transitions of helium, noting the appropriate principle quantum numbers as they would be used in the Bohr model, to calculate a Rydberg constant for helium. 

It is worth noting, that the Rydberg equation is meant to be applied to atoms with a single valence electron, similar to hydrogen. It was originally the group's plan to demonstrate this effect, evaluating a sodium sample, however, due to our inability to access a sample, we elected to explore the Bohr model beyond its intended uses, instead applying the model to helium to observe and highlight the incongruence.

## Raw Spectral Series
When the data is converted to wavelengths, we get the resulting spectral series:
![Raw Spectrums](https://github.com/user-attachments/assets/af36447a-30c2-4298-8c17-f4e966885200)

## Adjusting Zero-point Angle
Looking at the series, there appears to be a systematic error. As the Index of Refraction increases, the wavelengths that should be equivalent consistently shift in one direction. This corresponds to an error in our zero-point angle (where we measured the center of our diffractions). The Hydrogen lines shift left and the Helium lines shift right because they were measured on different sides--Hydrogen was measured with the left emissions while Helium was measured with the right emissions. 

This systematic error can be corrected in analysis by adjusting the zero-point angle so that the equivalent wavelength lines for each index of refraction are closer together. The zero-point angle was changed from 56.0 to 55.8 degrees: 
![download](https://github.com/user-attachments/assets/b78735dc-8ce0-455b-8e4f-734492a3ff28)
This change makes each series clearer.

## Hydrogen Series
![Hcircled](https://github.com/user-attachments/assets/d9f0249f-90d6-4e60-8933-7928e834f586)
When looking at the Hydrogen series, two lines are significantly out of place (circled). Only the Balmer series of Hydrogen should be observed. These wavelengths should be approximately 656.3, 486.1, 434.0, and 410.2 nm. While it appears that our experimental wavelengths are a bit less, they generally correlate, except for the circled wavelengths at ~455 nm. The correlating wavelengths each have a corresponding upper energy state. 

Spectrum with two lines removed: 
![Hrem](https://github.com/user-attachments/assets/06b976f4-214e-47d9-8531-3b78b71abe3a)
The Rydberg Constant calculated with these lines is **11,137,351 m^-1** with an error in the mean of **72,328**. Comparing this to the actual value of **10,973,731**, our experimental value has a **1.49%** error. 

## Helium Series
![Hecirc](https://github.com/user-attachments/assets/dd7c49a3-ee9c-4f55-bb12-61b000e9fc9d)
The first step with Helium is identifying which lines correspond to each energy state. Some lines have angular momentum quantum values not equal to zero, which the Bohr model does not support. Removing these values should get a more accurate Rydberg Constant value. 

Spectrum with lines removed: 
![Herem](https://github.com/user-attachments/assets/98c03552-eb16-469e-a289-aa3292f0de77)
The Rydberg Constant calculated with these lines is **10,656,501 m^-1** with an error in the mean of **333,575**. Comparing this to the actual value of **10,973,731**, our experimental value has a **2.89%** error. 

# Conclusion
Our group found a Rydberg Constant value of **11,137,351 m^-1** from Hydrogen and **10,656,501 m^-1** from Helium. The Hydrogen constant has a **1.49%** error and the Helium constant has a **2.89%** error. The Rydberg constant value for Helium has a **4.31%** error from our experimental Hydrogen Rydberg constant. 

While evaluating the data, the group experienced firsthand the shortcomings of the Bohr model when applied to a more complicated quantum mechanical system. With the addition of a second electron, the model of the atom becomes astronomically more complicated due to the myriad of possible interactions introduced to the system. The Bohr model of the atom does not take into account quantum numbers other than the principle quantum number. Because of this, determining the Rydberg constant for helium requires a degree of approximation and fails to account for the complicated nature of the helium atom. However, like the original Rydberg constant for hydrogen, our result empirically represents the series we observed.
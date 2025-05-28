This rule will alert the users to chiral centers whose bond arrangement stops them from having a proper stereo-label assigned to them.

# Theoretical Background

## Stereochemistry

See the [Stereochemistry section](https://github.com/epam/inspecto/wiki/Stereo%E2%80%90Labels-(Tetrahedral-Chiral-and-Pseudo%E2%80%90Asymmetric-Centers)#stereochemistry) of the Stereo-Labels (Tetrahedral Chiral and Pseudo-Asymmetric Centers) rule.

## CIP Rules

See the [CIP Rules section](https://github.com/epam/inspecto/wiki/Stereo%E2%80%90Labels-(Tetrahedral-Chiral-and-Pseudo%E2%80%90Asymmetric-Centers)#cip-rules) of the Stereo-Labels (Tetrahedral Chiral and Pseudo-Asymmetric Centers) rule.

## Different bond arrangements for this rule

After applying the Stereo-Labels (Tetrahedral Chiral and Pseudo-Asymmetric Centers) rule regarding chiral centers, if no stereo-label is assigned to a potential chiral center or Inspecto has removed (R)/(S) and (r)/(s) stereo-labels from it but all four substituents (that are connected to an atom with a single bonds) are different, this atom still could be a chiral center. In this case the problem in assigning or reason of removing (R)/(S) and (r)/(s) stereo-labels from an atom could have been an inappropriate bonds. Examples of single bonds that prevent Inspecto from assigning stereo-label to the potential chiral center, when all the other criteria for chiral center are met, could include the examples of the inappropriate bond arrangements below (for this rule only four single types of bonds are relevant: either, dashed, wedged and simple single):

![image](https://github.com/user-attachments/assets/943bcf1f-d3bd-462c-813e-4176c1567726)
![image](https://github.com/user-attachments/assets/234a6b87-cd22-4b56-8712-dfa54050c700)
![image](https://github.com/user-attachments/assets/a19efd02-24a9-4101-816c-144e5a6acad5)
![image](https://github.com/user-attachments/assets/0881f854-bbae-42a2-83d0-62eb7716660f)

# Requirements

1. The system must identify atoms on the canvas: carbon (C), nitrogen (N), silicon (Si), phosphorus (P), sulfur (S), arsenic (As), selenium (Se), tellurium (Te), and their isoelectronic equivalents (refer to the Potential chiral center paragraph above).

2. For each identified atom, verify if it has only four single bonds. This can include any type of single bond: either (wiggly), dashed, wedged, or even implied bonds (if not explicitly drawn, this hydrogen will not appear in a .ket file). 

     a. If there are only three explicitly drawn bonds for the atom, hydrogen would be implied if the atom is any of them:

          i. Carbon (C), silicon (Si), sulfur (S), selenium (Se), tellurium (Te), if their valences are either not set (there is not 'explicitValence' line in .ket file) or equal to 4, and the charge is not specified.

          ii. Nitrogen (N), phosphorus (P), arsenic (As), if their valences are not set (there is not 'explicitValence' line in .ket file) and the charge is set to +1.

          iii. Nitrogen (N), phosphorus (P), arsenic (As), if their valences are not set (there is not 'explicitValence' line in .ket file) and the charge is set to +1.

     b. When Inspecto finds the correct atoms it should check if the bonds around those atoms are arranged like in the examples above.

3. For the atoms with only four single bonds, using CIP rules check if all the four substituents attached to the atom that is potential chiral center are different from each other.

4. For the atoms with only four single bonds, using CIP rules check if all the four substituents attached to the atom that is potential chiral center are different from each other.

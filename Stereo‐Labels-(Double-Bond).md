Similar to the previous rule, this one will check if E and Z stereo-labels are correct where they are assigned, remove or correct them if they are incorrect, and add labels where they are missing.

# Theoretical Background

## Stereochemistry

See the [Stereochemistry section](https://github.com/epam/inspecto/wiki/Stereo%E2%80%90Labels-(Tetrahedral-Chiral-and-Pseudo%E2%80%90Asymmetric-Centers)#stereochemistry) of the preceding rule.

## Assigning E/Z Stereo-Labels

Example 1:

Using CIP rules (next chapter) Inspecto should assign relative priorities of substituents for atoms around the double bond:
 
![image](https://github.com/user-attachments/assets/06a4080d-06c3-4441-8d83-793ca0f1a581)

Lets observe the carbon on the left. Applying CIP rule 1.1. we determine that chlorine is of a higher priority than fluorine:

![image](https://github.com/user-attachments/assets/b6fade3f-3a48-4d0d-8a46-8e6342f2c80c)

Now lets look at the carbon on the right. Applying the same CIP rule, we determine that iodide is of a higher priority than bromine:

![image](https://github.com/user-attachments/assets/ebf910bc-8bc1-4248-a162-bbedc2b4aad3)

Because the substituents of a higher priority are on the same side of a double bond, this double bond should get a stereo-label of Z assigned (ger. zusammen, meaning together).

Example 2:

Lets look at another example:

![image](https://github.com/user-attachments/assets/506efeef-118f-4bfd-abb5-973f51a744b3)

For the carbon on the left: the hydrogen is implied because carbon is (if not otherwise stated) four valent, meaning it has four bonds. This carbon has explicitly drawn one bond with chlorine, and a double bond with the other carbon. The fourth bond is an implied bond with hydrogen (if not explicitly drawn, this hydrogen will not appear in a .ket file!):

![image](https://github.com/user-attachments/assets/6006d01b-9ac1-4825-9a4d-c9fb103eab1c)

Applying the CIP rule 1.1. to the left carbon substituents, we get that chlorine is of a higher priority than hydrogen:

![image](https://github.com/user-attachments/assets/b07925e0-5a7a-4af1-98ab-e292b03fcfda)

Applying the same rule to the substituents of the carbon on the right, we get that iodide is of a higher priority than bromine:

![image](https://github.com/user-attachments/assets/f6026d4a-68be-436a-b3a7-403c2248ea2b)

Substituents of a higher priority are now at the opposite sides of the double bond, so the double bond should have a stereo-label of E assigned to it (ger. entgegen, meaning contrary to).

Just to avoid confusion, I'll mention the old notation that is still sometimes used: cis instead of Z and trans instead of E. cis and trans are not stereo-labels (so will not appear in .ket files)

## CIP Rules

See the [CIP Rules section](https://github.com/epam/inspecto/wiki/Stereo%E2%80%90Labels-(Tetrahedral-Chiral-and-Pseudo%E2%80%90Asymmetric-Centers)#cip-rules) of the preceding rule.

## Defining Terms

1. **Double bond atoms** - four valent atoms who have only a double bond connecting them and two more single bonds (explicitly drawn or an implied bond with hydrogen).

<details>

<summary> Expand for details </summary>

If carbon, sulfur and selenium have three explicitly drawn bonds, the fourth one is an implied bond with the hydrogen (his only holds for C, S and Se whose valence is not specified to be something other than 4). Same for all other elements that have valence set to 4:

![image](https://github.com/user-attachments/assets/cfa10e93-8a78-4d67-af50-2989346e1ceb)

![image](https://github.com/user-attachments/assets/6509228e-5f2b-4b25-8077-b605b708d1f5)

Double bond atoms are circled in red:

![image](https://github.com/user-attachments/assets/f29c0c66-f052-4f9d-9d9b-a8d0a973ed3d)

Only the double bond can connect the double bond atoms, so cases like this:

![image](https://github.com/user-attachments/assets/6c2bac6b-b7f9-4a95-986b-16fa19387106)

where the double bond atoms are connected though a cyclical structure, are to be dismissed.

</details>

2. **Substituents** - atoms/groups connected via a single bond to the double bond atom.

<details>

<summary> Expand for details </summary>

![image](https://github.com/user-attachments/assets/41390a3d-3fbe-47f3-85f1-92d23dede726)

F and Cl are substituents to the double bond atom on the left, and I and Br are substituents to the double bond atom on the right.

![image](https://github.com/user-attachments/assets/d9aea931-58b1-4090-9914-9a38f1f305b6)

Cl and the implied hydrogen are the substituents of the double bond atom on the left, and Br and phenyl- (the hexagon) are the substituents of the double bond atom on the right.

</details>

3. **Same/opposite side of the double bond**.

<details>

<summary> Expand for details </summary>

Double bond atoms define a line that splits the plane into two areas:

![image](https://github.com/user-attachments/assets/a2d68a86-1c3c-45a1-a6f2-18740b49c866)

If the atoms that are directedly bound to the double bond atoms are on the same side of this line, those two substituents are on the "same side of the double bond".
In the example above, I and F are on the same side of the double bond even though some atoms connected to the I are bellow that line.
The only bond that is to be considered a double-bond for the sake of this rule is this:

![image](https://github.com/user-attachments/assets/1ce2236d-6bbf-47dc-8bf7-5c60681b978f)

</details>

# Requirements

1. Inspecto should remove all (E)/(Z) stereo-labels from non-double bonds.

2. Inspecto should find one double bond in the structure, and determine if the atoms who participate in that bond are "double bond atoms" (per the definition above).

3. If the atoms who participate in a double bond are not "double bond atoms" (per the definition above), and that double bond has an assigned (E)/(Z) stereo-label, Inspecto should remove it.

4. If the atoms who participate in a double bond are "double bond atoms" (per the definition above), Inspecto should determine relative priorities of substituents for both double bond atoms using CIP rules.

<details>

<summary> Expand for details </summary>

CIP rules 3, 4 and 5 need stereo-labels.
Stereo-labels needed for rule 3 are addressed in requirement 8.
For rules 4 and 5, Inspecto should take the stereo-labels ((R)/(S) and (r)/(s)) form the .ket file and assume they are correct, until Inspecto has its own rules for these types of stereocenters.

</details>

5. If while determining the needed stereo-label for a double bond, Inspecto gets to the CIP rule 3 (the tie was not broken applying rules 1 and 2), Inspecto should move on to another double bond first, unless Inspecto was the one who assigned the double bond stereo-labels.

<details>

<summary> Expand for details </summary>

To determine the relative priorities for the double bond atom circled in red, stereo-labels for double bonds circled in blue are needed. They may exist in the .ket file, but we should not rely on them because they can be wrong:

![image](https://github.com/user-attachments/assets/7bcbc666-0b3c-4993-a1ea-943657c753d2)

Wrong stereo-labels in this example:

![image](https://github.com/user-attachments/assets/af330f5d-639f-4913-83f3-a6445c5d1b2d)

So, if Inspecto start solving for the double bond on the left, it will encounter CIP rule 3 for the double bond atom on the right (the one circled in red). It should abandon that double bond, and start solving for a different one, let's say for the blue double bond above. Only rule 1.1. is needed to determine that the bond is (E). And the blue bond bellow is (Z).
Because (Z) is of a higher priority than (E) and Cl is of a higher priority than F, the original double bond that Inspecto was trying to solve for is also (Z).
Only if Inspecto was the one to assign stereo-labels to the blue bonds, can relative priorities for the substituents of the red atom be determined without skipping.

</details>

6. If the substituents of one double bond atom have the same priority (the tie cannot be broken by any CIP rule), the stereo-label assigned to that doble bond should be removed.

7. If substituents of a higher priority are on the same side of the double bond, Inspecto should assign the stereo-label of (Z) to that double bond (if no stereo-label was assigned), replace the incorrect stereo-label with (Z) (if (E) was assigned), or make no changes (if (Z) was assigned).

8. If substituents of a higher priority are on the opposite side of the double bond, Inspecto should assign the stereo-label of (E) to that double bond (if no stereo-label was assigned), replace the incorrect stereo-label with (E) (if (Z) was assigned), or make no changes (if (E) was assigned).

9. After applying appropriate requirements to one bond, Inspecto should repeat the process of another double bond, if such exists.


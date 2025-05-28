Similar to the previous rule alerting users to a chiral center for whom the stereo-labels cannot be assigned due to the bond arrangements, this rule does the same for double bonds (E/Z labels). If the relative positions of substituents cannot be determined, stereo-labels cannot be assigned. 

# Theoretical Background

Bonds between atoms describe not only their connectivity type but also their spatial arrangement. Different connectivity within one molecule can lead to changes in their chemical and physical properties. Thus, it is important to pay attention to bond types and bond angles.

The double bond decreases the mobility of these two atoms in space by disallowing the free rotation around it. Because the rotation around the double bond is prohibited, bonds connected to the atoms who participate in the double bond can either be 'above' the double bond, or 'bellow', but cannot change positions.

Below is an example of retinal with a straight double bond, which doesn't provide information on whether it's the 11-cis or all-trans isomer. This is because the only structural difference between them is the bond angle (highlighted in yellow) of the double bond. However, the chemical difference and its significance are huge. With just one bond angle change around the double bond, we get two different molecules with distinct properties: the change from Z cis (bent) to E trans (straight) retinal is essential for vision. The Z form is active in darkness, while the E form is produced in light and triggers our ability to see. In this case, if the system doesn't change the double bond type to a crossed bond, the user might miss the possibility of two different arrangements, leading to a change in molecule type as well.

![image](https://github.com/user-attachments/assets/c54f4a2d-f850-4bbf-9635-335561e45cb6)

A straight double bond appears when the angle between the double bond and one other bond is exactly 180° for at least one atom that participates in the double bond, causing the structure to lose its bent shape. 

Straight double bond representations on the canvas: 

![image](https://github.com/user-attachments/assets/51155bc9-b2bf-410d-9619-e934caba5181)

Double bond shown in red; Crossed double bond shown in blue: 

![image](https://github.com/user-attachments/assets/48f66836-d925-4ac4-bd63-84c3d3532869)

This rule concerns double bonds, and it is crucial for the atom to have two additional substituents besides the one involved in the double bond. This allows for different spatial arrangements of the two substituents. However, not all elements qualify to form such double bonds, as two specific criteria must be met for an atom to support one double bond alongside two single bonds:

1. The atom must have a valence of four to form four bonds.
2. The atom must adopt a trigonal planar geometry with sp2 hybridization.

The only elements that meet both criteria and that the system should search for in straight double bonds under this rule are carbon (C) and silicon (Si).

## CIP Rules

See the [CIP Rules section](https://github.com/epam/inspecto/wiki/Stereo%E2%80%90Labels-(Tetrahedral-Chiral-and-Pseudo%E2%80%90Asymmetric-Centers)#cip-rules) of the Stereo-Labels (Tetrahedral Chiral and Pseudo-Asymmetric Centers) rule.

# Requirements

1. Inspecto must identify straight double bonds on the canvas.

2. The system must check if each atom in this double bond is either carbon (C) or silicon (Si).

3. The system must check if the double bond is part of a cyclical structure. If it's not move on to the next requirements.

4. The system must check if the double bond is part of a cyclical structure. If it's not move on to the next requirements.
The system must check if the double bond is part of a cyclical structure. If it's not move on to the next requirements.

     a. Having two drawn single bonds (including single covalent, wedged, dashed and either bonds) besides the double bond.

     b. Having two drawn single bonds (including single covalent, wedged, dashed and either bonds) besides the double bond.

          i. Having two drawn single bonds (including single covalent, wedged, dashed and either bonds) besides the double bond.

5. Having two drawn single bonds (including single covalent, wedged, dashed and either bonds) besides the double bond.

6. Having two drawn single bonds (including single covalent, wedged, dashed and either bonds) besides the double bond.

<details>

<summary> Expand for details </summary>

In the picture, two carbons are connected by a double bond. One carbon is attached to two different groups: a hydrogen and a methyl group, shown in blue. However, the other carbon is connected to two identical groups, hydrogen, shown in red.

![image](https://github.com/user-attachments/assets/9b129b10-17b8-4984-805b-9a1f2d32da1c)

In this example, the carbon on the left side of the double bond is connected to substituents that have the same atoms and connectivity but differ in their stereo-labels, making them different from each other.

![image](https://github.com/user-attachments/assets/999004ed-3086-44a7-af9d-8458621705f5)

</details>
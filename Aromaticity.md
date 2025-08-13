This rule will correct a structure that is incorrectly represented as aromatic.

# Theoretical Background

The purpose of this rule is to verify whether a structure that is represented as aromatic truly exhibits aromaticity. Aromatic compounds are notably stable; and if a compound fulfills all requirements for aromaticity, it will 'prefer' to be aromatic. Therefore, we must ascertain whether there is any possibility for the structure to meet all the criteria for aromaticity. To be classified as aromatic, a compound must satisfy both of the following conditions:
1. Uninterrupted cyclic cloud of π electrons (often called a π cloud) above and below the plane of the molecule
2. The π cloud must contain an odd number of pairs of π electrons – the Hückel's rule must be satisfied - The molecule should have 4n+2 π-electrons, where n is a whole number (0, 1, 2...).

Let's delve further into each aspect.

## Cyclic molecule

For the π cloud to be cyclic, the molecule itself must be cyclic.

When each atom is connected to at least two atoms in a way that creates a closed loop, it forms a cyclic structure. Within these structures, there might be single rings or fused systems, which are directly joined to each other by double or single bonds, known as ring assemblies. Ring structure can be monocyclic (having only one ring) or polycyclic (having multiple rings).

<img width="1321" height="342" alt="image" src="https://github.com/user-attachments/assets/f67454c4-3a36-4af8-a3d7-49d79fdf8b23" />

## Replace aromatic bonds with single and double bonds

Behind the aromatic bonds, single and double bonds should be implied, and the system must replace all the aromatic bonds that form a full cycle with these single and double bonds. This allows the system to perform further checks that require counting the bonds each atom possesses. Since both single and double bonds could be implied simultaneously, there should be rules for how these bonds are arranged.

First, the system must list all possible variations of alternating single/double bond locations that could exist for a structure represented with aromatic bonds.

To see an example of the structure represented with aromatic bonds:

<img width="286" height="300" alt="image" src="https://github.com/user-attachments/assets/9b763592-162e-4c60-b91c-3199cd81327c" />

All possible bond arrangements are shown for these variations which are divided into two versions: The atom highlighted in red can have a double bond with either of the adjacent atoms (highlighted in yellow) at a time. All possible bond arrangements, where one double bond (highlighted in green) is at a specific position at a time, are presented in the images below: 

<img width="1541" height="468" alt="image" src="https://github.com/user-attachments/assets/c7a94fc9-e4b0-404c-97b2-79e9c46e73d5" />
<img width="1237" height="395" alt="image" src="https://github.com/user-attachments/assets/b4567e00-c831-4a92-a4f3-b48bb1f5d823" />

It's essential that two adjacent aromatic bonds are never replaced solely by double bonds; instead, they should alternate with single bonds, and a double bond can only be applied to atoms for which it does not cause a valence error.

Any further restrictions on the placement of double bonds with specific atoms will be governed by valence rules. For more requirements on how the system should choose among different variants, or when to replace a double bond with a single bond, please refer to paragraph 10.3.

## Fully conjugated system

For the π cloud to be uninterrupted, every atom in the ring must have a p orbital.

In aromatic compounds, "overlapping" p orbitals are a key feature. Electrons in an atom are organized into atomic orbitals. Each orbital has a unique shape, energy level, and occupies a specific volume of space. There are three type of p orbitals, each capable of holding two electrons. 

A classic example of an aromatic compound is benzene. In benzene, each carbon atom contains a p orbital. This p orbitals are close enough to enable side-to-side 'overlap', which results in a continuous electron cloud above and below the ring, enhancing its stability. This overlap causes the six π electrons to be delocalized across all six carbons rather than localized on individual carbons or in a bond between two carbons. Therefore, benzene is typically depicted as a hexagon with either dashed lines or a circle inside (both are represented as bond type 4 in .ket file), representing the six delocalized π electrons.

An uninterrupted π cloud can be achieved through full conjugation. This involves a pattern of alternating single and double bonds throughout the molecule. In this arrangement, the p-orbitals interact with each other across these alternating bonds. This interaction allows the electrons to move freely throughout the entire molecule, forming what we refer to as a continuous π cloud. In benzene, the alternating pattern of single and double bonds results in full conjugation, leading to the delocalization of electrons within the molecule.

For a molecule to be fully conjugated, each atom in the ring must meet at least one of the following conditions:

1. Possess a multiple (double or triple) bond (even bonded to a substituent outside the ring with a double bond: If an atom cannot form a double bond within the cycle (e.g., a carbon bonded to a substituent outside the ring with a double bond), then it is conjugated (has a p orbital) but its π electrons should not be counted in the π system).

2. Have a set charge that is different from zero. The number of negative charges indicates how many more electrons there are than protons in the atom. A positive charge does not add additional electrons but provides a free orbital for electrons to move around the cycle.

3. Contain at least one lone pair. A lone pair consists of two electrons that are not involved in a chemical bond. They are often represented by two dots (though not visible in .Ket file). An element can have more than one lone pair, but only one pair can be involved in the pi orbital configuration. If an atom already has a π bond, additional charges or lone pairs do not participate in delocalization. 

Because .ket format doesn't display lone pairs, it's important for the system to calculate electron pairs. If an atom has only single bonds, it can still be conjugated by having a lone pair of electrons that contribute to π system. If the charge is not specified, as in the case of furan, for example, the oxygen atom doesn't have a π bond (double bond) but participates in the conjugation with one lone pair.

Example of furan:

Oxygen is in group 16 and has 6 electrons in its outermost shell (see valence electrons' table below). Two of these electrons form single bonds. So, 6 - 2 = 4 electrons remain, which means oxygen has two lone pairs. This contributes 2 π-electrons to the 4n+2 rule. Each double bond provides 2 electrons, totaling 6 π-electrons, which satisfies Hückel's rule (n=1). Thus, having lone pairs makes the molecule fully conjugated and meets Hückel’s rule.

For the π cloud to form, each p orbital must overlap with the p orbitals on either side of it. Hence, the molecule must be planar.

A crucial requirement for this arrangement is that all contributing orbitals must be in the same plane for effective overlap; if they are perpendicular to each other, the necessary orbital interaction cannot occur. Therefore, if an atom features both a double bond and a lone pair with orbitals in different planes, only the electrons from the double bond contribute to the π system. And it is these electrons that should be considered when calculating for the π system. 

π system – Electrons that are able to delocalize through the conjugated p orbitals are part of the π system and would be counted for Hückel's rule.

Calculation of lone pairs

The system should calculate potential lone pairs by using the formula: X=valence electrons (from the table below) - charge. If X ≥ 5 atom can have lone pair(s). For the ring atoms that will pass this check, then calculate Y=V-(C+B), where V=valence electrons (from the table), C=charge and B=number of bonds. If Y≥2 atom has lone pairs and two π electron should be counted.

Valence electrons are found in the outermost shell of an atom, and the group number on the periodic table indicates the number of these electrons. Elements commonly found in aromatic compounds with covalent bonding are from groups 13 to 17 of the periodic table. The valence electrons for these groups are as follows: 3 for group 13, 4 for group 14, and so forth.

List of atoms that can be in the ring structure and their valence electrons: 

| 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- |
| B | C | N | O | F |
| Al | Si | P | S | Cl |
| Ga | Ge | As | Se | Br |
|In | Sn | Sb | Te | I |
| Tl | Pb | Bi | | |

## Hückel's rule 

For a molecule to be classified as aromatic, after fulfilling the initial requirements, it is essential to verify that the π electrons adhere to Hückel's rule:

1. Each double bond only within the ring contributes two π-electrons

2. If atom can’t form the double bond, and has lone pairs – contributes two π-electrons

3. The total π-electrons should follow the formula 4n+2

4. The sum of the π-electrons in the molecule -2, divided by 4, must result in a whole number (≥ 0) for the molecule to be aromatic.

## Additional rules

### Where to consider double bonds

Since the bonds are aromatic (type 4) and it's impossible to verify if an atom has a double bond that would allow it to participate in conjugation, the system needs a method to ensure all potential configurations are checked to determine if a structure could be aromatic. Let’s discuss this using aluminum as an example, which has three valence electrons and can't participate in conjugation with lone pairs unless a charge is set. In this scenario where Al does not have a charged configuration, the only way to keep the structure conjugated is to have a double bond, which is necessary to meet the initial requirements before a Hückel's rule check.

Aluminum has a valence of three. Because there is no way to see implied hydrogen in the .ket file, several potential structures could exist behind structure with aromatic bonds: having one implied hydrogen or one double bond. In this situation, because there is nitrogen adjacent, which also has a valence of three, the priority for forming a double bond should be with Al, because nitrogen can be conjugated with its lone pair due to its five valence electrons. Furthermore, the double bond involving Al should be on the carbon side to prevent the one carbon atom from being sp3 hybridized and non-conjugated (because it would have two implied hydrogens).

This arrangement is the optimal way, for this example, to determine the ‘correct’ structure behind aromatic bonds and to ensure the structure is fully conjugated. Therefore, the system should try to arrange the double bond with an atom that cannot be conjugated with a pi cloud, either through charge or lone pairs.

Next, if different arrangements are possible, the system should consider π electrons to make calculations that comply with Hückel's rule. The system should not consider double bonds next to each other but alternating between double and single bonds. When the system finds the optimal arrangement of bonds, it should record this arrangement for further calculations.

<img width="1141" height="685" alt="image" src="https://github.com/user-attachments/assets/2b00fa78-a0c1-410c-82d0-ede6c6df1e7c" />

When checking for conjugation, the system should imply that behind the aromatic bonds, double bonds are alternated with single bonds; double bonds adjacent to each other are not allowed. Each atom can have only one double bond in the ring, and it should be recorded which atom this double bond was considered within the system. Additionally, no triple bonds should be considered.

### Choosing the valence

The valence for a specific atom in the molecule should be determined in such a way that, if multiple valence options exist refer to the Incorrect Valence (Advanced) rule](https://github.com/epam/inspecto/wiki/Incorrect-Valence-(Advanced)), the equation: Standard Valence + Charge - Drawn Bonds ≥ 0 must be true for the atom to have double bond in the ring. If the value equals -1, the standard valence should be increased to the next standard valence (from the table of exact values of standard valence), if possible, thereby allowing the possibility of a double bond and conjugation. 

If atom doesn't have higher standard valence and charge is not set, the system should check for the presence of lone pairs on the atom. If there are no lone pairs, this is when atom can't be conjugated and system should show an error message for the ring, that will have such atom. 

Because aromatic bonds have a value of 1.5 bond count, this is why for some atoms the result of the equation could be -1, and it wouldn't be an error, because for example Oxygen has valence of 2 (can't have 3 without a set charge) and can be part of an aromatic ring; in this case it will be conjugated by lone pair of electrons. However if Oxygen has set charge +1 it will have three bonds, and all three bonds should be implied within the ring, if it doesn't have explicitly drawn bonds outside the ring.

## Checking aromaticity in the polycyclic compounds

In polycyclic structures, the initial evaluation for full conjugation is similar to that in monocyclic molecules – each atom in the ring should have the potential to generate an uninterrupted π cloud. However, applying Hückel's rule to calculate electrons involves a different approach. Electrons are delocalized across the p orbitals within the π system and spread throughout these orbitals. The primary task is to identify the points where electron movement is interrupted and to calculate π electrons across the entire continuous π system. In polycycles, certain atoms belong to multiple cycles, allowing their electrons to disperse into cycles possessing an uninterrupted π cloud. When an atom participating in a double bond is a part of two fully conjugated rings, it contributes only one electron to the π system, not two. Thus, the system must initially determine which rings are fully conjugated, allowing only the atoms in these rings to contribute π electrons. The calculation should account for the sum of π electrons across the entire π system, rather than treating the cycles separately.

Electrons should be counted once, with no double counting for fused rings. In naphthalene, if one ring has six electrons, the other must have only four, giving a total of 10 instead of 12, making it aromatic. The system should allocate the double bonds to the rings in such a way that as many rings as possible in polycyclic structures are aromatic.

<img width="300" height="195" alt="image" src="https://github.com/user-attachments/assets/e85bb206-c8a8-4371-8cad-cd913c964e45" />

If fully conjugated rings are separated by a non-conjugated cycle, the π electrons should be counted separately for these two systems. If a ring can be uninterrupted and fused with a conjugated ring, then the π electrons are calculated as the sum of such rings and checked for Hückel's rule.

In the example below, if three rings are fully conjugated but fourth ring contains boron that disrupts the conjugation, the disrupted ring (marked in orange) should be excluded from the conjugated system and, consequently, from Hückel's rule check. The π electron calculation and Hückel's rule should be applied separately to the ring 1, which will have 3 pairs of π electrons. The two fused rings (2 and 3) that remain fully conjugated should be assessed together under Hückel's rule; their π electrons would be considered as one system and will account for 5 pairs of π electrons. Thus, three out of the four rings would be considered aromatic.

<img width="806" height="378" alt="image" src="https://github.com/user-attachments/assets/4084fc36-3ac7-4cf1-911f-15977c019d75" />

However, if the total count of π electrons of fully conjugated rings system does not satisfy Hückel's rule, the system should adjust to compute the π electrons for each ring individually. Under these conditions, atoms associated with multiple rings will "allocate" electrons to just one ring – to avoid overcounting, the system should identify the fused atom within which ring forms a double bond. The π electrons in each distinct ring must comply with Hückel's rule for the ring to be considered aromatic. The system should calculate the 'belonging' π electrons for the rings in a manner that maximizes the number of aromatic rings within the conjugated system. Lone pairs of fused atom should also be counted in a ring that has the potential for continuous orbital "overlap".

After altering the potential locations of double bonds, the system should count the number of rings that can be considered aromatic in each scenario and compare all possible variations. It should then choose the variant that results in the greatest number of aromatic rings. If the number of aromatic rings is the same for different arrangements, the system should consider the scenario that was tested first among those variations with the same outcomes (for number of aromatic rings).

# Requirements

1. The system must search for bond type 4 in .ket file and, for each atom that has bond type 4, perform the following checks.

2. Inspecto must check if the structure is a cyclic (ring): the system must check that each atom with a bond type of 4 is connected to at least two atoms with bond type 4.

     a. If this condition is not met for any structure within the .ket file, Inspecto should display an error message and terminate further checks: 'Inspecto has detected the structure represented with an aromatic bond that is not a cyclic structure’.

     b. If the system detects non-cyclic structures alongside cyclic structures (with aromatic bonds), it must proceed further checks for only the identified rings (cyclic structures) with the requirement 3, and ‘remember’ the error message (#2) for non-cyclic structures.

     c. If the system doesn't detect any non-cyclic structures, proceed with requirement 3.

3. The system must replace aromatic bonds with single and double bonds in a way that:

     a. If allowed by valence, each atom in the ring that had an aromatic bond should have exactly one double bond (leaving other bonds within the ring as single).

     b. If an atom only has single bonds and its valence can be increased to the next standard valence level, adjust its valence to introduce one double bond, with additional bonds implied as hydrogen atoms.

     c. The location of single/double bonds can vary within limits to prevent valence errors and meet all requirements of the full conjugation and Hückel's rule (requirements 6-7). Each arrangement of the bonds should be captured after changing the implied locations of single/double bonds.

4. The system must check for each molecule in the .ket file if at least two previously identified rings share the same atom(s) that are part of the ring (not connected outside the ring).

     a. If they do not share any atoms, then the structure is monocyclic and the system must continue with further checks from requirement 5.

     b. If they do share atoms, then the structure is polycyclic and the system must determine if a polycycle consists entirely of fused benzene rings, for this verify the following for each ring:

          i. It contains exactly six carbon atoms.

          ii. Each carbon has no set charge, and either an unset valence or a valence equal to 4. 

          iii. Carbon atoms connect to elements outside the ring with only one single bond to hydrogen, or have an implied hydrogen (that is not explicitly shown in .ket file).

          iv. If all criteria (i, ii and iii) are met, terminate the further checks without displaying an error message. If any criterion is not satisfied, proceed from requirement 5 for further checks.

5. Check for each ring if all atoms in the ring are from the list of atoms (#1), and:

     a. If at least one atom is not – an error message (#1) must be remembered for this ring, and the system should terminate further checks for that ring. If there is no error, the system should continue with further checks.

     b. If all of them are – Inspecto must continue with further checks.

6. To determine the full conjugation, follow the flow a. for monocyclic rings and flow b. for the polycyclic structure.

     a. Check for each monocyclic ring if it is fully conjugated, for that each atom in the ring must meet at least one of the following conditions:

          i. Possess a multiple bond (even bonded to a substituent outside the ring with a double bond)

          ii. Have a set charge that is different from zero

          iii. Contain at least one lone pair

          iv. If none of those conditions are met, an error message (#1) must be remembered for this ring, and the system should terminate further checks for that ring; for the rings that met at least one condition, proceed with requirement 7.

     b. For polycyclic structures, assess conjugation in each ring using the conditions as used for monocycles above (a.i, a,ii, and a,iii) and maximize number of conjugated rings as described in paragraph above:

          i. If at least one ring is fully conjugated: Remember an error message (#1) for each non-conjugated ring (also number of such rings); define how each atom participates in conjugation and record location of implied double bonds and proceed with further checks for the conjugated ring(s).

          ii. If none of the ring is fully conjugated, calculate number of such rings and terminate further checks with an error message (#1).

7. Check if the fully conjugated structure meets Hückel's rule:

     a. For monocyclic structures, calculate π electrons for each ring:

          i. Each multiple bond only in the ring contributes two π-electrons

          ii. Only for the atoms that did not contribute π-electrons through multiple bonds should the system check for lone pairs

          iii. The total π-electrons should follow the formula 4n+2

          iv. If it fails, Inspecto must calculate the number of such rings, remember error messages (#1) and move to the requirement 8.

     b. For polycyclic structures use same method as for monocyclic structures (7.a.i - 7.a.iii), calculate total π electrons of the conjugated rings that are fused together;

          i. If it do not satisfy Hückel's rule, calculate π electrons for separate rings. Display an error message (#1) for each ring that does not satisfy Huckel's rule.

8. After Inspecto finishes all checks for all identified cyclic structures, it should calculate the number of rings for which error messages were remembered (no more than one error message should be counted for each ring) within the .ket file; the process should then be terminated, displaying an error message indicating the number (N) of rings with remembered error messages: 

     Error message 1: 'Inspecto has detected 'N' ring(s) represented as aromatic that do(es) not meet the requirements for aromaticity'; 
If error message is remembered from requirement 2, display the both messages together: 

     Error message 2: 'Inspecto also has detected the structure represented with an aromatic bond that is not a cyclic structure’.

Diagram of the process of defining aromaticity:

<img width="882" height="984" alt="image" src="https://github.com/user-attachments/assets/929c1b0b-2589-43b8-93d8-3acfbbc583d4" />
This rule will correct molecule geometry by redrawing the molecule to best reflect the standard representation and preserve actual molecule shape.

# Theoretical Background

## Bond Types

There are a few types of bonds. They all should be divided into 3 groups for the sake of this rule: single, double, and triple bonds. Bonds to be considered triple are circled in green, bonds to be considered in double are circled in red, and all other bonds are to be considered single.

An example from Ketcher:

![image](https://github.com/user-attachments/assets/1f4a4590-19bd-495f-b6dc-fe51a0527743)

## Excluding cyclical structures

Bond angles in cyclical structures are a significantly more complicated matter than for non-cyclical structures. For example, all of these are valid representations of cyclohexane, and all of them have extremely different bond angles:

![image](https://github.com/user-attachments/assets/eaf4fc1e-b97e-4015-96e0-02ebadd54fdf)

This comes about because of the limitations of representing a 3D structure on a 2D plane. For this reason, the requirements will apply only to non-cyclical structures.

## Drawn/explicit bonds

Another precondition for the rule to be applied is that there must be at least two drawn bonds connected to the same atom. For example:

![image](https://github.com/user-attachments/assets/6cb2e5e8-fc5b-49f5-b000-e62efb729c6f)

Both represent methane, but the rules regarding the bond angles will only apply to the left one. They both have the same number of bonds, but the bonds are not drawn on both.

## Defining Terms

1. Chain – a sequence of atoms such that the first is connected only to the second, the second is connected to the first and at least the third, …, the nth is connected only to the n-1th;
2. Drawn bond – a bond that is represented on the canvas, not just implied (see methane above);
3. Central atom – the atom that has at least two drawn bonds (it is in the center of at least two bonds); rules about bond angles apply only around central atoms;
4. Positions A, B and C – positions inside the quasi-tetrahedral structure.

![image](https://github.com/user-attachments/assets/7ce02e9f-5876-4cdf-a36f-426ce8f6dd9b)

# Requirements

1. The system should determine whether the structure is cyclical or non-cyclical.

2. The system shall apply rules about bond angles only to those structures determined to be non-cyclical.

3. The system should determine all the chains in the structure.

4. The system should determine the longest chain in the structure.

5. The system should determine the number of drawn bonds of every central atom in the longest chain.

![image](https://github.com/user-attachments/assets/4eda2a0f-5b10-45b1-ba89-5b923f186afb)

6. The system should determine the types of drawn bonds (single, double, or triple) of every central atom in the longest chain.

![image](https://github.com/user-attachments/assets/b1937686-8563-43d4-9c7c-072ca3d5688a)

7. The system will aways preserve relative bond positions. 

8. The system should set bond angles around the atom that has more than four bonds or exactly three bonds to 360°/n, where n is the number of drawn bonds around that atom. 

![image](https://github.com/user-attachments/assets/a84b1db5-4a4f-401b-beb3-d098104b1579)

9. The system should set the angles around both atoms that participate in a triple bond to 360°/n, where n is the number of drawn bonds (including the triple bond) around that atom.

![image](https://github.com/user-attachments/assets/2863ab00-f741-405d-acce-028711d92112)

10. The system should set the angles around the atom that has at least two double bonds to 360°/n, where n is the number of drawn bonds (including the two double bonds) around that atom.

11. The system should set bond angles around an atom that has four drawn bonds, and each atom connected to it has more than one bond to 90°.

![image](https://github.com/user-attachments/assets/a233f16c-ae5b-4d72-ac29-fcb901c7b691)

12. The system should set the angles around the atom that has four drawn bonds and one and only one atom connected to it has one drawn bond (atom X) to 120°, 120°, 60°, 60°.

     a.	The system should place atom X in position B.

![image](https://github.com/user-attachments/assets/9992dac6-648b-4fe7-aa06-140d712c4405)

13. The system should set the angles around the atom that has four drawn bonds and two and only two atoms connected to it have one drawn bond (atoms X) to 120°, 120°, 60°, 60°.

     a.	The system should place one atom X in position B.

![image](https://github.com/user-attachments/assets/340606d0-3ebc-46ba-9227-5d007eb05477)

14. The system should set the angles around the atom that has four drawn bonds and three and only three atoms connected to it have one drawn bond (atoms X) to 120°, 120°, 60°, 60°.

     a.	The system should place one atom X in position B.

![image](https://github.com/user-attachments/assets/02ddb545-666e-4224-a7d5-31ee9d720f9a)

15. The system should set the angles around the atom that has four drawn bonds and all atoms connected to it have one drawn bond (atoms X) to 120°, 120°, 60°, 60°.

16. The system should set angles around all the central atoms not covered by rules 7-14 To 120° and 240°.

![image](https://github.com/user-attachments/assets/b661c501-f8ee-4ed3-8a61-e5d0850cd063)

17. The system should determine a side chain connected to the longest chain and apply the rules 5-15 to it.

     a.	The system should consider the bond connecting the side chain to the longest chain as fixed.

![image](https://github.com/user-attachments/assets/e2da4a42-b5ee-483d-96bd-acf32e2e94da)

18. The system should repeat the process (rules 5-16) for all the chains inside the structure.

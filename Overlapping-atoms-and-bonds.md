This rule will redraw the structure in such a way to avoid overlapping of atoms and bonds but still preserve the overall molecule geometry and correct stereochemistry.

# Theoretical Background

For almost all molecules, three spatial dimensions are needed to represent their actual structure. There do exist simple molecules who are linear (carbon dioxide, for example), or planar (water, for example). But even in the case of water, one of the simplest substances possible, for a deeper understanding a third dimension is needed, because without the third dimension it is impossible to understand the polarity of water, the crystalline structure of ice etc.
All representation of molecules in 2D is inherently flawed, and just an approximation of the actual 3D structure. With the rising complexity of the structure, atom and bond overlapping becomes very common.

## Defining Terms

1. **Overlapping atoms** - atoms whose coordinates are less than 33,33% of bond length away for each other.

![image](https://github.com/user-attachments/assets/5cc5b123-6e0f-4e05-917a-800f43b9c361)

2. **Overlapping bonds** - two bonds who have an intersection.

<details>

<summary> Expand for details </summary>

There exist examples of overlapping bonds where every atoms of interest is more than 33,3% of bond length away from others:

![image](https://github.com/user-attachments/assets/3f7603ce-d9a9-4000-a3ee-b83b3c3b74a5)
![image](https://github.com/user-attachments/assets/fcd20cc8-7dde-40fa-ac1b-ba2ebb0fa2db)

</details>

3. **Overlapping atoms path** - the shortest path from one overlapping atom to the other though the structure.

![image](https://github.com/user-attachments/assets/7d8924f5-64b0-456f-b4e0-e3ac2647e1f9)

4. **Overlapping bonds path** - the shortest path from one overlapping bond to the other through the structure (excluding the overlapping bonds).

![image](https://github.com/user-attachments/assets/0a0449ba-12df-4ce8-a0d7-79dbee1a7b0f)

5. **First, second and third atom** - atoms of the overlapping atoms path after the overlapping atoms or atoms of the overlapping bonds path with the first atom being the one in an overlapping bond.

<details>

<summary> Expand for details </summary>

For overlapping atoms:

![image](https://github.com/user-attachments/assets/17565027-2e2b-4120-ada6-3d988140afe5)

Not all examples will have first, second and third atoms (because the same atom cannot be the third/second twice):

![image](https://github.com/user-attachments/assets/9e4979ab-915e-42c7-9c0c-53a8ba9a5909)
![image](https://github.com/user-attachments/assets/59f34b23-76e7-48d1-a9e4-935b0676c635)

For overlapping bonds:

![image](https://github.com/user-attachments/assets/0a316eaa-f8a3-4570-aacd-1c7ee1b33403)

</details>

6. Fixed bond - a bond on the overlapping atoms/bonds path that includes the third atom but not the second or includes the second atom but not the first (if the third atom doesn't exist) or includes the first atom but not the overlapping atom (if the second and third atoms don't exist) or includes the first atom but is not the overlapping bond (if the second and third atoms don't exist).

<details>

<summary> Expand for details </summary>

![image](https://github.com/user-attachments/assets/2317628f-4837-43f1-8902-e0def28c8da1)
![image](https://github.com/user-attachments/assets/d397e953-493b-455c-98fd-4ded199895de)
![image](https://github.com/user-attachments/assets/e9cae639-10a5-4b41-ae25-aac5bbd77d7d)

The same atom couldn't be second/third twice, but the same bond can be fixed twice:

![image](https://github.com/user-attachments/assets/499ed40b-9997-4620-bea6-41a78dae6766)

</details>

7. **Stable bond** - (relevant for requirements 7 and 8 only) - a bond of the overlapping atoms/bonds path that includes the second atom but not the first.

<details>

<summary> Expand for details </summary>

![image](https://github.com/user-attachments/assets/b218b535-2854-4f32-9df9-6cd12660290a)
![image](https://github.com/user-attachments/assets/53ec5f73-091b-4ce4-a14c-510b3ba5dc23)

</details>

# Requirements

1. Inspecto should detect all pairs of overlapping atoms.

2. If the structure is symmetrical, Inspecto should solve atom/bond overlap starting with the overlap on/closest to the line of symmetry.

![image](https://github.com/user-attachments/assets/9c6ef210-347e-4aaf-8000-3fa9f7258035)

3. Inspecto should determine the overlapping atoms path, the first fixed bond, the stable bond, and the first, second, and third atoms for both atoms in one overlapping atom/bond pair.

4. A bond that is the fixed bond can never be a part of the same cyclical structure as a bond that will rotate, and if that is the case, Inspecto should not try to fix that atom/bond overlap.

5. All bonds (except the fixed bond) around the atom with the highest number (third/second/first) should be rotated in such a way that the next bond up the path is rotated away from the fixed bond by 10 (first, second and third atoms exist), 15 (only first and second atoms exist) or 30 degrees (only first atom exists).

<details>

<summary> Expand for details </summary>

Example 1

Starting structure:

![image](https://github.com/user-attachments/assets/2b36b0e2-7228-45b8-b649-8c2f4a4e3d0f)

Parameters:

![image](https://github.com/user-attachments/assets/c1842f32-1711-423d-bd04-a555ba3e793b)

Observing the left third atom and the bonds around it:
The position of the fixed bond (blue) is not going to change.
Rotating the bonds around the left third atom clockwise would result in the orange bond having a smaller angle with the blue bond, that means that Inspecto should rotate the bonds anti-clockwise.
After the 10 degree rotation is done for the left and right third atoms (anti-clockwise for the left and clockwise for the right):

![image](https://github.com/user-attachments/assets/f60eca46-cbf5-4ddc-9fbb-0df2ecc72976)

Example 2

Starting structure:

![image](https://github.com/user-attachments/assets/bf899af0-96b0-4d89-bb51-6838304c244d)

Parameters:

![image](https://github.com/user-attachments/assets/c476e756-e2e1-45c5-8be7-5c840506879d)

Observing the left second atom and the bonds around it:
The fixed bond is fixed and if not going to change positions.
Rotating the yellow bond anti-clockwise would bring it closer to the blue bond, meaning that the rotation around the left second atoms should be done in the opposite direction - clockwise.
After a 15 degree rotation in the clockwise direction is done to the left second atom, and 15 degree rotation in the anti-clockwise direction is done to the right second atom:

![image](https://github.com/user-attachments/assets/e8dfe568-af6d-4d21-9fad-3aaabc1876cf)

Example 3

Starting structure:

![image](https://github.com/user-attachments/assets/48f0cb30-9c19-46a0-b8e9-dd7770ebff21)

Parameters:

![image](https://github.com/user-attachments/assets/7cb1f6cd-f7fc-431a-a391-471514410087)

Observing the first atom on the top and the bonds around it:
Rotating the yellow bond anti-clockwise would bring it closer to the blue bond, so the rotation should be done in the opposite direction.
After the 30 degree clockwise rotation of non-fixed bonds of the first atom on top, and a 30 degree anti-clockwise rotation of non-fixed bonds around the first atom on the bottom:

![image](https://github.com/user-attachments/assets/6a49e62d-df7f-4e14-95a6-215d16ae4095)

</details>

6. After one cycle of rotations (rotations around both atoms with the highest number done), Inspecto should check whether atoms/bonds are still overlapping or atom bond overlap turned into atom overlap or reverse, and if that is true, repeat the process from requirement 5 now rotating around the atom with the second highest number in the same direction, with the new fixed bond moving up the atom overlap path. If there were three atoms the cycle can be repeated once more.

<details>

<summary> Expand for details </summary>

Example 1

In truth, this is where Inspecto should stop and not do any more rotations, because the distance between chlorine and bromine is now 0,75 bonds. But for the sake of an example, we will continue.

New parameters:

![image](https://github.com/user-attachments/assets/77ec6e53-2270-4679-8d44-663f4ec0268e)

For the left second atom we should rotate all non-fixed bonds anti-clockwise 10 degrees, and for the right second atom we should rotate all non-fixed bonds clockwise 10 degrees:

![image](https://github.com/user-attachments/assets/3792a1cc-1732-4e11-ace7-955593bddd2f)

Now the distance between previously overlapping atoms is 1.33 bonds. But let's continue even more:

![image](https://github.com/user-attachments/assets/2cf6c902-a5d8-4ba8-a776-93c484478ebf)

Once again, rotate all the bonds (except the fixed bond) around the left first atom anti-clockwise by 10 degrees, and around the right first atom clockwise by 10 degrees:

![image](https://github.com/user-attachments/assets/85e00194-5480-40a6-b36e-d29c5ad243aa)

Now the distance is 1,62 bonds.

The whole cycle looks like this:

![image](https://github.com/user-attachments/assets/65a4e6b4-9ad6-4111-af98-d445f857136a)

Example 2

As with the previous example, there is no need for Inspecto to continue with the rotations because the distance between previously overlapping atoms is now 0,84 bonds, but let's see what would happen if we continued:

![image](https://github.com/user-attachments/assets/39bc7f22-809e-4be9-b769-a0ac5d63aa1e)

After rotating the non-fixed bonds around the left first atom by 15 degrees clockwise, and rotating the non-fixed bonds around the right first atom by 15 degrees anti-clockwise:

![image](https://github.com/user-attachments/assets/ecd19c5f-8908-4353-a751-5bac595b0a84)

Now the distance is 1,25 bonds.

The whole cycle looks like this:

![image](https://github.com/user-attachments/assets/b968140f-de76-4e8c-b109-eefe926d749e)

Example 3

There is no way to even continue rotating in this example. The distance between chlorine and bromine is now 0,73 bonds.

</details>

7. If applying the requirements 5 and 6 cannot solve atom/bond overlap or creates a new overlap, bond angles around all the atoms connected to the stable bond should be changed in such a way that the angles between the bond connected stable bond and the nearest bond is increased by 15 degrees on both sides (with all other bonds proportionately adjusted). In case of 240/120 angels, the bonds should be straightened to 210/150. These rotations should be done symmetrically.

Bond angle adjustments per this requirement:

![image](https://github.com/user-attachments/assets/a1d6f428-64a5-4868-8181-d6809e5c073a)

<details>

<summary> Expand for details </summary>

![image](https://github.com/user-attachments/assets/1d8375c4-4a04-4704-a352-321288b6af79)

</details>

8. If applying requirement 7 didn't solve the overlap or created a new one, the angles adjustment can be repeated as long as they don’t produce any angles smaller than 30 degrees.

![image](https://github.com/user-attachments/assets/7345eb59-684b-447e-8973-aa34f4024f1f)

9. All atoms connected to the rotated bonds should change coordinates to preserve previous bond angles.

10. If atom/bond overlap cannot be solved by applying the requirements above, that overlap is to be ignored.

11. After solving for one atom overlap, Inspecto should search for more atom overlap (start again from requirement 1).

12. After there are no more overlapping atoms (who can be fixed), Inspecto should determine if there are any overlapping bonds, and apply the requirements starting with requirement 2.

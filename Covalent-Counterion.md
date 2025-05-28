This rule addresses the covalent bonds drawn between alkali and earth-alkali metals and highly electronegative elements (O, S, and N) by removing the bond and adding appropriate charges to atoms.
A more general rule, addressing all incorrect covalent bonds, can be found below.

# Theoretical Background 

## Metallic Properties and electronegativity

Metallic properties (low electronegativity, high density, metallic shine, malleability etc.) are on a spectrum. Elements that possess many/all metallic properties are, of course, called metals. Those that possess none or almost none are nonmetals, and those in between are metalloids. But even in the group of metals (~75% of the periodic table), some elements will behave significantly more “metal-like” than others, for example: sodium as compared to copper.

Electronegativity (χ) is a measure of how much an atom will attract the electrons in a chemical bond. An atom with high electronegativity will pull the electrons from the bond towards itself, as opposed to an atom with low electronegativity (an electropositive atom) that will tend to donate those electrons. When an atom that is highly electronegative and an atom that is highly electropositive form a bond, that bond will almost always be an ionic bond. That means that there is no sharing of electrons (like in covalent bonds). The electronegative atom that strongly pulls the electrons towards itself completely removed them from the electropositive atom that donated those electrons. That results in the formation of ions.

An example:
2Na + Cl2 -> 2Na+ + 2Cl-
as opposed to the formation of a covalent bond:
H2 +  Cl2 -> 2H-Cl

The ionic bond is not represented using software like Ketcher. The charges on the ions are represented and it is implied that there is an attraction between opposite charges (ionic bond in this example). A covalent bond, on the other hand, is represented graphically.
In conclusion, if a highly electronegative atom such as nitrogen, oxygen or sulfur are covalently bound to a highly electropositive atom such as metals from the I and II groups of the periodic table, that is a mistake. This set of requirements addresses that mistake.

## Different rules for beryllium

As we can see from this electronegativity table, electronegativity of beryllium is not as low as other metals in the I and II groups. For this and few other reasons (high ionization energy, low atomic size, high charge density) the requirements regarding beryllium will be somewhat different. 

![image](https://github.com/user-attachments/assets/742cf8db-afa6-42c8-a457-0c7e8a9e5b2d)

## Defining Terms

1. Alkali metals – metals form the first group of the periodic table: lithium (Li), sodium (Na), potassium (K), rubidium (Rb), cesium (Cs), francium (Fr);
2. Alkaline-earth metals - metals form the second group of the periodic table: beryllium (Be), magnesium (Mg), calcium (Ca), strontium (Sr), barium (Ba), and radium (Ra);
3. Electronegative atoms – oxygen (O), nitrogen (N), and sulfur (S);
4. Drawn bond – a bond that is represented on the canvas, not just implied;
5. Single, double, and triple bond – bonds to be considered triple are circled in green, bonds to be considered in double are circled in red, and all other bonds are to be considered single:

![image](https://github.com/user-attachments/assets/ebb247dd-1c1f-44dc-aea8-b6e434e1c1b3)

# Requirements

1. The system should find all alkali and alkaline-earth metal atoms on the canvas. 

2. The system should determine whether any of the found atoms have a drawn bond with an electronegative atom. 

3. If an alkali metal is found to have only one single drawn bond connecting it to an electronegative atom, the system should remove that bond, increase the charge of the alkali metal by one, and decrease the charge of the electronegative atom by one. 



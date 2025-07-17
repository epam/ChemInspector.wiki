This page contains information of Data Model used in Inspecto to describe chemical structures.

# Molecule

```mermaid
classDiagram
    %% ───────────────────── Enumerations ─────────────────────
    class CHARGE {
        <<enumeration>>
        POSITIVE = 1
        NEGATIVE = -1
        NEUTRAL = 0
    }
    class Radical {
        <<enumeration>>
        Monoradical = 1
        Diradical_Singlet = 2
        Diradical_Triplet = 3
    }
    class BOND_TYPES {
        <<enumeration>>
        SINGLE = 1
        DOUBLE = 2
        TRIPLE = 3
        AROMATIC = 4
        SINGLE_DOUBLE = 5
        SINGLE_AROMATIC = 6
        DOUBLE_AROMATIC = 7
        ANY = 8
        HYDROGEN = 9
    }

    %% ───────────────────── Core Entities ─────────────────────
    class Molecule {
        - _graphView: Graph
        + atoms: Atom[]
        + bonds: Bond[]
        + sgroups: SGroup[]
        + getAtomIndex(atom: Atom): number
        + getBondIndex(bond: Bond): number
        + getGroupIndex(sgroup: SGroup): number
        + filterBondsByType(bondType: BOND_TYPES): Bond[]
        + removeBond(bond: Bond): void
        + getAtomBonds(atom: Atom): Bond[]
        + getConnectedAtoms(atom: Atom): Atom[]
        + getAdjacentBonds(bond: Bond): Bond[]
    }

    class Graph {
        - _vertices: Map
        - _getKey: (vertex) => string
        + addVertex(vertex): void
        + addEdge(fromVertex, toVertex, edge): void
        + getAdjacentVertices(vertex): Array
    }

    class Atom {
        + type: Types.ATOM
        - _label: string
        - _location: Location
        - _charge?: CHARGE
        - _stereolabel?: string
        - _isotope?: number
        - _queryProperties?: QueryProperties
        - _cip?: string
        - _explicitValence?: number
        - _mapping?: number
        - _implicitHCount?: number
        - _radical?: Radical
        - _isPartOfSGroup?: boolean
        + get charge(): CHARGE | 0
        + set charge(newCharge: CHARGE)
        + get stereolabel(): string | undefined
        + get x(): number
        + get y(): number
        + get z(): number
        + get label(): string
        + set label(value: string)
        + get isotope(): number | undefined
        + set isotope(value: number)
        + get vector(): [number, number, number]
        + toString(): string
        + changePosition(x: number, y?: number, z?: number): void
        + get queryProperties(): QueryProperties | undefined
        + set queryProperties(value: QueryProperties | undefined)
        + get cip(): string | undefined
        + set cip(value: string | undefined)
        + get explicitValence(): number | undefined
        + set explicitValence(value: number | undefined)
        + get mapping(): number | undefined
        + set mapping(value: number | undefined)
        + get implicitHCount(): number | undefined
        + set implicitHCount(value: number | undefined)
        + get radical(): Radical | undefined
        + set radical(value: Radical | undefined)
        + get isPartOfSGroup(): boolean | undefined
        + set isPartOfSGroup(value: boolean | undefined)
    }

    class Bond {
        + type: Types.BOND
        + _type: BOND_TYPES
        + atoms: [Atom, Atom]
        - _atomsIndexes: [number, number]
        + _stereo?: number
        - _cip?: string
        + get from(): Atom
        + get to(): Atom
        + get bondType(): BOND_TYPES
        + set bondType(value: number)
        + get stereo(): number | undefined
        + set stereo(value: number | undefined)
        + deleteStereo(): void
        + get cip(): string | undefined
        + set cip(value: string | undefined)
        + getLength(): number
        + get atomsIndexes(): [number, number]
        + getBondTypeName(): string
        + toString(): string
    }

    class Location {
        - _x: number
        - _y: number
        - _z: number
        + get x(): number
        + get y(): number
        + get z(): number
        + toString(): string
    }

    class SGroup {
        + type: Types.SGROUP
        + sGroupType: Types.SGROUP
        + atoms: number[]
        + name: string
        + id: number
        + attachmentPoints: AttachmentPoint[]
    }

    class KetcherNode {
        - _id: string
        - _type: Types
        + get id(): string
        + get type(): Types
    }

    %% ───────────────────── Relationships ─────────────────────
    Molecule "1" *-- "*" Atom
    Molecule "1" *-- "*" Bond
    Molecule "1" *-- "*" SGroup
    Molecule "1" *-- "1" Graph
    Atom   "1" *-- "1" Location
    Bond   *-- Atom
    Bond   --> BOND_TYPES
    SGroup *-- AttachmentPoint
    KetcherNode <|-- Molecule

```

# Monomer

```mermaid
classDiagram
    class KetcherNode {
        <<abstract>>
        + id: string
        + type: Types
    }
    class Monomer {
        - _monomerId: string
        - _position: Location
        - _monomerTemplate: MonomerTemplate
        + templateId: string
    }
    class MonomerTemplate {
        - _monomerTemplateId: string
        - _atoms: Atom[]
        - _bonds: Bond[]
        - _graphView: Graph
        + templateId: string
    }
    class Atom {
        - _label: string
        - _location: Location
        - _charge: CHARGE
        - _stereolabel: string
        - _isotope: number
        - _queryProperties: QueryProperties
        - _cip: string
        - _explicitValence: number
        - _mapping: number
        - _implicitHCount: number
        - _radical: Radical
        - _isPartOfSGroup: boolean
    }
    class Bond {
        - _type: BOND_TYPES
        - atoms: [Atom, Atom]
        - _atomsIndexes: [number, number]
        - _stereo: number
        - _cip: string
    }
    class Graph {
        - _vertices: Map
        - _getKey: function
    }
    class Location {
        - _x: number
        - _y: number
        - _z: number
    }

    Monomer --|> KetcherNode
    MonomerTemplate --|> KetcherNode
    Monomer --> MonomerTemplate : _monomerTemplate
    Monomer --> Location : _position
    MonomerTemplate --> Atom : _atoms
    MonomerTemplate --> Bond : _bonds
    MonomerTemplate --> Graph : _graphView
    Atom --> Location : _location
    Bond --> Atom : atoms
```
